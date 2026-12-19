# Pâtisserie Ourtane — Catalogue Officiel

Site vitrine bilingue (Français / العربية avec support RTL) de la **Pâtisserie Ourtane**.

## Structure du projet

```text
.
├── .nojekyll
├── index.html
├── README.md
├── pages/
│   ├── gateaux-anniversaire.html
│   ├── mariage-ceremonies.html
│   ├── pastillas-marocaines.html
│   ├── patisseries-traditionnelles.html
│   └── produit.html
└── assets/
    ├── css/
    │   └── styles.css
    ├── js/
    │   ├── app.js
    │   ├── i18n-ar.js
    │   └── products.js
    └── images/
        ├── banners/
        ├── categories/
        ├── logo/
        └── products/
```

## Déploiement sur GitHub Pages

1. Importez **tout le contenu** de ce dossier directement à la racine de votre dépôt GitHub (de sorte que `index.html`, `.nojekyll`, `pages/` et `assets/` soient à la racine du dépôt).
2. Dans **Settings → Pages** sur GitHub, sélectionnez la branche principale (`main`) et le dossier `/ (root)`.
3. Enregistrez : le site sera accessible via votre URL GitHub Pages.
