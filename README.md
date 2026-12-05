# Glow by Paris 🏖️

Site vitrine pour la tente bébé pop-up **Glow by Paris** — Édition 2026.

## À propos

Glow by Paris est une tente bébé 4-en-1 innovante avec :
- 🌀 **Ventilateur solaire intégré** (3 vitesses)
- 💦 **Mini piscine splash** intégrée
- ☀️ **Protection UPF 50+**
- ⚡ **Système de pliage ultra-rapide** (10 secondes)
- 🏕️ **4 piquets anti-vent**

## Stack technique

- **React 18** — Interface utilisateur
- **Vite 5** — Build tool et dev server
- **CSS** — Styles modulaires par composant

## Structure du projet

```
src/
├── App.jsx              # Composant principal
├── App.css
├── index.css            # Styles globaux
├── main.jsx             # Point d'entrée
└── components/
    ├── Header/          # Navigation
    ├── Hero/            # Section hero avec lecteur vidéo
    ├── FanFeature/      # Section ventilateur
    ├── TentSection/     # Caractéristiques de la tente
    ├── Testimonials/    # Avis clients
    ├── Contact/         # Formulaire de contact
    └── Footer/          # Pied de page
```

## Installation

```bash
# Cloner le repo
git clone <repo-url>
cd website

# Installer les dépendances
npm install
```

## Développement

```bash
# Lancer le serveur de développement
npm run dev
```

Le site sera accessible sur `http://localhost:5173`

## Build

```bash
# Créer le build de production
npm run build

# Prévisualiser le build
npm run preview
```

## Fonctionnalités du site

### Lecteur vidéo Amazon-style
- Lecture automatique avec autoplay
- Contrôles personnalisés (play/pause, volume, plein écran)
- Barre de progression avec scrubbing tactile
- Playlist de tutoriels avec transition "Up next"
- Support iOS et mobile

### Sections
- **Hero** — Présentation produit avec vidéos tutoriels
- **Fan Feature** — Focus sur le ventilateur solaire
- **Tent Section** — Détails techniques
- **Testimonials** — Avis de parents
- **Contact** — Formulaire de contact

## Assets

Les vidéos et images doivent être placées dans le dossier `public/` :
- `/videos/` — Vidéos tutoriels (MP4)
- `/images/` — Images et posters

## Licence

Propriétaire — Glow by Paris © 2026
