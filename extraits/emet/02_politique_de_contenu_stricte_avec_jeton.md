# Extrait 2 : une politique de contenu stricte, avec un jeton à usage unique et 'strict-dynamic'

- **Produit :** site ÉMET Analytics (Laravel 13, PHP 8).
- **Fichiers d'origine :** `SecurityHeaders.php` (commit `e84eb3d`, 29/11/2026) et `SecurityHeadersTest.php`, extrait (commit `e637392`, 29/11/2026).
- **Ce que ça montre :** chaque script du site porte un jeton à usage unique, et la politique utilise `'strict-dynamic'`. Les navigateurs récents n'exécutent donc que nos scripts et ceux qu'ils ajoutent eux-mêmes (la mesure d'audience, après accord) : aucune liste d'adresses ne peut servir de contournement. La liste de secours, pour les navigateurs anciens, ne contient que les services réellement configurés. Les tests le vérifient : ils refusent tout script sans jeton et tout gestionnaire d'événement écrit dans le HTML. Les styles gardent `'unsafe-inline'`, un compromis courant, visible dans l'en-tête public.
- **Pourquoi ce n'est pas la recette :** ce sont des bonnes pratiques publiques (CSP stricte recommandée par Google et l'OWASP). Ces en-têtes sont de toute façon lisibles par n'importe quel visiteur. Rien ici ne touche au métier, au Lab ni aux démonstrations.

**Ce qui n'est pas montré :**
- `X-Frame-Options: SAMEORIGIN` est posé par un autre middleware, qui n'est pas montré ici.
- Le widget du diagnostic envoie lui-même `frame-ancestors *`, parce qu'il est fait pour être intégré chez des partenaires. Le middleware le détecte et le garde.
- Le test des gabarits ignore `welcome.blade.php`, la page d'accueil laissée par Laravel, qu'aucune adresse n'affiche.
- **Le mode test :** le commentaire du code (« 0 alerte sur 35 pages ») parle de la version précédente, qui avait déjà le jeton. L'ajout de `'strict-dynamic'` est passé directement en mode bloquant, après une vérification de 13 pages en local et de 11 pages en ligne.

Extrait nettoyé : une adresse a été retirée de la liste des pages testées. Le code du middleware est montré tel qu'il tourne en ligne. Vérification après la mise en ligne du 29/11 à 16 h 32 : Mozilla HTTP Observatory, A+ (115 points, 12 tests sur 12).

## Le code

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\View;
use Symfony\Component\HttpFoundation\Response;

/**
 * En-têtes de sécurité des pages (audit du 29/11) : pas de devinette du type de fichier, référent réduit,
 * caméra, micro et position refusés, et une politique de contenu (CSP) stricte.
 * La CSP a d'abord tourné en mode test (« Report-Only ») : 0 alerte sur 35 pages en ligne le 29/11 ; elle bloque depuis.
 * Scripts : chaque balise <script> du site porte un jeton à usage unique ($cspNonce) et la CSP utilise 'strict-dynamic'.
 * Seuls nos scripts portant le jeton, et ceux qu'ils ajoutent eux-mêmes (mesure d'audience après accord), s'exécutent ;
 * les navigateurs récents ignorent alors toute liste d'adresses. La liste de secours, pour les navigateurs anciens,
 * ne contient que les services réellement configurés.
 * Le widget du diagnostic garde « frame-ancestors * » : il est fait pour être intégré chez les partenaires.
 * HSTS et le passage forcé en HTTPS sont réglés dans la configuration du serveur web, pour couvrir aussi les fichiers statiques.
 */
class SecurityHeaders
{
    /** false : mode test (Report-Only) ; true : la CSP bloque réellement. */
    public const ENFORCE_CSP = true;

    public function handle(Request $request, Closure $next): Response
    {
        $nonce = base64_encode(random_bytes(18));
        View::share('cspNonce', $nonce);

        $response = $next($request);
        $headers = $response->headers;

        foreach ([
            'X-Content-Type-Options' => 'nosniff',
            'Referrer-Policy' => 'strict-origin-when-cross-origin',
            'Permissions-Policy' => 'camera=(), microphone=(), geolocation=(), payment=(), usb=()',
        ] as $name => $value) {
            if (! $headers->has($name)) {
                $headers->set($name, $value);
            }
        }

        $embeddable = str_contains((string) $headers->get('Content-Security-Policy'), 'frame-ancestors *');
        $headers->set(self::ENFORCE_CSP ? 'Content-Security-Policy' : 'Content-Security-Policy-Report-Only', self::policy($nonce, $embeddable));

        return $response;
    }

    public static function policy(string $nonce, bool $embeddable = false, bool $enforce = self::ENFORCE_CSP): string
    {
        // Mesure d'audience et publicité : chargées seulement après accord du visiteur, et seulement si un identifiant est configuré.
        $analytics = filled(config('emet.tracking.google_analytics_id'));
        $ads = filled(config('emet.tracking.google_ads_id'));
        $meta = filled(config('emet.tracking.meta_pixel_id'));
        $google = $analytics || $ads;

        $scriptHosts = [
            ...($google ? ['https://www.googletagmanager.com'] : []),
            ...($ads ? ['https://www.googleadservices.com', 'https://googleads.g.doubleclick.net'] : []),
            ...($meta ? ['https://connect.facebook.net'] : []),
        ];
        // Images et envois de mesures : ces adresses ne peuvent pas exécuter de script.
        $dataHosts = [
            ...($google ? ['https://www.googletagmanager.com', 'https://*.google-analytics.com', 'https://*.analytics.google.com', 'https://*.g.doubleclick.net', 'https://www.google.com'] : []),
            ...($ads ? ['https://www.googleadservices.com', 'https://googleads.g.doubleclick.net', 'https://*.doubleclick.net'] : []),
            ...($meta ? ['https://www.facebook.com', 'https://connect.facebook.net'] : []),
        ];
        $frameHosts = [
            ...($google ? ['https://www.googletagmanager.com'] : []),
            ...($ads ? ['https://td.doubleclick.net'] : []),
        ];

        $sources = static fn (string $base, array $hosts): string => trim($base.' '.implode(' ', array_unique($hosts)));

        return implode('; ', array_filter([
            "default-src 'self'",
            $sources("script-src 'self' 'nonce-".$nonce."' 'strict-dynamic'", $scriptHosts),
            "style-src 'self' 'unsafe-inline'",
            $sources("img-src 'self' data:", $dataHosts),
            "font-src 'self' data:",
            $sources("connect-src 'self'", $dataHosts),
            "media-src 'self'",
            $sources("frame-src 'self'", $frameHosts),
            "object-src 'none'",
            "base-uri 'self'",
            "form-action 'self'",
            'frame-ancestors '.($embeddable ? '*' : "'self'"),
            // Ignorée par les navigateurs en mode test : on ne l'ajoute qu'en mode bloquant.
            $enforce ? 'upgrade-insecure-requests' : null,
        ]));
    }
}
```

## Ses tests (extrait)

```php
    public function test_scripts_need_the_nonce_and_only_configured_services_are_allowed(): void
    {
        config(['emet.tracking' => ['google_analytics_id' => null, 'google_ads_id' => null, 'google_ads_conversion_label' => null, 'meta_pixel_id' => null]]);
        $none = SecurityHeaders::policy('abc', false, true);
        $this->assertMatchesRegularExpression("/script-src 'self' 'nonce-abc' 'strict-dynamic'; /", $none);
        foreach (['googletagmanager', 'doubleclick', 'googleadservices', 'google-analytics', 'facebook'] as $host) {
            $this->assertStringNotContainsString($host, $none, $host);
        }

        config(['emet.tracking.google_analytics_id' => 'G-TEST', 'emet.tracking.meta_pixel_id' => '123']);
        $policy = SecurityHeaders::policy('abc', false, true);
        preg_match("/script-src ([^;]+)/", $policy, $script);
        $this->assertSame("'self' 'nonce-abc' 'strict-dynamic' https://www.googletagmanager.com https://connect.facebook.net", $script[1]);
        $this->assertStringNotContainsString('googleadservices', $policy);
        $this->assertStringNotContainsString('td.doubleclick.net', $policy);
        $this->assertStringContainsString('https://*.google-analytics.com', $policy);

        config(['emet.tracking.google_ads_id' => 'AW-TEST']);
        $withAds = SecurityHeaders::policy('abc', false, true);
        $this->assertStringContainsString('https://www.googleadservices.com', $withAds);
        $this->assertStringContainsString('https://td.doubleclick.net', $withAds);
    }

    public function test_every_script_tag_on_a_rendered_page_carries_the_nonce_of_its_policy(): void
    {
        foreach (['/', '/tarifs', '/lab', '/lab/a-vos-couleurs'] as $url) {
            $response = $this->get($url)->assertOk();
            preg_match("/'nonce-([^']+)'/", (string) $response->headers->get($this->cspHeaderName()), $nonce);
            preg_match_all('/<script\b([^>]*)>/i', (string) $response->getContent(), $tags);
            $this->assertNotEmpty($tags[1], $url);
            foreach ($tags[1] as $attributes) {
                if (str_contains($attributes, 'type="application/')) {
                    continue;
                }
                $this->assertStringContainsString('nonce="'.$nonce[1].'"', $attributes, $url);
            }
        }
    }

    public function test_no_page_relies_on_inline_scripts_or_inline_event_handlers(): void
    {
        $files = new \RecursiveIteratorIterator(new \RecursiveDirectoryIterator(resource_path('views')));
        foreach ($files as $file) {
            if (! str_ends_with($file->getFilename(), '.blade.php') || str_ends_with($file->getPathname(), 'welcome.blade.php')) {
                continue;
            }
            $source = (string) file_get_contents($file->getPathname());
            $this->assertDoesNotMatchRegularExpression('/<[^>]*\son[a-z]+\s*=/i', $source, $file->getPathname());
            $this->assertStringNotContainsString('javascript:', $source, $file->getPathname());
            preg_match_all('/<script\b([^>]*)>/i', $source, $tags);
            foreach ($tags[1] as $attributes) {
                $this->assertMatchesRegularExpression('/type="application\/(ld\+)?json"|nonce="\{\{ \$cspNonce/', $attributes, $file->getPathname());
            }
        }
    }
```
