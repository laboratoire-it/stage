# stage.leit.bi

Page statique d'informations pour les stagiaires (stage EPFL 2026, Laboratoire École Informatique).

- Aucun build : tout est dans `index.html` (HTML, CSS et JS inline).
- Déploiement Cloudflare Pages : framework « None », commande de build vide, dossier de sortie `/`.
- Les infos à modifier (lien Maps, horaires, téléphone, e-mail) sont directement dans `index.html`.
- Onglets Programme / Lieu / Contact / Présentation / Portfolios des stagiaires. Lien direct vers un onglet : `/#lieu`, `/#contact`, `/#presentation`, `/#portfolios`.
- Page `/bonus` (`bonus.html`) : onglet API (API gratuites à tester, OpenBeta, 3 liens de théorie MDN et un défi portfolio). Lien direct : `/bonus#api`.
- Mode sombre disponible via le bouton en haut à droite (clair par défaut, choix mémorisé).

## Fichiers

| Fichier | Rôle |
| --- | --- |
| `logo-epfl.svg` | Logo EPFL officiel (rouge #FF0000) |
| `favicon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Icône fusée |
| `og.png` | Aperçu affiché quand le lien est partagé (WhatsApp, Teams, etc.) |
| `presentation.pdf`, `presentation-apercu.jpg` | Présentation du stage (à remplacer par la dernière version) |
| `linux-intro.pdf`, `linux-intro-apercu.jpg` | Présentation « Introduction à Linux » (onglet Présentation) |
| `bonus.html` | Page Bonus (onglet API) |
| `site.webmanifest` | Ajout à l'écran d'accueil |
