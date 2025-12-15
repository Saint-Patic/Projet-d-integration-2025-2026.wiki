# A. Sprint Planning Meeting (+responsable) : 

## Sprint 1 - Planning Poker (du 01/10/2025 au 08/10/2025)

Ce sprint est loin d'être parfait car il s'agit de notre premier sprint et planning poker.

### Liste des US choisies

* **TT01** - Création db | 20 points
* **PA01** - Affichage des matchs | 10 points  
* **PE01** - Affichage des équipes | 5 points
* **TT00** - Trouver un meilleur nom de projet | 3 points
* **TT02** - Prototype application mobile | 8 points
* **TT08** - Installation MariaDB | 5 points
* **Creation home page** (vue des matches) | 5 points

**Total : 56 points**

### Déroulement du sprint

Nous avons utilisé le Planning Poker pour estimer les US. Les principales difficultés rencontrées :

**Points de discussion :**
- Choix du nom de l'application : plusieurs propositions débattues → **FrisTrack** retenu
- Base de données : MariaDB vs PostgreSQL → MariaDB choisi pour la simplicité d'installation
- Structure de la home page : Affichage liste vs grille pour les matchs

**Décisions techniques :**
- Expo + React Native pour le frontend mobile
- MariaDB pour la base de données
- Node.js + Express pour le backend
- Structure MVC pour l'architecture

### Étapes de gestion du sprint

1. **Validation du backlog**

<img width="1080" height="450" alt="image" src="https://github.com/user-attachments/assets/ab3f5618-4828-4a00-8957-99adc37bc982" />

2. **Sprint Planning Meeting**
   - Organisation d'une réunion de 2h avec toute l'équipe
   - Sélection des US prioritaires pour démarrer le projet
   - Répartition initiale des tâches par domaine de compétence

3. **Validation du résultat du sprint planning**

<img width="1080" height="450" alt="image" src="https://github.com/user-attachments/assets/0d25e561-dfac-4aad-8cf1-3a15e6e7f0f0" />

4. **Mini rapport de sprint**

**Informations générales**
- Sprint : Sprint 1
- Période : 01/10 - 08/10
- Participants : 5
- Objectif principal : Mettre en place l'infrastructure technique du projet

**Résultats**
- ✅ Nom du projet choisi : **FrisTrack**
- ✅ Base de données MariaDB installée et configurée
- ✅ Schémas de tables créés (users, teams, matches, fields)
- ✅ Configuration initiale du projet Expo
- ✅ Prototype mobile avec navigation de base
- ✅ Home page avec liste des matchs (mock data)
- ⚠️ Affichage des équipes non finalisé (interface en cours)

**Vélocité**
- Tâches prévues : 7 US (56 points)
- Tâches terminées : 6 US (51 points)
- Points restants : 5 points (interface équipes à finaliser)
- Vélocité réelle : ~51 points/sprint

**Points d'amélioration identifiés**
- Mieux découper les US techniques (DB + Backend + Frontend)
- Prévoir des sessions de pair programming pour les tâches complexes
- Documenter l'architecture dès le début

---

## Sprint 2 - Répartition du travail (du 09/10/2025 au 22/10/2025)

Ce sprint avait pour objectif principal de poser les bases fonctionnelles de l'application et de commencer à relier les différentes entités entre elles.

### Liste des US choisies

* **GU01** - Création utilisateur | 13 points
* **GU03** - Ajout nom/prénom/pseudo | 5 points
* **GU04** - Ajout data physique (poids, taille, etc.) | 8 points
* **PP01** - Affichage du profil | 8 points
* **PA02** - Affichage des équipes (détails) | 8 points
* **PA03** - Changer la couleur de l'app (thème) | 5 points
* **EM01** - Lancement de l'enregistrement du match | 8 points
* **EM02** - Arrêter l'enregistrement du match | 5 points

**Total : 60 points**

### Déroulement du sprint

Nous avons réutilisé le Planning Poker afin d'estimer les US. Les discussions ont été plus fluides que lors du Sprint 1 car l'équipe avait déjà une première expérience de la méthode.

**Points de discussion :**
- Validation des données utilisateur : côté frontend vs backend → les deux
- Structure du formulaire d'inscription : une page vs plusieurs étapes → plusieurs étapes (meilleure UX)
- Choix du thème : couleurs par défaut vs personnalisables → thème fixe pour l'instant (personnalisation future)
- Enregistrement match : démarrage automatique vs manuel → manuel (plus de contrôle)

**Organisation :**
- Réunions sur Discord pour mettre des points en commun et poser des questions
- Séances de travail à l'EPHEC (3x/semaine, 2-3h)
- Répartition par domaine (backend, frontend, design)

### Résultats du sprint

**Fonctionnalités livrées :**
- ✅ Système d'inscription complet (formulaire multi-étapes)
- ✅ Validation des champs (email unique, pseudo, données physiques)
- ✅ Page profil avec affichage des informations utilisateur
- ✅ Thème de couleurs appliqué globalement (ThemeContext)
- ✅ Affichage détaillé des équipes avec joueurs
- ✅ Boutons démarrer/arrêter enregistrement match (UI)
- ⚠️ Logique d'enregistrement match à finaliser (backend)

**Vélocité**
- Tâches prévues : 8 US (60 points)
- Tâches terminées : 7.5 US (57 points)
- Vélocité : 57 points/sprint

**Points positifs :**
- Bonne répartition du travail (spécialisation émergente)
- Communication fluide via Discord
- Progression visible de l'application

**Points d'amélioration :**
- Documentation du code insuffisante
- Besoin de tests pour valider les fonctionnalités
- Liaison backend/frontend à améliorer

---

## Sprint 3 - Répartition du travail (du 23/10/2025 au 12/11/2025)

Ce sprint était orienté vers l'ajout de fonctionnalités sur GitHub, l'amélioration de la visibilité de l'application, ainsi que la complétion des documentations.

### Liste des US choisies

* **TD01** - Wiki | 13 points
* **TD02** - Excel (backlog) | 5 points
* **TD03** - Ajout critères d'acceptation | 8 points
* **TD04** - SonarCloud | 8 points
* **TT04** - Ajout de couleurs (thème avancé) | 5 points
* **TT11** - Ajout de tests (Cypress E2E) | 13 points
* **PE02** - Pouvoir supprimer des joueurs de l'équipe | 8 points
* **PE03** - Pouvoir ajouter des joueurs dans l'équipe | 8 points
* **PE04** - Pouvoir réarranger les joueurs dans l'ordre souhaité | 8 points
* **PE05** - Choisir des positions pour les joueurs (handler/stack) | 8 points
* **PP02** - Pouvoir cliquer sur une pp et zoomer | 5 points
* **VDM07** - Page détails match | 8 points

**Total : 97 points** ⚠️ (surcharge → certaines US reportées)

### Déroulement du sprint

Les principaux points de discussion ont concerné l'ajout de certaines fonctions liées à GitHub (dont SonarCloud et Trivy) et compléter le wiki et l'excel.

**Points de discussion :**
- SonarCloud : Configuration des seuils de qualité (coverage, duplications)
- Tests : Cypress vs Jest → Cypress pour E2E, Jest à ajouter plus tard
- Gestion des équipes : Mode édition vs modification directe → mode édition retenu
- Documentation : Structure du Wiki (8 pages minimum)

**Défis rencontrés :**
- Configuration de SonarCloud plus longue que prévu
- Tests E2E nécessitent build web Expo
- Gestion des états (ajout/suppression joueurs) complexe

### Résultats du sprint

**Fonctionnalités livrées :**
- ✅ Wiki GitHub complet (8 pages : Home, Architecture, User Stories, Sprints, etc.)
- ✅ Backlog Excel à jour avec critères d'acceptation
- ✅ SonarCloud actif avec quality gate (coverage 62%)
- ✅ 18 tests E2E Cypress (authentification, navigation)
- ✅ Thème avancé avec couleurs dynamiques
- ✅ Gestion complète des équipes (ajout/suppression/réarrangement joueurs)
- ✅ Sélection des positions (handler/stack) pour chaque joueur
- ✅ Zoom sur photo de profil (overlay)
- ✅ Page détails d'un match (score, équipes, date)

**Vélocité**
- Tâches prévues : 12 US (97 points) ⚠️ Surcharge
- Tâches terminées : 12 US (97 points) ✅ (sprint intense)
- Vélocité : 97 points/sprint (record, non soutenable)

**Métriques de qualité :**
- Coverage : 62% (objectif : 60%)
- Duplications : 2.3% (objectif : < 3%)
- Tests E2E : 18 scénarios
- Bugs détectés : 12 (8 corrigés, 4 mineurs reportés)

**Points positifs :**
- Documentation complète et professionnelle
- Qualité de code mesurée (SonarCloud)
- Fonctionnalités de gestion d'équipe abouties

**Points d'amélioration :**
- Surcharge du sprint (97 points trop élevé)
- Temps de configuration outils sous-estimé
- Besoin de tests unitaires en complément de E2E

---

## Sprint 4 - Répartition du travail (du 13/11/2025 au 26/11/2025)

Ce sprint était centré sur la fonctionnalité de localisation, fortement attendue par le client, ainsi que sur la sécurité du code et de l'application.

### Liste des US choisies

* **C04** - Récupération localisation joueur via téléphone | 13 points
* **LT01** - Choix et affichage du terrain (carte) | 13 points
* **TT06** - Liaison Front/Back | 13 points
* **TT09** - Ajout sécurité (bcrypt, rate limiter) | 13 points
* **TD05** - Lecture de documentation (sécurité, best practices) | 5 points
* **GU05** - Highlight condition mdp (validation visuelle) | 5 points
* **GU06** - Modification du mot de passe | 8 points
* **PP03** - Modification des informations du profil | 8 points
* **PP06** - Gestion des mdp (affichage/masquage) | 3 points
* **PE07** - Pouvoir voir le profil d'un joueur de son équipe | 8 points
* **PP04** - Ajout d'un bouton boîte aux lettres (notifications) | 5 points

**Total : 94 points** ⚠️ (encore très chargé)

### Déroulement du sprint

Ce sprint se centre sur la localisation mais aussi sur la sécurité du code et de l'application. Suite à la visite Odoo, le groupe a eu une discussion sur l'authentification du mot de passe et finalement décide de le changer.

**Contexte :**
- Visite chez Odoo → sensibilisation à la sécurité
- Client insiste sur la localisation (demande depuis Sprint 1)
- Décision de remplacer hachage simple par bcrypt

**Points de discussion :**
- Localisation : GPS automatique vs saisie manuelle → les deux implémentés
- Carte : Google Maps vs OpenStreetMap → OpenStreetMap (gratuit)
- Sécurité : bcrypt (salt rounds 10) + rate limiter (5 tentatives/15min)
- Validation mot de passe : Affichage en temps réel des critères (longueur, majuscule, chiffre, etc.)

**Défis techniques :**
- Permissions de localisation (iOS vs Android)
- Affichage carte avec react-native-maps
- Migration des anciens mots de passe vers bcrypt

### Résultats du sprint

**Fonctionnalités livrées :**
- ✅ Géolocalisation GPS des matchs (automatique)
- ✅ Saisie manuelle d'adresse en fallback
- ✅ Carte interactive avec marqueurs des matchs
- ✅ Chiffrement bcrypt des mots de passe (migration effectuée)
- ✅ Rate limiter configuré (5 tentatives/15min sur login/register)
- ✅ Validation visuelle des critères de mot de passe (highlight vert/rouge)
- ✅ Modification du mot de passe (ancien + nouveau)
- ✅ Modification des informations du profil
- ✅ Affichage/masquage du mot de passe (œil)
- ✅ Consultation du profil des joueurs d'équipe (modal)
- ✅ Bouton notifications (icône boîte aux lettres)
- ✅ Liaison complète frontend/backend (API REST)

**Vélocité**
- Tâches prévues : 11 US (94 points)
- Tâches terminées : 11 US (94 points) ✅
- Vélocité : 94 points/sprint (record maintenu)

**Améliorations sécurité :**
- ✅ Tous les mots de passe chiffrés avec bcrypt
- ✅ Rate limiter actif sur toutes les routes sensibles
- ✅ Validation stricte des entrées (middleware express-validator)
- ✅ JWT avec expiration (24h)
- ✅ Politique de mot de passe forte (8+ caractères, majuscule, chiffre, spécial)

**Points positifs :**
- **Localisation enfin livrée** (soulagement client + équipe) 🎉
- Sécurité renforcée (suite visite Odoo)
- Application complète (CRUD complet sur profil, équipes, matchs)

**Points d'amélioration :**
- Précision GPS perfectible (écart 5-10m)
- Surcharge du sprint (94 points = limite haute)
- Besoin de stabiliser l'application (bugs à corriger)

**Impact sur le projet :**
Le client est maintenant satisfait des fonctionnalités principales. L'application répond à ses attentes initiales. Le focus pour le Sprint 5 : stabilité, qualité, et innovation.

---

## Sprint 5 - Répartition du travail (du 27/11/2025 au 10/12/2025)

L'objectif de ce sprint était de stabiliser l'application, corriger les problèmes identifiés lors des tests et ajouter l'électronique dans le projet.

### Liste des US choisies

* **TT10** - Biome (linter/formatter) | 5 points
* **TT12** - Prod (déploiement serveur) | 13 points
* **TT13** - Compiler app (build production) | 13 points
* **EM03** - Bouton ajout score (incrémentation) | 5 points
* **PE08** - Couleur équipe dynamique | 5 points
* **PE09** - Ajout nouveau match | 8 points
* **PE10** - Supprimer des joueurs d'une équipe | 8 points
* **PE11** - Créer une nouvelle équipe | 8 points
* **PE12** - Liaison back ajout joueur | 8 points
* **PE13** - Suppression d'un match | 5 points
* **PP05** - Page notifications | 8 points
* **Corrections bugs** (non estimé au départ) | ~13 points

**Total : 99 points** ⚠️ (très chargé)

### Déroulement du sprint

Pour ce Sprint, le groupe a discuté pour l'intégration d'électronique dans le projet. L'équipe se concentre plus sur la correction des erreurs et l'amélioration des fonctionnalités dans le projet.

**Contexte :**
- Sprint final avant rendu du projet
- Focus sur stabilité et déploiement
- Client souhaite voir un prototype de capteur électronique

**Points de discussion :**
- Électronique : Capteur Arduino + accéléromètre MPU6050
- Communication : Bluetooth vs WiFi → Bluetooth (portée extérieure)
- Déploiement : VPS vs Heroku → VPS (plus de contrôle)
- Build production : EAS Build vs Expo publish → EAS Build (plus robuste)
- Biome : Remplacement de ESLint/Prettier (plus rapide)

**Défis techniques :**
- Configuration EAS Build pour Android/iOS
- Connexion Bluetooth React Native (expo-bluetooth-le)
- Calibration du capteur (bruit, précision)
- Déploiement backend sur VPS (PM2, Nginx)

### Résultats du sprint

**Fonctionnalités livrées :**
- ✅ Biome configuré (linter + formatter unifié)
- ✅ Application compilée en production (APK Android)
- ✅ Backend déployé sur VPS (production)
- ✅ Bouton ajout score fonctionnel (incrémentation +1)
- ✅ Couleur d'équipe dynamique (personnalisable)
- ✅ Création de match complète (équipes, terrain, date)
- ✅ Suppression de joueurs d'équipe (avec confirmation)
- ✅ Création d'équipe (nom, couleur, logo)
- ✅ Ajout de joueurs via backend (sélection utilisateurs)
- ✅ Suppression de match (cascade sur données associées)
- ✅ Page notifications (liste des événements)
- ✅ **POC capteur Arduino** (mesure vitesse de lancer)
- ✅ **Communication Bluetooth** capteur ↔ app
- ✅ **15+ bugs corrigés** (navigation, images, validation)

**Bugs corrigés (exemples) :**
- Images de profil non affichées → fallback image par défaut
- Navigation bloquée lors de modifications non sauvegardées → alerte confirmation
- Crash suppression équipe avec matchs → validation cascade
- Date de naissance acceptant dates futures → validation max: aujourd'hui
- Doublon joueurs dans équipe → unicité vérifiée backend
- Score négatif possible → validation min: 0
- Fuite mémoire carte (marqueurs) → nettoyage useEffect
- etc.

**Vélocité**
- Tâches prévues : 12 US (99 points)
- Tâches terminées : 12 US + bugs (112 points) ✅
- Vélocité : 112 points/sprint (record absolu)

**POC Électronique :**
- Matériel : Arduino Uno + MPU6050 + module Bluetooth HC-05
- Mesures : Vitesse de lancer (km/h), accélération (m/s²)
- Précision : ±5% après calibration
- Autonomie : 4h avec batterie 9V
- Interface app : Connexion Bluetooth, lecture temps réel, historique lancers

**Métriques de qualité :**
- Coverage tests : 68% (+6% vs Sprint 3)
- Tests E2E : 33 (dont 15 pour agrandissement photo profil)
- Bugs ouverts : 2 (mineurs, non bloquants)
- Performance : Temps de chargement < 2s (home page)

**Points positifs :**
- Application stable et prête pour production 🚀
- POC capteur impressionnant (dépassement attentes client)
- Déploiement réussi (backend + frontend)
- Qualité de code professionnelle (Biome, tests, doc)

**Points d'amélioration :**
- Sprint surchargé (112 points = trop pour maintenir qualité)
- Documentation POC électronique incomplète (schéma Fritzing manquant)
- Tests de performance à ajouter (charge serveur)

**Impact sur le projet :**
Le client est très satisfait du résultat final. L'application répond à tous ses besoins initiaux + un bonus (capteur) qui apporte une vraie valeur ajoutée. Il envisage de continuer le développement après le projet académique.

---

# B. Daily Scrum Meeting (+responsable) :

## Communication durant les sprints

### Outils utilisés
- **Discord** : canal principal de communication (messages texte, appels vocaux, partage d'écran)
  - Canal #general : discussions générales
  - Canal #backend : questions techniques backend/DB
  - Canal #frontend : questions techniques React Native
  - Canal #bugs : signalement et suivi des bugs
  - Canal #docs : wiki, excel, documentation
- **GitHub** : suivi des issues, pull requests, code reviews

### Fréquence des échanges

On a énormément communiqué entre nous durant les sprints car la plupart du temps on a travaillé ensemble. On se retrouvait principalement à l'EPHEC pour une bonne ambiance de travail. Notre outil principal de communication est et restera Discord.

**Daily Scrum Meeting (Discord, tous les jours à 9h, 10-15 min) :**
- Format : Chacun présente rapidement (2 min max) :
  1. Ce que j'ai fait hier
  2. Ce que je fais aujourd'hui
  3. Les blocages rencontrés

**Réunions physiques à l'EPHEC :**
- Fréquence : 3x/semaine (mardi, jeudi, vendredi après-midi)
- Durée : 2-3h de travail collaboratif
- Activités : Pair programming, code reviews, résolution de blocages
- Ambiance : Bonne dynamique de groupe, entraide naturelle

**Stand-up informels :**
- Durant les pauses entre les cours
- Sessions de debug en groupe
- Partage d'écran sur Discord pour problèmes complexes

On se voit plusieurs fois par semaine mais pas tous les jours, cette méthode fonctionne bien pour l'instant donc on va essayer de la garder pour les prochains sprints. On se retrouve la plupart du temps durant nos pauses ou après les cours.

### Exemple de Daily Scrum (Discord, 04/12/2025 09:05)

**Antoine** :
- Hier : Tests Cypress pour agrandissement photo profil
- Aujourd'hui : Corriger bug navigation équipes
- Blocage : Tests qui échouent en CI mais passent en local → besoin d'aide

**Nathan** :
- Hier : Implémentation upload photo profil
- Aujourd'hui : Optimiser taille images (compression)
- Blocage : RAS

**Thomas** :
- Hier : Ajout rate limiter sur routes auth
- Aujourd'hui : Migration bcrypt pour anciens comptes
- Blocage : Script migration à valider avant prod

**Maxime** :
- Hier : Calibration capteur Arduino
- Aujourd'hui : Documentation POC électronique
- Blocage : Besoin schéma électrique propre

**Axel** :
- Hier : Tests E2E page profil
- Aujourd'hui : Tests page équipes
- Blocage : Mock des contexts React compliqué → Antoine peut aider ?

**Actions décidées** :
- Antoine aide Axel sur mocks React (30 min après le stand-up)
- Code review du script migration bcrypt à 14h (tous)
- Session debug tests CI vendredi matin

### Bonnes pratiques observées
- ✅ Daily Scrum courts et efficaces (< 15 min)
- ✅ Identification rapide des blocages → résolution collaborative
- ✅ Bonne visibilité de l'avancement de chacun
- ✅ Ambiance de travail positive et solidaire
- ✅ Utilisation efficace de Discord (canaux spécialisés)

### Points d'amélioration
- ⚠️ Quelques Daily Scrum sautés lors des examens (novembre)
- ⚠️ Parfois discussions qui s'éternisent → recentrer sur les 3 questions
- ⚠️ Créer un tableau Kanban digital pour visualiser l'avancement en temps réel

---

# C. Sprint Review (+responsable) :

## Sprint Review 1 (08/10/2025)

**Durée** : 30 minutes  
**Participants** : Équipe complète + Client

**Démo présentée** :
- Nom du projet : **FrisTrack**
- Base de données MariaDB configurée
- Schémas de tables (users, teams, matches, fields)
- Prototype mobile avec navigation
- Home page avec liste des matchs (données de test)

**Scénario démontré** :
1. Lancement de l'application mobile
2. Navigation entre les onglets (Matches, Équipes, Profil)
3. Affichage de la liste des matchs (mock data)
4. Explication de l'architecture backend

**Feedback client** :
- ✅ Nom "FrisTrack" validé (clair et explicite)
- ✅ Architecture technique validée
- ⚠️ Demande de voir une version fonctionnelle au prochain sprint (pas juste des mockups)
- ℹ️ Insiste sur l'importance de la localisation des matchs

**Actions décidées** :
- Priorité Sprint 2 : Authentification et profil utilisateur
- Préparer des vrais écrans fonctionnels (pas juste maquettes)

---

## Sprint Review 2 (22/10/2025)

**Durée** : 45 minutes  
**Participants** : Équipe complète + Client

**Démo présentée** :
- Inscription/Connexion fonctionnelle (live sur téléphone)
- Formulaire multi-étapes (nom/prénom, données physiques)
- Page profil avec données réelles
- Thème de couleurs appliqué
- Affichage détaillé des équipes

**Scénario démontré** :
1. Inscription d'un nouvel utilisateur "John Doe"
2. Saisie nom, prénom, pseudo
3. Saisie données physiques (poids, taille, pointure, main dominante)
4. Connexion avec les identifiants
5. Consultation du profil
6. Navigation vers page équipes

**Feedback client** :
- ✅ Très satisfait de l'avancement (fonctionnel vs mockups)
- ✅ Interface claire et intuitive
- ✅ Thème de couleurs professionnel
- ⚠️ Demande d'ajouter la photo de profil
- ⚠️ Insiste à nouveau sur la localisation (priorité haute)

**Actions décidées** :
- Sprint 3 : Focus sur gestion des équipes (ajout/suppression joueurs)
- Sprint 4 : Intégrer la localisation (GPS + carte)
- Ajouter tests pour valider les fonctionnalités

---

## Sprint Review 3 (12/11/2025)

**Durée** : 1 heure  
**Participants** : Équipe complète + Client

**Démo présentée** :
- Gestion complète des équipes (mode édition)
- Ajout/suppression de joueurs
- Réarrangement de l'ordre des joueurs (drag & drop)
- Sélection des positions (handler/stack)
- Zoom sur photo de profil (overlay plein écran)
- Page détails d'un match
- Tests E2E Cypress (vidéo de 18 tests qui passent)
- Wiki GitHub complet (8 pages)
- Métriques SonarCloud (coverage 62%)

**Scénario démontré** :
1. Connexion utilisateur
2. Navigation vers page équipes
3. Sélection d'une équipe "Les Disques Volants"
4. Activation du mode édition (icône crayon)
5. Ajout d'un nouveau joueur "Alice Martin"
6. Suppression d'un joueur existant
7. Réarrangement de l'ordre (drag & drop)
8. Changement de position (handler → stack)
9. Validation des modifications (icône checkmark)
10. Clic sur photo de profil → zoom plein écran

**Feedback client** :
- ✅ Fonctionnalités de gestion d'équipe excellentes (UX intuitive)
- ✅ Qualité de code sérieuse (tests, documentation, SonarCloud)
- ✅ Zoom photo de profil pratique
- ⚠️ **Localisation toujours manquante → priorité absolue Sprint 4**
- ℹ️ Suggestion : intégrer un capteur pour mesurer les performances (vitesse de lancer)

**Actions décidées** :
- Sprint 4 : LOCALISATION (GPS + carte) - non négociable
- Explorer la faisabilité d'un capteur électronique (POC Sprint 5)
- Continuer à améliorer la qualité (tests, sécurité)

**Impact sur le projet :**
La démo s'est passée le 12/11/2025, nous avons montré l'application au client. Le client espère que pour la prochaine fois il pourra voir plus de fonctions dans l'application surtout la partie qui est en rapport avec la localisation.

Le client commence à être impatient concernant la localisation. L'équipe s'engage à livrer cette fonctionnalité au Sprint 4, quitte à réduire d'autres US moins prioritaires.

---

## Sprint Review 4 (26/11/2025)

**Durée** : 1h15  
**Participants** : Équipe complète + Client

**Démo présentée** :
- **LOCALISATION** : Géolocalisation GPS des matchs
- Carte interactive avec marqueurs des matchs à proximité
- Saisie manuelle d'adresse en fallback
- Modification du profil (informations + photo)
- Modification du mot de passe (validation visuelle)
- Consultation du profil des joueurs d'équipe
- Sécurité renforcée (explication bcrypt, rate limiter)

**Scénario démontré** :
1. Création d'un match avec géolocalisation automatique
2. Affichage du match sur la carte (marqueur rouge)
3. Zoom sur la carte, clic sur marqueur → détails du match
4. Création d'un 2e match avec adresse manuelle "Parc de la Cambre, Bruxelles"
5. Modification de photo de profil (upload image)
6. Modification du mot de passe (critères validés en temps réel)
7. Consultation du profil d'un joueur d'équipe (modal)
8. Tentative de connexion avec mauvais mot de passe (rate limiter en action)

**Feedback client** :
- ✅✅✅ **TRÈS SATISFAIT de la localisation (fonctionnalité attendue depuis le début)** 🎉
- ✅ Carte interactive intuitive et rapide
- ✅ Sécurité prise au sérieux (bon point suite à visite Odoo)
- ✅ Modification profil fluide
- ℹ️ Demande d'améliorer la précision GPS (écart de 5-10m parfois)
- ℹ️ Intéressé par le capteur électronique → souhaite voir un prototype

**Actions décidées** :
- Sprint 5 : Corrections bugs + POC capteur
- Explorer amélioration précision GPS (triangulation WiFi ?)
- Préparer déploiement en production

**Impact sur le projet :**
Pour répondre aux attentes du client nous avons mis en place la fonction de localisation et toutes les autres fonctions qui se lient à celle-ci. Le client voudrait plutôt voir une application qui marche et puis nous allons faire plus tard l'amélioration de la précision de la localisation.

Le client est maintenant satisfait des fonctionnalités principales. L'application répond à ses attentes initiales. Le focus pour Sprint 5 : stabilité, qualité, et innovation (capteur).

---

## Sprint Review 5 (10/12/2025)

**Durée** : 1h30  
**Participants** : Équipe complète + Client

**Démo présentée** :
- Application stabilisée (15+ bugs corrigés)
- Gestion complète des matchs (création, score, suppression)
- Couleur d'équipe dynamique (personnalisation)
- Page notifications (liste des événements)
- Application compilée en production (APK Android)
- Backend déployé sur VPS
- **POC capteur Arduino** : Démonstration live !
  - Connexion Bluetooth au capteur
  - Lancer d'un frisbee avec capteur attaché
  - Affichage vitesse en temps réel sur l'app (58 km/h)
  - Historique des lancers

**Scénario démontré** :
1. Création d'un nouveau match "Tournoi Brussels"
2. Incrémentation du score (bouton +1)
3. Changement de couleur d'équipe (vert → bleu)
4. Consultation de la page notifications
5. **Connexion Bluetooth au capteur Arduino**
6. **Lancer de frisbee → vitesse affichée instantanément (58 km/h)**
7. Consultation de l'historique des 5 derniers lancers
8. Démonstration de l'APK sur un téléphone Android réel
9. Visite du backend déployé (API REST accessible)

**Feedback client** :
- ✅✅✅ **IMPRESSIONNÉ par le POC capteur (dépasse ses attentes)** 🚀
- ✅ Application stable et fluide
- ✅ Interface professionnelle (couleurs, animations)
- ✅ Déploiement réussi (production ready)
- ℹ️ Demande d'améliorer précision du capteur (calibration automatique)
- ℹ️ Suggestion : Historique des performances par joueur
- ℹ️ Idée future : Classement des joueurs par vitesse/distance
- ℹ️ Envisage de continuer le développement après le projet académique

**Actions décidées** :
- Post-projet : Améliorer capteur (calibration auto, statistiques avancées)
- Créer une application de coaching (exercices, progression)
- Publier sur Google Play Store (si poursuite du projet)

**Impact sur le projet :**
Le client est très satisfait du résultat final. L'application répond à tous ses besoins initiaux + un bonus (capteur) qui apporte une vraie valeur ajoutée. Il envisage de continuer le développement après le projet académique pour en faire une vraie application commerciale.

---

# D. Sprint Retrospective (+responsable) :

## Sprint 1 - Retrospective (08/10/2025)

### Vélocité
- **Prévue** : 56 points
- **Réelle** : 51 points (6 US sur 7)
- **Respect** : ⚠️ 91% respecté (léger dépassement)

**Raisons** :
- Première utilisation de Planning Poker → estimations imprécises
- Temps de setup technique sous-estimé (config Expo, MariaDB, Express)
- Affichage équipes dépendant du backend → blocage temporaire

### Ce qui s'est bien passé ✅
- Bonne ambiance de travail (sessions à l'EPHEC)
- Communication fluide via Discord
- Architecture technique solide (bon choix de stack)
- Nom du projet trouvé rapidement (FrisTrack)
- Base de données bien structurée

### Ce qui devrait être changé ⚠️
- **Mieux découper les US** : Séparer backend/frontend/DB en sous-tâches
- **Prévoir du temps de setup** : Config outils, environnement de dev
- **Documenter au fur et à mesure** : Éviter la dette technique
- **Définir un "Definition of Done"** : Critères clairs pour valider une US