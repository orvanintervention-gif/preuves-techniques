# Prélèvement plafonné à l'empreinte, jamais deux fois

- **Produit :** ORVAN Intervention (application de missions de proximité, Laravel / PHP 8)
- **Origine :** `FinanceService.php` (commit `b8216ec`, 19/10/2026) et son test `FinanceServiceTest.php` (commit `241e77a`, 05/10/2026)
- **Ce que ça montre :** le client n'est jamais prélevé plus que la somme qu'il a autorisée, ni deux fois pour la même mission, même si la demande arrive deux fois.
- **Exécution :** cette méthode est toujours appelée par le bus d'actions de l'application, qui l'exécute dans une transaction de base de données (non montrée ici). Le verrou `lockForUpdate` tient donc jusqu'à la fin.
- **Pourquoi ce n'est pas la recette :** c'est la règle de sécurité autour du paiement, pas le calcul du prix : le montant arrive déjà calculé, et la façon de le calculer n'apparaît nulle part.

## Code

```php
/**
 * Capture un montant sur l'autorisation (idempotent via idempotency_key).
 */
private function capturePaymentInternal(
    string $paymentIntentId,
    int $amountCents,
    string $strategy = 'ticket_reel',
    string $correlationId = '',
    array $breakdown = [],
): PaymentCapture {
    $idempotencyKey = $breakdown['idempotency_key'] ?? Str::uuid()->toString();

    // Vérifier l'idempotence
    $existing = PaymentCapture::where('idempotency_key', $idempotencyKey)->first();
    if ($existing) {
        return $existing;
    }

    $auth = PaymentAuthorization::where('stripe_payment_intent_id', $paymentIntentId)->lockForUpdate()->firstOrFail();
    if ($auth->amount_captured_cents > 0 || $auth->orvan_status === 'captured') {
        throw new PaymentException('authorization_already_captured');
    }

    $requestedAmount = $amountCents;
    $amountCents = min($amountCents, $auth->amount_authorized_cents);

    $captureResult = $this->stripeGateway->capturePayment(
        $paymentIntentId,
        $amountCents,
    );

    if (! $captureResult['ok']) {
        throw new PaymentException(
            'capture_failed',
            ['stripe_error' => $captureResult['error'] ?? 'unknown'],
        );
    }

    $capped = $requestedAmount > $auth->amount_authorized_cents;

    $capture = PaymentCapture::create([
        'payment_authorization_id' => $auth->id,
        'amount_cents' => $amountCents,
        'strategy' => $strategy,
        'breakdown_purchase_cents' => $breakdown['purchase'] ?? 0,
        'breakdown_fee_cents' => $breakdown['fee'] ?? 0,
        'breakdown_service_cents' => $breakdown['service'] ?? 0,
        'capped_to_authorization' => $capped,
        'uncapped_amount_cents' => $capped ? $requestedAmount : null,
        'idempotency_key' => $idempotencyKey,
        'correlation_id' => $correlationId ?: null,
        'captured_at' => now(),
    ]);

    $auth->update([
        'amount_captured_cents' => $amountCents,
        'status' => 'succeeded',
        'orvan_status' => 'captured',
        'captured_at' => now(),
    ]);

    return $capture;
}
```

## Tests

Les tests utilisent un faux Stripe (aucun appel réel). `ctx()` crée une action confirmée par un administrateur.

```php
public function test_capture_is_capped_and_idempotent_without_double_charge(): void
{
    $mission = Mission::factory()->create();
    $prepared = $this->service->prepareAuthorization(5000, 'EUR', 'cap-ref', $this->ctx('prepare-cap'));
    $auth = $this->service->confirmAndAttachAuthorization($mission->id, $prepared->stripe_payment_intent_id,
        5000, 'EUR', $this->ctx('attach-cap'));
    $first = $this->service->capturePayment($auth->stripe_payment_intent_id, 6000, 'ticket_reel', '',
        ['idempotency_key' => 'same-capture'], $this->ctx('cap-a'));
    $second = $this->service->capturePayment($auth->stripe_payment_intent_id, 6000, 'ticket_reel', '',
        ['idempotency_key' => 'same-capture'], $this->ctx('cap-b'));

    $this->assertSame(5000, $first->amount_cents);
    $this->assertTrue($first->capped_to_authorization);
    $this->assertSame(6000, $first->uncapped_amount_cents);
    $this->assertSame($first->id, $second->id);
    $this->assertSame(1, PaymentCapture::count());
}

public function test_second_distinct_capture_is_refused(): void
{
    $mission = Mission::factory()->create();
    $prepared = $this->service->prepareAuthorization(5000, 'EUR', 'double-ref', $this->ctx('prepare-double'));
    $auth = $this->service->confirmAndAttachAuthorization($mission->id, $prepared->stripe_payment_intent_id,
        5000, 'EUR', $this->ctx('attach-double'));
    $this->service->capturePayment($auth->stripe_payment_intent_id, 3000, 'prix_connu', '',
        ['idempotency_key' => 'first'], $this->ctx('first-action'));
    $this->expectException(PaymentException::class);
    $this->service->capturePayment($auth->stripe_payment_intent_id, 1000, 'prix_connu', '',
        ['idempotency_key' => 'second'], $this->ctx('second-action'));
}
```
