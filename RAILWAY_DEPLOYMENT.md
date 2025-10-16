# 🚀 Déploiement Activepieces sur Railway

## 📋 Prérequis

1. **Compte Railway** : Créez un compte sur [railway.app](https://railway.app)
2. **GitHub Repository** : Votre code doit être sur GitHub
3. **Base de données** : PostgreSQL et Redis

## 🛠️ Étapes de Déploiement

### 1. Créer un Projet Railway

1. Connectez-vous à [Railway](https://railway.app)
2. Cliquez sur **"New Project"**
3. Sélectionnez **"Deploy from GitHub repo"**
4. Choisissez votre repository Activepieces

### 2. Ajouter les Services

#### A. Base de Données PostgreSQL
1. Dans votre projet Railway, cliquez sur **"+ New"**
2. Sélectionnez **"Database"** → **"PostgreSQL"**
3. Railway créera automatiquement les variables d'environnement

#### B. Cache Redis
1. Cliquez sur **"+ New"**
2. Sélectionnez **"Database"** → **"Redis"**
3. Railway créera automatiquement les variables d'environnement

### 3. Configuration des Variables d'Environnement

Dans les **Settings** de votre service principal, ajoutez ces variables :

```bash
# Application URLs (remplacez par votre domaine Railway)
AP_FRONTEND_URL=https://your-app.railway.app
AP_API_URL=https://your-app.railway.app
AP_ENGINE_URL=https://your-app.railway.app
AP_WEBHOOK_URL=https://your-app.railway.app

# Security (générez des clés sécurisées)
AP_ENCRYPTION_KEY=your-32-character-encryption-key-here
JWT_SECRET=your-jwt-secret-key-here

# File Storage
AP_FILE_SIZE_LIMIT=10485760
AP_FILE_LOCAL_PATH=/tmp/activepieces

# Logging
LOG_LEVEL=info
```

### 4. Configuration du Build

Railway détectera automatiquement :
- `package.json` pour les dépendances Node.js
- `nixpacks.toml` pour la configuration de build
- `railway.json` pour les paramètres de déploiement

**Options Docker :**
- `Dockerfile.railway` - Version optimisée avec cache mounts
- `Dockerfile.railway.simple` - Version simple sans cache mounts

Si vous rencontrez des erreurs avec les cache mounts, utilisez la version simple :
```bash
# Renommez le fichier
mv Dockerfile.railway.simple Dockerfile
```

### 5. Déploiement

1. Railway commencera automatiquement le build
2. Le processus prendra 5-10 minutes
3. Une fois terminé, votre app sera accessible via l'URL fournie

## 🔧 Configuration Avancée

### Variables d'Environnement Automatiques

Railway génère automatiquement :
- `DATABASE_URL` (PostgreSQL)
- `REDIS_URL` (Redis)
- `PORT` (Port d'écoute)

### Domaine Personnalisé

1. Allez dans **Settings** → **Domains**
2. Ajoutez votre domaine personnalisé
3. Configurez les DNS selon les instructions Railway

### Monitoring

Railway fournit :
- Logs en temps réel
- Métriques de performance
- Alertes automatiques

## 🚨 Dépannage

### Erreurs Communes

1. **Build Failed** : Vérifiez les logs de build
2. **Database Connection** : Vérifiez `DATABASE_URL`
3. **Memory Issues** : Augmentez le plan Railway

### Logs

Accédez aux logs via :
- Dashboard Railway → Votre service → **Deployments** → **View Logs**

## 💰 Coûts

- **Hobby Plan** : $5/mois (suffisant pour commencer)
- **Pro Plan** : $20/mois (pour la production)
- **Base de données** : Incluse dans le plan

## 🔒 Sécurité

1. **Générez des clés sécurisées** pour `AP_ENCRYPTION_KEY` et `JWT_SECRET`
2. **Activez HTTPS** (automatique sur Railway)
3. **Configurez les CORS** si nécessaire

## 📞 Support

- [Documentation Railway](https://docs.railway.app)
- [Communauté Activepieces](https://github.com/activepieces/activepieces/discussions)
