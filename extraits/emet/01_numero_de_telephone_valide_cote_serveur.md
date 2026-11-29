# Extrait : un numéro de téléphone validé et normalisé côté serveur (site ÉMET)

- **Produit :** site ÉMET Analytics (PHP 8, Laravel).
- **Le code :** c'est celui qui tourne en ligne (fichier `PhoneNumber.php`, commit `6e17607`, 25/11/2026).
- **Le test :** il a été **réécrit pour ce dépôt public**, sous forme de test unitaire. Il reprend les cas du test de production, adaptés, mais il ne montre pas le formulaire qui l'utilise. Les numéros des exemples sont fictifs.
- **Ce que ça montre :** une fonction pure, documentée par des exemples, qui accepte 10 formes de numéros valides et refuse 11 formes invalides, avec un test pour chaque cas.
- **Pourquoi ce n'est pas la recette :** c'est un savoir-faire général (la norme E.164 est publique). L'extrait ne dit rien de nos règles métier, de nos prix ni de nos démonstrations.

## Le code

```php
<?php

namespace App\Support;

/**
 * Numéro de téléphone saisi sur le site : validé et normalisé côté serveur au format international (E.164).
 *
 * Accepté :
 * - format français : « 06 12 34 56 78 », « 06.12.34.56.78 », « 0612345678 » → +33612345678 ;
 * - « +33 6 12 34 56 78 », « +33 (0)6 12 34 56 78 », « 0033 6 12 34 56 78 » → +33612345678 ;
 * - international : « +44 20 7946 0958 », « 0044 20 7946 0958 » → +442079460958.
 *
 * Refusé : lettres (« injoignable »), numéro français qui n'a pas 10 chiffres, numéro sans indicatif
 * qui ne commence pas par 0, numéro international de moins de 8 ou de plus de 15 chiffres.
 */
class PhoneNumber
{
    public static function normalize(mixed $value): ?string
    {
        if (! is_string($value)) {
            return null;
        }

        // Séparateurs admis : espaces (y compris insécables), points, tirets, barres obliques, parenthèses.
        $compact = preg_replace('/[\s\x{00A0}\x{202F}.\-\/()]+/u', '', trim($value));

        if ($compact === null || $compact === '' || preg_match('/^\+?\d+$/', $compact) !== 1) {
            return null;
        }

        if (str_starts_with($compact, '00')) {
            $compact = '+'.substr($compact, 2);
        }

        // France : « +33 (0)6… » s'écrit aussi avec le 0 national entre parenthèses.
        if (preg_match('/^\+330([1-9]\d{8})$/', $compact, $parts) === 1) {
            return '+33'.$parts[1];
        }

        if (preg_match('/^0([1-9]\d{8})$/', $compact, $parts) === 1) {
            return '+33'.$parts[1];
        }

        if (str_starts_with($compact, '+33')) {
            return preg_match('/^\+33[1-9]\d{8}$/', $compact) === 1 ? $compact : null;
        }

        // Autres pays : indicatif puis numéro, 8 à 15 chiffres au total (norme E.164).
        return preg_match('/^\+[1-9]\d{7,14}$/', $compact) === 1 ? $compact : null;
    }
}
```

## Son test (réécrit pour ce dépôt, avec les cas de production adaptés)

```php
<?php

namespace Tests\Unit;

use App\Support\PhoneNumber;
use PHPUnit\Framework\Attributes\DataProvider;
use PHPUnit\Framework\TestCase;

class PhoneNumberTest extends TestCase
{
    /** @return array<string, array{string, string}> */
    public static function validPhones(): array
    {
        return [
            'mobile collé' => ['0612345678', '+33612345678'],
            'mobile avec espaces' => ['06 12 34 56 78', '+33612345678'],
            'avec points' => ['04.94.00.00.00', '+33494000000'],
            'avec tirets' => ['06-12-34-56-78', '+33612345678'],
            '+33' => ['+33 6 12 34 56 78', '+33612345678'],
            '+33 (0)' => ['+33 (0)6 12 34 56 78', '+33612345678'],
            '0033' => ['0033 6 12 34 56 78', '+33612345678'],
            'Royaume-Uni (numéro fictif officiel)' => ['+44 20 7946 0958', '+442079460958'],
            'Belgique en 00' => ['0032 2 000 00 00', '+3220000000'],
            'Suisse' => ['+41 21 000 00 00', '+41210000000'],
        ];
    }

    #[DataProvider('validPhones')]
    public function test_a_valid_phone_is_normalized_to_e164(string $typed, string $expected): void
    {
        $this->assertSame($expected, PhoneNumber::normalize($typed));
    }

    /** @return array<string, array{mixed}> */
    public static function invalidPhones(): array
    {
        return [
            'lettres' => ['injoignable'],
            'trop court' => ['06 12 34'],
            'trop long' => ['06 12 34 56 78 9'],
            'sans 0 ni indicatif' => ['612345678'],
            '+33 trop court' => ['+33 6 12 34 56'],
            'indicatif seul' => ['+33'],
            'international trop court' => ['+44 123'],
            'international trop long' => ['+44 1234 5678 9012 345'],
            'lettres mêlées' => ['06 12 AB 56 78'],
            'deux +' => ['++33612345678'],
            'pas une chaîne' => [612345678],
        ];
    }

    #[DataProvider('invalidPhones')]
    public function test_an_invalid_phone_is_refused(mixed $typed): void
    {
        $this->assertNull(PhoneNumber::normalize($typed));
    }
}
```
