# Multi-environnement et Multi-tenant

## Objectifs pédagogiques

À l'issue de ce module, vous serez capable de :

- Comprendre et mettre en œuvre une architecture multi-environnement (dev, staging, production)
- Configurer et gérer plusieurs environnements avec Symfony et React
- Concevoir et implémenter une architecture multi-tenant
- Choisir la stratégie d'isolation des données adaptée à votre contexte
- Sécuriser une application multi-tenant
- Optimiser les performances dans un contexte multi-tenant
- Gérer le cycle de vie des tenants (onboarding, configuration, facturation)

## Introduction : Pourquoi c'est essentiel

Imaginez que vous êtes architecte et que vous devez concevoir plusieurs maisons. Vous ne construiriez pas directement la maison finale sans d'abord faire des plans, puis un prototype, puis des tests. De même, en développement logiciel, vous avez besoin de plusieurs "versions" de votre application : une pour expérimenter (développement), une pour tester (staging), et une pour vos clients (production).

Maintenant, imaginez que vous ne construisez pas une seule maison, mais un immeuble où chaque appartement est personnalisé pour son locataire, tout en partageant la même structure. C'est le principe du multi-tenant : une seule application qui sert plusieurs clients (tenants) de manière isolée et sécurisée.

Ces deux concepts sont au cœur des applications professionnelles modernes, particulièrement dans le monde du SaaS (Software as a Service). Maîtriser ces architectures vous permettra de :

- Développer et tester en toute sécurité sans impacter la production
- Créer des plateformes SaaS scalables pour plusieurs clients
- Optimiser les coûts d'infrastructure
- Garantir la sécurité et l'isolation des données

## Notions abordées et correspondance REAC

Ce module couvre les compétences suivantes du référentiel CDA :

**Compétence 1 : Concevoir et développer des composants d'interface utilisateur**
- Configuration React multi-environnement
- Gestion des features flags
- Personnalisation par tenant

**Compétence 2 : Concevoir et développer la persistance des données**
- Stratégies d'isolation des données (base par tenant, schéma, colonne)
- Migrations multi-environnement
- Row-Level Security PostgreSQL

**Compétence 3 : Concevoir et développer une application multicouche répartie**
- Architecture multi-tenant
- Tenant resolver et routing
- Configuration par environnement

**Compétence 6 : Mettre en œuvre une démarche DevOps**
- CI/CD multi-environnement
- Infrastructure as Code
- Déploiement par environnement

---

## Partie 1 : Gestion Multi-environnement

### 1.1 Concepts et architecture

#### L'analogie du restaurant

Pensez à un restaurant. Avant d'ouvrir au public, le chef teste ses recettes dans sa cuisine (développement), puis organise un service test avec quelques proches (staging), et enfin ouvre au grand public (production). Chaque "environnement" a ses propres règles :

- **Cuisine de test** : on peut faire des erreurs, expérimenter
- **Service test** : conditions presque réelles, mais avec un filet de sécurité
- **Service public** : aucune erreur tolérée, tout doit être parfait

Dans le développement logiciel, c'est exactement pareil.

#### Les environnements classiques

```plantuml
@startuml
!define RECTANGLE class

skinparam backgroundColor transparent
skinparam componentStyle rectangle

package "Environnements" {
    [Développement] as dev
    [Staging/Recette] as staging
    [Production] as prod
    
    dev -down-> staging : Code testé
    staging -down-> prod : Code validé
}

note right of dev
  - Tests locaux
  - Modifications fréquentes
  - Données de test
  - Pas de contraintes
end note

note right of staging
  - Copie de la production
  - Tests finaux
  - Données anonymisées
  - Validation métier
end note

note right of prod
  - Environnement client
  - Données réelles
  - Haute disponibilité
  - Monitoring strict
end note
@enduml
```

**Développement (dev)** : Votre terrain de jeu personnel. Vous pouvez tout casser, expérimenter, et faire des erreurs. C'est ici que vous passez la majorité de votre temps.

**Staging/Recette** : La répétition générale. Cet environnement est une copie conforme de la production, mais sans les vraies données clients. C'est ici que vous faites vos tests finaux avant de déployer.

**Production** : L'environnement réel utilisé par vos clients. Tout doit y fonctionner parfaitement. Toute erreur ici a un impact direct sur les utilisateurs.

> **Note**
>
> Certaines organisations ajoutent d'autres environnements : QA (Quality Assurance), UAT (User Acceptance Testing), ou Pre-production. Le nombre d'environnements dépend de votre contexte et de vos contraintes.

#### Environnements éphémères

Imaginez maintenant que pour chaque nouvelle fonctionnalité, vous créez un restaurant temporaire juste pour la tester, puis vous le détruisez une fois la validation faite. C'est le concept des **environnements éphémères** ou **feature branches**.

```mermaid
graph TD
    A[Branche main] --> B[Feature: Login SSO]
    A --> C[Feature: Dashboard]
    A --> D[Feature: API v2]
    
    B --> E[Environnement éphémère 1]
    C --> F[Environnement éphémère 2]
    D --> G[Environnement éphémère 3]
    
    E -.-> H[Supprimé après merge]
    F -.-> I[Supprimé après merge]
    G -.-> J[Supprimé après merge]
```

Ces environnements permettent :
- De tester une fonctionnalité isolément
- De partager un lien de démo avec un client
- D'éviter les conflits entre développeurs
- De faire des tests de validation métier avant le merge

#### Infrastructure as Code (IaC)

Pour gérer tous ces environnements, vous ne pouvez pas tout configurer manuellement à chaque fois. C'est là qu'intervient l'**Infrastructure as Code** : vous décrivez votre infrastructure dans des fichiers (comme du code), et des outils automatisent la création.

C'est comme avoir un plan architectural détaillé : au lieu de dire oralement "mets un serveur ici, une base de données là", vous écrivez tout dans un fichier, et un robot suit vos instructions à la lettre.

```yaml
# Exemple avec docker-compose.yml
version: '3.8'

services:
  app:
    image: myapp:${ENV_TAG:-dev}
    environment:
      APP_ENV: ${APP_ENV:-dev}
      DATABASE_URL: ${DATABASE_URL}
    ports:
      - "${APP_PORT:-8000}:8000"
```

Le contexte : Ce fichier Docker Compose utilise des variables d'environnement pour s'adapter automatiquement. Selon l'environnement (dev, staging, prod), les valeurs changent, mais la structure reste la même.

> **Warning**
>
> Le **configuration drift** est un danger réel : c'est quand vos environnements divergent progressivement. Par exemple, vous ajoutez manuellement une variable sur staging, mais oubliez de le faire en production. Résultat : un bug apparaît en production mais pas en staging. L'IaC aide à éviter ce problème.

---

### 1.2 Configuration par environnement Symfony

#### La hiérarchie des fichiers .env

Symfony utilise un système de fichiers `.env` en cascade, comme des filtres qui se superposent :

```mermaid
graph LR
    A[.env] --> B[.env.local]
    B --> C[.env.dev]
    C --> D[.env.dev.local]
    
    style A fill:#e1f5ff
    style B fill:#fff3cd
    style C fill:#d4edda
    style D fill:#f8d7da
```

**Ordre de priorité** (du plus faible au plus fort) :
1. `.env` : Valeurs par défaut, commitées dans Git
2. `.env.local` : Surcharge locale, **non commité**
3. `.env.{environment}` : Configuration spécifique (ex: `.env.prod`), commitée
4. `.env.{environment}.local` : Surcharge locale spécifique, **non commitée**

<tabs>
<tab title=".env (Base)">

```bash
# Configuration par défaut - TOUJOURS COMMITER CE FICHIER
APP_ENV=dev
APP_SECRET=changeme

# Database
DATABASE_URL="postgresql://user:pass@localhost:5432/myapp?
    serverVersion=15&charset=utf8"

# Redis
REDIS_URL=redis://localhost:6379

# Mailer (configuration dev par défaut)
MAILER_DSN=smtp://localhost:1025
```

Le contexte : Ce fichier contient les valeurs par défaut pour tous les développeurs. Il est versionné dans Git pour que tout le monde parte sur la même base.

</tab>
<tab title=".env.local (Personnel)">

```bash
# Surcharge personnelle - NE JAMAIS COMMITER
# Chaque développeur a ses propres valeurs

DATABASE_URL="postgresql://john:secret@localhost:5432/myapp_john?
    serverVersion=15"
MAILER_DSN=null://null
```

Le contexte : Ce fichier contient vos configurations personnelles. Il est dans `.gitignore` pour ne pas écraser les configurations des autres développeurs.

</tab>
<tab title=".env.prod (Production)">

```bash
# Configuration production - COMMITER CE FICHIER
APP_ENV=prod
APP_DEBUG=0

# Ces valeurs seront surchargées par .env.prod.local
# qui contient les vraies valeurs sensibles
DATABASE_URL="postgresql://db.prod:5432/myapp"
REDIS_URL=redis://cache.prod:6379
```

Le contexte : Ce fichier contient la configuration de production, mais sans les données sensibles (qui sont dans `.env.prod.local` ou des secrets).

</tab>
</tabs>

> **Tip**
>
> **Bonne pratique** : Ne mettez JAMAIS de vraies informations sensibles (mots de passe, API keys) dans les fichiers `.env` committés. Utilisez `.env.local` en développement, et des gestionnaires de secrets en production (comme les secrets Docker, Kubernetes, ou des services comme Vault).

#### Parameters et services conditionnels

Symfony permet de définir des paramètres différents selon l'environnement :

```yaml
# config/services.yaml
parameters:
    app.max_upload_size: 10485760  # 10 MB par défaut

when@dev:
    parameters:
        app.max_upload_size: 104857600  # 100 MB en dev

when@prod:
    parameters:
        app.max_upload_size: 5242880   # 5 MB en prod
```

Le contexte : Ici, on permet des uploads plus gros en développement (pour tester facilement), mais on les limite en production (pour économiser de l'espace et de la bande passante).

Vous pouvez aussi activer des services uniquement dans certains environnements :

```yaml
# config/services.yaml
services:
    # Service commun à tous les environnements
    App\Service\EmailService:
        arguments:
            $mailer: '@mailer'

when@dev:
    services:
        # Service actif seulement en dev
        App\Service\DebugLogger:
            arguments:
                $logPath: '%kernel.logs_dir%/debug.log'

when@prod:
    services:
        # Service actif seulement en prod
        App\Service\CacheWarmer:
            tags: ['kernel.cache_warmer']
```

Le contexte : Le `DebugLogger` ne sert qu'en développement pour voir ce qui se passe en détail. Le `CacheWarmer` n'est utile qu'en production pour optimiser les performances. Pourquoi charger des services inutiles ?

#### Feature flags

Les **feature flags** (ou feature toggles) sont comme des interrupteurs pour vos fonctionnalités. Vous pouvez activer/désactiver une fonctionnalité sans déployer de code.

```php
// src/Service/FeatureFlag.php
namespace App\Service;

class FeatureFlag
{
    private array $flags;

    public function __construct(
        private string $environment
    ) {
        // Configuration des flags par environnement
        $this->flags = [
            'new_dashboard' => [
                'dev' => true,
                'staging' => true,
                'prod' => false,  // Pas encore en prod
            ],
            'api_v2' => [
                'dev' => true,
                'staging' => false,
                'prod' => false,
            ],
        ];
    }

    public function isEnabled(string $flag): bool
    {
        return $this->flags[$flag][$this->environment] ?? false;
    }
}
```

Le contexte : Ce service permet de tester une nouvelle fonctionnalité en dev et staging, mais de la garder désactivée en production jusqu'à ce qu'elle soit prête. Très utile pour le déploiement continu.

Utilisation dans un contrôleur :

```php
#[Route('/dashboard', name: 'dashboard')]
public function dashboard(FeatureFlag $featureFlag): Response
{
    if ($featureFlag->isEnabled('new_dashboard')) {
        return $this->render('dashboard/new_version.html.twig');
    }
    
    return $this->render('dashboard/old_version.html.twig');
}
```

> **Note**
>
> Pour des feature flags plus avancés (avec interface d'administration, rollout progressif, A/B testing), utilisez des solutions comme **Unleash**, **LaunchDarkly**, ou **FlagSmith**.

---

### 1.3 Configuration par environnement React

#### Variables d'environnement

React (via Create React App ou Vite) utilise aussi des fichiers `.env`, mais avec une syntaxe spécifique :

<tabs>
<tab title=".env.development">

```bash
# Environnement de développement
REACT_APP_API_URL=http://localhost:8000/api
REACT_APP_WS_URL=ws://localhost:8000/ws
REACT_APP_ENABLE_REDUX_DEVTOOLS=true
REACT_APP_LOG_LEVEL=debug
```

</tab>
<tab title=".env.production">

```bash
# Environnement de production
REACT_APP_API_URL=https://api.monapp.com
REACT_APP_WS_URL=wss://api.monapp.com/ws
REACT_APP_ENABLE_REDUX_DEVTOOLS=false
REACT_APP_LOG_LEVEL=error
```

</tab>
</tabs>

Le contexte : Les variables commencent par `REACT_APP_` (ou `VITE_` avec Vite) pour être accessibles dans le code. React les injecte au moment du build.

> **Warning**
>
> Les variables React sont **injectées au build**, pas au runtime. Cela signifie que si vous buildez votre application avec `.env.production`, vous ne pouvez pas changer ces valeurs après sans rebuilder. C'est différent de Symfony où les variables sont lues au runtime.

Utilisation dans le code :

```typescript
// src/config/api.ts
export const apiConfig = {
    baseURL: process.env.REACT_APP_API_URL || 
        'http://localhost:8000/api',
    websocketURL: process.env.REACT_APP_WS_URL || 
        'ws://localhost:8000/ws',
    enableDevTools: 
        process.env.REACT_APP_ENABLE_REDUX_DEVTOOLS === 'true',
    logLevel: process.env.REACT_APP_LOG_LEVEL || 'info',
};

// src/services/api.ts
import axios from 'axios';
import { apiConfig } from '../config/api';

const api = axios.create({
    baseURL: apiConfig.baseURL,
    timeout: 10000,
    headers: {
        'Content-Type': 'application/json',
    },
});

// Ajout de logs uniquement en développement
if (apiConfig.logLevel === 'debug') {
    api.interceptors.request.use(request => {
        console.log('Request:', request);
        return request;
    });
}

export default api;
```

Le contexte : On centralise la configuration dans un fichier dédié, et on s'adapte selon l'environnement. Les logs ne sont activés qu'en développement.

#### Configuration au runtime (solution avancée)

Pour avoir une vraie configuration runtime (changeable sans rebuild), vous pouvez utiliser un endpoint API :

```typescript
// src/config/runtime.ts
interface RuntimeConfig {
    apiUrl: string;
    features: {
        newDashboard: boolean;
        betaFeatures: boolean;
    };
}

let runtimeConfig: RuntimeConfig | null = null;

export async function loadRuntimeConfig(): Promise<RuntimeConfig> {
    if (runtimeConfig) {
        return runtimeConfig;
    }
    
    // Appel à un endpoint qui retourne la config
    const response = await fetch('/config.json');
    runtimeConfig = await response.json();
    
    return runtimeConfig;
}

export function getRuntimeConfig(): RuntimeConfig {
    if (!runtimeConfig) {
        throw new Error(
            'Runtime config not loaded. ' +
            'Call loadRuntimeConfig() first.'
        );
    }
    return runtimeConfig;
}
```

Le contexte : On charge la configuration depuis un fichier JSON servi par le serveur. Cela permet de changer la configuration sans rebuilder le frontend.

```typescript
// src/App.tsx
import React, { useEffect, useState } from 'react';
import { loadRuntimeConfig } from './config/runtime';

function App() {
    const [configLoaded, setConfigLoaded] = useState(false);
    
    useEffect(() => {
        loadRuntimeConfig()
            .then(() => setConfigLoaded(true))
            .catch(error => 
                console.error('Failed to load config:', error)
            );
    }, []);
    
    if (!configLoaded) {
        return <div>Loading configuration...</div>;
    }
    
    return <YourApp />;
}
```

#### Feature toggles côté React

```typescript
// src/hooks/useFeatureFlag.ts
import { getRuntimeConfig } from '../config/runtime';

export function useFeatureFlag(flagName: string): boolean {
    const config = getRuntimeConfig();
    return config.features[flagName] ?? false;
}

// Utilisation dans un composant
function Dashboard() {
    const newDashboardEnabled = useFeatureFlag('newDashboard');
    
    if (newDashboardEnabled) {
        return <NewDashboard />;
    }
    
    return <OldDashboard />;
}
```

---

### 1.4 Base de données par environnement

#### Stratégies de données

Chaque environnement a besoin de données différentes :

```mermaid
graph TB
    A[Base de données] --> B[Développement]
    A --> C[Staging]
    A --> D[Production]
    
    B --> B1[Fixtures<br/>Données de test]
    C --> C1[Copie anonymisée<br/>de la production]
    D --> D1[Données réelles<br/>clients]
    
    style B1 fill:#e1f5ff
    style C1 fill:#fff3cd
    style D1 fill:#f8d7da
```

**Développement** : Utilisez des **fixtures** (données factices). Doctrine a un bundle pour ça :

```php
// src/DataFixtures/UserFixtures.php
namespace App\DataFixtures;

use App\Entity\User;
use Doctrine\Bundle\FixturesBundle\Fixture;
use Doctrine\Persistence\ObjectManager;
use Symfony\Component\PasswordHasher\Hasher\
    UserPasswordHasherInterface;

class UserFixtures extends Fixture
{
    public function __construct(
        private UserPasswordHasherInterface $passwordHasher
    ) {}

    public function load(ObjectManager $manager): void
    {
        // Créer des utilisateurs de test
        $users = [
            ['email' => 'admin@test.com', 'role' => 'ROLE_ADMIN'],
            ['email' => 'user@test.com', 'role' => 'ROLE_USER'],
            ['email' => 'demo@test.com', 'role' => 'ROLE_DEMO'],
        ];

        foreach ($users as $userData) {
            $user = new User();
            $user->setEmail($userData['email']);
            $user->setRoles([$userData['role']]);
            $user->setPassword(
                $this->passwordHasher->hashPassword($user, 'password')
            );
            
            $manager->persist($user);
        }

        $manager->flush();
    }
}
```

Le contexte : Les fixtures créent des données de test reproductibles. Chaque développeur peut réinitialiser sa base avec `php bin/console doctrine:fixtures:load` et retrouver le même état.

**Staging** : Utilisez une copie **anonymisée** de la production :

<procedure title="Anonymisation des données" id="anonymize-data">
<step>Faites un dump de la production</step>
<step>Anonymisez les données sensibles (emails, noms, téléphones)</step>
<step>Restaurez dans staging</step>
</procedure>

```sql
-- Script d'anonymisation PostgreSQL
UPDATE users 
SET email = CONCAT('user', id, '@example.com'),
    first_name = 'User',
    last_name = CONCAT('Test', id),
    phone = NULL;

UPDATE addresses
SET street = 'Test Street',
    city = 'Test City',
    postal_code = '00000';
```

Le contexte : L'anonymisation protège les données clients tout en gardant des données réalistes pour les tests. Respectez le RGPD !

> **Warning**
>
> L'anonymisation doit être **irréversible**. Ne vous contentez pas de remplacer "Jean Dupont" par "User 123" si vous pouvez retrouver l'original. Utilisez des outils comme **postgresql_anonymizer** ou **Faker** pour une vraie anonymisation.

#### Migrations et rollbacks

Les migrations doivent être **idempotentes** (exécutables plusieurs fois sans problème) et **réversibles** :

```php
// migrations/Version20240206120000.php
public function up(Schema $schema): void
{
    // Ajouter une colonne seulement si elle n'existe pas
    if (!$schema->getTable('users')->hasColumn('last_login')) {
        $this->addSql(
            'ALTER TABLE users ADD last_login TIMESTAMP NULL'
        );
    }
}

public function down(Schema $schema): void
{
    // Rollback : supprimer la colonne
    if ($schema->getTable('users')->hasColumn('last_login')) {
        $this->addSql('ALTER TABLE users DROP COLUMN last_login');
    }
}
```

Le contexte : Le `up()` applique la migration, le `down()` la défait. Testez toujours vos rollbacks en cas de problème en production.

<procedure title="Workflow de migration" id="migration-workflow">
<step>Générer la migration : <code>php bin/console make:migration</code></step>
<step>Vérifier le SQL généré</step>
<step>Tester en dev : <code>php bin/console doctrine:migrations:migrate</code></step>
<step>Tester le rollback : <code>php bin/console doctrine:migrations:migrate prev</code></step>
<step>Re-migrer et valider</step>
<step>Commiter la migration</step>
<step>Déployer en staging, puis en production</step>
</procedure>

---

### 1.5 CI/CD multi-environnement

#### Pipeline par environnement

Voici un workflow GitHub Actions qui déploie sur différents environnements selon la branche :

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [develop, staging, main]
  pull_request:
    branches: [develop, staging, main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.2'
          
      - name: Install dependencies
        run: composer install --prefer-dist --no-progress
        
      - name: Run tests
        run: php bin/phpunit

  deploy-dev:
    needs: test
    if: github.ref == 'refs/heads/develop'
    runs-on: ubuntu-latest
    environment:
      name: development
      url: https://dev.monapp.com
    steps:
      - name: Deploy to Dev
        run: |
          echo "Deploying to development..."
          # Commandes de déploiement

  deploy-staging:
    needs: test
    if: github.ref == 'refs/heads/staging'
    runs-on: ubuntu-latest
    environment:
      name: staging
      url: https://staging.monapp.com
    steps:
      - name: Deploy to Staging
        run: |
          echo "Deploying to staging..."
          # Commandes de déploiement

  deploy-prod:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://monapp.com
    steps:
      - name: Deploy to Production
        run: |
          echo "Deploying to production..."
          # Commandes de déploiement
```

Le contexte : Ce pipeline exécute les tests sur toutes les branches, puis déploie automatiquement selon la branche. `develop` va en dev, `staging` en staging, `main` en production.

#### Approval gates

Pour la production, ajoutez une validation manuelle :

```yaml
deploy-prod:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://monapp.com
    steps:
      - name: Wait for approval
        uses: trstringer/manual-approval@v1
        with:
          secret: ${{ secrets.GITHUB_TOKEN }}
          approvers: team-lead,ops-team
          
      - name: Deploy to Production
        run: |
          # Déploiement après approbation
```

Le contexte : Avant de déployer en production, le pipeline attend qu'un membre de l'équipe approuve. Cela évite les déploiements accidentels.

---

## Partie 2 : Architecture Multi-tenant

### 2.1 Concepts du multi-tenancy

#### L'analogie de l'immeuble

Imaginez un grand immeuble (votre application). Vous avez plusieurs options pour loger vos locataires (vos clients) :

**Option 1 : Un immeuble par locataire**
- Chaque client a son propre immeuble entier
- Isolation totale
- Très coûteux en maintenance
- C'est l'équivalent d'une **base de données par tenant**

**Option 2 : Un immeuble avec des étages séparés**
- Tous les clients sont dans le même immeuble
- Chaque client a son étage privé
- Infrastructure partagée (ascenseurs, chauffage)
- C'est l'équivalent d'un **schéma par tenant**

**Option 3 : Un immeuble avec des appartements**
- Tous les clients partagent le même étage
- Chaque appartement est séparé par des murs
- Maximum de partage d'infrastructure
- C'est l'équivalent d'une **colonne tenant_id**

```mermaid
graph TB
    A[Architecture Multi-tenant] --> B[Base par tenant]
    A --> C[Schéma par tenant]
    A --> D[Colonne tenant_id]
    
    B --> B1[Isolation maximale<br/>Coût élevé<br/>Scaling complexe]
    C --> C1[Bon compromis<br/>Isolation forte<br/>PostgreSQL only]
    D --> D1[Coût minimal<br/>Scaling facile<br/>Risque de fuite]
    
    style B1 fill:#f8d7da
    style C1 fill:#d4edda
    style D1 fill:#fff3cd
```

#### Cas d'usage

Le multi-tenant est **essentiel** pour les applications SaaS B2B :

- **Plateforme de gestion** : Chaque entreprise cliente a ses propres données
- **CRM/ERP** : Chaque organisation est isolée
- **Outils collaboratifs** : Chaque équipe travaille dans son espace
- **E-commerce multi-boutiques** : Chaque marchand a sa boutique

> **Note**
>
> Ne confondez pas multi-tenant avec multi-utilisateurs. Dans une application multi-utilisateurs simple (comme Facebook), tous les utilisateurs partagent le même espace de données avec des permissions. Dans du multi-tenant, chaque tenant (organisation/entreprise) a son propre espace isolé.

---

### 2.2 Stratégies d'isolation des données

#### Comparaison des stratégies

<table>
<tr>
<th>Critère</th>
<th>Base par tenant</th>
<th>Schéma par tenant</th>
<th>Colonne tenant_id</th>
</tr>
<tr>
<td>Isolation</td>
<td>Maximale</td>
<td>Forte</td>
<td>Moyenne</td>
</tr>
<tr>
<td>Performance</td>
<td>Excellente</td>
<td>Bonne</td>
<td>Peut se dégrader</td>
</tr>
<tr>
<td>Coût</td>
<td>Élevé</td>
<td>Moyen</td>
<td>Faible</td>
</tr>
<tr>
<td>Scaling</td>
<td>Difficile</td>
<td>Moyen</td>
<td>Facile</td>
</tr>
<tr>
<td>Migrations</td>
<td>Complexes</td>
<td>Moyennes</td>
<td>Simples</td>
</tr>
<tr>
<td>Customisation</td>
<td>Maximale</td>
<td>Bonne</td>
<td>Limitée</td>
</tr>
</table>

#### Stratégie 1 : Base de données par tenant

Chaque tenant a sa propre base de données physique.

```yaml
# config/packages/doctrine.yaml
doctrine:
    dbal:
        connections:
            tenant_1:
                url: '%env(resolve:TENANT_1_DATABASE_URL)%'
            tenant_2:
                url: '%env(resolve:TENANT_2_DATABASE_URL)%'
        default_connection: tenant_1
```

Le contexte : Doctrine peut gérer plusieurs connexions. Vous switchez entre les bases selon le tenant actuel.

```php
// src/Service/TenantConnection.php
namespace App\Service;

use Doctrine\DBAL\Connection;
use Doctrine\Persistence\
    ManagerRegistry;

class TenantConnection
{
    private ?string $currentTenant = null;

    public function __construct(
        private ManagerRegistry $registry
    ) {}

    public function switchTenant(string $tenantId): void
    {
        $this->currentTenant = $tenantId;
    }

    public function getConnection(): Connection
    {
        if (!$this->currentTenant) {
            throw new \RuntimeException(
                'No tenant selected'
            );
        }

        // Obtenir la connexion du tenant actuel
        $connectionName = 'tenant_' . $this->currentTenant;
        
        return $this->registry
            ->getConnection($connectionName);
    }
}
```

Le contexte : Ce service permet de changer de base de données dynamiquement selon le tenant.

**Avantages** :
- Isolation totale (pas de risque de fuite de données)
- Performance prévisible par tenant
- Backup/restore par tenant facile
- Customisation maximale (schéma différent par tenant possible)

**Inconvénients** :
- Coût élevé (une base par tenant)
- Migrations complexes (à exécuter sur toutes les bases)
- Gestion des connexions difficile
- Scaling horizontal compliqué

> **Warning**
>
> Cette approche ne scale pas au-delà de quelques centaines de tenants à cause du nombre de connexions et de la gestion.

#### Stratégie 2 : Schéma par tenant (PostgreSQL)

Tous les tenants partagent la même base, mais chacun a son propre schéma PostgreSQL.

```sql
-- Création de schémas par tenant
CREATE SCHEMA tenant_1;
CREATE SCHEMA tenant_2;

-- Création des tables dans chaque schéma
CREATE TABLE tenant_1.users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) NOT NULL
);

CREATE TABLE tenant_2.users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) NOT NULL
);
```

Le contexte : Un schéma PostgreSQL est comme un namespace pour vos tables. `tenant_1.users` et `tenant_2.users` sont des tables complètement séparées.

```php
// src/Service/TenantSchemaManager.php
namespace App\Service;

use Doctrine\DBAL\Connection;

class TenantSchemaManager
{
    public function __construct(
        private Connection $connection
    ) {}

    public function switchSchema(string $tenantId): void
    {
        $schemaName = 'tenant_' . $tenantId;
        
        // Changer le search_path PostgreSQL
        $this->connection->executeStatement(
            "SET search_path TO {$schemaName}"
        );
    }

    public function createSchemaForTenant(string $tenantId): void
    {
        $schemaName = 'tenant_' . $tenantId;
        
        // Créer le schéma
        $this->connection->executeStatement(
            "CREATE SCHEMA IF NOT EXISTS {$schemaName}"
        );
        
        // Copier la structure depuis le schéma template
        // (nécessite des commandes SQL avancées)
    }
}
```

Le contexte : En changeant le `search_path`, toutes les requêtes suivantes se font dans le schéma du tenant actuel.

**Avantages** :
- Bonne isolation
- Une seule connexion pour tous les tenants
- Performance correcte
- Backup par schéma possible

**Inconvénients** :
- Spécifique à PostgreSQL
- Migrations plus complexes (un schéma template + copie)
- Nombre de schémas limité (mais bien plus que de bases)

#### Stratégie 3 : Colonne tenant_id

Toutes les tables ont une colonne `tenant_id` qui identifie à quel tenant appartient chaque ligne.

```php
// src/Entity/User.php
namespace App\Entity;

use Doctrine\ORM\Mapping as ORM;

#[ORM\Entity]
#[ORM\Table(name: 'users')]
class User
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $id = null;

    #[ORM\Column]
    private ?int $tenantId = null;

    #[ORM\Column(length: 255)]
    private ?string $email = null;

    // Getters et setters...
}
```

Le contexte : Chaque entité a une colonne `tenant_id`. Les données de tous les tenants sont mélangées dans les mêmes tables.

Pour éviter d'oublier le filtre `WHERE tenant_id = ?`, utilisez un **filtre Doctrine global** :

```php
// src/EventListener/TenantFilterListener.php
namespace App\EventListener;

use App\Service\TenantContext;
use Doctrine\ORM\EntityManagerInterface;
use Symfony\Component\EventDispatcher\
    EventSubscriberInterface;
use Symfony\Component\HttpKernel\Event\RequestEvent;
use Symfony\Component\HttpKernel\KernelEvents;

class TenantFilterListener implements EventSubscriberInterface
{
    public function __construct(
        private EntityManagerInterface $em,
        private TenantContext $tenantContext
    ) {}

    public static function getSubscribedEvents(): array
    {
        return [
            KernelEvents::REQUEST => 'onKernelRequest',
        ];
    }

    public function onKernelRequest(RequestEvent $event): void
    {
        $tenantId = $this->tenantContext->getCurrentTenantId();
        
        if ($tenantId) {
            // Activer le filtre tenant
            $filter = $this->em->getFilters()
                ->enable('tenant_filter');
            $filter->setParameter('tenant_id', $tenantId);
        }
    }
}
```

Le contexte : À chaque requête HTTP, on active automatiquement un filtre Doctrine qui ajoute `WHERE tenant_id = ?` à toutes les requêtes.

```php
// src/Doctrine/Filter/TenantFilter.php
namespace App\Doctrine\Filter;

use Doctrine\ORM\Mapping\ClassMetadata;
use Doctrine\ORM\Query\Filter\SQLFilter;

class TenantFilter extends SQLFilter
{
    public function addFilterConstraint(
        ClassMetadata $targetEntity, 
        $targetTableAlias
    ): string {
        // Vérifier si l'entité a la propriété tenantId
        if (!$targetEntity->hasField('tenantId')) {
            return '';
        }

        $tenantId = $this->getParameter('tenant_id');
        
        return "{$targetTableAlias}.tenant_id = {$tenantId}";
    }
}
```

Le contexte : Ce filtre modifie automatiquement toutes les requêtes SQL pour ajouter la condition sur `tenant_id`.

**Configuration du filtre** :

```yaml
# config/packages/doctrine.yaml
doctrine:
    orm:
        filters:
            tenant_filter:
                class: App\Doctrine\Filter\TenantFilter
                enabled: false  # Activé dynamiquement
```

**Avantages** :
- Simple à implémenter
- Coût minimal (une seule base)
- Excellent scaling horizontal
- Migrations simples

**Inconvénients** :
- Risque de fuite de données (si filtre oublié)
- Performance peut se dégrader avec beaucoup de données
- Tous les tenants ont le même schéma
- Pas de backup par tenant

> **Warning**
>
> Avec cette approche, **testez rigoureusement** l'isolation. Une seule requête sans le filtre `tenant_id` peut exposer les données d'autres tenants. Considérez d'ajouter des **Row-Level Security** PostgreSQL comme couche de sécurité supplémentaire.

---

### 2.3 Implémentation Symfony

#### Tenant Resolver

Le **Tenant Resolver** détermine quel tenant fait la requête. Il peut le faire via :
- Sous-domaine : `tenant1.monapp.com`, `tenant2.monapp.com`
- Header HTTP : `X-Tenant-ID: tenant-123`
- JWT claim : le token contient l'ID du tenant
- Paramètre dans l'URL : `/tenant-123/dashboard`

```php
// src/Service/TenantContext.php
namespace App\Service;

use Symfony\Component\HttpFoundation\RequestStack;

class TenantContext
{
    private ?string $currentTenantId = null;

    public function __construct(
        private RequestStack $requestStack
    ) {}

    public function getCurrentTenantId(): ?string
    {
        if ($this->currentTenantId !== null) {
            return $this->currentTenantId;
        }

        $request = $this->requestStack->getCurrentRequest();
        if (!$request) {
            return null;
        }

        // Stratégie 1 : Sous-domaine
        $host = $request->getHost();
        if (preg_match('/^([^.]+)\.monapp\.com$/', $host, $matches)) {
            $this->currentTenantId = $matches[1];
            return $this->currentTenantId;
        }

        // Stratégie 2 : Header HTTP
        if ($request->headers->has('X-Tenant-ID')) {
            $this->currentTenantId = 
                $request->headers->get('X-Tenant-ID');
            return $this->currentTenantId;
        }

        // Stratégie 3 : User JWT (si authentifié)
        // $user = $this->security->getUser();
        // if ($user instanceof TenantAwareUser) {
        //     $this->currentTenantId = $user->getTenantId();
        // }

        return null;
    }

    public function setCurrentTenantId(string $tenantId): void
    {
        $this->currentTenantId = $tenantId;
    }
}
```

Le contexte : Ce service centralise la logique de détection du tenant. Une fois le tenant identifié, on peut l'utiliser partout dans l'application.

#### Configuration par tenant

Certains tenants peuvent avoir des configurations spécifiques :

```php
// src/Entity/Tenant.php
namespace App\Entity;

use Doctrine\ORM\Mapping as ORM;

#[ORM\Entity]
class Tenant
{
    #[ORM\Id]
    #[ORM\Column]
    private ?string $id = null;

    #[ORM\Column]
    private ?string $name = null;

    #[ORM\Column]
    private ?string $subdomain = null;

    #[ORM\Column(type: 'json')]
    private array $settings = [];

    public function getSetting(string $key, mixed $default = null): mixed
    {
        return $this->settings[$key] ?? $default;
    }

    public function setSetting(string $key, mixed $value): void
    {
        $this->settings[$key] = $value;
    }

    // Exemple de settings :
    // [
    //   'theme' => 'dark',
    //   'max_users' => 50,
    //   'features' => ['api_access', 'advanced_reports'],
    //   'logo_url' => 'https://cdn.../logo.png'
    // ]
}
```

Le contexte : Chaque tenant peut avoir ses propres paramètres stockés en JSON. C'est flexible et permet de la customisation sans ajouter de colonnes.

---

### 2.4 Gestion des tenants

#### Onboarding de nouveaux tenants

L'onboarding doit être **automatisé** pour scaler :

<procedure title="Processus d'onboarding" id="tenant-onboarding">
<step>Inscription du tenant (formulaire web ou API)</step>
<step>Création de l'entité Tenant en base</step>
<step>Provisioning des ressources (schéma, sous-domaine, etc.)</step>
<step>Initialisation des données (fixtures de départ)</step>
<step>Envoi de l'email de bienvenue</step>
<step>Activation du tenant</step>
</procedure>

```php
// src/Service/TenantProvisioning.php
namespace App\Service;

use App\Entity\Tenant;
use Doctrine\ORM\EntityManagerInterface;

class TenantProvisioning
{
    public function __construct(
        private EntityManagerInterface $em,
        private TenantSchemaManager $schemaManager,
        private \Swift_Mailer $mailer
    ) {}

    public function createTenant(
        string $name, 
        string $subdomain, 
        string $adminEmail
    ): Tenant {
        // 1. Créer l'entité Tenant
        $tenant = new Tenant();
        $tenant->setId(uniqid('tenant_'));
        $tenant->setName($name);
        $tenant->setSubdomain($subdomain);
        $tenant->setSettings([
            'max_users' => 10,  // Plan gratuit
            'features' => ['basic'],
        ]);

        $this->em->persist($tenant);
        $this->em->flush();

        // 2. Provisionner les ressources
        $this->schemaManager->createSchemaForTenant($tenant->getId());

        // 3. Initialiser les données de départ
        $this->initializeTenantData($tenant);

        // 4. Envoyer l'email de bienvenue
        $this->sendWelcomeEmail($tenant, $adminEmail);

        return $tenant;
    }

    private function initializeTenantData(Tenant $tenant): void
    {
        // Créer un admin par défaut, des catégories, etc.
        // Selon la stratégie choisie (schéma ou tenant_id)
    }

    private function sendWelcomeEmail(
        Tenant $tenant, 
        string $email
    ): void {
        $message = (new \Swift_Message('Bienvenue !'))
            ->setFrom('noreply@monapp.com')
            ->setTo($email)
            ->setBody(
                "Votre espace {$tenant->getName()} est prêt !\n" .
                "URL : https://{$tenant->getSubdomain()}.monapp.com"
            );

        $this->mailer->send($message);
    }
}
```

Le contexte : Ce service orchestre tout le processus de création d'un tenant. Il peut être appelé par un contrôleur d'inscription ou un worker asynchrone.

---

### 2.5 Frontend et multi-tenancy

#### Détection du tenant

Côté React, détectez le tenant au chargement :

```typescript
// src/services/tenantService.ts
class TenantService {
    private tenantId: string | null = null;

    detectTenant(): string | null {
        if (this.tenantId) {
            return this.tenantId;
        }

        // Méthode 1 : Sous-domaine
        const hostname = window.location.hostname;
        const match = hostname.match(/^([^.]+)\.monapp\.com$/);
        if (match) {
            this.tenantId = match[1];
            return this.tenantId;
        }

        // Méthode 2 : LocalStorage (si tenant sélectionné)
        const stored = localStorage.getItem('tenant_id');
        if (stored) {
            this.tenantId = stored;
            return this.tenantId;
        }

        return null;
    }

    setTenant(tenantId: string): void {
        this.tenantId = tenantId;
        localStorage.setItem('tenant_id', tenantId);
    }

    getTenantId(): string | null {
        return this.tenantId;
    }
}

export const tenantService = new TenantService();
```

Le contexte : Ce service détecte et stocke le tenant actuel. Il peut être initialisé au démarrage de l'app.

#### Thèmes personnalisés par tenant

```typescript
// src/hooks/useTenantTheme.ts
import { useEffect, useState } from 'react';
import { tenantService } from '../services/tenantService';

interface TenantTheme {
    primaryColor: string;
    logoUrl: string;
    companyName: string;
}

export function useTenantTheme(): TenantTheme | null {
    const [theme, setTheme] = useState<TenantTheme | null>(null);

    useEffect(() => {
        const tenantId = tenantService.getTenantId();
        if (!tenantId) return;

        // Récupérer le thème du tenant via l'API
        fetch(`/api/tenants/${tenantId}/theme`)
            .then(res => res.json())
            .then(data => setTheme(data))
            .catch(err => 
                console.error('Failed to load tenant theme', err)
            );
    }, []);

    return theme;
}

// Utilisation
function App() {
    const theme = useTenantTheme();

    if (!theme) {
        return <div>Loading...</div>;
    }

    return (
        <div style={{ '--primary-color': theme.primaryColor }}>
            <header>
                <img src={theme.logoUrl} alt={theme.companyName} />
            </header>
            {/* Reste de l'app */}
        </div>
    );
}
```

Le contexte : Le thème est chargé dynamiquement selon le tenant. Chaque tenant peut avoir ses couleurs, son logo, etc.

---

### 2.6 Sécurité multi-tenant

#### Tests de non-régression

La sécurité est **critique** en multi-tenant. Un bug peut exposer les données d'un tenant à un autre.

```php
// tests/Security/TenantIsolationTest.php
namespace App\Tests\Security;

use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;

class TenantIsolationTest extends WebTestCase
{
    public function testUserCannotAccessOtherTenantData(): void
    {
        $client = static::createClient();

        // Se connecter en tant qu'utilisateur du tenant 1
        $this->loginAsTenant1User($client);

        // Essayer d'accéder aux données du tenant 2
        $client->request('GET', '/api/users/tenant2-user-id');

        // Doit retourner 403 ou 404, pas 200
        $this->assertNotEquals(
            200, 
            $client->getResponse()->getStatusCode()
        );
    }

    public function testTenantFilterIsAlwaysApplied(): void
    {
        // Vérifier qu'aucune requête ne retourne 
        // des données multi-tenant
        $client = static::createClient();
        $this->loginAsTenant1User($client);

        $client->request('GET', '/api/products');
        $response = json_decode(
            $client->getResponse()->getContent(), 
            true
        );

        // Tous les produits doivent appartenir au tenant 1
        foreach ($response as $product) {
            $this->assertEquals('tenant1', $product['tenantId']);
        }
    }
}
```

Le contexte : Ces tests vérifient l'isolation. Ils doivent être exécutés à chaque déploiement pour détecter les régressions.

#### Audit et logging

Loggez toutes les actions sensibles avec le tenant ID :

```php
// src/EventListener/TenantAuditListener.php
namespace App\EventListener;

use Psr\Log\LoggerInterface;
use Symfony\Component\EventDispatcher\
    EventSubscriberInterface;
use Symfony\Component\HttpKernel\Event\RequestEvent;

class TenantAuditListener implements EventSubscriberInterface
{
    public function __construct(
        private LoggerInterface $logger,
        private TenantContext $tenantContext
    ) {}

    public function onKernelRequest(RequestEvent $event): void
    {
        $request = $event->getRequest();
        $tenantId = $this->tenantContext->getCurrentTenantId();

        // Logger chaque requête avec le tenant
        $this->logger->info('Request', [
            'tenant_id' => $tenantId,
            'method' => $request->getMethod(),
            'uri' => $request->getRequestUri(),
            'ip' => $request->getClientIp(),
        ]);
    }

    public static function getSubscribedEvents(): array
    {
        return [
            KernelEvents::REQUEST => 'onKernelRequest',
        ];
    }
}
```

---

### 2.7 Performance et scalabilité

#### Sharding de base de données

Quand vous avez trop de tenants pour une seule base, utilisez le **sharding** :

```mermaid
graph TB
    A[Load Balancer] --> B[App Server 1]
    A --> C[App Server 2]
    
    B --> D[DB Shard 1<br/>Tenants 1-1000]
    B --> E[DB Shard 2<br/>Tenants 1001-2000]
    C --> D
    C --> E
    
    F[Tenant Router] -.-> D
    F -.-> E
```

Le contexte : Les tenants sont répartis sur plusieurs bases selon une clé (par exemple l'ID modulo le nombre de shards).

```php
// src/Service/ShardRouter.php
namespace App\Service;

class ShardRouter
{
    private const SHARDS = [
        'shard_1' => 'postgresql://db1/app',
        'shard_2' => 'postgresql://db2/app',
    ];

    public function getShardForTenant(string $tenantId): string
    {
        // Hash du tenant ID pour répartir uniformément
        $hash = crc32($tenantId);
        $shardIndex = $hash % count(self::SHARDS);
        
        return array_keys(self::SHARDS)[$shardIndex];
    }

    public function getConnectionUrl(string $tenantId): string
    {
        $shard = $this->getShardForTenant($tenantId);
        return self::SHARDS[$shard];
    }
}
```

#### Cache par tenant

Ne mélangez jamais les caches de différents tenants :

```php
// src/Service/TenantCacheService.php
namespace App\Service;

use Symfony\Contracts\Cache\CacheInterface;

class TenantCacheService
{
    public function __construct(
        private CacheInterface $cache,
        private TenantContext $tenantContext
    ) {}

    public function get(string $key, callable $callback): mixed
    {
        $tenantId = $this->tenantContext->getCurrentTenantId();
        $fullKey = "tenant_{$tenantId}_{$key}";
        
        return $this->cache->get($fullKey, $callback);
    }

    public function delete(string $key): void
    {
        $tenantId = $this->tenantContext->getCurrentTenantId();
        $fullKey = "tenant_{$tenantId}_{$key}";
        
        $this->cache->delete($fullKey);
    }

    public function clearTenantCache(string $tenantId): void
    {
        // Supprimer toutes les clés du tenant
        // (nécessite un cache qui supporte les tags ou patterns)
    }
}
```

Le contexte : Chaque clé de cache est préfixée par le tenant ID pour éviter les collisions.

---

### 2.8 Facturation et métriques

#### Usage par tenant

Trackez l'utilisation pour facturer équitablement :

```php
// src/Service/TenantUsageTracker.php
namespace App\Service;

use App\Entity\TenantUsage;
use Doctrine\ORM\EntityManagerInterface;

class TenantUsageTracker
{
    public function __construct(
        private EntityManagerInterface $em,
        private TenantContext $tenantContext
    ) {}

    public function trackApiCall(string $endpoint): void
    {
        $tenantId = $this->tenantContext->getCurrentTenantId();
        
        $usage = $this->getOrCreateUsage($tenantId);
        $usage->incrementApiCalls();
        
        $this->em->flush();
    }

    public function trackStorageUsage(int $bytes): void
    {
        $tenantId = $this->tenantContext->getCurrentTenantId();
        
        $usage = $this->getOrCreateUsage($tenantId);
        $usage->addStorageBytes($bytes);
        
        $this->em->flush();
    }

    public function checkQuota(string $metric): bool
    {
        $tenantId = $this->tenantContext->getCurrentTenantId();
        $tenant = $this->em->find(Tenant::class, $tenantId);
        $usage = $this->getOrCreateUsage($tenantId);

        $limit = $tenant->getSetting("quota_{$metric}");
        $current = $usage->getMetric($metric);

        return $current < $limit;
    }

    private function getOrCreateUsage(
        string $tenantId
    ): TenantUsage {
        // Récupérer ou créer l'objet de tracking
        // pour le mois en cours
    }
}
```

Le contexte : Ce service enregistre toutes les métriques d'usage. Il peut être appelé dans des event listeners pour tracker automatiquement.

```php
// Exemple d'utilisation
public function uploadFile(Request $request): Response
{
    // Vérifier le quota avant d'uploader
    if (!$this->usageTracker->checkQuota('storage')) {
        throw new \Exception('Storage quota exceeded');
    }

    // Uploader le fichier
    $file = $request->files->get('file');
    $size = $file->getSize();

    // Tracker l'usage
    $this->usageTracker->trackStorageUsage($size);

    return new Response('File uploaded');
}
```

---

## Partie 3 : Cas pratique complet

### Architecture d'une plateforme SaaS

Imaginons une plateforme de gestion de projets SaaS. Voici l'architecture complète :

```plantuml
@startuml
!define RECTANGLE class

skinparam componentStyle rectangle

package "Frontend" {
    [React App] as frontend
    [Tenant Router] as router
}

package "Backend" {
    [Symfony API] as api
    [Tenant Resolver] as resolver
    [Tenant Filter] as filter
}

package "Data Layer" {
    database "PostgreSQL" {
        [Schema tenant_1] as s1
        [Schema tenant_2] as s2
        [Schema tenant_N] as sn
    }
    
    [Redis Cache] as cache
}

package "Infrastructure" {
    [Load Balancer] as lb
    [Docker Swarm] as swarm
}

frontend --> router : Détecte tenant
router --> lb : Requête avec tenant
lb --> swarm : Route vers app
swarm --> api
api --> resolver : Identifie tenant
resolver --> filter : Active filtre
filter --> s1
filter --> s2
filter --> sn
api --> cache : Cache par tenant
@enduml
```

### Implémentation complète

<tabs>
<tab title="Entités">

```php
// src/Entity/Tenant.php
namespace App\Entity;

use Doctrine\ORM\Mapping as ORM;

#[ORM\Entity]
class Tenant
{
    #[ORM\Id]
    #[ORM\Column]
    private ?string $id = null;

    #[ORM\Column]
    private ?string $name = null;

    #[ORM\Column(unique: true)]
    private ?string $subdomain = null;

    #[ORM\Column]
    private ?string $plan = 'free';

    #[ORM\Column(type: 'json')]
    private array $settings = [];

    #[ORM\Column]
    private ?\DateTimeImmutable $createdAt = null;

    // Getters/Setters...
}

// src/Entity/Project.php (données du tenant)
namespace App\Entity;

use Doctrine\ORM\Mapping as ORM;

#[ORM\Entity]
class Project
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $id = null;

    #[ORM\Column]
    private ?string $tenantId = null;

    #[ORM\Column]
    private ?string $name = null;

    #[ORM\Column(type: 'text', nullable: true)]
    private ?string $description = null;

    // Relations, getters, setters...
}
```

</tab>
<tab title="Services">

```php
// src/Service/TenantContext.php
namespace App\Service;

class TenantContext
{
    private ?string $tenantId = null;
    private ?Tenant $tenant = null;

    public function setTenant(Tenant $tenant): void
    {
        $this->tenant = $tenant;
        $this->tenantId = $tenant->getId();
    }

    public function getCurrentTenantId(): ?string
    {
        return $this->tenantId;
    }

    public function getCurrentTenant(): ?Tenant
    {
        return $this->tenant;
    }
}

// src/EventListener/TenantListener.php
namespace App\EventListener;

use App\Repository\TenantRepository;
use App\Service\TenantContext;
use Symfony\Component\EventDispatcher\
    EventSubscriberInterface;
use Symfony\Component\HttpKernel\Event\RequestEvent;
use Symfony\Component\HttpKernel\Exception\
    NotFoundHttpException;
use Symfony\Component\HttpKernel\KernelEvents;

class TenantListener implements EventSubscriberInterface
{
    public function __construct(
        private TenantContext $tenantContext,
        private TenantRepository $tenantRepository
    ) {}

    public function onKernelRequest(RequestEvent $event): void
    {
        $request = $event->getRequest();
        
        // Extraire le tenant du sous-domaine
        $host = $request->getHost();
        if (!preg_match(
            '/^([^.]+)\.monapp\.com$/', 
            $host, 
            $matches
        )) {
            return; // Pas de sous-domaine, skip
        }

        $subdomain = $matches[1];
        
        // Charger le tenant
        $tenant = $this->tenantRepository
            ->findOneBy(['subdomain' => $subdomain]);
            
        if (!$tenant) {
            throw new NotFoundHttpException(
                'Tenant not found'
            );
        }

        // Définir le contexte
        $this->tenantContext->setTenant($tenant);
    }

    public static function getSubscribedEvents(): array
    {
        return [
            KernelEvents::REQUEST => [
                'onKernelRequest', 
                20  // Priorité haute
            ],
        ];
    }
}
```

</tab>
<tab title="React Integration">

```typescript
// src/contexts/TenantContext.tsx
import React, { 
    createContext, 
    useContext, 
    useEffect, 
    useState 
} from 'react';

interface Tenant {
    id: string;
    name: string;
    subdomain: string;
    plan: string;
    settings: Record<string, any>;
}

interface TenantContextType {
    tenant: Tenant | null;
    loading: boolean;
}

const TenantContext = createContext<
    TenantContextType | undefined
>(undefined);

export function TenantProvider({ 
    children 
}: { children: React.ReactNode }) {
    const [tenant, setTenant] = useState<Tenant | null>(null);
    const [loading, setLoading] = useState(true);

    useEffect(() => {
        // Extraire le sous-domaine
        const hostname = window.location.hostname;
        const match = hostname.match(/^([^.]+)\.monapp\.com$/);
        
        if (!match) {
            setLoading(false);
            return;
        }

        const subdomain = match[1];

        // Charger les infos du tenant
        fetch(`/api/tenants/${subdomain}`)
            .then(res => res.json())
            .then(data => {
                setTenant(data);
                setLoading(false);
            })
            .catch(err => {
                console.error('Failed to load tenant', err);
                setLoading(false);
            });
    }, []);

    return (
        <TenantContext.Provider value={{ tenant, loading }}>
            {children}
        </TenantContext.Provider>
    );
}

export function useTenant() {
    const context = useContext(TenantContext);
    if (!context) {
        throw new Error(
            'useTenant must be used within TenantProvider'
        );
    }
    return context;
}
```

</tab>
</tabs>

---

## Conclusion

Vous venez de découvrir deux piliers essentiels du développement professionnel moderne : le **multi-environnement** et le **multi-tenant**.

**Ce que vous avez appris** :

1. **Multi-environnement** : Comment organiser votre code pour le développer, le tester, et le déployer en toute sécurité
2. **Configuration dynamique** : Adapter votre application selon l'environnement sans changer le code
3. **Multi-tenant** : Créer des applications SaaS qui servent plusieurs clients de manière isolée
4. **Stratégies d'isolation** : Choisir entre base par tenant, schéma, ou colonne selon vos contraintes
5. **Sécurité** : Garantir l'isolation des données et prévenir les fuites
6. **Performance** : Optimiser une architecture multi-tenant avec cache, sharding, et quotas

<!--
**Pour aller plus loin** :

- **Row-Level Security (RLS)** PostgreSQL pour une sécurité au niveau base de données
- **Feature flags avancés** avec Unleash ou LaunchDarkly
- **Infrastructure as Code** avec Terraform ou Pulumi
- **Kubernetes** pour orchestrer des environnements complexes
- **Service mesh** (Istio) pour gérer le trafic multi-tenant
- **Distributed tracing** pour débugger en multi-tenant
-->


Le multi-environnement et le multi-tenant ne sont pas des "features" de votre application, ce sont des **fondations architecturales**. Pensez-y dès le début de votre projet, car les ajouter après coup est extrêmement coûteux.

---

## Questions techniques pour l'examen CDA

### Questions sur le Multi-environnement

**Question 1** : Quelle est la différence entre les fichiers `.env`, `.env.local` et `.env.prod` dans Symfony ? Lesquels doit-on commiter dans Git ?

> **Réponse suggérée** : `.env` contient les valeurs par défaut et doit être commité. `.env.local` contient les surcharges personnelles de chaque développeur et ne doit PAS être commité (dans `.gitignore`). `.env.prod` contient la configuration de production (sans les secrets) et peut être commité. Les secrets de production doivent être dans `.env.prod.local` (non commité) ou dans un gestionnaire de secrets. Hiérarchie de priorité : `.env` < `.env.local` < `.env.{environment}` < `.env.{environment}.local`.

**Question 2** : Qu'est-ce qu'un environnement éphémère et quel est son avantage ?

> **Réponse suggérée** : Un environnement éphémère est un environnement temporaire créé automatiquement pour une feature branch, puis détruit après le merge. Avantages : permet de tester une fonctionnalité isolément, de partager un lien de démo avec le client, d'éviter les conflits entre développeurs, et de faire des tests de validation avant merge. Utilisé notamment dans les preview deployments de Vercel ou les review apps de Heroku.

**Question 3** : Pourquoi les variables d'environnement React sont-elles injectées au build et pas au runtime ? Quelles sont les implications ?

> **Réponse suggérée** : Les variables React (REACT_APP_* ou VITE_*) sont injectées au build car elles sont remplacées dans le bundle JavaScript par leur valeur. Implications : on ne peut pas changer ces valeurs après le build sans rebuilder. Pour une vraie configuration runtime, il faut charger la config depuis un endpoint API ou un fichier JSON servi par le serveur. Différence majeure avec Symfony où les variables sont lues au runtime du serveur.

**Question 4** : Qu'est-ce que le "configuration drift" et comment l'éviter ?

> **Réponse suggérée** : Le configuration drift est la divergence progressive entre les environnements (par exemple, une variable ajoutée manuellement en staging mais oubliée en production). Pour l'éviter : utiliser l'Infrastructure as Code (tout dans des fichiers versionnés), automatiser les déploiements, avoir un processus de promotion entre environnements, faire des audits réguliers de configuration, et utiliser des outils de détection de drift.

**Question 5** : Qu'est-ce qu'un feature flag et comment l'implémenter simplement en Symfony ?

> **Réponse suggérée** : Un feature flag est un interrupteur logiciel pour activer/désactiver une fonctionnalité sans déployer de code. Implémentation simple : créer un service qui lit la configuration (fichier ou base de données) et retourne un booléen. Exemple : `$featureFlag->isEnabled('new_dashboard')`. Permet de tester en production avec un sous-ensemble d'utilisateurs, de faire du A/B testing, ou de garder des fonctionnalités désactivées jusqu'à leur complétion. Pour des besoins avancés, utiliser Unleash ou LaunchDarkly.

### Questions sur le Multi-tenant

**Question 6** : Quelles sont les trois stratégies principales d'isolation des données en multi-tenant ? Comparez leurs avantages et inconvénients.

> **Réponse suggérée** :
> 1. **Base par tenant** : isolation maximale, coût élevé, scaling difficile. Pour peu de gros clients.
> 2. **Schéma par tenant** (PostgreSQL) : bon compromis, bonne isolation, PostgreSQL only. Pour moyennes à grandes plateformes.
> 3. **Colonne tenant_id** : coût minimal, scaling facile, risque de fuite de données. Pour SaaS avec beaucoup de petits clients.
     > Le choix dépend du nombre de tenants, du budget, des exigences d'isolation et de la capacité à gérer la complexité.

**Question 7** : Comment fonctionne un filtre Doctrine global pour isoler les données par tenant ? Quel est le risque principal ?

> **Réponse suggérée** : Un filtre Doctrine global ajoute automatiquement une clause WHERE à toutes les requêtes SQL. Exemple : `WHERE tenant_id = ?`. Le filtre est activé dans un event listener au début de chaque requête HTTP. Risque principal : si le filtre est désactivé ou mal configuré, une requête peut exposer les données de tous les tenants. Solution : tests rigoureux d'isolation, audit de sécurité, et éventuellement Row-Level Security PostgreSQL comme couche supplémentaire.

**Question 8** : Qu'est-ce qu'un Tenant Resolver et quelles sont les méthodes courantes pour identifier le tenant ?

> **Réponse suggérée** : Le Tenant Resolver est le composant qui identifie quel tenant fait la requête. Méthodes courantes :
> 1. **Sous-domaine** : `tenant1.monapp.com`, `tenant2.monapp.com`
> 2. **Header HTTP** : `X-Tenant-ID: tenant-123`
> 3. **JWT claim** : le token d'authentification contient l'ID du tenant
> 4. **Paramètre URL** : `/tenant-123/dashboard`
     > Le choix dépend de l'architecture et de l'expérience utilisateur souhaitée.

**Question 9** : Pourquoi est-il crucial de préfixer les clés de cache par le tenant ID en multi-tenant ?

> **Réponse suggérée** : Sans préfixe tenant dans les clés de cache, un tenant pourrait récupérer des données d'un autre tenant depuis le cache, causant une fuite de données. Exemple : si deux tenants demandent `/api/users/1`, sans préfixe, ils obtiendraient le même résultat du cache. Solution : préfixer chaque clé avec le tenant ID (`tenant_123_users_1`). Alternative : utiliser des instances Redis séparées par tenant, mais plus coûteux.

**Question 10** : Comment gérer le onboarding d'un nouveau tenant de manière automatisée ?

> **Réponse suggérée** : Processus automatisé :
> 1. Inscription (formulaire ou API)
> 2. Création de l'entité Tenant en base
> 3. Provisioning des ressources (schéma, sous-domaine, DNS)
> 4. Initialisation des données de départ (fixtures, admin par défaut)
> 5. Configuration des quotas selon le plan choisi
> 6. Envoi de l'email de bienvenue
> 7. Activation du tenant
     > Implémenter dans un service dédié avec gestion d'erreurs et rollback en cas d'échec. Peut être exécuté de manière asynchrone (queue) pour ne pas bloquer l'utilisateur.

**Question 11** : Qu'est-ce que le sharding de base de données et quand l'utiliser en multi-tenant ?

> **Réponse suggérée** : Le sharding consiste à répartir les tenants sur plusieurs bases de données physiques selon une clé (par exemple hash de l'ID tenant). Utiliser quand : une seule base ne peut plus gérer tous les tenants (performance, limite de connexions, taille). Complexité : nécessite un routeur qui détermine quelle base contacter, complique les requêtes cross-tenant et les migrations. Alternative : scaling vertical (plus gros serveur) jusqu'à la limite technique.

**Question 12** : Comment assurer la sécurité des données en multi-tenant ? Listez au moins 3 mesures.

> **Réponse suggérée** :
> 1. **Tests d'isolation rigoureux** : vérifier qu'un utilisateur ne peut pas accéder aux données d'un autre tenant
> 2. **Row-Level Security PostgreSQL** : politique de sécurité au niveau base de données (dernier rempart)
> 3. **Audit et logging** : tracer toutes les actions avec le tenant ID pour détecter les anomalies
> 4. **Filtres Doctrine globaux** : ajouter automatiquement WHERE tenant_id = ? à toutes les requêtes
> 5. **Code review** : vérifier que chaque nouvelle query respecte l'isolation
> 6. **Tests de pénétration** : simuler des attaques pour trouver les failles

### Questions sur l'Architecture

**Question 13** : Expliquez la différence entre Infrastructure as Code et configuration manuelle. Pourquoi l'IaC est-elle importante ?

> **Réponse suggérée** : Configuration manuelle : actions faites à la main (créer un serveur, installer des packages, etc.). Risques : erreurs humaines, non reproductible, perte de connaissance. Infrastructure as Code : décrire l'infrastructure dans des fichiers de code (Docker Compose, Terraform, Kubernetes). Avantages : reproductible, versionné dans Git, testable, automatisable. Important pour éviter le configuration drift et scaler efficacement.

**Question 14** : Dans un système multi-tenant avec colonne tenant_id, comment gérer les migrations de base de données ?

> **Réponse suggérée** : Avec colonne tenant_id, tous les tenants partagent le même schéma, donc les migrations sont simples : une seule migration s'applique à tous. Process :
> 1. Générer la migration avec `make:migration`
> 2. Tester en dev
> 3. Tester sur staging (avec données réelles anonymisées)
> 4. Déployer en production avec downtime minimal ou migration online
> 5. Monitorer après migration
     > Contrairement au schéma par tenant où il faut migrer chaque schéma séparément (plus complexe).

**Question 15** : Comment implémenter des quotas et limites par tenant dans une application SaaS ?

> **Réponse suggérée** :
> 1. Stocker les limites dans l'entité Tenant (ou table de plan) : `max_users`, `max_storage`, `max_api_calls`
> 2. Créer un service de tracking qui enregistre l'usage en temps réel ou périodiquement
> 3. Vérifier les quotas avant chaque action critique (upload, création utilisateur, API call)
> 4. Retourner une erreur 429 (Too Many Requests) ou 402 (Payment Required) si dépassé
> 5. Afficher l'usage dans le dashboard du tenant
> 6. Envoyer des alertes quand approche de la limite
> 7. Implémenter une logique de soft/hard limits (warning puis blocage)