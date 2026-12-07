# Reviz Ninon - PWA

## Test local
La caméra exige HTTPS ou localhost. Sur PC : `python -m http.server 8080`, puis ouvrir http://localhost:8080.

## Test mobile recommandé
1. Décompresser le dossier dans un dépôt GitHub.
2. Activer GitHub Pages dans Settings > Pages.
3. Ouvrir l’adresse HTTPS sur Android/Chrome.
4. Menu Chrome > Ajouter à l’écran d’accueil.
5. Passer en Mode parent, saisir le chapitre, puis toucher « Prendre des photos ».

## OCR
L’OCR utilise Tesseract.js en français et nécessite Internet au premier chargement. Le texte reconnu reste modifiable avant validation. Les photos et le cours restent dans le navigateur.

## Limites V1
- Le générateur intelligent de dates/définitions/quiz n’est pas encore branché à un modèle IA.
- Les PDF sont sélectionnables mais cette V1 OCR traite les images.
- Le stockage est local à l’appareil.
