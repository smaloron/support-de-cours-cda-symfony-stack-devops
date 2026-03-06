# Sécurité des Conteneurs

## Objectifs pédagogiques

A l'issue de ce module, vous serez capable de :

- Identifier et comprendre les vulnérabilités spécifiques aux conteneurs
- Utiliser Trivy pour scanner vos images Docker et détecter les failles
- Appliquer les bonnes pratiques de construction d'images sécurisées
- Gérer les secrets de manière sécurisée dans vos conteneurs
- Configurer la sécurité runtime avec AppArmor, SELinux et seccomp
- Implémenter l'isolation réseau et les principes de moindre privilège
- Intégrer les contrôles de sécurité dans votre pipeline CI/CD
- Maintenir vos images à jour et surveiller les nouvelles vulnérabilités

## Introduction : Pourquoi la sécurité des conteneurs est-elle cruciale ?

Imaginez que vous construisez une maison moderne. Vous pourriez penser
qu'elle est sûre simplement parce qu'elle est neuve. Mais si vous
utilisez des matériaux de construction qui contiennent de l'amiante,
si vous laissez les clés sous le paillasson, ou si vous ne fermez
jamais les fenêtres, votre belle maison neuve devient une passoire de
sécurité. Les conteneurs Docker, c'est pareil.

Beaucoup de développeurs pensent que "containeriser" une application
la rend automatiquement plus sûre. C'est faux. En réalité, les
conteneurs introduisent de nouveaux vecteurs d'attaque et nécessitent
une vigilance particulière.

Pensez-y : quand vous déployez un conteneur en production, vous
embarquez avec lui toutes ses dépendances, ses bibliothèques, son
système d'exploitation de base. Si l'une de ces couches contient une
vulnérabilité connue, vous venez de déployer une faille de sécurité
directement en production. Pire encore, cette même image vulnérable
peut être répliquée des dizaines de fois dans votre infrastructure.

Les attaques sur les conteneurs sont bien réelles et en augmentation.
Des attaquants scannent en permanence les registres d'images publics
pour y trouver des secrets (clés API, mots de passe) laissés par
inadvertance. D'autres exploitent des images de base obsolètes avec
des CVEs non patchées. Certains vont même jusqu'à publier des images
malveillantes sur Docker Hub, espérant que des développeurs peu
vigilants les utiliseront.

Ce module va vous donner les outils et les connaissances pour
sécuriser vos conteneurs de bout en bout : de la construction à
l'exécution, en passant par le scan automatisé dans vos pipelines.

## Notions abordées et correspondance REAC

Ce module couvre les compétences suivantes du référentiel CDA :

**Compétence 1 : Concevoir et développer des composants d'interface**
- Sécuriser l'accès aux ressources et aux données (secrets, variables)

**Compétence 4 : Concevoir et mettre en place une base de données**
- Protéger les données sensibles (chiffrement, isolation)

**Compétence 5 : Développer des composants métier**
- Implémenter la sécurité des applications (principe de moindre
  privilège)

**Compétence 6 : Mettre en œuvre des dispositifs de sécurité**
- Identifier et corriger les vulnérabilités
- Mettre en place des contrôles de sécurité automatisés
- Gérer les secrets et les données sensibles
- Auditer et maintenir la sécurité

### Notions techniques abordées

1. Vulnérabilités dans les conteneurs et surface d'attaque
2. Container scanning avec Trivy
3. Analyse de sécurité avec Anchore et Docker Bench
4. Construction d'images sécurisées
5. Gestion des secrets
6. Sécurité runtime (AppArmor, SELinux, seccomp)
7. Isolation réseau et principe de moindre privilège
8. Compliance et audit
9. Maintenance et mise à jour
10. Intégration dans les pipelines CI/CD

---

## 11.1 Vulnérabilités dans les conteneurs

### L'histoire du Trojan dans la bibliothèque

Imaginez que vous construisez une maison. Pour aller vite, vous
achetez des briques toutes faites chez un fournisseur. Ces briques
ont l'air parfaites : elles sont solides, bien formées, et surtout
gratuites. Mais voilà, personne ne vous a dit qu'elles contiennent
de l'amiante à l'intérieur. Vous construisez toute votre maison avec
ces briques, et des années plus tard, vous découvrez le problème.

C'est exactement ce qui se passe avec les images Docker. Quand vous
écrivez `FROM node:16` dans votre Dockerfile, vous récupérez une
image qui contient bien plus que juste Node.js : un système
d'exploitation complet (souvent Debian), des bibliothèques système,
des outils divers. Et potentiellement, des vulnérabilités.

### Qu'est-ce qu'une surface d'attaque ?

La "surface d'attaque" (attack surface) d'un conteneur, c'est
l'ensemble des points par lesquels un attaquant pourrait pénétrer
dans votre système. Pensez à une forteresse : plus elle a de portes,
de fenêtres, de passages secrets, plus elle est vulnérable.

```plantuml
@startuml
skinparam componentStyle rectangle

package "Surface d'Attaque d'un Conteneur" {
    [Image de base] as base
    [Packages système] as packages
    [Dépendances app] as deps
    [Ports exposés] as ports
    [Volumes montés] as volumes
    [Variables d'env] as env
    [Processus root] as root
}

actor Attaquant as attacker

attacker --> base : CVEs obsolètes
attacker --> packages : Vulnérabilités connues
attacker --> deps : Failles dans npm/composer
attacker --> ports : Ports non sécurisés
attacker --> volumes : Accès au filesystem hôte
attacker --> env : Secrets exposés
attacker --> root : Escalade de privilèges

note right of base
  Une image Ubuntu 20.04
  peut contenir 100+
  packages avec CVEs
end note

@enduml
```

### Les types de vulnérabilités courantes

#### CVEs (Common Vulnerabilities and Exposures)

Les CVEs sont des vulnérabilités de sécurité identifiées et
référencées publiquement. Chaque CVE a un identifiant unique
(ex : CVE-2023-12345) et une note de criticité (CVSS score).

Exemple concret : en 2021, la CVE-2021-44228 (Log4Shell) a touché
des millions de serveurs Java. Si votre image contenait une version
vulnérable de Log4j, votre conteneur était exploitable.

```yaml
# Exemple de CVE détectée par un scanner
CVE-2023-4567
  Severity: CRITICAL (9.8/10)
  Package: openssl 1.1.1k
  Fixed in: 1.1.1l
  Description: Buffer overflow permettant l'exécution de code
  Attack Vector: Network (exploitable à distance)
```

#### Supply Chain Attacks

Une "supply chain attack" (attaque de la chaîne d'approvisionnement)
se produit quand un attaquant compromise un élément dont vous
dépendez.

Scénario réel : En 2018, un développeur mécontent a modifié le
package npm "event-stream" (17 millions de téléchargements) pour
y injecter du code malveillant visant à voler des bitcoins. Tous
les développeurs qui ont mis à jour ce package ont été compromis.

Dans le monde Docker, cela pourrait être :
- Une image de base compromise sur Docker Hub
- Un package npm/composer contenant un malware
- Un outil de build contenant un backdoor

```mermaid
graph TB
    A[Développeur crée image] --> B[Base: node:16]
    B --> C[Inclut npm packages]
    C --> D[Package compromis]
    D --> E[Image finale vulnérable]
    E --> F[Déployée en production]
    F --> G[Attaquant exploite la faille]
    
    style D fill:#f66
    style E fill:#f66
    style G fill:#f00
```

### Exemple concret : Analyse d'une image vulnérable

Prenons une image Docker typique d'une application Node.js :

```docker
# Dockerfile vulnérable - NE PAS UTILISER
FROM node:14

# Installation en tant que root (mauvaise pratique)
WORKDIR /app
COPY package*.json ./
RUN npm install

# Secrets hardcodés (TRÈS mauvaise pratique)
ENV DATABASE_PASSWORD=SuperSecretPassword123
ENV API_KEY=sk_live_abc123xyz789

COPY . .

# Exposition du port
EXPOSE 3000

# Exécution en tant que root (mauvaise pratique)
CMD ["node", "server.js"]
```

Quels sont les problèmes de sécurité dans cette image ?

1. **Image de base obsolète** : `node:14` est une version ancienne
   qui contient potentiellement des dizaines de CVEs non patchées

2. **Exécution en root** : Par défaut, les processus tournent en
   tant que root, ce qui viole le principe de moindre privilège

3. **Secrets hardcodés** : Les mots de passe sont directement dans
   l'image, visibles par quiconque inspecte l'image

4. **Dépendances non vérifiées** : `npm install` télécharge des
   packages sans vérifier leur intégrité

5. **Image lourde** : L'image complète de Node contient beaucoup de
   packages inutiles qui augmentent la surface d'attaque

### Théorie : Le modèle de menaces des conteneurs

Pour bien sécuriser vos conteneurs, vous devez comprendre le
**modèle de menaces** (threat model). Voici les principaux vecteurs
d'attaque :

#### 1. Compromission de l'image

L'attaquant injecte du code malveillant dans l'image :
- Par une image de base compromise
- Par une dépendance compromise
- En publiant une fausse image populaire

**Défense** : Scanner les images, vérifier les sources, utiliser
des images officielles signées

#### 2. Escalade de privilèges

L'attaquant exploite une vulnérabilité pour passer de l'utilisateur
du conteneur à root, puis du conteneur à l'hôte.

**Défense** : Ne jamais exécuter en root, limiter les capabilities
Linux, utiliser AppArmor/SELinux

#### 3. Exfiltration de données

L'attaquant récupère des données sensibles :
- Secrets dans les variables d'environnement
- Données montées via volumes
- Secrets hardcodés dans les layers

**Défense** : Utiliser des gestionnaires de secrets, chiffrer les
données sensibles, ne jamais commit de secrets

#### 4. Déni de service

L'attaquant consomme toutes les ressources disponibles (CPU,
mémoire, disque) pour faire planter l'hôte.

**Défense** : Définir des resource limits, utiliser les cgroups

#### 5. Lateral movement

L'attaquant compromet un conteneur et l'utilise comme point d'entrée
pour attaquer d'autres conteneurs ou services.

**Défense** : Isolation réseau stricte, network policies, principe
de moindre privilège

> **À RETENIR**
>
> La sécurité des conteneurs ne se limite pas au scan de
> vulnérabilités. C'est une approche en profondeur (defense in depth)
> qui nécessite des contrôles à chaque niveau : build, runtime,
> réseau, données.
{style="note"}

---

## 11.2 Container Scanning avec Trivy

### L'analogie du contrôle technique automobile

Quand vous achetez une voiture d'occasion, vous faites (normalement)
un contrôle technique pour vérifier qu'il n'y a pas de problèmes
cachés. Le scanner de conteneurs, c'est exactement la même chose : il
"radiographie" votre image Docker pour y détecter tout ce qui ne va
pas.

Trivy, c'est votre mécanicien automatique. Il va inspecter chaque
composant de votre image : le système d'exploitation, les
bibliothèques, les dépendances applicatives, et même les fichiers de
configuration.

### Installation de Trivy

Trivy est un scanner de vulnérabilités open-source développé par
Aqua Security. Il est gratuit, rapide, et incroyablement facile à
utiliser.

<tabs>
<tab title="Linux">

```bash
# Téléchargement du binaire
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/\
public.key | sudo apt-key add -

echo "deb https://aquasecurity.github.io/trivy-repo/deb \
$(lsb_release -sc) main" | \
sudo tee -a /etc/apt/sources.list.d/trivy.list

# Installation
sudo apt-get update
sudo apt-get install trivy
```

</tab>
<tab title="macOS">

```bash
# Via Homebrew
brew install aquasecurity/trivy/trivy
```

</tab>
<tab title="Docker">

```bash
# Utiliser Trivy comme conteneur
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy:latest image mon-image:latest
```

</tab>
</tabs>

### Exemple pratique : Premier scan

Imaginons que nous avons l'image suivante :

```docker
# Dockerfile de notre application
FROM php:8.1-apache

# Installation de dépendances
RUN apt-get update && apt-get install -y \
    libpq-dev \
    && docker-php-ext-install pdo pdo_pgsql

COPY . /var/www/html/

EXPOSE 80
```

Construisons et scannons cette image :

```bash
# Construction de l'image
docker build -t mon-app-php:1.0 .

# Scan de l'image avec Trivy
trivy image mon-app-php:1.0
```

Le résultat ressemble à ceci (exemple réel) :

```
mon-app-php:1.0 (debian 11.6)

Total: 187 (UNKNOWN: 0, LOW: 89, MEDIUM: 63, HIGH: 29, CRITICAL: 6)

┌───────────────┬────────────────┬──────────┬────────────┬──────────┐
│   Library     │ Vulnerability  │ Severity │  Installed │  Fixed   │
├───────────────┼────────────────┼──────────┼────────────┼──────────┤
│ libssl1.1     │ CVE-2023-0464  │ CRITICAL │ 1.1.1n     │ 1.1.1t   │
│ openssl       │ CVE-2023-0465  │ HIGH     │ 1.1.1n     │ 1.1.1t   │
│ curl          │ CVE-2023-27533 │ HIGH     │ 7.74.0     │ 7.74.0-2 │
│ postgresql-14 │ CVE-2023-2454  │ MEDIUM   │ 14.5       │ 14.8     │
└───────────────┴────────────────┴──────────┴────────────┴──────────┘
```

Aïe ! Notre image contient 187 vulnérabilités dont 6 critiques. C'est
beaucoup trop.

### Comprendre le rapport Trivy

Trivy classe les vulnérabilités en 5 niveaux de sévérité :

```mermaid
graph LR
    A[UNKNOWN] -->|Non évaluée| B[Score: N/A]
    C[LOW] -->|Impact faible| D[Score: 0.1-3.9]
    E[MEDIUM] -->|Impact modéré| F[Score: 4.0-6.9]
    G[HIGH] -->|Impact important| H[Score: 7.0-8.9]
    I[CRITICAL] -->|Impact catastrophique| J[Score: 9.0-10.0]
    
    style I fill:#f00
    style G fill:#f90
    style E fill:#ff0
```

#### Focus sur une vulnérabilité critique

```yaml
CVE-2023-0464 - OpenSSL Buffer Overflow
  Severity: CRITICAL (9.8/10)
  Package: libssl1.1
  Installed: 1.1.1n
  Fixed: 1.1.1t
  
  Description:
    Un buffer overflow dans la fonction X509_verify_cert()
    permet à un attaquant d'exécuter du code arbitraire
    en fournissant un certificat malformé.
    
  Attack Vector: Network (exploitable à distance)
  Complexity: Low (facile à exploiter)
  
  CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H
```

Cette vulnérabilité est extrêmement dangereuse car :
1. Elle est exploitable à distance (AV:N - Attack Vector Network)
2. Aucune authentification requise (PR:N - Privilege Required None)
3. Impact sur confidentialité, intégrité et disponibilité (C:H/I:H/A:H)

### Scan ciblé et options avancées

<procedure title="Scanner uniquement les vulnérabilités critiques">
<step>

Filtrer par sévérité pour se concentrer sur l'essentiel :

```bash
# Afficher uniquement CRITICAL et HIGH
trivy image --severity CRITICAL,HIGH mon-app-php:1.0
```

</step>
<step>

Générer un rapport JSON pour automatisation :

```bash
# Export en JSON pour traitement automatique
trivy image --format json \
  --output report.json \
  mon-app-php:1.0
```

</step>
<step>

Ignorer les CVEs non corrigées :

```bash
# Fichier .trivyignore
# CVE sans correctif disponible pour Debian 11
CVE-2023-1234
CVE-2023-5678
```

```bash
# Scan avec fichier d'ignore
trivy image --ignorefile .trivyignore mon-app-php:1.0
```

</step>
</procedure>

### Scan des fichiers de configuration

Trivy ne scanne pas seulement les images Docker. Il peut aussi
analyser vos fichiers de configuration pour détecter des
mauvaises pratiques :

```bash
# Scan d'un Dockerfile
trivy config Dockerfile

# Scan d'un docker-compose.yml
trivy config docker-compose.yml

# Scan de Kubernetes manifests
trivy config k8s/deployment.yaml
```

Exemple de problème détecté :

```yaml
# docker-compose.yml vulnérable
version: '3.8'
services:
  app:
    image: mon-app:latest
    privileged: true  # DANGER: mode privilégié
    network_mode: host  # DANGER: pas d'isolation réseau
```

Trivy va détecter :

```
docker-compose.yml
  
  MEDIUM: Container is running in privileged mode
    Container has elevated privileges which increases 
    the attack surface
    
  HIGH: Container shares the host network stack
    No network isolation between container and host
```

### Intégration dans le pipeline CI/CD

Voici comment intégrer Trivy dans GitHub Actions :

```yaml
# .github/workflows/security-scan.yml
name: Security Scan

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  trivy-scan:
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout du code
        uses: actions/checkout@v3
      
      - name: Build de l'image Docker
        run: |
          docker build -t mon-app:${{ github.sha }} .
      
      - name: Scan avec Trivy
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: 'mon-app:${{ github.sha }}'
          format: 'sarif'
          output: 'trivy-results.sarif'
          severity: 'CRITICAL,HIGH'
      
      - name: Upload des résultats
        uses: github/codeql-action/upload-sarif@v2
        with:
          sarif_file: 'trivy-results.sarif'
      
      - name: Fail si vulnérabilités critiques
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: 'mon-app:${{ github.sha }}'
          format: 'table'
          exit-code: '1'  # Échoue si vulnérabilités trouvées
          severity: 'CRITICAL'
```

Ce workflow va :
1. Construire l'image
2. La scanner avec Trivy
3. Uploader les résultats dans GitHub Security
4. **Bloquer** le merge si des vulnérabilités critiques sont trouvées

### Théorie : Comment fonctionne Trivy ?

Trivy utilise plusieurs bases de données de vulnérabilités :

```plantuml
@startuml
skinparam componentStyle rectangle

database "CVE Databases" {
    [NVD] as nvd
    [Alpine SecDB] as alpine
    [Debian Security] as debian
    [Red Hat Security] as redhat
}

component "Trivy Scanner" {
    [Image Analyzer] as analyzer
    [Package Detector] as detector
    [Vulnerability Matcher] as matcher
}

artifact "Image Docker" as image

image --> analyzer : Extraction des layers
analyzer --> detector : Liste des packages
detector --> matcher : Matching avec CVEs
matcher --> nvd
matcher --> alpine
matcher --> debian
matcher --> redhat

matcher --> [Rapport] : Vulnérabilités détectées

@enduml
```

Le processus de scan se déroule en 4 étapes :

1. **Extraction** : Trivy décompresse les layers de l'image pour
   accéder au filesystem

2. **Détection** : Il identifie tous les packages installés :
    - Packages OS (dpkg, rpm, apk)
    - Bibliothèques de langage (npm, pip, gems, composer)
    - Binaires statiques

3. **Matching** : Pour chaque package, il cherche dans les bases
   de CVEs s'il existe des vulnérabilités connues pour cette version

4. **Scoring** : Il calcule le score de sévérité (CVSS) et génère
   le rapport

### Bonnes pratiques avec Trivy

> **CONSEIL**
>
> Scannez vos images à trois moments différents :
> 1. En local pendant le développement (feedback rapide)
> 2. Dans la CI/CD avant le merge (gate de qualité)
> 3. Régulièrement en production (nouvelles CVEs découvertes)
     {style="tip"}

> **ATTENTION**
>
> Une image peut être "propre" aujourd'hui et contenir des CVEs
> critiques demain. Une nouvelle vulnérabilité peut être découverte
> à tout moment. C'est pourquoi il faut re-scanner régulièrement les
> images déployées en production.
{style="warning"}

```bash
# Script de scan régulier (à exécuter via cron)
#!/bin/bash

# Liste des images en production
IMAGES=(
    "mon-app-api:v1.5.3"
    "mon-app-web:v2.1.0"
    "mon-app-worker:v1.8.2"
)

for image in "${IMAGES[@]}"; do
    echo "Scanning $image..."
    
    # Scan et sauvegarde du rapport
    trivy image \
        --severity CRITICAL,HIGH \
        --format json \
        --output "reports/${image//:/v}.json" \
        "$image"
    
    # Alerte si vulnérabilités critiques
    CRITICAL=$(jq '.Results[].Vulnerabilities[] | 
                  select(.Severity=="CRITICAL") | 
                  .VulnerabilityID' \
                  "reports/${image//:/v}.json" | wc -l)
    
    if [ $CRITICAL -gt 0 ]; then
        echo "ALERT: $CRITICAL CRITICAL vulnerabilities in $image"
        # Envoyer notification (Slack, email, etc.)
    fi
done
```

---

## 11.3 Bonnes pratiques de construction d'images

### L'analogie de la maison écologique

Construire une image Docker sécurisée, c'est comme construire une
maison écologique et minimaliste. Vous ne voulez que l'essentiel :
pas de pièces inutiles, pas de matériaux toxiques, une isolation
optimale, et des fondations solides.

Une image bloated (boursouflée) avec plein de packages inutiles,
c'est comme une maison avec 20 pièces dont vous n'utilisez que 3 :
vous payez le chauffage pour rien, vous avez plus de surface à
nettoyer, et chaque pièce vide est un endroit où un cambrioleur
pourrait se cacher.

### Principe 1 : Utilisez des images de base minimales

**Le problème** : Les images standard comme `ubuntu:latest` ou
`debian:latest` contiennent des centaines de packages dont vous n'avez
pas besoin. Plus vous avez de packages, plus vous avez de surface
d'attaque.

Comparaison de tailles :

```
ubuntu:22.04        → 77 MB   (contient apt, systemd, bash, ...)
alpine:3.18         → 7 MB    (seulement le strict minimum)
distroless/python3  → 52 MB   (Python + libc, rien d'autre)
scratch             → 0 MB    (vide, pour binaires statiques)
```

**Exemple concret** : Application Node.js

<tabs>
<tab title="Mauvais (lourde)">

```docker
# Image complète Ubuntu - 1.2 GB !
FROM ubuntu:22.04

# Installation de Node depuis les sources
RUN apt-get update && apt-get install -y \
    curl \
    build-essential \
    python3 \
    git \
    vim \
    nano \
    wget

RUN curl -sL https://deb.nodesource.com/setup_18.x | bash -
RUN apt-get install -y nodejs

WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .

CMD ["node", "server.js"]
```

Résultat : Image de **1.2 GB** avec des dizaines de packages inutiles
(vim, nano, git, build-essential) qui ne servent à rien en production.

</tab>
<tab title="Bon (légère)">

```docker
# Image Alpine - seulement 180 MB
FROM node:18-alpine

# Création d'un utilisateur non-root
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

WORKDIR /app

# Installation des dépendances en tant que root
COPY package*.json ./
RUN npm ci --only=production && \
    npm cache clean --force

# Copie de l'application
COPY --chown=nodejs:nodejs . .

# Bascule vers utilisateur non-root
USER nodejs

EXPOSE 3000
CMD ["node", "server.js"]
```

Résultat : Image de **180 MB** (7x plus petite), temps de scan
divisé par 3, moins de vulnérabilités détectées.

</tab>
<tab title="Meilleur (distroless)">

```docker
# Multi-stage build avec distroless
FROM node:18-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

COPY . .

# Image finale ultra-légère
FROM gcr.io/distroless/nodejs18-debian11

WORKDIR /app
COPY --from=builder /app /app

USER nonroot
CMD ["server.js"]
```

Résultat : Image de **120 MB**, pas de shell (impossible d'exécuter
des commandes si compromis), sécurité maximale.

</tab>
</tabs>

### Principe 2 : Multi-stage builds pour réduire la surface

Les **multi-stage builds** permettent de séparer l'environnement de
build (qui nécessite des outils de compilation) de l'environnement
de production (qui ne contient que le strict nécessaire).

Pensez-y comme une usine de fabrication de voitures. Vous avez
besoin de machines-outils, de robots, de chaînes d'assemblage pour
CONSTRUIRE la voiture. Mais le client final n'a pas besoin de tout
ça : il veut juste la voiture finie.

**Exemple avec une application Go** :

```docker
# Stage 1: Build (contient Go compiler, git, make, etc.)
FROM golang:1.21-alpine AS builder

WORKDIR /build

# Copie des fichiers de dépendances
COPY go.mod go.sum ./
RUN go mod download

# Copie du code source
COPY . .

# Compilation en binaire statique
RUN CGO_ENABLED=0 GOOS=linux go build \
    -ldflags='-w -s' \
    -o app .

# Stage 2: Production (seulement le binaire)
FROM scratch

# Certificats SSL pour les requêtes HTTPS
COPY --from=builder \
    /etc/ssl/certs/ca-certificates.crt \
    /etc/ssl/certs/

# Copie du binaire compilé
COPY --from=builder /build/app /app

# Utilisateur non-root
USER 65534:65534

ENTRYPOINT ["/app"]
```

Résultat final : Une image de **12 MB** contenant uniquement le
binaire compilé. Pas de compilateur Go, pas de code source, pas de
git, rien. Juste ce qui est strictement nécessaire pour exécuter
l'application.

Comparaison :
- Image avec Golang → 1.2 GB (avec compilateur)
- Image multi-stage → 12 MB (binaire seul)
- **Réduction de 99%** !

### Principe 3 : Ne jamais exécuter en root

Par défaut, les processus dans un conteneur Docker s'exécutent en
tant que root (UID 0). C'est une très mauvaise pratique de sécurité.

Pourquoi ? Si un attaquant compromet votre application, il obtient
immédiatement des privilèges root DANS le conteneur. Et avec un peu
de chance (une kernel vulnerability, une mauvaise configuration),
il peut escalader ses privilèges vers l'hôte.

**La bonne pratique** : Créer et utiliser un utilisateur non-root.

```docker
FROM node:18-alpine

# Création d'un utilisateur dédié
# UID 1001 (non privilégié)
RUN addgroup -g 1001 -S appgroup && \
    adduser -S appuser -u 1001 -G appgroup

WORKDIR /app

# Installation des dépendances (encore en root)
COPY package*.json ./
RUN npm ci --only=production && \
    chown -R appuser:appgroup /app

# Copie de l'application avec le bon ownership
COPY --chown=appuser:appgroup . .

# IMPORTANT: Basculer vers utilisateur non-root
USER appuser

EXPOSE 3000
CMD ["node", "server.js"]
```

Vérification :

```bash
# Lancer le conteneur
docker run -d --name test-user mon-app:latest

# Vérifier quel utilisateur exécute le processus
docker exec test-user whoami
# Output: appuser (et non "root" !)

# Vérifier l'UID
docker exec test-user id
# Output: uid=1001(appuser) gid=1001(appgroup)
```

> **ATTENTION**
>
> Si votre application doit écouter sur un port < 1024 (ex: 80, 443),
> elle ne pourra PAS le faire en tant que non-root. Solutions :
> 1. Utiliser un reverse proxy (Nginx) qui tourne en root
> 2. Exposer un port > 1024 (ex: 3000) et mapper vers 80 via Docker
> 3. Utiliser la capability `CAP_NET_BIND_SERVICE`
     {style="warning"}

### Principe 4 : Ne JAMAIS mettre de secrets dans les layers

Chaque instruction dans un Dockerfile crée un "layer" (couche). Ces
layers sont persistants et visibles par n'importe qui ayant accès à
l'image.

**Mauvaise pratique (TRÈS DANGEREUSE)** :

```docker
FROM php:8.1-apache

# DANGER: Secret hardcodé dans un layer
ENV DATABASE_PASSWORD=SuperSecretPassword123
ENV API_KEY=sk_live_abc123xyz789

# Même si vous supprimez plus tard, c'est trop tard !
COPY . /var/www/html/
```

Le secret reste dans l'historique des layers :

```bash
# N'importe qui peut voir l'historique
docker history mon-app:latest

IMAGE          CREATED          SIZE      COMMENT
abc123...      2 minutes ago    5MB       ENV DATABASE_PASSWORD=...
def456...      3 minutes ago    150MB     /bin/sh -c apt-get update
```

```bash
# Extraction manuelle du layer
docker save mon-app:latest -o image.tar
tar -xf image.tar
# On peut lire tous les layers et trouver les secrets !
```

**Les bonnes pratiques** :

<procedure title="Gestion sécurisée des secrets">
<step>

Utiliser des variables d'environnement au runtime :

```bash
# Passer le secret au lancement du conteneur
docker run -e DATABASE_PASSWORD="$DB_PASS" mon-app:latest
```

</step>
<step>

Utiliser Docker secrets (Swarm) :

```yaml
# docker-compose.yml avec secrets
version: '3.8'

services:
  app:
    image: mon-app:latest
    secrets:
      - db_password
      - api_key

secrets:
  db_password:
    external: true
  api_key:
    external: true
```

```bash
# Création des secrets
echo "MonMotDePasseSecret" | \
  docker secret create db_password -

# Le secret est monté dans /run/secrets/
# et n'est PAS dans l'image
```

</step>
<step>

Utiliser un gestionnaire de secrets externe :

```php
<?php
// Récupération depuis Vault au démarrage
$vault = new \Vault\Client();
$secrets = $vault->read('secret/data/myapp');

$dbPassword = $secrets['password'];
$apiKey = $secrets['api_key'];
```

</step>
</procedure>

### Principe 5 : Utiliser .dockerignore

Le fichier `.dockerignore` fonctionne comme `.gitignore` : il
indique à Docker quels fichiers ne doivent PAS être copiés dans
l'image.

Pourquoi c'est important ?
1. **Sécurité** : Éviter de copier des secrets accidentellement
2. **Performance** : Réduire la taille du contexte de build
3. **Optimisation** : Améliorer les performances du cache Docker

```.docker
# .dockerignore

# Secrets et configuration locale
.env
.env.local
*.key
*.pem
secrets/

# Git et versioning
.git/
.gitignore

# IDE et éditeurs
.vscode/
.idea/
*.swp

# Fichiers de build
node_modules/
vendor/
dist/
build/

# Documentation
README.md
docs/

# Tests
tests/
*.test.js

# Logs
*.log
logs/
```

### Principe 6 : Signature et vérification des images

Docker Content Trust permet de signer vos images pour garantir leur
intégrité et leur provenance.

```bash
# Activation de Docker Content Trust
export DOCKER_CONTENT_TRUST=1

# Push d'une image (sera automatiquement signée)
docker push mon-registry.com/mon-app:v1.0.0

# Vous serez invité à créer une clé de signature
# Cette clé est stockée localement de manière sécurisée
```

Quand DCT est activé, Docker refuse de pull des images non signées :

```bash
# Tentative de pull d'une image non signée
docker pull malicious-image:latest

Error: remote trust data does not exist for
malicious-image: not signed
```

### Template de Dockerfile sécurisé

Voici un template que vous pouvez réutiliser :

```docker
# ===================================
# Stage 1: Dependencies
# ===================================
FROM node:18-alpine AS deps

WORKDIR /app

# Installation des dépendances
COPY package.json package-lock.json ./
RUN npm ci --only=production && \
    npm cache clean --force

# ===================================
# Stage 2: Build
# ===================================
FROM node:18-alpine AS builder

WORKDIR /app

# Copie des dépendances du stage précédent
COPY --from=deps /app/node_modules ./node_modules
COPY . .

# Build de l'application
RUN npm run build

# ===================================
# Stage 3: Production
# ===================================
FROM node:18-alpine AS runner

# Mise à jour des packages de sécurité
RUN apk update && \
    apk upgrade && \
    apk add --no-cache dumb-init && \
    rm -rf /var/cache/apk/*

# Création d'un utilisateur non-root
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

WORKDIR /app

# Copie des fichiers nécessaires
COPY --from=builder --chown=nodejs:nodejs \
    /app/dist ./dist
COPY --from=deps --chown=nodejs:nodejs \
    /app/node_modules ./node_modules
COPY --chown=nodejs:nodejs package.json ./

# Bascule vers utilisateur non-root
USER nodejs

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s \
  CMD node healthcheck.js || exit 1

# Exposition du port (> 1024 car non-root)
EXPOSE 3000

# Utilisation de dumb-init pour gérer les signaux
ENTRYPOINT ["dumb-init", "--"]
CMD ["node", "dist/server.js"]
```

> **BONNES PRATIQUES**
>
> - Utilisez des images minimales (Alpine, Distroless)
> - Multi-stage builds systématiquement
> - Jamais de processus root
> - Pas de secrets dans les layers
> - .dockerignore exhaustif
> - Signez vos images
> - Health checks pour la résilience
> - Updates réguliers des images de base
    {style="tip"}

---

## 11.4 Gestion des secrets

### L'histoire du trousseau de clés

Imaginez que vous gérez un immeuble avec 50 appartements. Vous avez
besoin de clés pour accéder à chaque appartement en cas d'urgence.
Qu'est-ce qui est le plus sûr ?

A) Graver toutes les clés dans le béton de la porte d'entrée
B) Les laisser sous le paillasson de chaque porte
C) Les mettre dans un coffre-fort sécurisé dans votre bureau

Évidemment, la réponse est C. Pourtant, beaucoup de développeurs font
l'équivalent de A ou B avec leurs secrets Docker.

### Les anti-patterns à éviter absolument

#### Anti-pattern 1 : Hardcoder dans le Dockerfile

```docker
# NE JAMAIS FAIRE ÇA !
FROM php:8.1-apache

ENV DATABASE_HOST=prod-db.example.com
ENV DATABASE_USER=admin
ENV DATABASE_PASSWORD=SuperSecret123!
ENV API_KEY=sk_live_51H4...abc123

COPY . /var/www/html/
```

Problèmes :
- Les secrets sont visibles dans `docker history`
- Ils sont stockés dans l'image pour toujours
- Impossible de faire un rotate sans rebuild
- Si l'image leak, vos secrets leakent

#### Anti-pattern 2 : Copier un fichier .env

```docker
# Toujours aussi mauvais !
FROM node:18-alpine

WORKDIR /app
COPY .env .env    # DANGER !
COPY . .

CMD ["npm", "start"]
```

Le fichier `.env` avec vos secrets est maintenant dans l'image.
N'importe qui avec accès à l'image peut l'extraire.

#### Anti-pattern 3 : Variables d'environnement dans docker-compose.yml

```yaml
# docker-compose.yml commité dans Git
version: '3.8'
services:
  app:
    image: mon-app:latest
    environment:
      DATABASE_PASSWORD: SuperSecret123!  # NON !
      API_KEY: sk_live_abc123              # NON !
```

Si ce fichier est commité dans Git, vos secrets sont dans l'historique
pour toujours.

### Solution 1 : Variables d'environnement au runtime

La première étape : ne JAMAIS mettre de secrets dans l'image. Les
passer au moment de l'exécution.

```yaml
# docker-compose.yml (versionné)
version: '3.8'
services:
  app:
    image: mon-app:latest
    environment:
      DATABASE_HOST: postgres
      DATABASE_PORT: 5432
      # Les secrets viennent de variables d'environnement
      DATABASE_PASSWORD: ${DATABASE_PASSWORD}
      API_KEY: ${API_KEY}
```

```bash
# .env.local (NON versionné, dans .gitignore)
DATABASE_PASSWORD=SuperSecret123!
API_KEY=sk_live_abc123
```

```bash
# Lancement avec les secrets
docker-compose --env-file .env.local up -d
```

Avantages :
- Les secrets ne sont pas dans l'image
- Faciles à changer sans rebuild
- Différents secrets par environnement

Inconvénients :
- Visibles dans `docker inspect`
- Visibles dans les logs de démarrage
- Accessibles aux processus enfants

### Solution 2 : Docker Secrets (Swarm)

Docker Swarm offre un système de gestion de secrets intégré. Les
secrets sont chiffrés au repos et en transit, et montés dans un
filesystem en mémoire `/run/secrets/`.

<procedure title="Utiliser Docker Secrets">
<step>

Initialiser un cluster Swarm :

```bash
# Sur le manager node
docker swarm init
```

</step>
<step>

Créer les secrets :

```bash
# Depuis un fichier
docker secret create db_password ./db_password.txt

# Depuis stdin
echo "SuperSecret123!" | \
  docker secret create db_password -

# Vérifier
docker secret ls
```

</step>
<step>

Utiliser les secrets dans un service :

```yaml
# docker-stack.yml
version: '3.8'

services:
  app:
    image: mon-app:latest
    secrets:
      - db_password
      - api_key
    environment:
      # Chemin vers le secret monté
      DATABASE_PASSWORD_FILE: /run/secrets/db_password
      API_KEY_FILE: /run/secrets/api_key

secrets:
  db_password:
    external: true
  api_key:
    external: true
```

</step>
<step>

Déployer la stack :

```bash
docker stack deploy -c docker-stack.yml mon-app
```

</step>
<step>

Lire les secrets dans l'application :

```php
<?php
// src/Database.php

class Database {
    private string $password;
    
    public function __construct() {
        // Lecture depuis le fichier de secret
        $passwordFile = getenv('DATABASE_PASSWORD_FILE');
        
        if ($passwordFile && file_exists($passwordFile)) {
            // Le secret est dans /run/secrets/
            $this->password = trim(
                file_get_contents($passwordFile)
            );
        } else {
            // Fallback pour dev local
            $this->password = getenv('DATABASE_PASSWORD');
        }
    }
}
```

</step>
</procedure>

Avantages :
- Chiffrement au repos (dans le Raft store)
- Chiffrement en transit (TLS mutuel)
- Monté en mémoire (tmpfs), jamais écrit sur disque
- Rotation facile des secrets
- Logs d'audit

### Solution 3 : Kubernetes Secrets

Si vous utilisez Kubernetes au lieu de Swarm :

```yaml
# secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
type: Opaque
stringData:
  database-password: SuperSecret123!
  api-key: sk_live_abc123
```

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mon-app
spec:
  template:
    spec:
      containers:
      - name: app
        image: mon-app:latest
        env:
        - name: DATABASE_PASSWORD
          valueFrom:
            secretKeyRef:
              name: app-secrets
              key: database-password
        - name: API_KEY
          valueFrom:
            secretKeyRef:
              name: app-secrets
              key: api-key
```

Ou monter comme fichier :

```yaml
volumeMounts:
- name: secrets
  mountPath: "/etc/secrets"
  readOnly: true

volumes:
- name: secrets
  secret:
    secretName: app-secrets
```

### Solution 4 : Gestionnaires de secrets externes

Pour une sécurité maximale, utilisez un gestionnaire de secrets
dédié comme HashiCorp Vault, AWS Secrets Manager, ou Azure Key Vault.

#### Exemple avec HashiCorp Vault

<tabs>
<tab title="Configuration Vault">

```bash
# Lancer Vault en mode dev (pour tests)
docker run -d --name=vault \
  --cap-add=IPC_LOCK \
  -e 'VAULT_DEV_ROOT_TOKEN_ID=mytoken' \
  -p 8200:8200 \
  vault:latest

# Stocker des secrets
export VAULT_ADDR='http://127.0.0.1:8200'
export VAULT_TOKEN='mytoken'

vault kv put secret/myapp \
  database_password="SuperSecret123!" \
  api_key="sk_live_abc123"
```

</tab>
<tab title="Application PHP">

```php
<?php
// src/VaultClient.php

use GuzzleHttp\Client;

class VaultClient {
    private Client $http;
    private string $token;
    
    public function __construct(
        string $vaultAddr,
        string $vaultToken
    ) {
        $this->http = new Client([
            'base_uri' => $vaultAddr
        ]);
        $this->token = $vaultToken;
    }
    
    public function getSecret(string $path): array {
        $response = $this->http->get(
            "/v1/secret/data/{$path}",
            [
                'headers' => [
                    'X-Vault-Token' => $this->token
                ]
            ]
        );
        
        $data = json_decode(
            $response->getBody(),
            true
        );
        
        return $data['data']['data'];
    }
}

// Utilisation
$vault = new VaultClient(
    getenv('VAULT_ADDR'),
    getenv('VAULT_TOKEN')  // Seulement le token, pas les secrets
);

$secrets = $vault->getSecret('myapp');
$dbPassword = $secrets['database_password'];
```

</tab>
<tab title="Sidecar Pattern">

Pour Kubernetes, utilisez le pattern "sidecar" avec Vault Agent :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mon-app
spec:
  template:
    metadata:
      annotations:
        vault.hashicorp.com/agent-inject: "true"
        vault.hashicorp.com/role: "myapp"
        vault.hashicorp.com/agent-inject-secret-config: \
          "secret/data/myapp"
    spec:
      containers:
      - name: app
        image: mon-app:latest
        # Les secrets sont automatiquement injectés
        # dans /vault/secrets/config
```

Le Vault Agent injecte automatiquement les secrets et les rafraîchit
régulièrement.

</tab>
</tabs>

### Rotation des secrets

Les secrets doivent être changés régulièrement (rotation). Voici un
script pour automatiser la rotation avec Docker Secrets :

```bash
#!/bin/bash
# rotate-secret.sh

SECRET_NAME=$1
NEW_VALUE=$2

if [ -z "$SECRET_NAME" ] || [ -z "$NEW_VALUE" ]; then
    echo "Usage: $0 <secret_name> <new_value>"
    exit 1
fi

# Créer un nouveau secret avec suffixe timestamp
TIMESTAMP=$(date +%s)
NEW_SECRET_NAME="${SECRET_NAME}_${TIMESTAMP}"

echo "$NEW_VALUE" | docker secret create "$NEW_SECRET_NAME" -

# Obtenir la liste des services utilisant l'ancien secret
SERVICES=$(docker service ls --format "{{.Name}}" | \
  xargs -I {} docker service inspect {} --format \
  '{{.Spec.Name}}:{{range .Spec.TaskTemplate.ContainerSpec.Secrets}}{{.SecretName}}{{end}}' | \
  grep "$SECRET_NAME" | cut -d: -f1)

# Mettre à jour chaque service
for service in $SERVICES; do
    echo "Updating $service..."
    
    # Retirer l'ancien secret et ajouter le nouveau
    docker service update \
        --secret-rm "$SECRET_NAME" \
        --secret-add "source=${NEW_SECRET_NAME},target=${SECRET_NAME}" \
        "$service"
done

echo "Rotation complete. Old secret can be removed in 24h."
echo "docker secret rm $SECRET_NAME"
```

### Checklist de sécurité des secrets

> **CHECKLIST**
>
> - [ ] Jamais de secrets dans le Dockerfile
> - [ ] Jamais de secrets dans l'image
> - [ ] .env dans .gitignore
> - [ ] Utilisation de Docker Secrets ou équivalent
> - [ ] Secrets différents par environnement
> - [ ] Rotation régulière des secrets (tous les 90 jours)
> - [ ] Logs d'audit de l'accès aux secrets
> - [ ] Chiffrement des secrets au repos
> - [ ] Accès aux secrets limité (principe de moindre privilège)
> - [ ] Backup sécurisé des secrets
    {style="note"}

---

## 11.5 Runtime Security

### L'analogie de la ceinture de sécurité

Vous avez acheté une voiture ultra-sécurisée : airbags, ABS, contrôle
de stabilité. Mais si vous ne mettez pas votre ceinture de sécurité,
tout ça ne sert à rien en cas d'accident.

La runtime security, c'est la ceinture de sécurité de vos conteneurs.
Même si votre image est parfaite, il faut ajouter des protections
au moment de l'exécution pour limiter les dégâts en cas de
compromission.

### AppArmor : Le garde du corps de vos conteneurs

AppArmor est un système de contrôle d'accès obligatoire (MAC -
Mandatory Access Control) pour Linux. Il définit ce qu'un processus
a le DROIT de faire.

Pensez à AppArmor comme un vigile à l'entrée d'une boîte de nuit :
il a une liste précise de ce qui est autorisé et de ce qui ne l'est
pas. Même si quelqu'un essaie de forcer, le vigile ne le laissera
pas passer.

#### Profil AppArmor par défaut

Docker applique automatiquement un profil AppArmor par défaut
(`docker-default`) qui bloque les actions dangereuses :

```bash
# Vérifier le profil actif
docker run --rm alpine cat /proc/self/attr/current
# Output: docker-default (enforce)
```

Ce profil bloque notamment :
- Montage de filesystems
- Accès aux devices raw
- Modification de la configuration kernel
- Chargement de modules kernel

#### Créer un profil AppArmor personnalisé

Imaginons qu'on veut bloquer l'accès réseau pour un conteneur de
traitement de données qui n'a pas besoin d'Internet :

```bash
# /etc/apparmor.d/docker-no-network

#include <tunables/global>

profile docker-no-network flags=(attach_disconnected,mediate_deleted) {
  #include <abstractions/base>
  
  # Blocage de tout le réseau
  deny network inet,
  deny network inet6,
  
  # Autoriser seulement les fichiers nécessaires
  /app/** r,
  /data/** rw,
  /tmp/** rw,
  
  # Autoriser les libs système
  /lib/** mr,
  /usr/lib/** mr,
  
  # Blocage de tout le reste
  /** r,
}
```

Chargement et utilisation :

```bash
# Charger le profil
sudo apparmor_parser -r -W /etc/apparmor.d/docker-no-network

# Lancer un conteneur avec ce profil
docker run --rm \
  --security-opt "apparmor=docker-no-network" \
  mon-app:latest
```

Si l'application essaie de faire une requête réseau :

```bash
# Depuis le conteneur
curl https://example.com

# Erreur: Permission denied (Blocked by AppArmor)
```

### SELinux : L'alternative à AppArmor

SELinux (Security-Enhanced Linux) est le système équivalent sur
Red Hat, CentOS, et Fedora. Il fonctionne avec des "contextes" et
des "labels".

```bash
# Vérifier le contexte SELinux d'un conteneur
docker run --rm centos:7 cat /proc/self/attr/current
# Output: system_u:system_r:svirt_lxc_net_t:s0:c123,c456
```

Le label `svirt_lxc_net_t` signifie que le conteneur a des
permissions limitées et ne peut pas accéder aux fichiers de l'hôte.

### Seccomp : Filtrage des appels système

Seccomp (Secure Computing Mode) permet de filtrer les appels système
(syscalls) qu'un processus peut effectuer.

Un conteneur n'a généralement pas besoin de faire des appels comme
`reboot()`, `swapon()`, ou `mount()`. Seccomp permet de les bloquer.

#### Profil Seccomp par défaut

Docker applique un profil seccomp par défaut qui bloque environ 50
syscalls dangereux sur les 300+ disponibles.

```bash
# Lancer sans seccomp (DANGEREUX, pour tests seulement)
docker run --rm --security-opt seccomp=unconfined alpine

# Avec le profil par défaut (recommandé)
docker run --rm alpine
```

#### Créer un profil Seccomp personnalisé

```json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "architectures": [
    "SCMP_ARCH_X86_64",
    "SCMP_ARCH_X86"
  ],
  "syscalls": [
    {
      "names": [
        "read",
        "write",
        "open",
        "close",
        "stat",
        "fstat",
        "lstat",
        "poll",
        "lseek",
        "mmap",
        "mprotect",
        "munmap",
        "brk",
        "rt_sigaction",
        "rt_sigprocmask",
        "access",
        "exit",
        "exit_group"
      ],
      "action": "SCMP_ACT_ALLOW"
    }
  ]
}
```

Ce profil bloque TOUS les appels système sauf ceux explicitement
autorisés (whitelist).

Utilisation :

```bash
docker run --rm \
  --security-opt seccomp=./seccomp-profile.json \
  mon-app:latest
```

### Linux Capabilities : Le juste nécessaire

Les Linux Capabilities permettent de donner des privilèges
spécifiques sans donner root complet.

Par défaut, Docker DROP la majorité des capabilities dangereuses :

```yaml
# Capabilities droppées par défaut
CAP_SYS_MODULE      # Charger modules kernel
CAP_SYS_RAWIO       # Accès raw aux devices
CAP_SYS_PTRACE      # Debugger autres processus
CAP_SYS_ADMIN       # Administration système
CAP_NET_ADMIN       # Administration réseau
# ... et beaucoup d'autres
```

#### Exemple : Application qui doit binder sur port 80

```bash
# Sans capability: ERREUR (port < 1024 réservé à root)
docker run --rm -p 80:80 --user 1001:1001 nginx
# Error: bind() to 0.0.0.0:80 failed: Permission denied

# Avec la capability CAP_NET_BIND_SERVICE: OK
docker run --rm -p 80:80 \
  --user 1001:1001 \
  --cap-add=CAP_NET_BIND_SERVICE \
  nginx
```

> **IMPORTANT**
>
> Donnez seulement les capabilities strictement nécessaires. Chaque
> capability est un point d'entrée potentiel pour un attaquant.
{style="warning"}

### Read-Only Filesystem

Rendre le filesystem read-only (lecture seule) empêche un attaquant
de modifier des fichiers ou d'installer des outils.

```bash
# Conteneur en lecture seule
docker run --rm \
  --read-only \
  --tmpfs /tmp \
  mon-app:latest
```

Si l'application a besoin d'écrire, utilisez `tmpfs` pour les zones
temporaires :

```yaml
# docker-compose.yml
version: '3.8'
services:
  app:
    image: mon-app:latest
    read_only: true
    tmpfs:
      - /tmp
      - /var/run
      - /var/cache
```

### Resource Limits : Éviter le DoS

Limitez les ressources pour éviter qu'un conteneur compromis n'épuise
toutes les ressources de l'hôte.

```yaml
# docker-compose.yml
version: '3.8'
services:
  app:
    image: mon-app:latest
    deploy:
      resources:
        limits:
          cpus: '0.50'        # Max 50% d'un CPU
          memory: 512M        # Max 512 MB RAM
        reservations:
          cpus: '0.25'        # Minimum garanti
          memory: 256M
    ulimits:
      nproc: 65535          # Max processes
      nofile:               # Max file descriptors
        soft: 20000
        hard: 40000
```

Test de dépassement :

```bash
# Fork bomb (DANGEREUX, ne pas faire en prod)
docker run --rm alpine sh -c ':(){ :|:& };:'

# Avec les limits: le conteneur crash sans affecter l'hôte
docker run --rm \
  --ulimit nproc=100 \
  alpine sh -c ':(){ :|:& };:'
```

### Template de sécurité runtime complète

```yaml
# docker-compose.prod.yml - Configuration sécurisée
version: '3.8'

services:
  app:
    image: mon-app:latest
    
    # Utilisateur non-root
    user: "1001:1001"
    
    # Filesystem read-only avec tmpfs
    read_only: true
    tmpfs:
      - /tmp:mode=1777
      - /var/cache:mode=0755
    
    # Security options
    security_opt:
      - no-new-privileges:true     # Pas d'escalade
      - apparmor=docker-default    # AppArmor actif
      - seccomp=default            # Seccomp actif
    
    # Drop toutes capabilities, add seulement nécessaires
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE  # Si besoin port < 1024
    
    # Resource limits
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 1G
          pids: 100
    
    # Restart policy
    restart: unless-stopped
    
    # Health check
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost/health"]
      interval: 30s
      timeout: 3s
      retries: 3
```

---

## 11.6 Intégration dans le Pipeline CI/CD

### L'analogie du contrôle qualité en usine

Dans une usine automobile, il y a des contrôles qualité à plusieurs
étapes :
1. Vérification des matières premières à réception
2. Contrôle pendant la fabrication
3. Test final avant livraison
4. Rappel si défaut découvert après vente

Pour vos conteneurs, c'est pareil : la sécurité doit être vérifiée
à chaque étape du pipeline.

### Architecture du pipeline sécurisé

```mermaid
graph LR
    A[Code commit] --> B[Lint & Tests]
    B --> C[Build image]
    C --> D[Scan Trivy]
    D -->|Pass| E[Scan Anchore]
    D -->|Fail| Z[Bloquer]
    E -->|Pass| F[Sign image]
    E -->|Fail| Z
    F --> G[Push registry]
    G --> H[Deploy staging]
    H --> I[Tests E2E]
    I -->|Pass| J[Manual approval]
    I -->|Fail| Z
    J --> K[Deploy prod]
    K --> L[Monitoring]
    
    style D fill:#f90
    style E fill:#f90
    style Z fill:#f00
```

### GitHub Actions : Pipeline complet

Voici un workflow GitHub Actions qui implémente toutes les bonnes
pratiques de sécurité :

```yaml
# .github/workflows/security-pipeline.yml
name: Security Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

env:
  IMAGE_NAME: mon-app
  REGISTRY: ghcr.io

jobs:
  # ========================================
  # Job 1: Lint et analyse statique
  # ========================================
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Lint du Dockerfile
        uses: hadolint/hadolint-action@v3.1.0
        with:
          dockerfile: Dockerfile
          failure-threshold: warning
  
  # ========================================
  # Job 2: Build de l'image
  # ========================================
  build:
    needs: lint
    runs-on: ubuntu-latest
    outputs:
      image-digest: ${{ steps.build.outputs.digest }}
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2
      
      - name: Login au registry
        uses: docker/login-action@v2
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v4
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=ref,event=branch
            type=ref,event=pr
            type=sha,prefix={{branch}}-
      
      - name: Build et push
        id: build
        uses: docker/build-push-action@v4
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          provenance: true
          sbom: true

  # ========================================
  # Job 3: Scan de vulnérabilités
  # ========================================
  security-scan:
    needs: build
    runs-on: ubuntu-latest
    
    steps:
      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: '${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:sha-${{ github.sha }}'
          format: 'sarif'
          output: 'trivy-results.sarif'
          severity: 'CRITICAL,HIGH'
      
      - name: Upload Trivy results to GitHub Security
        uses: github/codeql-action/upload-sarif@v2
        with:
          sarif_file: 'trivy-results.sarif'
      
      - name: Fail sur vulnérabilités critiques
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: '${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:sha-${{ github.sha }}'
          format: 'table'
          exit-code: '1'
          severity: 'CRITICAL'
          ignore-unfixed: true
  
  # ========================================
  # Job 4: Scan de configuration
  # ========================================
  config-scan:
    needs: build
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Run Trivy config scan
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'config'
          scan-ref: '.'
          format: 'sarif'
          output: 'trivy-config.sarif'
      
      - name: Upload config scan results
        uses: github/codeql-action/upload-sarif@v2
        with:
          sarif_file: 'trivy-config.sarif'
  
  # ========================================
  # Job 5: Scan des secrets
  # ========================================
  secret-scan:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
        with:
          fetch-depth: 0  # Full history
      
      - name: Gitleaks scan
        uses: gitleaks/gitleaks-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
  
  # ========================================
  # Job 6: Tests de sécurité runtime
  # ========================================
  runtime-tests:
    needs: [build, security-scan]
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Login au registry
        uses: docker/login-action@v2
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Test filesystem read-only
        run: |
          IMAGE="${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:sha-${{ github.sha }}"
          
          # Démarrer avec read-only
          docker run -d --name test \
            --read-only \
            --tmpfs /tmp \
            $IMAGE
          
          # Vérifier qu'on ne peut pas écrire
          if docker exec test touch /test.txt 2>/dev/null; then
            echo "FAIL: Filesystem should be read-only"
            exit 1
          fi
          
          echo "PASS: Filesystem is read-only"
          docker stop test
      
      - name: Test user non-root
        run: |
          IMAGE="${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:sha-${{ github.sha }}"
          
          # Vérifier que le processus ne tourne pas en root
          USER_ID=$(docker run --rm $IMAGE id -u)
          
          if [ "$USER_ID" = "0" ]; then
            echo "FAIL: Container running as root"
            exit 1
          fi
          
          echo "PASS: Container running as user $USER_ID"
  
  # ========================================
  # Job 7: Signature de l'image
  # ========================================
  sign:
    needs: [security-scan, runtime-tests]
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      packages: write
    
    steps:
      - name: Install Cosign
        uses: sigstore/cosign-installer@v3
      
      - name: Login au registry
        uses: docker/login-action@v2
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Sign image
        env:
          IMAGE: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:sha-${{ github.sha }}
        run: |
          cosign sign --yes $IMAGE
  
  # ========================================
  # Job 8: Déploiement (seulement si main)
  # ========================================
  deploy:
    needs: sign
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production
    
    steps:
      - uses: actions/checkout@v3
      
      # ... Étapes de déploiement ...
```

### Monitoring continu des images en production

Une fois déployées, les images doivent être scannées régulièrement
car de nouvelles vulnérabilités sont découvertes chaque jour.

```yaml
# .github/workflows/continuous-scan.yml
name: Continuous Security Scan

on:
  schedule:
    # Tous les jours à 2h du matin
    - cron: '0 2 * * *'
  workflow_dispatch:

jobs:
  scan-production:
    runs-on: ubuntu-latest
    
    strategy:
      matrix:
        image:
          - 'mon-app-api:v1.5.3'
          - 'mon-app-web:v2.1.0'
          - 'mon-app-worker:v1.8.2'
    
    steps:
      - name: Scan ${{ matrix.image }}
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: 'ghcr.io/${{ github.repository }}/${{ matrix.image }}'
          format: 'json'
          output: 'scan-${{ matrix.image }}.json'
          severity: 'CRITICAL,HIGH'
      
      - name: Analyse des résultats
        run: |
          CRITICAL=$(jq '[.Results[].Vulnerabilities[] | select(.Severity=="CRITICAL")] | length' scan-${{ matrix.image }}.json)
          HIGH=$(jq '[.Results[].Vulnerabilities[] | select(.Severity=="HIGH")] | length' scan-${{ matrix.image }}.json)
          
          echo "Image: ${{ matrix.image }}"
          echo "CRITICAL: $CRITICAL"
          echo "HIGH: $HIGH"
          
          if [ $CRITICAL -gt 0 ]; then
            echo "::error::$CRITICAL CRITICAL vulnerabilities found in ${{ matrix.image }}"
          fi
      
      - name: Notification Slack
        if: failure()
        uses: 8398a7/action-slack@v3
        with:
          status: ${{ job.status }}
          text: 'Vulnerabilités critiques détectées dans ${{ matrix.image }}'
          webhook_url: ${{ secrets.SLACK_WEBHOOK }}
```

### Dashboard de sécurité

Créez un dashboard qui affiche l'état de sécurité de toutes vos
images :

```bash
#!/bin/bash
# security-dashboard.sh

# Génère un rapport HTML

cat > security-report.html <<'EOF'
<!DOCTYPE html>
<html>
<head>
    <title>Security Dashboard</title>
    <style>
        body { font-family: Arial; margin: 20px; }
        .critical { background-color: #f00; color: white; }
        .high { background-color: #f90; }
        .ok { background-color: #0f0; }
        table { border-collapse: collapse; width: 100%; }
        th, td { border: 1px solid #ddd; padding: 8px; }
    </style>
</head>
<body>
    <h1>Security Dashboard</h1>
    <table>
        <tr>
            <th>Image</th>
            <th>Critical</th>
            <th>High</th>
            <th>Medium</th>
            <th>Last Scan</th>
        </tr>
EOF

# Scan de chaque image
for image in "mon-app-api:v1.5.3" "mon-app-web:v2.1.0"; do
    trivy image --format json "$image" > /tmp/scan.json
    
    CRITICAL=$(jq '[.Results[].Vulnerabilities[] | select(.Severity=="CRITICAL")] | length' /tmp/scan.json)
    HIGH=$(jq '[.Results[].Vulnerabilities[] | select(.Severity=="HIGH")] | length' /tmp/scan.json)
    MEDIUM=$(jq '[.Results[].Vulnerabilities[] | select(.Severity=="MEDIUM")] | length' /tmp/scan.json)
    
    CLASS="ok"
    if [ $CRITICAL -gt 0 ]; then CLASS="critical"; fi
    if [ $HIGH -gt 5 ]; then CLASS="high"; fi
    
    cat >> security-report.html <<EOF
        <tr class="$CLASS">
            <td>$image</td>
            <td>$CRITICAL</td>
            <td>$HIGH</td>
            <td>$MEDIUM</td>
            <td>$(date)</td>
        </tr>
EOF
done

cat >> security-report.html <<'EOF'
    </table>
</body>
</html>
EOF

echo "Report generated: security-report.html"
```

---

## Conclusion : La sécurité comme culture

La sécurité des conteneurs n'est pas un produit qu'on achète ou une
case qu'on coche. C'est une **culture**, une **discipline**, une
**vigilance de tous les instants**.

### Ce que nous avons appris

Dans ce module, nous avons couvert :

1. **Les vulnérabilités** : Comprendre la surface d'attaque et les
   vecteurs d'attaque spécifiques aux conteneurs

2. **Le scanning** : Utiliser Trivy pour détecter automatiquement les
   CVEs dans les images et les configurations

3. **Les bonnes pratiques** : Construire des images minimales,
   sécurisées, avec multi-stage builds et utilisateurs non-root

4. **La gestion des secrets** : Ne jamais hardcoder, utiliser Docker
   Secrets ou des gestionnaires externes comme Vault

5. **La sécurité runtime** : AppArmor, SELinux, seccomp, capabilities,
   read-only filesystems, resource limits

6. **L'intégration CI/CD** : Automatiser les scans et bloquer les
   déploiements d'images vulnérables

### Les principes à retenir

> **LES 10 COMMANDEMENTS DE LA SÉCURITÉ DES CONTENEURS**
>
> 1. Tu utiliseras des images minimales (Alpine, Distroless)
> 2. Tu ne laisseras jamais de secrets dans l'image
> 3. Tu n'exécuteras jamais en tant que root
> 4. Tu scanneras chaque image avant déploiement
> 5. Tu appliqueras le principe de moindre privilège
> 6. Tu limiteras les ressources (CPU, RAM, PID)
> 7. Tu maintiendras tes images à jour
> 8. Tu utiliseras des filesystems read-only quand possible
> 9. Tu isoleras tes conteneurs au niveau réseau
> 10. Tu monitoreras continuellement tes images en production
      {style="note"}

<!--
### Pour aller plus loin

Si ce module vous a intéressé, voici des pistes pour approfondir :

#### Certifications

- **CKS (Certified Kubernetes Security Specialist)** : Certification
  officielle Kubernetes focalisée sur la sécurité
- **Docker Certified Associate** : Inclut des sections sur la sécurité

#### Outils avancés

- **Falco** : Détection d'anomalies runtime en temps réel
- **Open Policy Agent (OPA)** : Politique de sécurité as code
- **Sysdig Secure** : Plateforme complète de sécurité conteneurs
- **Aqua Security** : Solution commerciale de bout en bout



#### Lectures recommandées

- "Container Security" par Liz Rice (O'Reilly)
- CIS Docker Benchmark (gratuit, référence absolue)
- NIST Application Container Security Guide
- Blog de trail of Bits sur la sécurité des conteneurs

#### Pratique

- Participez à des CTF (Capture The Flag) focalisés conteneurs
- Contribuez à des projets open-source de sécurité
- Mettez en place un lab de test avec des conteneurs volontairement
  vulnérables (DVWA, Juice Shop)

-->

La sécurité est un voyage, pas une destination. Chaque jour apporte
de nouvelles vulnérabilités, de nouvelles techniques d'attaque, mais
aussi de nouveaux outils de défense. Restez curieux, restez vigilants,
et surtout : partagez vos connaissances avec votre équipe.

---

## Questions techniques pour l'examen CDA

### Question 1 : Surface d'attaque

**Q** : Qu'est-ce que la "surface d'attaque" d'un conteneur et
comment la réduire ?

**R** : La surface d'attaque est l'ensemble des points par lesquels
un attaquant pourrait pénétrer dans le système. Pour un conteneur,
cela inclut : l'image de base et ses packages, les dépendances
applicatives, les ports exposés, les volumes montés, les variables
d'environnement, et les privilèges du processus.

Pour la réduire :
1. Utiliser des images minimales (Alpine au lieu d'Ubuntu)
2. Multi-stage builds pour exclure les outils de développement
3. Supprimer les packages inutiles
4. N'exposer que les ports strictement nécessaires
5. Limiter les volumes montés
6. Exécuter en tant qu'utilisateur non-root
7. Appliquer le principe de moindre privilège (capabilities, seccomp)

### Question 2 : CVE et CVSS

**Q** : Qu'est-ce qu'une CVE et comment interpréter un score CVSS ?

**R** : Une CVE (Common Vulnerabilities and Exposures) est un
identifiant unique pour une vulnérabilité de sécurité connue
publiquement. Le score CVSS (Common Vulnerability Scoring System)
mesure la sévérité de 0.0 à 10.0 :
- 0.0-3.9 : LOW
- 4.0-6.9 : MEDIUM
- 7.0-8.9 : HIGH
- 9.0-10.0 : CRITICAL

Le score prend en compte plusieurs facteurs : vecteur d'attaque
(réseau/local), complexité, privilèges requis, interaction utilisateur,
et impact (confidentialité/intégrité/disponibilité).

Une CVE critique avec un score de 9.8 signifie généralement :
exploitable à distance, sans authentification, avec impact total.

### Question 3 : Trivy vs autres scanners

**Q** : Quels sont les avantages de Trivy par rapport à d'autres
scanners comme Clair ou Anchore ?

**R** : Avantages de Trivy :
1. **Installation simple** : Un seul binaire, pas de base de données
   externe
2. **Rapide** : Scan complet en quelques secondes
3. **Complet** : Scanne les images, le filesystem, les repos Git, et
   les configurations
4. **Multilangue** : Détecte npm, pip, gem, composer, go.mod, etc.
5. **Gratuit et open-source** : Pas de limitation
6. **Intégration facile** : CI/CD ready avec GitHub Actions officielle

Clair nécessite PostgreSQL et Redis. Anchore est plus puissant pour
les policies complexes, mais plus lourd. Trivy offre le meilleur
ratio simplicité/efficacité pour la plupart des cas.

### Question 4 : Multi-stage builds

**Q** : Expliquez le principe des multi-stage builds et leur impact
sur la sécurité.

**R** : Les multi-stage builds permettent d'utiliser plusieurs images
FROM dans un même Dockerfile. On construit dans une image "builder"
qui contient tous les outils (compilateur, npm, git), puis on copie
uniquement les artefacts compilés dans une image finale minimale.

Impact sécurité :
1. **Taille réduite** : Image finale 10-100x plus petite
2. **Moins de packages** : Moins de vulnérabilités potentielles
3. **Pas de code source** : Le code n'est pas dans l'image finale
4. **Pas d'outils de build** : Impossible d'utiliser gcc ou npm si
   compromis
5. **Scan plus rapide** : Moins de packages à analyser

Exemple : Une application Go compilée peut passer de 1.2 GB (avec Go
SDK) à 12 MB (binaire seul dans scratch).

### Question 5 : Secrets dans Docker

**Q** : Pourquoi ne faut-il jamais mettre de secrets dans un
Dockerfile ? Que se passe-t-il si on le fait ?

**R** : Chaque instruction Dockerfile crée un layer persistant. Si
vous mettez un secret dans un layer (via ENV ou COPY), il reste dans
l'historique de l'image de manière permanente, même si vous le
supprimez dans un layer suivant.

Conséquences :
1. Visible via `docker history`
2. Extractable via `docker save` puis décompression
3. Visible dans les registries publics/privés
4. Impossible à supprimer sans rebuild complet
5. Si l'image fuite, vos secrets sont exposés

Alternatives :
- Variables d'environnement au runtime
- Docker Secrets (Swarm)
- Kubernetes Secrets
- Gestionnaires externes (Vault, AWS Secrets Manager)
- Fichiers montés depuis l'hôte

### Question 6 : Root vs non-root

**Q** : Pourquoi est-il dangereux d'exécuter un conteneur en tant
que root ? Donnez un scénario d'attaque.

**R** : Par défaut, le processus dans un conteneur s'exécute en tant
que root (UID 0). Si un attaquant compromet l'application (ex : via
une injection SQL), il obtient immédiatement root DANS le conteneur.

Scénario d'attaque :
1. Attaquant exploite une RCE dans l'app web
2. Exécute des commandes en tant que root dans le conteneur
3. Tente d'échapper du conteneur (container breakout)
4. Exploite une vulnérabilité kernel ou Docker
5. Obtient root sur l'HÔTE

Avec un utilisateur non-root (UID 1001), l'attaquant :
- Ne peut pas installer de nouveaux packages
- Ne peut pas modifier les fichiers système
- A moins de surface pour escalader ses privilèges
- Est limité par les capabilities et seccomp

### Question 7 : AppArmor et SELinux

**Q** : Quelle est la différence entre AppArmor et SELinux ? Lequel
choisir ?

**R** : AppArmor et SELinux sont tous deux des systèmes MAC (Mandatory
Access Control) qui limitent ce qu'un processus peut faire.

Différences :
- **AppArmor** : Utilise des chemins de fichiers (/etc/passwd). Plus
  simple à configurer. Utilisé par Ubuntu/Debian.
- **SELinux** : Utilise des labels et contextes. Plus complexe mais
  plus puissant. Utilisé par RHEL/CentOS/Fedora.

Lequel choisir ? Celui fourni par votre distribution :
- Ubuntu/Debian → AppArmor
- RHEL/CentOS → SELinux

Docker supporte les deux automatiquement. Le profil par défaut offre
une protection de base suffisante pour la plupart des cas.

### Question 8 : Seccomp

**Q** : Qu'est-ce que seccomp et comment protège-t-il un conteneur ?

**R** : Seccomp (Secure Computing Mode) est un filtre de syscalls
(appels système). Il permet de définir une whitelist ou blacklist
des syscalls qu'un processus peut effectuer.

Protection :
- Linux a ~300 syscalls, mais une application n'en utilise que 50-100
- Bloquer les syscalls dangereux (reboot, mount, ptrace, etc.) réduit
  drastiquement la surface d'attaque
- Si un attaquant obtient RCE, il ne peut pas utiliser les syscalls
  bloqués

Docker applique un profil par défaut qui bloque environ 50 syscalls
dangereux. On peut créer des profils personnalisés plus restrictifs.

Exemple : Une application web n'a pas besoin de `mount()` ou
`swapon()`. Seccomp les bloque.

### Question 9 : Linux Capabilities

**Q** : Qu'est-ce qu'une Linux capability et pourquoi est-ce mieux
que d'utiliser root ?

**R** : Les capabilities divisent les privilèges de root en unités
indépendantes. Au lieu de donner tous les pouvoirs de root, on donne
seulement les capabilities nécessaires.

Exemples :
- `CAP_NET_BIND_SERVICE` : Binder sur port < 1024
- `CAP_NET_ADMIN` : Configurer le réseau
- `CAP_SYS_ADMIN` : Administration système
- `CAP_CHOWN` : Changer le propriétaire de fichiers

Docker drop automatiquement les capabilities dangereuses. On peut
ajouter seulement celles nécessaires avec `--cap-add`.

C'est mieux car :
- Principe de moindre privilège
- Si compromis, l'attaquant n'a que les capabilities données
- Plus granulaire que root/non-root

### Question 10 : Read-only filesystem

**Q** : Qu'apporte un filesystem read-only du point de vue sécurité ?

**R** : Un filesystem read-only empêche toute modification des
fichiers dans le conteneur.

Avantages sécurité :
1. **Immutabilité** : L'attaquant ne peut pas modifier des binaires
2. **Pas d'installation** : Impossible d'installer des outils
   (backdoor, rootkit)
3. **Pas de persistence** : Impossible de créer des fichiers malveillants
4. **Détection facilitée** : Toute tentative d'écriture génère une
   erreur

Limitations :
- L'application ne peut pas écrire de logs localement
- Pas de cache disque possible

Solution : Utiliser `tmpfs` pour les zones temporaires :
```bash
docker run --read-only --tmpfs /tmp --tmpfs /var/cache mon-app
```

### Question 11 : Resource limits

**Q** : Pourquoi est-il important de définir des resource limits ?
Que se passe-t-il sans ?

**R** : Sans resource limits, un conteneur peut consommer 100% des
ressources de l'hôte, causant un déni de service pour tous les autres
conteneurs et l'hôte lui-même.

Scénarios sans limits :
1. **Fork bomb** : Un attaquant crée des milliers de processus qui
   consomment toute la RAM
2. **Memory leak** : Une application buggée consomme toute la mémoire
3. **CPU hog** : Une boucle infinie utilise 100% CPU

Avec des limits :
```yaml
resources:
  limits:
    cpus: '0.5'
    memory: 512M
  reservations:
    cpus: '0.25'
    memory: 256M
```

Le conteneur est tué (OOM Killed) s'il dépasse la limite mémoire, et
throttled s'il dépasse la limite CPU. L'hôte reste stable.

### Question 12 : Security gates en CI/CD

**Q** : Qu'est-ce qu'une "security gate" dans un pipeline CI/CD ?
À quel moment devrait-elle intervenir ?

**R** : Une security gate est un point de contrôle qui bloque le
pipeline si des critères de sécurité ne sont pas respectés.

Moments clés :
1. **Après le build** : Scanner l'image pour les CVEs
2. **Avant le merge** : Bloquer la PR si vulnérabilités critiques
3. **Avant le déploiement** : Vérifier la signature de l'image
4. **Après le déploiement** : Tests de sécurité runtime

Exemple :
```yaml
- name: Security Gate
  run: |
    trivy image --exit-code 1 --severity CRITICAL myapp:latest
    # Exit code 1 = échec si CRITICAL trouvées
```

Le pipeline échoue et le déploiement est bloqué jusqu'à correction.

### Question 13 : Scan continu

**Q** : Pourquoi faut-il scanner les images régulièrement même après
déploiement ?

**R** : De nouvelles vulnérabilités sont découvertes tous les jours.
Une image "propre" aujourd'hui peut contenir des CVEs critiques
demain.

Exemple réel : En décembre 2021, Log4Shell (CVE-2021-44228) a été
découverte. Des millions de conteneurs déjà en production sont
devenus vulnérables du jour au lendemain.

Le scan continu permet de :
1. Détecter les nouvelles CVEs rapidement
2. Alerter les équipes immédiatement
3. Planifier les updates prioritaires
4. Maintenir une vue d'ensemble de la sécurité

Fréquence recommandée : Daily ou au minimum hebdomadaire.

### Question 14 : Defence in depth

**Q** : Expliquez le principe de "defense in depth" appliqué aux
conteneurs.

**R** : La defense in depth (défense en profondeur) consiste à
multiplier les couches de sécurité pour que même si une couche est
compromise, les autres protègent encore le système.

Pour les conteneurs :

1. **Image** : Scanner les CVEs, image minimale, multi-stage
2. **Secrets** : Jamais dans l'image, utiliser gestionnaire externe
3. **Runtime** : Non-root, read-only, AppArmor, seccomp, capabilities
4. **Réseau** : Isolation, network policies, principe moindre privilège
5. **Resources** : Limits CPU/RAM pour éviter DoS
6. **Monitoring** : Détection d'anomalies, logs centralisés
7. **Updates** : Patches réguliers, rebuild automatisés

Si un attaquant passe une couche (ex : RCE dans l'app), il est encore
bloqué par les autres (non-root, seccomp, network isolation).

### Question 15 : Incident response

**Q** : Votre monitoring détecte un conteneur qui tente d'appeler un
syscall bloqué par seccomp. Quelle est votre démarche ?

**R** : Démarche d'investigation :

1. **Isoler** : Ne pas arrêter le conteneur immédiatement (perte
   d'indices), mais l'isoler du réseau
   ```bash
   docker network disconnect mon-network conteneur-suspect
   ```

2. **Capturer l'état** : Prendre un snapshot
   ```bash
   docker commit conteneur-suspect investigation-snapshot
   docker export conteneur-suspect > conteneur.tar
   ```

3. **Analyser les logs** :
   ```bash
   docker logs conteneur-suspect
   journalctl -u docker -f | grep seccomp
   ```

4. **Inspecter les processus** :
   ```bash
   docker top conteneur-suspect
   docker exec conteneur-suspect ps aux
   ```

5. **Vérifier les connexions réseau** :
   ```bash
   docker exec conteneur-suspect netstat -tulpn
   ```

6. **Identifier la cause** :
    - Application légitime qui a besoin d'un syscall ?
    - Tentative d'attaque détectée et bloquée ?
    - Malware dans l'image ?

7. **Actions** :
    - Si légitime : Ajuster le profil seccomp
    - Si attaque : Incident response complet, forensics, rebuild
    - Notifier l'équipe sécurité

8. **Post-mortem** : Document, améliorer les détections

---

Vous êtes maintenant armés pour sécuriser vos conteneurs de bout en
bout. La sécurité est un marathon, pas un sprint. Continuez à
apprendre, à pratiquer, et à partager vos connaissances.

Bonne chance pour votre certification CDA !