# Arduino Uno — Cours de révision

Page web pédagogique **autonome** (un seul fichier HTML) destinée à des stagiaires **grands débutants** en Arduino Uno, dans le cadre de la formation **Médiateur Numérique**.

Elle reprend, pas à pas, les montages fondamentaux — du clignotement d'une LED jusqu'à l'écran LCD — avec, pour chaque exercice, le **branchement exact** et le **code complet commenté**, puis un **quiz de fin** évalué avec compte rendu PDF nominatif.

Système de design **« Obsidienne & Or »** · contraste visé **WCAG AAA** · lisible en mode clair **et** sombre, y compris pour les malvoyants.

---

## Aperçu

- **Fichier :** `cours-arduino-uno.html`
- **Type :** page web statique, autonome, à ouvrir dans n'importe quel navigateur moderne
- **Public :** stagiaires Médiateur Numérique, premiers pas avec Arduino Uno
- **Langue :** français

---

## Contenu de la page

| # | Section | Ce qu'on y trouve |
|---|---------|-------------------|
| — | **Qu'est-ce qu'Arduino Uno ?** | Rappel simple, vocabulaire de survie, 6 exemples concrets du quotidien, rappel « comment téléverser » |
| 01 | **Faire clignoter une LED** | Le grand classique : broche 13 + résistance 220 Ω |
| 02 | **Deux LED en alternance** | Broches 12 et 13, masse commune |
| 03 | **Signal SOS (morse)** | Introduction aux fonctions maison avec `flash()` |
| 04 | **Feu de circulation simple** | 3 LED (rouge / orange / vert) sur broches 8-9-10 |
| 05 | **Feu avec bouton piéton** | Bouton sur broche 2 en `INPUT_PULLUP`, lecture avec `digitalRead()` |
| 06 | **Écrire sur un écran LCD** | Module LCD 16×2 en **I2C** (4 fils : 5V, GND, SDA→A4, SCL→A5) |
| — | **Fiche mémo** | Les points clés à retenir |
| — | **Quiz de fin** | Évaluation notée + compte rendu PDF |

Chaque leçon suit la même trame rassurante : **objectif → matériel → schéma de branchement → tableau des branchements (code couleur) → code complet → explication ligne à ligne → petit défi**.

---

## Le quiz de fin

Reprend le système habituel d'évaluation, en trois écrans :

1. **Accueil nominatif (verrouillé).** Le quiz reste verrouillé 🔒 tant que le stagiaire n'a pas saisi son prénom, qui figurera sur le compte rendu.
2. **Questions.** 15 questions à choix unique couvrant les 6 leçons, avec **correction immédiate** après chaque réponse (bonne réponse en vert ✓, erreur en rouge ✗, explication). Les options se verrouillent une fois répondu ; la question suivante ne se débloque qu'après réponse.
3. **Résultat.** Score sur 15, pourcentage, badge **Réussi / À revoir** avec **seuil de réussite à 70 % (11/15)**, puis génération d'un **compte rendu PDF nominatif** (via jsPDF) à remettre au formateur.

> **Confidentialité :** tout est calculé et généré **localement dans le navigateur**. Aucune donnée n'est envoyée ni stockée sur un serveur.

---

## Accessibilité et lisibilité

- **Police Atkinson Hyperlegible** (conçue pour la basse vision) pour tout le texte courant.
- **Contraste renforcé** (objectif WCAG AAA) en mode clair comme en mode sombre.
- **Réglage de la taille du texte** dans la barre du haut : **A− / A / A+ / A++** (préférence mémorisée). La page s'ouvre sur une taille standard, réductible d'un clic.
- **Bascule clair / sombre** ☀/☾ (suit la préférence du système au premier chargement, puis mémorise le choix).
- Navigation **au clavier** avec focus visible net, lien d'évitement (« Aller au contenu »).
- Respect de la préférence système **« animations réduites »**.
- **Responsive** : lisible du grand écran au mobile.

---

## Fonctionnalités interactives

- Boutons **« Copier »** sur chaque bloc de code.
- **Coloration syntaxique** Arduino/C++ maison (sans dépendance externe).
- **Barre de progression** de lecture et bouton **retour en haut**.
- Schémas de branchement en **SVG** qui s'adaptent au thème clair/sombre.

---

## Technologies

- **HTML5 / CSS3** (variables CSS, deux thèmes)
- **Bootstrap 5.3.0** (mise en page responsive, `data-bs-theme`)
- **JavaScript** natif (aucun framework)
- **jsPDF 2.5.1** (génération du compte rendu du quiz)
- Polices : **Playfair Display** (titres), **Atkinson Hyperlegible** (texte), **JetBrains Mono** (code)

### Dépendances chargées via CDN

Au chargement de la page, le navigateur récupère depuis Internet : Bootstrap, les polices Google Fonts et jsPDF. **Une connexion Internet est donc nécessaire** pour l'affichage complet et pour le téléchargement du compte rendu PDF. Pour un usage 100 % hors-ligne, ces ressources peuvent être embarquées directement dans le fichier (sur demande).

---

## Utilisation

1. Récupérer le fichier `index.html`.
2. Double-cliquer dessus pour l'ouvrir dans un navigateur (Chrome, Firefox, Edge, Safari…).

Aucune installation, aucun serveur, aucune compilation.

### Mise en ligne (optionnel)

Le fichier étant autonome, il peut être hébergé tel quel : intranet du centre, GitHub Pages, Netlify, ou tout hébergement statique. Il suffit de déposer le fichier.

---

## Matériel évoqué dans le cours

- 1 carte **Arduino Uno** + câble USB
- Des **LED** (rouge, orange, verte…)
- Des **résistances 220 Ω** (une par LED)
- 1 **bouton poussoir**
- 1 **écran LCD 16×2 avec platine I2C**
- 1 **plaque d'essai** (breadboard) + fils

> L'IDE Arduino (pour téléverser) et la bibliothèque **LiquidCrystal I2C** (leçon 6) sont rappelés dans la page.

---

## Personnalisation

- **Nombre de questions / seuil de réussite :** modifiables dans le script du quiz (tableau `QUESTIONS` et calcul du seuil, réglé à 70 %).
- **Textes, durées des `delay()`, broches :** directement dans le HTML de chaque leçon.
- **Couleurs / thème :** via les variables CSS `--gold`, `--bg`, `--text`, etc., en tête de la feuille de style.

---

## Note technique — méthode CTR-05

La page a été construite puis enrichie en **ajout uniquement** (méthodologie **CTR-05** : le code existant reste inchangé, les évolutions se font par ajout de blocs). Le quiz et le bouton **A−** ont notamment été ajoutés sans modifier le code des leçons.

---

## Licence / usage

Support pédagogique interne — **Formation Médiateur Numérique**.
