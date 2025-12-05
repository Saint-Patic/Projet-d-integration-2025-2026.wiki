# Expliquer comment votre projet est construit (ajouter des points si utile).

## A. Quels sont vos schémas de fonctionnement, vos schémas réseaux, électronique, DB, UML, etc...

### Architecture générale

- **Architecture Client-Serveur** : Application mobile React Native (Expo) communiquant avec une API REST
- **Frontend** : React Native avec Expo Router pour la navigation
- **Backend** : API REST Node.js/Express (supposé)
- **Base de données** : MySQL avec procédures stockées
- **Authentification** : JWT Token-based avec stockage AsyncStorage

### Schéma réseau

```
[Mobile App (React Native)]
        ↓ HTTP/HTTPS
[API REST] ← → [MySQL Database]
        ↓
[Procédures stockées]
```

### Architecture de la base de données

<div style="background-color: white; padding: 20px; border-radius: 8px; display: inline-block;">
  <img src="./DB.png" alt="Schéma de la base de données FrisTrack" style="max-width: 50%; height: auto;" />
</div>

**Schéma entité-relation** : Le diagramme ci-dessus illustre la structure complète de la base de données avec les relations entre les différentes tables (users, team, match_frisbee, stats_player_match, etc.).

Voir section C pour le détail de chaque table et les procédures stockées.

## B. Expliquer comment votre application est structurée

### Structure Frontend (React Native - Expo)

#### Services (`/services`)

L'application utilise une architecture en couches avec des services dédiés :

1. **apiClient.ts** - Client HTTP centralisé

   - Configuration Axios avec intercepteurs
   - Gestion automatique des tokens JWT
   - Logging des requêtes/réponses en mode développement
   - Gestion des erreurs 401 (redirection auto vers login)
   - Base URL configurable selon l'environnement

2. **authService (getUserLogin.ts)** - Authentification

   - `login(credentials)` : Connexion utilisateur
   - `getUserById(userId)` : Récupération d'un utilisateur
   - `checkEmail(email)` : Vérification disponibilité email

3. **registerService (addUserLogin.ts)** - Inscription

   - `register(userData)` : Création de nouveaux comptes

4. **userService.ts** - Gestion des utilisateurs

   - `getUserById(userId)` : Récupération par ID
   - `getUserByEmail(email)` : Récupération par email
   - `updateProfile(data)` : Mise à jour profil (poids, taille, etc.)
   - `updateTeamRoleAttack(data)` : Modification rôle dans équipe
   - `updateBasicInfo(data)` : Mise à jour infos de base

5. **getTeams.ts** - Gestion des équipes

   - `getTeams()` : Liste toutes les équipes
   - `getTeamById(id)` : Détails d'une équipe
   - `getPlayerCount(id)` : Nombre de joueurs
   - `getTeamPlayers(id)` : Liste des joueurs d'une équipe
   - `getTeamsByUser(userId)` : Équipes d'un utilisateur

6. **getMatches.ts** - Gestion des matchs

   - `getMatches()` : Liste tous les matchs
   - `getMatchById(id)` : Détails d'un match
   - `createMatch(match)` : Création de match
   - `updateMatch(id, updates)` : Mise à jour
   - `deleteMatch(id)` : Suppression
   - `finishMatch(id, score1, score2)` : Finalisation avec scores
   - `getMatchesByUser(userId)` : Matchs d'un utilisateur

7. **fieldService.ts** - Gestion des terrains

   - `createField(payload)` : Création terrain avec coordonnées GPS
   - `getFields()` : Liste des terrains
   - `deleteField(id)` : Suppression terrain

8. **authUtils.ts** - Utilitaires d'authentification
   - `saveAuth(token, user)` : Sauvegarde token + données user
   - `getToken()` : Récupération du token
   - `getUser()` : Récupération données utilisateur
   - `updateUser(userData)` : Mise à jour locale
   - `clearAuth()` : Déconnexion
   - `isAuthenticated()` : Vérification statut

### Gestion des états

- **AsyncStorage** pour la persistance locale (token, userData)
- **Expo Router** pour la navigation

### Configuration

- Variables d'environnement via `process.env.EXPO_PUBLIC_API_URL`
- URL API différente selon environnement (dev/prod)
- Timeout requêtes : 10 secondes

## C. Expliquer comment votre DB est conçue

### Schéma de base de données MySQL - `fristrack`

#### Tables principales

1. **users** - Utilisateurs/Joueurs

   - `user_id` (PK, AUTO_INCREMENT)
   - Informations personnelles : firstname, lastname, pseudo, birthdate, email
   - Données physiques : user_weight, user_height, foot_size, dominant_hand
   - `password_hash` (bcrypt)
   - `profile_picture` : chemin vers photo
   - `user_type` : ENUM('playeronly', 'coach')
   - `color_mode` : mode couleur (1/0)
   - `color_id` : référence couleur préférée (FK)

2. **team** - Équipes

   - `team_id` (PK, AUTO_INCREMENT)
   - `team_name` : nom de l'équipe
   - `logo` : chemin vers logo
   - `coach_id` : référence au coach (FK → users)

3. **user_team** - Association joueurs-équipes (table de liaison)

   - `user_id` (FK → users)
   - `team_id` (FK → team)
   - `role_attack` : ENUM('back', 'stack')
   - `role_def` : ENUM('chien', 'zone')
   - Contrainte UNIQUE sur (user_id, team_id)

4. **match_frisbee** - Matchs

   - `match_id` (PK, AUTO_INCREMENT)
   - `match_date` : date et heure
   - `score` : format '0-0'
   - `length_match` : durée
   - `weigth_match` : poids fichier vidéo (octets)
   - `arbitrator` : nom arbitre
   - `label` : ENUM('finished', 'schedule')
   - `in_outdoor` : ENUM('indoor', 'outdoor')
   - `title_match` : titre du match
   - `gps_data` : localisation (FK → localisation)

5. **team_match** - Association équipes-matchs

   - `team_id` (FK → team)
   - `match_id` (FK → match_frisbee)
   - `home_away_team` : ENUM('home', 'away')
   - Contrainte UNIQUE sur (match_id, team_id)

6. **localisation** - Lieux des matchs

   - `gps_data` (PK) : coordonnées GPS
   - `city`, `postcode`, `country`

7. **stats_player_match** - Statistiques joueurs

   - `stat_id` (PK, AUTO_INCREMENT)
   - Vitesses : max_speed, avg_speed (km/h)
   - `max_jump_height` (mètres)
   - Compteurs : total_passes, total_assists, disk_lost, minutes_played
   - Performances : attack_success, def_success (%)
   - `strength_weakness` : commentaires coach
   - `user_id` (FK → users)

8. **field** - Terrains

   - `id` (PK, AUTO_INCREMENT)
   - `field_name` : nom du terrain
   - Coins GPS : corner_tl, corner_tr, corner_bl, corner_br (POINT)

9. **color_user** - Couleurs personnalisables
   - `color_id` (PK) : code hexadécimal (ex: #00d6d6)
   - `color_name` : nom de la couleur

### Procédures stockées

#### Authentification (`auth.sql`)

- `get_user_by_email(p_email)` : récupération pour login
- `check_email_for_registration(p_email)` : vérification unicité email
- `check_pseudo_available(p_pseudo)` : vérification pseudo

#### Utilisateurs (`users.sql`)

- `update_user_basic(...)` : mise à jour infos de base
- `update_user_password(...)` : changement mot de passe
- `update_user_profile(...)` : mise à jour profil physique
- `update_user_type(...)` : changement type (player/coach)
- `get_user_info(p_user_id)` : récupération complète

#### Équipes (`teams.sql`)

- `get_all_teams()` : liste toutes les équipes
- `get_coach_team(p_user_id)` : équipes d'un coach
- `get_team_by_id(p_team_id)` : détails équipe
- `get_team_player_count(p_team_id)` : comptage joueurs
- `getPlayerTeam(p_team_id)` : joueurs avec rôles
- `get_user_team(p_user)` : équipes d'un utilisateur

#### Matchs (`matches.sql`)

- `get_all_matches()` : liste tous les matchs avec équipes
- `get_match_by_id(p_match_id)` : détails d'un match
- `get_matches_by_user(p_user_id)` : matchs d'un utilisateur

## D. Présenter votre API (s'il y en a), avec lien vers la documentation

### API REST - Endpoints

**Base URL** :

- Développement : `http://localhost:3300/api`
- Production : `https://votre-api-production.com/api` (pas encore de prod)

#### Authentification

- `POST /users/login` - Connexion
- `POST /auth/register` - Inscription
- `POST /auth/check-email` - Vérification email

#### Utilisateurs

- `GET /users/:id` - Récupérer utilisateur par ID
- `GET /users/email/:email` - Récupérer par email
- `PUT /users/profile` - Mise à jour profil
- `PUT /users/team-role-attack` - Mise à jour rôle équipe
- `PUT /users/basic` - Mise à jour infos de base

#### Équipes

- `GET /teams` - Liste toutes les équipes
- `GET /teams/:id` - Détails équipe
- `GET /teams/:id/player-count` - Nombre de joueurs
- `GET /teams/:id/players` - Joueurs de l'équipe
- `GET /teams/user/:userId` - Équipes d'un utilisateur

#### Matchs

- `GET /matches` - Liste tous les matchs
- `GET /matches/:id` - Détails match
- `POST /matches` - Créer match
- `PUT /matches/:id` - Modifier match
- `DELETE /matches/:id` - Supprimer match
- `GET /matches/user/:userId` - Matchs d'un utilisateur

#### Terrains

- `GET /fields` - Liste terrains
- `POST /fields` - Créer terrain
- `DELETE /fields/:id` - Supprimer terrain

### Authentification API

- **Type** : Bearer Token (JWT)
- **Header** : `Authorization: Bearer <token>`
- **Stockage** : AsyncStorage (mobile)
- **Expiration** : Gestion automatique avec redirection 401

## E. Expliquer tout fonctionnement intéressant au sein de votre projet

### 1. Système d'intercepteurs HTTP

L'apiClient utilise des intercepteurs Axios pour :

- **Ajout automatique du token JWT** à chaque requête
- **Logging détaillé** en mode développement (URL, méthode, données)
- **Gestion centralisée des erreurs** :
  - Détection timeout (ECONNABORTED)
  - Détection erreurs réseau avec messages d'aide
  - Logout automatique sur 401 (token expiré)
  - Nettoyage AsyncStorage et redirection

### 2. Gestion des rôles dans les équipes

Système sophistiqué de rôles :

- **Role Attack** : 'handler' ou 'stack'
- **Role Defense** : 'chien' ou 'zone'
- Modification dynamique via `updateTeamRoleAttack()`
- Un joueur peut avoir différents rôles selon l'équipe

### 3. Géolocalisation des terrains

- Stockage des 4 coins du terrain en coordonnées GPS (POINT MySQL)
- Permet la délimitation précise des terrains
- Utilisé potentiellement pour le tracking GPS des joueurs

### 4. Gestion des matchs

- Statuts : 'finished' ou 'schedule'
- Home/Away pour chaque équipe
- Finalisation automatique avec calcul couleur (vert=victoire, rouge=défaite)
- Association multiple équipes via table de liaison

### 5. Système de couleurs personnalisables

- Table `color_user` avec codes hexadécimaux
- Permet personnalisation interface par utilisateur
- Mode couleur activable/désactivable

## F. Quels sont vos configurations ? (Fichiers de config à mettre dans le git, attention aux données sensibles.)

### Variables d'environnement (.env)

```env
EXPO_PUBLIC_API_URL=http://localhost:3300/api
```

### Configuration API Client

- **Timeout** : 10000ms (10 secondes)
- **Content-Type** : application/json
- **Base URL** : configurable selon environnement

### Données sensibles à NE PAS commiter

- Tokens JWT (stockés dans AsyncStorage)
- Mots de passe hashés (bcrypt)
- Credentials de base de données
- Clés API production

### À commiter

- Structure des tables SQL (`schemas.sql`)
- Procédures stockées (`users.sql`, `teams.sql`, `matches.sql`, `auth.sql`)
- Configuration TypeScript
- Services et types

## G. Tout document utile pour bien comprendre le projet.

### Technologies utilisées

- **Frontend** : React Native, Expo, TypeScript, Axios
- **Backend** : Node.js/Express (supposé), MySQL
- **Authentification** : JWT, bcrypt
- **Stockage local** : AsyncStorage
- **Navigation** : Expo Router

### Types TypeScript définis

#### User (types/user.ts - supposé)

```typescript
interface User {
  user_id: number;
  firstname: string;
  lastname: string;
  pseudo?: string;
  birthdate: string;
  email: string;
  user_weight?: number;
  user_height?: number;
  foot_size?: number;
  dominant_hand?: "left" | "right" | "ambidextrous";
  profile_picture?: string;
  user_type: "playeronly" | "coach";
}

interface LoginRequest {
  email: string;
  password: string;
}

interface LoginResponse {
  success: boolean;
  token: string;
  user: User;
}

interface RegisterUserData {
  firstname: string;
  lastname: string;
  email: string;
  password: string;
  birthdate: string;
  // ... autres champs optionnels
}
```

#### Team

```typescript
interface Team {
  id: number;
  team_name: string;
  logo?: string;
  playerCount?: number;
  coach_id?: number;
}

interface TeamPlayer {
  team_id: number;
  team_name: string;
  user_id: number;
  player_name: string;
  role_attack: "handler" | "stack";
  profile_picture?: string;
}
```

#### Match

```typescript
interface Match {
  id: number;
  team_name_1: string;
  team_name_2: string;
  team_score_1: number;
  team_score_2: number;
  team1_status: "home" | "away";
  team2_status: "home" | "away";
  date: string;
  status?: string;
  color?: string;
}
```

### Données de test disponibles

8 utilisateurs de test insérés (voir `schemas.sql`)

- 5 joueurs (playeronly)
- 1 coach
- 4 équipes configurées
- 1 match planifié

### Points d'attention

- Authentification requise pour la plupart des endpoints
- Gestion automatique de l'expiration de session
- Logging détaillé en mode développement
- Validation des données côté serveur via procédures stockées
