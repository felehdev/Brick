# 🧱 Brick - Micro Framework MVC PHP

## 🏛️ À propos

Un micro framework MVC développé initialement pour un cabinet d'architecture en 2015, maintenant refondu avec PHP 8 et MySQL 8 dans le but de servir de **ressource pédagogique pour les débutants** souhaitant comprendre les bases d'un framework MVC en appliquant les bonnes pratiques modernes (Doc, Clean Code, PSR, Docker, tests, etc.)

---

## 🧱 Stack technique

| Composant   | Version |
| ----------- | ------- |
| PHP         | 8.x     |
| MySQL       | 8.x     |
| Serveur web | Apache  |

---

## 🛠️ Fonctionnalités clés

- Routing avec `.htaccess` (`mod_rewrite`)
- Contrôleurs simples avec gestion des actions
- Vues HTML séparées (pas de moteur de template)
- Modèles de base pour requêtes SQL

---

## 🚀 Installation

### Prérequis

- PHP 8.2
- MySQL 8
- Apache (avec `mod_rewrite` activé)

### Étapes

1. Cloner ce dépôt :
   ```bash
   git clone git@github.com:felehdev/Brick.git
   cd Brick
   docker-compose up -d
   ```

### ⚠️ Avertissement

Ce projet est publié à des fins éducatives uniquement.
Je ne recommande pas son utilisation en production dans sa version actuelle.
Je décline toute responsabilité en cas de problème lié à son déploiement en environnement réel.
