# Ema · Portfolio

Site one-page multilingue (IT · EN · FR) pour **Ema**, studio de design & code basé à Bari.
Un seul fichier : `index.html` (HTML + CSS + JS inline, aucune dépendance de build).

## Liens en ligne

- **Production (Render)** : https://es-studio.onrender.com
- **Miroir GitHub Pages** : https://ericlaitenberger84-cell.github.io/emanuela-portfolio/
- **Repo GitHub** : https://github.com/ericlaitenberger84-cell/emanuela-portfolio

## Structure du site

1. **Hero** — titre *Siti veloci che trasformano i visitatori in clienti* + badge ES
2. **// chi sono** — parcours (anni dietro al bancone)
3. **01 / servizi** — 2 offres : site vitrine Google, site avec prenotazioni
4. **02 / esperienze** — timeline (Ema Bari + école Aulab)
5. **Contact** — tel +39 371 691 3132 · web ema.it

## Identité visuelle

Tirée de la carte de visite :
- Noir `#0a0a0a` · Doré `#c9a24a` · Crème `#ede4cf`
- Inter (corps) + JetBrains Mono (labels tech)
- Logo monogramme ES (SVG inline)

## Modifier le site

### Localement
1. Ouvrir `index.html` dans un éditeur (VS Code, etc.)
2. Éditer textes / couleurs / sections
3. Pour prévisualiser : `python -m http.server 8001` dans ce dossier, puis http://localhost:8001

### Via Claude Code
Rouvrir ce dossier dans Claude Code et décrire la modification (*"change le téléphone par X"*, etc.).

### Pousser en ligne après modif

```bash
git add index.html
git commit -m "message décrivant le changement"
git push
```

Render + GitHub Pages redéploient automatiquement en ~1 minute.

## Système multilingue

Chaque texte traduit porte un attribut `data-i18n="clé"` (ou `data-i18n-html` pour du HTML).
Les 3 dictionnaires (IT / EN / FR) sont en bas du `<script>` dans `index.html`, objet `I18N`.
La langue par défaut est **IT**, persistée dans `localStorage` sous `es_lang`.

Pour ajouter une langue : dupliquer un bloc `it: { ... }` → renommer `de`, `es`, etc. → ajouter un bouton dans `.lang-switch`.

## Licence

Code personnel, pas de licence open-source. Contenu et identité appartiennent à Ema.
