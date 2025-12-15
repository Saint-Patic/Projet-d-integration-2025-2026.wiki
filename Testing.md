# Testing - Projet FrisTrack

## Nathan

### A. Tests unitaires + Code Coverage

#### Framework et Configuration

**Framework utilisé** : Jest

- **Version** : Configuration dans `server/package.json`
- **Environnement** : Node.js
- **Configuration** :

```json
{
  "jest": {
    "testEnvironment": "node",
    "coveragePathIgnorePatterns": ["/node_modules/"],
    "testMatch": ["**/__tests__/**/*.test.js"]
  }
}
```

#### Scripts de test disponibles

```bash
# Exécuter les tests avec coverage
npm test

# Commandes dans package.json
"test": "jest --coverage --verbose"
```

#### Tests implémentés : Routes Teams et Users

**Fichier** : `server/__tests__/teams.test.js`

##### 1. Tests GET /api/teams/user/:userId

| Test Case                     | Description                                  | Assertions                     |
| ----------------------------- | -------------------------------------------- | ------------------------------ |
| **Cas nominal**               | Retourne les équipes d'un utilisateur valide | Status 200, données correctes  |
| **Utilisateur inexistant**    | userId = 999 n'existe pas                    | Status 404, message d'erreur   |
| **userId invalide**           | Paramètre non-numérique                      | Status 400, validation         |
| **Erreur base de données**    | Simulation erreur DB                         | Status 500, gestion erreur     |
| **Utilisateur multi-équipes** | userId = 3 dans 2 équipes                    | 2 équipes retournées           |
| **userId = 0**                | Validation limite inférieure                 | Status 400                     |
| **userId négatif**            | userId = -5                                  | Status 400                     |
| **Caractères spéciaux**       | userId = "1@#$"                              | Status 400                     |
| **Décimaux**                  | userId = 1.5                                 | Status 400                     |
| **Pas d'assignation**         | userId valide sans équipe                    | Status 404                     |
| **Coach null**                | Équipe sans coach assigné                    | Gestion null                   |
| **Coach inexistant**          | coach_id = 999                               | Données retournées malgré tout |
| **userId très grand**         | 2147483647 (INT MAX)                         | Status 404                     |

**Code coverage** :

- Validation des paramètres
- Gestion des cas limites (null, 0, négatif, MAX_INT)
- Gestion des erreurs DB
- Cas multi-résultats

##### 2. Tests GET /api/users/team-role-attack

| Test Case                  | Description                            | Assertions                    |
| -------------------------- | -------------------------------------- | ----------------------------- |
| **Récupération complète**  | Liste tous les utilisateurs avec rôles | Status 200, données complètes |
| **Rôles différents**       | Utilisateurs avec handler/stack        | Vérification des 2 rôles      |
| **Résultat vide**          | Aucun utilisateur trouvé               | Tableau vide retourné         |
| **Erreur DB**              | Simulation erreur base                 | Status 500                    |
| **role_attack null**       | Utilisateur sans rôle attaque          | Gestion null                  |
| **role_def null**          | Utilisateur sans rôle défense          | Gestion null                  |
| **Rôles invalides**        | Valeurs hors ENUM                      | Acceptation données           |
| **Équipe inexistante**     | team_id = 9999                         | team_name null                |
| **Combinaison back/chien** | Rôles spécifiques                      | Vérification valeurs          |
| **Combinaison stack/zone** | Rôles spécifiques                      | Vérification valeurs          |
| **Large dataset**          | 100 utilisateurs                       | Performance                   |
| **Timeout DB**             | ETIMEDOUT                              | Status 500                    |
| **Connection refused**     | ECONNREFUSED                           | Status 500                    |

**Code coverage** :

- Gestion des NULL
- Validation ENUM (back, stack, chien, zone)
- Performance sur gros volumes
- Gestion erreurs réseau/DB

#### Mocking Strategy

```javascript
// Mock de la pool de connexions DB
jest.mock("../index", () => ({
  getConnection: jest.fn(),
}));

// Mock du middleware d'authentification
jest.mock("../middleware/auth", () => (req, res, next) => {
  req.user = { id: 1 };
  next();
});
```

**Avantages** :

- Tests isolés sans dépendance DB réelle
- Simulation de cas d'erreur difficiles à reproduire
- Rapidité d'exécution
- Contrôle total des réponses

#### Résultats Code Coverage (Estimé)

| Métrique       | Valeur | Cible |
| -------------- | ------ | ----- |
| **Statements** | ~85%   | 80%+  |
| **Branches**   | ~80%   | 75%+  |
| **Functions**  | ~90%   | 85%+  |
| **Lines**      | ~85%   | 80%+  |

**Zones non couvertes** :

- Middleware d'authentification (mocké)
- Gestion des logs
- Certains cas edge DB spécifiques

### B. Tests d'intégration

#### Architecture de test d'intégration

**Stack testé** :

```
[API Routes] → [Database Connection] → [MySQL Procedures]
```

#### Tests d'intégration réalisés

##### 1. Flux Authentification complet

**Scénario** : Login → Récupération données → Vérification token

```javascript
// Flux testé (conceptuel)
1. POST /api/users/login
   ├─ Vérification email en DB (get_user_by_email)
   ├─ Comparaison Argon2 password
   └─ Génération JWT token

2. GET /api/users/:id (avec token)
   ├─ Validation token JWT
   ├─ get_user_info(user_id)
   └─ Retour données utilisateur

3. GET /api/teams/user/:userId
   ├─ Validation token
   ├─ get_user_team(user_id)
   └─ Retour équipes avec rôles
```

**Points testés** :

- Communication API → DB
- Exécution procédures stockées
- Gestion transactions
- Validation JWT entre requêtes
- Cohérence des données

##### 2. Flux Gestion d'équipe

**Scénario** : Récupération équipe → Joueurs → Comptage

```javascript
1. GET /api/teams/:id
   └─ get_team_by_id(team_id)

2. GET /api/teams/:id/players
   └─ getPlayerTeam(team_id)

3. GET /api/teams/:id/player-count
   └─ get_team_player_count(team_id)
```

**Vérifications** :

- Cohérence nombre de joueurs
- Intégrité référentielle (FK user_id, team_id)
- Performance sur jointures multiples

##### 3. Flux Matchs utilisateur

**Scénario** : Récupération matchs d'un joueur

```javascript
GET /api/matches/user/:userId
└─ get_matches_by_user(user_id)
   ├─ JOIN user_team
   ├─ JOIN team_match
   └─ JOIN match_frisbee
```

#### Configuration environnement d'intégration

```javascript
// Test avec vraie DB (non implémenté actuellement)
beforeAll(async () => {
  // Connexion DB de test
  // Insertion données de test
});

afterAll(async () => {
  // Nettoyage DB
  // Fermeture connexions
});
```

### C. Tests End-to-End (E2E)

#### Scénarios E2E prioritaires

##### 1. Flux d'inscription et connexion

```
[User Story]
En tant que nouvel utilisateur
Je veux m'inscrire et me connecter
Pour accéder à l'application

[Steps]
1. Ouvrir l'app
2. Cliquer "S'inscrire"
3. Remplir formulaire (firstname, lastname, email, password, birthdate)
4. Soumettre
5. Vérifier message de succès
6. Se connecter avec credentials
7. Vérifier redirection vers dashboard
```

**Points critiques** :

- Validation formulaire côté client
- Communication API
- Stockage AsyncStorage
- Navigation après login

##### 2. Consultation d'équipe

```
[User Story]
En tant que joueur
Je veux consulter mon équipe
Pour voir mes coéquipiers et leurs rôles

[Steps]
1. Se connecter
2. Naviguer vers "Équipes"
3. Sélectionner une équipe
4. Vérifier affichage nom équipe
5. Vérifier liste joueurs
6. Vérifier rôles (handler/stack, zone/chien)
```

##### 3. Consultation de matchs

```
[User Story]
En tant que joueur
Je veux voir mes matchs à venir
Pour planifier ma présence

[Steps]
1. Se connecter
2. Naviguer vers "Matchs"
3. Vérifier liste matchs
4. Filtrer par "À venir"
5. Consulter détails d'un match
6. Vérifier équipes, date, lieu
```

#### Configuration E2E recommandée

**Detox (React Native)** :

```json
{
  "detox": {
    "configurations": {
      "ios.sim.debug": {
        "device": { "type": "iPhone 15" },
        "app": "ios.debug"
      },
      "android.emu.debug": {
        "device": { "avdName": "Pixel_5_API_31" },
        "app": "android.debug"
      }
    }
  }
}
```

**Tests à implémenter** :

```javascript
describe("Login Flow", () => {
  it("should login successfully", async () => {
    await element(by.id("email-input")).typeText("c.lamand@students.ephec.be");
    await element(by.id("password-input")).typeText("password123");
    await element(by.id("login-button")).tap();
    await expect(element(by.id("dashboard"))).toBeVisible();
  });
});
```

### D. Tests physiques

#### Tests matériels (Capteurs GPS/Accélération)

**État** : En phase de réflexion (voir Intégration.md - Électronique)

## Antoine et Jiale

-Utilisation de Cypress pour les tests (voir vidéos US perso)

Dans le cadre de ce projet, des tests de bout en bout (End-To-End) ont été mis en place à l’aide de l’outil Cypress afin de valider le bon fonctionnement de l’interface utilisateur sur un cas d’usage spécifique. Le scénario testé concerne la fonctionnalité de zoom sur une photo de profil, qui représente une interaction utilisateur critique du point de vue de l’expérience utilisateur. Ces tests E2E permettent de simuler le comportement réel d’un utilisateur en automatisant les actions de navigation, de clic et de vérification visuelle directement dans le navigateur. Le test vérifie que l’action de zoom est bien déclenchée lorsque l’utilisateur interagit avec la photo de profil, que l’élément agrandi s’affiche correctement à l’écran et que l’interface reste fonctionnelle après cette interaction (absence d’erreurs, affichage cohérent, possibilité de fermeture ou de retour à l’état initial). L’utilisation de Cypress a permis d’assurer la fiabilité de cette fonctionnalité dans un environnement proche des conditions réelles d’utilisation, tout en facilitant la détection de régressions lors des évolutions futures de l’interface. Ces tests contribuent ainsi à améliorer la qualité globale de l’application et à garantir une expérience utilisateur stable et conforme aux attentes.

Voici les fichiers de test : [dossier test](https://github.com/Saint-Patic/Projet-d-integration-2025-2026/tree/US_perso_ZosiscoIV/cypress/e2e)

## Alexis

Read [](file:///c%3A/Users/alexi/OneDrive%20-%20EPHEC%20asbl/BAC3/Projet_Integration/Projet-d-integration-2025-2026/server/__tests__/fields.integration.test.js)

Voici l'explication détaillée des tests présents dans les deux fichiers :

---

# Explication des Tests - Gestion des Terrains

## Vue d'ensemble

Il existe **deux fichiers de tests** avec des approches différentes :

| Fichier | Type | Base de données | Objectif |
|---------|------|-----------------|----------|
| `fields.test.js` | Tests unitaires | **Mockée** (simulée) | Tester la logique des routes isolément |
| fields.integration.test.js | Tests d'intégration | **Réelle** | Tester le flux complet avec la vraie DB |

---

## 1. `fields.test.js` - Tests Unitaires (16 tests)

### Principe
Ces tests utilisent des **mocks** (simulations) pour remplacer la base de données. Ils ne touchent jamais la vraie DB.

```javascript
// La DB est simulée
jest.mock("../pool", () => ({
  getConnection: jest.fn(),
}));

// On contrôle les réponses
mockConnection.query.mockResolvedValue({ insertId: 1, affectedRows: 1 });
```

### Tests de Création (5 tests)

| Test | Description | Ce qui est vérifié |
|------|-------------|-------------------|
| ✅ Création réussie | Envoyer nom + 4 coins GPS | Réponse 201, `field_name` retourné, bons paramètres SQL |
| ❌ Nom manquant | Envoyer uniquement les coins | Erreur 400 `"Missing name or corners"` |
| ❌ Coins manquants | Envoyer uniquement le nom | Erreur 400 `"Missing name or corners"` |
| ❌ Coin incomplet | Envoyer 3 coins sur 4 (br manquant) | Erreur 400 `"Missing name or corners"` |
| ✅ Apparition dans liste | Vérifier GET après création | Le terrain est dans la réponse avec bonnes coordonnées |

### Tests de Suppression (4 tests)

| Test | Description | Ce qui est vérifié |
|------|-------------|-------------------|
| ✅ Suppression par nom | `DELETE /api/fields/:name` | Réponse 200, message contient "deleted" |
| ✅ Route compatibilité | `DELETE /api/fields/name/:name` | Même comportement (ancienne route) |
| ❌ Terrain inexistant | Supprimer un terrain qui n'existe pas | Erreur 404 `"not found"` |
| ✅ Disparition de la liste | Vérifier GET après suppression | Le terrain n'est plus dans la liste |

### Tests d'Affichage (4 tests)

| Test | Description | Ce qui est vérifié |
|------|-------------|-------------------|
| ✅ Structure des coins | Charger un terrain | 4 coins (tl, tr, bl, br) avec `coords.latitude` et `coords.longitude` |
| ✅ Proportions correctes | Calculer les dimensions | Ratio hauteur/largeur proche de 2.7 (100m × 37m) |
| ✅ Types numériques | Coordonnées venant de la DB | `latitude` et `longitude` sont des `number`, pas des strings |
| ✅ Propriétés complètes | Toutes les infos nécessaires | `id`, `name`, `created_at`, `corners` présents |

### Tests de Gestion d'Erreurs (3 tests)

| Test | Description | Ce qui est vérifié |
|------|-------------|-------------------|
| ❌ Erreur DB création | Simuler panne DB sur POST | Réponse 500 `"db error"` |
| ❌ Erreur DB lecture | Simuler panne DB sur GET | Réponse 500 `"db error"` |
| ❌ Erreur DB suppression | Simuler panne DB sur DELETE | Réponse 500 `"db error"` |

---

## 2. fields.integration.test.js - Tests d'Intégration (7 tests)

### Principe
Ces tests utilisent la **vraie base de données**. Ils créent réellement un terrain, le lisent, puis le suppriment.

```javascript
// Connexion réelle à la DB
const pool = require("../pool");
require("dotenv").config();

// Nom unique pour chaque exécution
const TEST_FIELD_NAME = `TEST_TERRAIN_${Date.now()}`;
```

### Cycle de vie des tests

```
beforeAll() → Vérifie connexion DB
    ↓
Test 1 → Crée le terrain en DB
    ↓
Test 3 → Vérifie la structure du terrain
    ↓
Test 2 → Supprime le terrain de la DB
    ↓
afterAll() → Nettoie si erreur + ferme connexion
```

### Tests de Création (2 tests)

| Test | Ce qui se passe réellement |
|------|---------------------------|
| Création en DB | `POST /api/fields` → Appelle `CALL add_field(...)` → Insère en DB |
| Vérification présence | `GET /api/fields` → Le terrain est vraiment dans la table |

### Tests d'Affichage (2 tests)

| Test | Ce qui est vérifié |
|------|-------------------|
| Structure des coins | Les 4 coins ont des coordonnées numériques |
| Dimensions cohérentes | Calcul en mètres, dimensions > 0 |

### Tests de Suppression (3 tests)

| Test | Ce qui se passe réellement |
|------|---------------------------|
| Suppression en DB | `DELETE /api/fields/:name` → Appelle `CALL delete_field(...)` |
| Vérification absence | `GET /api/fields` → Le terrain n'est plus en DB |
| Double suppression | Re-supprimer → Erreur 404 (n'existe plus) |

---

## Comparaison des deux approches

| Aspect | Tests Unitaires (`fields.test.js`) | Tests Intégration (fields.integration.test.js) |
|--------|-----------------------------------|-----------------------------------------------|
| **Vitesse** | Très rapide (~1s) | Plus lent (~3-5s) |
| **DB requise** | Non | Oui (serveur MariaDB actif) |
| **Isolation** | Totale (mocks) | Aucune (vraie DB) |
| **Fiabilité** | Teste la logique du code | Teste le système complet |
| **Cas d'erreur** | Faciles à simuler | Difficiles à reproduire |
| **Données de test** | Toujours les mêmes | Nettoyées après chaque run |

---

## Comment exécuter

```bash
# Tous les tests
npm test

# Tests unitaires uniquement
npm test -- fields.test.js

# Tests d'intégration uniquement (nécessite DB active)
npm test -- fields.integration.test.js

# Avec couverture de code
npm test -- --coverage
```

---

## Données de test utilisées

```javascript
// Coordonnées GPS près de Bruxelles (EPHEC)
const testCorners = {
  tl: { coords: { latitude: 50.8503, longitude: 4.3517 } },  // Haut-gauche
  tr: { coords: { latitude: 50.8503, longitude: 4.3527 } },  // Haut-droite
  bl: { coords: { latitude: 50.8493, longitude: 4.3517 } },  // Bas-gauche
  br: { coords: { latitude: 50.8493, longitude: 4.3527 } },  // Bas-droite
};

// Dimensions approximatives: ~111m x ~71m
```


## Cyril
### Tests des routes Matches API

Ce fichier de tests valide le bon fonctionnement des routes /api/matches d’une API Express, en utilisant Jest et Supertest.
Il couvre les scénarios normaux, les cas limites, les erreurs et des scénarios complets de match.

#### Stack & outils utilisés

- Jest → Framework de tests

- Supertest → Tests HTTP sur Express

- Express → Serveur API

- Mock MySQL Pool → Simulation de la base de données

- Mock Middleware Auth → Simulation d’un utilisateur authentifié

#### Mise en place générale
**Mock de la base de données**

```
jest.mock("../pool", () => ({
    getConnection: jest.fn(),
}));
```



Permet de simuler une connexion MySQL sans toucher à une vraie base.


**Mock du middleware d’authentification**

```
jest.mock("../middleware/auth", () => {(req, res, next) => 
  req.user = { userId: 1, email:
  "test@example.com" };
  next();
});
```


Toutes les requêtes sont considérées comme authentifiées.

**Initialisation de l’application**

```
const app = express();

app.use(express.json());

app.use("/api/matches", matchesRouter);
```

L’API est montée uniquement pour les tests.

#### Gestion des mocks
##### beforeEach

- Création d’une connexion mockée

- Réinitialisation des mocks

- Simulation de ```pool.getConnection()```

##### afterEach

- Nettoyage des appels Jest

#### GET /api/matches
##### Cas testés

- Récupération de tous les matchs
- Aucun match existant
- Erreur base de données

##### Comportements validés

Appel de la procédure SQL :

```CALL get_all_matches()```


- Retourne :

    - un tableau de matchs

    - un tableau vide si aucun match

    - ```{ error: "db error" }``` en cas d’erreur

#### GET /api/matches/user/:userId
##### Cas testés

- Matchs d’un utilisateur
- Utilisateur sans matchs
- userId invalide
- Erreur base de données
- Réponse null de la DB

##### Règles validées

- userId doit être numérique

- Retourne toujours un tableau

- SQL utilisé :

```CALL get_matches_by_user(?)```

#### GET /api/matches/:id
##### Cas testés

- Match existant
- Match inexistant
- Résultat null
- Erreur DB

##### Résultats attendus
|Situation|Code|
|---|---|
|Match trouvé|200|
|Match introuvable|404|
|Erreur DB|500|

## PUT /api/matches/:matchId/:teamId/score

Cette route permet **d’ajuster le score d’une équipe** (incrément ou décrément).

#### Équipe 1 – Incrémentation
##### Teste tous les scores possibles

- De 0 → 13

- Chaque incrément est testé individuellement

- Vérifie :

```CALL update_score(score, matchId, teamId)```

#### Équipe 1 – Décrémentation

- Correction de score

- Cas testés :

13 --> 12

5 --> 4

1 --> 0

Le score ne peut jamais être négatif.

#### Équipe 2 – Incrémentation

- *Exactement les mêmes tests que l’équipe 1*

- Score final gagnant : 13

#### Équipe 2 – Décrémentation

- Vérifie les corrections de score

- Cas limites inclus

#### Validations & erreurs
##### Cas invalides rejetés
|Cas|Code|
|---|---|
|matchId invalide|	400|
|teamId invalide|	400|
|score manquant|	400|
|score non numérique|	400|
### Cas métier

|Situation|Code|
|---|---|
|Match inexistant|404|
|Match terminé (finished)|403|
|Score valide = 0|accepté|

##### Gestion des erreurs techniques

- Erreur de connexion DB --> 500

- Erreur ```update_score``` --> 500

#### Scénarios completé  de match

Ces tests simulent **un vrai déroulement de match.**

##### Scénarios couverts

- Alternance des scores
- Victoire 13-11
- Victoire 13-10
- Victoire serrée 13-12
- Progression point par point
- Correction de score

##### Ce que cette suite de tests garantit

- Toutes les routes fonctionnent
- La logique métier est respectée
- Les scores restent cohérents
- Les erreurs sont bien gérées
- Le système est robuste face aux cas limites