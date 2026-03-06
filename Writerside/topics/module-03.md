# Docker et Docker Compose

## Objectifs pédagogiques

À l'issue de ce module, vous serez capable de :

- Comprendre les concepts fondamentaux de la conteneurisation et son intérêt
- Créer des Dockerfile optimisés pour des applications Symfony et React
- Orchestrer plusieurs services avec Docker Compose
- Configurer une stack complète (PHP-FPM, Nginx, PostgreSQL, Redis)
- Gérer la persistance des données avec les volumes Docker
- Maîtriser les variables d'environnement et leur configuration
- Utiliser efficacement les commandes Docker au quotidien
- Appliquer les bonnes pratiques de sécurité et d'optimisation

## Introduction : Pourquoi Docker change tout

Avez-vous déjà entendu la phrase : "Mais ça marche sur ma machine !" ? C'est le cauchemar
de tout développeur et de toute équipe de production. Imaginez que vous développiez une
application web. Elle fonctionne parfaitement sur votre ordinateur, mais lorsque votre
collègue clone le projet, rien ne marche. Pourquoi ? Parce qu'il utilise PHP 8.1 alors
que vous utilisez PHP 8.2, ou parce que sa version de PostgreSQL est différente.

Docker résout ce problème en empaquetant votre application et toutes ses dépendances
dans un "conteneur" portable. C'est comme si vous mettiez votre application dans une
boîte hermétique qui contient tout ce dont elle a besoin pour fonctionner : le code,
les bibliothèques, la base de données, même le système d'exploitation. Cette boîte
peut être ouverte sur n'importe quelle machine et fonctionnera exactement de la même
manière.

Dans le monde professionnel, Docker est devenu un standard incontournable. Que vous
travailliez dans une startup ou une grande entreprise, vous utiliserez Docker pour
développer, tester et déployer vos applications. C'est une compétence attendue pour
tout développeur moderne.

## Notions abordées et compétences REAC

| Notion | Description | Compétence REAC |
|--------|-------------|-----------------|
| Conteneurisation | Concepts d'images et conteneurs | Concevoir et développer la persistance des données |
| Dockerfile | Construction d'images personnalisées | Développer des composants d'accès aux données |
| Docker Compose | Orchestration multi-services | Concevoir et développer la persistance des données |
| Volumes | Persistance et partage de données | Développer des composants d'accès aux données |
| Réseaux Docker | Communication inter-services | Concevoir et développer des composants métier |
| Variables d'environnement | Configuration par environnement | Concevoir et développer la persistance des données |
| Multi-stage builds | Optimisation des images | Développer des composants d'accès aux données |
| Bonnes pratiques | Sécurité et performance | Sécuriser les applications |

---

## 3.1 Introduction à la conteneurisation

### Le problème des environnements

Imaginez que vous déménagiez dans un nouvel appartement. Vous devez transporter tous
vos meubles, vos affaires, vos livres. Sans cartons, ce serait un cauchemar : vous
devriez faire des dizaines d'aller-retours en portant vos objets un par un. Les cartons
vous permettent d'emballer tout ce qui va ensemble et de le transporter facilement.

Docker fonctionne selon le même principe. Au lieu de transporter des objets physiques,
vous transportez votre application et tout son environnement d'exécution. Cela résout
plusieurs problèmes majeurs :

**Le problème de compatibilité** : Votre application a besoin de PHP 8.2, mais le
serveur de production utilise PHP 7.4. Avec Docker, vous embarquez la bonne version
de PHP dans votre conteneur.

**Le problème des dépendances** : Votre application utilise 15 bibliothèques
différentes. Sans Docker, vous devez les installer manuellement sur chaque machine.
Avec Docker, elles sont déjà dans le conteneur.

**Le problème de reproductibilité** : Vous voulez que votre collègue puisse lancer
votre projet en une seule commande. Avec Docker, c'est possible.

### Concepts fondamentaux

#### Image vs Conteneur : la recette et le gâteau

Pensez à la différence entre une recette de cuisine et le gâteau que vous cuisinez :

- **L'image** est comme la recette : c'est un modèle, une description de ce qu'il faut
  faire. Elle ne change pas et peut être partagée avec tout le monde.
- **Le conteneur** est comme le gâteau que vous cuisinez : c'est une instance en cours
  d'exécution créée à partir de l'image. Vous pouvez cuisiner plusieurs gâteaux (conteneurs)
  à partir de la même recette (image).

```plantuml
@startuml
!define RECTANGLE class

RECTANGLE Image {
  Modèle immuable
  Peut être partagé
  Stocké dans un registry
}

RECTANGLE Conteneur1 {
  Instance en exécution
  Basé sur une image
  Peut être démarré/arrêté
}

RECTANGLE Conteneur2 {
  Instance en exécution
  Basé sur une image
  Peut être démarré/arrêté
}

Image --> Conteneur1 : crée
Image --> Conteneur2 : crée

note right of Image
  Une seule image peut servir
  à créer plusieurs conteneurs
end note
@enduml
```

#### Registry : le supermarché des images

Un registry Docker, c'est comme un App Store pour les images Docker. Le plus connu est
**Docker Hub** (hub.docker.com), mais il existe aussi GitHub Container Registry, GitLab
Registry, etc.

Vous pouvez :
- **Télécharger** (pull) des images officielles : `docker pull php:8.2-fpm`
- **Publier** (push) vos propres images pour les partager
- **Versionner** vos images avec des tags

### Docker vs Machines Virtuelles

Pourquoi Docker est-il si populaire par rapport aux machines virtuelles (VM) ?

```mermaid
graph TB
    subgraph "Machine Virtuelle"
        A[Serveur Physique]
        B[Hyperviseur]
        C[VM 1 - OS complet]
        D[VM 2 - OS complet]
        E[VM 3 - OS complet]
        A --> B
        B --> C
        B --> D
        B --> E
    end
    
    subgraph "Docker"
        F[Serveur Physique]
        G[OS Hôte]
        H[Docker Engine]
        I[Conteneur 1]
        J[Conteneur 2]
        K[Conteneur 3]
        F --> G
        G --> H
        H --> I
        H --> J
        H --> K
    end
```

**Différences clés** :

| Aspect | Machine Virtuelle | Docker |
|--------|------------------|--------|
| Taille | Plusieurs Go (OS complet) | Quelques Mo (juste l'appli) |
| Démarrage | Minutes | Secondes |
| Performance | Overhead important | Presque natif |
| Isolation | Forte (hyperviseur) | Moyenne (kernel partagé) |
| Cas d'usage | Isolation complète | Développement, microservices |

> **Note**
>
> Les conteneurs partagent le noyau (kernel) du système hôte, ce qui les rend
> beaucoup plus légers que les VM. C'est comme vivre en colocation (conteneurs)
> plutôt que d'avoir chacun sa maison (VM).

### Architecture Docker

```mermaid
graph LR
    A[Client Docker CLI] -->|commandes| B[Docker Daemon]
    B -->|gère| C[Conteneurs]
    B -->|gère| D[Images]
    B -->|gère| E[Volumes]
    B -->|gère| F[Réseaux]
    B -->|pull/push| G[Docker Registry]
```

**Composants principaux** :

1. **Docker Client** : L'outil en ligne de commande (`docker`) que vous utilisez
2. **Docker Daemon** : Le service qui tourne en arrière-plan et fait tout le travail
3. **Docker Registry** : Là où sont stockées les images
4. **Conteneurs, Images, Volumes, Réseaux** : Les objets gérés par Docker

### Exemple concret : votre premier conteneur

Voyons comment lancer un serveur web Nginx en une seule ligne :

```bash
# Cette commande télécharge l'image nginx et lance un conteneur
docker run -d -p 8080:80 --name mon-nginx nginx

# Explication de chaque partie :
# docker run     : lance un nouveau conteneur
# -d             : mode détaché (en arrière-plan)
# -p 8080:80     : map le port 80 du conteneur sur le port 8080 de votre machine
# --name         : donne un nom au conteneur
# nginx          : le nom de l'image à utiliser
```

Vous pouvez maintenant ouvrir votre navigateur sur `http://localhost:8080` et voir
Nginx fonctionner. En une ligne, vous avez installé et lancé un serveur web !

> **Tip**
>
> La première fois que vous exécutez cette commande, Docker télécharge l'image
> nginx depuis Docker Hub. Les fois suivantes, il utilisera l'image locale,
> ce sera donc instantané.

### Pourquoi la conteneurisation en développement ?

**Pour les développeurs** :
- Environnement identique pour toute l'équipe
- Pas de "ça marche sur ma machine"
- Onboarding rapide des nouveaux développeurs
- Tests dans des conditions proches de la production

**Pour les DevOps** :
- Déploiements reproductibles
- Scaling horizontal facile
- Rollback rapide en cas de problème
- Infrastructure as Code

---

## 3.2 Dockerfile pour l'application

### Le Dockerfile : la recette de votre image

Un Dockerfile, c'est comme une recette de cuisine détaillée. Il décrit étape par étape
comment construire votre image. Chaque ligne du Dockerfile crée une "couche" (layer)
dans l'image finale.

Pensez à la construction d'un gâteau en couches : vous commencez par la base (le
système d'exploitation), puis vous ajoutez une couche de crème (les dépendances),
puis le glaçage (votre code), etc.

### Structure d'un Dockerfile

```docker
# Contexte : Dockerfile pour une application Symfony
# Chaque instruction FROM, RUN, COPY, etc. crée une nouvelle couche

# 1. Image de base : on part d'une image PHP officielle
FROM php:8.2-fpm-alpine

# 2. Métadonnées : qui maintient cette image
LABEL maintainer="votre.email@example.com"

# 3. Variables d'environnement
ENV APP_ENV=prod

# 4. Installation des dépendances système
RUN apk add --no-cache \
    git \
    unzip \
    libzip-dev \
    postgresql-dev

# 5. Installation des extensions PHP
RUN docker-php-ext-install pdo pdo_pgsql zip

# 6. Installation de Composer
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

# 7. Définition du répertoire de travail
WORKDIR /var/www/html

# 8. Copie des fichiers de dépendances en premier (pour le cache)
COPY composer.json composer.lock ./

# 9. Installation des dépendances PHP
RUN composer install --no-dev --optimize-autoloader --no-scripts

# 10. Copie du reste du code
COPY . .

# 11. Permissions
RUN chown -R www-data:www-data /var/www/html

# 12. Exposition du port (documentation)
EXPOSE 9000

# 13. Commande par défaut
CMD ["php-fpm"]
```

### Instructions de base expliquées

#### FROM : le point de départ

```docker
FROM php:8.2-fpm-alpine
```

C'est la première instruction obligatoire. Vous choisissez l'image de base sur
laquelle construire. Ici, nous utilisons l'image officielle PHP avec :
- `8.2` : la version de PHP
- `fpm` : FastCGI Process Manager (pour fonctionner avec Nginx)
- `alpine` : distribution Linux ultra-légère (5 Mo au lieu de 100+ Mo)

#### RUN : exécuter des commandes

```docker
RUN apk add --no-cache git unzip
```

Exécute une commande lors de la construction de l'image. Chaque `RUN` crée une
nouvelle couche. Pour optimiser, combinez les commandes avec `&&` :

```docker
# Moins optimal : 3 couches
RUN apk update
RUN apk add git
RUN apk add unzip

# Meilleur : 1 seule couche
RUN apk update && \
    apk add --no-cache git unzip
```

#### COPY : copier des fichiers

```docker
COPY composer.json composer.lock ./
```

Copie des fichiers de votre machine vers l'image. Le `.` à la fin signifie "dans
le répertoire de travail actuel" (défini par WORKDIR).

> **Important**
>
> L'ordre des COPY est crucial pour le cache. Copiez d'abord les fichiers qui
> changent rarement (comme composer.json), puis le reste du code.

#### WORKDIR : répertoire de travail

```docker
WORKDIR /var/www/html
```

Définit le répertoire de travail. Toutes les commandes suivantes s'exécuteront
dans ce répertoire. C'est comme faire `cd /var/www/html` une fois pour toutes.

#### ENV : variables d'environnement

```docker
ENV APP_ENV=prod
ENV DATABASE_URL=postgresql://db:5432/myapp
```

Définit des variables d'environnement disponibles dans le conteneur.

#### EXPOSE : documentation du port

```docker
EXPOSE 9000
```

C'est purement documentaire. Cela indique quel port l'application utilise, mais
ne fait rien techniquement. Pour vraiment exposer le port, utilisez `-p` avec
`docker run`.

#### CMD : commande par défaut

```docker
CMD ["php-fpm"]
```

La commande exécutée au démarrage du conteneur. Format JSON recommandé.

### Multi-stage builds : optimiser la taille

Les multi-stage builds permettent de séparer la construction de l'exécution.
C'est particulièrement utile pour les applications frontend.

**Exemple pour React** :

```docker
# Contexte : Build optimisé d'une application React
# Stage 1 sert à compiler, Stage 2 sert à exécuter

# ============================================
# STAGE 1 : BUILD
# ============================================
FROM node:18-alpine AS builder

WORKDIR /app

# Copie des fichiers de dépendances
COPY package.json package-lock.json ./

# Installation des dépendances
RUN npm ci

# Copie du code source
COPY . .

# Build de production
RUN npm run build

# À ce stade, on a un dossier /app/build avec les fichiers compilés

# ============================================
# STAGE 2 : PRODUCTION
# ============================================
FROM nginx:alpine

# Copie uniquement les fichiers compilés depuis le stage précédent
COPY --from=builder /app/build /usr/share/nginx/html

# Copie de la configuration Nginx personnalisée
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

**Pourquoi est-ce intéressant ?**

- Le stage 1 contient Node.js et toutes les dépendances de dev (plusieurs centaines de Mo)
- Le stage 2 ne contient que Nginx et les fichiers HTML/CSS/JS compilés (quelques Mo)
- L'image finale ne contient **pas** Node.js ni les sources TypeScript

```mermaid
graph LR
    A[Stage 1: Builder<br/>Node.js + deps + code] -->|COPY --from=builder| B[Stage 2: Production<br/>Nginx + build/]
    B --> C[Image finale: 25 Mo]
    
    style A fill:#ff6b6b
    style B fill:#51cf66
    style C fill:#339af0
```

### Dockerfile pour Symfony

```docker
# Contexte : Application Symfony complète avec toutes les dépendances
# Optimisé pour la production

FROM php:8.2-fpm-alpine

# Installation des dépendances système nécessaires pour Symfony
RUN apk add --no-cache \
    git \
    unzip \
    libzip-dev \
    postgresql-dev \
    icu-dev \
    libpng-dev \
    libjpeg-turbo-dev \
    freetype-dev

# Installation des extensions PHP requises par Symfony
RUN docker-php-ext-configure gd \
        --with-freetype \
        --with-jpeg && \
    docker-php-ext-install \
        pdo \
        pdo_pgsql \
        zip \
        intl \
        gd \
        opcache

# Configuration d'OpCache pour la production (améliore les performances)
RUN echo "opcache.enable=1" >> /usr/local/etc/php/conf.d/opcache.ini && \
    echo "opcache.memory_consumption=256" >> /usr/local/etc/php/conf.d/opcache.ini && \
    echo "opcache.max_accelerated_files=20000" >> /usr/local/etc/php/conf.d/opcache.ini && \
    echo "opcache.validate_timestamps=0" >> /usr/local/etc/php/conf.d/opcache.ini

# Installation de Composer depuis l'image officielle
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

WORKDIR /var/www/html

# Optimisation du cache : copier d'abord les fichiers de dépendances
COPY composer.json composer.lock symfony.lock ./

# Installation des dépendances (cette couche sera mise en cache)
RUN composer install --no-dev --optimize-autoloader --no-scripts --no-interaction

# Copie du code source (cette couche changera souvent)
COPY . .

# Génération du cache Symfony
RUN php bin/console cache:clear --env=prod && \
    php bin/console cache:warmup --env=prod

# Permissions correctes pour le dossier var/
RUN chown -R www-data:www-data var/

# L'utilisateur www-data est plus sécurisé que root
USER www-data

EXPOSE 9000

CMD ["php-fpm"]
```

### Optimisation des images et layers

#### Le système de couches (layers)

Chaque instruction dans un Dockerfile crée une nouvelle couche. Docker utilise
un système de cache : si une couche n'a pas changé, elle est réutilisée.

```docker
# Mauvais exemple : changement de code invalide tout le cache
FROM php:8.2-fpm-alpine
COPY . .                          # On copie tout le code
RUN composer install              # Installation des dépendances

# Si vous modifiez un fichier PHP, Docker doit tout refaire
```

```docker
# Bon exemple : cache optimisé
FROM php:8.2-fpm-alpine
COPY composer.json composer.lock ./    # Copie uniquement les fichiers de deps
RUN composer install                    # Cette couche reste en cache
COPY . .                                # Copie du code (seule cette couche change)

# Si vous modifiez un fichier PHP, Docker réutilise le cache jusqu'à COPY . .
```

#### .dockerignore : ne copier que le nécessaire

Créez un fichier `.dockerignore` à la racine de votre projet :

```
# Contexte : Fichier .dockerignore pour éviter de copier des fichiers inutiles
# Cela réduit la taille du contexte de build et accélère la construction

# Dépendances (elles seront installées dans le conteneur)
node_modules/
vendor/

# Fichiers de développement
.git/
.gitignore
.env.local
.env.*.local

# Cache et logs
var/cache/
var/log/
.symfony/

# Tests
tests/
phpunit.xml.dist

# Documentation
README.md
docs/

# Fichiers IDE
.idea/
.vscode/
*.swp
```

> **Warning**
>
> Sans `.dockerignore`, Docker copie TOUT votre projet, y compris `node_modules/`
> qui peut contenir des milliers de fichiers. Cela ralentit énormément le build.

#### Techniques d'optimisation avancées

**1. Utiliser des images de base légères**

```docker
# Image Debian complète : ~150 Mo
FROM php:8.2-fpm

# Image Alpine : ~40 Mo
FROM php:8.2-fpm-alpine
```

**2. Combiner les RUN**

```docker
# 3 couches = 3 fois plus de place
RUN apk add git
RUN apk add unzip
RUN apk add curl

# 1 couche = optimisé
RUN apk add --no-cache git unzip curl
```

**3. Nettoyer dans la même couche**

```docker
# Mauvais : le cache APK reste dans une couche précédente
RUN apk update
RUN apk add git
RUN rm -rf /var/cache/apk/*

# Bon : nettoyage dans la même couche
RUN apk update && \
    apk add --no-cache git && \
    rm -rf /var/cache/apk/*
```

**4. Utiliser le build argument pour le cache**

```docker
# Invalide le cache si composer.lock change
ARG COMPOSER_LOCK_HASH
COPY composer.lock /tmp/composer.lock
RUN echo $COMPOSER_LOCK_HASH
```

---

## 3.3 Docker Compose : orchestration locale

### Le défi de l'orchestration

Imaginez que vous deviez organiser un concert. Vous avez besoin :
- De musiciens (votre application PHP)
- D'un ingénieur du son (Nginx)
- D'un électricien (PostgreSQL)
- D'un éclairagiste (Redis)

Sans chef d'orchestre, c'est le chaos : qui démarre en premier ? Comment se
parlent-ils ? Qui dépend de qui ?

**Docker Compose est votre chef d'orchestre.** Il permet de définir et de gérer
plusieurs conteneurs qui travaillent ensemble.

### Problème résolu par Docker Compose

Sans Docker Compose, vous devriez lancer chaque conteneur manuellement :

```bash
# Lancer PostgreSQL
docker run -d --name postgres -e POSTGRES_PASSWORD=secret postgres

# Lancer Redis
docker run -d --name redis redis

# Lancer PHP-FPM (avec un lien vers PostgreSQL)
docker run -d --name php --link postgres:db myapp-php

# Lancer Nginx (avec un lien vers PHP)
docker run -d --name nginx --link php:php -p 80:80 nginx

# C'est fastidieux, sujet aux erreurs, et difficile à reproduire
```

Avec Docker Compose, tout cela devient :

```bash
docker-compose up -d
```

### Structure du fichier docker-compose.yml

```yaml
# Contexte : Fichier docker-compose.yml pour orchestrer plusieurs services
# Chaque service est un conteneur avec sa configuration

version: '3.8'

# Les services sont les différents conteneurs de votre application
services:
  
  # Service PHP-FPM pour exécuter Symfony
  php:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: myapp-php
    volumes:
      - ./:/var/www/html
    environment:
      - APP_ENV=dev
      - DATABASE_URL=postgresql://user:pass@postgres:5432/myapp
    depends_on:
      - postgres
      - redis
    networks:
      - myapp-network

  # Service Nginx pour servir l'application
  nginx:
    image: nginx:alpine
    container_name: myapp-nginx
    ports:
      - "8080:80"
    volumes:
      - ./:/var/www/html
      - ./docker/nginx/default.conf:/etc/nginx/conf.d/default.conf
    depends_on:
      - php
    networks:
      - myapp-network

  # Service PostgreSQL pour la base de données
  postgres:
    image: postgres:15-alpine
    container_name: myapp-postgres
    environment:
      - POSTGRES_DB=myapp
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - myapp-network

  # Service Redis pour le cache
  redis:
    image: redis:alpine
    container_name: myapp-redis
    networks:
      - myapp-network

# Les volumes permettent de persister les données
volumes:
  postgres-data:

# Les réseaux permettent aux conteneurs de communiquer
networks:
  myapp-network:
    driver: bridge
```

### Concepts clés

#### Services

Un service est une définition de conteneur. Dans l'exemple ci-dessus, nous avons
4 services : `php`, `nginx`, `postgres`, et `redis`.

#### Dépendances (depends_on)

```yaml
php:
  depends_on:
    - postgres
    - redis
```

Cela indique que le service `php` dépend de `postgres` et `redis`. Docker Compose
démarrera `postgres` et `redis` **avant** `php`.

> **Warning**
>
> `depends_on` ne garantit pas que le service est **prêt**, seulement qu'il est
> **démarré**. PostgreSQL peut mettre quelques secondes à être vraiment prêt à
> accepter des connexions.

#### Networks : communication inter-services

```yaml
networks:
  myapp-network:
    driver: bridge
```

Un réseau permet aux conteneurs de communiquer entre eux. Tous les services sur
le même réseau peuvent se parler par leur nom de service.

```php
// Dans Symfony, vous pouvez utiliser le nom du service comme hostname
$databaseUrl = 'postgresql://user:pass@postgres:5432/myapp';
//                                       ^^^^^^^^
//                        Nom du service dans docker-compose.yml
```

```mermaid
graph LR
    subgraph "Réseau Docker : myapp-network"
        A[Container PHP<br/>Service: php]
        B[Container Nginx<br/>Service: nginx]
        C[Container PostgreSQL<br/>Service: postgres]
        D[Container Redis<br/>Service: redis]
        
        B -->|Port 9000| A
        A -->|Port 5432| C
        A -->|Port 6379| D
    end
    
    E[Hôte: localhost:8080] -->|Port 80| B
```

### Exemple complet avec React

```yaml
# Contexte : Stack complète avec backend Symfony et frontend React
version: '3.8'

services:
  # Backend : API Symfony
  api:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: myapp-api
    volumes:
      - ./backend:/var/www/html
    environment:
      APP_ENV: dev
      DATABASE_URL: postgresql://postgres:secret@db:5432/myapp
      REDIS_URL: redis://cache:6379
    depends_on:
      - db
      - cache
    networks:
      - myapp-network

  # Serveur web pour l'API
  nginx:
    image: nginx:alpine
    container_name: myapp-nginx
    ports:
      - "8000:80"
    volumes:
      - ./backend:/var/www/html
      - ./docker/nginx/api.conf:/etc/nginx/conf.d/default.conf
    depends_on:
      - api
    networks:
      - myapp-network

  # Frontend : Application React
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile.dev
    container_name: myapp-frontend
    ports:
      - "3000:3000"
    volumes:
      - ./frontend:/app
      - /app/node_modules  # Volume anonyme pour ne pas écraser node_modules
    environment:
      - REACT_APP_API_URL=http://localhost:8000
    networks:
      - myapp-network

  # Base de données PostgreSQL
  db:
    image: postgres:15-alpine
    container_name: myapp-db
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: secret
    volumes:
      - db-data:/var/lib/postgresql/data
    ports:
      - "5432:5432"  # Exposé pour accès depuis l'hôte (pgAdmin, etc.)
    networks:
      - myapp-network

  # Cache Redis
  cache:
    image: redis:alpine
    container_name: myapp-cache
    networks:
      - myapp-network

  # MailHog : serveur SMTP de développement pour tester les emails
  mailhog:
    image: mailhog/mailhog
    container_name: myapp-mailhog
    ports:
      - "1025:1025"  # SMTP
      - "8025:8025"  # Interface web
    networks:
      - myapp-network

volumes:
  db-data:

networks:
  myapp-network:
    driver: bridge
```

---

## 3.4 Configuration de la stack complète

### Architecture de la stack

Maintenant que nous comprenons les bases, construisons une stack complète pour
une application Symfony + React moderne.

```mermaid
graph TB
    User[Utilisateur] -->|HTTP :3000| Frontend[React Dev Server]
    User -->|HTTP :8000| Nginx[Nginx]
    Frontend -->|API Calls| Nginx
    Nginx -->|FastCGI :9000| PHP[PHP-FPM]
    PHP -->|SQL :5432| Postgres[(PostgreSQL)]
    PHP -->|Cache :6379| Redis[(Redis)]
    PHP -->|SMTP :1025| MailHog[MailHog]
    
    style Frontend fill:#61dafb
    style PHP fill:#777bb4
    style Nginx fill:#009639
    style Postgres fill:#336791
    style Redis fill:#dc382d
```

### Service Symfony (PHP-FPM)

**Dockerfile optimisé** :

```docker
# Contexte : Dockerfile pour Symfony en développement
# Inclut Xdebug et outils de développement

FROM php:8.2-fpm-alpine

# Installation des dépendances
RUN apk add --no-cache \
    git \
    unzip \
    postgresql-dev \
    libzip-dev \
    icu-dev \
    linux-headers

# Extensions PHP
RUN docker-php-ext-install pdo pdo_pgsql zip intl

# Xdebug pour le débogage en développement
RUN apk add --no-cache $PHPIZE_DEPS && \
    pecl install xdebug && \
    docker-php-ext-enable xdebug

# Configuration Xdebug
RUN echo "xdebug.mode=debug" >> /usr/local/etc/php/conf.d/xdebug.ini && \
    echo "xdebug.client_host=host.docker.internal" >> /usr/local/etc/php/conf.d/xdebug.ini && \
    echo "xdebug.start_with_request=yes" >> /usr/local/etc/php/conf.d/xdebug.ini

# Composer
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

# Symfony CLI (optionnel mais pratique)
RUN wget https://get.symfony.com/cli/installer -O - | sh && \
    mv /root/.symfony*/bin/symfony /usr/local/bin/symfony

WORKDIR /var/www/html

CMD ["php-fpm"]
```

### Service Nginx

**Configuration Nginx pour Symfony** (`docker/nginx/default.conf`) :

```nginx
# Contexte : Configuration Nginx pour servir une application Symfony
# Toutes les requêtes sont envoyées à index.php (front controller)

server {
    listen 80;
    server_name localhost;
    
    # Racine du projet (dossier public de Symfony)
    root /var/www/html/public;
    
    # Fichier index par défaut
    index index.php;

    # Gestion des erreurs
    error_log /var/log/nginx/error.log;
    access_log /var/log/nginx/access.log;

    # Taille maximale des uploads
    client_max_body_size 100M;

    # Configuration principale : tout passe par index.php
    location / {
        # Essaie de servir le fichier, sinon le dossier, sinon index.php
        try_files $uri $uri/ /index.php$is_args$args;
    }

    # Configuration pour les fichiers PHP
    location ~ ^/index\.php(/|$) {
        # Envoi à PHP-FPM via FastCGI
        fastcgi_pass php:9000;
        fastcgi_split_path_info ^(.+\.php)(/.*)$;
        include fastcgi_params;
        
        # Paramètres FastCGI nécessaires
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        fastcgi_param DOCUMENT_ROOT $realpath_root;
        
        # Éviter les attaques par traversée de chemin
        internal;
    }

    # Bloquer l'accès direct aux autres fichiers .php
    location ~ \.php$ {
        return 404;
    }

    # Cache pour les assets statiques
    location ~* \.(jpg|jpeg|gif|png|css|js|ico|xml|svg|woff|woff2|ttf|eot)$ {
        expires 30d;
        add_header Cache-Control "public, immutable";
    }
}
```

**docker-compose.yml pour Nginx** :

```yaml
nginx:
  image: nginx:alpine
  container_name: myapp-nginx
  ports:
    - "8000:80"
  volumes:
    # Partage du code avec PHP
    - ./backend:/var/www/html
    # Configuration Nginx personnalisée
    - ./docker/nginx/default.conf:/etc/nginx/conf.d/default.conf
  depends_on:
    - php
  networks:
    - myapp-network
```

### Service React (développement et production)

**Dockerfile pour le développement** (`frontend/Dockerfile.dev`) :

```docker
# Contexte : Image de développement avec hot reload
FROM node:18-alpine

WORKDIR /app

# Installation des dépendances
COPY package.json package-lock.json ./
RUN npm ci

# Le code source est monté via un volume
# donc pas besoin de COPY . .

# Port du serveur de développement Vite/CRA
EXPOSE 3000

# Démarrage du serveur de développement
CMD ["npm", "start"]
```

**Dockerfile pour la production** (`frontend/Dockerfile`) :

```docker
# Contexte : Build multi-stage pour la production
# Stage 1 : Build
FROM node:18-alpine AS builder

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .

# Variables d'environnement pour le build
ARG REACT_APP_API_URL
ENV REACT_APP_API_URL=$REACT_APP_API_URL

RUN npm run build

# Stage 2 : Production avec Nginx
FROM nginx:alpine

# Copie des fichiers buildés
COPY --from=builder /app/build /usr/share/nginx/html

# Configuration Nginx pour React Router (SPA)
COPY nginx-spa.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

**Configuration Nginx pour SPA** (`frontend/nginx-spa.conf`) :

```nginx
# Contexte : Configuration pour Single Page Application
# Toutes les routes sont redirigées vers index.html (pour React Router)

server {
    listen 80;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;

    # Support de React Router : toutes les routes renvoient index.html
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Cache des assets avec hash dans le nom
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Pas de cache pour index.html
    location = /index.html {
        add_header Cache-Control "no-cache, no-store, must-revalidate";
    }

    # Compression gzip
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;
}
```

### Service PostgreSQL

```yaml
postgres:
  image: postgres:15-alpine
  container_name: myapp-postgres
  environment:
    # Configuration de la base de données
    POSTGRES_DB: myapp
    POSTGRES_USER: postgres
    POSTGRES_PASSWORD: secret
    # Configuration de performance (optionnel)
    POSTGRES_INITDB_ARGS: "-E UTF8 --locale=fr_FR.UTF-8"
  volumes:
    # Persistance des données
    - postgres-data:/var/lib/postgresql/data
    # Script d'initialisation (optionnel)
    - ./docker/postgres/init.sql:/docker-entrypoint-initdb.d/init.sql
  ports:
    - "5432:5432"
  networks:
    - myapp-network
  # Health check pour savoir quand PostgreSQL est prêt
  healthcheck:
    test: ["CMD-SHELL", "pg_isready -U postgres"]
    interval: 10s
    timeout: 5s
    retries: 5
```

> **Tip**
>
> Le healthcheck permet à d'autres services d'attendre que PostgreSQL soit
> vraiment prêt, pas juste démarré.

### Service Redis

```yaml
redis:
  image: redis:alpine
  container_name: myapp-redis
  # Activation de la persistance (optionnel)
  command: redis-server --appendonly yes
  volumes:
    # Persistance des données Redis
    - redis-data:/data
  ports:
    - "6379:6379"
  networks:
    - myapp-network
  healthcheck:
    test: ["CMD", "redis-cli", "ping"]
    interval: 10s
    timeout: 3s
    retries: 5
```

### Service MailHog (emails en développement)

MailHog capture tous les emails envoyés par votre application et les affiche
dans une interface web. C'est parfait pour le développement.

```yaml
mailhog:
  image: mailhog/mailhog
  container_name: myapp-mailhog
  ports:
    - "1025:1025"  # Port SMTP (configurez Symfony pour envoyer ici)
    - "8025:8025"  # Interface web pour voir les emails
  networks:
    - myapp-network
```

Configuration Symfony pour MailHog (`.env.local`) :

```
MAILER_DSN=smtp://mailhog:1025
```

Vous pouvez maintenant voir tous les emails sur `http://localhost:8025`.

---

## 3.5 Volumes et persistance

### Le problème de la volatilité

Par défaut, les conteneurs sont **éphémères**. Quand vous supprimez un conteneur,
toutes ses données disparaissent. C'est comme écrire sur un tableau blanc : dès
que vous l'effacez, tout est perdu.

Imaginez que vous ayez une base de données PostgreSQL dans un conteneur. Vous
insérez 10 000 utilisateurs. Le lendemain, vous redémarrez le conteneur et...
boom ! Tout a disparu. C'est là qu'interviennent les **volumes**.

### Les volumes : votre disque dur persistant

Un volume, c'est comme brancher un disque dur externe sur votre conteneur. Même
si vous supprimez le conteneur, le disque dur (le volume) reste, avec toutes ses
données.

```mermaid
graph LR
    A[Conteneur PostgreSQL] ---|Volume mount| B[(Volume: postgres-data)]
    C[Nouveau conteneur<br/>après redémarrage] ---|Même volume| B
    
    style B fill:#ffd43b
```

### Types de volumes

#### 1. Named volumes (volumes nommés)

Ce sont des volumes gérés par Docker. C'est la méthode recommandée pour les
données de production.

```yaml
services:
  postgres:
    image: postgres:15-alpine
    volumes:
      # Volume nommé : Docker le gère automatiquement
      - postgres-data:/var/lib/postgresql/data
      #   ^^^^^^^^^^^^  ^^^^^^^^^^^^^^^^^^^^^^^^
      #   Nom du volume  Chemin dans le conteneur

# Déclaration du volume
volumes:
  postgres-data:
```

**Où sont stockées les données ?**

Docker les stocke dans un emplacement géré par Docker (généralement
`/var/lib/docker/volumes/` sur Linux). Vous n'avez pas à vous en soucier.

**Commandes utiles** :

```bash
# Lister les volumes
docker volume ls

# Inspecter un volume
docker volume inspect myapp_postgres-data

# Supprimer un volume
docker volume rm myapp_postgres-data

# Supprimer tous les volumes non utilisés
docker volume prune
```

#### 2. Bind mounts (montages liés)

Ce sont des montages directs d'un dossier de votre machine dans le conteneur.
Parfait pour le développement.

```yaml
services:
  php:
    image: myapp-php
    volumes:
      # Bind mount : synchronisation en temps réel
      - ./backend:/var/www/html
      #   ^^^^^^^^^  ^^^^^^^^^^^^^^^
      #   Dossier local  Dossier conteneur
```

Avec un bind mount, chaque modification dans `./backend` sur votre machine est
immédiatement visible dans `/var/www/html` dans le conteneur. C'est le hot reload !

**Cas d'usage** :
- Code source en développement (hot reload)
- Fichiers de configuration
- Scripts

#### 3. tmpfs mounts (montages temporaires)

Données stockées en mémoire RAM, jamais écrites sur le disque. Ultra rapide
mais volatile.

```yaml
services:
  app:
    image: myapp
    tmpfs:
      - /tmp
      - /run
```

**Cas d'usage** :
- Fichiers temporaires
- Cache très rapide
- Données sensibles qui ne doivent jamais toucher le disque

### Configuration pour le code source

Pour le développement, vous voulez que vos modifications de code soient
immédiatement visibles :

```yaml
services:
  # Backend Symfony
  php:
    build: ./backend
    volumes:
      # Synchronisation du code
      - ./backend:/var/www/html
      # MAIS on exclut le cache Symfony (performance)
      - /var/www/html/var/cache
      - /var/www/html/var/log

  # Frontend React
  frontend:
    build: ./frontend
    volumes:
      # Synchronisation du code
      - ./frontend:/app
      # MAIS on exclut node_modules (sinon conflit avec l'hôte)
      - /app/node_modules
```

> **Important**
>
> Le volume anonyme `/app/node_modules` empêche le dossier `node_modules` de
> votre machine d'écraser celui du conteneur. C'est crucial car les dépendances
> peuvent être différentes entre l'hôte (Windows/Mac) et le conteneur (Linux).

### Persistance des données PostgreSQL

```yaml
services:
  postgres:
    image: postgres:15-alpine
    volumes:
      # Données de la base (persistant)
      - postgres-data:/var/lib/postgresql/data
      
      # Scripts d'initialisation (bind mount)
      # Exécutés uniquement lors de la première création
      - ./docker/postgres/init.sql:/docker-entrypoint-initdb.d/01-init.sql
      - ./docker/postgres/seed.sql:/docker-entrypoint-initdb.d/02-seed.sql

volumes:
  postgres-data:
    # Options avancées
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /path/to/data  # Chemin personnalisé (optionnel)
```

**Script d'initialisation** (`docker/postgres/init.sql`) :

```sql
-- Contexte : Script exécuté à la première création de la base
-- Crée des extensions et des rôles

-- Extension pour UUID
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Extension pour recherche full-text en français
CREATE EXTENSION IF NOT EXISTS "unaccent";

-- Rôle pour l'application (avec permissions limitées)
CREATE ROLE app_user WITH LOGIN PASSWORD 'app_password';
GRANT CONNECT ON DATABASE myapp TO app_user;
```

### Cache et optimisations

Pour Redis, vous pouvez choisir entre performance (tmpfs) et persistance (volume) :

```yaml
redis:
  image: redis:alpine
  
  # Option 1 : Persistance (RDB + AOF)
  command: redis-server --appendonly yes
  volumes:
    - redis-data:/data
  
  # Option 2 : Cache pur (plus rapide, volatile)
  # tmpfs:
  #   - /data

volumes:
  redis-data:
```

### Permissions et sécurité

Sur Linux, les permissions peuvent poser problème avec les bind mounts :

```yaml
services:
  php:
    image: myapp-php
    volumes:
      - ./backend:/var/www/html
    # Solution : créer un utilisateur avec le même UID que sur l'hôte
    user: "1000:1000"  # UID:GID
```

Ou dans le Dockerfile :

```docker
# Créer un utilisateur avec un UID spécifique
ARG USER_ID=1000
ARG GROUP_ID=1000

RUN addgroup -g ${GROUP_ID} appuser && \
    adduser -D -u ${USER_ID} -G appuser appuser

USER appuser
```

### Backup et restauration

**Backup d'un volume PostgreSQL** :

```bash
# Créer un backup
docker run --rm \
  -v myapp_postgres-data:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/postgres-backup.tar.gz -C /data .

# Restaurer un backup
docker run --rm \
  -v myapp_postgres-data:/data \
  -v $(pwd):/backup \
  alpine sh -c "cd /data && tar xzf /backup/postgres-backup.tar.gz"
```

**Backup via pg_dump** :

```bash
# Export SQL
docker-compose exec postgres pg_dump -U postgres myapp > backup.sql

# Import SQL
docker-compose exec -T postgres psql -U postgres myapp < backup.sql
```

---

## 3.6 Variables d'environnement

### Pourquoi les variables d'environnement ?

Imaginez que vous ayez trois environnements : développement, staging, et production.
Chacun a une base de données différente, des clés API différentes, des URL différentes.

Sans variables d'environnement, vous devriez modifier votre code à chaque déploiement.
Avec les variables d'environnement, vous ne modifiez que la configuration, pas le code.

```mermaid
graph LR
    A[Même code] --> B[Dev: .env.dev]
    A --> C[Staging: .env.staging]
    A --> D[Prod: .env.prod]
    
    B --> E[DB: localhost]
    C --> F[DB: staging.example.com]
    D --> G[DB: prod.example.com]
```

### Fichiers .env et .env.local

**Hiérarchie des fichiers d'environnement** :

```
.env                # Valeurs par défaut (commitées dans Git)
.env.local          # Surcharges locales (NON commitées)
.env.dev            # Spécifique au développement
.env.prod           # Spécifique à la production
.env.local.example  # Template pour les nouveaux développeurs
```

**Exemple de `.env`** :

```
# Contexte : Fichier d'environnement par défaut
# Commité dans Git, contient des valeurs non sensibles

APP_ENV=dev
APP_SECRET=ChangeMe

# Base de données (valeurs de développement par défaut)
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/myapp

# Redis
REDIS_URL=redis://localhost:6379

# API externe (pas de clé réelle)
EXTERNAL_API_KEY=your_api_key_here
EXTERNAL_API_URL=https://api.example.com
```

**Exemple de `.env.local`** :

```
# Contexte : Surcharges locales, NON commitées dans Git
# Chaque développeur a son propre fichier

# Vraie clé API pour le développement
EXTERNAL_API_KEY=sk_test_abc123xyz789

# Base de données locale
DATABASE_URL=postgresql://postgres:secret@localhost:5432/myapp_dev
```

**Important : `.gitignore`** :

```gitignore
# Ne jamais committer les fichiers locaux
.env.local
.env.*.local
```

### Substitution de variables dans docker-compose.yml

Docker Compose peut lire les variables d'environnement depuis un fichier `.env`
à la racine du projet :

```yaml
# Contexte : docker-compose.yml avec variables d'environnement
version: '3.8'

services:
  postgres:
    image: postgres:${POSTGRES_VERSION:-15}-alpine
    #                 ^^^^^^^^^^^^^^^^^^^^^^^^
    #                 Variable avec valeur par défaut
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}

  php:
    build: ./backend
    environment:
      # Variables passées au conteneur
      APP_ENV: ${APP_ENV:-dev}
      DATABASE_URL: postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@postgres:5432/${POSTGRES_DB}
      REDIS_URL: redis://redis:6379
      MAILER_DSN: ${MAILER_DSN}
```

**Fichier `.env` pour Docker Compose** :

```
# Contexte : Variables lues par docker-compose
# Ce fichier est différent du .env de Symfony !

# Versions des images
POSTGRES_VERSION=15
REDIS_VERSION=alpine

# Configuration de la base de données
POSTGRES_DB=myapp
POSTGRES_USER=postgres
POSTGRES_PASSWORD=secret

# Configuration de l'application
APP_ENV=dev
MAILER_DSN=smtp://mailhog:1025
```

### Secrets et données sensibles

> **Warning**
>
> Ne mettez **JAMAIS** de secrets (mots de passe, clés API) directement dans
> docker-compose.yml ou dans des fichiers commitéescommités sur Git !

**Bonnes pratiques** :

1. **Utilisez des fichiers .env.local** (non commitécommiténnés)
2. **Utilisez Docker secrets** (en production avec Swarm)
3. **Utilisez un gestionnaire de secrets** (Vault, AWS Secrets Manager)

**Exemple avec Docker secrets** :

```yaml
# Pour Docker Swarm uniquement
services:
  postgres:
    image: postgres:15-alpine
    secrets:
      - db_password
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

### Configuration par environnement

**Structure recommandée** :

```
project/
├── docker-compose.yml          # Configuration de base
├── docker-compose.dev.yml      # Surcharges pour dev
├── docker-compose.prod.yml     # Surcharges pour prod
├── .env.example                # Template
├── .env                        # Valeurs locales (non commitées)
└── docker/
    ├── .env.dev
    ├── .env.staging
    └── .env.prod
```

**docker-compose.dev.yml** :

```yaml
# Contexte : Surcharges pour le développement
# Usage : docker-compose -f docker-compose.yml -f docker-compose.dev.yml up

version: '3.8'

services:
  php:
    build:
      target: development  # Cible un stage spécifique du Dockerfile
    volumes:
      # Hot reload du code
      - ./backend:/var/www/html
    environment:
      # Xdebug activé
      XDEBUG_MODE: debug

  frontend:
    command: npm run dev
    volumes:
      - ./frontend:/app
      - /app/node_modules

  # Ajout de services de développement
  mailhog:
    image: mailhog/mailhog
    ports:
      - "8025:8025"
```

**docker-compose.prod.yml** :

```yaml
# Contexte : Surcharges pour la production
version: '3.8'

services:
  php:
    build:
      target: production  # Cible un stage optimisé
    # Pas de volumes (code dans l'image)
    environment:
      APP_ENV: prod
      # Xdebug désactivé
    restart: always

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile  # Build de production
    # Pas de volumes
    restart: always

  postgres:
    # Configuration de production
    command: postgres -c max_connections=200
    restart: always

  # Pas de mailhog en production
```

**Utilisation** :

```bash
# Développement
docker-compose -f docker-compose.yml -f docker-compose.dev.yml up

# Production
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

### Variables d'environnement dans Symfony

Symfony utilise également des fichiers `.env`, mais ils sont **différents** de
ceux de Docker Compose.

**Flux des variables** :

```
Docker .env → docker-compose.yml → Conteneur → Symfony .env → Application
```

**Exemple dans Symfony** (`.env`) :

```
# Contexte : Configuration Symfony
# Les valeurs peuvent être surchargées par les variables d'environnement du conteneur

APP_ENV=dev
APP_SECRET=your-secret-key

# Cette variable sera surchargée par celle du conteneur Docker
DATABASE_URL=postgresql://app:!ChangeMe!@127.0.0.1:5432/app
```

Dans `docker-compose.yml`, vous pouvez surcharger :

```yaml
php:
  environment:
    # Surcharge la valeur du .env de Symfony
    DATABASE_URL: postgresql://postgres:secret@postgres:5432/myapp
```

---

## 3.7 Commandes et workflow

### Commandes Docker essentielles

#### Gestion des images

```bash
# Lister les images locales
docker images

# Télécharger une image
docker pull php:8.2-fpm-alpine

# Construire une image
docker build -t myapp:latest .
#            ^^^^^^^^^^^^^^^^
#            nom:tag

# Construire avec un Dockerfile spécifique
docker build -f Dockerfile.dev -t myapp:dev .

# Supprimer une image
docker rmi myapp:latest

# Supprimer toutes les images non utilisées
docker image prune -a
```

#### Gestion des conteneurs

```bash
# Lister les conteneurs en cours d'exécution
docker ps

# Lister TOUS les conteneurs (même arrêtés)
docker ps -a

# Lancer un conteneur
docker run -d --name mon-conteneur nginx
#          ^   ^^^^^^^^^^^^^^^^^^^  ^^^^^
#          détaché  nom            image

# Lancer avec exposition de port
docker run -d -p 8080:80 nginx
#             ^^^^^^^^^^^
#             port_hôte:port_conteneur

# Arrêter un conteneur
docker stop mon-conteneur

# Démarrer un conteneur arrêté
docker start mon-conteneur

# Redémarrer un conteneur
docker restart mon-conteneur

# Supprimer un conteneur
docker rm mon-conteneur

# Supprimer un conteneur en cours d'exécution (force)
docker rm -f mon-conteneur

# Supprimer tous les conteneurs arrêtés
docker container prune
```

#### Exécution de commandes dans un conteneur

```bash
# Ouvrir un shell interactif
docker exec -it mon-conteneur sh
#           ^^^ 
#           interactif + pseudo-terminal

# Exécuter une commande
docker exec mon-conteneur ls -la /var/www/html

# Exemple : lancer les migrations Symfony
docker exec myapp-php php bin/console doctrine:migrations:migrate

# Exemple : installer une dépendance
docker exec myapp-php composer require symfony/mailer
```

> **Tip**
>
> `-it` est presque toujours nécessaire pour les commandes interactives comme
> un shell. Sans cela, vous ne pourrez pas interagir avec le terminal.

#### Logs et debugging

```bash
# Voir les logs d'un conteneur
docker logs mon-conteneur

# Suivre les logs en temps réel
docker logs -f mon-conteneur
#           ^^
#           follow

# Voir seulement les 100 dernières lignes
docker logs --tail 100 mon-conteneur

# Logs avec horodatage
docker logs -t mon-conteneur

# Inspecter un conteneur (configuration complète)
docker inspect mon-conteneur

# Statistiques en temps réel (CPU, RAM)
docker stats
```

### Commandes Docker Compose

Docker Compose simplifie la gestion de plusieurs conteneurs :

```bash
# Démarrer tous les services
docker-compose up

# Démarrer en arrière-plan (détaché)
docker-compose up -d

# Démarrer avec rebuild des images
docker-compose up --build

# Démarrer un service spécifique
docker-compose up postgres

# Arrêter tous les services
docker-compose down

# Arrêter ET supprimer les volumes
docker-compose down -v

# Voir les logs de tous les services
docker-compose logs

# Suivre les logs en temps réel
docker-compose logs -f

# Logs d'un service spécifique
docker-compose logs -f php

# Lister les conteneurs
docker-compose ps

# Exécuter une commande dans un service
docker-compose exec php php bin/console cache:clear

# Exécuter une commande dans un nouveau conteneur (sans démarrer le service)
docker-compose run php composer install

# Redémarrer un service
docker-compose restart php

# Scaler un service (lancer plusieurs instances)
docker-compose up -d --scale php=3
```

### Debugging et logs

#### Problème : Le conteneur ne démarre pas

```bash
# Voir les logs du conteneur
docker-compose logs php

# Voir les logs en direct
docker-compose logs -f php

# Vérifier l'état du conteneur
docker-compose ps

# Inspecter la configuration
docker-compose config
```

#### Problème : Le conteneur se termine immédiatement

```bash
# Lancer en mode interactif pour voir l'erreur
docker-compose run --rm php sh

# Ou démarrer avec logs visibles
docker-compose up php
```

#### Problème : Permissions sur les volumes

```bash
# Vérifier les permissions dans le conteneur
docker-compose exec php ls -la /var/www/html

# Corriger les permissions
docker-compose exec php chown -R www-data:www-data /var/www/html/var
```

### Tests de connectivité entre services

#### Tester la connexion à PostgreSQL

```bash
# Depuis le conteneur PHP
docker-compose exec php php -r "
try {
    \$pdo = new PDO('pgsql:host=postgres;dbname=myapp', 'postgres', 'secret');
    echo 'Connexion réussie!';
} catch (PDOException \$e) {
    echo 'Erreur: ' . \$e->getMessage();
}
"

# Ou utiliser l'outil psql
docker-compose exec postgres psql -U postgres -d myapp -c "SELECT version();"
```

#### Tester la connexion à Redis

```bash
# Depuis le conteneur PHP
docker-compose exec php php -r "
\$redis = new Redis();
\$redis->connect('redis', 6379);
echo \$redis->ping('Hello');
"

# Ou utiliser redis-cli
docker-compose exec redis redis-cli ping
```

#### Tester la résolution DNS

```bash
# Vérifier que les services se voient par leur nom
docker-compose exec php ping -c 3 postgres
docker-compose exec php nslookup postgres
```

### Hot reload en développement

Avec les bind mounts configurés, vos modifications sont immédiatement visibles :

```yaml
# Configuration pour hot reload
services:
  php:
    volumes:
      - ./backend:/var/www/html
  
  frontend:
    volumes:
      - ./frontend:/app
      - /app/node_modules
```

**Workflow de développement** :

```bash
# 1. Démarrer la stack
docker-compose up -d

# 2. Modifier le code sur votre machine
# → Les changements sont automatiquement synchronisés

# 3. Pour Symfony : vider le cache si nécessaire
docker-compose exec php php bin/console cache:clear

# 4. Pour React avec Vite/CRA : le hot reload est automatique

# 5. Voir les logs en temps réel
docker-compose logs -f php frontend
```

### Workflow complet d'une journée type

```bash
# Matin : démarrer le projet
git pull origin main
docker-compose up -d
docker-compose exec php composer install  # Si composer.lock a changé
docker-compose exec php php bin/console doctrine:migrations:migrate  # Nouvelles migrations

# Développement : créer une nouvelle fonctionnalité
# ... éditer le code ...
docker-compose exec php php bin/console make:entity User
docker-compose exec php php bin/console make:migration
docker-compose exec php php bin/console doctrine:migrations:migrate

# Tests
docker-compose exec php php bin/phpunit

# Fin de journée : arrêter proprement
docker-compose down
```

---

## 3.8 Bonnes pratiques

### .dockerignore : optimiser le contexte de build

Le fichier `.dockerignore` fonctionne comme `.gitignore` mais pour Docker. Il
évite de copier des fichiers inutiles dans l'image.

**Exemple complet** :

```docker
# Contexte : Fichier .dockerignore pour optimiser le build
# Exclut les fichiers qui ne doivent pas être dans l'image

# Contrôle de version
.git/
.gitignore
.gitattributes

# Dépendances (seront réinstallées dans le conteneur)
node_modules/
vendor/

# Fichiers de configuration locaux
.env.local
.env.*.local
docker-compose.yml
docker-compose.*.yml

# Cache et fichiers générés
var/cache/
var/log/
.symfony/
public/build/
build/
dist/

# Tests
tests/
phpunit.xml.dist
.phpunit.result.cache

# IDE
.idea/
.vscode/
*.swp
*.swo
*~

# Documentation
README.md
docs/
*.md

# CI/CD
.github/
.gitlab-ci.yml

# OS
.DS_Store
Thumbs.db
```

**Impact sur la performance** :

```bash
# SANS .dockerignore : 500 Mo copiés
docker build -t myapp .

# AVEC .dockerignore : 50 Mo copiés
docker build -t myapp .
# ✓ 10x plus rapide !
```

### Sécurité des images

#### 1. Utiliser des images officielles

```docker
# Préférez toujours les images officielles
FROM php:8.2-fpm-alpine  # ✓ Image officielle maintenue
# plutôt que
FROM random-user/php     # ✗ Image non vérifiée
```

#### 2. Ne pas utiliser root

```docker
# Créer un utilisateur non-root
RUN addgroup -g 1000 appuser && \
    adduser -D -u 1000 -G appuser appuser

# Changer de propriétaire
RUN chown -R appuser:appuser /var/www/html

# Basculer sur cet utilisateur
USER appuser

# Toutes les commandes suivantes s'exécutent en tant qu'appuser
CMD ["php-fpm"]
```

> **Warning**
>
> Exécuter des conteneurs en tant que root est un risque de sécurité majeur.
> Si un attaquant compromet le conteneur, il a les privilèges root.

#### 3. Pas de secrets dans les layers

```docker
# MAUVAIS : le secret reste dans un layer
ARG SECRET_KEY=my-secret-key
RUN echo $SECRET_KEY > /app/config.txt
RUN rm /app/config.txt  # Trop tard ! Le secret est dans le layer précédent

# BON : utiliser des secrets au runtime
# Le secret est passé au démarrage, pas au build
```

#### 4. Scanner les vulnérabilités

```bash
# Avec Trivy (outil open-source)
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy image myapp:latest

# Avec Docker Scout (intégré à Docker Desktop)
docker scout cves myapp:latest
```

### Nommage et tags

**Convention de nommage** :

```
registry/namespace/repository:tag
```

**Exemples** :

```bash
# Docker Hub (par défaut)
nginx:alpine
php:8.2-fpm

# GitHub Container Registry
ghcr.io/username/myapp:latest
ghcr.io/username/myapp:v1.2.3

# Registry privé
registry.example.com/team/myapp:prod
```

**Stratégie de tags** :

```bash
# Tags descriptifs
myapp:latest          # Dernière version
myapp:v1.2.3          # Version spécifique (semantic versioning)
myapp:main            # Branche main
myapp:develop         # Branche develop
myapp:pr-123          # Pull request
myapp:abc123          # Commit SHA (traçabilité)

# Multi-tags recommandé
docker build -t myapp:latest -t myapp:v1.2.3 -t myapp:abc123 .
```

### Cleanup et maintenance

#### Nettoyer régulièrement

```bash
# Supprimer les conteneurs arrêtés
docker container prune

# Supprimer les images non utilisées
docker image prune -a

# Supprimer les volumes non utilisés
docker volume prune

# Supprimer les réseaux non utilisés
docker network prune

# TOUT nettoyer d'un coup (attention !)
docker system prune -a --volumes
```

#### Automatiser le cleanup

Script `cleanup-docker.sh` :

```bash
#!/bin/bash
# Contexte : Script de nettoyage Docker hebdomadaire

echo "🧹 Nettoyage Docker..."

# Arrêter les conteneurs non utilisés depuis 24h
docker container prune -f --filter "until=24h"

# Supprimer les images non tagées
docker image prune -f

# Supprimer les volumes non utilisés
docker volume prune -f

# Afficher l'espace récupéré
docker system df

echo "✅ Nettoyage terminé !"
```

Ajoutez-le en cron :

```bash
# Tous les dimanches à 3h du matin
0 3 * * 0 /path/to/cleanup-docker.sh
```

### Optimisation des performances

#### 1. Utiliser le BuildKit

```bash
# Activer BuildKit (plus rapide, meilleur cache)
export DOCKER_BUILDKIT=1
docker build -t myapp .

# Ou dans docker-compose.yml
export COMPOSE_DOCKER_CLI_BUILD=1
export DOCKER_BUILDKIT=1
docker-compose build
```

#### 2. Cache des dépendances

```docker
# ✓ Bon : copier d'abord les fichiers de dépendances
COPY composer.json composer.lock ./
RUN composer install
COPY . .

# ✗ Mauvais : tout copier d'abord
COPY . .
RUN composer install
```

#### 3. Layers partagés

Plusieurs images qui utilisent la même base partagent les layers :

```docker
# Image 1
FROM php:8.2-fpm-alpine  # Layer A (partagé)
RUN apk add git          # Layer B (partagé)
COPY app1.php .          # Layer C (unique)

# Image 2
FROM php:8.2-fpm-alpine  # Layer A (réutilisé !)
RUN apk add git          # Layer B (réutilisé !)
COPY app2.php .          # Layer D (unique)
```

### Documentation et README

**Exemple de README.md pour un projet Docker** :

````markdown
# Mon Application

## Prérequis

- Docker 20.10+
- Docker Compose 2.0+

## Démarrage rapide

```bash
# Cloner le projet
git clone https://github.com/user/myapp.git
cd myapp

# Copier le fichier d'environnement
cp .env.example .env

# Démarrer la stack
docker-compose up -d

# Installer les dépendances
docker-compose exec php composer install
docker-compose exec frontend npm install

# Lancer les migrations
docker-compose exec php php bin/console doctrine:migrations:migrate

# Accès
# - Frontend : http://localhost:3000
# - API : http://localhost:8000
# - MailHog : http://localhost:8025
```

## Commandes utiles

```bash
# Voir les logs
docker-compose logs -f

# Accéder au shell PHP
docker-compose exec php sh

# Exécuter les tests
docker-compose exec php php bin/phpunit

# Arrêter la stack
docker-compose down
```

## Troubleshooting

### Problème : Port déjà utilisé

```bash
# Changer le port dans docker-compose.yml
ports:
  - "8001:80"  # Au lieu de 8000
```

### Problème : Permissions

```bash
# Fixer les permissions
docker-compose exec php chown -R www-data:www-data var/
```
````

---

## Conclusion

Félicitations ! Vous maîtrisez maintenant Docker et Docker Compose, des
compétences essentielles pour tout développeur moderne.

### Ce que vous avez appris

Vous êtes désormais capable de :

**Comprendre la conteneurisation** : Vous savez ce qu'est une image, un
conteneur, comment ils fonctionnent et pourquoi c'est révolutionnaire pour
le développement.

**Créer des Dockerfile optimisés** : Vous pouvez construire des images
légères, sécurisées et performantes en utilisant les multi-stage builds et
les bonnes pratiques.

**Orchestrer des applications complexes** : Avec Docker Compose, vous gérez
facilement des stacks complètes (PHP, Nginx, PostgreSQL, Redis, React) comme
un chef d'orchestre.

**Gérer la persistance** : Vous maîtrisez les volumes et savez comment
persister vos données de manière fiable.

**Configurer par environnement** : Vous utilisez les variables d'environnement
pour adapter votre application selon le contexte (dev, staging, prod).

**Travailler efficacement** : Vous connaissez les commandes Docker essentielles
et les workflows de développement.

**Appliquer les bonnes pratiques** : Vous savez sécuriser vos images, optimiser
vos builds, et maintenir votre environnement Docker propre.

### Pourquoi c'est crucial pour votre carrière

Dans le monde professionnel, Docker est **partout** :
- 90% des entreprises tech utilisent Docker
- C'est un prérequis pour les architectures microservices
- C'est la base pour Kubernetes et l'orchestration cloud
- Cela facilite la collaboration en équipe
- Cela accélère le déploiement en production

Maîtriser Docker vous rend **immédiatement opérationnel** sur n'importe quel
projet moderne.

<!--

### Pour aller plus loin

**Ressources recommandées** :

- [Documentation officielle Docker](https://docs.docker.com/)
- [Docker Hub](https://hub.docker.com/) : explorez les images disponibles
- [Awesome Docker](https://github.com/veggiemonk/awesome-docker) : liste de
  ressources communautaires
- [Play with Docker](https://labs.play-with-docker.com/) : environnement
  d'entraînement en ligne

**Prochaines étapes** :

- **Module 4 : CI/CD avec GitHub Actions** pour automatiser vos builds Docker
- **Module 5 : Docker Swarm** pour l'orchestration en production
- **Kubernetes** : pour aller encore plus loin dans l'orchestration (hors
  programme, mais conseillé)
- **Docker Registry privé** : héberger vos propres images
- **Docker secrets** : gérer les secrets en production

**Projet pratique** :

Pour consolider vos acquis, essayez de dockeriser une application complète :
1. Backend Symfony avec plusieurs bundles
2. Frontend React avec routing
3. PostgreSQL avec données de test
4. Redis pour le cache
5. Elasticsearch pour la recherche (challenge !)
-->

---

## Questions techniques pour l'examen CDA

### Questions de compréhension

**Q1 : Quelle est la différence entre une image et un conteneur ?**

**Réponse** : Une image est un modèle immuable, comme une recette ou un
template. Elle contient le système de fichiers et la configuration. Un
conteneur est une instance en cours d'exécution créée à partir d'une image.
On peut créer plusieurs conteneurs à partir de la même image. Analogie :
l'image est le moule, le conteneur est le gâteau.

**Q2 : Pourquoi les conteneurs sont-ils plus légers que les machines virtuelles ?**

**Réponse** : Les conteneurs partagent le noyau (kernel) du système hôte,
alors que chaque machine virtuelle contient un système d'exploitation complet.
Un conteneur ne contient que l'application et ses dépendances (quelques Mo),
tandis qu'une VM contient un OS entier (plusieurs Go). De plus, les conteneurs
démarrent en secondes car ils n'ont pas besoin de booter un OS.

**Q3 : Qu'est-ce qu'un multi-stage build et pourquoi l'utiliser ?**

**Réponse** : Un multi-stage build utilise plusieurs étapes FROM dans un même
Dockerfile. Cela permet de séparer la phase de build (avec tous les outils de
compilation) de la phase de production (avec juste le nécessaire pour exécuter).
Pour React par exemple, le stage 1 compile avec Node.js, le stage 2 ne garde
que les fichiers compilés avec Nginx. Résultat : une image finale beaucoup
plus légère.

**Q4 : Quelle est la différence entre CMD et ENTRYPOINT ?**

**Réponse** :
- `CMD` définit la commande par défaut à exécuter, mais elle peut être
  surchargée avec `docker run image autre-commande`
- `ENTRYPOINT` définit l'exécutable principal qui sera toujours exécuté, et
  `CMD` devient alors les arguments par défaut
- Exemple : `ENTRYPOINT ["python"]` et `CMD ["app.py"]` → lance `python app.py`
  par défaut, mais on peut faire `docker run image script.py` pour lancer
  `python script.py`

**Q5 : À quoi sert un volume Docker ?**

**Réponse** : Un volume permet de persister les données au-delà de la vie d'un
conteneur. Par défaut, les conteneurs sont éphémères : si on les supprime,
toutes leurs données sont perdues. Les volumes sont stockés en dehors du
conteneur et survivent à sa suppression. Cas d'usage : base de données (pour
garder les données), code source en dev (pour le hot reload).

### Questions pratiques

**Q6 : Comment exposer un port depuis un conteneur vers la machine hôte ?**

**Réponse** :
```bash
docker run -p 8080:80 nginx
```
Le format est `-p port_hôte:port_conteneur`. Ici, le port 80 du conteneur est
accessible sur localhost:8080. On peut aussi laisser Docker choisir : `-p 80`
(port aléatoire sur l'hôte).

**Q7 : Dans un fichier docker-compose.yml, à quoi sert `depends_on` ?**

**Réponse** : `depends_on` indique l'ordre de démarrage des services. Si le
service A dépend du service B, Docker Compose démarrera B avant A. **Attention** :
cela ne garantit pas que B est prêt à accepter des connexions, seulement qu'il
est démarré. Pour attendre que B soit vraiment prêt, il faut utiliser
`healthcheck` ou un script d'attente.

**Q8 : Comment partager du code entre votre machine et un conteneur pour le
développement ?**

**Réponse** : En utilisant un bind mount dans docker-compose.yml :
```yaml
services:
  php:
    volumes:
      - ./backend:/var/www/html
```
Cela monte le dossier `./backend` de votre machine dans `/var/www/html` du
conteneur. Toute modification est immédiatement visible dans le conteneur
(hot reload).

**Q9 : Quelle est la différence entre un volume nommé et un bind mount ?**

**Réponse** :
- **Volume nommé** : géré par Docker, stocké dans un emplacement Docker
  (`/var/lib/docker/volumes/`). Recommandé pour la persistance de données
  (base de données). Exemple : `postgres-data:/var/lib/postgresql/data`
- **Bind mount** : monte un chemin spécifique de la machine hôte. Recommandé
  pour le développement (synchronisation du code). Exemple : `./src:/app`

**Q10 : Comment voir les logs d'un conteneur en temps réel ?**

**Réponse** :
```bash
docker logs -f nom-du-conteneur
# ou avec docker-compose
docker-compose logs -f nom-du-service
```
L'option `-f` (follow) affiche les logs en continu comme `tail -f`.

### Questions d'optimisation

**Q11 : Pourquoi copier composer.json avant le code complet dans un Dockerfile ?**

**Réponse** : C'est une optimisation du cache Docker. Chaque instruction crée
une layer. Si vous copiez d'abord `composer.json` et faites `composer install`,
cette layer sera mise en cache. Quand vous modifiez votre code, Docker
réutilise la layer des dépendances sans tout réinstaller. Si vous copiez tout
le code d'un coup, chaque modification invalide le cache et force à réinstaller
toutes les dépendances.

**Q12 : À quoi sert le fichier .dockerignore ?**

**Réponse** : Le `.dockerignore` fonctionne comme `.gitignore` : il liste les
fichiers à ne pas copier dans l'image. Cela évite de copier `node_modules/`,
`.git/`, les fichiers de cache, etc. Bénéfices :
- Build plus rapide (moins de fichiers à transférer)
- Image plus légère
- Pas de fuite de données sensibles (.env.local)

**Q13 : Que signifie l'instruction `--no-cache` dans `apk add --no-cache git` ?**

**Réponse** : Dans Alpine Linux, `--no-cache` évite de stocker le cache des
paquets APK après l'installation. Cela réduit la taille de l'image car le cache
n'est pas conservé dans la layer. C'est équivalent à faire :
```docker
RUN apk add git && rm -rf /var/cache/apk/*
```
mais en une seule commande.

### Questions de sécurité

**Q14 : Pourquoi ne doit-on pas exécuter un conteneur en tant que root ?**

**Réponse** : Si un attaquant compromet l'application dans le conteneur et que
le conteneur tourne en root, l'attaquant a des privilèges root sur le système.
Même si l'isolation Docker limite les dégâts, c'est un risque inutile. Bonne
pratique : créer un utilisateur non-privilégié (USER appuser) dans le Dockerfile.

**Q15 : Pourquoi ne faut-il jamais mettre de secrets (mots de passe, clés API)
dans un Dockerfile ?**

**Réponse** : Le Dockerfile et les images sont souvent partagés (Docker Hub,
registry d'équipe). De plus, chaque instruction crée une layer permanente dans
l'image. Même si vous supprimez le secret dans une instruction suivante, il
reste accessible dans les layers précédents. Solutions : variables d'environnement
au runtime, Docker secrets, ou gestionnaires de secrets (Vault).

### Questions avancées

**Q16 : Comment gérer plusieurs environnements (dev, staging, prod) avec Docker
Compose ?**

**Réponse** : Utiliser plusieurs fichiers de composition :
```bash
# Fichier de base
docker-compose.yml

# Surcharges par environnement
docker-compose.dev.yml
docker-compose.prod.yml

# Utilisation
docker-compose -f docker-compose.yml -f docker-compose.dev.yml up
```
Les fichiers s'empilent : le fichier de surcharge peut modifier ou ajouter
des services.

**Q17 : Dans Docker Compose, comment les services communiquent-ils entre eux ?**

**Réponse** : Docker Compose crée un réseau par défaut où chaque service est
accessible par son nom. Si vous avez un service `postgres` et un service `php`,
depuis PHP vous pouvez faire :
```
DATABASE_URL=postgresql://user:pass@postgres:5432/myapp
```
`postgres` est résolu automatiquement vers l'IP du conteneur grâce au DNS interne
de Docker.

**Q18 : Qu'est-ce qu'un healthcheck et pourquoi l'utiliser ?**

**Réponse** : Un healthcheck est une commande exécutée périodiquement pour
vérifier que le service est en bonne santé. Exemple pour PostgreSQL :
```yaml
healthcheck:
  test: ["CMD-SHELL", "pg_isready -U postgres"]
  interval: 10s
  timeout: 5s
  retries: 5
```
Si le healthcheck échoue, Docker marque le conteneur comme "unhealthy". Cela
permet à d'autres services d'attendre que PostgreSQL soit vraiment prêt, pas
juste démarré.

**Q19 : Comment limiter les ressources (CPU, mémoire) d'un conteneur ?**

**Réponse** : Dans docker-compose.yml :
```yaml
services:
  php:
    deploy:
      resources:
        limits:
          cpus: '0.5'    # Maximum 50% d'un CPU
          memory: 512M   # Maximum 512 Mo de RAM
        reservations:
          cpus: '0.25'
          memory: 256M
```
Cela évite qu'un conteneur monopolise toutes les ressources de la machine.

**Q20 : Quelle est la différence entre `docker-compose up` et
`docker-compose run` ?**

**Réponse** :
- `docker-compose up` démarre **tous** les services (ou ceux spécifiés) et
  les laisse tourner. C'est pour lancer votre stack complète.
- `docker-compose run` exécute une commande dans un **nouveau** conteneur
  basé sur un service, puis s'arrête. Exemple :
  `docker-compose run php composer install`. C'est pour des commandes
  ponctuelles.