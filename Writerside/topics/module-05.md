# Orchestration avec Docker Swarm

## Objectifs pédagogiques

À l'issue de ce module, vous serez capable de :

- Comprendre les principes de l'orchestration de conteneurs
- Initialiser et gérer un cluster Docker Swarm multi-nœuds
- Déployer et mettre à l'échelle des applications conteneurisées
- Configurer le load balancing et la haute disponibilité
- Gérer les secrets et configurations de manière sécurisée
- Monitorer et maintenir un cluster en production
- Comparer Docker Swarm et Kubernetes pour choisir la solution adaptée

## Introduction : Pourquoi l'orchestration ?

Imaginez que vous gérez un restaurant. Au début, vous êtes seul en cuisine : vous prenez les commandes, préparez les
plats, servez les clients. Cela fonctionne tant que vous n'avez que quelques tables. Mais que se passe-t-il quand le
restaurant devient populaire ?

Vous embauchez du personnel : des cuisiniers, des serveurs, un maître d'hôtel qui coordonne tout. Ce dernier répartit
les tâches, remplace un cuisinier absent, augmente les effectifs aux heures de pointe. C'est exactement le rôle d'un
orchestrateur de conteneurs.

**Sans orchestration**, vous gérez manuellement chaque conteneur :

- Vous démarrez les conteneurs un par un sur différents serveurs
- Si un conteneur plante, vous devez le redémarrer manuellement
- Pour gérer la charge, vous ajoutez manuellement des instances
- Le load balancing nécessite une configuration externe complexe

**Avec orchestration**, le système se gère automatiquement :

- Déploiement déclaratif : vous décrivez l'état souhaité
- Auto-healing : redémarrage automatique des conteneurs défaillants
- Scaling automatique selon la charge
- Load balancing intégré
- Mises à jour sans interruption de service

L'orchestration transforme votre infrastructure en un système résilient et auto-géré, vous permettant de vous concentrer
sur votre application plutôt que sur la gestion des serveurs.

## Notions abordées et compétences REAC

Ce module couvre les notions suivantes :

| Notion                      | Description                                              | Compétence REAC                                        |
|-----------------------------|----------------------------------------------------------|--------------------------------------------------------|
| Orchestration de conteneurs | Gestion automatisée de conteneurs à grande échelle       | C6 - Développer les composants d'accès aux données     |
| Haute disponibilité         | Architecture résiliente sans point de défaillance unique | C9 - Préparer l'application pour la mise en production |
| Load balancing              | Répartition automatique de la charge                     | C9 - Préparer l'application pour la mise en production |
| Service discovery           | Découverte automatique des services                      | C8 - Réaliser les tests applicatifs                    |
| Déploiement continu         | Stratégies de mise à jour sans interruption              | C9 - Préparer l'application pour la mise en production |
| Gestion des secrets         | Sécurisation des données sensibles                       | C9 - Préparer l'application pour la mise en production |
| Monitoring distribué        | Surveillance d'un système multi-nœuds                    | C8 - Réaliser les tests applicatifs                    |

---

## 5.1 Introduction à l'orchestration

### Le problème à résoudre

Vous venez de conteneuriser votre application avec Docker et Docker Compose. Tout fonctionne parfaitement en local et
même sur votre serveur de développement. Mais le jour J arrive : vous devez déployer en production.

Soudain, de nouvelles questions émergent :

- **"Que se passe-t-il si mon serveur tombe en panne ?"** Toute l'application s'arrête.
- **"Comment gérer 10 000 utilisateurs simultanés ?"** Un seul serveur ne suffira pas.
- **"Comment mettre à jour sans interruption ?"** Arrêter Docker Compose signifie un downtime.
- **"Comment distribuer mes services sur plusieurs machines ?"** Docker Compose ne gère qu'une seule machine.

C'est là qu'intervient l'**orchestration**.

### Qu'est-ce que l'orchestration ?

L'orchestration, c'est comme diriger un orchestre symphonique. Le chef d'orchestre ne joue pas lui-même des instruments,
mais il :

- Coordonne tous les musiciens
- Assure que chacun joue sa partition au bon moment
- Remplace un musicien absent
- Adapte le tempo selon les besoins

Un orchestrateur de conteneurs fait de même avec vos applications :

- Il coordonne les conteneurs sur plusieurs serveurs
- Il assure que le bon nombre d'instances tourne
- Il remplace automatiquement les conteneurs défaillants
- Il adapte l'échelle selon la charge

### Problématiques résolues par l'orchestration

#### 1. Haute disponibilité (High Availability)

> "Vous ne voulez jamais mettre tous vos œufs dans le même panier."

Si vous hébergez tout sur un seul serveur, une panne matérielle = application complètement indisponible. L'orchestration
distribue vos services sur plusieurs machines.

```plantuml
@startuml
!define RECTANGLE class

skinparam rectangle {
    BackgroundColor<<server>> LightBlue
    BackgroundColor<<container>> LightGreen
    BorderColor Black
}

rectangle "Sans orchestration" {
    rectangle "Serveur unique" <<server>> {
        rectangle "App" <<container>>
        rectangle "DB" <<container>>
        rectangle "Redis" <<container>>
    }
    note bottom: Un serveur tombe = tout s'arrête
}

rectangle "Avec orchestration" {
    rectangle "Serveur 1" <<server>> {
        rectangle "App (réplica 1)" <<container>>
        rectangle "DB primary" <<container>>
    }
    rectangle "Serveur 2" <<server>> {
        rectangle "App (réplica 2)" <<container>>
        rectangle "Redis" <<container>>
    }
    rectangle "Serveur 3" <<server>> {
        rectangle "App (réplica 3)" <<container>>
        rectangle "DB replica" <<container>>
    }
    note bottom: Un serveur tombe = les autres prennent le relais
}
@enduml
```

#### 2. Scalabilité automatique

Imaginez un site e-commerce : trafic normal en semaine, pic énorme pendant les soldes. L'orchestration permet de :

- Définir le nombre minimum et maximum de réplicas
- Augmenter automatiquement les instances pendant les pics
- Réduire les ressources quand le trafic diminue

#### 3. Load balancing automatique

> "Ne faites pas porter tout le poids à une seule personne."

L'orchestrateur distribue intelligemment les requêtes entre toutes les instances disponibles, sans configuration externe
complexe.

#### 4. Auto-healing (auto-guérison)

Un conteneur plante ? L'orchestrateur le détecte et le redémarre automatiquement. Un serveur entier tombe ? Les
conteneurs sont redéployés sur les serveurs restants.

#### 5. Déploiements sans interruption

L'orchestration permet des stratégies de déploiement avancées :

- **Rolling update** : mise à jour progressive instance par instance
- **Blue-Green** : deux environnements, bascule instantanée
- **Canary** : déploiement progressif avec validation

### Comparaison Swarm vs Kubernetes

#### Docker Swarm

**Avantages :**

- Intégré nativement à Docker (pas d'installation supplémentaire)
- Courbe d'apprentissage douce
- Configuration simple et intuitive
- Parfait pour PME et projets de taille moyenne
- Même fichier docker-compose.yml (avec extensions)

**Inconvénients :**

- Écosystème plus limité
- Moins de fonctionnalités avancées
- Communauté plus petite

**Cas d'usage idéaux :**

- Équipes déjà familières avec Docker
- Applications de taille petite à moyenne (< 100 conteneurs)
- Besoin de simplicité
- Infrastructure on-premise

#### Kubernetes (aperçu)

**Avantages :**

- Standard de l'industrie
- Écosystème très riche
- Fonctionnalités avancées (autoscaling, network policies, etc.)
- Support natif par tous les cloud providers

**Inconvénients :**

- Courbe d'apprentissage très raide
- Configuration complexe (YAML verbeux)
- Overhead important pour petits projets

**Cas d'usage idéaux :**

- Grandes entreprises
- Applications complexes et distribuées
- Multi-cloud
- Équipe DevOps dédiée

### Architecture Docker Swarm

```mermaid
graph TB
    subgraph "Cluster Swarm"
        subgraph "Manager Nodes"
            M1[Manager 1<br/>Leader]
            M2[Manager 2]
            M3[Manager 3]
        end

        subgraph "Worker Nodes"
            W1[Worker 1]
            W2[Worker 2]
            W3[Worker 3]
        end

        M1 -. Raft consensus .-> M2
        M2 -. Raft consensus .-> M3
        M3 -. Raft consensus .-> M1
        M1 -->|Orchestrate| W1
        M1 -->|Orchestrate| W2
        M1 -->|Orchestrate| W3
    end

    User[Utilisateur] -->|Deploy stack| M1
    style M1 fill: #f9d71c
    style M2 fill: #fef3a4
    style M3 fill: #fef3a4
    style W1 fill: #b3d9ff
    style W2 fill: #b3d9ff
    style W3 fill: #b3d9ff
```

**Composants clés :**

- **Manager nodes** : cerveau du cluster
    - Gèrent l'état du cluster
    - Orchestrent les tâches
    - Élisent un leader (via algorithme Raft)
    - Minimum recommandé : 3 (pour tolérer 1 panne)

- **Worker nodes** : muscles du cluster
    - Exécutent les conteneurs
    - Rapportent leur état aux managers
    - Peuvent être promus managers

- **Services** : définition déclarative d'une application
    - Nombre de réplicas souhaité
    - Image à utiliser
    - Contraintes de placement

- **Tasks** : instanciation d'un service
    - Unité d'exécution (conteneur + config)

### Quand utiliser Docker Swarm ?

Choisissez Swarm si :

- Vous connaissez déjà Docker
- Vous avez une équipe < 10 personnes
- Votre application a < 50 services
- Vous privilégiez la simplicité
- Vous déployez on-premise ou sur VPS

Considérez Kubernetes si :

- Vous avez une équipe DevOps dédiée
- Votre application est très complexe
- Vous ciblez le multi-cloud
- Vous avez besoin de fonctionnalités très avancées

> **Notre conseil :** Pour la plupart des projets, Swarm suffit largement et vous fera gagner un temps précieux. Ne
> tombez pas dans le piège du "il faut absolument Kubernetes" si vous n'en avez pas réellement besoin.

---

## 5.2 Initialisation d'un cluster Swarm

### Préparation : Simulation avec Multipass

Avant de déployer en production, nous allons créer un environnement de test réaliste avec **Multipass**, un outil de
Canonical qui permet de créer facilement des machines virtuelles Ubuntu légères.

> **Analogie :** Multipass, c'est comme un simulateur de vol pour pilotes. Vous pouvez vous entraîner, faire des
> erreurs, tout casser et recommencer sans risque ni coût. En production, vous n'aurez pas ce luxe.

#### Installation de Multipass

```bash
# macOS
brew install multipass

# Linux (snap)
sudo snap install multipass

# Windows
# Télécharger depuis https://multipass.run/
```

#### Création des machines virtuelles

Nous allons créer un cluster de 5 machines :

- 3 managers (haute disponibilité)
- 2 workers

```bash
# Créer le premier manager (leader)
multipass launch --name manager1 \
  --cpus 2 \
  --memory 2G \
  --disk 10G

# Créer les autres managers
multipass launch --name manager2 \
  --cpus 2 \
  --memory 2G \
  --disk 10G

multipass launch --name manager3 \
  --cpus 2 \
  --memory 2G \
  --disk 10G

# Créer les workers
multipass launch --name worker1 \
  --cpus 2 \
  --memory 2G \
  --disk 10G

multipass launch --name worker2 \
  --cpus 2 \
  --memory 2G \
  --disk 10G
```

**Contexte :** Ces commandes créent 5 VMs Ubuntu avec :

- 2 CPUs chacune (suffisant pour nos tests)
- 2 GB de RAM (minimum pour Docker Swarm)
- 10 GB d'espace disque

```bash
# Vérifier que toutes les VMs sont actives
multipass list
```

Vous devriez voir :

```
Name                    State             IPv4             Image
manager1                Running           192.168.64.2     Ubuntu 22.04 LTS
manager2                Running           192.168.64.3     Ubuntu 22.04 LTS
manager3                Running           192.168.64.4     Ubuntu 22.04 LTS
worker1                 Running           192.168.64.5     Ubuntu 22.04 LTS
worker2                 Running           192.168.64.6     Ubuntu 22.04 LTS
```

#### Installation de Docker sur chaque machine

Créons un script d'installation Docker :

```bash
cat > install-docker.sh << 'EOF'
#!/bin/bash
# Script d'installation automatique de Docker

# Mise à jour des paquets
sudo apt-get update

# Installation des dépendances
sudo apt-get install -y \
    ca-certificates \
    curl \
    gnupg \
    lsb-release

# Ajout de la clé GPG Docker
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# Ajout du repository Docker
echo \
  "deb [arch=$(dpkg --print-architecture) \
  signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Installation de Docker
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io

# Ajout de l'utilisateur au groupe docker
sudo usermod -aG docker ubuntu

echo "Docker installé avec succès!"
EOF

chmod +x install-docker.sh
```

**Contexte du script :**

- Met à jour le système
- Installe les certificats pour sécuriser le téléchargement
- Ajoute le repository officiel Docker (garantit la dernière version)
- Installe Docker Engine
- Ajoute l'utilisateur `ubuntu` au groupe `docker` (évite d'utiliser sudo)

Exécution sur toutes les machines :

```bash
# Fonction helper pour exécuter sur toutes les VMs
for vm in manager1 manager2 manager3 worker1 worker2; do
  echo "Installation Docker sur $vm..."
  multipass transfer install-docker.sh $vm:/home/ubuntu/
  multipass exec $vm -- bash /home/ubuntu/install-docker.sh
done
```

Vérification :

```bash
# Vérifier sur le premier manager
multipass exec manager1 -- docker --version
# Devrait afficher : Docker version 24.x.x, build...
```

### Initialisation du mode Swarm

#### Premier manager (leader)

```bash
# Se connecter au manager1
multipass shell manager1
```

Dans la VM :

```bash
# Obtenir l'IP de la machine
MANAGER_IP=$(hostname -I | awk '{print $1}')
echo "IP du manager: $MANAGER_IP"

# Initialiser Swarm
docker swarm init --advertise-addr $MANAGER_IP
```

**Contexte de la commande :**

- `swarm init` : transforme un Docker standalone en nœud Swarm
- `--advertise-addr` : IP que les autres nœuds utiliseront pour communiquer
- Important : utilisez l'IP interne, pas 127.0.0.1

Vous verrez un message similaire à :

```
Swarm initialized: current node (xpto123abc) is now a manager.

To add a worker to this swarm, run the following command:

    docker swarm join --token SWMTKN-1-xxxxx \
    192.168.64.2:2377

To add a manager to this swarm, run 'docker swarm join-token manager'
and follow the instructions.
```

**Important :** Sauvegardez ces tokens ! Ils servent à authentifier les nouveaux nœuds.

```bash
# Obtenir le token pour ajouter des managers
docker swarm join-token manager

# Obtenir le token pour ajouter des workers
docker swarm join-token worker
```

#### Ajout des autres managers

Depuis votre machine locale :

```bash
# Récupérer le token manager
MANAGER_TOKEN=$(multipass exec manager1 -- \
  docker swarm join-token manager -q)

MANAGER_IP=$(multipass exec manager1 -- \
  hostname -I | awk '{print $1}')

# Ajouter manager2
multipass exec manager2 -- \
  docker swarm join --token $MANAGER_TOKEN \
  $MANAGER_IP:2377

# Ajouter manager3
multipass exec manager3 -- \
  docker swarm join --token $MANAGER_TOKEN \
  $MANAGER_IP:2377
```

**Contexte :**

- Le port `2377` est le port de gestion Swarm
- Les managers se synchronisent via le protocole Raft
- Avec 3 managers, le cluster tolère la perte d'1 manager

#### Ajout des workers

```bash
# Récupérer le token worker
WORKER_TOKEN=$(multipass exec manager1 -- \
  docker swarm join-token worker -q)

# Ajouter worker1
multipass exec worker1 -- \
  docker swarm join --token $WORKER_TOKEN \
  $MANAGER_IP:2377

# Ajouter worker2
multipass exec worker2 -- \
  docker swarm join --token $WORKER_TOKEN \
  $MANAGER_IP:2377
```

### Vérification du cluster

```bash
# Se connecter au manager1
multipass shell manager1

# Lister tous les nœuds
docker node ls
```

Résultat attendu :

```
ID               HOSTNAME    STATUS   AVAILABILITY   MANAGER STATUS
abc123 *         manager1    Ready    Active         Leader
def456           manager2    Ready    Active         Reachable
ghi789           manager3    Ready    Active         Reachable
jkl012           worker1     Ready    Active         
mno345           worker2     Ready    Active
```

**Lecture du tableau :**

- `*` : nœud actuel (où vous êtes connecté)
- `STATUS` : Ready = opérationnel
- `AVAILABILITY` : Active = peut recevoir des tâches
- `MANAGER STATUS` : Leader = manager actif, Reachable = managers de secours

```mermaid
graph LR
    subgraph "Cluster Swarm - État actuel"
        M1[Manager 1<br/>LEADER<br/>192.168.64.2]
        M2[Manager 2<br/>REACHABLE<br/>192.168.64.3]
        M3[Manager 3<br/>REACHABLE<br/>192.168.64.4]
        W1[Worker 1<br/>192.168.64.5]
        W2[Worker 2<br/>192.168.64.6]
    end

    style M1 fill: #f9d71c, stroke: #333, stroke-width: 3px
    style M2 fill: #fef3a4
    style M3 fill: #fef3a4
    style W1 fill: #b3d9ff
    style W2 fill: #b3d9ff
```

### Haute disponibilité des managers

> **Question clé :** Pourquoi 3 managers et pas 2 ou 4 ?

La réponse est dans l'algorithme **Raft**, utilisé pour le consensus :

```plantuml
@startuml
skinparam backgroundColor transparent

rectangle "Scénarios de pannes" {
    
    rectangle "3 managers" as config3 {
        rectangle "Tous OK" as s1 {
            agent "M1" as m11
            agent "M2" as m12
            agent "M3" as m13
        }
        rectangle "1 panne" as s2 {
            agent "M1" as m21 #LightGray
            agent "M2" as m22
            agent "M3" as m23
        }
        note bottom of s2: Cluster opérationnel\n(majorité = 2/3)
        
        rectangle "2 pannes" as s3 {
            agent "M1" as m31 #LightGray
            agent "M2" as m32 #LightGray
            agent "M3" as m33
        }
        note bottom of s3: Cluster non opérationnel\n(pas de majorité)
    }
}
@enduml
```

**Règle Raft :** Pour fonctionner, le cluster a besoin de (N/2) + 1 nœuds actifs.

| Nombre de managers | Tolère   | Majorité nécessaire |
|--------------------|----------|---------------------|
| 1                  | 0 panne  | 1                   |
| 2                  | 0 panne  | 2 (inutile !)       |
| 3                  | 1 panne  | 2                   |
| 5                  | 2 pannes | 3                   |
| 7                  | 3 pannes | 4                   |

**Recommandation :** 3 managers pour la plupart des cas, 5 pour les environnements critiques.

### Gestion des nœuds

```bash
# Voir les détails d'un nœud
docker node inspect manager1

# Promouvoir un worker en manager
docker node promote worker1

# Rétrograder un manager en worker
docker node demote manager1

# Retirer un nœud du cluster (drain)
docker node update --availability drain worker2
```

**Contexte de `drain` :**

- Les tâches existantes sont migrées vers d'autres nœuds
- Le nœud n'accepte plus de nouvelles tâches
- Utile avant maintenance

```bash
# Réactiver un nœud
docker node update --availability active worker2

# Retirer complètement un nœud
# D'abord sur le nœud lui-même :
multipass exec worker2 -- docker swarm leave

# Puis sur le manager pour nettoyer :
docker node rm worker2
```

---

## 5.3 Services et stacks

### Concepts : Services vs Tasks

> **Analogie :** Un service est comme une recette de cuisine, et les tasks sont les plats cuisinés.

- **Service** : déclaration d'intention ("je veux 3 instances de nginx")
- **Task** : exécution concrète (un conteneur nginx qui tourne sur worker1)

```mermaid
graph TB
    Service[Service: web<br/>3 réplicas]
    Service --> T1[Task 1<br/>worker1<br/>nginx:latest]
    Service --> T2[Task 2<br/>worker2<br/>nginx:latest]
    Service --> T3[Task 3<br/>manager2<br/>nginx:latest]
    style Service fill: #f9d71c
    style T1 fill: #b3d9ff
    style T2 fill: #b3d9ff
    style T3 fill: #b3d9ff
```

### Création de services

#### Service simple

```bash
# Créer un service nginx avec 3 réplicas
docker service create \
  --name web \
  --replicas 3 \
  --publish 80:80 \
  nginx:latest
```

**Contexte de la commande :**

- `--name web` : nom du service
- `--replicas 3` : 3 instances du conteneur
- `--publish 80:80` : expose le port 80 sur tous les nœuds
- `nginx:latest` : image Docker à utiliser

```bash
# Lister les services
docker service ls

# Voir les détails d'un service
docker service ps web
```

Résultat de `docker service ps web` :

```
ID      NAME    IMAGE          NODE      DESIRED STATE  CURRENT STATE
abc1    web.1   nginx:latest   worker1   Running        Running 1 minute
def2    web.2   nginx:latest   manager2  Running        Running 1 minute
ghi3    web.3   nginx:latest   worker2   Running        Running 1 minute
```

#### Réplication et scaling

```bash
# Augmenter le nombre de réplicas
docker service scale web=5

# Réduire le nombre de réplicas
docker service scale web=2
```

**Ce qui se passe :**

- Swarm crée/détruit automatiquement des tasks
- Les nouveaux conteneurs sont distribués intelligemment
- Le load balancing s'ajuste automatiquement

```bash
# Scaling avec plusieurs services
docker service scale web=5 api=3
```

#### Service avec contraintes de placement

```bash
# Service qui ne tourne que sur les workers
docker service create \
  --name app \
  --constraint 'node.role==worker' \
  --replicas 2 \
  myapp:latest

# Service qui ne tourne que sur les managers
docker service create \
  --name monitoring \
  --constraint 'node.role==manager' \
  --replicas 1 \
  prometheus:latest

# Service sur un nœud spécifique (par label)
docker node update --label-add type=database manager1

docker service create \
  --name postgres \
  --constraint 'node.labels.type==database' \
  --replicas 1 \
  postgres:15
```

**Contexte des contraintes :**

- Évitez de surcharger les managers avec des applications
- Gardez les managers pour l'orchestration
- Utilisez les labels pour organiser logiquement vos nœuds

### Stacks : composition de services

Une **stack** est l'équivalent Swarm de Docker Compose : plusieurs services définis dans un fichier YAML.

> **Analogie :** Si un service est une recette, une stack est un menu complet.

#### Fichier docker-stack.yml

Créons une stack complète pour notre application Symfony + React :

```yaml
# docker-stack.yml
version: '3.8'

services:
  # Base de données PostgreSQL
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: app_db
      POSTGRES_USER: app_user
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - backend
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.labels.type == database
      restart_policy:
        condition: on-failure
        delay: 5s
        max_attempts: 3

  # Cache Redis
  redis:
    image: redis:7-alpine
    networks:
      - backend
    deploy:
      replicas: 1
      resources:
        limits:
          cpus: '0.5'
          memory: 512M

  # Backend Symfony
  symfony:
    image: myregistry.com/symfony-app:latest
    environment:
      DATABASE_URL: >-
        postgresql://app_user:password@postgres:5432/app_db
      REDIS_URL: redis://redis:6379
      APP_ENV: production
    secrets:
      - db_password
      - app_secret
    networks:
      - backend
      - frontend
    deploy:
      replicas: 3
      update_config:
        parallelism: 1
        delay: 10s
        order: start-first
      restart_policy:
        condition: any
        delay: 5s
      placement:
        constraints:
          - node.role == worker

  # Frontend React
  react:
    image: myregistry.com/react-app:latest
    environment:
      REACT_APP_API_URL: http://symfony:8000
    networks:
      - frontend
    deploy:
      replicas: 2
      update_config:
        parallelism: 1
        delay: 5s

  # Reverse proxy Nginx
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    configs:
      - source: nginx_config
        target: /etc/nginx/nginx.conf
    networks:
      - frontend
    deploy:
      replicas: 2
      placement:
        constraints:
          - node.role == worker

networks:
  frontend:
    driver: overlay
  backend:
    driver: overlay

volumes:
  postgres_data:
    driver: local

secrets:
  db_password:
    external: true
  app_secret:
    external: true

configs:
  nginx_config:
    external: true
```

**Contexte des sections :**

- **deploy** : configuration spécifique Swarm (n'existe pas dans docker-compose.yml standard)
- **replicas** : nombre d'instances souhaitées
- **update_config** : stratégie de mise à jour
    - `parallelism: 1` : met à jour 1 conteneur à la fois
    - `delay: 10s` : attend 10s entre chaque mise à jour
    - `order: start-first` : démarre le nouveau avant d'arrêter l'ancien
- **resources** : limites CPU et mémoire
- **placement** : contraintes de placement
- **networks overlay** : réseau qui traverse tous les nœuds

#### Déploiement de la stack

```bash
# Créer les secrets d'abord
echo "myStrongPassword123" | \
  docker secret create db_password -

echo "myAppSecret456" | \
  docker secret create app_secret -

# Créer la config nginx
docker config create nginx_config ./nginx.conf

# Déployer la stack
docker stack deploy -c docker-stack.yml myapp
```

**Contexte :**

- `docker stack deploy` : déploie tous les services définis
- `-c docker-stack.yml` : fichier de configuration
- `myapp` : nom de la stack (préfixe tous les services)

```bash
# Vérifier le déploiement
docker stack ps myapp

# Lister les services de la stack
docker stack services myapp

# Voir les logs d'un service
docker service logs myapp_symfony
```

### Updates et rollbacks

#### Rolling update

```bash
# Mettre à jour l'image d'un service
docker service update \
  --image myregistry.com/symfony-app:v2.0 \
  myapp_symfony
```

**Ce qui se passe :**

1. Swarm démarre un nouveau conteneur avec v2.0
2. Attend que le conteneur soit "healthy"
3. Arrête un ancien conteneur v1.0
4. Répète jusqu'à ce que tous les conteneurs soient à jour

```mermaid
sequenceDiagram
    participant Swarm
    participant Old1 as Container v1.0#1
    participant Old2 as Container v1.0#2
    participant Old3 as Container v1.0#3
    participant New1 as Container v2.0#1
    participant New2 as Container v2.0#2
    participant New3 as Container v2.0#3
    Swarm ->> New1: Start
    New1 -->> Swarm: Ready
    Swarm ->> Old1: Stop
    Note over Swarm: Wait 10s (delay)
    Swarm ->> New2: Start
    New2 -->> Swarm: Ready
    Swarm ->> Old2: Stop
    Note over Swarm: Wait 10s
    Swarm ->> New3: Start
    New3 -->> Swarm: Ready
    Swarm ->> Old3: Stop
```

#### Rollback

```bash
# Revenir à la version précédente
docker service rollback myapp_symfony

# Rollback automatique si échec
docker service update \
  --image myregistry.com/symfony-app:v2.0 \
  --update-failure-action rollback \
  --update-max-failure-ratio 0.3 \
  myapp_symfony
```

**Contexte :**

- `--update-failure-action rollback` : rollback automatique
- `--update-max-failure-ratio 0.3` : rollback si > 30% des conteneurs échouent

### Suppression

```bash
# Supprimer une stack complète
docker stack rm myapp

# Supprimer un service individuel
docker service rm myapp_symfony
```

---

## 5.4 Configuration de la stack applicative

### Adaptation pour notre application

Reprenons notre stack Symfony + React et optimisons-la pour la production.

#### Structure complète

```yaml
# docker-stack-production.yml
version: '3.8'

services:
  # PostgreSQL avec réplication
  postgres-primary:
    image: postgres:15
    environment:
      POSTGRES_DB: app_db
      POSTGRES_USER: app_user
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
      POSTGRES_REPLICATION_MODE: master
      POSTGRES_REPLICATION_USER: replicator
      POSTGRES_REPLICATION_PASSWORD_FILE: >-
        /run/secrets/replication_password
    secrets:
      - db_password
      - replication_password
    volumes:
      - postgres_primary_data:/var/lib/postgresql/data
    networks:
      - database
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.labels.database == primary
      resources:
        limits:
          cpus: '2'
          memory: 4G
        reservations:
          cpus: '1'
          memory: 2G
      restart_policy:
        condition: any
        delay: 10s
        max_attempts: 5
        window: 120s

  postgres-replica:
    image: postgres:15
    environment:
      POSTGRES_REPLICATION_MODE: slave
      POSTGRES_MASTER_SERVICE: postgres-primary
      POSTGRES_REPLICATION_USER: replicator
      POSTGRES_REPLICATION_PASSWORD_FILE: >-
        /run/secrets/replication_password
    secrets:
      - replication_password
    volumes:
      - postgres_replica_data:/var/lib/postgresql/data
    networks:
      - database
    deploy:
      replicas: 1
      placement:
        constraints:
          - node.labels.database == replica
      resources:
        limits:
          cpus: '2'
          memory: 4G

  # Redis pour cache et sessions
  redis:
    image: redis:7-alpine
    command: >
      redis-server
      --requirepass ${REDIS_PASSWORD}
      --maxmemory 256mb
      --maxmemory-policy allkeys-lru
    networks:
      - backend
    deploy:
      replicas: 1
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 256M

  # Backend Symfony
  symfony:
    image: ${REGISTRY}/symfony-app:${VERSION:-latest}
    environment:
      APP_ENV: prod
      APP_SECRET_FILE: /run/secrets/app_secret
      DATABASE_URL: >-
        postgresql://app_user:password@postgres-primary:5432/app_db
      DATABASE_REPLICA_URL: >-
        postgresql://app_user:password@postgres-replica:5432/app_db
      REDIS_URL: redis://:${REDIS_PASSWORD}@redis:6379
      MERCURE_URL: http://mercure:80/.well-known/mercure
      MERCURE_PUBLIC_URL: https://mercure.example.com/.well-known/mercure
      MERCURE_JWT_SECRET_FILE: /run/secrets/mercure_jwt
      CORS_ALLOW_ORIGIN: https://example.com
    secrets:
      - app_secret
      - db_password
      - mercure_jwt
    networks:
      - backend
      - database
      - frontend
    deploy:
      replicas: 5
      update_config:
        parallelism: 2
        delay: 15s
        failure_action: rollback
        monitor: 30s
        order: start-first
      rollback_config:
        parallelism: 2
        delay: 5s
      restart_policy:
        condition: any
        delay: 5s
        max_attempts: 3
        window: 120s
      placement:
        constraints:
          - node.role == worker
        preferences:
          - spread: node.labels.zone
      resources:
        limits:
          cpus: '1'
          memory: 1G
        reservations:
          cpus: '0.5'
          memory: 512M

  # Frontend React
  react:
    image: ${REGISTRY}/react-app:${VERSION:-latest}
    networks:
      - frontend
    deploy:
      replicas: 3
      update_config:
        parallelism: 1
        delay: 10s
        order: start-first
      placement:
        constraints:
          - node.role == worker
      resources:
        limits:
          cpus: '0.5'
          memory: 512M

  # Mercure pour temps réel
  mercure:
    image: dunglas/mercure:latest
    environment:
      SERVER_NAME: ':80'
      MERCURE_PUBLISHER_JWT_KEY_FILE: /run/secrets/mercure_jwt
      MERCURE_SUBSCRIBER_JWT_KEY_FILE: /run/secrets/mercure_jwt
      MERCURE_EXTRA_DIRECTIVES: |
        cors_origins https://example.com
    secrets:
      - mercure_jwt
    networks:
      - backend
      - frontend
    deploy:
      replicas: 2
      resources:
        limits:
          cpus: '0.5'
          memory: 512M

  # Nginx reverse proxy
  nginx:
    image: nginx:alpine
    ports:
      - target: 80
        published: 80
        protocol: tcp
        mode: host
      - target: 443
        published: 443
        protocol: tcp
        mode: host
    configs:
      - source: nginx_config
        target: /etc/nginx/nginx.conf
      - source: nginx_symfony
        target: /etc/nginx/conf.d/symfony.conf
    secrets:
      - source: ssl_cert
        target: /etc/nginx/ssl/cert.pem
      - source: ssl_key
        target: /etc/nginx/ssl/key.pem
    networks:
      - frontend
    deploy:
      replicas: 2
      placement:
        constraints:
          - node.role == worker
      resources:
        limits:
          cpus: '0.5'
          memory: 256M

networks:
  frontend:
    driver: overlay
    attachable: true
  backend:
    driver: overlay
    internal: false
  database:
    driver: overlay
    internal: true

volumes:
  postgres_primary_data:
    driver: local
  postgres_replica_data:
    driver: local

secrets:
  db_password:
    external: true
  replication_password:
    external: true
  app_secret:
    external: true
  mercure_jwt:
    external: true
  ssl_cert:
    external: true
  ssl_key:
    external: true

configs:
  nginx_config:
    external: true
  nginx_symfony:
    external: true
```

**Contexte des optimisations :**

1. **Réplication PostgreSQL** : haute disponibilité pour la base
2. **Spread placement** : distribue sur différentes zones
3. **Resource limits** : évite qu'un service monopolise les ressources
4. **Health checks** : Swarm détecte automatiquement les conteneurs défaillants
5. **Update/rollback config** : déploiements sécurisés
6. **Internal networks** : la database n'est pas accessible de l'extérieur

### Configuration des réplicas

```plantuml
@startuml
skinparam backgroundColor transparent

package "Cluster Swarm" {
    
    node "Manager 1\n(zone A)" {
        [Symfony #1]
        [React #1]
    }
    
    node "Worker 1\n(zone A)" {
        [Symfony #2]
        [Nginx #1]
        [PostgreSQL Primary]
    }
    
    node "Worker 2\n(zone B)" {
        [Symfony #3]
        [React #2]
        [Mercure #1]
    }
    
    node "Worker 3\n(zone B)" {
        [Symfony #4]
        [Nginx #2]
        [PostgreSQL Replica]
    }
    
    node "Worker 4\n(zone C)" {
        [Symfony #5]
        [React #3]
        [Mercure #2]
        [Redis]
    }
}

@enduml
```

**Logique de répartition :**

- Symfony : 5 réplicas (service le plus sollicité)
- React : 3 réplicas (contenu statique, moins de charge)
- Nginx : 2 réplicas (load balancer)
- Mercure : 2 réplicas (temps réel)
- PostgreSQL : 1 primary + 1 replica
- Redis : 1 réplica (cache, tolérant aux pannes)

### Variables d'environnement et fichier .env

```bash
# .env.production
REGISTRY=registry.example.com
VERSION=2.1.0
REDIS_PASSWORD=strongRedisPassword123
```

Déploiement :

```bash
# Charger les variables
export $(cat .env.production | xargs)

# Déployer avec substitution des variables
docker stack deploy \
  -c docker-stack-production.yml \
  --with-registry-auth \
  myapp
```

**Contexte de `--with-registry-auth` :**

- Transmet les credentials du registry Docker aux workers
- Nécessaire si vos images sont dans un registry privé

---

## 5.5 Réseaux et load balancing

### Overlay networks

Les **overlay networks** permettent aux conteneurs de communiquer entre eux, même s'ils sont sur des nœuds différents.

> **Analogie :** C'est comme un réseau Wi-Fi qui couvre tous les étages d'un immeuble. Peu importe où vous êtes, vous
> êtes sur le même réseau.

```mermaid
graph TB
    subgraph "Nœud 1"
        C1[Container A<br/>10.0.1.2]
    end

    subgraph "Nœud 2"
        C2[Container B<br/>10.0.1.3]
    end

    subgraph "Nœud 3"
        C3[Container C<br/>10.0.1.4]
    end

    Overlay[Overlay Network<br/>10.0.1.0/24]
    C1 -.->|VXLAN tunnel| Overlay
    C2 -.->|VXLAN tunnel| Overlay
    C3 -.->|VXLAN tunnel| Overlay
    C1 -->|Direct communication| C2
    C2 -->|Direct communication| C3
    C1 -->|Direct communication| C3
```

```bash
# Créer un overlay network
docker network create \
  --driver overlay \
  --attachable \
  my_overlay_network

# Créer un network interne (pas d'accès externe)
docker network create \
  --driver overlay \
  --internal \
  database_network
```

**Contexte :**

- `--attachable` : permet d'y attacher des conteneurs standalone
- `--internal` : isolé d'internet, sécurité renforcée

### Ingress routing mesh

Le **routing mesh** est l'une des fonctionnalités les plus puissantes de Swarm : il route automatiquement les requêtes
vers les conteneurs disponibles.

> **Analogie :** Imaginez un standard téléphonique intelligent qui route automatiquement votre appel vers le conseiller
> disponible, peu importe où il se trouve.

```plantuml
@startuml
skinparam backgroundColor transparent

actor Client

cloud "Load Balancer Swarm" as LB {
    
    node "Manager 1\n:80" as M1
    node "Worker 1\n:80" as W1
    node "Worker 2\n:80" as W2
}

package "Service web (3 réplicas)" {
    node "Container 1" as C1
    node "Container 2" as C2
    node "Container 3" as C3
}

Client --> M1 : HTTP request
Client --> W1 : HTTP request
Client --> W2 : HTTP request

M1 --> C1
M1 --> C2
M1 --> C3

W1 --> C1
W1 --> C2
W1 --> C3

W2 --> C1
W2 --> C2
W2 --> C3

note right of LB
  Le client peut contacter
  N'IMPORTE QUEL nœud du cluster.
  Swarm route vers un conteneur disponible.
end note

@enduml
```

**Magie du routing mesh :**

1. Client fait une requête sur `http://192.168.64.5:80` (worker1)
2. Le service `web` tourne sur worker2 et manager1 (pas sur worker1 !)
3. Swarm route automatiquement vers worker2 ou manager1
4. Le client reçoit la réponse

```bash
# Publier un port sur tous les nœuds
docker service create \
  --name web \
  --publish published=8080,target=80 \
  --replicas 3 \
  nginx

# Mode host (désactive le routing mesh)
docker service create \
  --name web \
  --publish published=8080,target=80,mode=host \
  nginx
```

**Différence mode ingress vs host :**

- **ingress** (défaut) : port accessible sur TOUS les nœuds
- **host** : port accessible UNIQUEMENT sur les nœuds où tourne le conteneur

### Service discovery

Swarm intègre un **DNS interne** qui résout automatiquement les noms de services.

```bash
# Créer deux services
docker service create --name api --network backend api:latest
docker service create --name web --network backend web:latest
```

Dans le conteneur `web`, vous pouvez directement faire :

```php
// Le nom 'api' est automatiquement résolu
$response = file_get_contents('http://api:8000/users');
```

**Contexte :**

- Swarm maintient un DNS interne qui mappe service → IPs des conteneurs
- Load balancing intégré : `api` résout vers TOUTES les instances
- Mise à jour automatique quand des conteneurs sont ajoutés/retirés

```mermaid
sequenceDiagram
    participant Web as Container web
    participant DNS as Swarm DNS
    participant API1 as api container 1
    participant API2 as api container 2
    participant API3 as api container 3
    Web ->> DNS: Resolve 'api'
    DNS -->> Web: [10.0.1.5, 10.0.1.6, 10.0.1.7]
    Web ->> API2: HTTP request (load balanced)
    API2 -->> Web: Response
```

### Load balancing automatique

```bash
# Créer un service avec plusieurs réplicas
docker service create \
  --name api \
  --replicas 5 \
  --network backend \
  api:latest
```

**Algorithme de load balancing :**

- Par défaut : **round-robin**
- Équitable : chaque conteneur reçoit un nombre égal de requêtes
- Pas de session stickiness par défaut

Pour les sessions sticky (nécessaire pour certaines applications) :

```yaml
# docker-stack.yml
services:
  symfony:
    # ...
    deploy:
      endpoint_mode: dnsrr  # DNS Round Robin
```

Puis configurez un reverse proxy (Nginx, Traefik) avec session affinity :

```nginx
# nginx.conf
upstream symfony_backend {
    ip_hash;  # Session sticky basée sur l'IP client
    server symfony:8000;
}
```

### Exemple complet de topologie réseau

```yaml
# docker-stack-network.yml
version: '3.8'

networks:
  # Frontend : accessible depuis l'extérieur
  frontend:
    driver: overlay
    driver_opts:
      encrypted: "true"

  # Backend : communication inter-services
  backend:
    driver: overlay
    internal: false
    driver_opts:
      encrypted: "true"

  # Database : complètement isolé
  database:
    driver: overlay
    internal: true
    driver_opts:
      encrypted: "true"

services:
  nginx:
    image: nginx
    networks:
      - frontend
    ports:
      - "80:80"

  symfony:
    image: symfony:latest
    networks:
      - frontend  # Reçoit les requêtes de nginx
      - backend   # Communique avec Redis
      - database  # Communique avec PostgreSQL

  redis:
    image: redis
    networks:
      - backend

  postgres:
    image: postgres
    networks:
      - database  # Isolé, accessible UNIQUEMENT par Symfony
```

**Sécurité renforcée :**

- PostgreSQL n'est accessible que par Symfony
- Redis n'est pas accessible depuis l'extérieur
- Chiffrement des communications (`encrypted: true`)

---

## 5.6 Volumes et données persistantes

### Problématique des données dans Swarm

> **Question :** Que se passe-t-il si un conteneur PostgreSQL tourne sur worker1 et que worker1 tombe en panne ?

Sans volumes, toutes les données sont perdues. Avec volumes, Swarm peut redémarrer le conteneur sur worker2, mais il
faut que worker2 ait accès aux mêmes données.

### Types de volumes dans Swarm

```plantuml
@startuml
skinparam backgroundColor transparent

package "Solutions de stockage" {
    
    rectangle "Local volumes" {
        note
            Stockage sur le nœud local
            Rapide, mais pas partagé
            Nécessite contraintes de placement
        end note
    }
    
    rectangle "NFS volumes" {
        note
            Stockage réseau partagé
            Accessible par tous les nœuds
            Performance moyenne
        end note
    }
    
    rectangle "Cloud volumes" {
        note
            AWS EBS, GCP Persistent Disk
            Haute disponibilité
            Coût supplémentaire
        end note
    }
}

@enduml
```

### Volumes locaux avec contraintes

```yaml
services:
  postgres:
    image: postgres:15
    volumes:
      - postgres_data:/var/lib/postgresql/data
    deploy:
      replicas: 1
      placement:
        constraints:
          # TOUJOURS sur le même nœud
          - node.labels.database == primary

volumes:
  postgres_data:
    driver: local
```

**Contexte :**

- Le volume est créé localement sur le nœud
- La contrainte garantit que PostgreSQL revient toujours sur le même nœud
- Limité : si ce nœud meurt, perte de données

```bash
# Labelliser un nœud
docker node update --label-add database=primary worker1
```

### Volumes NFS partagés

Configuration d'un serveur NFS (à faire sur une machine dédiée) :

```bash
# Installation du serveur NFS (sur une machine séparée)
sudo apt-get install nfs-kernel-server

# Créer le dossier partagé
sudo mkdir -p /mnt/nfs/postgres

# Configuration NFS
sudo cat >> /etc/exports << EOF
/mnt/nfs/postgres *(rw,sync,no_subtree_check,no_root_squash)
EOF

# Redémarrer NFS
sudo systemctl restart nfs-kernel-server
```

Sur chaque nœud Swarm :

```bash
# Installation du client NFS
sudo apt-get install nfs-common

# Créer le point de montage
sudo mkdir -p /mnt/nfs/postgres

# Monter le volume NFS
sudo mount -t nfs \
  nfs-server.local:/mnt/nfs/postgres \
  /mnt/nfs/postgres

# Rendre persistant (ajouter à /etc/fstab)
echo "nfs-server.local:/mnt/nfs/postgres /mnt/nfs/postgres nfs defaults 0 0" \
  | sudo tee -a /etc/fstab
```

Configuration dans la stack :

```yaml
volumes:
  postgres_data:
    driver: local
    driver_opts:
      type: nfs
      o: addr=nfs-server.local,rw
      device: ":/mnt/nfs/postgres"
```

**Avantages :**

- PostgreSQL peut être redéployé sur n'importe quel nœud
- Données partagées entre tous les nœuds

**Inconvénients :**

- Point de défaillance unique (le serveur NFS)
- Performance réseau

### Solution cloud (exemple AWS EBS)

Pour les déploiements cloud, utilisez les volumes gérés :

```yaml
volumes:
  postgres_data:
    driver: cloudstor:aws
    driver_opts:
      backing: shared
      size: 100
```

### Backup et restauration

```bash
# Créer un service de backup
docker service create \
  --name postgres-backup \
  --mount type=volume,src=postgres_data,dst=/data \
  --mount type=bind,src=/backups,dst=/backups \
  --constraint 'node.labels.database==primary' \
  --mode replicated-job \
  postgres:15 \
  bash -c "pg_dump -U app_user app_db > /backups/backup_$(date +%Y%m%d).sql"
```

**Contexte :**

- `--mode replicated-job` : exécute une fois puis s'arrête
- Monte le volume postgres_data
- Exporte vers un dossier de backup

Restauration :

```bash
# Arrêter le service PostgreSQL
docker service scale myapp_postgres=0

# Restaurer
docker service create \
  --name postgres-restore \
  --mount type=volume,src=postgres_data,dst=/data \
  --mount type=bind,src=/backups,dst=/backups \
  --constraint 'node.labels.database==primary' \
  --mode replicated-job \
  postgres:15 \
  bash -c "psql -U app_user app_db < /backups/backup_20260206.sql"

# Redémarrer PostgreSQL
docker service scale myapp_postgres=1
```

---

## 5.7 Secrets et configs

### Gestion sécurisée des secrets

> **Analogie :** Les secrets sont comme les codes de votre coffre-fort. Vous ne les écrivez pas sur un Post-it collé sur
> le coffre !

**Mauvaise pratique :**

```yaml
services:
  symfony:
    environment:
      DATABASE_PASSWORD: myPassword123  # EN CLAIR dans le YAML !
```

**Bonne pratique avec secrets :**

```yaml
services:
  symfony:
    secrets:
      - db_password
    environment:
      DATABASE_PASSWORD_FILE: /run/secrets/db_password

secrets:
  db_password:
    external: true
```

### Création de secrets

```bash
# Depuis un fichier
echo "myStrongPassword123" | docker secret create db_password -

# Ou depuis un fichier existant
docker secret create db_password ./db_password.txt

# Depuis stdin de manière sécurisée
docker secret create app_secret -
# Tapez le secret, puis Ctrl+D
```

**Contexte :**

- Les secrets sont chiffrés au repos et en transit
- Accessibles uniquement par les services autorisés
- Montés en RAM dans `/run/secrets/` (jamais sur disque)

```bash
# Lister les secrets
docker secret ls

# Voir les métadonnées (pas le contenu !)
docker secret inspect db_password

# Supprimer un secret (impossible si utilisé)
docker secret rm old_secret
```

### Utilisation dans les conteneurs

Exemple avec Symfony :

```php
// config/packages/doctrine.yaml
doctrine:
    dbal:
        url: '%env(resolve:DATABASE_URL)%'

# .env.production
DATABASE_URL=postgresql://user:password_placeholder@postgres:5432/db

# Le vrai mot de passe est dans le secret
```

Dans `symfony/docker-entrypoint.sh` :

```bash
#!/bin/bash

# Lire le secret
DB_PASSWORD=$(cat /run/secrets/db_password)

# Substituer dans la variable d'environnement
export DATABASE_URL="postgresql://app_user:${DB_PASSWORD}@postgres:5432/app_db"

# Lancer Symfony
php-fpm
```

### Rotation des secrets

```bash
# Créer un nouveau secret
echo "newPassword456" | docker secret create db_password_v2 -

# Mettre à jour le service pour utiliser le nouveau secret
docker service update \
  --secret-rm db_password \
  --secret-add source=db_password_v2,target=db_password \
  myapp_symfony

# Une fois validé, supprimer l'ancien
docker secret rm db_password
```

**Processus sans interruption :**

1. Créez le nouveau secret
2. Mettez à jour le service (rolling update)
3. Validez que tout fonctionne
4. Supprimez l'ancien secret

### Configs : alternative pour données non sensibles

Les **configs** sont similaires aux secrets, mais pour des données non sensibles (fichiers de configuration).

```bash
# Créer une config depuis un fichier
docker config create nginx_config ./nginx.conf

# Créer depuis stdin
docker config create my_config -
```

Utilisation :

```yaml
services:
  nginx:
    configs:
      - source: nginx_config
        target: /etc/nginx/nginx.conf
        mode: 0444  # read-only

configs:
  nginx_config:
    external: true
```

**Différence secrets vs configs :**

| Aspect      | Secrets                 | Configs            |
|-------------|-------------------------|--------------------|
| Chiffrement | Oui                     | Non                |
| Usage       | Mots de passe, clés API | Fichiers de config |
| Visibilité  | Masqué dans les logs    | Visible            |
| Emplacement | `/run/secrets/` (RAM)   | `/` (disque)       |

### Bonnes pratiques

1. **Jamais de secrets en clair dans les images ou YAML**
2. **Rotation régulière des secrets** (tous les 90 jours recommandé)
3. **Principe du moindre privilège** : donnez accès uniquement aux services qui en ont besoin
4. **Auditez l'accès aux secrets** :

```bash
# Voir quels services utilisent un secret
docker service ls --filter label=com.docker.stack.namespace=myapp

# Inspecter un service
docker service inspect myapp_symfony --pretty
```

---

## 5.8 Monitoring et maintenance

### Visualisation du cluster

#### Visualizer : interface graphique pour Swarm

```bash
# Déployer Visualizer
docker service create \
  --name visualizer \
  --publish 8080:8080 \
  --constraint 'node.role==manager' \
  --mount type=bind,src=/var/run/docker.sock,dst=/var/run/docker.sock \
  dockersamples/visualizer:latest
```

Accédez à `http://manager1-ip:8080` pour voir votre cluster visuellement.

**Contexte :**

- Monte le socket Docker pour lire l'état du cluster
- Doit tourner sur un manager
- Interface web en temps réel

#### Portainer : gestion complète

```bash
# Créer le volume
docker volume create portainer_data

# Déployer Portainer
docker service create \
  --name portainer \
  --publish 9000:9000 \
  --publish 8000:8000 \
  --constraint 'node.role==manager' \
  --mount type=bind,src=/var/run/docker.sock,dst=/var/run/docker.sock \
  --mount type=volume,src=portainer_data,dst=/data \
  portainer/portainer-ce:latest
```

**Fonctionnalités Portainer :**

- Gestion des stacks, services, volumes, networks
- Logs en temps réel
- Console interactive dans les conteneurs
- Gestion RBAC (utilisateurs et permissions)

### Health checks

Les health checks permettent à Swarm de détecter les conteneurs défaillants.

```yaml
services:
  symfony:
    image: symfony:latest
    healthcheck:
      test: [ "CMD", "curl", "-f", "http://localhost:8000/health" ]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
```

**Contexte :**

- `test` : commande à exécuter (0 = success, 1 = unhealthy)
- `interval` : fréquence des checks
- `timeout` : temps max avant d'abandonner
- `retries` : nombre d'échecs avant de marquer unhealthy
- `start_period` : grace period au démarrage

```bash
# Voir le statut de santé
docker service ps myapp_symfony

# Filtrer les conteneurs unhealthy
docker service ps --filter "desired-state=running" myapp_symfony
```

Si un conteneur devient unhealthy, Swarm le remplace automatiquement.

### Logs centralisés

#### Logs au niveau service

```bash
# Voir les logs d'un service (tous les conteneurs)
docker service logs myapp_symfony

# Follow mode (temps réel)
docker service logs -f myapp_symfony

# Dernières 100 lignes
docker service logs --tail 100 myapp_symfony

# Depuis une date
docker service logs --since 2026-02-06T10:00:00 myapp_symfony
```

#### Centralisation avec ELK (aperçu)

Configuration d'un driver de logging :

```yaml
services:
  symfony:
    image: symfony:latest
    logging:
      driver: "fluentd"
      options:
        fluentd-address: "fluentd:24224"
        tag: "symfony"
```

Nous verrons ELK en détail dans le Module 8.

### Updates sans downtime

```bash
# Mise à jour progressive
docker service update \
  --image symfony:v2.0 \
  --update-parallelism 2 \
  --update-delay 10s \
  --update-failure-action rollback \
  myapp_symfony
```

**Contexte :**

- Met à jour 2 conteneurs simultanément
- Attend 10s entre chaque batch
- Rollback automatique en cas d'échec

### Troubleshooting

#### Service ne démarre pas

```bash
# Voir les tentatives de démarrage
docker service ps myapp_symfony --no-trunc

# Voir les logs du conteneur qui a échoué
docker service logs myapp_symfony

# Inspecter le service
docker service inspect myapp_symfony --pretty
```

#### Problèmes réseau

```bash
# Lister les networks
docker network ls

# Inspecter un network
docker network inspect backend

# Tester la connectivité depuis un conteneur
docker run --rm --network backend alpine \
  ping symfony
```

#### Problèmes de ressources

```bash
# Voir l'utilisation des ressources
docker stats

# Sur un nœud spécifique
multipass exec worker1 -- docker stats

# Identifier les conteneurs gourmands
docker service ps myapp_symfony \
  --format "table {{.Name}}\t{{.Node}}\t{{.CurrentState}}"
```

### Maintenance des nœuds

```bash
# Drainer un nœud (avant maintenance)
docker node update --availability drain worker1

# Vérifier que les tâches ont migré
docker node ps worker1

# Effectuer la maintenance sur worker1
multipass exec worker1 -- sudo apt-get update && sudo apt-get upgrade -y

# Réactiver le nœud
docker node update --availability active worker1
```

### Nettoyage et optimisation

```bash
# Supprimer les images inutilisées sur tous les nœuds
for node in manager1 manager2 manager3 worker1 worker2; do
  echo "Cleaning $node..."
  multipass exec $node -- docker system prune -af
done

# Supprimer les volumes orphelins
docker volume prune

# Supprimer les networks inutilisés
docker network prune
```

---

## 5.9 Alternative : Introduction à Kubernetes

### Pourquoi parler de Kubernetes ?

Bien que Swarm soit parfait pour de nombreux cas d'usage, **Kubernetes (K8s)** est devenu le standard de l'industrie
pour l'orchestration de conteneurs à grande échelle.

> **Analogie :** Swarm est comme une voiture automatique : simple, efficace pour 90% des trajets. Kubernetes est comme
> un avion de ligne : complexe, mais indispensable pour voyager loin.

### Concepts de base Kubernetes

#### Pods

Un **Pod** est la plus petite unité déployable (équivalent d'un conteneur Swarm).

```yaml
# pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: symfony-pod
spec:
  containers:
    - name: symfony
      image: symfony:latest
      ports:
        - containerPort: 8000
```

**Différence avec Swarm :**

- Un Pod peut contenir plusieurs conteneurs (pattern sidecar)
- Les conteneurs d'un Pod partagent le même réseau et volume

#### Deployments

Un **Deployment** gère les Pods (équivalent d'un Service Swarm).

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: symfony-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: symfony
  template:
    metadata:
      labels:
        app: symfony
    spec:
      containers:
        - name: symfony
          image: symfony:latest
          ports:
            - containerPort: 8000
```

#### Services

Un **Service** expose les Pods (équivalent du routing mesh Swarm).

```yaml
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: symfony-service
spec:
  type: LoadBalancer
  selector:
    app: symfony
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8000
```

### Comparaison Swarm vs Kubernetes {id="comparaison-swarm-vs-kubernetes_1"}

| Aspect              | Docker Swarm               | Kubernetes                                               |
|---------------------|----------------------------|----------------------------------------------------------|
| **Installation**    | Intégrée à Docker          | kubectl + minikube/k3s/cloud                             |
| **Complexité**      | Simple                     | Complexe                                                 |
| **Fichiers config** | docker-compose.yml étendu  | Multiples YAML (Pod, Deployment, Service, etc.)          |
| **Load balancing**  | Automatique (routing mesh) | Nécessite Ingress Controller                             |
| **Scaling**         | `docker service scale`     | `kubectl scale`                                          |
| **Rolling update**  | Natif                      | Natif (plus configurablex)                               |
| **Secrets**         | `docker secret`            | `kubectl create secret`                                  |
| **Volumes**         | Volumes Docker             | Persistent Volumes (PV) + Persistent Volume Claims (PVC) |
| **Networking**      | Overlay networks           | CNI plugins (Calico, Flannel, etc.)                      |
| **Monitoring**      | Tiers (Prometheus)         | Natif + écosystème riche                                 |
| **Communauté**      | Petite                     | Énorme                                                   |
| **Cloud support**   | Limité                     | Natif sur AWS/GCP/Azure                                  |

### Quand choisir Kubernetes ?

**Choisissez Kubernetes si :**

- Vous avez > 100 conteneurs en production
- Vous déployez sur multiple clouds
- Vous avez une équipe DevOps dédiée
- Vous avez besoin de fonctionnalités avancées :
    - Autoscaling horizontal basé sur métriques
    - Network policies très granulaires
    - StatefulSets pour applications stateful
    - Operators pour gérer des applications complexes

**Restez sur Swarm si :**

- Vous avez < 50 services
- Votre équipe connaît déjà Docker
- Vous privilégiez la simplicité
- Vous déployez on-premise

### Exemple de migration Swarm → Kubernetes

**Stack Swarm :**

```yaml
version: '3.8'
services:
  symfony:
    image: symfony:latest
    replicas: 3
    ports:
      - "8000:8000"
```

**Équivalent Kubernetes :**

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: symfony
spec:
  replicas: 3
  selector:
    matchLabels:
      app: symfony
  template:
    metadata:
      labels:
        app: symfony
    spec:
      containers:
        - name: symfony
          image: symfony:latest
          ports:
            - containerPort: 8000

---
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: symfony
spec:
  selector:
    app: symfony
  ports:
    - protocol: TCP
      port: 8000
      targetPort: 8000
```

**Différence notable :**

- Swarm : 1 fichier
- Kubernetes : 2 fichiers (séparation Deployment et Service)

### Ressources pour aller plus loin

Si Kubernetes vous intéresse :

1. **Minikube** : cluster K8s local pour apprendre
   ```bash
   brew install minikube
   minikube start
   ```

2. **k3s** : K8s léger pour production
3. **Documentation officielle** : https://kubernetes.io/docs/
4. **CKAD Certification** : certification officielle Kubernetes

---

## Conclusion

### Ce que vous avez appris

Félicitations ! Vous maîtrisez maintenant :

1. **Les principes de l'orchestration** : haute disponibilité, scalabilité, auto-healing
2. **L'initialisation d'un cluster Swarm** multi-nœuds avec Multipass
3. **Le déploiement de stacks** complexes avec services, réplicas et stratégies de mise à jour
4. **La gestion du réseau** avec overlay networks et load balancing automatique
5. **La persistance des données** avec différentes stratégies de volumes
6. **La sécurisation** avec secrets et configs
7. **Le monitoring et la maintenance** d'un cluster en production
8. **Les différences entre Swarm et Kubernetes** pour choisir l'outil adapté

<!--
### Pistes pour aller plus loin

1. **Automatisation du provisioning** : utilisez Terraform pour créer votre infrastructure
2. **Monitoring avancé** : intégrez Prometheus + Grafana (voir Module 8)
3. **CI/CD avec Swarm** : déploiements automatiques via GitHub Actions (voir Module 4)
4. **Multi-datacenter** : déployez un cluster Swarm sur plusieurs régions
5. **Expérimentez Kubernetes** : comparez avec Swarm sur un projet réel
-->
### Checklist avant production

Avant de mettre votre cluster Swarm en production, vérifiez :

- [ ] Au moins 3 managers pour la haute disponibilité
- [ ] Les workers sont bien séparés des managers
- [ ] Les volumes critiques utilisent du stockage partagé (NFS ou cloud)
- [ ] Tous les secrets sont gérés via `docker secret`
- [ ] Les health checks sont configurés sur tous les services
- [ ] Le monitoring est en place (Visualizer/Portainer + logs centralisés)
- [ ] Les backups automatiques sont configurés
- [ ] Les mises à jour ont une stratégie de rollback
- [ ] Les limites de ressources sont définies
- [ ] Les networks isolent correctement les services sensibles

---

## Questions techniques d'examen CDA

### Question 1 : Concepts de base

**Q :** Expliquez la différence entre un service et une task dans Docker Swarm.

**Réponse suggérée :**
Un **service** est une déclaration d'intention qui définit comment une application doit être exécutée : quelle image
utiliser, combien de réplicas, quelles contraintes de placement, etc. C'est la configuration désirée.

Une **task** est l'instanciation concrète d'un service : un conteneur qui tourne effectivement sur un nœud spécifique.
Si un service a 3 réplicas, Swarm créera 3 tasks, chacune étant un conteneur.

Exemple : le service "web" avec 5 réplicas génère 5 tasks réparties sur les nœuds du cluster.

---

### Question 2 : Haute disponibilité

**Q :** Pourquoi est-il recommandé d'avoir un nombre impair de managers dans un cluster Swarm ?

**Réponse suggérée :**
Les managers utilisent l'algorithme de consensus **Raft** qui nécessite une majorité (quorum) pour fonctionner. Avec un
nombre impair, on maximise la tolérance aux pannes sans augmenter inutilement le nombre de nœuds.

Exemples :

- **2 managers** : tolère 0 panne (majorité = 2)
- **3 managers** : tolère 1 panne (majorité = 2)
- **4 managers** : tolère 1 panne (majorité = 3) → inutile, autant avoir 3
- **5 managers** : tolère 2 pannes (majorité = 3)

Le nombre impair évite de "gaspiller" un manager qui n'améliore pas la résilience.

---

### Question 3 : Networking

**Q :** Comment fonctionne le routing mesh de Docker Swarm ? Qu'est-ce qui permet à un client de contacter n'importe
quel nœud du cluster pour accéder à un service ?

**Réponse suggérée :**
Le **routing mesh** est un système de load balancing intégré basé sur IPVS (IP Virtual Server). Quand un port est
publié (`--publish`), Swarm :

1. Ouvre ce port sur **tous les nœuds** du cluster
2. Quand une requête arrive sur n'importe quel nœud, elle est automatiquement routée vers un conteneur du service (peu
   importe où il tourne)
3. Utilise un algorithme round-robin pour distribuer la charge

Ainsi, le client peut contacter `http://n-importe-quel-node:80` et atteindre le service, même si le conteneur tourne sur
un autre nœud.

---

### Question 4 : Volumes et persistance

**Q :** Quels sont les problèmes liés à l'utilisation de volumes locaux dans un cluster Swarm, et quelles solutions
existent ?

**Réponse suggérée :**
**Problèmes des volumes locaux :**

- Les données sont stockées uniquement sur le nœud où le conteneur tourne
- Si ce nœud tombe, les données deviennent inaccessibles
- Swarm pourrait redéployer le conteneur sur un autre nœud → perte de données

**Solutions :**

1. **Contraintes de placement** : forcer le service à toujours revenir sur le même nœud
   ```yaml
   deploy:
     placement:
       constraints:
         - node.labels.database == primary
   ```

2. **Volumes NFS** : stockage réseau partagé accessible par tous les nœuds

3. **Volumes cloud** : utiliser des solutions gérées (AWS EBS, GCP Persistent Disk)

4. **Réplication applicative** : PostgreSQL en primary/replica, chaque instance avec son volume local

---

### Question 5 : Secrets

**Q :** Pourquoi ne doit-on jamais mettre de secrets en clair dans les variables d'environnement d'un service Swarm ?

**Réponse suggérée :**
Les variables d'environnement en clair présentent plusieurs risques :

1. **Visibilité** : elles sont visibles via `docker inspect`
2. **Logs** : elles peuvent apparaître dans les logs système
3. **Processus** : visibles via `/proc/<pid>/environ`
4. **Héritage** : transmises aux processus enfants

Les secrets Swarm (`docker secret`) offrent une meilleure sécurité :

- Chiffrés au repos et en transit
- Montés en RAM uniquement (`/run/secrets/`)
- Accessibles uniquement par les services autorisés
- Jamais loggés ou visibles via inspect

**Bonne pratique :** utilisez des variables d'environnement qui pointent vers des fichiers secrets :

```yaml
environment:
  DATABASE_PASSWORD_FILE: /run/secrets/db_password
```

---

### Question 6 : Scaling

**Q :** Décrivez la différence entre scaling vertical et horizontal. Lequel Docker Swarm facilite-t-il ?

**Réponse suggérée :**
**Scaling vertical** : augmenter les ressources d'une instance (plus de CPU, RAM)

- Exemple : passer d'un serveur 2 CPU à 4 CPU
- Limité par le matériel
- Nécessite souvent un redémarrage

**Scaling horizontal** : augmenter le nombre d'instances

- Exemple : passer de 3 à 10 réplicas
- Quasi illimité
- Pas de redémarrage

Docker Swarm facilite le **scaling horizontal** :

```bash
docker service scale web=10
```

Swarm crée automatiquement 7 nouvelles instances et configure le load balancing.

Pour le scaling vertical, il faut modifier les limites de ressources :

```bash
docker service update --limit-cpu 2 --limit-memory 4G web
```

---

### Question 7 : Updates

**Q :** Qu'est-ce qu'un rolling update ? Quels sont ses avantages par rapport à un déploiement classique ?

**Réponse suggérée :**
Un **rolling update** est une stratégie de mise à jour progressive où les anciennes instances sont remplacées une par
une (ou par petits groupes) par les nouvelles versions.

**Processus :**

1. Démarre un nouveau conteneur (v2)
2. Attend qu'il soit "healthy"
3. Arrête un ancien conteneur (v1)
4. Répète jusqu'à ce que tous soient à jour

**Avantages :**

- **Zéro downtime** : toujours au moins une instance disponible
- **Rollback facile** : si v2 échoue, les anciennes versions tournent encore
- **Progressif** : permet de détecter les problèmes avant qu'ils affectent tout
- **Configurable** : on peut ajuster la vitesse (`--update-delay`) et le parallélisme

**Configuration :**

```yaml
deploy:
  update_config:
    parallelism: 2      # 2 conteneurs à la fois
    delay: 10s          # 10s entre chaque batch
    failure_action: rollback
```

---

### Question 8 : Networking avancé

**Q :** Expliquez la différence entre un network `overlay` standard et un network `overlay` avec l'option
`internal: true`.

**Réponse suggérée :**
**Overlay network standard :**

- Permet la communication entre conteneurs sur différents nœuds
- Les conteneurs peuvent accéder à Internet
- Accessible depuis l'extérieur si des ports sont publiés

**Overlay network avec `internal: true` :**

- Communication uniquement entre les conteneurs du réseau
- **Pas d'accès à Internet** depuis les conteneurs
- **Pas d'accès depuis l'extérieur**
- Isolation complète

**Cas d'usage :**

```yaml
networks:
  frontend:
    driver: overlay
    # Accessible de l'extérieur

  database:
    driver: overlay
    internal: true
    # Complètement isolé
```

Cela implémente le principe de **moindre privilège** : la base de données n'a pas besoin d'accès Internet, donc on
l'isole complètement.

---

### Question 9 : Health checks

**Q :** À quoi servent les health checks dans Swarm ? Donnez un exemple concret.

**Réponse suggérée :**
Les **health checks** permettent à Swarm de vérifier qu'un conteneur fonctionne correctement, au-delà du simple fait
qu'il soit "running".

**Fonctionnement :**

- Swarm exécute périodiquement une commande de test
- Si le test échoue plusieurs fois, le conteneur est marqué "unhealthy"
- Swarm redémarre automatiquement le conteneur ou le remplace

**Exemple concret :**

```yaml
services:
  symfony:
    healthcheck:
      test: [ "CMD", "curl", "-f", "http://localhost:8000/health" ]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 40s
```

**Scénario :**

1. Symfony démarre mais la connexion DB échoue
2. Le conteneur est "running" mais l'application ne fonctionne pas
3. Le health check sur `/health` échoue
4. Après 3 échecs, Swarm marque le conteneur unhealthy
5. Swarm redémarre le conteneur ou le remplace

Sans health check, Swarm considérerait le service opérationnel, alors qu'il ne répond pas correctement.

---

### Question 10 : Troubleshooting

**Q :** Un service ne démarre pas dans votre cluster Swarm. Quelles commandes utiliseriez-vous pour diagnostiquer le
problème ?

**Réponse suggérée :**
**Étapes de diagnostic :**

1. **Vérifier l'état du service :**
   ```bash
   docker service ps myapp_web --no-trunc
   ```
   Montre l'historique des tentatives de démarrage et les erreurs

2. **Consulter les logs :**
   ```bash
   docker service logs myapp_web --tail 50
   ```
   Affiche les logs récents de tous les conteneurs

3. **Inspecter le service :**
   ```bash
   docker service inspect myapp_web --pretty
   ```
   Montre la configuration complète (image, variables, contraintes, etc.)

4. **Vérifier les nœuds :**
   ```bash
   docker node ls
   ```
   S'assurer que les nœuds sont "Ready" et "Active"

5. **Vérifier les contraintes de placement :**
    - Le service a-t-il des contraintes impossibles ?
    - Exemple : `node.labels.type==gpu` mais aucun nœud n'a ce label

6. **Vérifier les ressources :**
   ```bash
   docker stats
   ```
   Les nœuds ont-ils assez de CPU/RAM ?

7. **Tester manuellement l'image :**
   ```bash
   docker run -it --rm myapp:latest /bin/bash
   ```
   L'image démarre-t-elle en standalone ?

---

### Question 11 : Contraintes de placement

**Q :** Donnez trois exemples de contraintes de placement et expliquez leur utilité.

**Réponse suggérée :**

**1. Par rôle de nœud :**

```yaml
deploy:
  placement:
    constraints:
      - node.role == worker
```

**Utilité :** Évite de surcharger les managers avec des applications. Les managers doivent rester disponibles pour
l'orchestration.

**2. Par label personnalisé :**

```yaml
deploy:
  placement:
    constraints:
      - node.labels.type == gpu
```

**Utilité :** Déploie une application de machine learning uniquement sur les nœuds équipés de GPU.

**3. Par hostname :**

```yaml
deploy:
  placement:
    constraints:
      - node.hostname == worker1
```

**Utilité :** Force PostgreSQL à toujours revenir sur le même nœud (pour les volumes locaux).

---

### Question 12 : Multipass

**Q :** Pourquoi utiliser Multipass pour apprendre Docker Swarm plutôt que Docker sur une seule machine ?

**Réponse suggérée :**
**Multipass permet de simuler un vrai cluster** avec plusieurs machines distinctes, ce qui est impossible avec Docker
standalone.

**Avantages pédagogiques :**

1. **Réalisme** : reproduit un environnement multi-serveurs comme en production
2. **Réseau** : chaque VM a sa propre IP, simule la communication réseau
3. **Pannes** : on peut arrêter une VM pour simuler une panne serveur
4. **Isolation** : chaque nœud est indépendant
5. **Sécurité** : apprendre sans risquer de casser sa machine locale

**En production, vous utiliserez :**

- Plusieurs serveurs physiques ou VMs cloud
- Multipass vous prépare à cette réalité

Sans Multipass, on serait limité à un "cluster" d'un seul nœud, perdant tout l'intérêt de l'orchestration.

---

### Question 13 : Comparaison avec Docker Compose

**Q :** Peut-on utiliser un fichier docker-compose.yml standard avec Docker Swarm ? Quelles sont les différences ?

**Réponse suggérée :**
**Oui, avec des limitations.** Docker Swarm étend le format docker-compose.yml avec la section `deploy:`.

**Compatible :**

```yaml
services:
  web:
    image: nginx
    ports:
      - "80:80"
    networks:
      - frontend
```

**Spécifique Swarm (ignoré par Docker Compose) :**

```yaml
services:
  web:
    deploy:
      replicas: 3
      update_config:
        parallelism: 1
      placement:
        constraints:
          - node.role == worker
```

**Incompatible avec Swarm :**

- `build:` (Swarm n'a pas de build, utilise des images pré-construites)
- `depends_on:` (fonctionne différemment)
- `links:` (obsolète, utilisez les networks)

**Bonne pratique :** Utilisez `docker-compose.yml` pour le développement local et `docker-stack.yml` pour Swarm (avec
extensions deploy).

---

### Question 14 : Sécurité

**Q :** Quelles mesures de sécurité devriez-vous mettre en place pour un cluster Swarm en production ?

**Réponse suggérée :**

1. **Tokens sécurisés :**
    - Changez les tokens join après installation
    - Ne les stockez jamais en clair dans Git

2. **Chiffrement des communications :**
   ```yaml
   networks:
     backend:
       driver: overlay
       driver_opts:
         encrypted: "true"
   ```

3. **Secrets pour données sensibles :**
    - Jamais de mots de passe en clair dans les YAML
    - Utilisez `docker secret`

4. **Pare-feu :**
    - Limitez l'accès aux ports Swarm (2377, 7946, 4789)
    - Seuls les nœuds du cluster doivent y accéder

5. **Principe du moindre privilège :**
    - Utilisateurs non-root dans les conteneurs
    - Networks `internal: true` pour isoler
    - Contraintes de placement strictes

6. **Mises à jour :**
    - Images régulièrement patchées
    - Scan de vulnérabilités (Trivy - voir Module 11)

7. **Audit :**
    - Logs centralisés
    - Monitoring des accès

---

### Question 15 : Choix Swarm vs Kubernetes

**Q :** Dans quels scénarios choisiriez-vous Docker Swarm plutôt que Kubernetes, et vice-versa ?

**Réponse suggérée :**

**Choisissez Docker Swarm si :**

- Vous avez une petite/moyenne application (< 50 services)
- Votre équipe connaît Docker mais pas K8s
- Vous déployez on-premise ou sur VPS classiques
- Vous privilégiez la simplicité et la rapidité de mise en place
- Vous n'avez pas d'équipe DevOps dédiée
- Budget limité (Swarm gratuit, K8s managé = coûteux)

**Exemple :** Une PME avec une application e-commerce Symfony + React, 10 services, déployée sur 5 serveurs OVH.

**Choisissez Kubernetes si :**

- Application complexe (> 100 services)
- Vous ciblez le multi-cloud ou le cloud natif
- Vous avez besoin de features avancées (autoscaling HPA, network policies, operators)
- Vous avez une équipe DevOps dédiée
- Écosystème riche indispensable (Helm, Istio, etc.)
- Conformité à des standards industriels

**Exemple :** Une startup en hyper-croissance, microservices sur AWS/GCP, scaling automatique selon la charge.

**Compromis :** k3s (Kubernetes léger) peut être un bon intermédiaire.