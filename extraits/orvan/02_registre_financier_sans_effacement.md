# Registre financier : on ajoute, on ne modifie ni n'efface

- **Produit :** ORVAN Intervention (application de missions de proximité, Laravel / PHP 8)
- **Origine :** `FinancialLedgerEntry.php` (commit `bfc1d54`, 03/08/2026), `FinanceService.php` (commit `b8216ec`, 19/10/2026) et le test `FinanceServiceTest.php` (commit `241e77a`, 05/10/2026)
- **Ce que ça montre :** chaque mouvement d'argent est écrit une seule fois dans un registre ; le modèle refuse de modifier ou de supprimer une ligne déjà écrite, et un même événement rejoué ne crée pas de doublon.
- **Exécution :** comme pour le prélèvement, l'écriture passe par le bus d'actions, dans une transaction de base de données (non montrée ici).
- **Pourquoi ce n'est pas la recette :** un registre en ajout seul est une pratique comptable connue ; l'extrait ne montre ni les montants, ni les règles de facturation, ni la logique des missions.

## Le modèle refuse toute modification

```php
protected static function booted(): void
{
    static::updating(fn () => throw new \LogicException('financial_ledger_is_append_only'));
    static::deleting(fn () => throw new \LogicException('financial_ledger_is_append_only'));
}
```

## Écriture idempotente

```php
/**
 * Enregistre une entrée dans le registre financier append-only.
 */
private function recordLedgerEntryInternal(
    ?string $missionId,
    ?string $clientId,
    ?string $workerId,
    string $eventType,
    ?int $montantDeboursCents = null,
    ?int $montantFraisServiceCents = null,
    ?string $correlationId = null,
    ?string $idempotencyKey = null,
    ?array $payload = null,
): FinancialLedgerEntry {
    $idempotencyKey = $idempotencyKey ?? Str::uuid()->toString();

    // Vérifier l'idempotence
    $existing = FinancialLedgerEntry::where('idempotency_key', $idempotencyKey)->first();
    if ($existing) {
        return $existing;
    }

    $entry = FinancialLedgerEntry::create([
        'public_id' => Str::ulid()->toString(),
        'mission_id' => $missionId,
        'client_id' => $clientId,
        'worker_id' => $workerId,
        'event_type' => $eventType,
        'montant_debours_cents' => $montantDeboursCents,
        'montant_frais_service_cents' => $montantFraisServiceCents,
        'correlation_id' => $correlationId,
        'idempotency_key' => $idempotencyKey,
        'payload' => $payload,
        'occurred_at' => now(),
    ]);

    return $entry;
}
```

## Test

```php
public function test_ledger_is_idempotent_and_append_only(): void
{
    $context = $this->ctx('ledger-action-a');
    $first = $this->service->recordLedgerEntry(null, null, null, 'prelevement_stripe',
        10000, 300, 'cor-ledger', 'ledger-1', ['safe' => true], $context);
    $second = $this->service->recordLedgerEntry(null, null, null, 'prelevement_stripe',
        10000, 300, 'cor-ledger', 'ledger-1', ['safe' => true], $this->ctx('ledger-action-b'));

    $this->assertSame($first->id, $second->id);
    $this->assertSame(1, FinancialLedgerEntry::count());
    $this->expectException(\LogicException::class);
    $first->update(['event_type' => 'altered']);
}
```
