## Pour chaque technologie utilisée, la citer, expliquer son intérêt, justifier son choix et donc lister, expliquer et comparer en indiquant directement vos sources, les alternative envisageables (des tableaux croisés peuvent s'avérer efficace) par exemple: backend, frontend, db, techno intégrée, capteurs, matériel électronique, serveurs, outils devops, outils testing,  etc…

# Choix technologiques – Projet Frisbee Tracker

## Objectif du projet
Développer une application mobil++++++++++++++++++e permettant de **récupérer et visualiser en temps réel** les données des joueurs et du frisbee pendant un match de frisbee ultime.  
Les données proviennent de **capteurs** (mouvement, GPS, etc.) intégrés dans les appareils des joueurs et le frisbee.

---

## 1. Backend

| Technologie | Rôle | Justification du choix | Alternatives comparées |
|--------------|------|------------------------|------------------------|
| **Node.js** | Exécution du serveur et logique backend | Node.js est léger, rapide (grâce à son moteur V8), et bien adapté aux applications temps réel. De plus, il s’intègre parfaitement avec Express et offre une vaste communauté et de nombreuses bibliothèques. | **Python (Flask / Django)** : plus lourd pour le temps réel, moins adapté pour le streaming de données.<br>**Java (Spring Boot)** : très robuste, mais plus complexe et verbeux.<br>**Go** : performant mais moins répandu dans les équipes étudiantes. |
| **Express.js** | Framework backend REST | Fournit une structure simple et flexible pour exposer des endpoints RESTful. Très populaire et bien documenté. | **Fastify** (plus rapide, mais moins répandu), **NestJS** (plus structuré mais plus complexe), **Hapi.js** (plus orienté configuration). |

**Sources :**  
- [Node.js Official](https://nodejs.org/en)  
- [Express.js Official](https://expressjs.com/)

---

## 2. Base de données

| Technologie | Type | Justification du choix | Alternatives comparées |
|--------------|------|------------------------|------------------------|
| **MariaDB** | SGBD relationnel (SQL) | Compatible MySQL, open source, performant et facilement intégrable à Express via `mysql2` ou `sequelize`. Bon équilibre entre fiabilité et simplicité. | **MySQL** : très proche, mais MariaDB est plus libre (GPL).<br>**PostgreSQL** : plus puissant pour les requêtes complexes, mais surdimensionné ici.<br>**MongoDB** : NoSQL, peu adapté aux relations entre joueurs/matchs/données. |

**Sources :**  
- [MariaDB vs MySQL – Comparatif](https://www.hostinger.fr/tutoriels/mariadb-vs-mysql)  
- [Sequelize ORM](https://sequelize.org/)

---

## 3. Frontend (Mobile)

| Technologie | Rôle | Justification du choix | Alternatives comparées |
|--------------|------|------------------------|------------------------|
| **React Native (avec Expo)** | Développement d’app mobile multiplateforme | Permet de coder en JavaScript pour Android et iOS. Expo simplifie l’accès aux capteurs (GPS, accéléromètre, gyroscope) et la gestion du déploiement. | **Flutter (Dart)** : performant et beau, mais nouveau langage à apprendre.<br>**Kotlin / Swift** : natif mais double maintenance.<br>**Ionic** : basé sur webview, moins fluide pour les capteurs. |

**Sources :**  
- [React Native Official](https://reactnative.dev/)  
- [Expo Documentation](https://docs.expo.dev/)

---

## 4. Communication temps réel

| Technologie | Rôle | Justification du choix | Alternatives comparées |
|--------------|------|------------------------|------------------------|
| **Socket.IO** | Synchronisation en temps réel entre backend et app | Très utilisé avec Node.js. Simplifie la gestion des connexions et des événements temps réel (position, vitesse, etc.). | **WebSocket natif** : plus bas niveau, demande plus de gestion manuelle.<br>**MQTT** : idéal pour l’IoT pur, mais plus complexe à déployer. |

**Sources :**  
- [Socket.IO Official](https://socket.io/)  
- [WebSocket vs Socket.IO](https://ably.com/topic/websockets-vs-socketio)

---

## 5. Capteurs et matériel

| Composant | Description | Justification du choix | Alternatives |
|------------|--------------|------------------------|--------------|
| **Capteurs du smartphone** (GPS, accéléromètre, gyroscope) | Mesurent la position, vitesse, orientation du joueur | Faciles d’accès via l’API `expo-sensors`. Aucun matériel externe requis. | Capteurs externes (ESP32 + IMU) : plus précis, mais plus coûteux et difficile à gérer en réseau. |
| **Frisbee connecté** (optionnel) | Capteur inertiel embarqué + GPS | Permet de suivre la trajectoire du frisbee. Peut communiquer via Bluetooth. | Frisbee classique (sans capteur) : pas de suivi automatique. |

**Sources :**  
- [Expo Sensors API](https://docs.expo.dev/versions/latest/sdk/sensors/)  
- [MPU6050 IMU Datasheet](https://invensense.tdk.com/products/motion-tracking/6-axis/mpu-6050/)

---

## 6. Serveur et hébergement

| Technologie | Rôle | Justification du choix | Alternatives |
|--------------|------|------------------------|--------------|
| **Docker** | Conteneurisation de l’application backend + DB | Simplifie le déploiement, la reproduction de l’environnement et la gestion des dépendances. | Sans Docker (installation manuelle) : plus de risque d’erreurs d’environnement.<br>**Kubernetes** : trop complexe pour un projet étudiant. |
| **VPS (ex : OVH / Hetzner)** | Hébergement du backend | Permet un déploiement accessible publiquement pour les tests. | Hébergement cloud (Heroku, Render) : plus simple, mais parfois payant ou limité. |

**Sources :**  
- [Docker Documentation](https://docs.docker.com/)  
- [OVH VPS](https://www.ovhcloud.com/fr/vps/)

---

## 7. Outils DevOps et Testing

| Outil | Utilité | Justification | Alternatives |
|--------|----------|----------------|--------------|
| **GitHub** | Gestion du code et documentation | Plateforme collaborative avec gestion d’issues, wiki, actions CI/CD. | GitLab (plus complet mais plus lourd), Bitbucket. |
| **Jest** | Tests unitaires backend / logique JS | Intégré à l’écosystème JS, simple à configurer. | Mocha + Chai, Vitest. |
| **Postman** | Test d’API REST | Interface intuitive pour tester les routes Express. | Insomnia, Curl. |
| **Cypress** | Test E2E | Interface intuitive pour tester les interactions utilisateur. | Selenium, Playwright. |

**Sources :**  
- [Jest Official](https://jestjs.io/)  
- [Postman Docs](https://www.postman.com/)
- [Cypress Docs](https://docs.cypress.io/)

---

## 8. Récapitulatif visuel

| Domaine | Technologie principale | Principaux avantages | Alternatives |
|----------|------------------------|----------------------|--------------|
| Backend | Node.js + Express | Rapide, léger, JS commun avec le front | Django, Spring Boot |
| Base de données | MariaDB | Simple, fiable, SQL | PostgreSQL, MongoDB |
| Frontend mobile | React Native + Expo | Multiplateforme, capteurs faciles | Flutter, Swift, Kotlin |
| Temps réel | Socket.IO | Synchronisation facile | MQTT, WebSocket natif |
| Capteurs | Expo Sensors (téléphone) | Facile à exploiter | ESP32 + IMU |
| Déploiement | Docker + VPS | Portable, reproductible | Render, Heroku |
| Tests | Jest + Postman | Simple, efficace | Mocha, Insomnia |

---

## Conclusion
L’architecture technique choisie repose sur un **écosystème JavaScript complet (Node.js + React Native)**, garantissant une cohérence entre le frontend et le backend.  
Les outils sélectionnés (MariaDB, Socket.IO, Docker, etc.) permettent un **équilibre entre performance, simplicité et faisabilité** dans un contexte étudiant et de prototypage rapide.

---
