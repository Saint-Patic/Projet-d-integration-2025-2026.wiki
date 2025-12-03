# Sécurité du Projet FrisTrack

## 1. Analyse de Sécurité - Risques et Contre-mesures

### 1.1 Authentification et Autorisation

#### Risques identifiés

- **Attaques par force brute** sur les endpoints de login
- **Vol de session** via interception de tokens JWT
- **Accès non autorisé** aux données des autres utilisateurs
- **Session hijacking** si le token est compromis

#### Contre-mesures implémentées

**Hashage des mots de passe**

```typescript
// Côté serveur (supposé) - bcrypt
password_hash: "$2y$10$..."; // Stockage bcrypt dans la DB
```

- Algorithme : bcrypt avec salt
- Coût : 10 rounds minimum
- Jamais de stockage en clair

**Tokens JWT pour l'authentification**

```typescript
// apiClient.ts - Ajout automatique du token
const token = await AsyncStorage.getItem("authToken");
if (token) {
  config.headers.Authorization = `Bearer ${token}`;
}
```

- Token stocké de manière sécurisée dans AsyncStorage
- Transmission via header `Authorization: Bearer`
- Expiration automatique gérée (redirection 401)

**Gestion de l'expiration de session**

```typescript
// Déconnexion automatique sur token expiré
if (error.response?.status === 401) {
  await AsyncStorage.multiRemove(["authToken", "userData"]);
  router.replace("/");
}
```

**Validation des emails uniques**

```sql
-- Procédure check_email_for_registration
SELECT user_id FROM users WHERE email = p_email;
```

### 1.2 Sécurité de la Base de Données

#### Risques identifiés

- **Injection SQL** via paramètres non validés
- **Accès direct à la DB** sans authentification
- **Exposition de données sensibles** (mots de passe)
- **Modification non autorisée** des données

#### Contre-mesures implémentées

**Procédures stockées paramétrées**

```sql
-- Utilisation de paramètres (IN p_email)
CREATE PROCEDURE get_user_by_email(IN p_email VARCHAR(100))
BEGIN
    SELECT email, password_hash FROM users WHERE email = p_email;
END$$
```

- Prévention des injections SQL
- Validation au niveau DB
- Séparation logique métier/données

**Contraintes d'unicité**

```sql
-- Contraintes sur tables
email VARCHAR(100) NOT NULL UNIQUE,
pseudo VARCHAR(50) UNIQUE,
UNIQUE KEY unique_user_team (user_id, team_id),
UNIQUE KEY unique_match_team (match_id, team_id)
```

**Clés étrangères et intégrité référentielle**

```sql
FOREIGN KEY (user_id) REFERENCES users(user_id),
FOREIGN KEY (team_id) REFERENCES team(team_id),
FOREIGN KEY (coach_id) REFERENCES users(user_id)
```

**Types ENUM pour valeurs contraintes**

```sql
user_type ENUM('playeronly', 'coach'),
label ENUM('finished','schedule'),
role_attack ENUM('back', 'stack'),
home_away_team ENUM('home', 'away')
```

**Améliorations recommandées**

- Chiffrement des données sensibles au repos
- Audit logs pour traçabilité
- Limitation des tentatives de connexion
- Rate limiting sur les endpoints sensibles

### 1.3 Sécurité de l'API REST

#### Risques identifiés

- **Exposition d'endpoints non protégés**
- **Attaques CORS** depuis domaines non autorisés
- **DDoS** et surcharge serveur
- **Man-in-the-Middle** sur connexions non chiffrées

#### Contre-mesures implémentées

**Authentification requise**

```typescript
// Intercepteur automatique - apiClient.ts
const token = await AsyncStorage.getItem("authToken");
if (token) {
  config.headers.Authorization = `Bearer ${token}`;
}
```

- Tous les endpoints nécessitent un token valide
- Vérification côté serveur avant traitement

**Timeout des requêtes**

```typescript
const apiClient = axios.create({
  baseURL: getBaseURL(),
  timeout: 10000, // 10 secondes
  headers: { "Content-Type": "application/json" },
});
```

- Protection contre requêtes suspendues
- Détection de timeouts (ECONNABORTED)

**Gestion centralisée des erreurs**

```typescript
// Logging et gestion des erreurs réseau
if (error.code === "ECONNABORTED") {
  console.error("Request timeout");
} else if (error.message === "Network Error") {
  console.error("Network Error - Possible causes...");
}
```

**Validation des données entrantes**

```typescript
// Validation email
checkEmail: async (email: string) => {
  const response = await apiClient.post("/auth/check-email", { email });
  return response.data;
};
```

**Améliorations recommandées**

- HTTPS obligatoire en production
- Configuration CORS stricte
- Rate limiting (limite de requêtes par IP)
- Validation des inputs côté serveur (joi, express-validator)
- API versioning (v1, v2)

### 1.4 Sécurité Mobile (React Native)

#### Risques identifiés

- **Stockage insécurisé** de données sensibles
- **Reverse engineering** de l'application
- **Interception réseau** sur réseaux publics
- **Accès aux données locales** en cas de vol de l'appareil

#### Contre-mesures implémentées

**Stockage sécurisé avec AsyncStorage**

```typescript
// authUtils.ts - Sauvegarde sécurisée
async saveAuth(token: string, user: User): Promise<void> {
    await AsyncStorage.multiSet([
        ["authToken", token],
        ["userData", JSON.stringify(user)]
    ]);
}
```

- AsyncStorage chiffré sur iOS (Keychain)
- Isolation par application

**Nettoyage des données sensibles**

```typescript
async clearAuth(): Promise<void> {
    await AsyncStorage.multiRemove(["authToken", "userData"]);
}
```

- Déconnexion complète
- Suppression token + données utilisateur

**Pas de données sensibles en clair**

- Mots de passe jamais stockés localement
- Seul le token JWT est conservé
- Password_hash uniquement côté serveur

**Améliorations recommandées**

- Utiliser `expo-secure-store` pour données ultra-sensibles
- Certificate pinning pour HTTPS
- Obfuscation du code JavaScript
- Detection de jailbreak/root
- Biométrie pour authentification locale

### 1.5 Sécurité du Code

#### Risques identifiés

- **Exposition de secrets** dans le code
- **Dépendances vulnérables** (npm packages)
- **Logs exposant des données sensibles**
- **Code malveillant** injecté

#### Contre-mesures implémentées

**Variables d'environnement**

```typescript
// Pas de hardcoding d'URLs
const getBaseURL = () => {
  return process.env.EXPO_PUBLIC_API_URL || "http://localhost:3300/api";
};
```

**Logging conditionnel**

```typescript
if (__DEV__) {
  console.log("API Request:", { url, method, data });
}
```

- Logs désactivés en production
- Informations sensibles masquées

**Gestion des erreurs sans exposition**

```typescript
catch (error: any) {
    console.error("Error fetching user data:", {
        message: error.message,
        status: error.response?.status
        // Pas de stacktrace complète exposée
    });
    throw error;
}
```

**Améliorations recommandées**

- Fichier `.env` dans `.gitignore`
- Scan de dépendances avec `npm audit`
- Utilisation de `dotenv-safe` pour validation
- Secrets management (AWS Secrets Manager, Azure Key Vault)
- Linting de sécurité (eslint-plugin-security)

## 2. Diagramme de Flux de Données (DFD)

### Niveau 0 - Vue d'ensemble

```
┌─────────────┐
│   Joueur    │
│   (User)    │
└──────┬──────┘
       │ Credentials
       ▼
┌─────────────────────────────────┐
│   Application FrisTrack         │
│   (React Native + API REST)     │
└──────┬──────────────────────────┘
       │ JWT Token
       │ Requêtes SQL (via procédures)
       ▼
┌─────────────────────────────────┐
│   Base de Données MySQL         │
│   (fristrack)                   │
└─────────────────────────────────┘
```

### Niveau 1 - Flux détaillé

```
┌──────────┐
│ Utilisateur│
└─────┬─────┘
      │
      │ 1. Login (email, password)
      ▼
┌─────────────────┐
│  Auth Service   │────────┐
└─────┬───────────┘        │ 2. get_user_by_email(email)
      │                    ▼
      │              ┌──────────┐
      │              │   DB     │
      │              │  users   │
      │              └────┬─────┘
      │ 3. JWT Token      │
      │    + User Data    │ 4. email, password_hash
      │ ◄─────────────────┘
      ▼
┌─────────────────┐
│  AsyncStorage   │
│  - authToken    │
│  - userData     │
└─────┬───────────┘
      │
      │ 5. Requêtes authentifiées
      │    Header: Bearer <token>
      ▼
┌─────────────────────────────────────┐
│         API REST Endpoints          │
├─────────────────────────────────────┤
│ /users/*      │ userService         │
│ /teams/*      │ getTeams            │
│ /matches/*    │ getMatches          │
│ /fields/*     │ fieldService        │
└─────────┬───────────────────────────┘
          │
          │ 6. Procédures stockées
          ▼
    ┌──────────────────────────┐
    │   Base de Données        │
    ├──────────────────────────┤
    │ ✓ get_user_info()        │
    │ ✓ get_all_teams()        │
    │ ✓ get_all_matches()      │
    │ ✓ update_user_profile()  │
    │ ✓ get_team_by_id()       │
    └──────────────────────────┘
```

### Flux d'authentification détaillé

```
[Mobile App] ──1. POST /users/login──> [API]
                {email, password}
                                         │
                                         │ 2. get_user_by_email(email)
                                         ▼
                                      [MySQL]
                                      users table
                                         │
                                         │ 3. Return email, password_hash
                                         ▼
                                      [API]
                                      bcrypt.compare()
                                         │
                  ┌──────────────────────┤
                  │                      │
            ✓ Match                ✗ No Match
                  │                      │
                  ▼                      ▼
            Generate JWT           Return 401
            Sign with secret
                  │
                  │ 4. Return {success: true, token, user}
                  ▼
            [Mobile App]
            authUtils.saveAuth()
                  │
                  ▼
            [AsyncStorage]
            - authToken: "eyJhbG..."
            - userData: {...}
```

## 3. Résultats d'Analyse de Sécurité

### 3.1 Checklist de Sécurité

| Élément                  | Status | Détail                       |
| ------------------------ | ------ | ---------------------------- |
| **Authentification**     |
| Hashage mot de passe     |        | bcrypt avec salt             |
| JWT Token                |        | Bearer token dans headers    |
| Expiration session       |        | Gestion 401 automatique      |
| Email unique             |        | Contrainte DB + validation   |
| **Base de Données**      |
| Procédures stockées      |        | Protection injection SQL     |
| Clés étrangères          |        | Intégrité référentielle      |
| Contraintes UNIQUE       |        | users, user_team, team_match |
| Types ENUM               |        | Validation valeurs           |
| Chiffrement au repos     |        | Recommandé pour prod         |
| **API REST**             |
| Auth requise             |        | Token JWT obligatoire        |
| Timeout                  |        | 10 secondes                  |
| HTTPS                    |        | Obligatoire en production    |
| CORS configuré           |        | À configurer                 |
| **Application Mobile**   |
| AsyncStorage             |        | Stockage sécurisé            |
| Pas de secrets hardcodés |        | Variables d'environnement    |
| Logs conditionnels       |        | Désactivés en prod           |
| **Code**                 |
| Variables d'env          |        | EXPO_PUBLIC_API_URL          |
| Validation inputs        |        | Partielle                    |
| Dépendances à jour       |        | npm audit requis             |
| Code review              |        | À systématiser               |

### 3.2 Tests de Sécurité Recommandés

#### Tests manuels effectués

- Connexion avec mauvais credentials → 401
- Accès endpoint sans token → 401
- Token expiré → Déconnexion auto
- Email déjà utilisé → Erreur inscription

#### Outils d'analyse recommandés

**1. OWASP ZAP** (Zed Attack Proxy)

```bash
# Scan automatisé de l'API
zap-cli quick-scan http://localhost:3300/api
```

- Test injection SQL
- Test XSS
- Test authentification
- Scan vulnérabilités OWASP Top 10

**2. npm audit**

```bash
# Scan des dépendances vulnérables
npm audit
npm audit fix
```

**3. SQLMap** (Test injection SQL)

```bash
# Test endpoints potentiellement vulnérables
sqlmap -u "http://localhost:3300/api/users/1" --cookie="token=..."
```

**4. Burp Suite**

- Interception requêtes HTTP
- Modification headers/body
- Test authentification
- Fuzzing inputs

**5. SonarQube**

```bash
# Analyse qualité et sécurité du code
sonar-scanner
```

- Détection code vulnérable
- Secrets exposés
- Code smells sécurité

## Annexe : Configuration Sécurité Recommandée

### Fichier .env (À NE PAS commiter)

```env
# .env
EXPO_PUBLIC_API_URL=https://api.fristrack.com/v1
JWT_SECRET=votre_secret_ultra_securise_64_caracteres_minimum
DB_HOST=localhost
DB_USER=fristrack_user
DB_PASSWORD=mot_de_passe_complexe_32_caracteres
DB_NAME=fristrack
BCRYPT_ROUNDS=12
```

### Configuration CORS Serveur

```javascript
// server.js
const cors = require("cors");

app.use(
  cors({
    origin: ["https://fristrack.app", "exp://localhost:8081"],
    credentials: true,
    methods: ["GET", "POST", "PUT", "DELETE"],
    allowedHeaders: ["Content-Type", "Authorization"],
  })
);
```

### Rate Limiting

```javascript
const rateLimit = require("express-rate-limit");

const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 5, // 5 tentatives max
  message: "Trop de tentatives, réessayez plus tard",
});

app.post("/api/users/login", loginLimiter, loginController);
```

### Helmet.js (Headers sécurité)

```javascript
const helmet = require("helmet");
app.use(helmet());
```
