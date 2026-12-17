# Cours2Révision — site vitrine

Site vitrine one-page pour l'offre de service **Cours2Révision** : transformer le cours
PowerPoint d'un formateur / d'une école en site de révision interactif (cours, QCM corrigés,
examens blancs chronométrés, flashcards, corrigés reliés aux diapositives).

- **En ligne :** https://h1x4x.github.io/cours2revision/
- **Démo du produit :** https://h1x4x.github.io/reseau-pro-m104/
- **Tarifs :** Essentiel 990 MAD · Pack Examen Pro 1 990 MAD · École / Centre 3 490 MAD
- **Paiement :** virement bancaire, RIB `007815000749870030036390` (acompte 50 %)
- **Contact / devis :** laazizhabib7@gmail.com (boutons `mailto:` préremplis selon la formule)

## Fichiers

```
index.html        Site vitrine complet (CSS et JS inclus, aucune dépendance)
assets/           Captures de la démo Réseau Pro
PROSPECTION.md    Kit de prospection : cibles, e-mails, DM, relances, objections
sitemap.xml       Pour les moteurs de recherche
robots.txt
```

## Modifier le contact ou le RIB

Tout est dans le bloc `<script>` en bas de `index.html` (`email` et `rib`), ainsi que dans
les liens `mailto:` du HTML. Après modification :

```bash
git add -A && git commit -m "Mise à jour" && git push
```

GitHub Pages republie automatiquement le site en une minute.
