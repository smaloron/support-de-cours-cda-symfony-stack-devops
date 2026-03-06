# CI/CD avec GitHub Actions

## Objectifs pédagogiques

À l'issue de ce module, vous serez capable de :

- Comprendre et expliquer les principes de l'intégration continue (CI) et du
  déploiement continu (CD)
- Concevoir et implémenter des pipelines CI/CD avec GitHub Actions
- Configurer des workflows automatisés pour les tests, le build et le
  déploiement
- Créer et gérer des images Docker dans un pipeline automatisé
- Déployer automatiquement des applications sur différents environnements
- Utiliser Jenkins comme alternative à GitHub Actions
- Monitorer et optimiser les performances de vos pipelines


## Introduction : Pourquoi la CI/CD est devenue indispensable

Imaginez que vous êtes chef pâtissier dans une grande boulangerie. Chaque
jour, vous devez préparer des centaines de gâteaux. Si vous deviez vérifier
manuellement chaque étape (pesage des ingrédients, température du four, temps
de cuisson, décoration), vous passeriez votre journée à contrôler plutôt qu'à
créer. C'est exactement le problème que résout la CI/CD dans le développement
logiciel.

**La CI/CD, c'est votre chaîne de production automatisée.** Elle teste votre
code, construit votre application, et la déploie automatiquement, comme une
ligne de production moderne qui garantit la qualité à chaque étape.

Dans le monde professionnel, livrer du code rapidement et en toute confiance
est devenu un avantage compétitif majeur. Les entreprises qui déploient
plusieurs fois par jour ne sont plus l'exception, mais la norme. La CI/CD est
la fondation qui rend cela possible.

### Contexte professionnel

Vous rejoignez une équipe de développement qui déploie actuellement
manuellement ses applications. Le processus prend plusieurs heures, est sujet
aux erreurs, et personne n'ose déployer le vendredi. Votre mission : mettre
en place un pipeline CI/CD qui permettra des déploiements automatisés, sûrs
et rapides.

## Notions abordées et correspondance REAC

Ce module couvre les compétences suivantes du référentiel CDA :

**Compétence 3 : Développer des composants d'accès aux données**

- Mise en place de tests automatisés pour valider l'accès aux données
- Gestion de la qualité du code avec des outils de linting et d'analyse

**Compétence 6 : Développer des composants métier côté serveur**

- Automatisation des tests des composants serveur
- Pipeline de déploiement pour les applications backend

**Compétence 11 : Préparer et exécuter les plans de tests d'une application**

- Intégration des tests dans le pipeline CI
- Automatisation de l'exécution des tests

**Compétences transverses**

- Automatisation des processus de développement
- Gestion de la qualité et de la sécurité du code
- Déploiement et mise en production
- Travail collaboratif avec Git et GitHub

---

## 4.1 Introduction à la CI/CD

### Comprendre les fondamentaux

Avant de plonger dans la technique, posons-nous une question simple :
**combien de fois avez-vous entendu "ça marchait sur ma machine" ?** C'est la
phrase qui fait sourire tous les développeurs, mais qui cache un problème
sérieux : le gap entre le développement et la production.

#### L'histoire de la CI/CD

Dans les années 2000, les équipes de développement travaillaient souvent en
silos. Les développeurs codaient pendant des semaines, puis "jetaient le code
par-dessus le mur" à l'équipe d'exploitation. Les déploiements étaient des
événements traumatisants qui se déroulaient la nuit, nécessitaient des
heures de préparation, et échouaient régulièrement.

Martin Fowler et d'autres pionniers ont alors popularisé le concept
d'intégration continue : **intégrez votre code fréquemment, testez-le
automatiquement, et détectez les problèmes tôt.** C'est né le mouvement CI/CD.

#### Les principes fondamentaux

**L'intégration continue (CI)** repose sur trois piliers :

1. **Commit fréquent** : les développeurs intègrent leur code plusieurs fois
   par jour
2. **Build automatique** : chaque commit déclenche une construction
   automatique
3. **Tests automatisés** : la construction inclut l'exécution de tests

**Le déploiement continu (CD)** ajoute deux dimensions :

1. **Continuous Delivery** : le code est toujours dans un état déployable
2. **Continuous Deployment** : chaque changement validé est automatiquement
   déployé en production

```plantuml
@startuml
!define RECTANGLE class

skinparam backgroundColor #FFFFFF
skinparam handwritten false
skinparam defaultFontName Arial

rectangle "Développeur" as dev #lightblue
rectangle "Repository Git" as git #lightgreen
rectangle "Pipeline CI/CD" as pipeline #lightyellow {
  rectangle "Tests" as tests
  rectangle "Build" as build
  rectangle "Deploy Dev" as deploy_dev
  rectangle "Deploy Staging" as deploy_staging
  rectangle "Deploy Production" as deploy_prod
}

dev --> git : Push Code
git --> tests : Déclenche
tests --> build : Si succès
build --> deploy_dev : Si succès
deploy_dev --> deploy_staging : Validation
deploy_staging --> deploy_prod : Approbation

note right of pipeline
  Chaque étape est automatique
  Les échecs stoppent le pipeline
  Feedback rapide aux développeurs
end note

@enduml
```

### Exemple concret : Le pipeline d'une startup

Prenons l'exemple d'une startup qui développe une application de gestion de
tâches. Sans CI/CD, voici leur processus :

**Avant CI/CD (processus manuel)** :

1. Le développeur finit sa fonctionnalité (2 jours)
2. Il fait une pull request (30 minutes pour la review)
3. Après merge, il lance les tests sur sa machine (15 minutes)
4. Il construit l'application manuellement (10 minutes)
5. Il se connecte au serveur de staging par SSH (5 minutes)
6. Il déploie et vérifie (20 minutes)
7. S'il y a un problème, retour à l'étape 1

**Temps total** : 2 jours + 1h20 de manipulation manuelle  
**Risque d'erreur** : Élevé  
**Fréquence de déploiement** : Une fois par semaine maximum

**Avec CI/CD (processus automatisé)** :

1. Le développeur finit sa fonctionnalité (2 jours)
2. Il fait une pull request
3. GitHub Actions lance automatiquement :
    - Linting du code (2 minutes)
    - Tests unitaires (3 minutes)
    - Tests E2E (5 minutes)
    - Build Docker (2 minutes)
    - Déploiement sur staging (3 minutes)
4. La review se fait avec la preview sur staging
5. Après merge sur main, déploiement automatique en production (5 minutes)

**Temps total** : 2 jours + 20 minutes automatisées  
**Risque d'erreur** : Très faible  
**Fréquence de déploiement** : Plusieurs fois par jour

> **Note**
>
> La CI/CD ne remplace pas les bonnes pratiques de développement. Elle les
> amplifie. Si vos tests sont mauvais, votre CI sera mauvaise. C'est comme
> avoir une voiture de sport : elle amplifie vos compétences de conduite,
> bonnes ou mauvaises.

### Théorie : Les concepts clés

#### 1. Le pipeline comme code

Un pipeline CI/CD moderne est défini dans des fichiers versionnés avec le
code (Infrastructure as Code). Cela signifie :

- **Traçabilité** : chaque changement du pipeline est tracé dans Git
- **Reproductibilité** : le pipeline peut être recréé à l'identique
- **Collaboration** : les développeurs peuvent proposer des améliorations
- **Portabilité** : le pipeline peut être migré facilement

#### 2. Les stages d'un pipeline

Un pipeline typique est composé de plusieurs étapes séquentielles :

```mermaid
flowchart TD
    subgraph source["Source"]
        source_steps["• Récupération du code<br/>• depuis le repository"]
    end
    
    subgraph build["Build"]
        build_steps["• Installation des dépendances<br/>• Compilation du code<br/>• Optimisation des assets"]
    end
    
    subgraph test["Test"]
        test_steps["• Tests unitaires<br/>• Tests d'intégration<br/>• Tests E2E<br/>• Analyse de code"]
    end
    
    subgraph package["Package"]
        package_steps["• Construction des artefacts<br/>• Images Docker<br/>• Archives"]
    end
    
    subgraph deploy["Deploy"]
        deploy_steps["• Déploiement sur l'environnement<br/>• Vérifications de santé<br/>• Tests de fumée"]
    end
    
    source --> build
    build --> test
    test --> package
    package --> deploy
    
    test_note["Si une étape échoue,<br/>le pipeline s'arrête"]
    test -.-> test_note
    
    style source fill:#E8F5E9,stroke:#4CAF50
    style build fill:#E8F5E9,stroke:#4CAF50
    style test fill:#E8F5E9,stroke:#4CAF50
    style package fill:#E8F5E9,stroke:#4CAF50
    style deploy fill:#E8F5E9,stroke:#4CAF50
    style test_note fill:#FFFDE7,stroke:#FBC02D
```

#### 3. Les artifacts

Les **artifacts** sont les produits générés par votre pipeline :

- Images Docker
- Fichiers compilés (JS bundle, binaires)
- Rapports de tests
- Documentation générée

Ils permettent de ne pas reconstruire les mêmes éléments plusieurs fois.

#### 4. Les environnements

Un projet professionnel typique comporte plusieurs environnements :

- **Development** : environnement local du développeur
- **Staging/Integration** : environnement qui reproduit la production
- **Production** : l'environnement accessible aux utilisateurs finaux
- **Preview** : environnements éphémères pour les pull requests

> **Warning**
>
> **Erreur courante** : Ne pas avoir un environnement de staging identique à
> la production. Les différences de configuration sont la première cause
> d'échecs de déploiement. Utilisez la même infrastructure, les mêmes
> versions de dépendances, et les mêmes variables d'environnement.

#### 5. GitHub Actions vs Jenkins

**GitHub Actions** est intégré à GitHub, cloud-native, avec un modèle basé
sur les workflows YAML. C'est idéal pour :

- Les projets hébergés sur GitHub
- Les équipes qui veulent une solution clé en main
- Les projets avec des besoins standards

**Jenkins** est auto-hébergé, extensible via plugins, avec un modèle basé sur
les Jenkinsfiles. C'est préférable pour :

- Les organisations avec des besoins de contrôle total
- Les workflows très personnalisés
- L'intégration avec des systèmes legacy

| Critère                | GitHub Actions                | Jenkins             |
|------------------------|-------------------------------|---------------------|
| Hébergement            | Cloud (managed)               | Auto-hébergé        |
| Configuration          | YAML                          | Groovy (DSL)        |
| Écosystème             | Actions Marketplace           | Plugins             |
| Courbe d'apprentissage | Faible                        | Moyenne             |
| Coût                   | Gratuit (limites) puis payant | Coût infrastructure |
| Maintenance            | Aucune                        | Importante          |

---

## 4.2 GitHub Actions : Fondamentaux

### Entrer dans l'univers des workflows

Vous souvenez-vous des recettes de cuisine ? Une recette, c'est une suite
d'instructions précises : "préchauffez le four à 180°C, mélangez la farine et
les œufs, enfournez 30 minutes". GitHub Actions fonctionne exactement pareil :
vous écrivez une "recette" (workflow) qui décrit comment construire et
déployer votre application.

**La magie de GitHub Actions**, c'est qu'elle s'exécute automatiquement
chaque fois que quelque chose se passe dans votre repository : un push, une
pull request, un nouveau tag, une issue créée...

### Anatomie d'un workflow GitHub Actions

Un workflow GitHub Actions est un fichier YAML placé dans
`.github/workflows/`. Décomposons les concepts clés :


```mermaid
flowchart TB
    subgraph workflow["Workflow"]
        direction TB
        
        subgraph triggers["Triggers (on)"]
            trigger_list["• push<br/>• pull_request<br/>• schedule<br/>• workflow_dispatch"]
        end
        
        subgraph jobs["Jobs"]
            direction LR
            
            subgraph job1["Job 1: Test"]
                test_info["runs-on: ubuntu-latest<br/>steps:<br/>  - Checkout code<br/>  - Install dependencies<br/>  - Run tests"]
            end
            
            subgraph job2["Job 2: Build"]
                build_info["runs-on: ubuntu-latest<br/>needs: [test]<br/>steps:<br/>  - Build Docker image<br/>  - Push to registry"]
            end
        end
        
        subgraph env["Environment"]
            env_info["Variables<br/>Secrets<br/>Contexts"]
        end
    end
    
    triggers --> jobs
    jobs --> env
    
    note1["Un workflow = un fichier YAML<br/>Déclenché par des événements<br/>Composé de jobs parallèles ou séquentiels"]
    
    style workflow fill:#FFF3E0,stroke:#F57C00
    style triggers fill:#FFECB3,stroke:#FFA000
    style jobs fill:#E8F5E9,stroke:#4CAF50
    style job1 fill:#C8E6C9,stroke:#66BB6A
    style job2 fill:#C8E6C9,stroke:#66BB6A
    style env fill:#FCE4EC,stroke:#EC407A
    style note1 fill:#FFFDE7,stroke:#FBC02D
```

### Exemple concret : Mon premier workflow

Créons ensemble un workflow simple pour une application React + Symfony :

```yaml
# .github/workflows/ci.yml

name: CI Pipeline

# Quand ce workflow s'exécute-t-il ?
on:
  # À chaque push sur main ou develop
  push:
    branches: [ main, develop ]
  # À chaque pull request vers main
  pull_request:
    branches: [ main ]

# Définition des jobs
jobs:
  # Job 1 : Linting et qualité du code
  lint:
    name: Vérification qualité du code
    runs-on: ubuntu-latest

    steps:
      # Étape 1 : Récupérer le code
      - name: Checkout du code
        uses: actions/checkout@v4

      # Étape 2 : Setup Node.js pour le frontend
      - name: Configuration Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: frontend/package-lock.json

      # Étape 3 : Installer les dépendances frontend
      - name: Installation dépendances frontend
        working-directory: ./frontend
        run: npm ci

      # Étape 4 : Linting JavaScript/React
      - name: ESLint
        working-directory: ./frontend
        run: npm run lint

      # Étape 5 : Setup PHP pour le backend
      - name: Configuration PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.3'
          extensions: mbstring, xml, ctype, iconv, intl, pdo_pgsql
          coverage: none

      # Étape 6 : Cache des dépendances Composer
      - name: Cache Composer
        uses: actions/cache@v3
        with:
          path: vendor
          key: ${{ runner.os }}-composer-${{ hashFiles('**/composer.lock') }}

      # Étape 7 : Installer les dépendances Symfony
      - name: Installation dépendances Symfony
        working-directory: ./backend
        run: composer install --prefer-dist --no-progress

      # Étape 8 : PHP CS Fixer
      - name: PHP CS Fixer
        working-directory: ./backend
        run: vendor/bin/php-cs-fixer fix --dry-run --diff

      # Étape 9 : PHPStan
      - name: PHPStan
        working-directory: ./backend
        run: vendor/bin/phpstan analyse src --level=5

  # Job 2 : Tests (s'exécute en parallèle de lint)
  test:
    name: Tests automatisés
    runs-on: ubuntu-latest

    # Services Docker disponibles pour ce job
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_USER: app
          POSTGRES_PASSWORD: secret
          POSTGRES_DB: app_test
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 5432:5432

    steps:
      - name: Checkout du code
        uses: actions/checkout@v4

      # Tests frontend
      - name: Configuration Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: frontend/package-lock.json

      - name: Installation dépendances frontend
        working-directory: ./frontend
        run: npm ci

      - name: Tests Jest
        working-directory: ./frontend
        run: npm test -- --coverage

      # Tests backend
      - name: Configuration PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.3'
          extensions: mbstring, xml, ctype, iconv, intl, pdo_pgsql
          coverage: xdebug

      - name: Installation dépendances Symfony
        working-directory: ./backend
        run: composer install --prefer-dist --no-progress

      - name: Préparation de la base de données
        working-directory: ./backend
        env:
          DATABASE_URL: "postgresql://app:secret@localhost:5432/app_test"
        run: |
          php bin/console doctrine:database:create --if-not-exists
          php bin/console doctrine:schema:create
          php bin/console doctrine:fixtures:load -n

      - name: Tests PHPUnit
        working-directory: ./backend
        env:
          DATABASE_URL: "postgresql://app:secret@localhost:5432/app_test"
        run: vendor/bin/phpunit --coverage-text
```

**Contexte de ce workflow** :

- **name** : nom affiché dans l'interface GitHub
- **on** : définit les événements déclencheurs
- **jobs** : définit les tâches à exécuter
- **runs-on** : spécifie le type de machine virtuelle (runner)
- **steps** : liste des étapes à exécuter dans le job
- **uses** : réutilise une action existante du marketplace
- **run** : exécute une commande shell
- **working-directory** : change le répertoire de travail
- **services** : lance des conteneurs Docker pour le job
- **env** : définit des variables d'environnement

> **Tip**
>
> **Optimisation du cache** : Les actions `actions/cache` et l'option
> `cache` dans `setup-node` permettent de réutiliser les dépendances entre
> les exécutions. Cela peut réduire le temps de build de 5 minutes à 30
> secondes !

### Théorie : Concepts avancés

#### 1. Les runners

Un **runner** est une machine qui exécute vos workflows. GitHub fournit des
runners hébergés (Ubuntu, Windows, macOS), mais vous pouvez aussi héberger
vos propres runners.

**Runners hébergés GitHub** :

- `ubuntu-latest` (Ubuntu 22.04)
- `windows-latest` (Windows Server 2022)
- `macos-latest` (macOS 13)

**Self-hosted runners** :

- Sur votre infrastructure
- Accès aux ressources internes
- Pas de limite de temps
- Vous gérez les mises à jour

#### 2. Les contexts

Les **contexts** donnent accès à des informations sur le workflow :

```yaml
steps:
  - name: Afficher des informations de contexte
    run: |
      echo "Repository: ${{ github.repository }}"
      echo "Branch: ${{ github.ref }}"
      echo "Commit SHA: ${{ github.sha }}"
      echo "Actor: ${{ github.actor }}"
      echo "Runner OS: ${{ runner.os }}"
```

Contexts disponibles :

- `github.*` : informations sur le repository et l'événement
- `env.*` : variables d'environnement
- `job.*` : informations sur le job en cours
- `steps.*` : outputs des étapes précédentes
- `runner.*` : informations sur le runner
- `secrets.*` : accès aux secrets
- `matrix.*` : variables de la matrice (voir ci-dessous)

#### 3. Les matrices

Les **matrices** permettent de tester plusieurs configurations en parallèle :

```yaml
jobs:
  test-matrix:
    name: Test PHP ${{ matrix.php }} - Node ${{ matrix.node }}
    runs-on: ubuntu-latest

    strategy:
      # Continue même si une config échoue
      fail-fast: false
      matrix:
        # Tester avec différentes versions
        php: [ '8.2', '8.3' ]
        node: [ '18', '20' ]
        # 2 x 2 = 4 jobs exécutés en parallèle

    steps:
      - uses: actions/checkout@v4

      - name: Setup PHP ${{ matrix.php }}
        uses: shivammathur/setup-php@v2
        with:
          php-version: ${{ matrix.php }}

      - name: Setup Node ${{ matrix.node }}
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node }}

      - name: Run tests
        run: |
          composer install
          npm install
          composer test
          npm test
```

#### 4. Les dépendances entre jobs

Par défaut, les jobs s'exécutent en parallèle. Utilisez `needs` pour créer
des dépendances :

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Building..."

  test:
    runs-on: ubuntu-latest
    # test attend que build soit terminé
    needs: build
    steps:
      - run: echo "Testing..."

  deploy:
    runs-on: ubuntu-latest
    # deploy attend que test ET build soient terminés
    needs: [ build, test ]
    steps:
      - run: echo "Deploying..."
```

```plantuml
@startuml
skinparam backgroundColor #FFFFFF

rectangle "build" as build #C8E6C9
rectangle "test" as test #FFF9C4
rectangle "deploy" as deploy #FFCCBC

build -down-> test
build -down-> deploy
test -down-> deploy

note right of build
  S'exécute en premier
end note

note right of test
  Attend la fin de build
end note

note right of deploy
  Attend la fin de build ET test
end note

@enduml
```

---

## 4.3 Pipeline CI pour les tests

### L'art de tester automatiquement

Imaginez un filet de sécurité sous un trapéziste. C'est exactement le rôle
des tests automatisés dans votre pipeline : **vous permettre de prendre des
risques en sachant que vous avez une protection**. Sans tests, chaque
déploiement est un saut dans le vide.

Une bonne pipeline de tests est comme un examen médical complet : on vérifie
la syntaxe (radiographie), la logique unitaire (analyses de sang),
l'intégration (échographie), et le comportement utilisateur (scanner).

### Exemple concret : Pipeline de tests complet

Créons un workflow dédié aux tests avec toutes les couches de vérification :

```yaml
# .github/workflows/tests.yml

name: Tests Suite

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

# Annule les exécutions précédentes sur la même branche
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  # Étape 1 : Analyse statique et linting
  code-quality:
    name: Qualité du code
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      # Frontend : ESLint + TypeScript check
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: frontend/package-lock.json

      - name: Install frontend dependencies
        working-directory: ./frontend
        run: npm ci

      - name: TypeScript check
        working-directory: ./frontend
        run: npx tsc --noEmit

      - name: ESLint
        working-directory: ./frontend
        run: npm run lint

      # Backend : PHPStan + PHP CS Fixer
      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.3'
          tools: composer:v2
          extensions: mbstring, xml, ctype, iconv, intl

      - name: Install backend dependencies
        working-directory: ./backend
        run: composer install --prefer-dist --no-progress

      - name: PHPStan Analysis
        working-directory: ./backend
        run: |
          vendor/bin/phpstan analyse src tests \
            --level=8 \
            --memory-limit=512M

      - name: PHP CS Fixer
        working-directory: ./backend
        run: |
          vendor/bin/php-cs-fixer fix \
            --dry-run \
            --diff \
            --verbose

  # Étape 2 : Tests unitaires
  unit-tests:
    name: Tests unitaires
    runs-on: ubuntu-latest
    needs: code-quality

    strategy:
      matrix:
        php: [ '8.2', '8.3' ]

    steps:
      - uses: actions/checkout@v4

      # Tests Jest (React)
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: frontend/package-lock.json

      - name: Install frontend dependencies
        working-directory: ./frontend
        run: npm ci

      - name: Run Jest tests
        working-directory: ./frontend
        run: |
          npm test -- \
            --coverage \
            --watchAll=false \
            --maxWorkers=2

      # Uploader la couverture pour le frontend
      - name: Upload frontend coverage
        uses: codecov/codecov-action@v3
        with:
          files: ./frontend/coverage/lcov.info
          flags: frontend
          name: frontend-${{ matrix.php }}

      # Tests PHPUnit (Symfony)
      - name: Setup PHP ${{ matrix.php }}
        uses: shivammathur/setup-php@v2
        with:
          php-version: ${{ matrix.php }}
          tools: composer:v2
          extensions: mbstring, xml, ctype, iconv, intl, pdo_pgsql
          coverage: xdebug

      - name: Install backend dependencies
        working-directory: ./backend
        run: composer install --prefer-dist --no-progress

      - name: Run PHPUnit tests
        working-directory: ./backend
        run: |
          vendor/bin/phpunit \
            --coverage-clover coverage.xml \
            --log-junit junit.xml

      - name: Upload backend coverage
        uses: codecov/codecov-action@v3
        with:
          files: ./backend/coverage.xml
          flags: backend
          name: backend-${{ matrix.php }}

  # Étape 3 : Tests d'intégration avec BDD
  integration-tests:
    name: Tests d'intégration (Behat)
    runs-on: ubuntu-latest
    needs: unit-tests

    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_USER: app
          POSTGRES_PASSWORD: secret
          POSTGRES_DB: app_test
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 5432:5432

      redis:
        image: redis:7-alpine
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 6379:6379

    steps:
      - uses: actions/checkout@v4

      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.3'
          tools: composer:v2
          extensions: mbstring, xml, ctype, iconv, intl, pdo_pgsql, redis

      - name: Install dependencies
        working-directory: ./backend
        run: composer install --prefer-dist --no-progress

      - name: Setup database
        working-directory: ./backend
        env:
          DATABASE_URL: "postgresql://app:secret@localhost:5432/app_test"
          REDIS_URL: "redis://localhost:6379"
        run: |
          php bin/console doctrine:database:create --if-not-exists
          php bin/console doctrine:schema:create
          php bin/console doctrine:fixtures:load -n

      - name: Run Behat tests
        working-directory: ./backend
        env:
          DATABASE_URL: "postgresql://app:secret@localhost:5432/app_test"
          REDIS_URL: "redis://localhost:6379"
        run: vendor/bin/behat --format=progress

  # Étape 4 : Tests E2E avec Cypress
  e2e-tests:
    name: Tests E2E (Cypress)
    runs-on: ubuntu-latest
    needs: integration-tests

    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_USER: app
          POSTGRES_PASSWORD: secret
          POSTGRES_DB: app_test
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 5432:5432

    steps:
      - uses: actions/checkout@v4

      # Setup backend
      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.3'
          tools: composer:v2
          extensions: mbstring, xml, ctype, iconv, intl, pdo_pgsql

      - name: Install backend dependencies
        working-directory: ./backend
        run: composer install --prefer-dist --no-progress

      - name: Setup database
        working-directory: ./backend
        env:
          DATABASE_URL: "postgresql://app:secret@localhost:5432/app_test"
          APP_ENV: test
        run: |
          php bin/console doctrine:database:create --if-not-exists
          php bin/console doctrine:schema:create
          php bin/console doctrine:fixtures:load -n

      - name: Start Symfony server
        working-directory: ./backend
        env:
          DATABASE_URL: "postgresql://app:secret@localhost:5432/app_test"
          APP_ENV: test
        run: |
          symfony server:start --daemon --port=8000 --no-tls

      # Setup frontend et Cypress
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: frontend/package-lock.json

      - name: Install frontend dependencies
        working-directory: ./frontend
        run: npm ci

      - name: Build frontend
        working-directory: ./frontend
        env:
          VITE_API_URL: http://localhost:8000
        run: npm run build

      - name: Start frontend server
        working-directory: ./frontend
        run: |
          npx serve -s dist -l 3000 &
          sleep 5

      # Exécuter Cypress
      - name: Run Cypress tests
        uses: cypress-io/github-action@v6
        with:
          working-directory: frontend
          browser: chrome
          spec: cypress/e2e/**/*.cy.{js,jsx,ts,tsx}
          config-file: cypress.config.ts
        env:
          CYPRESS_BASE_URL: http://localhost:3000
          CYPRESS_API_URL: http://localhost:8000

      # Uploader les artifacts en cas d'échec
      - name: Upload screenshots
        uses: actions/upload-artifact@v3
        if: failure()
        with:
          name: cypress-screenshots
          path: frontend/cypress/screenshots
          retention-days: 7

      - name: Upload videos
        uses: actions/upload-artifact@v3
        if: always()
        with:
          name: cypress-videos
          path: frontend/cypress/videos
          retention-days: 7

  # Étape finale : Résumé des tests
  test-summary:
    name: Résumé des tests
    runs-on: ubuntu-latest
    needs: [ code-quality, unit-tests, integration-tests, e2e-tests ]
    if: always()

    steps:
      - name: Check test results
        run: |
          echo "Code Quality: ${{ needs.code-quality.result }}"
          echo "Unit Tests: ${{ needs.unit-tests.result }}"
          echo "Integration Tests: ${{ needs.integration-tests.result }}"
          echo "E2E Tests: ${{ needs.e2e-tests.result }}"

          if [ "${{ needs.code-quality.result }}" != "success" ] || \
             [ "${{ needs.unit-tests.result }}" != "success" ] || \
             [ "${{ needs.integration-tests.result }}" != "success" ] || \
             [ "${{ needs.e2e-tests.result }}" != "success" ]; then
            echo "❌ Au moins un test a échoué"
            exit 1
          fi

          echo "✅ Tous les tests ont réussi !"
```

**Contexte de ce workflow** :

- **concurrency** : évite d'exécuter plusieurs fois le même workflow sur la
  même branche
- **needs** : crée une chaîne de dépendances entre les jobs
- **strategy.matrix** : teste sur plusieurs versions de PHP
- **services** : lance PostgreSQL et Redis pour les tests
- **if: always()** : exécute même si des jobs précédents ont échoué
- **uses: codecov/codecov-action** : envoie la couverture de code à Codecov
- **uses: actions/upload-artifact** : sauvegarde les screenshots et vidéos

> **Tip**
>
> **Optimisation du temps d'exécution** : Les jobs s'exécutent en parallèle
> sauf s'ils ont des dépendances `needs`. Dans cet exemple, `code-quality`
> s'exécute seul (2 min), puis `unit-tests` (3 min), puis
> `integration-tests` (4 min), puis `e2e-tests` (8 min). Total : 17 minutes.
> Sans parallélisation, ce serait 17 minutes séquentielles !

### Gestion du cache pour accélérer les builds

Le cache est crucial pour éviter de retélécharger les dépendances à chaque
exécution :

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      # Cache npm automatique
      - name: Setup Node.js with cache
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: frontend/package-lock.json

      # Cache Composer manuel (plus de contrôle)
      - name: Cache Composer dependencies
        uses: actions/cache@v3
        with:
          path: backend/vendor
          key: composer-${{ runner.os }}-${{ hashFiles('backend/composer.lock') }}
          restore-keys: |
            composer-${{ runner.os }}-
            composer-

      # Cache Cypress binaries
      - name: Cache Cypress binary
        uses: actions/cache@v3
        with:
          path: ~/.cache/Cypress
          key: cypress-${{ runner.os }}-${{ hashFiles('frontend/package-lock.json') }}
          restore-keys: |
            cypress-${{ runner.os }}-
```

**Fonctionnement du cache** :

- **key** : identifiant unique basé sur le hash du fichier de lock
- **restore-keys** : fallback si la clé exacte n'est pas trouvée
- **path** : répertoire à mettre en cache

### Théorie : Stratégies de test

#### 1. La pyramide des tests

```plantuml
@startuml
skinparam backgroundColor #FFFFFF

rectangle "Tests E2E\n(Lents, peu nombreux)\nScénarios utilisateur complets" as e2e #FFCCBC {
}

rectangle "Tests d'intégration\n(Moyennement rapides)\nIntégration composants/services" as integration #FFF9C4 {
}

rectangle "Tests unitaires\n(Rapides, nombreux)\nFonctions et classes isolées" as unit #C8E6C9 {
}

unit -up-> integration
integration -up-> e2e

note right of unit
  70% des tests
  < 1s par test
  Feedback immédiat
end note

note right of integration
  20% des tests
  < 10s par test
  Vérifie l'assemblage
end note

note right of e2e
  10% des tests
  < 60s par test
  Valide le parcours utilisateur
end note

@enduml
```

#### 2. Les métriques de qualité

**Couverture de code** :

- **Line coverage** : pourcentage de lignes exécutées
- **Branch coverage** : pourcentage de branches (if/else) testées
- **Function coverage** : pourcentage de fonctions testées

**Objectif réaliste** : 80% de couverture sur le code métier

> **Warning**
>
> **Attention** : 100% de couverture ne signifie pas 0 bug. La couverture
> mesure ce qui est *exécuté*, pas ce qui est *correctement testé*. Un test
> qui ne fait aucune assertion compte quand même dans la couverture !

#### 3. Les bonnes pratiques

**Tests FIRST** :

- **F**ast : rapides à exécuter
- **I**solated : indépendants les uns des autres
- **R**epeatable : résultats identiques à chaque exécution
- **S**elf-validating : pass ou fail, pas de vérification manuelle
- **T**imely : écrits en même temps que le code

**Test unitaire idéal** :

```php
// backend/tests/Unit/Service/PriceCalculatorTest.php

namespace App\Tests\Unit\Service;

use App\Service\PriceCalculator;
use PHPUnit\Framework\TestCase;

class PriceCalculatorTest extends TestCase
{
    private PriceCalculator $calculator;

    protected function setUp(): void
    {
        // Arrange : préparer le contexte
        $this->calculator = new PriceCalculator();
    }

    public function testCalculatePriceWithTax(): void
    {
        // Act : exécuter l'action
        $result = $this->calculator->calculateWithTax(
            basePrice: 100,
            taxRate: 0.20
        );

        // Assert : vérifier le résultat
        $this->assertSame(120.0, $result);
    }

    public function testCalculatePriceWithNegativeAmountThrowsException(): void
    {
        // Test du cas d'erreur
        $this->expectException(\InvalidArgumentException::class);
        $this->expectExceptionMessage('Price must be positive');

        $this->calculator->calculateWithTax(
            basePrice: -100,
            taxRate: 0.20
        );
    }

    /**
     * @dataProvider discountProvider
     */
    public function testCalculatePriceWithDiscount(
        float $basePrice,
        float $discount,
        float $expected
    ): void {
        $result = $this->calculator->calculateWithDiscount(
            $basePrice,
            $discount
        );

        $this->assertEqualsWithDelta($expected, $result, 0.01);
    }

    public static function discountProvider(): array
    {
        return [
            'no discount' => [100, 0, 100],
            '10% discount' => [100, 0.10, 90],
            '50% discount' => [100, 0.50, 50],
            'full discount' => [100, 1.00, 0],
        ];
    }
}
```

---

## 4.4 Build des images Docker dans le pipeline

### Containeriser votre application automatiquement

Vous vous souvenez de la métaphore de la recette de cuisine ? Construire une
image Docker, c'est comme préparer des plats à emporter : vous emballez tout
ce qui est nécessaire (code, dépendances, configuration) dans un conteneur
prêt à l'emploi, identique à chaque fois.

**Le build Docker dans une CI/CD**, c'est la garantie que votre application
fonctionnera exactement de la même manière partout : sur votre machine, sur
le serveur de staging, en production.

### Exemple concret : Build multi-stage optimisé

Créons un workflow qui construit nos images Docker pour Symfony et React :

```yaml
# .github/workflows/docker-build.yml

name: Docker Build & Push

on:
  push:
    branches: [ main, develop ]
    tags: [ 'v*' ]
  pull_request:
    branches: [ main ]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build-backend:
    name: Build Backend Docker Image
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      # Configuration de Docker Buildx pour le multi-platform
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      # Connexion au registry GitHub Container Registry
      - name: Login to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      # Extraction des métadonnées pour les tags
      - name: Extract Docker metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}/backend
          tags: |
            type=ref,event=branch
            type=ref,event=pr
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=sha,prefix={{branch}}-

      # Build et push de l'image
      - name: Build and push Docker image
        uses: docker/build-push-action@v5
        with:
          context: ./backend
          file: ./backend/Dockerfile
          push: ${{ github.event_name != 'pull_request' }}
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          platforms: linux/amd64,linux/arm64

  build-frontend:
    name: Build Frontend Docker Image
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract Docker metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}/frontend
          tags: |
            type=ref,event=branch
            type=ref,event=pr
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=sha,prefix={{branch}}-

      - name: Build and push Docker image
        uses: docker/build-push-action@v5
        with:
          context: ./frontend
          file: ./frontend/Dockerfile
          push: ${{ github.event_name != 'pull_request' }}
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          platforms: linux/amd64,linux/arm64
          build-args: |
            VITE_API_URL=${{ secrets.API_URL }}

  # Scan de sécurité avec Trivy
  security-scan:
    name: Security Scan
    runs-on: ubuntu-latest
    needs: [ build-backend, build-frontend ]
    if: github.event_name != 'pull_request'

    strategy:
      matrix:
        image: [ backend, frontend ]

    steps:
      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}/${{ matrix.image }}:${{ github.ref_name }}
          format: 'sarif'
          output: 'trivy-results.sarif'

      - name: Upload Trivy results to GitHub Security
        uses: github/codeql-action/upload-sarif@v2
        with:
          sarif_file: 'trivy-results.sarif'
```

**Contexte de ce workflow** :

- **docker/setup-buildx-action** : active Buildx pour les fonctionnalités
  avancées
- **docker/login-action** : authentification au registry
- **docker/metadata-action** : génère automatiquement les tags et labels
- **docker/build-push-action** : build et push optimisés
- **cache-from/cache-to** : utilise le cache GitHub Actions
- **platforms** : build multi-architecture (AMD64 + ARM64)
- **aquasecurity/trivy-action** : scan de sécurité des images

### Les Dockerfiles optimisés

**Backend Symfony** :

```docker
# backend/Dockerfile

# Étape 1 : Image de base PHP avec extensions
FROM php:8.3-fpm-alpine AS base

# Installation des extensions PHP nécessaires
RUN apk add --no-cache \
        postgresql-dev \
        icu-dev \
        libzip-dev \
        zip \
        git \
    && docker-php-ext-install \
        pdo_pgsql \
        intl \
        opcache \
        zip

# Configuration de l'opcache pour la production
RUN { \
        echo 'opcache.enable=1'; \
        echo 'opcache.memory_consumption=256'; \
        echo 'opcache.max_accelerated_files=20000'; \
        echo 'opcache.validate_timestamps=0'; \
        echo 'opcache.interned_strings_buffer=16'; \
    } > /usr/local/etc/php/conf.d/opcache.ini

# Installation de Composer
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

WORKDIR /app

# Étape 2 : Installation des dépendances
FROM base AS dependencies

# Copie des fichiers de dépendances
COPY composer.json composer.lock symfony.lock ./

# Installation en mode production (pas de dev)
RUN composer install \
        --no-dev \
        --optimize-autoloader \
        --no-scripts \
        --no-interaction \
        --prefer-dist

# Étape 3 : Image finale de production
FROM base AS production

# Copie des dépendances depuis l'étape précédente
COPY --from=dependencies /app/vendor ./vendor

# Copie du code source
COPY . .

# Optimisation Composer finale
RUN composer dump-autoload --optimize --classmap-authoritative

# Génération du cache Symfony
RUN php bin/console cache:warmup --env=prod

# Permissions
RUN chown -R www-data:www-data var/

# Utilisateur non-root pour la sécurité
USER www-data

# Healthcheck
HEALTHCHECK --interval=30s --timeout=3s --start-period=40s \
    CMD php-fpm-healthcheck || exit 1

EXPOSE 9000

CMD ["php-fpm"]
```

**Frontend React** :

```docker
# frontend/Dockerfile

# Étape 1 : Build de l'application
FROM node:20-alpine AS builder

WORKDIR /app

# Copie des fichiers de dépendances
COPY package*.json ./

# Installation des dépendances
RUN npm ci --prefer-offline --no-audit

# Copie du code source
COPY . .

# Build arguments pour la configuration
ARG VITE_API_URL
ENV VITE_API_URL=$VITE_API_URL

# Build de l'application
RUN npm run build

# Étape 2 : Image de production avec Nginx
FROM nginx:1.25-alpine AS production

# Copie de la configuration Nginx personnalisée
COPY nginx.conf /etc/nginx/nginx.conf
COPY default.conf /etc/nginx/conf.d/default.conf

# Copie des fichiers buildés depuis l'étape précédente
COPY --from=builder /app/dist /usr/share/nginx/html

# Utilisateur non-root
RUN chown -R nginx:nginx /usr/share/nginx/html && \
    chmod -R 755 /usr/share/nginx/html

# Healthcheck
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s \
    CMD wget --quiet --tries=1 --spider http://localhost/ || exit 1

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

**Configuration Nginx** :

```nginx
# frontend/default.conf

server {
    listen 80;
    server_name _;
    root /usr/share/nginx/html;
    index index.html;

    # Compression gzip
    gzip on;
    gzip_types text/plain text/css application/json 
               application/javascript text/xml application/xml 
               application/xml+rss text/javascript;
    gzip_vary on;
    gzip_min_length 1000;
    gzip_comp_level 6;

    # Cache pour les assets statiques
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Gestion du routing SPA
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Headers de sécurité
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
}
```

### Théorie : Optimisation des builds Docker

#### 1. Multi-stage builds

Les **multi-stage builds** permettent de :

- Réduire la taille de l'image finale (pas de dépendances de build)
- Séparer les étapes de build et de runtime
- Améliorer la sécurité (moins de surface d'attaque)

```Mermaid
flowchart TD
    subgraph builder["Stage 1: Builder"]
        builder_steps["• Install build tools<br/>• Install all dependencies<br/>• Compile/Build application"]
    end
    
    subgraph prod["Stage 2: Production"]
        prod_steps["• Copy only built artifacts<br/>• Copy only runtime dependencies<br/>• Minimal base image"]
    end
    
    builder -->|"COPY --from=builder"| prod
    
    builder_note["Image de build : 1.5 GB<br/>Contient tout l'outillage"]
    prod_note["Image finale : 200 MB<br/>Uniquement le nécessaire"]
    
    builder -.-> builder_note
    prod -.-> prod_note
    
    style builder fill:#C8E6C9,stroke:#4CAF50
    style prod fill:#81C784,stroke:#388E3C
    style builder_note fill:#FFFDE7,stroke:#FBC02D
    style prod_note fill:#FFFDE7,stroke:#FBC02D
```

#### 2. Layer caching

Docker utilise un système de cache par couche. L'ordre des instructions est
crucial :

```docker
# ❌ Mauvais : le cache est invalidé à chaque changement de code
FROM node:20-alpine
COPY . .
RUN npm install
RUN npm run build

# ✅ Bon : le cache npm est préservé si package.json n'a pas changé
FROM node:20-alpine
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build
```

#### 3. .dockerignore

Le fichier `.dockerignore` exclut les fichiers inutiles du contexte de build :

```
# backend/.dockerignore

# Git
.git/
.gitignore

# Tests et développement
tests/
.phpunit.result.cache
phpunit.xml

# Cache et logs
var/cache/*
var/log/*
!var/cache/.gitkeep
!var/log/.gitkeep

# Configuration locale
.env.local
.env.*.local

# IDE
.idea/
.vscode/

# Dépendances (seront installées dans l'image)
vendor/

# Documentation
README.md
docs/
```

#### 4. Tags et versioning sémantique

GitHub Actions peut générer automatiquement des tags intelligents :

```yaml
- name: Extract Docker metadata
  id: meta
  uses: docker/metadata-action@v5
  with:
    images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
    tags: |
      # Branch name
      type=ref,event=branch
      # PR number
      type=ref,event=pr
      # Version sémantique (v1.2.3)
      type=semver,pattern={{version}}
      # Major.Minor (v1.2)
      type=semver,pattern={{major}}.{{minor}}
      # SHA du commit
      type=sha,prefix={{branch}}-
      # Latest pour main
      type=raw,value=latest,enable={{is_default_branch}}
```

Résultat pour un tag `v1.2.3` :

- `v1.2.3`
- `v1.2`
- `main-abc1234`
- `latest`

> **Tip**
>
> **Convention de tags** : Utilisez le versioning sémantique (SemVer) pour
> vos releases : `v<major>.<minor>.<patch>`. Exemple : `v1.2.3` signifie
> version majeure 1, mineure 2, patch 3.

---

## 4.6 Déploiement automatisé avec Multipass

### Simuler une infrastructure réelle

Avant de déployer en production, il est essentiel de tester votre processus
de déploiement dans un environnement réaliste. **Multipass** vous permet de
créer rapidement des machines virtuelles Ubuntu légères qui simulent vos
serveurs de production.

Imaginez que vous êtes un chef d'orchestre qui répète avec son orchestre
avant le concert. Multipass est votre salle de répétition : un environnement
identique à la scène finale, mais sans le stress du public.

### Installation et configuration de Multipass

**Installation sur différentes plateformes** :

```bash
# macOS
brew install multipass

# Ubuntu/Debian
sudo snap install multipass

# Windows
# Télécharger depuis https://multipass.run/
```

### Exemple concret : Pipeline de déploiement complet

Créons un workflow qui déploie automatiquement notre application sur des
serveurs simulés avec Multipass :

```yaml
# .github/workflows/deploy.yml

name: Deploy to Servers

on:
  push:
    branches: [ main ]
  workflow_dispatch:
    inputs:
      environment:
        description: 'Environment to deploy'
        required: true
        type: choice
        options:
          - staging
          - production

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  deploy-staging:
    name: Deploy to Staging
    runs-on: self-hosted  # Runner avec Multipass installé
    if: github.ref == 'refs/heads/main' || github.event.inputs.environment == 'staging'
    environment:
      name: staging
      url: http://staging.example.com

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      # Création de l'environnement de staging avec Multipass
      - name: Setup Multipass staging server
        run: |
          # Créer la VM si elle n'existe pas
          if ! multipass info staging-server &>/dev/null; then
            echo "Creating staging server..."
            multipass launch \
              --name staging-server \
              --cpus 2 \
              --memory 4G \
              --disk 20G \
              22.04

            # Attendre que la VM soit prête
            multipass exec staging-server -- \
              cloud-init status --wait
          fi

          # Installer Docker dans la VM
          multipass exec staging-server -- bash << 'EOF'
            if ! command -v docker &> /dev/null; then
              # Mise à jour du système
              sudo apt-get update
              sudo apt-get install -y \
                ca-certificates \
                curl \
                gnupg \
                lsb-release

              # Installation de Docker
              curl -fsSL https://get.docker.com | sudo sh

              # Ajout de l'utilisateur au groupe docker
              sudo usermod -aG docker ubuntu

              # Installation de Docker Compose
              sudo curl -L \
                "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" \
                -o /usr/local/bin/docker-compose
              sudo chmod +x /usr/local/bin/docker-compose
            fi
          EOF

      # Transfert des fichiers de configuration
      - name: Transfer deployment files
        run: |
          # Créer le répertoire de déploiement
          multipass exec staging-server -- \
            mkdir -p /home/ubuntu/app

          # Transférer docker-compose.yml
          multipass transfer \
            docker-compose.staging.yml \
            staging-server:/home/ubuntu/app/docker-compose.yml

          # Transférer les variables d'environnement
          cat > .env.staging << EOF
          APP_ENV=staging
          DATABASE_URL=${{ secrets.STAGING_DATABASE_URL }}
          REDIS_URL=${{ secrets.STAGING_REDIS_URL }}
          APP_SECRET=${{ secrets.STAGING_APP_SECRET }}
          EOF

          multipass transfer \
            .env.staging \
            staging-server:/home/ubuntu/app/.env

      # Connexion au registry et pull des images
      - name: Pull Docker images
        run: |
          multipass exec staging-server -- bash << EOF
            # Connexion au GitHub Container Registry
            echo "${{ secrets.GITHUB_TOKEN }}" | \
              docker login ${{ env.REGISTRY }} \
                -u ${{ github.actor }} \
                --password-stdin

            # Pull des images
            docker pull ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}/backend:${{ github.sha }}
            docker pull ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}/frontend:${{ github.sha }}
          EOF

      # Déploiement avec Docker Compose
      - name: Deploy application
        run: |
          multipass exec staging-server -- bash << 'EOF'
            cd /home/ubuntu/app

            # Arrêt des conteneurs existants
            docker-compose down

            # Démarrage des nouveaux conteneurs
            docker-compose up -d

            # Attendre que les services soient prêts
            echo "Waiting for services to be healthy..."
            sleep 30

            # Exécution des migrations
            docker-compose exec -T backend \
              php bin/console doctrine:migrations:migrate --no-interaction

            # Warmup du cache
            docker-compose exec -T backend \
              php bin/console cache:warmup
          EOF

      # Tests de fumée (smoke tests)
      - name: Run smoke tests
        run: |
          STAGING_IP=$(multipass info staging-server --format json | \
            jq -r '.info["staging-server"].ipv4[0]')

          # Test du backend
          echo "Testing backend health..."
          curl -f http://${STAGING_IP}:8000/health || exit 1

          # Test du frontend
          echo "Testing frontend..."
          curl -f http://${STAGING_IP}:3000 || exit 1

          echo "✅ Smoke tests passed!"

      # Notification de succès
      - name: Notify deployment success
        if: success()
        run: |
          STAGING_IP=$(multipass info staging-server --format json | \
            jq -r '.info["staging-server"].ipv4[0]')

          echo "🚀 Deployment to staging successful!"
          echo "🌐 Frontend: http://${STAGING_IP}:3000"
          echo "🔧 Backend: http://${STAGING_IP}:8000"

  deploy-production:
    name: Deploy to Production
    runs-on: self-hosted
    needs: deploy-staging
    if: github.event.inputs.environment == 'production'
    environment:
      name: production
      url: https://example.com

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      # Setup de plusieurs serveurs pour la production
      - name: Setup production cluster
        run: |
          # Créer 3 serveurs pour simuler un cluster
          for i in 1 2 3; do
            SERVER_NAME="prod-server-$i"

            if ! multipass info $SERVER_NAME &>/dev/null; then
              echo "Creating $SERVER_NAME..."
              multipass launch \
                --name $SERVER_NAME \
                --cpus 2 \
                --memory 4G \
                --disk 30G \
                22.04

              multipass exec $SERVER_NAME -- \
                cloud-init status --wait

              # Installation de Docker
              multipass exec $SERVER_NAME -- \
                bash -c "curl -fsSL https://get.docker.com | sudo sh"
              multipass exec $SERVER_NAME -- \
                sudo usermod -aG docker ubuntu
            fi
          done

      # Déploiement sur tous les serveurs
      - name: Deploy to production cluster
        run: |
          for i in 1 2 3; do
            SERVER_NAME="prod-server-$i"
            echo "Deploying to $SERVER_NAME..."

            # Transfert des fichiers
            multipass transfer \
              docker-compose.prod.yml \
              $SERVER_NAME:/home/ubuntu/app/docker-compose.yml

            # Déploiement
            multipass exec $SERVER_NAME -- bash << 'EOF'
              cd /home/ubuntu/app
              docker-compose pull
              docker-compose up -d

              # Health check
              sleep 20
              curl -f http://localhost:8000/health || exit 1
            EOF

            echo "✅ $SERVER_NAME deployed successfully"
          done

      # Configuration du load balancer (HAProxy simulation)
      - name: Setup load balancer
        run: |
          # Créer le serveur load balancer s'il n'existe pas
          if ! multipass info lb-server &>/dev/null; then
            multipass launch \
              --name lb-server \
              --cpus 1 \
              --memory 2G \
              22.04

            # Installation de HAProxy
            multipass exec lb-server -- \
              sudo apt-get update && \
              sudo apt-get install -y haproxy
          fi

          # Configuration de HAProxy
          cat > haproxy.cfg << 'EOF'
  global
  log /dev/log local0
  log /dev/log local1 notice
  maxconn 4096
  daemon

  defaults
  log global
  mode http
  option httplog
  option dontlognull
  timeout connect 5000
  timeout client 50000
  timeout server 50000

  frontend http_front
  bind *:80
  default_backend servers

  backend servers
  balance roundrobin
  option httpchk GET /health
  EOF

  # Ajouter les serveurs backend
  for i in 1 2 3; do
  IP=$(multipass info prod-server-$i --format json | \
  jq -r ".info[\"prod-server-$i\"].ipv4[0]")
  echo "    server prod-$i $IP:8000 check" >> haproxy.cfg
  done

  # Transfert et activation de la configuration
  multipass transfer haproxy.cfg lb-server:/tmp/haproxy.cfg
  multipass exec lb-server -- \
  sudo mv /tmp/haproxy.cfg /etc/haproxy/haproxy.cfg
  multipass exec lb-server -- \
  sudo systemctl restart haproxy

# Tests de charge
- name: Run load tests
  run: |
    LB_IP=$(multipass info lb-server --format json | \
      jq -r '.info["lb-server"].ipv4[0]')

    echo "Running load tests against http://${LB_IP}..."

    # Installation de hey (load testing tool)
    if ! command -v hey &> /dev/null; then
      go install github.com/rakyll/hey@latest
    fi

    # Test de charge : 1000 requêtes, 50 concurrentes
    hey -n 1000 -c 50 http://${LB_IP}/api/health

# Notification finale
- name: Notify production deployment
  if: success()
  run: |
    LB_IP=$(multipass info lb-server --format json | \
      jq -r '.info["lb-server"].ipv4[0]')

    echo "🎉 Production deployment successful!"
    echo "🌐 Load Balancer: http://${LB_IP}"
    echo "📊 3 backend servers running"
```

**Contexte de ce workflow** :

- **self-hosted runner** : nécessite un runner configuré avec Multipass
- **multipass launch** : crée une VM Ubuntu
- **multipass exec** : exécute des commandes dans la VM
- **multipass transfer** : transfère des fichiers vers la VM
- **environment** : utilise les environnements GitHub pour les approbations
- **workflow_dispatch** : permet le déclenchement manuel avec choix

### Scripts de déploiement réutilisables

Créons des scripts pour simplifier les déploiements :

```bash
#!/bin/bash
# scripts/deploy-to-multipass.sh

set -e  # Arrêt en cas d'erreur
set -o pipefail

# Configuration
SERVER_NAME=${1:-"staging-server"}
ENVIRONMENT=${2:-"staging"}
IMAGE_TAG=${3:-"latest"}

echo "🚀 Deploying to $SERVER_NAME (environment: $ENVIRONMENT)"

# Fonction pour vérifier si un service est prêt
wait_for_service() {
    local url=$1
    local max_attempts=30
    local attempt=1
    
    echo "⏳ Waiting for service at $url..."
    
    while [ $attempt -le $max_attempts ]; do
        if curl -f -s "$url" > /dev/null; then
            echo "✅ Service is ready!"
            return 0
        fi
        
        echo "Attempt $attempt/$max_attempts failed, retrying..."
        sleep 2
        attempt=$((attempt + 1))
    done
    
    echo "❌ Service failed to start"
    return 1
}

# Vérifier que la VM existe
if ! multipass info "$SERVER_NAME" &>/dev/null; then
    echo "❌ Server $SERVER_NAME does not exist"
    echo "Creating server..."
    
    multipass launch \
        --name "$SERVER_NAME" \
        --cpus 2 \
        --memory 4G \
        --disk 20G \
        22.04
    
    multipass exec "$SERVER_NAME" -- cloud-init status --wait
fi

# Obtenir l'IP du serveur
SERVER_IP=$(multipass info "$SERVER_NAME" --format json | \
    jq -r ".info[\"$SERVER_NAME\"].ipv4[0]")

echo "📍 Server IP: $SERVER_IP"

# Transférer les fichiers de déploiement
echo "📦 Transferring files..."
multipass exec "$SERVER_NAME" -- mkdir -p /home/ubuntu/app

multipass transfer \
    "docker-compose.$ENVIRONMENT.yml" \
    "$SERVER_NAME:/home/ubuntu/app/docker-compose.yml"

multipass transfer \
    ".env.$ENVIRONMENT" \
    "$SERVER_NAME:/home/ubuntu/app/.env"

# Déployer l'application
echo "🔄 Deploying application..."
multipass exec "$SERVER_NAME" -- bash << EOF
    cd /home/ubuntu/app
    
    # Pull des nouvelles images
    docker-compose pull
    
    # Arrêt et redémarrage
    docker-compose down
    docker-compose up -d
    
    # Attendre que les services démarrent
    sleep 10
    
    # Exécuter les migrations
    docker-compose exec -T backend \
        php bin/console doctrine:migrations:migrate --no-interaction
    
    # Warmup du cache
    docker-compose exec -T backend \
        php bin/console cache:warmup --env=prod
EOF

# Tests de santé
echo "🏥 Running health checks..."
wait_for_service "http://$SERVER_IP:8000/health"
wait_for_service "http://$SERVER_IP:3000"

echo "✅ Deployment completed successfully!"
echo "🌐 Frontend: http://$SERVER_IP:3000"
echo "🔧 Backend: http://$SERVER_IP:8000"
```

**Utilisation du script** :

```bash
# Déploiement en staging
./scripts/deploy-to-multipass.sh staging-server staging v1.2.3

# Déploiement en production
./scripts/deploy-to-multipass.sh prod-server production v1.2.3
```

### Docker Compose pour différents environnements

**Staging** :

```yaml
# docker-compose.staging.yml

version: '3.8'

services:
  backend:
    image: ${REGISTRY}/${IMAGE_NAME}/backend:${IMAGE_TAG:-latest}
    environment:
      APP_ENV: staging
      DATABASE_URL: ${DATABASE_URL}
      REDIS_URL: ${REDIS_URL}
      APP_SECRET: ${APP_SECRET}
    ports:
      - "8000:9000"
    depends_on:
      - postgres
      - redis
    healthcheck:
      test: [ "CMD", "php-fpm-healthcheck" ]
      interval: 30s
      timeout: 3s
      retries: 3
      start_period: 40s
    restart: unless-stopped

  frontend:
    image: ${REGISTRY}/${IMAGE_NAME}/frontend:${IMAGE_TAG:-latest}
    ports:
      - "3000:80"
    depends_on:
      - backend
    healthcheck:
      test: [ "CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost/" ]
      interval: 30s
      timeout: 3s
      retries: 3
    restart: unless-stopped

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: ${POSTGRES_DB:-app}
      POSTGRES_USER: ${POSTGRES_USER:-app}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: [ "CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-app}" ]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    command: redis-server --maxmemory 256mb --maxmemory-policy allkeys-lru
    healthcheck:
      test: [ "CMD", "redis-cli", "ping" ]
      interval: 10s
      timeout: 3s
      retries: 5
    restart: unless-stopped

volumes:
  postgres_data:
```

### Théorie : Stratégies de déploiement

#### 1. Blue-Green Deployment

Le **déploiement bleu-vert** minimise le downtime en maintenant deux
environnements identiques :

```plantuml
@startuml
skinparam backgroundColor #FFFFFF

rectangle "Load Balancer" as lb #FFE082

rectangle "Environment BLUE\n(Version 1.0)" as blue #81D4FA {
  rectangle "App v1.0" as app1
  rectangle "DB v1.0" as db1
}

rectangle "Environment GREEN\n(Version 2.0)" as green #A5D6A7 {
  rectangle "App v2.0" as app2
  rectangle "DB v2.0" as db2
}

lb --> blue : 100% traffic

note right of lb
  Étape 1: Tout le trafic
  vers BLUE (v1.0)
end note

@enduml
```

Puis, après validation :

```plantuml
@startuml
skinparam backgroundColor #FFFFFF

rectangle "Load Balancer" as lb #FFE082

rectangle "Environment BLUE\n(Standby)" as blue #ECEFF1 {
  rectangle "App v1.0" as app1
  rectangle "DB v1.0" as db1
}

rectangle "Environment GREEN\n(Active)" as green #A5D6A7 {
  rectangle "App v2.0" as app2
  rectangle "DB v2.0" as db2
}

lb --> green : 100% traffic

note right of lb
  Étape 2: Bascule vers GREEN
  BLUE reste en standby
  Rollback instantané possible
end note

@enduml
```

**Avantages** :

- Zero downtime
- Rollback instantané
- Tests en conditions réelles

**Inconvénients** :

- Coût doublé (2 environnements complets)
- Complexité de la gestion des bases de données

#### 2. Canary Deployment

Le **déploiement canari** expose progressivement la nouvelle version :

```plantuml
@startuml
skinparam backgroundColor #FFFFFF

rectangle "Load Balancer" as lb #FFE082

rectangle "Version 1.0\n(95% traffic)" as v1 #81D4FA {
  rectangle "Instances" as inst1
}

rectangle "Version 2.0\n(5% traffic - Canary)" as v2 #FFF176 {
  rectangle "Instances" as inst2
}

lb --> v1 : 95%
lb --> v2 : 5%

note right of v2
  Phase 1: Exposition à 5% des users
  Monitoring intensif
  Si OK → augmenter progressivement
  Si KO → rollback immédiat
end note

@enduml
```

**Avantages** :

- Risque limité (peu d'utilisateurs impactés)
- Validation progressive
- Feedback rapide

#### 3. Rolling Deployment

Le **déploiement roulant** met à jour les instances une par une :

```bash
# Script de rolling deployment avec Multipass
#!/bin/bash

SERVERS=("prod-1" "prod-2" "prod-3")
NEW_VERSION="v2.0.0"

for SERVER in "${SERVERS[@]}"; do
    echo "Updating $SERVER to $NEW_VERSION..."
    
    # 1. Retirer le serveur du load balancer
    remove_from_lb "$SERVER"
    
    # 2. Déployer la nouvelle version
    multipass exec "$SERVER" -- bash << EOF
        docker-compose pull
        docker-compose up -d
EOF
    
    # 3. Health check
    wait_for_healthy "$SERVER"
    
    # 4. Remettre en service
    add_to_lb "$SERVER"
    
    echo "$SERVER updated successfully"
    sleep 30  # Attendre avant le prochain serveur
done
```

> **Warning**
>
> **Attention aux migrations de base de données** : Dans un déploiement
> progressif (canary ou rolling), assurez-vous que vos migrations sont
> **backward compatible**. L'ancienne version du code doit pouvoir
> fonctionner avec le nouveau schéma de base de données.

---

## 4.7 GitHub Actions avancé

### Secrets et variables d'environnement

Les **secrets** stockent des données sensibles chiffrées (tokens, mots de
passe). Les **variables** stockent des configurations non sensibles.

**Configuration dans GitHub** :
Settings → Secrets and variables → Actions

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy using secrets
        env:
          # Secret (chiffré)
          DATABASE_PASSWORD: ${{ secrets.DB_PASSWORD }}
          # Variable (non chiffrée)
          DATABASE_HOST: ${{ vars.DB_HOST }}
        run: |
          echo "Deploying to $DATABASE_HOST"
          # Le password n'est jamais affiché dans les logs
```

### Actions personnalisées (composite)

Créez vos propres actions réutilisables :

```yaml
# .github/actions/setup-app/action.yml

name: 'Setup Application'
description: 'Configure PHP, Node, and install dependencies'

inputs:
  php-version:
    description: 'PHP version to use'
    required: false
    default: '8.3'
  node-version:
    description: 'Node version to use'
    required: false
    default: '20'

runs:
  using: 'composite'
  steps:
    - name: Setup PHP
      uses: shivammathur/setup-php@v2
      with:
        php-version: ${{ inputs.php-version }}
        extensions: mbstring, xml, ctype, iconv, intl, pdo_pgsql
        tools: composer:v2

    - name: Setup Node
      uses: actions/setup-node@v4
      with:
        node-version: ${{ inputs.node-version }}
        cache: 'npm'

    - name: Install Composer dependencies
      shell: bash
      run: composer install --prefer-dist --no-progress
      working-directory: ./backend

    - name: Install npm dependencies
      shell: bash
      run: npm ci
      working-directory: ./frontend
```

**Utilisation** :

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      # Utilisation de l'action personnalisée
      - name: Setup
        uses: ./.github/actions/setup-app
        with:
          php-version: '8.3'
          node-version: '20'
```

### Artifacts et caching avancé

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Build application
        run: npm run build

      # Sauvegarder l'artifact
      - name: Upload build artifact
        uses: actions/upload-artifact@v3
        with:
          name: build-${{ github.sha }}
          path: dist/
          retention-days: 30

  test:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      # Récupérer l'artifact
      - name: Download build artifact
        uses: actions/download-artifact@v3
        with:
          name: build-${{ github.sha }}
          path: dist/

      - name: Run tests
        run: npm test
```

### Conditional execution

Exécutez des étapes conditionnellement :

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      # Exécute seulement sur main
      - name: Deploy to production
        if: github.ref == 'refs/heads/main'
        run: ./deploy-prod.sh

      # Exécute seulement sur les tags
      - name: Create release
        if: startsWith(github.ref, 'refs/tags/v')
        run: ./create-release.sh

      # Exécute seulement en cas de succès
      - name: Notify success
        if: success()
        run: ./notify-slack.sh "✅ Build succeeded"

      # Exécute seulement en cas d'échec
      - name: Notify failure
        if: failure()
        run: ./notify-slack.sh "❌ Build failed"

      # Exécute toujours (même en cas d'échec)
      - name: Cleanup
        if: always()
        run: ./cleanup.sh
```

### Reusable workflows

Créez des workflows réutilisables entre repositories :

```yaml
# .github/workflows/reusable-test.yml

name: Reusable Test Workflow

on:
  workflow_call:
    inputs:
      php-version:
        required: true
        type: string
      node-version:
        required: true
        type: string
    secrets:
      database-url:
        required: true

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup PHP ${{ inputs.php-version }}
        uses: shivammathur/setup-php@v2
        with:
          php-version: ${{ inputs.php-version }}

      - name: Run tests
        env:
          DATABASE_URL: ${{ secrets.database-url }}
        run: |
          composer install
          ./vendor/bin/phpunit
```

**Appel du workflow réutilisable** :

```yaml
# .github/workflows/ci.yml

name: CI

on: [ push ]

jobs:
  test-php-82:
    uses: ./.github/workflows/reusable-test.yml
    with:
      php-version: '8.2'
      node-version: '20'
    secrets:
      database-url: ${{ secrets.DATABASE_URL }}

  test-php-83:
    uses: ./.github/workflows/reusable-test.yml
    with:
      php-version: '8.3'
      node-version: '20'
    secrets:
      database-url: ${{ secrets.DATABASE_URL }}
```

---

## 4.8 Jenkins : Alternative et comparaison

### Quand choisir Jenkins ?

Jenkins est particulièrement adapté si :

- Vous avez besoin d'un contrôle total sur l'infrastructure
- Vous avez des workflows très spécifiques ou legacy
- Vous ne pouvez pas utiliser des services cloud
- Vous avez une équipe DevOps dédiée

### Installation de Jenkins avec Docker

```bash
# Créer un réseau Docker
docker network create jenkins

# Lancer Jenkins
docker run -d \
  --name jenkins \
  --restart=unless-stopped \
  --network jenkins \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  jenkins/jenkins:lts
```

### Exemple de Jenkinsfile

```groovy
// Jenkinsfile

pipeline {
    agent any

    environment {
        REGISTRY = 'ghcr.io'
        IMAGE_NAME = "${env.GIT_URL.tokenize('/').last().tokenize('.')[0]}"
        DATABASE_URL = credentials('database-url')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Backend') {
            agent {
                docker {
                    image 'composer:2'
                    args '-v $HOME/.composer:/tmp/composer'
                }
            }
            steps {
                dir('backend') {
                    sh 'composer install --no-dev --optimize-autoloader'
                }
            }
        }

        stage('Build Frontend') {
            agent {
                docker {
                    image 'node:20'
                    args '-v $HOME/.npm:/root/.npm'
                }
            }
            steps {
                dir('frontend') {
                    sh 'npm ci'
                    sh 'npm run build'
                }
            }
        }

        stage('Test') {
            parallel {
                stage('Backend Tests') {
                    agent {
                        docker 'php:8.3-cli'
                    }
                    steps {
                        dir('backend') {
                            sh 'vendor/bin/phpunit'
                        }
                    }
                }

                stage('Frontend Tests') {
                    agent {
                        docker 'node:20'
                    }
                    steps {
                        dir('frontend') {
                            sh 'npm test -- --watchAll=false'
                        }
                    }
                }
            }
        }

        stage('Build Docker Images') {
            steps {
                script {
                    def backendImage = docker.build(
                            "${REGISTRY}/${IMAGE_NAME}/backend:${env.BUILD_NUMBER}",
                            "./backend"
                    )
                    def frontendImage = docker.build(
                            "${REGISTRY}/${IMAGE_NAME}/frontend:${env.BUILD_NUMBER}",
                            "./frontend"
                    )
                }
            }
        }

        stage('Push to Registry') {
            when {
                branch 'main'
            }
            steps {
                script {
                    docker.withRegistry("https://${REGISTRY}", 'github-token') {
                        sh """
                            docker push ${REGISTRY}/${IMAGE_NAME}/backend:${env.BUILD_NUMBER}
                            docker push ${REGISTRY}/${IMAGE_NAME}/frontend:${env.BUILD_NUMBER}
                        """
                    }
                }
            }
        }

        stage('Deploy to Staging') {
            when {
                branch 'main'
            }
            steps {
                sh './scripts/deploy-staging.sh'
            }
        }

        stage('Deploy to Production') {
            when {
                branch 'main'
            }
            input {
                message "Deploy to production?"
                ok "Deploy"
            }
            steps {
                sh './scripts/deploy-production.sh'
            }
        }
    }

    post {
        success {
            slackSend(
                    color: 'good',
                    message: "✅ Build ${env.BUILD_NUMBER} succeeded"
            )
        }
        failure {
            slackSend(
                    color: 'danger',
                    message: "❌ Build ${env.BUILD_NUMBER} failed"
            )
        }
        always {
            cleanWs()
        }
    }
}
```

### Comparaison GitHub Actions vs Jenkins

| Aspect                   | GitHub Actions               | Jenkins                |
|--------------------------|------------------------------|------------------------|
| **Configuration**        | YAML déclaratif              | Groovy (DSL)           |
| **Hébergement**          | Cloud (GitHub)               | Auto-hébergé           |
| **Maintenance**          | Aucune                       | Infrastructure à gérer |
| **Intégration Git**      | Native GitHub                | Via plugins            |
| **Écosystème**           | Actions Marketplace          | ~2000 plugins          |
| **Agents**               | Runners hébergés/self-hosted | Agents Docker/VM       |
| **Pricing**              | 2000 min/mois gratuit        | Coût infrastructure    |
| **Courbe apprentissage** | Faible                       | Moyenne-Élevée         |
| **Flexibilité**          | Bonne                        | Excellente             |
| **Communauté**           | Croissante                   | Très large             |

---

## 4.9 Monitoring du pipeline

### Métriques à surveiller

**Métriques de performance** :

- Temps d'exécution par job et par stage
- Temps de build moyen
- Taux de succès des builds
- Temps de déploiement

**Métriques de qualité** :

- Couverture de code
- Nombre de tests
- Détection de vulnérabilités
- Dette technique (SonarQube)

### Notifications et alertes

**Slack** :

```yaml
- name: Notify Slack on failure
  if: failure()
  uses: slackapi/slack-github-action@v1
  with:
    payload: |
      {
        "text": "❌ Build failed!",
        "blocks": [
          {
            "type": "section",
            "text": {
              "type": "mrkdwn",
              "text": "*Build Failed* :x:\n\n*Repository:* ${{ github.repository }}\n*Branch:* ${{ github.ref_name }}\n*Commit:* ${{ github.sha }}\n*Author:* ${{ github.actor }}\n\n<${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}|View Workflow>"
            }
          }
        ]
      }
  env:
    SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK }}
```

### Dashboard de monitoring

Créez un dashboard pour visualiser vos pipelines :

```typescriptjsx
// dashboard/src/components/PipelineStatus.tsx

import React, { useEffect, useState } from 'react';

interface PipelineRun {
    id: string;
    status: 'success' | 'failure' | 'in_progress';
    branch: string;
    duration: number;
    timestamp: Date;
}

export const PipelineStatus: React.FC = () => {
    const [runs, setRuns] = useState<PipelineRun[]>([]);
    const [loading, setLoading] = useState<boolean>(true);
    const [error, setError] = useState<string | null>(null);

    useEffect(() => {
        // Fetch des derniers runs depuis l'API GitHub
        const fetchRuns = async () => {
            try {
                setLoading(true);
                setError(null);

                const response = await fetch(
                    'https://api.github.com/repos/owner/repo/actions/runs',
                    {
                        headers: {
                            // Utiliser une variable d'environnement appropriée
                            // Pour Vite : import.meta.env.VITE_GITHUB_TOKEN
                            // Pour Create React App : process.env.REACT_APP_GITHUB_TOKEN
                            Authorization: `Bearer ${import.meta.env.VITE_GITHUB_TOKEN}`,
                            Accept: 'application/vnd.github+json',
                        },
                    }
                );

                if (!response.ok) {
                    throw new Error(
                        `Erreur API GitHub: ${response.status} ${response.statusText}`
                    );
                }

                const data = await response.json();

                // Transformation des données de l'API vers notre format
                const formattedRuns: PipelineRun[] = data.workflow_runs
                    .slice(0, 10)
                    .map((run: any) => ({
                        id: run.id.toString(),
                        status:
                            run.status === 'completed'
                                ? run.conclusion === 'success'
                                    ? 'success'
                                    : 'failure'
                                : 'in_progress',
                        branch: run.head_branch,
                        duration: Math.round(
                            (new Date(run.updated_at).getTime() -
                                new Date(run.created_at).getTime()) /
                            1000
                        ),
                        timestamp: new Date(run.created_at),
                    }));

                setRuns(formattedRuns);
            } catch (err) {
                setError(
                    err instanceof Error
                        ? err.message
                        : 'Erreur lors de la récupération des pipelines'
                );
                console.error('Erreur fetch pipelines:', err);
            } finally {
                setLoading(false);
            }
        };

        fetchRuns();
        // Refresh toutes les 30 secondes
        const interval = setInterval(fetchRuns, 30000);

        return () => clearInterval(interval);
    }, []);

    // Affichage du chargement
    if (loading && runs.length === 0) {
        return (
            <div className="pipeline-status">
                <h2>Recent Pipeline Runs</h2>
        <p className="loading">Chargement des pipelines...</p>
        </div>
    );
    }

    // Affichage de l'erreur
    if (error) {
        return (
            <div className="pipeline-status">
                <h2>Recent Pipeline Runs</h2>
        <p className="error">{error}</p>
        </div>
    );
    }

    // Affichage des résultats
    return (
        <div className="pipeline-status">
            <h2>Recent Pipeline Runs</h2>
    {runs.length === 0 ? (
        <p>Aucun pipeline trouvé</p>
    ) : (
        <ul>
            {runs.map((run) => (
                    <li key={run.id} className={`status-${run.status}`}>
        <span className="branch">{run.branch}</span>
            <span className="status">
        {run.status === 'success'}
        {run.status === 'failure'}
        {run.status === 'in_progress'}
        {' '}
        {run.status}
        </span>
        <span className="duration">{run.duration}s</span>
    <span className="timestamp">
        {run.timestamp.toLocaleString('fr-FR', {
                day: '2-digit',
                month: '2-digit',
                hour: '2-digit',
                minute: '2-digit',
            })}
        </span>
        </li>
    ))}
        </ul>
    )}
    </div>
);
};
```
Ajouter le token Github dans les fichier `.env`

```
VITE_GITHUB_TOKEN=ghp_votre_token_ici
```


---

## Conclusion

### Ce que nous avons appris

Dans ce module, vous avez découvert l'univers de la CI/CD et acquis les
compétences pour :

✅ **Comprendre les fondamentaux** de l'intégration et du déploiement continus
✅ **Concevoir des pipelines** avec GitHub Actions et Jenkins
✅ **Automatiser les tests** à tous les niveaux (unitaires, intégration, E2E)
✅ **Construire et optimiser** des images Docker
✅ **Déployer automatiquement** sur différents environnements
✅ **Simuler une infrastructure** réelle avec Multipass
✅ **Monitorer et optimiser** vos pipelines

### L'impact professionnel

La maîtrise de la CI/CD transforme votre façon de travailler :

- **Confiance** : déployez sans stress, plusieurs fois par jour
- **Qualité** : détectez les bugs avant qu'ils atteignent la production
- **Rapidité** : réduisez le temps de mise en production de jours à minutes
- **Collaboration** : facilitez le travail d'équipe avec des processus
  automatisés

<!--
### Pour aller plus loin

**Pratiques avancées à explorer** :

- **GitOps** : gestion de l'infrastructure par Git (ArgoCD, Flux)
- **Feature flags** : déploiement progressif de fonctionnalités
- **Infrastructure as Code** : Terraform, Pulumi
- **Service mesh** : Istio, Linkerd pour la gestion du trafic
- **Observability** : OpenTelemetry pour la traçabilité distribuée
-->

**Ressources recommandées** :

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Jenkins User Documentation](https://www.jenkins.io/doc/)
- [The Phoenix Project](https://itrevolution.com/product/the-phoenix-project/)
  (livre sur DevOps)
- [Continuous Delivery](https://continuousdelivery.com/) par Jez Humble
- [GitLab CI/CD Documentation](https://docs.gitlab.com/ee/ci/)

**Certifications pertinentes** :

- GitHub Actions Certification
- Jenkins Certified Engineer
- Docker Certified Associate
- Kubernetes Application Developer (CKAD)

> **Tip**
>
> **Le meilleur conseil** : commencez petit, automatisez progressivement. Ne
> cherchez pas la perfection dès le début. Un pipeline simple qui fonctionne
> vaut mieux qu'un pipeline complexe qui ne fonctionne pas. Itérez et
> améliorez continuellement.

---

## Questions techniques pour l'examen CDA

### 1. Concepts fondamentaux

**Q1 : Quelle est la différence entre Continuous Integration, Continuous
Delivery et Continuous Deployment ?**

**Réponse** :

- **Continuous Integration (CI)** : fusion fréquente du code dans une branche
  partagée, avec build et tests automatiques. L'objectif est de détecter les
  conflits et bugs rapidement.
- **Continuous Delivery (CD)** : extension de la CI où le code est toujours
  dans un état déployable. Le déploiement en production nécessite une
  approbation manuelle.
- **Continuous Deployment** : étape ultime où chaque changement qui passe les
  tests est automatiquement déployé en production sans intervention humaine.

**Q2 : Pourquoi est-il important de séparer les jobs dans un pipeline CI/CD ?**

**Réponse** :

- **Parallélisation** : les jobs indépendants s'exécutent simultanément,
  réduisant le temps total
- **Isolation des responsabilités** : chaque job a une fonction claire (lint,
  test, build, deploy)
- **Feedback rapide** : si le linting échoue (rapide), pas besoin d'attendre
  les tests (lents)
- **Réutilisabilité** : les jobs peuvent être réutilisés dans différents
  workflows
- **Débogage facilité** : identifier rapidement quelle étape a échoué

**Q3 : Qu'est-ce qu'un runner et pourquoi pourrait-on vouloir un self-hosted
runner ?**

**Réponse** :
Un **runner** est une machine qui exécute les jobs du pipeline.

**Runners hébergés** (GitHub) :

- Avantages : pas de maintenance, facilement scalables
- Inconvénients : limites de temps, pas d'accès aux ressources internes

**Self-hosted runners** :

- Accès aux ressources internes (bases de données, APIs privées)
- Pas de limite de temps d'exécution
- Contrôle total sur l'environnement
- Pas de coût de minutes GitHub
- Nécessite maintenance et mises à jour de sécurité

### 2. GitHub Actions

**Q4 : Expliquez la différence entre `uses` et `run` dans un workflow GitHub
Actions.**

**Réponse** :

- **`uses`** : utilise une action existante (du marketplace ou locale). Les
  actions sont réutilisables et peuvent avoir des inputs/outputs.
  ```yaml
  uses: actions/checkout@v4  # Action du marketplace
  ```
- **`run`** : exécute directement des commandes shell dans le runner.
  ```yaml
  run: npm install
  ```

**Q5 : Comment optimiser le temps d'exécution d'un workflow GitHub Actions ?**

**Réponse** :

1. **Caching** : utiliser `actions/cache` pour les dépendances
2. **Parallélisation** : exécuter les jobs indépendants en parallèle
3. **Matrices** : tester plusieurs configurations simultanément
4. **Conditional execution** : skip les jobs non nécessaires
5. **Optimisation Docker** : multi-stage builds, .dockerignore
6. **Artifacts** : réutiliser les builds entre jobs
7. **Self-hosted runners** : plus rapides que les hosted runners

**Q6 : À quoi sert la directive `concurrency` dans un workflow ?**

**Réponse** :

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

- **group** : identifie un groupe de workflows (même workflow + même branche)
- **cancel-in-progress** : annule les exécutions en cours quand une nouvelle
  est déclenchée
- **Cas d'usage** : éviter les déploiements multiples simultanés, économiser
  les ressources, avoir toujours le dernier code testé

### 3. Docker et conteneurisation

**Q7 : Pourquoi utiliser des multi-stage builds dans un Dockerfile ?**

**Réponse** :
Les **multi-stage builds** permettent de :

- **Réduire la taille** de l'image finale (pas d'outils de build)
- **Améliorer la sécurité** (moins de surface d'attaque)
- **Optimiser le cache** (séparation build/runtime)
- **Simplifier la maintenance** (un seul Dockerfile)

Exemple : une image avec Composer et outils de dev pèse 1 GB, l'image finale
avec seulement le code et PHP-FPM pèse 200 MB.

**Q8 : Quelle est la différence entre CMD et ENTRYPOINT dans un Dockerfile ?**

**Réponse** :

- **CMD** : commande par défaut, peut être overridée
  ```docker
  CMD ["php-fpm"]
  # docker run myimage bash  → exécute bash au lieu de php-fpm
  ```
- **ENTRYPOINT** : point d'entrée fixe, les arguments sont ajoutés
  ```docker
  ENTRYPOINT ["php"]
  CMD ["-v"]
  # docker run myimage -m  → exécute php -m
  ```

**Q9 : Comment gérer les secrets dans une image Docker de manière sécurisée ?**

**Réponse** :
❌ **À NE PAS FAIRE** :

- Mettre les secrets dans le Dockerfile (ARG, ENV)
- Les committer dans l'image

✅ **Bonnes pratiques** :

- **Variables d'environnement** au runtime : `docker run -e SECRET=value`
- **Docker secrets** (Swarm) : stockage chiffré
- **Volumes** : monter un fichier de secrets
- **Build secrets** (BuildKit) : `RUN --mount=type=secret`
- **External secret managers** : Vault, AWS Secrets Manager

**Q10 : Qu'est-ce que le layer caching et comment l'optimiser ?**

**Réponse** :
Docker construit les images en couches (layers). Chaque instruction crée une
couche. Si une couche n'a pas changé, Docker réutilise le cache.

**Optimisation** :

1. **Ordre des instructions** : mettre les moins changeantes en premier
2. **Copier les fichiers de dépendances séparément**

```docker
   COPY package*.json ./
   RUN npm install       # Caché si package.json n'a pas changé
   COPY . .              # Le code change souvent
```

3. **Multi-stage** : séparer build et runtime
4. **.dockerignore** : exclure les fichiers inutiles

### 4. Tests et qualité

**Q11 : Pourquoi exécuter les tests de linting avant les tests unitaires dans
un pipeline ?**

**Réponse** :

- **Rapidité** : le linting prend quelques secondes, les tests quelques minutes
- **Feedback rapide** : détecter les erreurs de syntaxe immédiatement
- **Économie de ressources** : pas besoin de lancer les tests si le code est
  mal formaté
- **Principe de fail-fast** : échouer le plus tôt possible

**Q12 : Qu'est-ce qu'un smoke test et quand l'utiliser ?**

**Réponse** :
Un **smoke test** est un test superficiel qui vérifie que l'application
démarre et répond correctement. C'est le "test de fumée" : si ça fume,
quelque chose ne va pas !

**Exemples** :

- Vérifier que l'API retourne 200 sur `/health`
- Vérifier que la page d'accueil se charge
- Vérifier la connexion à la base de données

**Utilisation** :

- **Après déploiement** : vérifier que l'app fonctionne
- **En monitoring** : healthcheck continu
- **Avant tests E2E** : s'assurer que l'environnement est prêt

### 5. Déploiement

**Q13 : Quelles sont les différences entre un déploiement blue-green et un
déploiement canary ?**

**Réponse** :

**Blue-Green** :

- Deux environnements identiques (blue et green)
- Bascule instantanée du trafic (0% → 100%)
- Rollback immédiat en rebasculant
- Coût élevé (double infrastructure)

**Canary** :

- Exposition progressive (5% → 25% → 50% → 100%)
- Monitoring intensif sur le canary
- Limite l'impact des bugs (peu d'utilisateurs)
- Rollback en stoppant la montée en charge
- Coût modéré (canary représente une fraction)

**Q14 : Qu'est-ce qu'une stratégie de déploiement "rolling" et quel est son
principal inconvénient ?**

**Réponse** :
Le **rolling deployment** met à jour les instances une par une :

- Instance 1 : v1.0 → v2.0
- Instance 2 : v1.0 → v2.0
- Instance 3 : v1.0 → v2.0

**Avantages** :

- Pas de downtime
- Pas de coût supplémentaire

**Inconvénient principal** :
Pendant le déploiement, **deux versions coexistent** :

- Problèmes de compatibilité API
- Migrations de base de données complexes
- Sessions utilisateurs potentiellement perdues

**Solution** : assurer la **backward compatibility** entre versions.

### 6. Multipass et infrastructure

**Q15 : Pourquoi utiliser Multipass pour simuler des déploiements plutôt que
Docker Compose ?**

**Réponse** :

**Docker Compose** :

- Conteneurs sur une même machine
- Réseau virtuel partagé
- Bon pour le dev local

**Multipass** :

- VMs complètes avec leur OS
- Simule de vrais serveurs distants
- Réseau séparé, SSH, etc.
- **Plus réaliste** pour tester un déploiement

**Cas d'usage Multipass** :

- Tester un déploiement avec Ansible/SSH
- Simuler un cluster (load balancer + backends)
- Tester des configurations système (firewall, réseau)
- Formation DevOps

### 7. Sécurité

**Q16 : Quelles sont les bonnes pratiques de sécurité pour les secrets dans
GitHub Actions ?**

**Réponse** :

✅ **Bonnes pratiques** :

1. **Utiliser GitHub Secrets** : chiffrés au repos
2. **Principe de moindre privilège** : secrets par environnement
3. **Rotation régulière** : changer les tokens régulièrement
4. **Audit** : tracker l'utilisation des secrets
5. **Ne jamais logger** : `echo` masque automatiquement les secrets
6. **OIDC** : authentification sans secrets (AWS, Azure, GCP)

❌ **À éviter** :

- Secrets en clair dans le code
- Secrets dans les logs ou artifacts
- Secrets dans les variables non chiffrées
- Partage de secrets entre repos non liés

**Q17 : Comment scanner les vulnérabilités d'une image Docker dans un
pipeline ?**

**Réponse** :
Utiliser des outils de scanning comme **Trivy**, **Snyk**, ou **Anchore** :

```yaml
- name: Scan image with Trivy
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: myapp:latest
    format: 'sarif'
    output: 'trivy-results.sarif'
    severity: 'CRITICAL,HIGH'
    exit-code: 1  # Fail si vulnérabilités trouvées
```

**Types de vulnérabilités détectées** :

- CVEs dans les packages OS
- Vulnérabilités dans les dépendances
- Mauvaises configurations
- Secrets exposés dans les layers

### 8. Monitoring et optimisation

**Q18 : Quelles métriques sont importantes pour monitorer un pipeline CI/CD ?**

**Réponse** :

**Métriques de performance** :

- **Build time** : temps moyen de build
- **Lead time** : temps du commit au déploiement
- **Deploy frequency** : fréquence de déploiement
- **Queue time** : temps d'attente avant exécution

**Métriques de qualité** :

- **Success rate** : taux de succès des builds
- **Failure rate** : taux d'échec
- **Mean Time To Recovery (MTTR)** : temps pour réparer un échec
- **Test coverage** : couverture de code

**Objectifs DORA** (DevOps Research and Assessment) :

- Deploy frequency : **multiple times per day**
- Lead time : **less than one hour**
- MTTR : **less than one hour**
- Change failure rate : **0-15%**

**Q19 : Comment déboguer un échec de pipeline dans GitHub Actions ?**

**Réponse** :

1. **Consulter les logs** : voir l'output de chaque step
2. **Activer le mode debug** : ajouter `ACTIONS_STEP_DEBUG: true` dans les
   secrets
3. **SSH dans le runner** : utiliser `tmate` pour une session interactive
   ```yaml
   - name: Setup tmate session
     if: failure()
     uses: mxschmitt/action-tmate@v3
   ```
4. **Reproduire localement** : utiliser `act` pour exécuter les workflows
   localement
5. **Vérifier les artifacts** : télécharger les logs et screenshots
6. **Consulter l'historique** : comparer avec les builds précédents

### 9. Intégration et bonnes pratiques

**Q20 : Quelle est la différence entre un workflow "on: pull_request" et "on:
push" ?**

**Réponse** :

**`on: push`** :

- Déclenché à chaque push sur les branches spécifiées
- Contexte : dernier commit de la branche
- Usage : build, tests, déploiement

**`on: pull_request`** :

- Déclenché lors de l'ouverture/mise à jour d'une PR
- Contexte : **merge commit** entre la branche source et la cible
- Usage : validation avant merge, tests de non-régression

**Piège** : avec `pull_request`, le code testé est le résultat du merge, pas
la branche source. Des conflits peuvent causer des échecs inattendus.

**Recommandation** : utiliser les deux

```yaml
on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
```

---

*Ce document constitue le Module 4 du support de cours "Tests, Déploiement et
Production" pour le titre de Concepteur Développeur d'Application.*