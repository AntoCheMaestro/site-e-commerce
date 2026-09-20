# Boutique de démonstration

Un site e-commerce statique en HTML, CSS et JavaScript sans framework, dont la
direction visuelle est inspirée de Nike.

En ligne : https://antoninche.github.io/site-e-commerce/

Projet de démonstration, sans affiliation avec Nike. Aucun paiement réel n'est
effectué : le tunnel de commande est simulé.

## Ce que fait le site

- Accueil avec sélection de produits et collections
- Catalogue avec recherche, tri (prix, nom) et filtres cumulables (genre,
  catégorie, badge), les filtres actifs restant affichés sous forme de puces
- Fiche produit avec choix de taille
- Panier persistant en `localStorage` : quantités, suppression, calcul du
  sous-total et de la livraison
- Page de paiement simulée, avec validation native des champs HTML

## Organisation du code

Le catalogue vit dans `docs/js/data.js`, séparé du rendu : ajouter un produit ne
demande de toucher à aucune autre partie du code. Toute la logique — rendu des
pages, filtres, panier, tunnel de paiement — est dans `docs/js/app.js`, chargé
par les cinq pages.

Les images produits pointent vers des URL externes plutôt que d'être versionnées
dans le dépôt.

Le site est servi depuis `docs/` pour être publiable sur GitHub Pages sans
configuration.

## À nettoyer

`js/home.js`, `js/products.js`, `js/utils.js` et `js/cart.js` ne sont chargés par
aucune page : ce sont des restes d'une découpe en modules abandonnée. `cart.js`
est vide et `utils.js` utilise une clé `localStorage` différente de celle
d'`app.js`.
