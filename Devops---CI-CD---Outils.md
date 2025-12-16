# DevOps - CI/CD - Outils

## Quelles automatisations avez-vous mis en place ? Au niveau déploiement, test, etc… ?

### 1. CI/CD avec GitHub Actions

Notre pipeline CI/CD est configuré dans `.github/workflows/build.yml` et s'exécute automatiquement à chaque push/PR sur `main` :

**Automatisations actives :**

**SonarCloud** : Analyse de qualité du code (coverage, bugs, code smells)
- Coverage actuel : 68%
- Quality Gate : Passed ✅

**Trivy** : Scan de sécurité (vulnérabilités npm, mauvaises configurations)
- Résultats uploadés automatiquement dans GitHub Security

**Biome** : Linter + Formatter automatique
- Configuration dans `biome.json` (frontend + backend)
- Format unifié entre tous les membres
- 10x plus rapide qu'ESLint + Prettier

---

### 2. Tests automatisés

**Backend (Jest) :**
- Tests unitaires : `server/__tests__/matches.test.js` et `teams.test.js`
- Exécution automatique via GitHub Actions
- Coverage inclus dans SonarCloud

**Frontend :**
- Tests E2E manuels (pas d'automatisation CI/CD actuellement)

---

### 3. Déploiement backend

**Serveur de production (VPS Cyril) :**
- **PM2** : Gestion du processus Node.js (auto-restart, monitoring)
  - Configuration : `ecosystem.config.js`
  - 2 instances en mode cluster
- **Nginx** : Reverse proxy + SSL (Let's Encrypt)
- **MariaDB** : Base de données locale

**Déploiement :**
- ⚠️ Manuel actuellement (git pull + pm2 restart)
- Pas de webhook GitHub configuré

---

### 4. Sauvegardes

**Base de données :**
- Pas de sauvegarde automatique configurée actuellement
- Recommandation : Ajouter cron quotidien avec mysqldump

---

### 5. Build application mobile

**EAS Build (Expo) :**
- Configuration dans `eas.json`
- Build APK Android : Manuel (`eas build --platform android`)
- Pas d'automatisation CI/CD pour les builds mobiles

---

## Quels outils utiles avez-vous utilisés pour gérer votre projet ?

### 1. SonarCloud - Qualité du code

Outil de révision automatique de code vu durant le cours de gestion de projet avancé.

**Configuration :** `sonar-project.properties`
```properties
sonar.projectKey=Saint-Patic_Projet-d-integration-2025-2026
sonar.organization=saint-patic
sonar.sources=FrisTrack,server
sonar.exclusions=**/node_modules/**,**/__tests__/**
```

**Métriques surveillées :**
- Coverage : 68%
- Bugs : 0 critiques
- Vulnérabilités : 0
- Code Smells : En diminution

**Bénéfice :** Norme unique de code pour toute l'équipe.

---

### 2. Trivy - Sécurité

Scanner de vulnérabilités vu durant le cours de gestion de projet avancé.

**Intégration :** GitHub Actions (`.github/workflows/build.yml`)

**Fonction :** Vérifie les dépendances npm et détecte les failles de sécurité.

**Résultats :** Uploadés automatiquement dans GitHub Security tab.

---

### 3. Biome - Linter + Formatter

Outil découvert lors de la présentation d'un autre groupe durant le cours de gestion de projet.

**Configuration :** `biome.json` (frontend + backend)

**Avantages :**
- Format unifié entre tous les membres
- 10x plus rapide qu'ESLint + Prettier
- 1 seul outil pour linting + formatting

**Utilisation :**
```bash
npm run lint    # Vérifier
npm run format  # Formater
npm run check   # Vérifier + formater
```

Pour plus de détails, voir la page [Intégration](https://github.com/Saint-Patic/Projet-d-integration-2025-2026/wiki/Intégration).

---

### 4. PM2 - Monitoring backend

**Fonction :** Gestion et monitoring du backend Node.js en production.

**Configuration :** `ecosystem.config.js` (2 instances en mode cluster)

**Commandes utilisées :**
```bash
pm2 list       # Liste des processus
pm2 logs       # Logs en temps réel
pm2 restart    # Redémarrage
pm2 monit      # Dashboard
```

---

### 5. GitHub Projects - Gestion des tâches

**Organisation :** Board Kanban avec colonnes (Backlog, Sprint N, In Progress, Done)

**Labels utilisés :**
- `sprint-1` à `sprint-5` : Identification des sprints
- `frontend`, `backend`, `db`, `tests` : Domaine technique
- `bug`, `enhancement`, `documentation` : Type de tâche

---

### 6. Discord - Communication

**Organisation :**
- Canaux spécialisés : `#general`, `#backend`, `#frontend`, `#bugs`, `#docs`
- Daily Scrum quotidiens (9h)
- Webhooks GitHub configurés (notifications automatiques)

---

### 7. Git/GitHub - Versionning

**Stratégie de branches :**
- `main` : Production (protégé, nécessite PR)
- `feature/nom` : Nouvelles fonctionnalités
- `bugfix/nom` : Corrections de bugs

**Conventions de commits :** Conventional Commits (`feat:`, `fix:`, `docs:`, etc.)

---

## Résumé

| Outil             | Fonction                  | Automatisation     |
|-------------------|---------------------------|--------------------|
| **SonarCloud**    | Qualité du code           | ✅ À chaque push   |
| **Trivy**         | Sécurité                  | ✅ À chaque push   |
| **Biome**         | Linter + Formatter        | ✅ Pre-commit      |
| **GitHub Actions**| CI/CD                     | ✅ À chaque push   |
| **PM2**           | Monitoring backend        | ✅ Auto-restart    |
| **GitHub Projects**| Gestion des tâches       | ⚠️ Manuel          |
| **Discord**       | Communication             | ✅ Webhooks        |

**Taux d'automatisation : ~70%**
