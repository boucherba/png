# PNGResize

Outil en français pour redimensionner des images PNG, inspiré de SVGConvert. Tout se passe dans le navigateur, sans installation, serveur ni dépendance externe.

## Utilisation

1. Importe un fichier PNG fixe, glisse-le dans la zone de dépôt ou colle un PNG depuis le presse-papiers.
2. Choisis la largeur et la hauteur en pixels, un pourcentage ou un format prédéfini.
3. Verrouille les proportions pour éviter toute déformation. Les formats prédéfinis déverrouillent les dimensions pour permettre un format de sortie précis.
4. Si nécessaire, ajuste le placement : contenir (sans déformation), couvrir (recadrage) ou étirer. Tu peux conserver la transparence ou ajouter une couleur de fond et une marge.
5. Choisis le rendu lissé ou les pixels nets (pixel art).
6. Compare l'original et le résultat dans l'aperçu. Le poids affiché est celui du PNG réellement encodé par le navigateur.
7. Télécharge le résultat, nommé automatiquement `nom-largeurxhauteur.png`.

### Limites

- Entrée : PNG fixe (hors APNG), 40 Mio maximum, 16 384 px par côté et 64 mégapixels.
- Sortie : 1 à 8 192 px par côté, 32 mégapixels maximum.
- Le navigateur réencode le PNG : les métadonnées et certains profils colorimétriques peuvent changer ou disparaître. Le poids résultant n'est pas garanti inférieur à l'original.
- L'agrandissement ne reconstitue pas les détails. Le damier d'aperçu n'est pas imprimé dans l'image.
- Le navigateur utilise une mémoire proportionnelle à la taille de l'image. Les très grandes images peuvent échouer sur les appareils disposant de peu de mémoire.

## Publication sur GitHub Pages

1. Crée un dépôt GitHub nommé `png` (public pour un usage gratuit de GitHub Pages).
2. Décompresse l'archive et place `index.html`, `README.md` et `.nojekyll` à la racine du dépôt, sur la branche `main`.
3. Dans **Settings > Pages**, sélectionne **Deploy from a branch**, puis `main` et `/ (root)`, et clique sur **Save**.
4. Une fois la publication terminée, ouvre `https://<ton-pseudo>.github.io/png/`.

Le projet fonctionne également en ouvrant directement `index.html` dans un navigateur moderne.
