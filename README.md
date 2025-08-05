# Template SaaS - Adaptateur de Style d'Écriture

Une application SaaS Next.js qui adapte automatiquement les styles d'écriture grâce à l'IA. Transformez vos textes pour correspondre à différents tons et contextes (formel, amical, persuasif, etc.) avec un traitement intelligent du contenu.

## 🚀 Fonctionnalités

- **Adaptation d'Écriture par IA** : Adaptation automatique des styles d'écriture avec les APIs OpenAI/Claude
- **Styles d'Écriture Multiples** : Formel, amical, persuasif, neutre, urgent
- **Plans Tarifaires Échelonnés** : Plans Gratuit, Starter et Pro avec limites d'utilisation
- **Authentification Utilisateur** : Authentification sécurisée avec Clerk
- **Base de Données Temps Réel** : Convex pour la gestion de données en temps réel
- **Options d'Export** : Export PDF, Markdown et texte brut
- **Tableau de Bord d'Utilisation** : Suivi de l'utilisation mensuelle des conversions
- **Design Responsive** : Construit avec Tailwind CSS et Shadcn/ui

## 📋 Prérequis

- Node.js 18+ 
- npm, yarn, ou pnpm
- Git

## 🛠️ Instructions d'Installation

### 1. Cloner le Dépôt

```bash
git clone <votre-url-repo>
cd saas_template
```

### 2. Installer les Dépendances

```bash
npm install
# ou
yarn install
# ou
pnpm install
```

### 3. Configuration des Variables d'Environnement

Copiez le fichier d'exemple et configurez vos variables :

```bash
cp .env.example .env.local
```

Modifiez `.env.local` avec vos vraies valeurs :

```bash
# Configuration Convex
NEXT_PUBLIC_CONVEX_URL=https://votre-url-deployment-convex.convex.cloud

# Authentification Clerk
CLERK_FRONTEND_API_URL=https://votre-url-api-frontend-clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_votre_cle_publique_clerk
CLERK_SECRET_KEY=sk_test_votre_cle_secrete_clerk

# Intégration IA (Requis)
OPENAI_API_KEY=sk-votre_cle_api_openai
ANTHROPIC_API_KEY=sk-ant-votre_cle_api_anthropic

# Configuration Next.js
NEXT_PUBLIC_APP_URL=http://localhost:3000

# Environnement Développement/Production
NODE_ENV=development
```

### 4. Configurer la Base de Données Convex

1. Installer Convex CLI globalement :
```bash
npm install -g convex
```

2. Se connecter à Convex :
```bash
npx convex login
```

3. Initialiser votre projet Convex :
```bash
npx convex dev
```

4. Déployer vos fonctions Convex :
```bash
npx convex deploy
```

5. Copiez l'URL de déploiement dans votre fichier `.env.local` comme `NEXT_PUBLIC_CONVEX_URL`

### 5. Configurer l'Authentification Clerk

1. Créez un compte sur [Clerk.com](https://clerk.com)
2. Créez une nouvelle application
3. Obtenez vos clés API depuis le Dashboard Clerk
4. Configurez les éléments suivants dans votre Dashboard Clerk :
   - **Origines autorisées** : Ajoutez `http://localhost:3000` pour le développement
   - **URLs de redirection** : Configurez les URLs de redirection de connexion/inscription
5. Ajoutez vos clés Clerk à `.env.local`

### 6. Configurer les APIs IA

#### Configuration OpenAI :
1. Créez un compte sur [OpenAI](https://platform.openai.com)
2. Générez une clé API
3. Ajoutez-la à `.env.local` comme `OPENAI_API_KEY`

#### Configuration Anthropic/Claude (Optionnel) :
1. Créez un compte sur [Anthropic](https://console.anthropic.com)
2. Générez une clé API
3. Ajoutez-la à `.env.local` comme `ANTHROPIC_API_KEY`

### 7. Lancer le Serveur de Développement

```bash
npm run dev
# ou
yarn dev
# ou
pnpm dev
```

Ouvrez [http://localhost:3000](http://localhost:3000) pour voir votre application.

## 🏗️ Structure du Projet

```
├── app/                    # Next.js App Router
│   ├── layout.tsx         # Layout racine
│   ├── page.tsx           # Page d'accueil
│   └── pricing/           # Page tarification
├── components/            # Composants React
├── convex/               # Fonctions base de données Convex
│   ├── auth.config.ts    # Intégration Clerk
│   └── messages.ts       # Schéma base de données
├── lib/                  # Fonctions utilitaires
├── public/              # Ressources statiques
└── .env.example         # Template variables d'environnement
```

## 💰 Plans Tarifaires

Le template inclut trois niveaux tarifaires :

- **Plan Gratuit** : 5 conversions, 2 styles (formel, amical)
- **Plan Starter** : 50 conversions/mois, export PDF
- **Plan Pro** : 300 conversions/mois, 5 styles, styles personnalisés, traitement prioritaire

Les IDs des plans sont configurés dans le fichier CLAUDE.md pour l'intégration Stripe.

## 🚀 Déploiement

### Déploiement Vercel (Recommandé)

1. Poussez votre code sur GitHub
2. Connectez votre dépôt à [Vercel](https://vercel.com)
3. Configurez les variables d'environnement dans le dashboard Vercel
4. Déployez automatiquement

### Déploiement Manuel

```bash
npm run build
npm run start
```

## 🔧 Configuration

### Schéma Convex
Le schéma de base de données est défini dans `convex/messages.ts`. Modifiez selon vos besoins spécifiques.

### Authentification
La configuration Clerk est dans `convex/auth.config.ts`. Personnalisez les fournisseurs d'authentification et paramètres.

### Stylisation
Construit avec Tailwind CSS et les composants Shadcn/ui. Fichiers de configuration :
- `tailwind.config.js`
- `components.json`

## 📚 Dépendances Principales

- **Next.js 15** : Framework React
- **Convex** : Base de données temps réel
- **Clerk** : Authentification
- **Tailwind CSS** : Stylisation
- **Shadcn/ui** : Composants UI
- **TypeScript** : Sécurité des types

## 🧪 Développement

### Scripts Disponibles

```bash
npm run dev          # Démarrer serveur développement
npm run build        # Build pour production
npm run start        # Démarrer serveur production
npm run lint         # Exécuter ESLint
```

### Ajouter de Nouvelles Fonctionnalités

1. Définir le schéma de base de données dans `convex/`
2. Créer les composants React dans `components/`
3. Ajouter les pages dans le répertoire `app/`
4. Styliser avec Tailwind CSS

## 🔒 Sécurité

- Variables d'environnement correctement configurées
- Données sensibles exclues via `.gitignore`
- Authentification gérée par Clerk
- Clés API stockées de manière sécurisée

## 📖 Documentation

Consultez la documentation officielle :
- [Next.js](https://nextjs.org/docs)
- [Convex](https://docs.convex.dev)
- [Clerk](https://clerk.com/docs)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [Shadcn/ui](https://ui.shadcn.com)

## 🐛 Dépannage

### Problèmes Courants

1. **Variables d'Environnement** : Assurez-vous que toutes les variables requises sont définies dans `.env.local`
2. **Connexion Convex** : Vérifiez que `NEXT_PUBLIC_CONVEX_URL` est correct
3. **Authentification** : Vérifiez la configuration Clerk et les clés API
4. **Erreurs de Build** : Exécutez `npm run lint` pour vérifier les erreurs TypeScript

### Obtenir de l'Aide

- Consultez la page [Issues](https://github.com/votre-repo/issues)
- Lisez la documentation officielle
- Rejoignez les discussions communautaires

## 📄 Licence

Ce projet est sous licence MIT.

---

## 🎯 Prochaines Étapes

Après l'installation :

1. Personnalisez l'UI/UX selon votre marque
2. Configurez le traitement des paiements (Stripe recommandé)
3. Mettez en place le monitoring et l'analytique
4. Ajoutez des styles d'écriture IA supplémentaires
5. Implémentez le suivi et les limites d'utilisation
6. Déployez en production

Bon développement ! 🚀