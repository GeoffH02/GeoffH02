<div align="center">

# Hey, moi c'est Geoffrey 👋

### Développeur Full-Stack · React · Node.js · TypeScript

Étudiant à **Epitech Lille** en MSC-PRO, je développe des applications web modernes, des outils métier et des projets autour de l'automatisation.

<br />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Geoffrey%20Hallier-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/geoffrey-hallier-8ab971231/)
[![Email](https://img.shields.io/badge/Email-Me%20contacter-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:geoffrey02@orange.fr)

<br />

![Profile views](https://komarev.com/ghpvc/?username=geoffh02&label=Profile%20views&color=58a6ff&style=flat)

</div>

---

## 👨‍💻 À propos de moi

- 🎓 Étudiant à **Epitech Lille**
- 💼 Développeur Full-Stack, avec une forte appétence pour le front-end
- ⚛️ Je travaille principalement avec **React, TypeScript, Node.js et MongoDB**
- 🚀 J'aime créer des outils utiles, des interfaces propres et des expériences interactives
- 🎮 Je développe aussi des projets autour de **TF2**, de l'automatisation et du trading

---

## 🛠️ Stack principale

<p align="center">
  <img src="https://skillicons.dev/icons?i=react,ts,js,nodejs,express,mongodb,mysql,docker,git,github,linux,nginx,figma&perline=7" />
</p>

### Technologies que j'utilise aussi

<p align="center">
  <img src="https://skillicons.dev/icons?i=nextjs,vite,tailwind,graphql,redis,php,bash,postman,webpack,sass,bootstrap&perline=6" />
</p>

---

# 🚀 Projet principal

## 🎯 TF2 Trading Helper & Steam Sniper Bot

Plateforme complète de trading automatisé autour de **Team Fortress 2**, conçue pour centraliser la surveillance du marché, la gestion de listings, l’analyse de prix, l’automatisation des échanges Steam et le suivi de rentabilité.

Le projet est composé d’une application web d’administration, d’un backend temps réel, de plusieurs bots Steam et de connecteurs vers les services utilisés par la communauté TF2.

<p align="center">
  <img src="https://skillicons.dev/icons?i=react,ts,js,nodejs,express,mongodb,redis,docker,nginx,git&perline=10" />
</p>

---

## 🧩 Architecture

```text
React / Vite Frontend
        ↓
Node.js / Express API
        ↓
MongoDB Database
        ↓
Steam Bots / Backpack.tf WebSocket / Steam APIs
```

- **Frontend :** dashboard React permettant de gérer les listings, les prix, les trades, les alertes et les statistiques.
- **Backend :** API Node.js / Express chargée de la logique métier, de la communication avec les bots et de la centralisation des données.
- **Temps réel :** WebSockets pour suivre les changements de listings et afficher les mises à jour directement dans l’interface.
- **Base de données :** MongoDB pour stocker les objets, listings, utilisateurs, historiques de trades, prix et statistiques.
- **Bots Steam :** automatisation de certaines actions liées aux échanges, à l’inventaire et à la gestion de currency.

---

## 📡 Surveillance du marché

Le bot surveille en temps réel les événements liés aux listings sur Backpack.tf afin d’identifier rapidement les opportunités intéressantes.

- Écoute des créations et modifications de listings via WebSocket.
- Suivi de joueurs et vendeurs spécifiques.
- Détection de changements de prix.
- Comparaison entre plusieurs listings pour identifier les meilleurs prix.
- Recherche d’objets spécifiques selon leurs attributs.
- Gestion de variantes : qualité, killstreak, sheen, killstreaker, spells, paints, parts et craftabilité.

---

## 💰 Analyse des prix et rentabilité

- Conversion entre keys, refined metal et autres currencies.
- Calcul de marges potentielles avant achat ou revente.
- Comparaison entre prix d’achat, prix de vente et prix du marché.
- Détection de buy orders plus intéressantes.
- Suivi des listings concurrents.
- Gestion de prix spécifiques selon les attributs d’un item.
- Historique des prix et suivi de rentabilité.

---

## 🤖 Gestion des bots Steam

- Gestion automatique des trade offers.
- Suivi des offres entrantes et sortantes.
- Historique des échanges.
- Gestion de l’inventaire du bot.
- Gestion de la currency : keys, refined, reclaimed et scrap.
- Système de withdraw réservé aux administrateurs.
- Validation supplémentaire pour les actions sensibles.
- Protection contre les échanges où le bot envoie des objets sans contrepartie.
- Cooldowns et codes de confirmation pour les retraits.

---

## 📊 Dashboard d’administration

- Consultation et gestion des listings.
- Création, édition, archivage et publication de listings.
- Gestion des objets suivis.
- Suivi des buy orders et sell orders.
- Tableau de bord des profits.
- Historique des trades.
- Filtres avancés par item, qualité, attributs ou vendeur.
- Système d’alertes pour les opportunités détectées.
- Gestion de listes de vendeurs ou traders surveillés.
- Interface dédiée aux items avec spells, paints et killstreaks.

---

## 🛡️ Sécurité et fiabilité

- Vérification des utilisateurs autorisés.
- Liste blanche pour certaines opérations.
- Vérification de la valeur des échanges.
- Limitation des écarts de prix acceptés.
- Cooldowns sur les actions sensibles.
- Confirmation par code pour les retraits.
- Logs détaillés des actions du bot.
- Historique des échanges et des erreurs.
- Séparation entre les objets de trading et la currency.

---

## 🧠 Compétences mises en œuvre

- Architecture full-stack avec React, Node.js et MongoDB.
- Communication temps réel avec WebSocket.
- Intégration d’APIs externes.
- Gestion d’inventaires et d’échanges automatisés.
- Logique métier complexe autour de la valorisation d’objets.
- Sécurité d’actions sensibles.
- Création d’interfaces d’administration.
- Gestion de données temps réel et historiques.
- Déploiement et gestion d’un serveur Linux.

---

## 🌍 Autres projets

### Portfolio interactif Lille

Portfolio expérimental avec une animation inspirée de GTA, incluant une navigation 3D vers Lille.

**Stack :** React · Vite · CesiumJS · CSS

> Animation de caméra, interface immersive, loader personnalisé et design inspiré de GTA V.

---

## 📊 Statistiques GitHub

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=geoffh02&show_icons=true&theme=github_dark&hide_border=true&include_all_commits=true&count_private=true" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs?username=geoffh02&layout=compact&theme=github_dark&hide_border=true" />
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=geoffh02&theme=github-dark-blue&hide_border=true" />
</p>

---

<p align="center">
  <i>“Build useful things, learn constantly, improve every day.”</i>
</p>
