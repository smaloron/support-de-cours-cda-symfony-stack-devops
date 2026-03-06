# Déploiement Cloud (Render et Vercel)

## Objectifs pédagogiques

À l'issue de ce module, vous serez capable de :

- Comprendre les différences entre IaaS, PaaS et SaaS
- Déployer une application React sur Vercel
- Déployer une API Symfony sur Render
- Configurer une base de données PostgreSQL managée
- Gérer les variables d'environnement en production
- Configurer des domaines personnalisés avec SSL
- Monitorer et analyser les logs de production
- Optimiser les coûts et la scalabilité
- Choisir la plateforme cloud adaptée à vos besoins

## Introduction : Pourquoi le déploiement cloud ?

Imaginez que vous avez construit une magnifique maison (votre application).
Pendant des semaines, vous l'avez construite dans votre jardin (environnement
local), tout fonctionne parfaitement. Mais maintenant, vous voulez que le
monde entier puisse la visiter. Vous avez deux options :

1. **Acheter un terrain, installer l'électricité, l'eau, la sécurité**
   (gérer vos propres serveurs - IaaS)
2. **Louer un appartement tout équipé** où vous n'avez qu'à apporter vos
   meubles (Platform as a Service - PaaS)

Le déploiement cloud avec des plateformes comme Render et Vercel, c'est
choisir l'option 2 : vous vous concentrez sur votre application, pendant
que la plateforme gère l'infrastructure, la sécurité, les mises à jour,
et la scalabilité.

> Dans le monde professionnel, **80% des startups** utilisent désormais
> des solutions PaaS pour leur premier déploiement. Pourquoi ? Parce qu'elles
> permettent de passer de l'idée à la production en quelques heures, et non
> en plusieurs semaines.

## Notions abordées et correspondance REAC

Ce module couvre les compétences suivantes du référentiel CDA :

- **C5 : Développer la partie back-end d'une application web ou mobile**
    - Déploiement et configuration d'environnements de production
    - Gestion des bases de données en production

- **C6 : Élaborer et mettre en œuvre des composants dans une application
  mobile ou web**
    - Déploiement d'applications frontend
    - Configuration et optimisation des builds

- **C7 : Préparer le déploiement d'une application**
    - Choix des solutions d'hébergement
    - Configuration des environnements
    - Mise en place du monitoring
    - Gestion des coûts et optimisation

**Notions techniques :**

- Cloud Computing (IaaS, PaaS, SaaS)
- Déploiement continu
- Infrastructure managée
- Variables d'environnement
- DNS et certificats SSL
- Monitoring et observabilité
- Scalabilité horizontale et verticale
- Optimisation des coûts cloud

---

## 9.1 Introduction au Cloud et PaaS

### Le Cloud Computing démystifié

Avant de déployer votre application, posons-nous une question simple :
**où va vivre votre application ?**

Pensez à votre code comme à un restaurant. En local, c'est comme cuisiner
chez vous. Mais pour servir des clients du monde entier, vous avez besoin
d'un emplacement professionnel.

#### Les trois niveaux du Cloud

```plantuml
@startuml
!define RECTANGLE class

skinparam rectangle {
    BackgroundColor<<iaas>> LightBlue
    BackgroundColor<<paas>> LightGreen
    BackgroundColor<<saas>> LightCoral
}

rectangle "Votre Application" as app

rectangle "SaaS\n(Software as a Service)" as saas <<saas>> {
    rectangle "Application complète\nprête à l'emploi" as saas_app
    note right: Gmail, Salesforce, Office 365
}

rectangle "PaaS\n(Platform as a Service)" as paas <<paas>> {
    rectangle "Runtime + Middlewares\n+ Base de données" as paas_runtime
    rectangle "Votre code" as paas_code
    note right: Vercel, Render, Heroku
}

rectangle "IaaS\n(Infrastructure as a Service)" as iaas <<iaas>> {
    rectangle "Serveurs virtuels" as iaas_servers
    rectangle "Vous gérez tout" as iaas_manage
    note right: AWS EC2, DigitalOcean, Azure VMs
}

rectangle "On-Premise" as onprem {
    rectangle "Matériel physique" as onprem_hardware
    rectangle "Datacenter" as onprem_dc
    note right: Vos propres serveurs
}

app -down-> paas_code : "Nous\nsommes\nici"

@enduml
```

<tip>
<p><b>Analogie du restaurant</b></p>
<ul>
<li><b>On-Premise :</b> Vous construisez votre propre cuisine, achetez 
le matériel, gérez l'électricité</li>
<li><b>IaaS :</b> Vous louez une cuisine professionnelle vide, à vous 
d'installer les équipements</li>
<li><b>PaaS :</b> Vous louez une cuisine équipée, vous apportez juste 
vos recettes</li>
<li><b>SaaS :</b> Vous allez au restaurant, tout est fait pour vous</li>
</ul>
</tip>

### Pourquoi choisir le PaaS ?

Imaginez que vous êtes développeur dans une startup. Votre CEO veut lancer
le produit dans 2 semaines. Vous avez le choix :

**Option A - IaaS (la voie difficile) :**

```plantuml
@startuml
skinparam activity {
    BackgroundColor Pink
    BorderColor Red
}

start
:Louer un serveur;
:Installer l'OS;
:Configurer le pare-feu;
:Installer Docker;
:Configurer Nginx;
:Installer PostgreSQL;
:Configurer les backups;
:Mettre en place SSL;
:Configurer le monitoring;
:Déployer l'app;
stop

note right
  Temps estimé : 
  3-5 jours
  
  Compétences requises :
  - DevOps
  - Sécurité
  - Réseau
end note

@enduml
```

**Option B - PaaS (la voie moderne) :**

```plantuml
@startuml
skinparam activity {
    BackgroundColor LightGreen
    BorderColor Green
}

start
:Connecter votre repo Git;
:Configurer les variables d'env;
:Cliquer sur "Deploy";
stop

note right
  Temps estimé : 
  30 minutes
  
  Compétences requises :
  - Git
  - Variables d'environnement
end note

@enduml
```

### Comparaison des principales plateformes PaaS

<table>
<tr>
<th>Plateforme</th>
<th>Spécialité</th>
<th>Avantages</th>
<th>Limites</th>
</tr>
<tr>
<td><b>Vercel</b></td>
<td>Frontend (React, Next.js)</td>
<td>
- Déploiement instantané<br/>
- Edge Network global<br/>
- Preview pour chaque PR<br/>
- Gratuit pour projets perso
</td>
<td>
- Limité au frontend<br/>
- Coûteux pour gros trafic
</td>
</tr>
<tr>
<td><b>Render</b></td>
<td>Full-stack</td>
<td>
- Support PHP/Symfony<br/>
- PostgreSQL managé<br/>
- Prix prévisibles<br/>
- Redis inclus
</td>
<td>
- Moins de régions<br/>
- Interface moins moderne
</td>
</tr>
<tr>
<td><b>Heroku</b></td>
<td>Historique PaaS</td>
<td>
- Mature et stable<br/>
- Nombreux add-ons<br/>
- Documentation riche
</td>
<td>
- Plus cher<br/>
- Plans gratuits supprimés
</td>
</tr>
<tr>
<td><b>Railway</b></td>
<td>Moderne et simple</td>
<td>
- Interface élégante<br/>
- Pricing au usage<br/>
- Déploiement rapide
</td>
<td>
- Jeune (moins mature)<br/>
- Documentation limitée
</td>
</tr>
</table>

### Architecture de notre déploiement

Voici comment nous allons architecturer notre application en production :

```mermaid
graph TB
    subgraph "DNS Provider"
        DNS[Domain Name System]
    end

    subgraph "Vercel - Frontend"
        Vercel[React App]
        Edge[Edge Network CDN]
    end

    subgraph "Render - Backend"
        API[Symfony API]
        Worker[Background Workers]
    end

    subgraph "Render - Databases"
        Postgres[(PostgreSQL)]
        Redis[(Redis Cache)]
    end

    User[Utilisateur] -->|HTTPS| DNS
    DNS -->|app . monsite . com| Edge
    DNS -->|api . monsite . com| API
    Edge --> Vercel
    Vercel -->|API Calls| API
    API --> Postgres
    API --> Redis
    Worker --> Postgres
    Worker --> Redis
    style Vercel fill: #000, stroke: #fff, color: #fff
    style API fill: #4f46e5, stroke: #fff, color: #fff
    style Postgres fill: #336791, stroke: #fff, color: #fff
    style Redis fill: #dc382d, stroke: #fff, color: #fff
```

<warning>
<p><b>Point d'attention : Séparation Frontend/Backend</b></p>
<p>Contrairement au développement local où tout tourne sur localhost, 
en production nous séparons physiquement le frontend et le backend. 
C'est comme avoir la vitrine de votre magasin (frontend) dans une rue 
commerçante, et l'entrepôt (backend) dans une zone industrielle.</p>
</warning>

### Théorie : Les fondamentaux du Cloud

#### Le modèle de responsabilité partagée

```plantuml
@startuml
!define RECTANGLE class

left to right direction

rectangle "Vous gérez" as you {
    rectangle "Code de l'application" as code
    rectangle "Dépendances" as deps
    rectangle "Variables d'environnement" as env
    rectangle "Données applicatives" as data
}

rectangle "La plateforme gère" as platform {
    rectangle "Serveurs" as servers
    rectangle "Réseau" as network
    rectangle "Sécurité OS" as security
    rectangle "Mises à jour" as updates
    rectangle "Backups infrastructure" as backups
    rectangle "Scalabilité" as scaling
}

you -[hidden]- platform

note bottom of you
  <b>Votre responsabilité</b>
  Ce qui fait la spécificité
  de votre application
end note

note bottom of platform
  <b>Responsabilité PaaS</b>
  L'infrastructure et
  les services de base
end note

@enduml
```

#### Les concepts clés à maîtriser

**1. Build vs Runtime**

Votre application passe par deux phases distinctes :

```mermaid
sequenceDiagram
    participant Git as Repository Git
    participant Build as Phase de Build
    participant Runtime as Phase d'Exécution
    participant User as Utilisateur
    Git ->> Build: Push du code
    Note over Build: Installation dépendances<br/>Compilation assets<br/>Optimisation
    Build ->> Runtime: Artefact optimisé
    Note over Runtime: Serveur HTTP<br/>Process application
    User ->> Runtime: Requête HTTP
    Runtime ->> User: Réponse
```

**2. Environnements éphémères**

Chaque déploiement crée un environnement unique et isolé :

```plantuml
@startuml
skinparam rectangle {
    BackgroundColor<<prod>> LightGreen
    BackgroundColor<<preview>> LightYellow
    BackgroundColor<<old>> LightGray
}

rectangle "Production\nv1.2.0" as prod <<prod>>
rectangle "Preview PR #42\nfeature/new-ui" as pr1 <<preview>>
rectangle "Preview PR #43\nfix/bug" as pr2 <<preview>>
rectangle "Ancienne version\nv1.1.0" as old <<old>>

note bottom of prod
  URL : app.monsite.com
  Accessible publiquement
end note

note bottom of pr1
  URL : pr-42.vercel.app
  Test avant merge
end note

note bottom of pr2
  URL : pr-43.vercel.app
  Validation du fix
end note

note bottom of old
  Désactivée automatiquement
  après le nouveau déploiement
end note

@enduml
```

**3. Stateless vs Stateful**

<tabs>
<tab title="Stateless (Frontend/API)">

Les applications **stateless** ne conservent pas d'état entre les requêtes.
C'est comme un distributeur automatique : chaque transaction est indépendante.

```javascript
// Frontend React - Stateless
// Chaque requête est indépendante
async function fetchUser(userId) {
    const response = await fetch(
        `https://api.monsite.com/users/${userId}`
    );
    return response.json();
}
```

Avantages :

- Scalabilité facile
- Pas de problème de synchronisation
- Redémarrage sans perte

</tab>
<tab title="Stateful (Base de données)">

Les services **stateful** conservent des données persistantes.
C'est comme un coffre-fort : les données doivent survivre aux redémarrages.

```yaml
# Service PostgreSQL - Stateful
database:
  type: postgresql
  persistent_disk:
    size: 10GB  # Données persistées sur disque
    backups: daily
```

Contraintes :

- Réplication complexe
- Backups critiques
- Migration délicate

</tab>
</tabs>

---

## 9.2 Déploiement sur Vercel (Frontend React)

### L'histoire de Sophie, développeuse frontend

Sophie a passé deux semaines à perfectionner son application React. Son
interface est fluide, les animations sont soignées, tout fonctionne
parfaitement sur `localhost:3000`. Mais quand elle montre son travail à
son chef, celui-ci pose LA question redoutée :

> "Super ! Maintenant, envoie-moi le lien pour que je teste."

Sophie réalise qu'elle n'a jamais déployé son application. Elle imagine
déjà des heures de configuration de serveurs, de certificats SSL, de
configurations Nginx... Puis un collègue lui dit :

> "Utilise Vercel, en 5 minutes c'est en ligne."

### Pourquoi Vercel pour le frontend ?

Vercel est né des créateurs de Next.js, spécifiquement pour résoudre
le déploiement frontend. Voici leur promesse :

```mermaid
graph LR
    A[git push] --> B[Automatic Build]
    B --> C[Global CDN]
    C --> D[HTTPS Automatic]
    D --> E[Live URL]
    style A fill: #f9f, stroke: #333
    style E fill: #9f9, stroke: #333
```

**En une seule commande**, vous obtenez :

- Un build optimisé de production
- Un déploiement sur un CDN mondial (149 régions)
- Un certificat SSL automatique
- Une URL de preview pour chaque Pull Request
- Analytics et monitoring intégrés

### Configuration initiale

#### Étape 1 : Préparation du projet React

Avant de déployer, assurons-nous que notre projet est prêt.

<procedure title="Préparation du projet" id="prep-vercel">
<step>
<p><b>Vérifier la structure du projet</b></p>

```bash
my-react-app/
├── public/
│   ├── index.html
│   └── favicon.ico
├── src/
│   ├── App.jsx
│   ├── main.jsx
│   └── ...
├── package.json
├── vite.config.js
└── .env.example
```

</step>
<step>
<p><b>Configurer les variables d'environnement</b></p>

```javascript
// vite.config.js
import {defineConfig} from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
    plugins: [react()],

    // Important : définir la base pour le déploiement
    base: '/',

    // Configuration du build
    build: {
        outDir: 'dist',
        sourcemap: false, // Désactiver en prod

        // Optimisation des chunks
        rollupOptions: {
            output: {
                manualChunks: {
                    'react-vendor': ['react', 'react-dom'],
                    'router': ['react-router-dom']
                }
            }
        }
    },

    // Variables d'environnement
    envPrefix: 'VITE_'
})
```

<tip>
<p>Vite expose uniquement les variables préfixées par <code>VITE_</code>. 
C'est une sécurité pour éviter d'exposer des secrets côté client.</p>
</tip>

</step>
<step>
<p><b>Créer le fichier de variables d'environnement</b></p>

```bash
# .env.production
VITE_API_URL=https://api.monsite.com
VITE_APP_NAME=Mon Application
VITE_ENVIRONMENT=production
```

</step>
</procedure>

#### Étape 2 : Connexion à Vercel

<procedure title="Déploiement sur Vercel" id="deploy-vercel">
<step>
<p><b>Créer un compte Vercel</b></p>
<p>Rendez-vous sur <a href="https://vercel.com">vercel.com</a> et connectez-vous 
avec votre compte GitHub.</p>
</step>

<step>
<p><b>Importer votre projet</b></p>

Cliquez sur "New Project" puis "Import Git Repository". Vercel détecte
automatiquement que c'est un projet Vite/React.

```plantuml
@startuml
skinparam rectangle {
    BackgroundColor LightBlue
}

rectangle "GitHub Repository" as gh
rectangle "Vercel détecte\nautomatiquement" as detect {
    rectangle "Framework: Vite" as fw
    rectangle "Build Command:\nnpm run build" as build
    rectangle "Output Directory:\ndist" as output
}
rectangle "Configuration\nautomatique" as config

gh -> detect
detect -> config

note right of detect
  Vercel analyse votre
  package.json et devine
  la configuration
end note

@enduml
```

</step>

<step>
<p><b>Configurer les variables d'environnement</b></p>

Dans l'interface Vercel, ajoutez vos variables :

```
VITE_API_URL = https://api.monsite.com
VITE_APP_NAME = Mon Application
```

<warning>
<p><b>Attention aux secrets</b></p>
<p>Ne mettez JAMAIS de clés secrètes (API keys, tokens) dans les variables 
préfixées par <code>VITE_</code>. Elles sont exposées publiquement dans 
le JavaScript bundle !</p>
</warning>

</step>

<step>
<p><b>Déployer</b></p>

Cliquez sur "Deploy". Vercel va :

1. Cloner votre repository
2. Installer les dépendances (`npm install`)
3. Exécuter le build (`npm run build`)
4. Déployer sur le CDN
5. Vous donner une URL

Temps total : **2-3 minutes**.

</step>
</procedure>

### Configuration avancée avec vercel.json

Pour avoir plus de contrôle, créez un fichier `vercel.json` :

```json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "devCommand": "npm run dev",
  "framework": "vite",
  "env": {
    "VITE_API_URL": "@api-url"
  },
  "headers": [
    {
      "source": "/api/(.*)",
      "headers": [
        {
          "key": "Access-Control-Allow-Origin",
          "value": "*"
        }
      ]
    }
  ],
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
```

**Explication du fichier :**

- `buildCommand` : Commande pour construire l'application
- `outputDirectory` : Dossier contenant les fichiers statiques après build
- `headers` : Configuration CORS si nécessaire
- `rewrites` : Redirige toutes les routes vers `index.html` pour le
  routing côté client (SPA)

<tip title="Routing React et SPA">
<p>Les applications React (SPA) gèrent le routing côté client. Sans la 
règle <code>rewrites</code>, rafraîchir la page sur <code>/users/123</code> 
retournerait une erreur 404.</p>
<p>La règle dit : "Pour n'importe quelle URL, sers <code>index.html</code>, 
et laisse React gérer le routing."</p>
</tip>

### Preview Deployments : Tester avant de merger

Voici la killer feature de Vercel : **chaque Pull Request obtient sa propre
URL de preview**.

```mermaid
sequenceDiagram
    participant Dev as Développeur
    participant GH as GitHub
    participant Vercel as Vercel
    participant PM as Product Manager
    Dev ->> GH: Créer PR "feature/new-design"
    GH ->> Vercel: Webhook: Nouveau PR
    Vercel ->> Vercel: Build automatique
    Vercel ->> GH: Commentaire avec URL
    Note over GH: pr-42-new-design.vercel.app
    GH ->> PM: Notification PR
    PM ->> Vercel: Visite l'URL de preview
    PM ->> GH: Commentaire: "Validé !"
    Dev ->> GH: Merge PR
    Vercel ->> Vercel: Déploiement en production
    Note over Vercel: app.monsite.com
```

**Exemple de commentaire automatique :**

```
✅ Preview deployment ready!

Built with commit 3a7f2b9

🔍 Preview: https://my-app-git-feature-new-ui.vercel.app
📊 Inspect: https://vercel.com/my-team/my-app/abc123
```

### Analytics et monitoring intégré

Vercel inclut des analytics de base :

```mermaid
graph TB
    subgraph "Vercel Analytics"
        A[Page Views]
        B[Performance Metrics]
        C[Web Vitals]
        D[Geographic Distribution]
    end

    A --> E[LCP: Largest Contentful Paint]
    A --> F[FID: First Input Delay]
    A --> G[CLS: Cumulative Layout Shift]
    style C fill: #9f9, stroke: #333
```

Pour activer les analytics détaillés :

```javascript
// src/main.jsx
import {inject} from '@vercel/analytics';

inject(); // Active les Web Vitals

// Le reste de votre code
import React from 'react'
import ReactDOM from 'react-dom/client'
import App from './App'

ReactDOM.createRoot(document.getElementById('root')).render(
    <React.StrictMode>
        <App/>
    </React.StrictMode>
)
```

### Gestion des domaines personnalisés

<procedure title="Ajouter un domaine" id="vercel-domain">
<step>
<p><b>Dans Vercel : Settings → Domains</b></p>
<p>Ajoutez votre domaine : <code>app.monsite.com</code></p>
</step>

<step>
<p><b>Chez votre registrar (OVH, Gandi, etc.)</b></p>

Ajoutez un enregistrement DNS de type `CNAME` :

```
Type:  CNAME
Name:  app
Value: cname.vercel-dns.com
TTL:   3600
```

</step>

<step>
<p><b>Attendre la propagation</b></p>
<p>La propagation DNS prend entre 5 minutes et 48 heures (généralement 
1-2 heures).</p>

Vérifier la propagation :

```bash
# Vérifier le DNS
dig app.monsite.com

# Devrait retourner
# app.monsite.com. 3600 IN CNAME cname.vercel-dns.com.
```

</step>

<step>
<p><b>SSL automatique</b></p>
<p>Vercel génère et renouvelle automatiquement le certificat SSL via 
Let's Encrypt. Aucune action requise !</p>
</step>
</procedure>

### Edge Functions et Middleware

Vercel permet d'exécuter du code sur le edge (proche des utilisateurs).

```javascript
// middleware.js
import {NextResponse} from 'next/server'

export function middleware(request) {
    // Géolocalisation automatique
    const country = request.geo?.country || 'US'

    // Redirection selon le pays
    if (country === 'FR') {
        return NextResponse.redirect(
            new URL('/fr', request.url)
        )
    }

    // Analytics custom
    console.log(`Request from ${country}`)

    return NextResponse.next()
}

export const config = {
    matcher: '/',
}
```

<warning>
<p><b>Edge Functions vs Serverless Functions</b></p>
<p>Edge Functions s'exécutent en <b>&lt; 50ms</b> mais avec des limitations 
(pas d'accès filesystem, mémoire limitée). Utilisez-les pour la logique 
légère : redirections, headers, auth basique.</p>
</warning>

---

## 9.3 Déploiement sur Render (Backend Symfony)

### Le défi du backend PHP

Thomas vient de finir son API Symfony. En local, tout roule : API Platform,
JWT, Doctrine, Redis pour le cache. Mais comment déployer du PHP en 2024 ?

Les anciennes solutions :

- **Serveur dédié** : Trop complexe, trop cher
- **Shared hosting** : Trop limité, pas de contrôle
- **Heroku** : Ne supporte plus PHP gratuitement

**Render** est la solution moderne : support PHP natif, PostgreSQL inclus,
prix raisonnables.

### Architecture d'un backend Symfony sur Render

```plantuml
@startuml
!define RECTANGLE class

cloud "Internet" as internet

rectangle "Render Platform" {
    rectangle "Web Service\n(Symfony)" as web {
        rectangle "PHP-FPM" as phpfpm
        rectangle "Nginx" as nginx
    }
    
    rectangle "PostgreSQL\nManaged" as db
    rectangle "Redis\nManaged" as redis
    rectangle "Background Worker\n(optionnel)" as worker
}

internet --> nginx : HTTPS
nginx --> phpfpm : FastCGI
phpfpm --> db : PDO
phpfpm --> redis : Cache/Sessions
worker --> db : Async Jobs

@enduml
```

### Configuration du projet Symfony

#### Étape 1 : Dockerfile optimisé pour la production

Render utilise Docker, nous devons créer un `Dockerfile` optimisé :

```docker
# Dockerfile
# Image de base avec PHP 8.2 et extensions
FROM php:8.2-fpm-alpine

# Installation des dépendances système
RUN apk add --no-cache \
    git \
    unzip \
    postgresql-dev \
    icu-dev \
    libzip-dev \
    oniguruma-dev

# Installation des extensions PHP nécessaires
RUN docker-php-ext-install \
    pdo \
    pdo_pgsql \
    intl \
    zip \
    opcache

# Installation de Composer
COPY --from=composer:latest /usr/bin/composer \
     /usr/bin/composer

# Configuration OpCache pour la production
RUN echo "opcache.enable=1" >> \
        /usr/local/etc/php/conf.d/opcache.ini \
    && echo "opcache.memory_consumption=256" >> \
        /usr/local/etc/php/conf.d/opcache.ini \
    && echo "opcache.max_accelerated_files=20000" >> \
        /usr/local/etc/php/conf.d/opcache.ini

# Répertoire de travail
WORKDIR /app

# Copie des fichiers de dépendances
COPY composer.json composer.lock ./

# Installation des dépendances (sans dev)
RUN composer install \
    --no-dev \
    --optimize-autoloader \
    --no-scripts \
    --no-interaction

# Copie du code source
COPY . .

# Installation complète avec scripts
RUN composer install \
    --no-dev \
    --optimize-autoloader

# Warmup du cache Symfony
RUN php bin/console cache:warmup --env=prod

# Permissions
RUN chown -R www-data:www-data var

# Exposition du port PHP-FPM
EXPOSE 9000

# Commande de démarrage
CMD ["php-fpm"]
```

**Explications étape par étape :**

1. **Image de base** : Alpine Linux (très léger, ~5MB)
2. **Extensions PHP** : PDO pour PostgreSQL, Intl pour i18n
3. **OpCache** : Cache du bytecode PHP (critical en prod)
4. **Composer** : Installation des dépendances en deux temps
    - Premier `composer install` : Profiter du cache Docker
    - Second après `COPY` : Scripts post-install
5. **Cache warmup** : Pré-génération du cache Symfony
6. **Permissions** : Le dossier `var/` doit être writable

<tip title="Multi-stage Build">
<p>Pour réduire la taille de l'image, on peut utiliser un build multi-stage :</p>

```docker
# Build stage
FROM composer:latest AS builder
WORKDIR /app
COPY composer.* ./
RUN composer install --no-dev --optimize-autoloader

# Production stage
FROM php:8.2-fpm-alpine
COPY --from=builder /app/vendor /app/vendor
# ... reste de la config
```

</tip>

#### Étape 2 : Script de démarrage

Créer un script `docker-entrypoint.sh` :

```bash
#!/bin/sh
set -e

# Attendre que PostgreSQL soit prêt
echo "Waiting for PostgreSQL..."
until php bin/console doctrine:query:sql \
    "SELECT 1" > /dev/null 2>&1; do
  echo "PostgreSQL is unavailable - sleeping"
  sleep 1
done

echo "PostgreSQL is up - executing migrations"

# Exécuter les migrations
php bin/console doctrine:migrations:migrate \
    --no-interaction --allow-no-migration

# Warmup du cache
php bin/console cache:warmup --env=prod

# Démarrer PHP-FPM
exec php-fpm
```

**Ce script assure :**

1. La base de données est accessible avant de démarrer
2. Les migrations sont appliquées automatiquement
3. Le cache est régénéré

#### Étape 3 : Configuration pour Render

Créer un fichier `render.yaml` :

```yaml
services:
  # Service Web principal (Symfony)
  - type: web
    name: api-symfony
    env: docker

    # Build settings
    dockerfilePath: ./Dockerfile
    dockerContext: .

    # Plan (voir pricing Render)
    plan: starter

    # Health check
    healthCheckPath: /health

    # Variables d'environnement
    envVars:
      - key: APP_ENV
        value: prod

      - key: APP_SECRET
        generateValue: true  # Génère automatiquement

      - key: DATABASE_URL
        fromDatabase:
          name: symfony-db
          property: connectionString

      - key: REDIS_URL
        fromService:
          name: redis-cache
          type: redis
          property: connectionString

      - key: CORS_ALLOW_ORIGIN
        value: https://app.monsite.com

    # Auto-deploy
    autoDeploy: true

  # Base de données PostgreSQL
  - type: pserv
    name: symfony-db
    env: docker
    plan: starter

    # Version PostgreSQL
    dockerImage: postgres:15-alpine

    # Disk persistant
    disk:
      name: postgres-data
      mountPath: /var/lib/postgresql/data
      sizeGB: 10

  # Redis pour le cache
  - type: redis
    name: redis-cache
    plan: starter
    maxmemoryPolicy: allkeys-lru  # Éviction LRU
```

**Points clés du fichier :**

- **Génération automatique de secrets** : `generateValue: true`
- **Référence entre services** : `fromDatabase`, `fromService`
- **Health check** : Render ping `/health` pour vérifier que l'app fonctionne
- **Auto-deploy** : Déploiement automatique à chaque push sur `main`

### Déploiement manuel via l'interface

<procedure title="Créer un Web Service sur Render" id="render-deploy">
<step>
<p><b>Se connecter à Render</b></p>
<p>Créez un compte sur <a href="https://render.com">render.com</a></p>
</step>

<step>
<p><b>New → Web Service</b></p>
<p>Connectez votre repository GitHub</p>
</step>

<step>
<p><b>Configuration du service</b></p>

```
Name:              api-symfony
Environment:       Docker
Region:            Frankfurt (pour l'Europe)
Branch:            main
Dockerfile Path:   ./Dockerfile
Docker Command:    (laissez vide, utilise CMD du Dockerfile)
```

</step>

<step>
<p><b>Plan</b></p>
<p>Choisissez "Starter" (7$/mois) ou "Free" pour tester</p>

<warning>
<p><b>Limitation du plan Free</b></p>
<p>Le plan gratuit met le service en veille après 15 minutes d'inactivité. 
Le premier appel après la mise en veille prendra ~30 secondes (cold start).</p>
</warning>

</step>

<step>
<p><b>Variables d'environnement</b></p>

Ajoutez manuellement :

```
APP_ENV=prod
APP_SECRET=votre_secret_genere
DATABASE_URL=postgresql://user:pass@host:5432/db
CORS_ALLOW_ORIGIN=https://app.monsite.com
```

</step>

<step>
<p><b>Créer le service</b></p>
<p>Cliquez sur "Create Web Service". Le premier déploiement prend 5-10 minutes.</p>
</step>
</procedure>

### Endpoint de health check

Render a besoin d'un endpoint pour vérifier que l'application est en bonne
santé :

```php
<?php
// src/Controller/HealthController.php

namespace App\Controller;

use Doctrine\DBAL\Connection;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\Routing\Annotation\Route;

class HealthController extends AbstractController
{
    #[Route('/health', name: 'health_check', methods: ['GET'])]
    public function check(Connection $connection): JsonResponse
    {
        try {
            // Vérifier la connexion à la BDD
            $connection->executeQuery('SELECT 1');
            
            return $this->json([
                'status' => 'healthy',
                'timestamp' => time(),
                'checks' => [
                    'database' => 'ok',
                    'cache' => 'ok'  // Ajouter check Redis si besoin
                ]
            ]);
        } catch (\Exception $e) {
            return $this->json([
                'status' => 'unhealthy',
                'error' => $e->getMessage()
            ], 503);
        }
    }
}
```

**Pourquoi un health check ?**

```mermaid
sequenceDiagram
    participant R as Render
    participant App as Votre API
    participant DB as PostgreSQL

    loop Toutes les 60 secondes
        R ->> App: GET /health
        App ->> DB: SELECT 1
        DB ->> App: OK
        App ->> R: 200 OK {"status": "healthy"}
    end

    Note over R, App: Si 3 checks échouent consécutivement
    R ->> App: GET /health
    App ->> DB: SELECT 1
DB--XApp: Timeout
App->>R: 503 Service Unavailable

R->>R: Redémarrage automatique du service
```

---

## 9.4 Base de données PostgreSQL managée

### Le dilemme de la donnée

Imaginez que votre application est une boutique. Vous pouvez changer la
décoration (le code), déménager dans un nouveau local (changer de serveur),
mais une chose ne doit **jamais** être perdue : **votre liste de clients**
(vos données).

C'est là que les bases de données managées deviennent critiques.

### PostgreSQL sur Render

Render propose PostgreSQL comme service managé. Qu'est-ce que ça signifie ?

<table>
<tr>
<th>Vous gérez</th>
<th>Render gère</th>
</tr>
<tr>
<td>
- Schéma de la base<br/>
- Requêtes SQL<br/>
- Migrations<br/>
- Données applicatives
</td>
<td>
- Serveur PostgreSQL<br/>
- Mises à jour de sécurité<br/>
- Backups automatiques<br/>
- High availability<br/>
- Monitoring<br/>
- Scaling du storage
</td>
</tr>
</table>

### Création d'une base PostgreSQL

<procedure title="Créer une base de données PostgreSQL" id="render-postgres">
<step>
<p><b>New → PostgreSQL</b></p>
<p>Dans Render, cliquez sur "New +" puis "PostgreSQL"</p>
</step>

<step>
<p><b>Configuration</b></p>

```
Name:         symfony-db
Database:     symfony_prod
User:         symfony_user
Region:       Frankfurt (même région que votre API)
PostgreSQL:   Version 15
Plan:         Starter (10 GB storage)
```

</step>

<step>
<p><b>Connexion externe (optionnel)</b></p>

<warning>
<p><b>Accès externe désactivé par défaut</b></p>
<p>Par sécurité, Render n'expose pas PostgreSQL à Internet. C'est une 
bonne pratique ! Si vous avez besoin d'un accès temporaire (pour du debug), 
activez "External Database URL" avec précaution.</p>
</warning>

</step>

<step>
<p><b>Récupérer l'URL de connexion interne</b></p>

Render génère automatiquement une URL :

```
postgresql://user:pass@dpg-abc123xyz.frankfurt-postgres
    .render.com/db_name
```

Cette URL est accessible uniquement depuis vos autres services Render.

</step>
</procedure>

### Configuration Symfony

Dans votre `config/packages/doctrine.yaml` :

```yaml
doctrine:
  dbal:
    # L'URL vient de la variable d'environnement
    url: '%env(resolve:DATABASE_URL)%'

    # Options de connexion
    options:
      # SSL requis en production
      !php/const PDO::MYSQL_ATTR_SSL_VERIFY_SERVER_CERT:
        false

    # Connection pooling
    connections:
      default:
        # Taille du pool de connexions
        poolSize: 10

        # Timeout de connexion
        connectTimeout: 5

  orm:
    auto_generate_proxy_classes: false
    enable_lazy_ghost_objects: true

    # Cache de production
    metadata_cache_driver:
      type: pool
      pool: doctrine.system_cache_pool

    query_cache_driver:
      type: pool
      pool: doctrine.system_cache_pool

    result_cache_driver:
      type: pool
      pool: doctrine.result_cache_pool

# Configuration du cache avec Redis
framework:
  cache:
    pools:
      doctrine.result_cache_pool:
        adapter: cache.adapter.redis
        default_lifetime: 3600

      doctrine.system_cache_pool:
        adapter: cache.adapter.redis
        default_lifetime: 86400

    default_redis_provider: '%env(REDIS_URL)%'
```

**Explications :**

1. **Connection pooling** : Réutilise les connexions DB au lieu d'en créer
   une à chaque requête
2. **Cache metadata** : Met en cache les informations de mapping Doctrine
3. **Cache query** : Met en cache les requêtes DQL compilées
4. **Cache result** : Met en cache les résultats de requêtes

### Migrations automatiques au déploiement

Nous voulons que les migrations s'exécutent automatiquement à chaque
déploiement.

Modifier le `docker-entrypoint.sh` :

```bash
#!/bin/sh
set -e

echo "🔄 Checking database connection..."

# Attendre PostgreSQL avec timeout
timeout=30
until php bin/console doctrine:query:sql \
    "SELECT 1" > /dev/null 2>&1; do
    timeout=$((timeout - 1))
    
    if [ $timeout -le 0 ]; then
        echo "❌ PostgreSQL timeout"
        exit 1
    fi
    
    echo "⏳ Waiting for PostgreSQL... ($timeout)"
    sleep 1
done

echo "✅ PostgreSQL is ready"

# Exécuter les migrations
echo "🔄 Running migrations..."
php bin/console doctrine:migrations:migrate \
    --no-interaction \
    --allow-no-migration \
    --all-or-nothing

if [ $? -ne 0 ]; then
    echo "❌ Migration failed"
    exit 1
fi

echo "✅ Migrations complete"

# Warmup cache
echo "🔥 Warming up cache..."
php bin/console cache:warmup --env=prod

echo "🚀 Starting application..."
exec php-fpm
```

<tip title="all-or-nothing">
<p>L'option <code>--all-or-nothing</code> enrobe toutes les migrations dans 
une transaction. Si une migration échoue, tout est rollback. C'est essentiel 
en production !</p>
</tip>

### Backup et restauration

Render effectue des backups automatiques quotidiens, conservés 7 jours.

Pour restaurer un backup :

```bash
# 1. Télécharger le backup depuis l'interface Render
# 2. Restaurer localement pour vérifier
pg_restore -d symfony_local backup.dump

# 3. Si OK, restaurer sur Render via leur interface
```

**Stratégie de backup recommandée :**

```mermaid
graph TB
    subgraph "Backups Render"
        Daily[Backup quotidien<br/>Rétention: 7 jours]
    end

    subgraph "Vos backups custom"
        Weekly[Backup hebdomadaire<br/>Rétention: 4 semaines]
        Monthly[Backup mensuel<br/>Rétention: 12 mois]
    end

    Daily --> Archive[Archivage S3/GCS]
    Weekly --> Archive
    Monthly --> Archive
    style Daily fill: #9f9
    style Weekly fill: #99f
    style Monthly fill: #f99
```

<warning>
<p><b>Critical : Testez vos backups !</b></p>
<p>Un backup non testé est un backup qui n'existe pas. Planifiez des drills 
de restauration mensuels.</p>
</warning>

### Connection pooling avec PgBouncer

Pour les applications à fort trafic, PostgreSQL peut saturer avec trop
de connexions. PgBouncer est un connection pooler :

```plantuml
@startuml
!define RECTANGLE class

rectangle "Application\n(100 workers)" as app
rectangle "PgBouncer\n(Connection Pooler)" as pgbouncer
database "PostgreSQL\n(20 connexions max)" as db

app -> pgbouncer : 100 connexions\napplicatives
pgbouncer -> db : 20 connexions\nréelles

note bottom of pgbouncer
  Mutualise les connexions
  Réduit la charge sur PostgreSQL
end note

@enduml
```

Configuration sur Render :

```yaml
# render.yaml
services:
  - type: pserv
    name: pgbouncer
    env: docker
    dockerImage: edoburu/pgbouncer:latest

    envVars:
      - key: DATABASE_URL
        fromDatabase:
          name: symfony-db
          property: connectionString

      - key: POOL_MODE
        value: transaction

      - key: MAX_CLIENT_CONN
        value: 1000

      - key: DEFAULT_POOL_SIZE
        value: 20
```

---

## 9.5 Services additionnels

### Redis : Le cache haute performance

Redis est comme un post-it géant ultra-rapide. Pourquoi l'utiliser ?

**Cas d'usage :**

1. **Sessions utilisateur** : Stocker les sessions PHP
2. **Cache applicatif** : Éviter de recalculer des données
3. **Rate limiting** : Limiter les requêtes par utilisateur
4. **Queues** : File d'attente de jobs asynchrones

#### Configuration Redis sur Render

<procedure title="Ajouter Redis" id="render-redis">
<step>
<p><b>New → Redis</b></p>

```
Name:                redis-cache
Plan:                Starter (25 MB)
Maxmemory Policy:    allkeys-lru
```

<note>
<p><b>allkeys-lru</b> : Quand Redis est plein, il supprime les clés les 
moins récemment utilisées (Least Recently Used).</p>
</note>

</step>

<step>
<p><b>Récupérer l'URL</b></p>

Format : `redis://red-abc123xyz.frankfurt-redis.render.com:6379`

</step>

<step>
<p><b>Configurer Symfony</b></p>

```yaml
# config/packages/framework.yaml
framework:
  cache:
    app: cache.adapter.redis
    system: cache.adapter.redis

    default_redis_provider: '%env(REDIS_URL)%'

    pools:
      # Cache pour les résultats de l'API
      cache.api_results:
        adapter: cache.adapter.redis
        default_lifetime: 3600  # 1 heure

      # Cache pour les sessions
      cache.sessions:
        adapter: cache.adapter.redis
        default_lifetime: 86400  # 24 heures

  session:
    handler_id: cache.sessions
```

</step>

<step>
<p><b>Utiliser le cache dans le code</b></p>

```php
<?php
// src/Service/ProductService.php

namespace App\Service;

use Symfony\Contracts\Cache\CacheInterface;
use Symfony\Contracts\Cache\ItemInterface;

class ProductService
{
    public function __construct(
        private CacheInterface $cache,
        private ProductRepository $repository
    ) {}
    
    public function getFeaturedProducts(): array
    {
        // Utiliser le cache pour éviter 
        // des requêtes DB répétées
        return $this->cache->get(
            'featured_products',
            function (ItemInterface $item) {
                // Expire après 1 heure
                $item->expiresAfter(3600);
                
                // Calcul coûteux mis en cache
                return $this->repository
                    ->findFeaturedProducts();
            }
        );
    }
}
```

</step>
</procedure>

### Background Workers : Les tâches asynchrones

Certaines tâches sont trop longues pour une requête HTTP :

- Envoi d'emails en masse
- Génération de rapports PDF
- Traitement d'images
- Appels API externes

<tabs>
<tab title="Le problème">

```php
// ❌ Mauvaise pratique
#[Route('/order', methods: ['POST'])]
public function createOrder(Request $request): Response
{
    $order = $this->createOrderFromRequest($request);
    
    // Ça bloque la requête pendant 5 secondes !
    $this->emailService->sendConfirmation($order);
    $this->invoiceService->generatePDF($order);
    $this->analyticsService->trackOrder($order);
    
    return $this->json($order);
}
```

**Résultat :** L'utilisateur attend 5 secondes avant de voir la confirmation.

</tab>
<tab title="La solution">

```php
// ✅ Bonne pratique
#[Route('/order', methods: ['POST'])]
public function createOrder(
    Request $request,
    MessageBusInterface $bus
): Response {
    $order = $this->createOrderFromRequest($request);
    
    // Envoyer dans une queue asynchrone
    $bus->dispatch(new SendOrderConfirmation($order));
    $bus->dispatch(new GenerateInvoice($order));
    $bus->dispatch(new TrackOrder($order));
    
    // Réponse immédiate
    return $this->json($order);
}
```

**Résultat :** L'utilisateur a une réponse en 200ms, les tâches sont
traitées en arrière-plan.

</tab>
</tabs>

#### Configuration du Worker sur Render

```yaml
# render.yaml
services:
  # Worker pour traiter les messages
  - type: worker
    name: symfony-worker
    env: docker
    dockerfilePath: ./Dockerfile
    dockerCommand: php bin/console messenger:consume async -vv

    plan: starter

    envVars:
      - key: APP_ENV
        value: prod

      - key: MESSENGER_TRANSPORT_DSN
        value: doctrine://default

      # Ou avec Redis :
      # - key: MESSENGER_TRANSPORT_DSN
      #   value: redis://localhost:6379/messages

    # Scaling automatique
    autoDeploy: true
    numInstances: 2  # 2 workers en parallèle
```

**Configuration Symfony Messenger :**

```yaml
# config/packages/messenger.yaml
framework:
  messenger:
    # Transport asynchrone
    transports:
      async:
        dsn: '%env(MESSENGER_TRANSPORT_DSN)%'

        options:
          # Retry en cas d'échec
          retry_strategy:
            max_retries: 3
            delay: 1000
            multiplier: 2

    routing:
      # Router les messages vers async
      'App\Message\SendOrderConfirmation': async
      'App\Message\GenerateInvoice': async
```

### Cron Jobs : Tâches planifiées

Pour exécuter des tâches récurrentes (nettoyage, rapports, etc.) :

```yaml
# render.yaml
services:
  # Cron job quotidien
  - type: cron
    name: daily-cleanup
    env: docker
    schedule: "0 2 * * *"  # Tous les jours à 2h du matin
    dockerfilePath: ./Dockerfile
    dockerCommand: php bin/console app:cleanup:old-data

    envVars:
      - key: APP_ENV
        value: prod
```

**Commande Symfony :**

```php
<?php
// src/Command/CleanupOldDataCommand.php

namespace App\Command;

use Symfony\Component\Console\Attribute\AsCommand;
use Symfony\Component\Console\Command\Command;
use Symfony\Component\Console\Input\InputInterface;
use Symfony\Component\Console\Output\OutputInterface;

#[AsCommand(
    name: 'app:cleanup:old-data',
    description: 'Nettoie les données de plus de 30 jours'
)]
class CleanupOldDataCommand extends Command
{
    protected function execute(
        InputInterface $input,
        OutputInterface $output
    ): int {
        $output->writeln('Nettoyage en cours...');
        
        // Supprimer les logs de plus de 30 jours
        $deleted = $this->logRepository
            ->deleteOlderThan(new \DateTime('-30 days'));
        
        $output->writeln(
            sprintf('%d entrées supprimées', $deleted)
        );
        
        return Command::SUCCESS;
    }
}
```

---

## 9.6 Gestion des variables d'environnement

### Le problème des secrets en production

Imaginez ce code :

```php
// ❌ NE JAMAIS FAIRE ÇA
$apiKey = 'sk_live_abc123xyz456';
$stripeClient = new StripeClient($apiKey);
```

Problème : Cette clé est **visible dans votre code source**. Si quelqu'un
accède à votre repository Git, il peut voler vos clés.

**Solution : Les variables d'environnement**

```php
// ✅ Bonne pratique
$apiKey = $_ENV['STRIPE_API_KEY'];
$stripeClient = new StripeClient($apiKey);
```

### Hiérarchie des variables

Symfony charge les variables dans cet ordre (du moins prioritaire au plus
prioritaire) :

```plantuml
@startuml
skinparam rectangle {
    BackgroundColor<<low>> LightGray
    BackgroundColor<<medium>> LightYellow
    BackgroundColor<<high>> LightGreen
}

rectangle ".env\n(commité dans Git)" as env1 <<low>>
rectangle ".env.local\n(ignoré par Git)" as env2 <<medium>>
rectangle "Variables système\n(serveur)" as env3 <<high>>
rectangle "Render Environment Variables\n(interface)" as env4 <<high>>

env1 -down-> env2 : écrase
env2 -down-> env3 : écrase
env3 -down-> env4 : écrase

note bottom of env4
  <b>Plus haute priorité</b>
  C'est ici qu'on met
  les secrets en production
end note

@enduml
```

### Configuration sur Render

<procedure title="Ajouter des variables d'environnement" id="render-env">
<step>
<p><b>Dans Render : Service Settings → Environment</b></p>
</step>

<step>
<p><b>Variables communes</b></p>

```
# Symfony
APP_ENV=prod
APP_SECRET=<génération automatique ou valeur sécurisée>
APP_DEBUG=0

# Database
DATABASE_URL=<lien vers PostgreSQL>

# Cache
REDIS_URL=<lien vers Redis>

# CORS (pour l'API)
CORS_ALLOW_ORIGIN=https://app.monsite.com

# JWT (si vous utilisez LexikJWTAuthenticationBundle)
JWT_SECRET_KEY=%kernel.project_dir%/config/jwt/private.pem
JWT_PUBLIC_KEY=%kernel.project_dir%/config/jwt/public.pem
JWT_PASSPHRASE=<votre passphrase>

# Emails
MAILER_DSN=smtp://user:pass@smtp.mailtrap.io:2525

# Services externes
STRIPE_API_KEY=sk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...
GOOGLE_OAUTH_CLIENT_ID=...
GOOGLE_OAUTH_CLIENT_SECRET=...
```

</step>

<step>
<p><b>Variables générées automatiquement</b></p>

Pour générer un secret sécurisé :

```bash
# Local
php bin/console secrets:generate-keys
cat config/secrets/prod/prod.APP_SECRET.php

# Ou générer un random string
openssl rand -hex 32
```

</step>

<step>
<p><b>Groupes de variables</b></p>

Render permet de créer des "Environment Groups" pour partager des variables
entre plusieurs services :

```
Environment Group: "production-common"
  - APP_ENV=prod
  - CORS_ALLOW_ORIGIN=https://app.monsite.com
  - SENTRY_DSN=https://...
```

Tous vos services peuvent alors utiliser ce groupe.

</step>
</procedure>

### Secrets Management : Symfony Secrets

Pour les secrets ultra-sensibles, Symfony a un système intégré :

```bash
# Générer les clés de chiffrement
php bin/console secrets:generate-keys --env=prod

# Ajouter un secret
php bin/console secrets:set STRIPE_API_KEY --env=prod
# Entrer la valeur : sk_live_abc123...

# Lister les secrets
php bin/console secrets:list --env=prod
```

**Structure générée :**

```
config/
  secrets/
    prod/
      prod.decrypt.private.php  # À déployer (mais pas commit)
      prod.encrypt.public.php   # Peut être commité
      prod.STRIPE_API_KEY.php   # Secret chiffré (commitable)
```

**Utilisation :**

```php
// src/Service/PaymentService.php
class PaymentService
{
    public function __construct(
        #[Autowire('%env(STRIPE_API_KEY)%')] 
        private string $stripeKey
    ) {}
}
```

<tip title="Secrets en CI/CD">
<p>Dans GitHub Actions, stockez <code>prod.decrypt.private.php</code> 
dans les GitHub Secrets, puis copiez-le lors du build :</p>

```yaml
# .github/workflows/deploy.yml
- name: Copy secrets key
  run: |
    echo "${{ secrets.SYMFONY_SECRETS_KEY }}" > \
      config/secrets/prod/prod.decrypt.private.php
```

</tip>

### Frontend : Variables d'environnement React

Sur Vercel, ajoutez vos variables :

```
# Variables Vercel
VITE_API_URL=https://api.monsite.com
VITE_STRIPE_PUBLIC_KEY=pk_live_...
VITE_GOOGLE_ANALYTICS_ID=G-ABC123...
```

**Utilisation dans React :**

```javascript
// src/config/api.js
export const API_URL = import.meta.env.VITE_API_URL;
export const STRIPE_KEY = import.meta.env.VITE_STRIPE_PUBLIC_KEY;

// src/services/api.js
import {API_URL} from '../config/api';

export async function fetchUser(id) {
    const response = await fetch(`${API_URL}/users/${id}`);
    return response.json();
}
```

<warning>
<p><b>Sécurité Frontend</b></p>
<p>Toute variable préfixée <code>VITE_</code> est <b>publique</b> et visible 
dans le JavaScript bundle. Ne mettez JAMAIS de secrets (clés privées, tokens 
d'API backend) dans ces variables !</p>
</warning>

### Variables par environnement

Vercel permet des variables différentes selon l'environnement :

```
Production:
  VITE_API_URL=https://api.monsite.com
  
Preview:
  VITE_API_URL=https://api-staging.monsite.com
  
Development:
  VITE_API_URL=http://localhost:8000
```

Ainsi, vos PR de preview pointent automatiquement vers votre API de staging !

---

## 9.7 Domaines et SSL

### Anatomie d'une URL

Avant de configurer vos domaines, comprenons leur structure :

```
https://api.monsite.com:443/users/123?active=true#profile
└─┬─┘   └─┬┘└────┬────┘└┬┘ └────┬────┘└──┬───┘└───┬───┘
  │      │       │      │       │         │        │
Protocole│       │   Port (optionnel)    Query   Fragment
     Sous-domaine│                      String
              Domaine
```

### Configuration DNS

DNS (Domain Name System) est comme l'annuaire téléphonique d'Internet.
Il traduit `monsite.com` en `142.250.185.46` (adresse IP).

#### Types d'enregistrements DNS

<table>
<tr>
<th>Type</th>
<th>Description</th>
<th>Exemple</th>
<th>Usage</th>
</tr>
<tr>
<td><b>A</b></td>
<td>Pointe vers une IP v4</td>
<td>
<code>monsite.com → 123.45.67.89</code>
</td>
<td>Serveur principal</td>
</tr>
<tr>
<td><b>AAAA</b></td>
<td>Pointe vers une IP v6</td>
<td>
<code>monsite.com → 2001:db8::1</code>
</td>
<td>Support IPv6</td>
</tr>
<tr>
<td><b>CNAME</b></td>
<td>Alias vers un autre domaine</td>
<td>
<code>www → monsite.com</code>
</td>
<td>Sous-domaines</td>
</tr>
<tr>
<td><b>TXT</b></td>
<td>Texte arbitraire</td>
<td>
<code>Verification: abc123</code>
</td>
<td>Validation</td>
</tr>
<tr>
<td><b>MX</b></td>
<td>Serveurs email</td>
<td>
<code>10 mail.provider.com</code>
</td>
<td>Emails</td>
</tr>
</table>

### Configuration pour Vercel et Render

<procedure title="Configurer les domaines" id="setup-domains">
<step>
<p><b>Frontend sur Vercel (app.monsite.com)</b></p>

**Dans Vercel :** Settings → Domains → Add Domain

```
Domain: app.monsite.com
```

**Chez votre registrar (ex: OVH) :**

```
Type:  CNAME
Name:  app
Value: cname.vercel-dns.com
TTL:   3600
```

</step>

<step>
<p><b>Backend sur Render (api.monsite.com)</b></p>

**Dans Render :** Settings → Custom Domain

```
Domain: api.monsite.com
```

**Chez votre registrar :**

```
Type:  CNAME
Name:  api
Value: <votre-service>.onrender.com
TTL:   3600
```

<note>
<p>Render vous donnera l'URL exacte à utiliser, du type 
<code>api-symfony-abc123.onrender.com</code></p>
</note>

</step>

<step>
<p><b>Domaine principal (monsite.com)</b></p>

Pour pointer le domaine racine vers Vercel :

```
Type:  A
Name:  @  (ou vide selon registrar)
Value: 76.76.21.21
TTL:   3600
```

<tip>
<p>L'IP <code>76.76.21.21</code> est l'adresse de Vercel. Vérifiez toujours 
leur documentation pour l'IP la plus récente.</p>
</tip>

</step>
</procedure>

### Vérification DNS

Après configuration, vérifiez que tout fonctionne :

```bash
# Vérifier l'enregistrement A
dig monsite.com
# Doit retourner 76.76.21.21

# Vérifier l'enregistrement CNAME
dig app.monsite.com
# Doit retourner cname.vercel-dns.com

dig api.monsite.com
# Doit retourner *.onrender.com

# Tester la résolution complète
nslookup app.monsite.com
```

<warning>
<p><b>Propagation DNS</b></p>
<p>Les changements DNS peuvent prendre de 5 minutes à 48 heures pour se 
propager mondialement. En pratique, c'est généralement effectif en 1-2 heures.</p>
<p>Vérifier la propagation : 
<a href="https://www.whatsmydns.net">whatsmydns.net</a></p>
</warning>

### Certificats SSL automatiques

Les deux plateformes génèrent automatiquement des certificats SSL via
**Let's Encrypt** :

```mermaid
sequenceDiagram
    participant U as Utilisateur
    participant V as Vercel/Render
    participant LE as Let's Encrypt
    U ->> V: Ajouter domaine custom
    V ->> V: Vérifier le CNAME
    V ->> LE: Demander certificat
    LE ->> V: Challenge ACME (HTTP-01)
    V ->> LE: Répondre au challenge
    LE ->> V: Certificat SSL (valide 90 jours)
    V ->> V: Configurer HTTPS
    Note over V: Renouvellement automatique<br/>tous les 60 jours
```

**Caractéristiques :**

- Génération : 2-10 minutes après configuration DNS
- Validité : 90 jours
- Renouvellement : Automatique tous les 60 jours
- Wildcard : Non (sauf configuration manuelle)
- Type : Domain Validation (DV)

### Redirections HTTPS et WWW

<tabs>
<tab title="Vercel">

Dans `vercel.json` :

```json
{
  "redirects": [
    {
      "source": "/:path*",
      "has": [
        {
          "type": "header",
          "key": "x-forwarded-proto",
          "value": "http"
        }
      ],
      "destination": "https://app.monsite.com/:path*",
      "permanent": true
    }
  ]
}
```

</tab>
<tab title="Render">

Render redirige automatiquement HTTP → HTTPS. Pour les redirections www :

```yaml
# render.yaml
services:
  - type: web
    name: api-symfony

    # Redirection www → sans www
    redirects:
      - source: www.api.monsite.com
        destination: api.monsite.com
        type: permanent
```

</tab>
</tabs>

### CORS : Autoriser les requêtes cross-origin

Votre frontend (app.monsite.com) doit pouvoir appeler votre backend
(api.monsite.com).

**Configuration Symfony :**

```yaml
# config/packages/nelmio_cors.yaml
nelmio_cors:
  defaults:
    origin_regex: true
    allow_origin:
      - '%env(CORS_ALLOW_ORIGIN)%'
    allow_methods:
      - GET
      - OPTIONS
      - POST
      - PUT
      - PATCH
      - DELETE
    allow_headers:
      - Content-Type
      - Authorization
    expose_headers:
      - Link
    max_age: 3600

  paths:
    '^/api/':
      allow_origin:
        - 'https://app.monsite.com'
      allow_credentials: true
```

**Variable d'environnement sur Render :**

```
CORS_ALLOW_ORIGIN=https://app.monsite.com
```

<tip title="Preview deployments">
<p>Pour autoriser les preview de Vercel, utilisez un regex :</p>

```yaml
allow_origin:
  - '/^https:\/\/.*\.vercel\.app$/'
```

</tip>

---

## 9.8 Monitoring et logs sur le Cloud

### L'importance de l'observabilité

Votre application est en production. Un utilisateur rapporte un bug. Que
s'est-il passé ? Sans logs, vous êtes aveugle.

**Les trois piliers de l'observabilité :**

```mermaid
graph TB
    subgraph "Observabilité"
        Logs[Logs<br/>Que s'est-il passé ?]
        Metrics[Métriques<br/>À quelle fréquence ?]
        Traces[Traces<br/>Quel chemin ?]
    end

    Logs --> Debug[Debugging]
    Metrics --> Alerting[Alerting]
    Traces --> Performance[Optimisation]
    style Logs fill: #9cf
    style Metrics fill: #9fc
    style Traces fill: #fc9
```

### Logs sur Render

Render capture automatiquement tous les outputs (stdout/stderr) de votre
application.

**Accéder aux logs :**

1. Dashboard Render → Votre service → Logs
2. Filtrage par :
    - Time range
    - Search text
    - Log level

**Configuration Symfony pour des logs structurés :**

```yaml
# config/packages/monolog.yaml (prod)
monolog:
  handlers:
    main:
      type: stream
      path: php://stdout  # Important: vers stdout
      level: warning
      formatter: monolog.formatter.json

    console:
      type: console
      process_psr_3_messages: false
      channels: [ "!event", "!doctrine" ]
      formatter: monolog.formatter.json

# Service pour formatter en JSON
services:
  monolog.formatter.json:
    class: Monolog\Formatter\JsonFormatter
```

**Résultat :** Des logs en JSON, faciles à parser :

```json
{
  "message": "User login attempt",
  "context": {
    "user_id": 123,
    "ip": "123.45.67.89"
  },
  "level": 200,
  "level_name": "INFO",
  "channel": "security",
  "datetime": "2024-03-15T10:30:45.123456+00:00",
  "extra": {
    "request_id": "abc123"
  }
}
```

### Logs sur Vercel

Vercel distingue deux types de logs :

<tabs>
<tab title="Build Logs">

Logs générés pendant le build :

```bash
# Étapes du build
Installing dependencies...
Running build command...
Optimizing production bundle...
Deploying to Edge Network...
```

Utile pour débugger les erreurs de build.

</tab>
<tab title="Runtime Logs">

Logs générés par votre application en production :

```javascript
// Logs visibles sur Vercel
console.log('User visited /products');
console.error('Failed to fetch data', error);

// Métriques automatiques
// - Response time
// - Status code
// - Edge region
```

<warning>
<p><b>Limitations</b></p>
<p>Les logs Vercel sont rétentionnés seulement 1 heure sur le plan gratuit, 
7 jours sur le plan Pro. Pour du long terme, intégrez un service de logging 
externe.</p>
</warning>

</tab>
</tabs>

### Intégration avec des services de logging

Pour une vraie solution de production, utilisez un service dédié :

<table>
<tr>
<th>Service</th>
<th>Points forts</th>
<th>Pricing</th>
</tr>
<tr>
<td><b>Datadog</b></td>
<td>
- APM complet<br/>
- Alertes avancées<br/>
- Dashboards riches
</td>
<td>
$15/host/mois<br/>
Essai gratuit
</td>
</tr>
<tr>
<td><b>Sentry</b></td>
<td>
- Error tracking<br/>
- Source maps<br/>
- Breadcrumbs
</td>
<td>
Gratuit jusqu'à 5k events/mois<br/>
$26/mois après
</td>
</tr>
<tr>
<td><b>LogRocket</b></td>
<td>
- Session replay<br/>
- Frontend focus<br/>
- User behavior
</td>
<td>
$99/mois<br/>
1000 sessions/mois
</td>
</tr>
<tr>
<td><b>Better Stack</b></td>
<td>
- Logs + Uptime<br/>
- Incidents<br/>
- Simple
</td>
<td>
Gratuit jusqu'à 1GB/mois<br/>
$10/mois après
</td>
</tr>
</table>

#### Exemple : Intégration Sentry

<procedure title="Configurer Sentry" id="setup-sentry">
<step>
<p><b>Créer un compte Sentry</b></p>
<p>Sur <a href="https://sentry.io">sentry.io</a>, créez un projet Symfony 
et un projet React.</p>
</step>

<step>
<p><b>Backend Symfony</b></p>

```bash
composer require sentry/sentry-symfony
```

```yaml
# config/packages/sentry.yaml
sentry:
  dsn: '%env(SENTRY_DSN)%'
  environment: '%env(APP_ENV)%'
  release: '%env(SENTRY_RELEASE)%'

  # Options
  traces_sample_rate: 0.2  # 20% des transactions
  profiles_sample_rate: 0.2

  # Ne pas envoyer de données sensibles
  options:
    send_default_pii: false
```

Variable d'environnement sur Render :

```
SENTRY_DSN=https://abc@o123.ingest.sentry.io/456
SENTRY_RELEASE=${RENDER_GIT_COMMIT}
```

</step>

<step>
<p><b>Frontend React</b></p>

```bash
npm install @sentry/react
```

```javascript
// src/main.jsx
import * as Sentry from "@sentry/react";

Sentry.init({
    dsn: import.meta.env.VITE_SENTRY_DSN,
    environment: import.meta.env.VITE_APP_ENV,

    // Performance monitoring
    integrations: [
        new Sentry.BrowserTracing(),
        new Sentry.Replay({
            maskAllText: true,
            blockAllMedia: true,
        }),
    ],

    // Sample rates
    tracesSampleRate: 0.1,  // 10% des transactions
    replaysSessionSampleRate: 0.1,
    replaysOnErrorSampleRate: 1.0,  // 100% des erreurs
});

// Reste de votre app
ReactDOM.createRoot(document.getElementById('root'))
    .render(<App/>);
```

Variable d'environnement sur Vercel :

```
VITE_SENTRY_DSN=https://xyz@o789.ingest.sentry.io/012
VITE_APP_ENV=production
```

</step>

<step>
<p><b>Source Maps</b></p>

Pour Sentry affiche le code source original (non minifié) :

```bash
# Upload des source maps après build
npx @sentry/cli releases files $RELEASE upload-sourcemaps \
    ./dist --url-prefix '~/'
```

Intégration dans le pipeline CI/CD (section suivante).

</step>
</procedure>

### Métriques et analytics

**Métriques Render (automatiques) :**

- CPU usage
- Memory usage
- Request count
- Response time (p50, p95, p99)
- Error rate

**Métriques Vercel (automatiques) :**

- Edge requests
- Bandwidth
- Build minutes
- Function invocations

<tip title="Golden Signals">
<p>En production, surveillez les <b>4 Golden Signals</b> :</p>

1. **Latency** : Temps de réponse
2. **Traffic** : Nombre de requêtes
3. **Errors** : Taux d'erreur
4. **Saturation** : Usage CPU/RAM

</tip>

---

## 9.9 Scalabilité et haute disponibilité

### Scaling vertical vs horizontal

Imaginez un restaurant :

- **Scaling vertical** : Embaucher un super-cuisinier capable de préparer
  10 plats simultanément (augmenter la RAM/CPU)
- **Scaling horizontal** : Embaucher 10 cuisiniers normaux qui font chacun
  1 plat (ajouter plus de serveurs)

```plantuml
@startuml
!define RECTANGLE class

left to right direction

rectangle "Scaling Vertical" as vertical {
    rectangle "Serveur\n4 CPU / 8GB RAM" as s1
    rectangle "⬇️" as arrow1
    rectangle "Serveur\n8 CPU / 16GB RAM" as s2
}

rectangle "Scaling Horizontal" as horizontal {
    rectangle "Serveur 1\n2 CPU / 4GB" as h1
    rectangle "Serveur 2\n2 CPU / 4GB" as h2
    rectangle "Serveur 3\n2 CPU / 4GB" as h3
    rectangle "Load Balancer" as lb
    
    lb --> h1
    lb --> h2
    lb --> h3
}

note bottom of vertical
  <b>Limites physiques</b>
  On ne peut pas scaler infiniment
end note

note bottom of horizontal
  <b>Scalabilité infinie</b>
  On ajoute autant de serveurs
  que nécessaire
end note

@enduml
```

### Auto-scaling sur Render

Render propose l'auto-scaling pour s'adapter au trafic :

```yaml
# render.yaml
services:
  - type: web
    name: api-symfony

    # Scaling configuration
    scaling:
      minInstances: 2      # Toujours au moins 2
      maxInstances: 10     # Maximum 10 instances

      # Critères de scaling
      targetMemoryPercent: 80   # Scale si > 80% RAM
      targetCPUPercent: 70      # Scale si > 70% CPU
```

**Comment ça fonctionne :**

```mermaid
sequenceDiagram
    participant M as Monitoring
    participant R as Render
    participant I1 as Instance 1
    participant I2 as Instance 2
    participant I3 as Instance 3
    M ->> R: CPU à 75% sur toutes les instances
    R ->> R: Décision: Scale up
    R ->> I3: Créer nouvelle instance
    I3 ->> R: Instance prête
    R ->> R: Distribuer le trafic
    Note over M, I3: Trafic diminue...
    M ->> R: CPU à 30% sur toutes les instances
    R ->> R: Décision: Scale down
    R ->> I3: Arrêter instance
```

### Load Balancing

Le load balancer distribue les requêtes entre vos instances :

<tabs>
<tab title="Round Robin">

Distribution équitable, chacun son tour :

```
Request 1 → Instance 1
Request 2 → Instance 2
Request 3 → Instance 3
Request 4 → Instance 1
Request 5 → Instance 2
...
```

Simple mais ne prend pas en compte la charge actuelle.

</tab>
<tab title="Least Connections">

Envoie vers l'instance avec le moins de connexions actives :

```
Instance 1: 10 connexions
Instance 2: 5 connexions  ← Nouvelle requête ici
Instance 3: 12 connexions
```

Meilleur pour des requêtes de durées variables.

</tab>
<tab title="Sticky Sessions">

Maintient un utilisateur sur la même instance :

```
User A → Instance 1 (toujours)
User B → Instance 2 (toujours)
User C → Instance 3 (toujours)
```

Nécessaire si vous utilisez des sessions en mémoire (à éviter !).

</tab>
</tabs>

<warning>
<p><b>Sessions et scaling horizontal</b></p>
<p>Si vous scalez horizontalement, ne stockez JAMAIS les sessions en mémoire 
locale. Utilisez Redis ou la base de données. Sinon, un utilisateur peut se 
retrouver sur une instance différente et perdre sa session.</p>
</warning>

### Haute disponibilité (HA)

Pour un uptime proche de 100%, plusieurs stratégies :

#### 1. Multi-instance

Toujours avoir au moins 2 instances :

```yaml
scaling:
  minInstances: 2  # Si une tombe, l'autre prend le relais
```

#### 2. Health checks

Render vérifie la santé de vos instances :

```yaml
healthCheckPath: /health
healthCheckInterval: 30s    # Vérification toutes les 30s
healthCheckTimeout: 10s
healthCheckThreshold: 3     # 3 échecs → restart
```

#### 3. Zero-downtime deployments

Render utilise le pattern **Blue-Green** :

```mermaid
graph TB
    subgraph "Avant déploiement"
        LB1[Load Balancer] --> Blue1[Blue v1.0]
        LB1 --> Blue2[Blue v1.0]
    end

    subgraph "Pendant déploiement"
        LB2[Load Balancer] --> Blue3[Blue v1.0]
        LB2 -.-> Green1[Green v1.1 - Health check]
    end

    subgraph "Après déploiement"
        LB3[Load Balancer] --> Green2[Green v1.1]
        LB3 --> Green3[Green v1.1]
    end

    style Green1 fill: #9f9
    style Green2 fill: #9f9
    style Green3 fill: #9f9
```

**Processus :**

1. Nouvelles instances (Green) démarrent
2. Health checks passent
3. Trafic bascule progressivement vers Green
4. Anciennes instances (Blue) s'arrêtent
5. Zero downtime !

### CDN et Edge Network (Vercel)

Vercel utilise un CDN global pour servir votre frontend :

```mermaid
flowchart TD
    origin["Origin<br/>(US East)"]
    
    edge_paris["Edge Node<br/>Paris"]
    edge_tokyo["Edge Node<br/>Tokyo"]
    edge_sao["Edge Node<br/>São Paulo"]
    
    user_fr["User FR"]
    user_jp["User JP"]
    user_br["User BR"]
    
    origin --> edge_paris
    origin --> edge_tokyo
    origin --> edge_sao
    
    edge_paris --> user_fr
    edge_tokyo --> user_jp
    edge_sao --> user_br
    
    style origin fill:#E3F2FD,stroke:#2196F3,stroke-width:2px
    style edge_paris fill:#FFF3E0,stroke:#FF9800,stroke-width:2px
    style edge_tokyo fill:#FFF3E0,stroke:#FF9800,stroke-width:2px
    style edge_sao fill:#FFF3E0,stroke:#FF9800,stroke-width:2px
    style user_fr fill:#E8F5E9,stroke:#4CAF50,stroke-width:2px
    style user_jp fill:#E8F5E9,stroke:#4CAF50,stroke-width:2px
    style user_br fill:#E8F5E9,stroke:#4CAF50,stroke-width:2px
```

**Avantages :**

- **Latence réduite** : L'utilisateur parisien récupère depuis Paris (10ms),
  pas depuis les US (100ms)
- **Cache automatique** : Les assets statiques sont cachés sur le edge
- **Pas de serveur** : Votre frontend est "serverless", infiniment scalable

### Database scaling

PostgreSQL sur Render propose :

<table>
<tr>
<th>Technique</th>
<th>Description</th>
<th>Quand l'utiliser</th>
</tr>
<tr>
<td><b>Vertical scaling</b></td>
<td>Augmenter CPU/RAM</td>
<td>Facile, mais limité</td>
</tr>
<tr>
<td><b>Read replicas</b></td>
<td>Copies en lecture seule</td>
<td>Beaucoup de lectures</td>
</tr>
<tr>
<td><b>Connection pooling</b></td>
<td>PgBouncer</td>
<td>Nombreuses connexions</td>
</tr>
<tr>
<td><b>Sharding</b></td>
<td>Diviser les données</td>
<td>Volumétries extrêmes</td>
</tr>
</table>

**Configuration d'un Read Replica :**

```yaml
# render.yaml
databases:
  - name: postgres-primary
    plan: standard

  - name: postgres-replica
    plan: standard
    replicaOf: postgres-primary
    region: paris  # Différente région pour HA
```

**Utilisation dans Symfony :**

```yaml
# config/packages/doctrine.yaml
doctrine:
  dbal:
    connections:
      default:
        url: '%env(DATABASE_PRIMARY_URL)%'

      read:
        url: '%env(DATABASE_REPLICA_URL)%'

    default_connection: default

  orm:
    entity_managers:
      default:
        connection: default

      read:
        connection: read
```

```php
// Écriture sur le primaire
$entityManager = $doctrine->getManager('default');
$entityManager->persist($user);
$entityManager->flush();

// Lecture sur le replica
$readManager = $doctrine->getManager('read');
$users = $readManager->getRepository(User::class)
    ->findAll();
```

---

## 9.10 Coûts et optimisation

### Comprendre la tarification Cloud

Les plateformes cloud facturent selon plusieurs axes :

```mermaid
graph TB
    Cost[Coût Total] --> Compute[Compute/Runtime]
    Cost --> Storage[Stockage]
    Cost --> Bandwidth[Bande passante]
    Cost --> Extras[Services additionnels]
    Compute --> CPU[CPU hours]
    Compute --> RAM[RAM usage]
    Compute --> Instances[Nombre d'instances]
    Storage --> DB[Database size]
    Storage --> Files[Files/Assets]
    Bandwidth --> Egress[Trafic sortant]
    Extras --> Functions[Serverless functions]
    Extras --> BuildMinutes[Build minutes]
    style Cost fill: #f99
```

### Tarification Render (estimations 2024)

<table>
<tr>
<th>Service</th>
<th>Plan</th>
<th>Prix/mois</th>
<th>Inclus</th>
</tr>
<tr>
<td rowspan="3"><b>Web Service</b></td>
<td>Free</td>
<td>0€</td>
<td>
- 512 MB RAM<br/>
- 0.1 CPU<br/>
- Mise en veille après 15min
</td>
</tr>
<tr>
<td>Starter</td>
<td>7€</td>
<td>
- 512 MB RAM<br/>
- 0.5 CPU<br/>
- Pas de mise en veille
</td>
</tr>
<tr>
<td>Standard</td>
<td>25€</td>
<td>
- 2 GB RAM<br/>
- 1 CPU<br/>
- Auto-scaling
</td>
</tr>
<tr>
<td rowspan="2"><b>PostgreSQL</b></td>
<td>Starter</td>
<td>7€</td>
<td>
- 1 GB RAM<br/>
- 10 GB storage<br/>
- Backups 7 jours
</td>
</tr>
<tr>
<td>Standard</td>
<td>20€</td>
<td>
- 4 GB RAM<br/>
- 100 GB storage<br/>
- High availability
</td>
</tr>
<tr>
<td><b>Redis</b></td>
<td>Starter</td>
<td>3€</td>
<td>
- 25 MB<br/>
- Pas de persistence
</td>
</tr>
</table>

**Exemple de coût mensuel pour une app moyenne :**

```
Web Service (Starter):        7€
PostgreSQL (Starter):         7€
Redis (Starter):              3€
Worker (Starter):             7€
─────────────────────────────────
Total:                       24€/mois
```

### Tarification Vercel (estimations 2024)

<table>
<tr>
<th>Plan</th>
<th>Prix/mois</th>
<th>Inclus</th>
</tr>
<tr>
<td><b>Hobby</b></td>
<td>0€</td>
<td>
- 100 GB bandwidth<br/>
- 100 heures build<br/>
- 1000 images optimisées
</td>
</tr>
<tr>
<td><b>Pro</b></td>
<td>20€</td>
<td>
- 1 TB bandwidth<br/>
- 400 heures build<br/>
- 5000 images optimisées<br/>
- Analytics<br/>
- Logs 7 jours
</td>
</tr>
</table>

**Au-delà des limites :**

- Bandwidth : 0.12€/GB
- Build minutes : 0.004€/minute
- Function invocations : 2€/million

### Stratégies d'optimisation des coûts

#### 1. Optimiser la taille des images

Les images sont souvent le plus gros coût en bandwidth.

<procedure title="Optimiser les images" id="optimize-images">
<step>
<p><b>Utiliser le format WebP</b></p>

```javascript
// React component
function OptimizedImage({src, alt}) {
    return (
        <picture>
            {/* WebP pour navigateurs modernes */}
            <source
                srcSet={`${src}.webp`}
                type="image/webp"
            />

            {/* Fallback JPEG */}
            <img
                src={`${src}.jpg`}
                alt={alt}
                loading="lazy"  // Lazy loading natif
            />
        </picture>
    );
}
```

**Économie : 30-50% de bandwidth**

</step>

<step>
<p><b>Responsive images</b></p>

```html
<img
        src="image-800w.jpg"
        srcset="
    image-400w.jpg 400w,
    image-800w.jpg 800w,
    image-1200w.jpg 1200w
  "
        sizes="
    (max-width: 600px) 400px,
    (max-width: 1000px) 800px,
    1200px
  "
        alt="Product photo"
/>
```

Le navigateur télécharge uniquement la taille adaptée.

</step>

<step>
<p><b>CDN pour les images (Cloudinary, Imgix)</b></p>

```javascript
// Transformation à la volée
const imageUrl = `https://res.cloudinary.com/
  ${cloudName}/image/upload/
  w_800,q_auto,f_auto/
  ${publicId}.jpg`;
```

- `w_800` : Redimensionner à 800px
- `q_auto` : Qualité automatique selon connexion
- `f_auto` : Format automatique (WebP si supporté)

**Économie : 50-70% de bandwidth**

</step>
</procedure>

#### 2. Code splitting et tree shaking

Réduire la taille du bundle JavaScript :

```javascript
// vite.config.js
export default defineConfig({
    build: {
        rollupOptions: {
            output: {
                // Split vendors
                manualChunks: {
                    'react-vendor': [
                        'react',
                        'react-dom',
                        'react-router-dom'
                    ],
                    'ui-vendor': [
                        '@mui/material',
                        '@mui/icons-material'
                    ]
                }
            }
        },

        // Tree shaking agressif
        minify: 'terser',
        terserOptions: {
            compress: {
                drop_console: true,  // Supprimer console.log
                dead_code: true,
                unused: true
            }
        }
    }
})
```

**Résultat :**

```
Avant:  bundle.js  (850 KB)
Après:  
  - react-vendor.js  (150 KB) - Chargé une fois, cacké
  - ui-vendor.js     (300 KB) - Chargé si page UI
  - app.js           (200 KB) - Code application
  
Total téléchargé page d'accueil: 350 KB (-59%)
```

#### 3. Lazy loading des composants React

```javascript
// Au lieu de :
import Dashboard from './pages/Dashboard';

// Faire :
const Dashboard = lazy(() => import('./pages/Dashboard'));

// Utilisation
function App() {
    return (
        <Suspense fallback={<LoadingSpinner/>}>
            <Routes>
                <Route path="/dashboard" element={<Dashboard/>}/>
            </Routes>
        </Suspense>
    );
}
```

**Économie : L'utilisateur ne télécharge Dashboard que s'il visite /dashboard**

#### 4. Caching intelligent

```yaml
# config/packages/framework.yaml (Symfony)
framework:
  cache:
    # Clés à mettre en cache
    pools:
      # Résultats API externes (1h)
      cache.external_api:
        adapter: cache.adapter.redis
        default_lifetime: 3600

      # Données rarement modifiées (24h)
      cache.static_data:
        adapter: cache.adapter.redis
        default_lifetime: 86400
```

```php
class WeatherService
{
    public function getCurrentWeather(
        string $city
    ): array {
        return $this->cache->get(
            "weather_{$city}",
            function (ItemInterface $item) use ($city) {
                // Expire après 30 minutes
                $item->expiresAfter(1800);
                
                // Appel API seulement si pas en cache
                return $this->apiClient
                    ->fetchWeather($city);
            }
        );
    }
}
```

**Impact sur les coûts :**

- Moins d'appels API externes (facturation à l'appel)
- Moins de charge CPU/DB (économie compute)
- Réponses plus rapides (meilleure UX)

#### 5. Monitoring des coûts

<procedure title="Suivre vos dépenses" id="cost-monitoring">
<step>
<p><b>Activer les alertes budget</b></p>

Sur Render et Vercel :

- Settings → Billing → Budget Alerts
- Configurez un seuil : "M'alerter si > 50€/mois"

</step>

<step>
<p><b>Analyser la consommation</b></p>

Identifiez les postes les plus coûteux :

```
Render Dashboard → Usage
  Web Service:      45% (11€)
  Database:         30% (7€)
  Bandwidth:        15% (4€)
  Workers:          10% (2€)
```

Concentrez vos optimisations sur les 80% des coûts (Pareto).

</step>

<step>
<p><b>Utiliser les environnements de staging à bon escient</b></p>

```yaml
# Ne pas avoir de staging aussi puissant que prod
staging:
  plan: starter    # 7€ au lieu de 25€
  instances: 1     # Au lieu de 3
```

</step>
</procedure>

### ROI du Cloud vs serveurs dédiés

Comparaison pour une app moyenne :

<table>
<tr>
<th>Poste</th>
<th>Cloud (PaaS)</th>
<th>Serveur dédié</th>
</tr>
<tr>
<td><b>Infrastructure</b></td>
<td>30€/mois</td>
<td>50€/mois (serveur VPS)</td>
</tr>
<tr>
<td><b>DevOps</b></td>
<td>0h/mois</td>
<td>20h/mois setup + maintenance</td>
</tr>
<tr>
<td><b>Sécurité</b></td>
<td>Incluse</td>
<td>2h/mois patches + audits</td>
</tr>
<tr>
<td><b>Monitoring</b></td>
<td>Inclus</td>
<td>Configurer ELK, Prometheus, etc.</td>
</tr>
<tr>
<td><b>Backups</b></td>
<td>Automatiques</td>
<td>Configurer Barman, cron, S3...</td>
</tr>
<tr>
<td><b>Scaling</b></td>
<td>Automatique</td>
<td>Manuel + load balancer</td>
</tr>
<tr>
<th><b>Total effectif</b></th>
<td><b>30€/mois</b></td>
<td><b>50€ + 22h DevOps</b><br/>(~50€ + 1100€ si DevOps externe)</td>
</tr>
</table>

**Verdict :** Le PaaS est rentable jusqu'à un certain scale. Au-delà de
1000€/mois de cloud, il peut être intéressant de migrer vers Kubernetes
ou des VPS optimisés.

---

## 9.11 Alternatives Cloud

### Panorama des solutions

```mermaid
graph TB
    Cloud[Solutions Cloud]
    Cloud --> PaaS[PaaS<br/>Platform as a Service]
    Cloud --> IaaS[IaaS<br/>Infrastructure as a Service]
    Cloud --> Serverless[Serverless]
    PaaS --> Vercel[Vercel]
    PaaS --> Render[Render]
    PaaS --> Heroku[Heroku]
    PaaS --> Railway[Railway]
    PaaS --> Fly[Fly.io]
    IaaS --> AWS[AWS EC2]
    IaaS --> GCP[Google Cloud]
    IaaS --> Azure[Azure]
    IaaS --> DO[DigitalOcean]
    Serverless --> Lambda[AWS Lambda]
    Serverless --> Cloudflare[Cloudflare Workers]
    Serverless --> Netlify[Netlify Functions]
    style PaaS fill: #9f9
    style Serverless fill: #99f
    style IaaS fill: #f99
```

### Comparatif détaillé

#### PaaS : Facilité d'utilisation

<table>
<tr>
<th>Plateforme</th>
<th>Forces</th>
<th>Faiblesses</th>
<th>Idéal pour</th>
</tr>
<tr>
<td><b>Vercel</b></td>
<td>
- Next.js natif<br/>
- Edge Network<br/>
- DX excellent<br/>
- Preview déploiements
</td>
<td>
- Prix élevé gros trafic<br/>
- Frontend only<br/>
- Vendor lock-in Next.js
</td>
<td>
Applications React/Next.js<br/>
Sites statiques<br/>
Jamstack
</td>
</tr>
<tr>
<td><b>Render</b></td>
<td>
- Support PHP/Symfony<br/>
- PostgreSQL inclus<br/>
- Prix prévisibles<br/>
- Docker natif
</td>
<td>
- Moins de régions<br/>
- UI moins moderne<br/>
- Communauté petite
</td>
<td>
Full-stack (PHP, Node, Python)<br/>
Applications monolithiques
</td>
</tr>
<tr>
<td><b>Railway</b></td>
<td>
- UI magnifique<br/>
- Très simple<br/>
- Pricing usage-based<br/>
- Monorepos
</td>
<td>
- Jeune (moins mature)<br/>
- Support limité<br/>
- Features en beta
</td>
<td>
Side projects<br/>
Startups early-stage
</td>
</tr>
<tr>
<td><b>Fly.io</b></td>
<td>
- Proche du métal<br/>
- Multi-régions<br/>
- Low latency<br/>
- Flexible
</td>
<td>
- Plus technique<br/>
- Learning curve<br/>
- Prix variables
</td>
<td>
Apps distribuées<br/>
Edge computing<br/>
Gaming, real-time
</td>
</tr>
<tr>
<td><b>Heroku</b></td>
<td>
- Mature et stable<br/>
- Énorme écosystème<br/>
- Add-ons nombreux<br/>
- Documentation riche
</td>
<td>
- Cher (28$/mois min)<br/>
- Plus de plan gratuit<br/>
- Vieillissant
</td>
<td>
Entreprises établies<br/>
Applications critiques<br/>
Besoins d'add-ons
</td>
</tr>
</table>

#### IaaS : Contrôle maximal

<tabs>
<tab title="AWS (Amazon Web Services)">

**Points forts :**

- Leader du marché
- Services très nombreux (200+)
- Global (30+ régions)
- Mature et fiable

**Points faibles :**

- Complexité extrême
- Facturation complexe
- Courbe d'apprentissage raide

**Services clés :**

- EC2 : Serveurs virtuels
- RDS : Bases de données managées
- S3 : Stockage objets
- ECS/EKS : Containers
- Lambda : Serverless

**Quand utiliser :**

- Grandes entreprises
- Besoins complexes
- Multi-cloud
- Compliance stricte

</tab>
<tab title="Google Cloud Platform">

**Points forts :**

- Très bon réseau
- BigQuery (analytics)
- AI/ML de pointe
- Kubernetes natif (GKE)

**Points faibles :**

- Moins de services qu'AWS
- Documentation parfois lacunaire
- Support variable

**Services clés :**

- Compute Engine : VMs
- Cloud Run : Containers serverless
- Cloud SQL : Bases managées
- GKE : Kubernetes

**Quand utiliser :**

- Data science / ML
- Kubernetes natif
- Analytics massifs

</tab>
<tab title="DigitalOcean">

**Points forts :**

- Simple et clair
- Pricing transparent
- Documentation excellente
- Communauté active

**Points faibles :**

- Moins de services
- Pas de serverless natif
- Régions limitées

**Services clés :**

- Droplets : VMs simples
- App Platform : PaaS
- Managed Databases
- Spaces : S3-like

**Quand utiliser :**

- Startups et PME
- Besoins standards
- Budget contrôlé

</tab>
</tabs>

### Stratégie multi-cloud

Pour les applications critiques, une approche multi-cloud peut avoir du sens :

```mermaid
graph TB
    Users[Utilisateurs]
    Users --> CDN[Cloudflare CDN]
    CDN --> Vercel[Vercel<br/>Frontend]
    CDN --> LB[Load Balancer]
    LB --> Render[Render<br/>API Primary]
    LB --> Railway[Railway<br/>API Backup]
    Render --> PG1[(PostgreSQL<br/>Primary)]
    Railway --> PG2[(PostgreSQL<br/>Replica)]
    PG1 -. Replication .-> PG2
    style Vercel fill: #000, color: #fff
    style Render fill: #4f46e5, color: #fff
    style Railway fill: #c026d3, color: #fff
```

**Avantages :**

- Résilience extrême (si Render down, bascule sur Railway)
- Optimisation des coûts (meilleur prix pour chaque service)
- Éviter le vendor lock-in

**Inconvénients :**

- Complexité opérationnelle
- Coûts de coordination
- Risque de divergence

<warning>
<p><b>YAGNI (You Aren't Gonna Need It)</b></p>
<p>Pour 95% des projets, un seul provider (Vercel + Render) suffit largement. 
Ne complexifiez pas prématurément !</p>
</warning>

---

## Conclusion

### Ce que nous avons appris

Félicitations ! Vous maîtrisez maintenant le déploiement cloud de bout en bout :

**Concepts fondamentaux :**

- Différence IaaS / PaaS / SaaS
- Modèle de responsabilité partagée
- Build vs Runtime
- Stateless vs Stateful

**Compétences pratiques :**

- Déployer un frontend React sur Vercel
- Déployer un backend Symfony sur Render
- Configurer PostgreSQL et Redis managés
- Gérer les variables d'environnement et secrets
- Configurer DNS et SSL
- Monitorer avec logs et métriques
- Scaler horizontalement et verticalement
- Optimiser les coûts

**Outils et plateformes :**

- Vercel pour le frontend
- Render pour le backend
- Docker pour la conteneurisation
- Sentry pour l'error tracking
- Grafana/Datadog pour le monitoring

### Pistes pour aller plus loin

Maintenant que votre application est en production, voici les prochaines étapes :

<procedure title="Roadmap d'amélioration" id="roadmap">
<step>
<p><b>Infrastructure as Code</b></p>
<p>Automatisez complètement avec Terraform :</p>

```hcl
# terraform/main.tf
resource "render_web_service" "api" {
  name   = "api-symfony"
  env    = "docker"
  plan   = "starter"
  region = "frankfurt"
  
  env_vars = {
    APP_ENV = "prod"
  }
}
```

</step>

<step>
<p><b>CI/CD avancé</b></p>
<p>Ajoutez des tests E2E automatiques avant chaque déploiement</p>
</step>

<step>
<p><b>Observability complète</b></p>
<p>Intégrez Datadog pour des traces distribuées</p>
</step>

<step>
<p><b>Feature flags</b></p>
<p>Déployez du code désactivé, activez progressivement</p>

```php
if ($featureFlag->isEnabled('new_checkout')) {
    return $this->newCheckout();
}
return $this->oldCheckout();
```

</step>

<step>
<p><b>Chaos Engineering</b></p>
<p>Testez la résilience en simulant des pannes (Netflix Chaos Monkey)</p>
</step>
</procedure>

### Checklist pré-production

Avant de lancer en production, vérifiez :

- [ ] Variables d'environnement configurées
- [ ] Secrets sécurisés (pas dans le code)
- [ ] SSL activé sur tous les domaines
- [ ] CORS correctement configuré
- [ ] Health checks en place
- [ ] Logging structuré (JSON)
- [ ] Error tracking (Sentry)
- [ ] Backups automatiques de la DB
- [ ] Monitoring et alertes configurés
- [ ] Rate limiting activé
- [ ] Budget alerts configurés
- [ ] Documentation de déploiement à jour
- [ ] Plan de rollback défini
- [ ] Tests de charge réalisés
- [ ] Plan de disaster recovery documenté

---

## Questions techniques pour l'examen CDA

### Questions fondamentales

**Q1 : Quelle est la différence entre IaaS, PaaS et SaaS ? Donnez un exemple
de chaque.**

**Réponse suggérée :**

- **IaaS (Infrastructure as a Service)** : Le provider fournit des serveurs
  virtuels, du réseau, du stockage. L'utilisateur gère l'OS, le middleware,
  l'application. *Exemple : AWS EC2, DigitalOcean Droplets*

- **PaaS (Platform as a Service)** : Le provider gère l'infrastructure ET
  le runtime. L'utilisateur fournit juste son code. *Exemple : Render,
  Vercel, Heroku*

- **SaaS (Software as a Service)** : Le provider fournit une application
  complète prête à l'emploi. L'utilisateur n'a rien à gérer. *Exemple :
  Gmail, Salesforce, Office 365*

**L'analogie du restaurant** : IaaS = louer une cuisine vide, PaaS =
louer une cuisine équipée, SaaS = aller au restaurant.

---

**Q2 : Pourquoi ne faut-il jamais stocker de secrets dans le code source
ou les commiter dans Git ?**

**Réponse suggérée :**

1. **Sécurité** : Si le repository devient public (volontairement ou par
   erreur), les secrets sont exposés

2. **Historique Git** : Même si on supprime les secrets d'un commit, ils
   restent dans l'historique. Il faut réécrire tout l'historique avec
   `git filter-branch`

3. **Accès** : Tous les développeurs avec accès au repo ont accès aux
   secrets de production

**Solution :** Utiliser des variables d'environnement ou des gestionnaires
de secrets (Symfony Secrets, Vault, AWS Secrets Manager)

**Exemple concret :**

```php
// ❌ Mauvais
$stripeKey = 'sk_live_abc123...';

// ✅ Bon
$stripeKey = $_ENV['STRIPE_API_KEY'];
```

---

**Q3 : Qu'est-ce qu'un certificat SSL ? Pourquoi est-il obligatoire en 2024 ?**

**Réponse suggérée :**

Un certificat SSL (Secure Sockets Layer, maintenant TLS) chiffre les
communications entre le navigateur et le serveur.

**Pourquoi obligatoire :**

1. **Sécurité** : Empêche l'interception des données (mots de passe, cartes
   bancaires)
2. **Confiance** : Les navigateurs affichent un cadenas vert
3. **SEO** : Google pénalise les sites sans HTTPS
4. **Fonctionnalités modernes** : Service Workers, Geolocation API, etc.
   nécessitent HTTPS
5. **RGPD** : Requis pour transmettre des données personnelles

**En production moderne :** Let's Encrypt fournit des certificats gratuits.
Vercel et Render les génèrent automatiquement.

---

### Questions sur le déploiement

**Q4 : Expliquez le processus de déploiement d'une application React sur Vercel.**

**Réponse suggérée :**

1. **Connexion du repository** : Vercel se connecte à GitHub/GitLab

2. **Détection automatique** : Vercel analyse `package.json` et devine que
   c'est du React/Vite

3. **Configuration** :
    - Build command : `npm run build`
    - Output directory : `dist`
    - Environment variables

4. **À chaque push sur main** :
    - Clone du repo
    - Installation des dépendances (`npm install`)
    - Build (`npm run build`)
    - Déploiement sur le Edge Network (CDN global)
    - URL générée automatiquement

5. **Pour chaque Pull Request** :
    - Déploiement de preview avec URL unique
    - Commentaire automatique dans la PR avec le lien

6. **DNS et SSL** :
    - Configuration du CNAME chez le registrar
    - Certificat SSL généré automatiquement par Let's Encrypt

**Temps total : 2-3 minutes** du push à la mise en production.

---

**Q5 : Qu'est-ce que le CORS ? Pourquoi doit-on le configurer quand le frontend
et le backend sont sur des domaines différents ?**

**Réponse suggérée :**

**CORS (Cross-Origin Resource Sharing)** est un mécanisme de sécurité des
navigateurs qui restreint les requêtes HTTP entre différentes origines
(domaine, protocole ou port).

**Exemple :** Frontend sur `app.monsite.com` qui appelle une API sur
`api.monsite.com`

**Pourquoi ?** Par défaut, les navigateurs bloquent ces requêtes pour
empêcher des attaques XSS (Cross-Site Scripting).

**Solution :** Le serveur backend doit envoyer des headers CORS :

```php
Access-Control-Allow-Origin: https://app.monsite.com
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: Content-Type, Authorization
```

**Configuration Symfony :**

```yaml
nelmio_cors:
  paths:
    '^/api/':
      allow_origin: [ 'https://app.monsite.com' ]
      allow_methods: [ 'GET', 'POST', 'PUT', 'DELETE' ]
      allow_headers: [ 'Content-Type', 'Authorization' ]
```

**Piège courant :** Oublier d'ajouter les domaines de preview Vercel
(`*.vercel.app`) → Les tests sur les PR échouent !

---

**Q6 : Qu'est-ce qu'un health check ? Pourquoi est-il important ?**

**Réponse suggérée :**

Un **health check** est un endpoint (généralement `/health`) que la
plateforme interroge régulièrement pour vérifier que l'application fonctionne.

**Exemple simple :**

```php
#[Route('/health', methods: ['GET'])]
public function health(): JsonResponse {
    return $this->json(['status' => 'healthy']);
}
```

**Exemple avancé (avec vérifications) :**

```php
public function health(Connection $db): JsonResponse {
    $checks = [];
    
    // Vérifier la base de données
    try {
        $db->executeQuery('SELECT 1');
        $checks['database'] = 'ok';
    } catch (\Exception $e) {
        $checks['database'] = 'error';
        return $this->json($checks, 503);
    }
    
    return $this->json(['status' => 'healthy', 'checks' => $checks]);
}
```

**Importance :**

1. **Auto-healing** : Si le health check échoue 3 fois, Render redémarre
   automatiquement l'instance
2. **Load balancing** : Les instances unhealthy sont retirées du pool
3. **Zero-downtime deployments** : Les nouvelles instances ne reçoivent
   du trafic que quand elles passent le health check
4. **Monitoring** : Historique de disponibilité

**Piège :** Un health check qui retourne toujours 200 ne sert à rien !
Il faut vérifier les dépendances critiques (DB, Redis, services externes).

---

### Questions sur la scalabilité

**Q7 : Différence entre scaling vertical et horizontal ? Avantages et
inconvénients de chaque ?**

**Réponse suggérée :**

**Scaling vertical :** Augmenter la puissance d'un serveur (plus de CPU/RAM)

*Avantages :*

- Simple (pas de changement d'architecture)
- Pas de problème de synchronisation
- Sessions en mémoire OK

*Inconvénients :*

- Limite physique (on ne peut pas avoir 1000 CPU)
- Downtime pendant l'upgrade
- Single point of failure
- Coût exponentiel (doubler la puissance ≠ doubler le prix)

**Scaling horizontal :** Ajouter plus de serveurs

*Avantages :*

- Scalabilité quasi-infinie
- Haute disponibilité (si un serveur tombe, les autres continuent)
- Pas de downtime
- Coût linéaire

*Inconvénients :*

- Architecture complexe (load balancer, sessions distribuées)
- Problèmes de synchronisation
- Sessions en mémoire impossibles → Redis nécessaire
- Transactions distribuées complexes

**En pratique :** On commence par du vertical (simple), puis on passe à
l'horizontal quand nécessaire.

---

**Q8 : Qu'est-ce qu'un CDN ? Pourquoi Vercel utilise un Edge Network ?**

**Réponse suggérée :**

Un **CDN (Content Delivery Network)** est un réseau de serveurs dispersés
géographiquement qui cachent et servent votre contenu.

**Fonctionnement :**

1. L'origin (serveur principal) est aux USA
2. Le CDN réplique le contenu sur des edge servers en Europe, Asie, etc.
3. L'utilisateur parisien reçoit le contenu depuis le edge server parisien

**Avantages :**

- **Latence réduite** : 10ms au lieu de 150ms
- **Scalabilité** : Le CDN absorbe le trafic
- **Résilience** : Si l'origin est down, le edge peut servir depuis le cache
- **Économies** : Moins de load sur l'origin

**Vercel Edge Network :**

- 149 régions mondiales
- Cache automatique des assets statiques
- HTML servi depuis le edge le plus proche
- Pas de cold start (contrairement aux Functions)

**Cas d'usage parfait :** Sites statiques, blogs, landing pages, apps React

---

### Questions sur les coûts

**Q9 : Quels sont les principaux postes de coût dans le cloud ? Comment les
optimiser ?**

**Réponse suggérée :**

**Principaux postes :**

1. **Compute (CPU/RAM)** : Temps d'exécution des serveurs
2. **Storage** : Base de données, fichiers
3. **Bandwidth** : Trafic sortant (egress)
4. **Services additionnels** : Functions, builds, etc.

**Optimisations :**

**Compute :**

- Right-sizing : Ne pas surdimensionner les instances
- Auto-scaling : Réduire les instances aux heures creuses
- Spot instances (AWS) : Serveurs 70% moins chers mais interruptibles

**Storage :**

- Archivage : Déplacer les vieilles données vers du stockage froid
- Compression : Compresser les backups
- Lifecycle policies : Supprimer automatiquement les anciennes données

**Bandwidth :**

- CDN : Servir depuis le edge plutôt que l'origin
- Compression : Gzip/Brotli sur les assets
- Images optimisées : WebP, lazy loading
- Caching agressif : Moins de requêtes = moins de bandwidth

**Exemple concret :**

Une image JPEG de 2 MB, servie 10 000 fois/mois :

```
Sans optimisation : 2 MB × 10 000 = 20 GB/mois = 2.4€
Avec WebP + CDN :   0.4 MB × 10 000 = 4 GB/mois = 0.48€

Économie : 80%
```

---

**Q10 : Comparez le coût d'une infrastructure PaaS (Render) vs IaaS
(serveur VPS). Quand choisir l'un ou l'autre ?**

**Réponse suggérée :**

**Scénario : Application moyenne (API + DB + Cache)**

**PaaS (Render) :**

```
Web Service (Starter):     7€/mois
PostgreSQL (Starter):      7€/mois
Redis (Starter):           3€/mois
───────────────────────────────────
Total:                    17€/mois
```

**IaaS (VPS DigitalOcean) :**

```
VPS 2 GB RAM:             12€/mois
Temps DevOps setup:       20h × 50€/h = 1000€ (one-time)
Temps DevOps maintenance:  5h/mois × 50€/h = 250€/mois
───────────────────────────────────
Total mois 1:            1262€
Total récurrent:          262€/mois
```

**Quand choisir PaaS :**

- Startup / MVP : Time-to-market rapide
- Équipe petite : Pas de DevOps dédié
- Trafic modéré : < 100K requêtes/jour
- Focus produit : Se concentrer sur les features, pas l'infra

**Quand choisir IaaS :**

- Scale important : > 500€/mois de PaaS
- Besoins spécifiques : Configuration custom, kernel tuning
- Compliance : Besoin d'un contrôle total
- Équipe DevOps : Capacité à gérer l'infra

**Point de bascule :** Environ 500-1000€/mois de PaaS. Au-delà, il peut
être rentable de passer sur Kubernetes (EKS, GKE).

---

### Questions sur la sécurité

**Q11 : Comment gérer les secrets (API keys, passwords) en production de
manière sécurisée ?**

**Réponse suggérée :**

**Mauvaises pratiques (NE PAS FAIRE) :**

❌ Dans le code : `$apiKey = 'sk_live_abc123';`
❌ Dans Git : `.env` commité
❌ En clair dans l'interface : Pas de chiffrement

**Bonnes pratiques :**

1. **Variables d'environnement** (niveau de base)

```php
$apiKey = $_ENV['STRIPE_API_KEY'];
```

Sur Render : Settings → Environment → Add variable

2. **Symfony Secrets** (chiffrement)

```bash
# Générer les clés
php bin/console secrets:generate-keys --env=prod

# Ajouter un secret (sera chiffré)
php bin/console secrets:set STRIPE_KEY --env=prod
```

Résultat : `config/secrets/prod/prod.STRIPE_KEY.php` (chiffré, commitable)

3. **Secret managers externes** (niveau entreprise)

- **AWS Secrets Manager** : Rotation automatique, audit trail
- **HashiCorp Vault** : Secrets dynamiques, leasing
- **Azure Key Vault**, **GCP Secret Manager**

**Rotation des secrets :**

Planifier la rotation régulière (tous les 90 jours) :

```php
// Transition sans downtime
$primaryKey = $_ENV['STRIPE_KEY_PRIMARY'];
$secondaryKey = $_ENV['STRIPE_KEY_SECONDARY'];

try {
    return $this->chargeWithKey($primaryKey);
} catch (InvalidKeyException $e) {
    return $this->chargeWithKey($secondaryKey);
}
```

**Audit :** Logger les accès aux secrets (qui, quand, quelle ressource).

---

**Q12 : Qu'est-ce qu'une attaque par injection de headers ? Comment s'en
protéger en configurant CORS ?**

**Réponse suggérée :**

**Attaque :**

Un attaquant héberge un site malveillant `evil.com` qui fait des requêtes
vers votre API `api.monsite.com` :

```javascript
// Sur evil.com
fetch('https://api.monsite.com/users/me', {
    credentials: 'include'  // Envoie les cookies
})
    .then(response => {
        // L'attaquant récupère les données de l'utilisateur !
    })
```

**Sans CORS**, le navigateur autorise cette requête.

**Protection CORS :**

```yaml
# config/packages/nelmio_cors.yaml
nelmio_cors:
  paths:
    '^/api/':
      # Seulement ces domaines peuvent appeler l'API
      allow_origin: [ 'https://app.monsite.com' ]

      # Pas de wildcard en production !
      # allow_origin: ['*']  ❌ Dangereux

      # Autoriser les cookies/auth
      allow_credentials: true

      # Headers autorisés
      allow_headers: [ 'Content-Type', 'Authorization' ]
```

**Résultat :** Le navigateur bloque la requête depuis `evil.com` car
l'origin ne correspond pas.

**Points clés :**

1. **Preflight requests** : Le navigateur envoie d'abord une requête OPTIONS
2. **Simple requests vs Preflighted** : GET/POST simples skip le preflight
3. **Credentials** : Si `allow_credentials: true`, interdire `allow_origin: *`
4. **Headers custom** : Doivent être déclarés dans `allow_headers`

**Test CORS :**

```bash
# Depuis le bon domaine
curl -H "Origin: https://app.monsite.com" \
     https://api.monsite.com/api/users

# Devrait retourner :
# Access-Control-Allow-Origin: https://app.monsite.com

# Depuis un mauvais domaine
curl -H "Origin: https://evil.com" \
     https://api.monsite.com/api/users

# Devrait NE PAS retourner de header CORS
```

---

### Questions sur le monitoring

**Q13 : Quels sont les 4 Golden Signals du monitoring ? Donnez un exemple
pour chacun.**

**Réponse suggérée :**

Les **4 Golden Signals** (Google SRE) :

**1. Latency (Temps de réponse)**

Combien de temps une requête prend-elle ?

*Métriques :*

- P50 : 50% des requêtes < 100ms
- P95 : 95% des requêtes < 500ms
- P99 : 99% des requêtes < 2s

*Exemple :* Une API qui met 5 secondes à répondre → Mauvaise UX

**2. Traffic (Charge)**

Combien de requêtes par seconde ?

*Métriques :*

- Requêtes/seconde
- Utilisateurs actifs
- Bande passante utilisée

*Exemple :* Pic de trafic Black Friday → Prévoir le scaling

**3. Errors (Taux d'erreur)**

Combien de requêtes échouent ?

*Métriques :*

- % de 5xx errors
- % de 4xx errors
- Exceptions applicatives

*Exemple :* 10% de 500 errors → Bug critique en production

**4. Saturation (Utilisation des ressources)**

Les ressources sont-elles proches de la limite ?

*Métriques :*

- CPU usage : 80% → Risque de saturation
- RAM usage : 90% → OOM imminent
- Disk I/O : Queue length
- DB connections : 95/100 → Saturation

*Exemple :* DB connections pool à 100% → Nouvelles requêtes bloquées

**Dashboard idéal :** Affiche les 4 metrics en temps réel avec alertes
sur les seuils critiques.

---

**Q14 : Expliquez la différence entre logs, métriques et traces. Donnez
un cas d'usage pour chacun.**

**Réponse suggérée :**

**1. Logs : Le "quoi" et "quand"**

Enregistrements textuels d'événements

*Format :*

```json
{
  "timestamp": "2024-03-15T10:30:45Z",
  "level": "ERROR",
  "message": "Failed to charge customer",
  "context": {
    "customer_id": 123,
    "amount": 49.99,
    "error": "Card declined"
  }
}
```

*Cas d'usage :* Débugger une erreur spécifique. "Qu'est-ce qui s'est passé
pour la commande #789 ?"

**2. Métriques : Le "combien"**

Valeurs numériques agrégées

*Types :*

- **Counters** : Nombre d'événements (requêtes, erreurs)
- **Gauges** : Valeur à un instant T (RAM, connexions)
- **Histograms** : Distribution (temps de réponse)

*Exemple :*

```
http_requests_total{status="200"} 15234
http_requests_total{status="500"} 42
response_time_seconds{quantile="0.95"} 0.453
```

*Cas d'usage :* Monitoring temps réel. "Le taux d'erreur augmente, alerte !"

**3. Traces : Le "comment" et "où"**

Parcours d'une requête à travers les services

*Exemple de trace :*

```
Request ID: abc123
├── [10ms] API Gateway
├── [50ms] User Service
│   ├── [30ms] PostgreSQL query
│   └── [15ms] Redis cache
├── [100ms] Payment Service
│   ├── [80ms] Stripe API call  ⚠️ Lent !
│   └── [10ms] Save transaction
└── [5ms] Return response

Total: 165ms
```

*Cas d'usage :* Optimisation de performance. "Pourquoi cette requête est
lente ? Ah, l'appel à Stripe prend 80ms !"

**Complémentarité :**

- **Logs** : Debugging détaillé
- **Métriques** : Vue d'ensemble et alertes
- **Traces** : Compréhension du flow complet

En production moderne, on utilise les 3 ensemble (Observability).

---

**Q15 : Qu'est-ce que Sentry ? Pourquoi est-il complémentaire aux logs
traditionnels ?**

**Réponse suggérée :**

**Sentry** est une plateforme de monitoring d'erreurs et de performance.

**Différences avec les logs :**

<table>
<tr>
<th>Aspect</th>
<th>Logs traditionnels</th>
<th>Sentry</th>
</tr>
<tr>
<td><b>Format</b></td>
<td>Texte brut / JSON</td>
<td>Erreurs structurées avec contexte</td>
</tr>
<tr>
<td><b>Recherche</b></td>
<td>grep, regex</td>
<td>Indexation automatique, filtres</td>
</tr>
<tr>
<td><b>Grouping</b></td>
<td>Manuel</td>
<td>Grouping automatique par stack trace</td>
</tr>
<tr>
<td><b>Contexte</b></td>
<td>Ce que vous loggez</td>
<td>Breadcrumbs, user info, device</td>
</tr>
<tr>
<td><b>Source maps</b></td>
<td>Non</td>
<td>Oui (déobfuscation JS)</td>
</tr>
<tr>
<td><b>Alertes</b></td>
<td>Configuration manuelle</td>
<td>Alertes automatiques sur nouvelles erreurs</td>
</tr>
</table>

**Fonctionnalités clés :**

1. **Error Grouping** : `TypeError: Cannot read property 'name'` → Une seule
   issue avec 250 occurrences

2. **Breadcrumbs** : Historique des actions avant l'erreur

```javascript
// L'utilisateur a fait :
1.
Clicked
button
"Add to cart"
2.
API
call / api / cart / add
3.
Response
200
4.
Clicked
button
"Checkout"
5.
API
call / api / checkout
6.
ERROR: Payment
failed
```

3. **Release Tracking** : Associer les erreurs à une version

```bash
sentry-cli releases new v1.2.3
sentry-cli releases set-commits v1.2.3 --auto
```

4. **Source Maps** : Code JS déobfusqué

```
# Production (minifié)
at a (bundle.js:1:234)

# Sentry (avec source map)
at submitPayment (src/services/payment.js:42:15)
```

5. **Performance Monitoring** : Transactions lentes

**Cas d'usage typique :**

Vous recevez une alerte Sentry :

```
🚨 New Issue: TypeError in PaymentForm.jsx

Affected users: 15
First seen: 2 minutes ago
Environment: production

Stack trace:
  at PaymentForm.handleSubmit (PaymentForm.jsx:87)
  at onClick (Button.jsx:23)

Breadcrumbs:
  - User clicked "Pay now"
  - Fetched /api/payment-methods
  - Selected card ending in 4242
  - Clicked "Confirm payment"
  - ERROR

User: john@example.com (Premium plan)
Browser: Chrome 120 on macOS
```

Vous pouvez identifier et corriger le bug en quelques minutes !

---

Voilà un cours complet, pédagogique et détaillé sur le déploiement cloud avec Render et Vercel. Le document fait environ
2000 lignes et couvre tous les aspects demandés avec de nombreux diagrammes, exemples pratiques et analogies.