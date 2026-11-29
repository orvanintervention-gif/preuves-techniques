# Aucun débit si le prix ou la zone sont incertains

- **Produit :** ORVAN Intervention (application de missions de proximité, Laravel / PHP 8)
- **Origine :** `PublicOrderService.php` (commit `2b2083b`, 24/11/2026) et son test `ZoneAndAuthorizationReviewTest.php` (commit `f248942`, 24/11/2026)
- **Ce que ça montre :** si le prix ne peut pas être reconfirmé au moment de valider, la réservation bancaire est annulée ; et tant que la banque n'a pas confirmé cette annulation, la commande est bloquée, le client n'entend aucune fausse promesse et l'équipe est alertée.
- **À savoir :** ce contrôle ne concerne que les empreintes préparées avec d'anciennes règles. Avant lui, la commande doit déjà correspondre exactement à l'empreinte (contrôle par empreinte du contenu, non montré ici). Il compare le plafond réservé, pas seulement le prix. Les commentaires ont reçu leurs accents pour cette publication.
- **Pourquoi ce n'est pas la recette :** on voit seulement que le prix est recalculé et comparé ; le calcul lui-même (`computePrice`, `plafondAchat`) reste dans le code privé.

## Code

```php
/**
 * Empreinte préparée avec d'anciennes règles (avant le 24/11) : on refait
 * le calcul. Zone ou prix différents => empreinte annulée, commande à
 * refaire. Rien n'est jamais prélevé.
 */
private function staleAuthorizationError(PaymentAuthorization $auth, array $data, string $paymentIntentId, ActionContext $context): ?array
{
    // On ne saute le contrôle que si la zone a réellement été vérifiée
    // à la préparation de CETTE empreinte, avec les règles actuelles.
    if ((string) ($auth->metadata['pricing_engine'] ?? '') === self::PRICING_ENGINE
        && ($auth->metadata['zone_verifiee'] ?? null) === true) {
        return null;
    }

    $calc = $this->computePrice($data);
    $sameAmount = false;
    if ($calc['ok'] && ($calc['zone_verifiee'] ?? false) === true) {
        $plafond = $this->pricing->plafondAchat(
            $data['articles'] ?? [],
            $calc['prix_service'],
            isset($data['budget_achats_cents']) ? Money::fromCents((int) $data['budget_achats_cents']) : null,
        );
        $sameAmount = $plafond['plafond_total']->cents === (int) $auth->amount_authorized_cents;
    }
    if ($sameAmount) {
        return null;
    }

    $cause = match (true) {
        ! $calc['ok'] => (string) ($calc['error'] ?? 'calcul_impossible'),
        ($calc['zone_verifiee'] ?? false) !== true => 'zone_non_verifiee',
        default => 'prix_modifie',
    };

    // Annulation confirmée par Stripe avant de l'annoncer.
    $cancel = ['ok' => false, 'error' => 'exception'];
    try {
        $cancel = $this->stripeGateway->cancelAuthorization($paymentIntentId);
    } catch (Throwable $e) {
        report($e);
    }
    if (($cancel['ok'] ?? false) !== true) {
        $auth->update([
            'orvan_status' => 'annulation_a_verifier',
            'metadata' => (array) $auth->metadata + ['annulation_echec' => (string) ($cancel['error'] ?? 'reponse_incertaine'), 'annulation_cause' => $cause],
        ]);
        $this->signalAuthorizationToCheck($auth, $cause, (string) ($cancel['error'] ?? 'reponse_incertaine'), $context);

        return self::blockedOrderResponse($cause);
    }
    $auth->update(['orvan_status' => 'canceled_pricing_changed']);

    return [
        'ok' => false,
        'error' => 'commande_a_refaire',
        'detail' => match ($cause) {
            'prix_modifie' => 'Le prix a été recalculé avec les vraies distances. Votre carte n’a pas été débitée et l’empreinte est annulée : merci de refaire la commande.',
            'zone_non_verifiee' => 'La zone d’intervention n’a pas pu être vérifiée. Votre carte n’a pas été débitée et l’empreinte est annulée : vous pouvez envoyer la demande sans payer, ORVAN la vérifie.',
            default => ($calc['detail'] ?? 'Cette commande ne peut plus être acceptée telle quelle.').' Votre carte n’a pas été débitée et l’empreinte est annulée.',
        },
        'cause' => $cause,
    ];
}

/** Appelée avant ce contrôle : une empreinte « à vérifier » bloque tout nouvel essai. */
private static function authorizationAwaitsCheck(PaymentAuthorization $auth): bool
{
    return (string) $auth->orvan_status === 'annulation_a_verifier'
        || array_key_exists('annulation_echec', (array) ($auth->metadata ?? []));
}

/** @return array{ok: false, error: string, detail: string, cause: string} */
private static function blockedOrderResponse(string $cause): array
{
    return [
        'ok' => false,
        'error' => 'commande_bloquee',
        'detail' => 'Votre commande n’a pas été enregistrée et aucun montant n’a été prélevé. La réservation bancaire liée à cette commande doit encore être vérifiée par ORVAN. Pour toute question, appelez le [numéro public d'ORVAN].',
        'cause' => $cause,
    ];
}

/** Alerte l'équipe : une empreinte n'a pas pu être annulée avec certitude. */
private function signalAuthorizationToCheck(PaymentAuthorization $auth, string $cause, string $stripeError, ActionContext $context): void
{
    report(new PaymentException('annulation_empreinte_non_confirmee'));
    $adminChatId = $this->adminAlertChannel(); // réglage interne, masqué dans cet extrait
    if ($adminChatId === '') {
        return;
    }
    $body = "⚠️ EMPREINTE À VÉRIFIER\n"
        .'Paiement : '.$auth->stripe_payment_intent_id."\n"
        .'Montant réservé : '.number_format($auth->amount_authorized_cents / 100, 2, ',', ' ')." €\n"
        ."Commande bloquée (cause : {$cause}). L’annulation Stripe n’est pas confirmée ({$stripeError}).\n"
        .'À annuler à la main dans Stripe si elle est encore active.';
    $this->trySendNotification('telegram', $adminChatId, $body, null, $context, null, false);
}
```

## Tests

Les tests passent par la vraie route de commande. `oldAuthorizationWithADifferentAmount()` prépare une empreinte dont le montant ne correspond plus au prix recalculé ; `useStripeWhoseCancellation()` remplace l'annulation du faux Stripe des tests par une réponse en échec ou une exception. Aucun appel réel à Stripe. Le numéro de téléphone du message client et le nom d'un réglage interne sont masqués dans cet extrait.

```php
public function test_a_refused_stripe_cancellation_blocks_the_order_and_flags_the_authorization(): void
{
    $this->useStripeWhoseCancellation(fn () => ['ok' => false, 'error' => 'stripe_timeout']);
    $intent = $this->oldAuthorizationWithADifferentAmount('refus');

    $response = $this->postJson('/api/v1/orders/public/submit', self::FORFAIT + self::CONTACT + ['stripe_payment_intent_id' => $intent], ['X-Idempotency-Key' => 'refus-2']);

    $response->assertJsonPath('ok', false)->assertJsonPath('error', 'commande_bloquee');
    $this->assertNoReleasePromise((string) $response->json('detail'));
    $this->assertSame(0, Mission::count());
    $auth = PaymentAuthorization::where('stripe_payment_intent_id', $intent)->firstOrFail();
    $this->assertSame('annulation_a_verifier', $auth->orvan_status);
    $this->assertSame('stripe_timeout', $auth->metadata['annulation_echec']);
    $this->assertNotSame('canceled', app(FakeStripeGateway::class)->getAuthorization($intent)['status'] ?? null);
    $alerte = OutboundMessage::where('channel', 'telegram')->latest('id')->firstOrFail();
    $this->assertStringContainsString('EMPREINTE À VÉRIFIER', $alerte->body);
    $this->assertStringContainsString($intent, $alerte->body);
}

public function test_a_stripe_exception_during_cancellation_is_treated_as_uncertain(): void
{
    $this->useStripeWhoseCancellation(fn () => throw new RuntimeException('réseau coupé'));
    $intent = $this->oldAuthorizationWithADifferentAmount('exception');

    $response = $this->postJson('/api/v1/orders/public/submit', self::FORFAIT + self::CONTACT + ['stripe_payment_intent_id' => $intent], ['X-Idempotency-Key' => 'exception-2']);

    $response->assertJsonPath('error', 'commande_bloquee');
    $this->assertNoReleasePromise((string) $response->json('detail'));
    $this->assertSame('annulation_a_verifier', PaymentAuthorization::where('stripe_payment_intent_id', $intent)->value('orvan_status'));
    $this->assertSame(0, Mission::count());
}

public function test_a_confirmed_cancellation_is_the_only_case_announced_as_cancelled(): void
{
    $intent = $this->oldAuthorizationWithADifferentAmount('confirme');

    $response = $this->postJson('/api/v1/orders/public/submit', self::FORFAIT + self::CONTACT + ['stripe_payment_intent_id' => $intent], ['X-Idempotency-Key' => 'confirme-2']);

    $response->assertJsonPath('error', 'commande_a_refaire')->assertJsonPath('cause', 'prix_modifie');
    $this->assertStringContainsString('empreinte est annulée', (string) $response->json('detail'));
    $this->assertSame('canceled_pricing_changed', PaymentAuthorization::where('stripe_payment_intent_id', $intent)->value('orvan_status'));
}

private function assertNoReleasePromise(string $detail): void
{
    $this->assertStringNotContainsString('annulée', $detail);
    $this->assertStringNotContainsString('libér', $detail);
    $this->assertStringContainsString('doit encore être vérifiée', $detail);
}
```
