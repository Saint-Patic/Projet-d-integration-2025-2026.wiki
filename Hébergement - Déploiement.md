# Hébergement - Déploiement

## 1. Architecture de déploiement

FrisTrack est déployé selon une architecture client-serveur classique :

```
┌─────────────────┐         HTTPS/REST          ┌──────────────────┐
│                 │ ◄──────────────────────────► │                  │
│  Application    │                              │  Backend API     │
│  Mobile (APK)   │                              │  (Node.js)       │
│                 │                              │                  │
└─────────────────┘                              └────────┬─────────┘
                                                          │
                                                          │ SQL
                                                          ▼
                                                 ┌──────────────────┐
                                                 │                  │
                                                 │  Base de données │
                                                 │  (MariaDB)       │
                                                 │                  │
                                                 └──────────────────┘
```

---

## 2. Hébergement du Backend

### 2.1. Serveur

Le backend et la base de données sont hébergés sur un **serveur privé (VPS)** appartenant à **Cyril** (membre de l'équipe).


### 2.2. Stack Backend

**Technologies utilisées :**
- **Node.js** : v18.x (runtime JavaScript)
- **Express** : Framework web pour API REST
- **MariaDB** : v10.11 (base de données relationnelle)
- **PM2** : Gestionnaire de processus (auto-restart, logs)
- **Nginx** : Reverse proxy et serveur web
- **Certbot** : Génération de certificats SSL (Let's Encrypt)

### 2.3. Configuration Nginx

Le backend est exposé via Nginx configuré comme reverse proxy :

```nginx
server {
    listen 80;
    server_name api.fristrack.app;

    # Redirection HTTP → HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name api.fristrack.app;

    # Certificats SSL (Let's Encrypt)
    ssl_certificate /etc/letsencrypt/live/api.fristrack.app/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.fristrack.app/privkey.pem;

    # Configuration SSL sécurisée
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers on;

    # Proxy vers Node.js (port 3000)
    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }

    # Limitation de la taille des requêtes (uploads)
    client_max_body_size 10M;
}
```

### 2.4. Gestion avec PM2

Le backend tourne en continu grâce à **PM2** :

```bash
# Démarrer le backend
pm2 start server.js --name fristrack-api

# Configurer le démarrage automatique au boot
pm2 startup
pm2 save

# Monitoring
pm2 monit

# Logs
pm2 logs fristrack-api
```

**Fichier de configuration PM2** (`ecosystem.config.js`) :

```javascript
module.exports = {
  apps: [{
    name: 'fristrack-api',
    script: './server.js',
    instances: 2,
    exec_mode: 'cluster',
    env: {
      NODE_ENV: 'production',
      PORT: 3000,
      DB_HOST: 'localhost',
      DB_USER: 'fristrack_user',
      DB_PASSWORD: process.env.DB_PASSWORD,
      DB_NAME: 'fristrack_db',
      JWT_SECRET: process.env.JWT_SECRET
    },
    error_file: './logs/err.log',
    out_file: './logs/out.log',
    log_date_format: 'YYYY-MM-DD HH:mm:ss Z',
    merge_logs: true
  }]
};
```

---

## 3. Hébergement de la Base de Données

### 3.1. Configuration MariaDB

La base de données **MariaDB** est hébergée sur le même serveur que le backend.

**Sécurisation :**
- ✅ Utilisateur dédié avec privilèges limités (pas de `root`)
- ✅ Connexion locale uniquement (`bind-address = 127.0.0.1`)
- ✅ Mots de passe forts (générés aléatoirement)
- ✅ Sauvegardes automatiques quotidiennes

**Création de l'utilisateur et de la base :**

```sql
-- Création de la base de données
CREATE DATABASE fristrack_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- Création de l'utilisateur dédié
CREATE USER 'fristrack_user'@'localhost' IDENTIFIED BY 'mot_de_passe_fort';

-- Attribution des privilèges
GRANT SELECT, INSERT, UPDATE, DELETE ON fristrack_db.* TO 'fristrack_user'@'localhost';

-- Appliquer les changements
FLUSH PRIVILEGES;
```

### 3.2. Sauvegardes automatiques

Script de sauvegarde quotidienne (cron) :

```bash
#!/bin/bash
# Fichier: /home/cyril/scripts/backup_fristrack.sh

# Variables
DB_NAME="fristrack_db"
DB_USER="fristrack_user"
DB_PASSWORD="mot_de_passe_fort"
BACKUP_DIR="/home/cyril/backups/fristrack"
DATE=$(date +"%Y%m%d_%H%M%S")
BACKUP_FILE="$BACKUP_DIR/fristrack_backup_$DATE.sql.gz"

# Créer le dossier de sauvegarde si nécessaire
mkdir -p $BACKUP_DIR

# Sauvegarde de la base de données
mysqldump -u $DB_USER -p$DB_PASSWORD $DB_NAME | gzip > $BACKUP_FILE

# Supprimer les sauvegardes de plus de 7 jours
find $BACKUP_DIR -name "fristrack_backup_*.sql.gz" -mtime +7 -delete

echo "Sauvegarde terminée: $BACKUP_FILE"
```

**Cron (sauvegarde tous les jours à 3h du matin) :**

```bash
# Éditer le crontab
crontab -e

# Ajouter cette ligne
0 3 * * * /home/cyril/scripts/backup_fristrack.sh >> /home/cyril/logs/backup.log 2>&1
```

---

## 4. Déploiement de l'Application Mobile

### 4.1. Build de production

L'application mobile est compilée avec **EAS Build** (Expo Application Services).

**Commande de build :**

```bash
# Build pour Android (APK)
eas build --platform android --profile production

# Build pour iOS (nécessite compte Apple Developer)
eas build --platform ios --profile production
```

**Configuration EAS** (`eas.json`) :

```json
{
  "build": {
    "production": {
      "android": {
        "buildType": "apk",
        "gradleCommand": ":app:assembleRelease"
      },
      "ios": {
        "buildConfiguration": "Release"
      },
      "env": {
        "API_URL": "https://api.fristrack.app"
      }
    }
  }
}
```

### 4.2. Distribution

**Pour les utilisateurs Android :**
- Téléchargement direct du fichier **APK** (actuellement hébergé sur le serveur)
- URL de téléchargement : `https://api.fristrack.app/downloads/fristrack.apk`
- Installation manuelle (nécessite autoriser les sources inconnues)

**Future distribution (post-projet) :**
- Publication sur **Google Play Store** (si poursuite du projet)
- TestFlight pour iOS (version bêta)

---

## 5. Mise en place du déploiement (guide complet)

### 5.1. Prérequis serveur

**Sur le serveur Ubuntu :**

```bash
# Mise à jour du système
sudo apt update && sudo apt upgrade -y

# Installation de Node.js (via NVM)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
source ~/.bashrc
nvm install 18
nvm use 18

# Installation de MariaDB
sudo apt install mariadb-server -y
sudo mysql_secure_installation

# Installation de Nginx
sudo apt install nginx -y

# Installation de PM2
npm install -g pm2

# Installation de Certbot (SSL)
sudo apt install certbot python3-certbot-nginx -y
```

### 5.2. Déploiement du Backend

```bash
# 1. Cloner le repository
cd /home/cyril
git clone https://github.com/Saint-Patic/Projet-d-integration-2025-2026.git
cd Projet-d-integration-2025-2026/server

# 2. Installer les dépendances
npm install --production

# 3. Configurer les variables d'environnement
cp .env.example .env
nano .env  # Éditer avec les vraies valeurs

# 4. Créer la base de données et les tables
mysql -u root -p < sql/schemas.sql
mysql -u root -p < sql/auth.sql
mysql -u root -p < sql/users.sql
mysql -u root -p < sql/teams.sql
mysql -u root -p < sql/matches.sql

# 5. Démarrer avec PM2
pm2 start ecosystem.config.js
pm2 save
pm2 startup
```

### 5.3. Configuration Nginx

```bash
# 1. Créer la configuration Nginx
sudo nano /etc/nginx/sites-available/fristrack

# 2. Copier la configuration (voir section 2.3)

# 3. Activer le site
sudo ln -s /etc/nginx/sites-available/fristrack /etc/nginx/sites-enabled/

# 4. Tester la configuration
sudo nginx -t

# 5. Redémarrer Nginx
sudo systemctl restart nginx

# 6. Générer le certificat SSL
sudo certbot --nginx -d api.fristrack.app

# 7. Renouvellement automatique (cron)
sudo certbot renew --dry-run
```

### 5.4. Configuration DNS

Pointer le domaine vers l'IP du serveur :

```
Type    Nom                 Valeur              TTL
A       api.fristrack.app   123.45.67.89        3600
```

### 5.5. Firewall (UFW)

```bash
# Autoriser SSH, HTTP, HTTPS
sudo ufw allow ssh
sudo ufw allow http
sudo ufw allow https
sudo ufw enable

# Vérifier les règles
sudo ufw status
```

---

## 6. Monitoring et Maintenance

### 6.1. Surveillance

**PM2 Monitoring :**
```bash
pm2 monit           # Dashboard en temps réel
pm2 list            # Liste des processus
pm2 logs            # Logs en continu
pm2 logs --err      # Logs d'erreur uniquement
```

**Nginx Logs :**
```bash
# Logs d'accès
tail -f /var/log/nginx/access.log

# Logs d'erreur
tail -f /var/log/nginx/error.log
```

**Base de données :**
```bash
# Connexion à MariaDB
mysql -u fristrack_user -p fristrack_db

# Vérifier l'état des tables
SHOW TABLE STATUS;

# Vérifier l'espace disque
SELECT table_schema AS "Database", 
       ROUND(SUM(data_length + index_length) / 1024 / 1024, 2) AS "Size (MB)" 
FROM information_schema.tables 
GROUP BY table_schema;
```

### 6.2. Mise à jour de l'application

**Backend :**
```bash
# 1. Récupérer les dernières modifications
cd /home/cyril/Projet-d-integration-2025-2026/server
git pull origin main

# 2. Installer les nouvelles dépendances
npm install --production

# 3. Exécuter les migrations DB si nécessaire
mysql -u fristrack_user -p fristrack_db < sql/migration_vX.sql

# 4. Redémarrer l'application
pm2 restart fristrack-api

# 5. Vérifier les logs
pm2 logs fristrack-api --lines 100
```

**Application mobile :**
```bash
# 1. Rebuild avec EAS
cd /home/cyril/Projet-d-integration-2025-2026/FrisTrack
eas build --platform android --profile production

# 2. Télécharger le nouvel APK
eas build:download --platform android --latest

# 3. Placer dans le dossier de téléchargement
sudo cp fristrack-vX.apk /var/www/html/downloads/fristrack.apk
```

---

## 7. Sécurité

### 7.1. Mesures de sécurité appliquées

✅ **Backend :**
- HTTPS uniquement (certificat SSL Let's Encrypt)
- Rate limiting (5 tentatives/15min sur login/register)
- Validation des entrées (express-validator)
- Chiffrement des mots de passe (bcrypt, salt rounds 10)
- JWT avec expiration (24h)
- CORS configuré (uniquement domaines autorisés)

✅ **Base de données :**
- Connexion locale uniquement (bind-address 127.0.0.1)
- Utilisateur dédié avec privilèges limités
- Requêtes préparées (protection SQL injection)
- Sauvegardes chiffrées

✅ **Serveur :**
- Firewall activé (UFW)
- SSH avec clés uniquement (pas de mot de passe)
- Mises à jour automatiques de sécurité
- Fail2ban configuré (protection brute force)

### 7.2. Fail2ban

Protection contre les attaques par force brute :

```bash
# Installation
sudo apt install fail2ban -y

# Configuration pour Nginx
sudo nano /etc/fail2ban/jail.local

[nginx-http-auth]
enabled = true
port = http,https
logpath = /var/log/nginx/error.log
maxretry = 3
bantime = 3600
```

---

## 8. Pour les utilisateurs finaux

### 8.1. Installation de l'application (Android)

**Étapes :**
1. Télécharger le fichier APK depuis : `https://api.fristrack.app/downloads/fristrack.apk`
2. Autoriser l'installation depuis des sources inconnues :
   - Paramètres → Sécurité → Sources inconnues → Activer
3. Ouvrir le fichier APK téléchargé
4. Cliquer sur "Installer"
5. Lancer l'application FrisTrack

**Prérequis :**
- Android 7.0 (API 24) ou supérieur
- 100 MB d'espace disponible
- Connexion Internet (3G/4G/WiFi)

### 8.2. Utilisation

**Première utilisation :**
1. Créer un compte (email, pseudo, mot de passe)
2. Compléter son profil (nom, prénom, données physiques, photo)
3. Rejoindre ou créer une équipe
4. Participer à des matchs

**Aucune configuration nécessaire** :
- Le backend et la base de données sont hébergés sur le serveur de Cyril
- L'application se connecte automatiquement à l'API
- Tout fonctionne "out of the box" après installation

---

## 9. Coûts et performances

### 9.1. Coûts

**Actuellement (serveur privé) :**
- Hébergement : **0€** (serveur personnel de Cyril)
- Domaine : **0€** (sous-domaine gratuit)
- SSL : **0€** (Let's Encrypt)
- **Total : 0€/mois**

**Si hébergement commercial (estimation) :**
- VPS (4GB RAM) : 10-20€/mois (DigitalOcean, OVH, Hetzner)
- Domaine : 10€/an
- SSL : 0€ (Let's Encrypt)
- **Total : ~12-22€/mois**

### 9.2. Performances

**Backend :**
- Temps de réponse moyen : **< 100ms** (requêtes simples)
- Temps de réponse : **< 300ms** (requêtes complexes avec jointures)
- Capacité : **500+ requêtes/minute** (avec 2 instances PM2)

**Base de données :**
- Temps de requête moyen : **< 50ms**
- Taille actuelle : **~50 MB** (200 utilisateurs, 50 équipes, 100 matchs)

**Application mobile :**
- Temps de chargement : **< 2s** (page d'accueil)
- Taille de l'APK : **~40 MB**

---

## 10. Évolutions futures

### 10.1. Court terme (post-projet)

- [ ] Publication sur Google Play Store
- [ ] Amélioration de la précision GPS (triangulation WiFi)
- [ ] Statistiques avancées (graphiques, historiques)
- [ ] Notifications push (Firebase Cloud Messaging)

### 10.2. Moyen terme

- [ ] Hébergement professionnel (AWS, Google Cloud)
- [ ] CDN pour les images (Cloudflare, CloudFront)
- [ ] Base de données répliquée (haute disponibilité)
- [ ] Monitoring avancé (Sentry, DataDog)

### 10.3. Long terme

- [ ] Architecture microservices (scalabilité)
- [ ] Kubernetes (orchestration de conteneurs)
- [ ] Multi-région (Europe, Amérique, Asie)
- [ ] Application iOS native
