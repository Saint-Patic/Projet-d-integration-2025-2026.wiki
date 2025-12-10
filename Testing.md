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

### E. Bilan - Stratégie de test FrisTrack

#### Tests réalisés

##### Tests unitaires (Backend)

**Portée** : Routes `/api/teams` et `/api/users`

**Statistiques** :

- **Nombre de tests** : 26 tests unitaires
- **Fichiers testés** : `teams.test.js`
- **Coverage estimé** : ~85% des routes testées

**Points forts** :

- Validation exhaustive des paramètres (types, limites, caractères spéciaux)
- Gestion complète des erreurs (400, 404, 500)
- Tests des cas limites (NULL, 0, MAX_INT, négatifs)
- Simulation erreurs DB (timeout, connection refused)
- Mocking propre des dépendances (DB, auth)

**Points à améliorer** :

- Tests frontend inexistants (React Native components)
- Pas de tests pour routes `/auth`, `/matches`, `/fields`
- Coverage réel non mesuré (pas de rapport généré)

#### Méthodologie adoptée

##### 1. Approche TDD partielle

**Workflow actuel** :

```
1. Développement fonctionnalité
2. Écriture tests après implémentation
3. Refactoring si tests échouent
```

**Recommandation** : Adopter TDD complet

```
1. Écrire test (RED)
2. Implémenter minimum (GREEN)
3. Refactorer (REFACTOR)
```

##### 2. Tests par couches

| Couche       | État                             | Priority |
| ------------ | -------------------------------- | -------- |
| **Database** | Procédures testées indirectement | Haute    |
| **API**      | Routes partiellement testées     | Haute    |
| **Services** | Non testés séparément            | Moyenne  |
| **Frontend** | Aucun test                       | Haute    |
| **E2E**      | Non implémenté                   | Moyenne  |

##### 3. Outils utilisés

- Jest (test runner + assertions)
- Supertest (requêtes HTTP)
- Mocking natif Jest

#### Quand les tests sont-ils exécutés ?

```bash
npm test  -- <fichier de test># Lancement manuel
```

**Triggers idéaux** :

- Avant chaque commit (pre-commit hook)
- Sur chaque push (GitHub Actions)
- Avant merge PR
- Déploiement staging

#### Comment tester ?

##### Backend (API)

```bash
# Tests unitaires
cd server
npm test

# Tests spécifiques
npm test -- teams.test.js

# Coverage
npm test -- --coverage
```
