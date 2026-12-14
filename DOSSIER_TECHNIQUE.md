# Dossier technique public : Martha, ORVAN et le site ÉMET

**Auteur :** Sasha Bellalou, ÉMET Analytics. Il est architecte de systèmes logiciels pilotés par des agents IA.
**Date :** le 29 novembre 2026.
**Le code :** celui de Martha et celui d'ORVAN restent privés. Ce dossier donne des **preuves vérifiables sans le code** : des notes publiques que chacun peut relancer, et des mesures internes qu'on refait devant vous.

---

## 1. En bref
| | Martha | ORVAN | Site ÉMET |
|---|---|---|---|
| **Ce que c'est** | une application de gestion d'entreprise pilotée par agents IA | une plateforme de services en ligne | le site du studio |
| **En ligne** | https://martha.emet-analytics.com | https://orvan-intervention.fr | https://emet-analytics.com |
| **Code de l'application** | environ 133 000 lignes de TypeScript pour le moteur ; environ 299 000 avec l'interface et les tests (comptage du 13/12/2026) | environ 41 500 lignes (application Laravel, comptage du 14/12/2026) | 26 804 lignes (application Laravel) |
| **Tests** | 4 056 tests automatiques, 0 échec, au bilan du 13/12/2026 | 1 056 tests automatiques : 1 055 réussis, 1 ignoré, 0 échec, au bilan du 14/12/2026 | 214 méthodes de test écrites |
| **Historique** | 1 818 commits depuis le 19/08/2026 | 202 commits (dépôt Laravel) | 88 commits |

## 2. La méthode
Sasha conçoit l'architecture et fixe les règles. Des agents IA écrivent le code. Rien ne part en ligne sans contrôle.

```mermaid
flowchart LR
    V[Vision et architecture<br/>Sasha] --> C[Cerveau<br/>plan, priorités, règles]
    C --> E1[Exécutant 1<br/>code]
    C --> E2[Exécutant 2<br/>code ou contenu]
    E1 --> K[Contrôleur indépendant<br/>2e lecture]
    E2 --> K
    K -->|refus| C
    K -->|accord| T[Tests automatiques<br/>et vérification des fichiers]
    T --> H[Validation humaine<br/>Sasha]
    H --> P[Mise en ligne contrôlée<br/>avec retour arrière prêt]
    P --> M[Mémoire écrite<br/>leçons, règles, état]
    M --> C
```

1. **La vision :** Sasha décide de ce qu'on construit et des règles qu'on ne franchit jamais.
2. **Les agents :** un « cerveau » planifie. Des exécutants (plusieurs IA de code) livrent par petits lots. Un comité de trois IA débat des grandes décisions, par écrit.
3. **Le contrôle :** chaque lot est relu par un **second agent, différent de celui qui a écrit**, avant toute mise en ligne. Exemple daté : le 26/11, cette 2e lecture a trouvé 3 blocages que la 1re avait manqués.
4. **La vérification :**
   - des tests automatiques à chaque lot ;
   - pour Martha, une vérification des contrats (1 023 schémas) ;
   - la comparaison des fichiers par empreinte SHA-256 au moment de la mise en ligne ;
   - un contrôle « fumée » juste après.
5. **La mémoire :** les décisions sont écrites. Pour Martha, il y a 132 décisions d'architecture numérotées. Chaque nouvel agent repart de ces fichiers, pas de souvenirs.

## 3. L'architecture de chaque produit (relevée dans le code)

### 3.1 Martha
```mermaid
flowchart TB
    U[Navigateur de l'utilisateur] -->|HTTPS| X[Proxy HTTPS<br/>en-têtes de sécurité]
    X --> A[Application Martha<br/>TypeScript, conteneur en lecture seule]
    A --> DB[(PostgreSQL<br/>séparation par client, RLS)]
    A --> G[Passerelle des modèles d'IA<br/>budget plafonné par exécution]
    G --> P1[Exécutant]
    P1 --> P2[Contrôleur<br/>seule la réponse relue s'affiche]
    A --> Q[Porte des effets externes<br/>validation humaine, pas de doublon]
    Q --> S[Services tiers<br/>e-mail, téléphone, connecteurs]
    A --> N[Navigateur piloté<br/>isolé, sortie filtrée]
    A --> O[File de sortie fiable<br/>envois garantis, reprise après panne]
```
- **Le noyau :** par exemple les devis, les factures, les stocks, la fabrication, la préparation de la paie et de la comptabilité, la conformité, le registre d'agents, la mémoire, la politique de risque et les preuves.
- **L'interface :** 491 routes et 418 gestes d'interface recensés et contrôlés par un test d'inventaire (13/12/2026).
- **Les agents :** chaque agent a une identité, une liste d'outils autorisés et un budget. La paire exécutant et contrôleur (« Pulsar ») ne montre que la réponse relue.

### 3.2 ORVAN
```mermaid
flowchart TB
    U[Client ou intervenant] -->|HTTPS| CF[Réseau de diffusion<br/>protection en façade]
    CF --> L[Application Laravel<br/>domaines métier séparés]
    L --> DB[(Base de données<br/>83 modèles)]
    L --> F[Domaine Finance<br/>empreinte, capture plafonnée,<br/>registre qui ne s'efface pas]
    L --> AI[Assistant IA<br/>garde-fou : aucun débit<br/>si le prix est incertain]
    L --> D[Calcul des distances<br/>données IGN]
    L --> PDF[Factures PDF<br/>suivi par lien sécurisé]
    L --> AP[Demandes d'approbation<br/>et décisions tracées]
```
- **Les domaines :** les missions, les clients, les intervenants, l'affectation, le planning, la finance, les documents, la communication, la téléphonie, le marketing, la surveillance, les droits et l'agent IA, entre autres.

### 3.3 Site ÉMET
```mermaid
flowchart TB
    U[Visiteur] -->|HTTPS| W[Hébergement séparé<br/>propre au site]
    W --> L[Application Laravel]
    L --> DB[(Base propre au site<br/>aucune donnée partagée avec Martha ni ORVAN)]
    L --> DG[Diagnostic en 3 minutes<br/>calculé dans le navigateur,<br/>rien n'est envoyé]
    L --> AS[Assistant ÉMET]
    L --> FO[Formulaires de demande<br/>sans paiement en ligne]
```

## 4. Les protections en place, et où se trouve la preuve
| Protection | Comment c'est fait | La preuve (montrée sur demande) |
|---|---|---|
| **Séparation des données** | Martha : la base active la sécurité par ligne (RLS) table par table (21 activations dans 4 migrations), et chaque donnée est rattachée à son client. Le site ÉMET a sa propre base et son propre hébergement, sans rien de commun avec Martha ni ORVAN. | les migrations SQL de Martha ; le README du site ÉMET |
| **Validation humaine des actions sensibles** | Martha : toute action vers l'extérieur (e-mail, appel, paiement, connecteur) passe par une « porte des effets ». Elle applique une politique de risque, demande une validation humaine pour les actions sensibles et empêche les doublons. En démonstration, ces effets restent désactivés. ORVAN : des demandes et des décisions d'approbation enregistrées, et un assistant IA qui ne débite jamais si le prix est incertain. | les modules de la porte des effets et de la file de travail humaine ; les modèles d'approbation d'ORVAN |
| **Contrôleur indépendant** | Dans le produit : le contrôleur relit chaque réponse de l'exécutant, et le brouillon n'est jamais montré. Dans la méthode : une 2e lecture par un autre agent avant chaque mise en ligne. | le module de conversation de Martha ; les rapports de relecture datés |
| **Journaux qui ne s'effacent pas** | ORVAN : le registre financier, les événements d'audit et les droits accordés ne peuvent qu'être complétés, jamais modifiés ni effacés. | le comportement « ajout seulement » des modèles d'ORVAN |
| **Retour arrière** | Martha : avant chaque mise en ligne, on garde l'image précédente et on sauvegarde la base. Le retour arrière prend environ 10 secondes, selon une procédure écrite à l'avance. ORVAN : une sauvegarde automatique deux fois par jour, copiée hors du serveur, avec un script qui la vérifie. | les scripts et procédures de mise en ligne ; les scripts de sauvegarde |
| **Vérification des fichiers à chaque mise en ligne** | Martha : l'image déployée est identifiée par son empreinte SHA-256, puis un contrôle « fumée » est fait juste après. ORVAN : des scripts de contrôle comparent les fichiers par empreinte SHA-256. ÉMET : une procédure écrite fait la même chose, en comparant les fichiers à ceux de la production. | les scripts de contrôle de mise en ligne ; les procédures écrites |
| **Durcissement du serveur** | Martha tourne dans un conteneur au système de fichiers **en lecture seule**, sans privilèges supplémentaires (`cap_drop`, `no-new-privileges`). | le fichier de déploiement de production |
| **Dépendances surveillées** | un audit des dépendances (`npm audit`, `composer audit`) à chaque mise à jour. Martha : **0 alerte** au 29/11. | la commande, relancée devant vous |

## 5. Les mesures internes (le 29/11/2026)
**La méthode de comptage :** toutes les lignes des fichiers suivis par Git (`git grep -c ''`), sans les dépendances tierces (`node_modules`, `vendor`) ni les fichiers de verrouillage. Les tests sont comptés à part.

| Mesure | Martha | ORVAN | Site ÉMET |
|---|---|---|---|
| Lignes d'application | environ 133 000 (410 fichiers TypeScript du moteur) ; environ 299 000 avec l'interface et les tests | environ 41 500 | 26 804 |
| Lignes de tests | environ 107 000 (825 fichiers) | environ 24 000 (159 fichiers) | 5 080 (31 fichiers) |
| Dernier bilan de la suite complète | 4 028 réussis sur 4 056, 28 ignorés, 0 échec (13/12) | 1 055 réussis sur 1 056, 1 ignoré, 0 échec (14/12) | non publié pour l'instant |
| Modules | 491 routes, 418 gestes d'interface | 83 modèles de données | — |
| Décisions d'architecture écrites | 132 | — | — |
| Commits | 1 818 (depuis le 19/08/2026) | 202 (dépôt Laravel) | 88 |
| Audit des dépendances de production | 0 alerte (npm) | 0 alerte (Composer et npm, 29/11, après mise à jour) | 0 critique, 0 élevée (Composer, 29/11) |

**Comment le revérifier :** le code est privé, mais la mesure est vérifiable. En partage d'écran, Sasha relance devant vous les mêmes commandes (`git grep -c ''`, `npm test` ou `php artisan test`, `npm audit`, `composer audit`) sur le code de la version en ligne.

## 6. Les notes extérieures (services publics, que vous pouvez relancer vous-même)
| Site | securityheaders.com | Mozilla HTTP Observatory | SSL Labs |
|---|---|---|---|
| Martha | A (29/11) | B+, 80/100 (29/11) | A (29/11) |
| ORVAN | A (29/11) | B, 75/100 (29/11) | **A+** (29/11) |
| Site ÉMET | **A+** (29/11) | **A+**, 115/100, 12 tests sur 12 (29/11) | **A+** (29/11) |


**Lighthouse (mobile, page d'accueil, 29/11) :** ORVAN et site ÉMET : accessibilité 100, bonnes pratiques 100, référencement 100. Martha : accessibilité 100. La performance n'est pas publiée : elle sera remesurée sur une machine au calme.

**Pour relancer les mesures :**
- **securityheaders.com :** `https://securityheaders.com/?q=` suivi de l'adresse du site ;
- **Mozilla HTTP Observatory :** `https://developer.mozilla.org/en-US/observatory/analyze?host=` suivi du nom du site ;
- **SSL Labs :** `https://www.ssllabs.com/ssltest/analyze.html?d=` suivi du nom du site.

**Ce qui reste à faire pour atteindre A+ partout (au 29/11) :**
- **Martha :** prochaine étape, ajouter l'en-tête HSTS.
- **ORVAN :** prochaine étape, passer la politique de sécurité du contenu (CSP) du mode test au mode bloquant ; ensuite, sortir les scripts écrits dans les pages, page par page.

Ce tableau sera mis à jour, avec la date, à chaque nouvelle mesure.

## 7. Ce que ce dossier ne dit pas
- Martha n'est **pas finie**. Elle est en production et en développement actif ; plusieurs connecteurs sont encore en bac à sable ou en lecture seule.
- ORVAN est d'abord une **preuve technique**. Aucun chiffre d'affaires n'est publié.
- **Le test de charge n'a pas encore de résultat publiable.** Un premier essai a été mené le 29/11 sur une copie locale d'ORVAN et du site ÉMET, sur un PC portable déjà occupé par d'autres travaux. L'essai n'est pas concluant : la machine de test a atteint sa limite avant qu'on puisse mesurer celle des sites. La mesure sérieuse se fera sur un serveur de test semblable à la production, avec le générateur de charge sur une autre machine. Martha n'a pas été testée (il faut Docker).

- Les notes extérieures mesurent la configuration visible du site. Ce n'est pas un audit de sécurité complet.
