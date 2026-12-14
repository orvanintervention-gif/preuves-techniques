# Preuves techniques : Martha, ORVAN et le site ÉMET

**Sasha Bellalou** : architecte de systèmes logiciels pilotés par des agents IA, fondateur d'[ÉMET Analytics](https://emet-analytics.com).

Le code de Martha et celui d'ORVAN sont **privés**. Ce dépôt n'en contient que quelques extraits choisis (voir la partie 5). Il rassemble les **preuves vérifiables** :
- des notes de sécurité publiques, que **vous pouvez relancer vous-même** en un clic ;
- l'architecture et les protections de chaque produit ;
- des mesures internes datées, que je relance devant vous en partage d'écran si vous le demandez.

## 1. Vérifiez vous-même (un clic par ligne)

| Site | securityheaders.com | Mozilla HTTP Observatory | SSL Labs |
|---|---|---|---|
| **Site ÉMET** · [emet-analytics.com](https://emet-analytics.com) | [relancer](https://securityheaders.com/?q=https%3A%2F%2Femet-analytics.com&followRedirects=on) | [relancer](https://developer.mozilla.org/en-US/observatory/analyze?host=emet-analytics.com) | [relancer](https://www.ssllabs.com/ssltest/analyze.html?d=emet-analytics.com) |
| **ORVAN** · [orvan-intervention.fr](https://orvan-intervention.fr) | [relancer](https://securityheaders.com/?q=https%3A%2F%2Forvan-intervention.fr&followRedirects=on) | [relancer](https://developer.mozilla.org/en-US/observatory/analyze?host=orvan-intervention.fr) | [relancer](https://www.ssllabs.com/ssltest/analyze.html?d=orvan-intervention.fr) |
| **Martha** · [martha.emet-analytics.com](https://martha.emet-analytics.com) | [relancer](https://securityheaders.com/?q=https%3A%2F%2Fmartha.emet-analytics.com&followRedirects=on) | [relancer](https://developer.mozilla.org/en-US/observatory/analyze?host=martha.emet-analytics.com) | [relancer](https://www.ssllabs.com/ssltest/analyze.html?d=martha.emet-analytics.com) |

**Les notes relevées le 29/11/2026 :**

| Site | securityheaders | Observatory | SSL Labs |
|---|---|---|---|
| Site ÉMET | **A+** | **A+** (115/100) | **A+** |
| ORVAN | A | B (75/100) | **A+** |
| Martha | A | B+ (80/100) | A |

Je publie les notes telles qu'elles sont, y compris celles qui ne sont pas encore au maximum. Ce qui reste à faire est expliqué dans [HISTORIQUE_DES_NOTES.md](HISTORIQUE_DES_NOTES.md). Si votre mesure donne un résultat différent du mien, c'est la vôtre qui compte : elle est plus récente.

## 2. Les trois produits en bref

| | Martha | ORVAN | Site ÉMET |
|---|---|---|---|
| **Ce que c'est** | une application de gestion d'entreprise pilotée par agents IA : devis, factures, stocks, RH, conformité | une plateforme d'interventions en ligne : prix calculé, commande guidée, paiement protégé, factures | le site du studio, avec les chiffres vérifiables d'ORVAN |
| **Lignes d'application** | environ 133 000 (moteur TypeScript) ; environ 299 000 avec interface et tests | environ 41 500 (Laravel, 14/12/2026) | 26 804 (Laravel) |
| **Tests** | 4 056 tests automatiques, 0 échec (13/12/2026) | 1 056 tests : 1 055 réussis, 1 ignoré, 0 échec (14/12/2026) | 214 méthodes de test écrites |
| **Usage réel** | en production depuis septembre 2026, dernière mise en ligne le 13/12/2026 | en ligne depuis le 08/10/2026, en usage réel | en ligne |

Tout le détail (méthode, schémas d'architecture, protections, façon de compter) se trouve dans [DOSSIER_TECHNIQUE.md](DOSSIER_TECHNIQUE.md).

## 3. Ce qui ne se vérifie pas de l'extérieur, et comment je le prouve
Le nombre de lignes et de tests ne se vérifie pas sans le code, qui reste privé. Je propose donc une **vérification en direct** : en partage d'écran, je relance devant vous les mêmes commandes (`git grep -c ''`, `npm test` ou `php artisan test`, `npm audit`, `composer audit`) sur le code de la version en ligne. Vous voyez le résultat s'afficher, sans que le code vous soit remis.

## 4. La méthode
Je conçois l'architecture et je fixe les règles. Des agents IA écrivent le code. Un agent différent relit chaque lot. Rien ne part en ligne sans tests, sans cette 2<sup>e</sup> lecture et sans retour arrière prêt. Le détail est dans la partie 2 du [dossier technique](DOSSIER_TECHNIQUE.md).

## 5. Du vrai code, avec ses tests

**Nouveau (14/12/2026) : le code complet du site ÉMET est public** : https://github.com/orvanintervention-gif/emet-analytics-public (Laravel 13, PHP 8.3, 337 tests automatiques, 0 échec).
Quelques extraits réels d'ORVAN et du site ÉMET, choisis pour montrer la qualité : le paiement qui ne prélève jamais deux fois, le registre financier qui ne s'efface pas, le refus de débiter quand le prix est incertain, une validation stricte des données. → **[Voir les extraits](extraits/README.md)**

## Contact
Sasha Bellalou · contact@emet-analytics.com · [emet-analytics.com](https://emet-analytics.com)

*Les textes sont publiés sous licence [CC BY 4.0](LICENSE). Les extraits de code du dossier `extraits/` sont sous « tous droits réservés » ([voir leur licence](extraits/LICENSE)). Les marques Martha, ORVAN et ÉMET ne sont couvertes par aucune de ces licences.*
