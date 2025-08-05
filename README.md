# Template SaaS - Adaptateur de Style d'Écriture

Application SaaS Next.js qui adapte automatiquement les styles d'écriture grâce à l'IA.

## 📋 Prérequis

- Node.js 18+
- npm/yarn/pnpm
- Git

## 🛠️ Installation

### 1. Cloner et installer
```bash
git clone <votre-url-repo>
cd saas_template
npm install
```

### 2. Variables d'environnement
```bash
cp .env.example .env.local
```

Configurez `.env.local` :
```bash
# Convex
NEXT_PUBLIC_CONVEX_URL=https://votre-url-deployment-convex.convex.cloud

# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_votre_cle_publique_clerk
CLERK_SECRET_KEY=sk_test_votre_cle_secrete_clerk

# IA
OPENAI_API_KEY=sk-votre_cle_api_openai
ANTHROPIC_API_KEY=sk-ant-votre_cle_api_anthropic

# App
NEXT_PUBLIC_APP_URL=http://localhost:3000
NODE_ENV=development
```

### 3. Configuration Convex
```bash
npm install -g convex
npx convex login
npx convex dev
```

### 4. Configuration Clerk
1. Créer compte sur [Clerk.com](https://clerk.com)
2. Créer nouvelle application
3. Ajouter `http://localhost:3000` aux origines autorisées
4. Copier les clés API dans `.env.local`

### 5. APIs IA
- **OpenAI** : [platform.openai.com](https://platform.openai.com)
- **Anthropic** : [console.anthropic.com](https://console.anthropic.com)

### 6. Configuration Claude Code
Personnaliser `.claude/settings.json` :
- `YOUR_ROOT_PASSWORD_HERE` → votre mot de passe root
- `/path/to/your/project` → chemin absolu du projet
- `username:group` → votre utilisateur:groupe système

### 7. Lancer
```bash
npm run dev
```

## 📚 Dépendances

- **Next.js 15** : Framework React
- **Convex** : Base de données temps réel
- **Clerk** : Authentification
- **Tailwind CSS** : Stylisation
- **Shadcn/ui** : Composants UI
- **TypeScript** : Sécurité des types

## 🚀 Scripts
```bash
npm run dev          # Développement
npm run build        # Build production
npm run lint         # ESLint
npx convex dev       # Convex développement
npx convex deploy    # Déployer Convex
```

## 🚀 Déploiement Vercel
1. Push sur GitHub
2. Connecter à [Vercel](https://vercel.com)
3. Configurer variables d'environnement
4. Déployer