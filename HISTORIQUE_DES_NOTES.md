# Historique des notes de sécurité publiques

Chaque ligne est une mesure datée, faite avec les services publics cités dans le [README](README.md). J'ajoute une ligne à chaque changement, sans effacer les anciennes.

## Site ÉMET (emet-analytics.com)
| Date | securityheaders | Observatory | SSL Labs | Ce qui a changé |
|---|---|---|---|---|
| 29/11/2026, avant corrections | D | D (30/100) | A | point de départ |
| 29/11/2026, après corrections | **A+** | **A+** (115/100, 12 tests sur 12) | **A+** | en-têtes de sécurité complets, politique de contenu stricte, HSTS |

## ORVAN (orvan-intervention.fr)
| Date | securityheaders | Observatory | SSL Labs | Ce qui a changé |
|---|---|---|---|---|
| 29/11/2026, avant corrections | B | D (35/100) | B | point de départ |
| 29/11/2026, après corrections | A | B (75/100) | B | en-têtes de sécurité ajoutés, CSP en mode test |
| 29/11/2026, après réglage TLS | A | B (75/100) | **A+** | anciennes versions de TLS (1.0 et 1.1) refusées |

**La suite prévue :**
- **prochaine étape :** la CSP passe du mode test au mode bloquant, après des parcours complets sans aucune alerte ;
- **ensuite :** les scripts écrits directement dans les pages seront déplacés dans des fichiers à part, page par page.

## Martha (martha.emet-analytics.com)
| Date | securityheaders | Observatory | SSL Labs | Ce qui a changé |
|---|---|---|---|---|
| 29/11/2026 | A | B+ (80/100, 11 tests sur 12) | A | première mesure publique |

**La suite prévue :** prochaine étape, ajouter l'en-tête HSTS. Les autres protections sont déjà en place : politique de contenu stricte, protection contre l'affichage dans un cadre, TLS 1.2 et 1.3 seulement.

---
*Ces notes mesurent la configuration visible des sites. Ce n'est pas un audit de sécurité complet.*
