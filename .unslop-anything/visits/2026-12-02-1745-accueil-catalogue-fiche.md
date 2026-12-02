# Visite unslop-anything — 2 décembre 2026

Portée : accueil (`/`), catalogue (`/catalogue`), fiche produit (`/product/$slug`), page d'erreur serveur.
Mode : `review` (lecture seule), puis deux corrections sans risque dans la même PR.
Skill : unslop-anything 3.4.1 (commit 3f34aa6), détecteur lancé avec `--platform web` sur `src/`.

**Verdict : site sain sur le fond. La passe « polish » de la PR #49 a déjà retiré l'essentiel. Restent des promesses à vérifier sur la fiche produit et des composants morts remplis de chiffres inventés.**

## Non vérifié
- Le site en ligne n'a pas pu être affiché (réseau bloqué depuis l'environnement d'analyse) : pas de capture à 375 / 768 / 1280 px, pas de test en sombre ni à 200 %.
- Performance : non profilée.
- Pas de build lancé.

## Constats, du plus grave au moins grave

| # | Constat | Où | Gravité | Action |
|---|---|---|---|---|
| 1 | Chaque fiche affiche les mêmes promesses : « Produit certifié CE, traçabilité garantie », « Livraison sous 24-48h », « Retour sous 14 jours », « Support pro dédié ». Si une seule est fausse pour un produit, c'est une allégation trompeuse sur du matériel médical. | `src/routes/product.$slug.tsx:143-146` | Élevée | **À demander** : confirmer chaque promesse, ou la lier à un champ du produit (ex. `ce_marked`). |
| 2 | Composants non utilisés mais remplis de chiffres non mesurés : « 1 400+ clients pros », « −22 % », « 24/24 villes », « 2500+ références ». Un futur ajout les remettrait en ligne. | `components/marketing/B2BBanner.tsx`, `HowItWorks.tsx`, `MedicalPlusCard.tsx`, `BrandStory.tsx`, `layout/MegaMenu.tsx`, `common/FloatingWhatsApp.tsx` | Moyenne | **À demander** : les supprimer. |
| 3 | Page d'erreur serveur en anglais (« Something went wrong ») sur un site français. | `src/lib/error-page.ts` | Moyenne | ✅ Corrigé : en français, avec le numéro WhatsApp. |
| 4 | Aucune prise en compte du réglage « réduire les animations » (18 animations / transitions). | `src/styles.css` | Faible | ✅ Corrigé : règle globale `prefers-reduced-motion`. |
| 5 | Icône « étincelles » (Sparkles) sur le bouton « Voir tous les résultats » du conseiller. Code typique d'un site généré. | `components/ecommerce/MedicalProductFinder.tsx:167` | Faible | Remplacer par une flèche. |
| 6 | Emoji 🎉 dans le mini-panier, survol qui agrandit les cartes produit. | `MiniCart.tsx:62`, `ProductCard.tsx:30-49` | Faible | Optionnel. |
| 7 | Comptes de démonstration (« +216 55 555 555 », KPI admin « +12.4 % », garantie Omron fictive) dans l'espace client et l'admin. | `routes/account.*`, `routes/admin.index.tsx` | Faible tant que ces pages ne sont pas publiques | À brancher sur les vraies données avant ouverture. |

Ce qui va bien : l'accueil sert une seule tâche (commander sur WhatsApp), sans chiffres ni avis inventés ; le catalogue distingue bien chargement, erreur, vide et « aucun résultat pour ces filtres ».

Faux positifs écartés : `tracked-caps-label` et `transition-all` surtout dans `components/ui` (bibliothèque shadcn), `focus-removed` sur des champs internes de shadcn qui gardent un anneau de focus parent.

## Score
Non noté sur 24 : la grille demande l'écran rendu, qu'on n'a pas pu afficher.
