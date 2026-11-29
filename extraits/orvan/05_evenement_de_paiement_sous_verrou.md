# Événement de paiement reçu pendant un prélèvement : on attend, on relit, on n'écrit qu'une fois

- **Produit :** ORVAN Intervention (application de missions de proximité, Laravel / PHP 8)
- **Origine :** `StripeWebhookController.php` et le test `CaptureAndWebhookRaceTest.php` (commit `2f4730b`, 29/11/2026)
- **Ce que ça montre :** quand la banque annonce « paiement réussi » pendant que l'application enregistre encore ce même prélèvement, le traitement attend la fin de l'enregistrement, relit l'état et n'écrit rien en double ; le test lance deux vrais processus sur une vraie base pour le prouver.
- **Exécution :** le traitement de l'événement tourne dans une transaction de base de données (non montrée ici). Le verrou `lockForUpdate` tient donc jusqu'à la fin. La signature Stripe est vérifiée avant, et les événements rejoués sont écartés grâce à leur identifiant.
- **En ligne :** la correction est en production depuis le 29/11/2026. Les commentaires ont reçu leurs accents pour cette publication.
- **Depuis :** le même jour (commit `f0c78af`), le rattrapage utilise des clés anti-doublon fixes, tirées du paiement, au lieu de clés aléatoires. Les événements « carte autorisée » et « remboursement » prennent le même verrou.
- **Pourquoi ce n'est pas la recette :** c'est de la tenue des comptes face aux accès simultanés ; aucun montant, aucune règle de prix et aucune logique de mission n'y apparaît.

## Code

```php
private function handlePaymentSucceeded(array $object): void
{
    $piId = (string) ($object['id'] ?? '');
    if ($piId === '') {
        return;
    }

    // Même verrou que les captures synchrones. Stripe peut envoyer cet
    // événement AVANT que la transaction de la capture synchrone soit terminée
    // (par exemple pendant l'envoi d'une notification) : sans ce verrou, la
    // capture n'était pas encore visible et le webhook l'écrivait une 2e fois,
    // avec une 2e ligne au registre financier (corrigé le 29/11/2026). Avec le
    // verrou, il attend la fin de cette transaction puis relit l'état à jour.
    $auth = PaymentAuthorization::where('stripe_payment_intent_id', $piId)->lockForUpdate()->first();
    if (!$auth) {
        return;
    }

    if ($auth->orvan_status === 'captured' || (int) $auth->amount_captured_cents > 0
        || PaymentCapture::where('payment_authorization_id', $auth->id)->exists()) {
        return; // Déjà enregistrée par le chemin synchrone.
    }

    $amountCents = (int) ($object['amount_received'] ?? $object['amount'] ?? $auth->amount_authorized_cents);
    if ($amountCents <= 0) {
        return;
    }

    PaymentCapture::create([
        'payment_authorization_id' => $auth->id,
        'amount_cents' => $amountCents,
        'strategy' => 'reconciliation_webhook_stripe',
        'idempotency_key' => Str::uuid()->toString(),
        'captured_at' => now(),
    ]);
    $auth->update([
        'amount_captured_cents' => $amountCents,
        'status' => 'succeeded',
        'orvan_status' => 'captured',
        'captured_at' => now(),
    ]);
    FinancialLedgerEntry::create([
        'public_id' => Str::ulid()->toString(),
        'mission_id' => $auth->mission_id,
        'client_id' => $auth->mission?->client_id,
        'event_type' => 'capture_reconciliation_webhook',
        'montant_debours_cents' => 0,
        'montant_frais_service_cents' => $amountCents,
        'idempotency_key' => Str::uuid()->toString(),
        'occurred_at' => now(),
    ]);

    Log::info('stripe_webhook_capture_reconciled', ['payment_intent_id' => $piId, 'amount_cents' => $amountCents]);
}
```

## Test

Le test tourne sur MySQL ou MariaDB, avec de vrais verrous de ligne. Il est ignoré sous SQLite. Les aides `lancer()` et `attendre()` (non montrées) démarrent un processus PHP séparé, qui utilise un faux Stripe, puis récupèrent son résultat. Un processus enregistre un prélèvement et garde sa transaction ouverte 6 secondes ; pendant ce temps, l'événement Stripe signé est envoyé à la vraie route par un second processus. Avant la correction, ce test trouvait 2 prélèvements enregistrés au lieu d'un, à chaque essai. Aucun appel réel à Stripe.

```php
public function test_a_webhook_arriving_during_a_synchronous_capture_waits_and_records_nothing_twice(): void
{
    $admin = User::factory()->admin()->create();
    $mission = Mission::factory()->create();
    $auth = PaymentAuthorization::create([
        'stripe_payment_intent_id' => 'pi_course_capture',
        'mission_id' => $mission->id,
        'amount_authorized_cents' => 3000,
        'currency' => 'EUR',
        'capture_method' => 'manual',
        'status' => 'requires_capture',
        'orvan_status' => 'authorized',
    ]);
    $script = base_path('tests/Support/capture_et_webhook_concurrents.php');

    // La capture part d'abord et garde sa transaction ouverte 6 s après avoir
    // capturé ; le webhook n'est lancé qu'une fois la capture faite, PENDANT ce temps.
    $signal = tempnam(sys_get_temp_dir(), 'capture');
    @unlink($signal);
    $capture = $this->lancer($script, 'capture', 'pi_course_capture', (string) $admin->id, $signal);
    $limite = microtime(true) + 60;
    while (! is_file($signal) && microtime(true) < $limite) {
        usleep(50_000);
    }
    $this->assertFileExists($signal, 'la capture n’a jamais commencé');
    $webhook = $this->lancer($script, 'webhook', 'pi_course_capture', (string) $admin->id, $signal);
    $resCapture = $this->attendre($capture);
    $resWebhook = $this->attendre($webhook);
    @unlink($signal);

    $this->assertTrue($resCapture['resultat']['ok'] ?? false, json_encode($resCapture));
    $this->assertSame(200, $resWebhook['resultat']['status'] ?? null, json_encode($resWebhook));
    // Le webhook a démarré pendant la capture et n'a fini qu'après elle : il a attendu le verrou.
    $this->assertLessThan($resCapture['fin'], $resWebhook['debut']);
    $this->assertGreaterThanOrEqual($resCapture['fin'] - 0.05, $resWebhook['fin']);

    // Une seule capture, aucune ligne de rattrapage au registre.
    $this->assertSame(1, PaymentCapture::where('payment_authorization_id', $auth->id)->count());
    $this->assertSame(0, FinancialLedgerEntry::where('event_type', 'capture_reconciliation_webhook')->count());
    $this->assertSame('captured', $auth->fresh()->orvan_status);
    $this->assertSame(3000, (int) $auth->fresh()->amount_captured_cents);
}
```
