# ⚡ Bashira x Gede — Brawl Stars Team Tracker

Dashboard d'analytics pour le suivi des performances d'équipe en Brawl Stars compétitif. Données synchronisées en temps réel depuis Google Sheets.

![HTML](https://img.shields.io/badge/HTML-Single%20File-e34c26?logo=html5&logoColor=white)
![Brawl Stars](https://img.shields.io/badge/Brawl%20Stars-Analytics-blue)
![License](https://img.shields.io/badge/License-Private-red)

---

## 🎮 Fonctionnalités

| Module | Description |
|--------|-------------|
| **Teams** | Classement des équipes par winrate, PR, games, sets |
| **Players** | Stats individuelles par joueur avec picks et winrate |
| **Maps** | Analytics par map avec top brawlers et pick rate |
| **Modes** | Filtres par mode : Gem Grab, Brawl Ball, Hot Zone, Bounty, Knockout, Heist |
| **Périodes** | Filtres temporels : 5J, 15J, 30J ou ALL |

## ⚙️ Stack

- **Single-file HTML** — aucun build, aucune dépendance serveur
- **Google Sheets** comme backend (sync automatique via JSONP)
- **Brawlify CDN** pour les icônes de brawlers
- **Fonts** : Chakra Petch, Sora, JetBrains Mono

## 🚀 Déploiement

### GitHub Pages

1. Fork ou clone ce repo
2. Va dans **Settings → Pages**
3. Source : branche `main`, dossier `/ (root)`
4. Le site est live sur `https://<pseudo>.github.io/<repo>/`

### Local

Ouvre simplement `index.html` dans un navigateur.

## 📊 Source de données

Les données sont lues depuis un Google Sheet public via JSONP. Format des colonnes :

| Colonnes | Description |
|----------|-------------|
| A-B | Noms des équipes |
| C-D | Résultats (Win/Loss) |
| E | Mode de jeu |
| G | Nom de la map |
| H | Date du match |
| J-L / M-O | Joueurs team 1 / team 2 |
| P-R / S-U | Brawlers team 1 / team 2 |
| V-X / Y-AA | Tags joueurs |
| AB | Match de PR (true/false) |

---

> **Bashira x Gede** — Built for competitive Brawl Stars team tracking.
