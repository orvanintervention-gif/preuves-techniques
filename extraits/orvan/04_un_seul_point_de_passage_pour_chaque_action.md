# Un seul point de passage pour chaque action, et une trace même en cas de refus

- **Produit :** ORVAN Intervention (application de missions de proximité, Laravel / PHP 8)
- **Origine :** `ActionBus.php` (commit `b8216ec`, 19/10/2026) et le test `NonRootFullChainTest.php` (commit `46826b5`, 10/08/2026)
- **Ce que ça montre :** chaque action de l'application (paiement, mission, message) passe par la même porte : action déclarée, arrêt d'urgence, permission refusée par défaut, confirmation pour les actions risquées, clé anti-doublon, exécution en transaction, et une trace d'audit écrite aussi quand l'action est refusée ou échoue.
- **Comment lire l'extrait :** seule la méthode `dispatch()` est montrée. Les étapes 2 à 5 (arrêt d'urgence, fonction activée, corrélation, présence de la clé anti-doublon) sont dans les méthodes `assert…()`, non montrées. L'étape « 5bis » (réserver la clé anti-doublon) vient volontairement **après** la permission et la confirmation : une demande refusée ou non confirmée ne consomme pas la clé, et le client peut réessayer proprement.
- **Pourquoi ce n'est pas la recette :** c'est un garde-fou générique : il ne contient ni la liste des actions, ni les rôles, ni aucune règle métier, de prix ou de mise en relation.

## Code

```php
public function dispatch(
    string $action,
    ActionContext $context,
    callable $handler,
    array $scope = [],
    ?Money $amount = null,
    bool $write = true,
    bool $execute = false,
    ?string $subjectType = null,
    ?string $subjectId = null,
    array $auditFacts = [],
): mixed {
    $startedAt = microtime(true);

    // 1. Action déclarée ? (lève UnknownActionException sinon)
    $definition = ActionCatalog::get($action);

    try {
        $this->assertNotStopped($definition, $context);
        $this->assertFeatureEnabled($definition, $context);
        $this->assertCorrelation($definition, $context);
        $this->assertIdempotency($definition, $context);

        // 6. Permission effective.
        $decision = $this->resolver->resolve(new PermissionRequest(
            action: $action,
            context: $context,
            scope: $scope,
            amount: $amount,
            write: $write,
            execute: $execute,
        ));

        if (! $decision->allowed) {
            $this->audit->record(
                $definition, $context, 'denied', $decision->firstReason(),
                array_merge($auditFacts, $decision->toAuditFacts()),
                $subjectType, $subjectId, $this->elapsed($startedAt),
            );

            throw new PermissionDeniedException($action, $definition->permission, $decision->firstReason());
        }

        // 7. Confirmation.
        if ($decision->requiresConfirmation && ! $context->confirmed) {
            $summary = $this->summarise($definition, $amount, $subjectType, $subjectId);

            $this->audit->record(
                $definition, $context, 'pending_confirmation', 'confirmation_requise',
                array_merge($auditFacts, $decision->toAuditFacts()),
                $subjectType, $subjectId, $this->elapsed($startedAt),
            );

            throw new ConfirmationRequiredException(
                $action,
                $decision->confirmationPolicy ?? $definition->confirmation,
                $summary,
            );
        }

        // 5bis. Rejeu idempotent : on renvoie le résultat mémorisé.
        if ($definition->requiresIdempotencyKey() && $context->idempotencyKey !== null) {
            $begin = $this->idempotency->begin(
                IdempotencyStore::SCOPE_ACTION,
                $context->idempotencyKey,
                $action,
                correlationId: $context->correlationId,
            );

            if ($begin['status'] === 'replayed') {
                $this->audit->record(
                    $definition, $context, 'success', 'rejeu_idempotent',
                    $auditFacts, $subjectType, $subjectId, $this->elapsed($startedAt),
                );

                return $begin['response'];
            }

            if ($begin['status'] === 'in_progress') {
                $this->audit->record(
                    $definition, $context, 'denied', 'traitement_deja_en_cours',
                    $auditFacts, $subjectType, $subjectId, $this->elapsed($startedAt),
                );

                throw new IdempotencyConflictException($action, $context->idempotencyKey);
            }
        }

        // 8. Exécution.
        try {
            $result = DB::transaction(fn () => $handler($context));
        } catch (Throwable $e) {
            if ($definition->requiresIdempotencyKey() && $context->idempotencyKey !== null) {
                $this->idempotency->fail(IdempotencyStore::SCOPE_ACTION, $context->idempotencyKey);
            }
            throw $e;
        }

        if ($definition->requiresIdempotencyKey() && $context->idempotencyKey !== null) {
            $this->idempotency->complete(
                IdempotencyStore::SCOPE_ACTION,
                $context->idempotencyKey,
                is_array($result) ? $result : ['value' => $this->scalarise($result)],
            );
        }

        // 9. Audit du succès.
        $this->audit->record(
            $definition, $context, 'success', $decision->source,
            array_merge($auditFacts, ['permission' => $definition->permission]),
            $subjectType, $subjectId, $this->elapsed($startedAt),
        );

        return $result;
    } catch (PermissionDeniedException|ConfirmationRequiredException|IdempotencyConflictException $e) {
        throw $e; // Déjà audités ci-dessus.
    } catch (FeatureDisabledException|EmergencyStopException $e) {
        throw $e; // Audités dans leurs gardes respectives.
    } catch (Throwable $e) {
        $this->audit->record(
            $definition, $context, 'failed', substr($e::class, strrpos($e::class, '\\') + 1),
            array_merge($auditFacts, ['erreur' => $e->getMessage()]),
            $subjectType, $subjectId, $this->elapsed($startedAt),
        );

        throw $e;
    }
}
```

## Test

Un utilisateur sans aucun rôle tente de lire un rapport financier : l'action est refusée, et le refus est quand même écrit dans le journal d'audit, avec sa raison.

```php
public function test_non_root_actor_without_permission_is_denied_and_audited(): void
{
    $user = User::factory()->create();

    $context = ActionContext::make(actor: $user, channel: Channel::AdminWeb);

    $this->expectException(PermissionDeniedException::class);

    try {
        app(FinanceService::class)->periodReport(now()->subDays(7), now(), $context);
    } finally {
        $event = AuditEvent::query()
            ->where('actor_id', $user->id)
            ->where('action', 'finance.period_report.generate')
            ->latest('id')
            ->first();

        self::assertNotNull($event, 'le refus doit aussi etre audite');
        self::assertSame('denied', $event->result);
        self::assertSame('aucun_role', $event->reason_code);
    }
}
```
