# Extraits de code réels

Ce dossier montre **du vrai code**, tiré des applications en ligne, avec **ses tests**. Le but : que vous puissiez juger la qualité par vous-même.

| Extrait | Produit | Ce que ça montre |
|---|---|---|
| [Prélèvement plafonné, jamais deux fois](orvan/01_prelevement_plafonne_jamais_deux_fois.md) | ORVAN | On ne prélève jamais plus que la somme autorisée par le client, ni deux fois pour la même mission, même si la demande arrive en double. |
| [Registre financier sans effacement](orvan/02_registre_financier_sans_effacement.md) | ORVAN | Chaque mouvement d'argent est écrit une seule fois. Le modèle refuse toute modification ou suppression, et un événement rejoué ne crée pas de doublon. |
| [Aucun débit si le prix est incertain](orvan/03_aucun_debit_si_le_prix_est_incertain.md) | ORVAN | Si le prix ne se reconfirme pas, la réservation bancaire est annulée. Si la banque ne confirme pas l'annulation, la commande est bloquée, sans fausse promesse au client, et l'équipe est alertée. |
| [Un seul point de passage pour chaque action](orvan/04_un_seul_point_de_passage_pour_chaque_action.md) | ORVAN | Chaque action (paiement, mission, message) passe par la même porte : permission refusée par défaut, confirmation, clé anti-doublon, transaction. Une trace d'audit est écrite même en cas de refus. |
| [Événement de paiement sous verrou](orvan/05_evenement_de_paiement_sous_verrou.md) | ORVAN | Quand la banque annonce « paiement réussi » pendant un prélèvement en cours, l'application attend, relit et n'écrit jamais en double. C'est prouvé par un test à deux processus réels. |
| [Numéro de téléphone validé côté serveur](emet/01_numero_de_telephone_valide_cote_serveur.md) | Site ÉMET | Une fonction pure, documentée, avec 21 cas de test (10 acceptés, 11 refusés). |
| [Politique de contenu stricte avec jeton](emet/02_politique_de_contenu_stricte_avec_jeton.md) | Site ÉMET | Chaque script porte un jeton à usage unique, avec `'strict-dynamic'`. Les tests refusent tout script sans jeton. La note Observatory est A+ (115/100). |

**Les règles suivies pour chaque extrait :**
- le code est celui qui tourne en ligne. Seuls quelques éléments sont masqués (un réglage interne, un numéro de téléphone, une adresse d'administration), et c'est signalé dans chaque fichier ;
- chaque extrait a été relu par un contrôleur indépendant avant publication : aucun secret, aucune faille ouverte ;
- le calcul des prix, la mise en relation et l'intelligence artificielle d'ORVAN ne sont pas montrés ;
- le code de Martha reste privé.

**Licence :** tous droits réservés (voir [LICENSE](LICENSE)). Ce code est montré à titre de preuve. Il ne peut pas être réutilisé.
