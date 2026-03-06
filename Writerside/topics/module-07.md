# Profiling et Optimisation

## Objectifs pédagogiques

À l'issue de ce module, vous serez capables de :

- Comprendre les principes du profiling et identifier les goulots d'étranglement dans une application
- Utiliser Blackfire pour analyser les performances en production
- Configurer et utiliser Xdebug pour le profiling en développement
- Exploiter le Symfony Profiler pour diagnostiquer les problèmes de performance
- Optimiser le code backend (Symfony) et les requêtes base de données
- Profiler et optimiser une application React
- Mettre en place un monitoring continu des performances
- Appliquer les bonnes pratiques d'optimisation web

## Introduction : Pourquoi le profiling est-il essentiel ?

Imaginez que vous construisez une voiture de course. Vous pourriez vous contenter de la faire rouler et espérer qu'elle
soit rapide. Mais un vrai ingénieur va installer des capteurs partout : sur le moteur, les freins, les pneus, la
transmission. Il va mesurer, analyser, comprendre où l'énergie est gaspillée, où les frottements ralentissent la
voiture. C'est exactement ce qu'est le profiling pour votre application web.

Le profiling, c'est l'art de mesurer les performances de votre application pour comprendre **où** elle perd du temps et
**pourquoi**. Sans profiling, vous optimisez à l'aveugle. Avec le profiling, vous prenez des décisions basées sur des
données réelles.

> **Pensez-y comme un diagnostic médical** : avant de prescrire un traitement, un médecin fait des examens. Avant
> d'optimiser, vous devez profiler.

Dans le monde professionnel, les performances sont critiques :

- **L'expérience utilisateur** : Chaque seconde de chargement supplémentaire fait fuir des utilisateurs
- **Le référencement** : Google pénalise les sites lents
- **Les coûts** : Une application inefficace consomme plus de ressources serveur
- **La scalabilité** : Une application mal optimisée ne supportera pas la montée en charge

## Notions abordées et correspondance REAC

Ce module couvre les compétences suivantes du référentiel CDA :

| Notion                                  | Compétence REAC                               | Niveau   |
|-----------------------------------------|-----------------------------------------------|----------|
| Profiling et analyse de performance     | Optimiser les performances d'une application  | Maîtrise |
| Outils de profiling (Blackfire, Xdebug) | Utiliser des outils de développement          | Maîtrise |
| Optimisation backend Symfony            | Développer des composants d'accès aux données | Maîtrise |
| Optimisation frontend React             | Développer une interface utilisateur          | Maîtrise |
| Optimisation base de données            | Optimiser les accès aux données               | Maîtrise |
| Monitoring et observabilité             | Assurer le suivi de production                | Pratique |

---

## 7.1 Introduction au profiling

### Qu'est-ce que le profiling ?

Imaginez que vous cherchez à économiser de l'électricité chez vous. Vous pourriez deviner que c'est le chauffage, ou
peut-être le frigo. Mais sans un wattmètre pour mesurer la consommation de chaque appareil, vous ne saurez jamais
vraiment. Le profiling, c'est votre wattmètre pour le code.

**Le profiling** est le processus de mesure des performances d'une application pendant son exécution. Il permet de
répondre à des questions cruciales :

- Quelles fonctions consomment le plus de temps CPU ?
- Quelles requêtes SQL sont les plus lentes ?
- Où la mémoire est-elle allouée et libérée ?
- Quels sont les goulots d'étranglement ?

### Métriques clés à surveiller

```plantuml
@startuml
skinparam componentStyle rectangle
skinparam backgroundColor #FFFFFF

package "Métriques de Performance" {
  [Temps CPU] as cpu
  [Mémoire] as mem
  [I/O Disque] as io
  [Requêtes DB] as db
  [Temps Réseau] as net
}

note bottom of cpu
  Temps processeur utilisé
  par l'application
end note

note top of mem
  RAM allouée et utilisée
  Détection de fuites mémoire
end note

note top of io
  Lectures/écritures fichiers
  Accès cache
end note

note top of db
  Nombre et durée des requêtes
  Problème N+1
end note

note bottom of net
  Appels API externes
  Latence réseau
end note
@enduml
```

### Profiling vs Debugging

> **L'analogie du détective** : Le debugging, c'est chercher un coupable spécifique (un bug). Le profiling, c'est faire
> une enquête complète pour comprendre le comportement général du système.

| Profiling                           | Debugging                           |
|-------------------------------------|-------------------------------------|
| Mesure les performances globales    | Recherche un bug spécifique         |
| Fonctionne sur du code qui "marche" | Fonctionne sur du code qui "plante" |
| Analyse quantitative                | Analyse qualitative                 |
| Vue d'ensemble                      | Vue ciblée                          |

### Méthodologie de profiling

Suivez toujours cette approche en 5 étapes :

```mermaid
graph TD
    A[1. Mesurer la baseline] --> B[2. Identifier les hotspots]
    B --> C[3. Formuler des hypothèses]
    C --> D[4. Optimiser]
    D --> E[5. Mesurer à nouveau]
    E --> F{Performance acceptable ?}
    F -->|Non| B
    F -->|Oui| G[Terminé]
    style A fill: #e1f5ff
    style B fill: #fff4e1
    style C fill: #ffe1f0
    style D fill: #e1ffe7
    style E fill: #e1f5ff
    style G fill: #90EE90
```

> **Règle d'or** : Ne jamais optimiser sans mesurer avant et après. L'optimisation prématurée est la racine de tous les
> maux.

### Quand profiler ?

**Signes qu'il est temps de profiler :**

- Les utilisateurs se plaignent de lenteurs
- Les temps de réponse dépassent 500ms
- Le serveur utilise 100% CPU sans raison apparente
- La mémoire augmente continuellement (fuite mémoire)
- Avant une mise en production majeure
- Régulièrement, dans le cadre du monitoring continu

---

## 7.2 Blackfire : profiling de production

### Qu'est-ce que Blackfire ?

Imaginez un expert médical qui peut faire un scanner complet de votre application **en production**, sans la ralentir
pour les autres utilisateurs, et qui vous donne un rapport détaillé avec des recommandations. C'est Blackfire.

Blackfire est un outil de profiling **safe en production** développé par SensioLabs (créateurs de Symfony).
Contrairement à Xdebug qui ralentit énormément l'application, Blackfire n'a qu'un impact minime.

### Installation et configuration

#### Étape 1 : Installation de l'extension PHP

```bash
# Installation de l'extension Blackfire PHP
# (nécessite un compte sur blackfire.io)
wget -O - https://packages.blackfire.io/gpg.key | \
    sudo apt-key add -
    
echo "deb http://packages.blackfire.io/debian any main" | \
    sudo tee /etc/apt/sources.list.d/blackfire.list

sudo apt-get update
sudo apt-get install blackfire-agent blackfire-php
```

#### Étape 2 : Configuration

```ini
; php.ini - Configuration Blackfire
; L'extension est activée mais n'impacte pas les performances
; jusqu'à ce qu'un profil soit demandé

extension=blackfire.so
blackfire.agent_socket = tcp://127.0.0.1:8307
```

#### Étape 3 : Configuration de l'agent

```yaml
# /etc/blackfire/agent - Fichiers de configuration
# Remplacer avec vos credentials Blackfire

server-id: votre-server-id
server-token: votre-server-token
log-level: 1
```

> **Note importante** : Blackfire fonctionne avec un modèle freemium. Le plan gratuit permet 25 profils par mois,
> suffisant pour débuter.

### Créer votre premier profil

#### Depuis le navigateur avec l'extension

```bash
# 1. Installer l'extension Chrome/Firefox Blackfire
# 2. Cliquer sur l'icône Blackfire dans la barre d'outils
# 3. Naviguer sur la page à profiler
# 4. Le profil s'ouvre automatiquement
```

#### Depuis la ligne de commande

```bash
# Profiler une requête HTTP
blackfire curl https://votre-app.com/page-lente

# Profiler un script PHP
blackfire run php bin/console app:import-data

# Comparer deux profils
blackfire curl https://votre-app.com/api/users > profile1.json
# ... faire des modifications ...
blackfire curl https://votre-app.com/api/users > profile2.json
blackfire compare profile1.json profile2.json
```

### Lecture d'un flamegraph

Le flamegraph est LA visualisation clé de Blackfire. Imaginez-le comme une carte thermique de votre code.

```plantuml
@startuml
skinparam rectangle {
    BackgroundColor<<hot>> #FF6B6B
    BackgroundColor<<warm>> #FFA500
    BackgroundColor<<cool>> #4ECDC4
}

rectangle "kernel.request (100ms)" as kernel {
    rectangle "Firewall (30ms)" <<warm>> as firewall
    rectangle "Controller (60ms)" <<hot>> as controller {
        rectangle "Repository::find (40ms)" <<hot>> as repo {
            rectangle "Query SQL (35ms)" <<hot>> as sql
        }
        rectangle "Render (20ms)" <<warm>> as render
    }
    rectangle "kernel.response (10ms)" <<cool>> as response
}

note bottom of sql
  HOTSPOT détecté !
  35ms sur 100ms totaux
  = 35% du temps
end note
@enduml
```

**Comment lire un flamegraph :**

1. **Largeur** = temps passé (plus large = plus lent)
2. **Hauteur** = profondeur de la stack (appels imbriqués)
3. **Couleur** = intensité (rouge = hotspot)
4. **Ordre** = pas important (alphabétique)

### Exemple concret : optimiser un endpoint API

Imaginons un endpoint `/api/products` qui liste les produits. Voici l'histoire d'une optimisation guidée par Blackfire.

#### Situation initiale

```php
// src/Controller/ProductController.php

namespace App\Controller;

use App\Repository\ProductRepository;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\Routing\Annotation\Route;

class ProductController extends AbstractController
{
    #[Route('/api/products', methods: ['GET'])]
    public function list(ProductRepository $productRepository): JsonResponse
    {
        // Récupération de tous les produits
        $products = $productRepository->findAll();
        
        $data = [];
        foreach ($products as $product) {
            $data[] = [
                'id' => $product->getId(),
                'name' => $product->getName(),
                'price' => $product->getPrice(),
                // PROBLÈME : Lazy loading ici !
                'category' => $product->getCategory()->getName(),
                // PROBLÈME : Requête par produit !
                'reviews_count' => count($product->getReviews()),
            ];
        }
        
        return $this->json($data);
    }
}
```

#### Analyse Blackfire : Premier profil

**Résultats :**

- Temps total : **2.5 secondes** pour 100 produits
- 203 requêtes SQL (Problème N+1 !)
- 80% du temps passé dans les requêtes SQL

```
# Timeline Blackfire simplifié
├── Controller::list (2500ms)
    ├── ProductRepository::findAll (50ms, 1 requête)
    └── foreach loop (2450ms)
        ├── Product::getCategory (1200ms, 100 requêtes) ← HOTSPOT
        └── Product::getReviews (1250ms, 100 requêtes) ← HOTSPOT
```

> **L'analogie du supermarché** : Vous avez une liste de courses, mais au lieu de tout prendre d'un coup, vous retournez
> au magasin pour chaque article. C'est exactement le problème N+1.

#### Solution : Eager Loading

```php
// src/Repository/ProductRepository.php

namespace App\Repository;

use App\Entity\Product;
use Doctrine\Bundle\DoctrineBundle\Repository\ServiceEntityRepository;
use Doctrine\Persistence\ManagerRegistry;

class ProductRepository extends ServiceEntityRepository
{
    public function __construct(ManagerRegistry $registry)
    {
        parent::__construct($registry, Product::class);
    }
    
    /**
     * Récupère tous les produits avec leurs relations
     * en une seule requête optimisée
     */
    public function findAllWithRelations(): array
    {
        return $this->createQueryBuilder('p')
            // JOIN pour charger la catégorie immédiatement
            ->leftJoin('p.category', 'c')
            ->addSelect('c')
            // JOIN pour charger les avis immédiatement
            ->leftJoin('p.reviews', 'r')
            ->addSelect('r')
            // Optimisation : grouper pour éviter les doublons
            ->groupBy('p.id')
            ->getQuery()
            ->getResult();
    }
}
```

```php
// src/Controller/ProductController.php (modifié)

public function list(ProductRepository $productRepository): JsonResponse
{
    // Utilisation de la méthode optimisée
    $products = $productRepository->findAllWithRelations();
    
    $data = [];
    foreach ($products as $product) {
        $data[] = [
            'id' => $product->getId(),
            'name' => $product->getName(),
            'price' => $product->getPrice(),
            // Plus de lazy loading : données déjà en mémoire
            'category' => $product->getCategory()->getName(),
            'reviews_count' => count($product->getReviews()),
        ];
    }
    
    return $this->json($data);
}
```

#### Nouveau profil Blackfire

```bash
# Comparer avant/après
blackfire compare before.json after.json
```

**Résultats après optimisation :**

- Temps total : **180ms** (gain de **93%** !)
- 3 requêtes SQL seulement
- 20% du temps dans SQL, 80% dans la sérialisation

```
# Timeline Blackfire après optimisation
├── Controller::list (180ms)
    ├── ProductRepository::findAllWithRelations (80ms, 3 requêtes)
    └── foreach loop (100ms) ← Pas de requête supplémentaire !
```

### Recommandations automatiques de Blackfire

Blackfire ne se contente pas de mesurer, il recommande :

```
┌─────────────────────────────────────────────────┐
│ RECOMMENDATIONS BLACKFIRE                       │
├─────────────────────────────────────────────────┤
│ ✓ N+1 Query detected (resolved)                │
│ ! You are not using OPcache                    │
│ ! JSON serialization could be cached           │
│ ! Consider using API Platform for REST APIs    │
└─────────────────────────────────────────────────┘
```

> **Conseil de pro** : Blackfire peut détecter automatiquement plus de 30 types de problèmes de performance et vous
> suggérer des solutions.

---

## 7.3 Xdebug : profiling en développement

### Xdebug vs Blackfire : quand utiliser quoi ?

Imaginez Blackfire comme un scanner médical haute technologie, précis mais coûteux. Xdebug, c'est votre stéthoscope :
simple, gratuit, toujours disponible, mais moins sophistiqué.

| Blackfire                    | Xdebug                          |
|------------------------------|---------------------------------|
| Production-safe              | Dev uniquement (trop lent)      |
| Payant (plan gratuit limité) | Gratuit                         |
| Interface web élégante       | Nécessite des outils tiers      |
| Recommandations automatiques | Données brutes                  |
| Impact minimal               | Impact lourd (10-50x plus lent) |

**Utilisez Xdebug quand :**

- Vous développez en local
- Vous voulez un profiling détaillé et gratuit
- Vous debuggez ET profilez en même temps

**Utilisez Blackfire quand :**

- Vous voulez profiler la production
- Vous avez besoin de comparer des profils
- Vous voulez des recommandations automatiques

### Installation et configuration {id="installation-et-configuration_1"}

```bash
# Installation de Xdebug (Ubuntu/Debian)
sudo apt-get install php-xdebug

# Vérifier l'installation
php -v
# Devrait afficher : with Xdebug v3.x.x
```

#### Configuration pour le profiling

```ini
; /etc/php/8.2/cli/conf.d/20-xdebug.ini
; Configuration Xdebug pour le profiling

zend_extension=xdebug.so

; Mode profiling (séparé du mode debug)
xdebug.mode=profile

; Déclencher le profiling manuellement via un paramètre GET
; Exemple : http://localhost?XDEBUG_PROFILE=1
xdebug.start_with_request=trigger

; Dossier où stocker les fichiers cachegrind
xdebug.output_dir=/tmp/xdebug-profiles

; Format du nom de fichier
; cachegrind.out.timestamp.randomid
xdebug.profiler_output_name=cachegrind.out.%t.%p
```

> **Astuce** : Ne jamais activer `xdebug.mode=profile` avec `start_with_request=yes` en production, ça générerait des
> fichiers pour chaque requête !

### Générer des profils

#### Via le navigateur

```bash
# Ajouter le paramètre XDEBUG_PROFILE à l'URL
http://localhost:8000/products?XDEBUG_PROFILE=1

# Ou utiliser un cookie (plus pratique)
# Installer l'extension "Xdebug Helper" pour Chrome/Firefox
```

#### Via la CLI

```bash
# Profiler un script PHP
php -d xdebug.mode=profile script.php

# Profiler une commande Symfony
XDEBUG_MODE=profile php bin/console app:process-data
```

Les profils sont générés dans `/tmp/xdebug-profiles/`.

### Analyser avec QCachegrind (KCachegrind)

#### Installation

```bash
# Ubuntu/Debian
sudo apt-get install qcachegrind

# macOS
brew install qcachegrind

# Windows
# Télécharger depuis :
# https://sourceforge.net/projects/qcachegrindwin/
```

#### Lecture d'un profil

```bash
# Ouvrir le fichier de profil
qcachegrind /tmp/xdebug-profiles/cachegrind.out.1234567890
```

**L'interface QCachegrind se divise en zones :**

```
┌────────────────────────────────────────────────┐
│ Fonctions les plus coûteuses (Self Time)       │
│ ┌──────────────┬──────────┬────────┐           │
│ │ Fonction     │ Self     │ Total  │           │
│ ├──────────────┼──────────┼────────┤           │
│ │ SQL::execute │ 800ms    │ 850ms  │ ← CLIC    │
│ │ json_encode  │ 200ms    │ 200ms  │           │
│ │ render       │ 100ms    │ 350ms  │           │
│ └──────────────┴──────────┴────────┘           │
├────────────────────────────────────────────────┤
│ Call Graph (graphe d'appels)                   │ 
│                                                │
│    Controller::action                          │
│         ↓                                      │
│    Repository::find                            │
│         ↓                                      │
│    SQL::execute ← 80% du temps ici !           │
│                                                │
└────────────────────────────────────────────────┘
```

**Termes clés :**

- **Self Time** : Temps passé **dans** la fonction elle-même
- **Inclusive Time** : Temps total incluant les appels imbriqués
- **Called** : Nombre de fois où la fonction est appelée

> **L'analogie de la cuisine** : Si "faire un gâteau" prend 60 min total (Inclusive), mais que vous passez seulement 20
> min à mélanger les ingrédients (Self), les 40 min restantes sont dans les fonctions appelées (cuisson, attente).

### Exemple pratique : détecter une fuite de performance

Imaginez un script d'import qui devient de plus en plus lent au fil du temps.

```php
// src/Command/ImportProductsCommand.php

namespace App\Command;

use App\Entity\Product;
use Doctrine\ORM\EntityManagerInterface;
use Symfony\Component\Console\Attribute\AsCommand;
use Symfony\Component\Console\Command\Command;
use Symfony\Component\Console\Input\InputInterface;
use Symfony\Component\Console\Output\OutputInterface;

#[AsCommand(name: 'app:import-products')]
class ImportProductsCommand extends Command
{
    public function __construct(
        private EntityManagerInterface $entityManager
    ) {
        parent::__construct();
    }
    
    protected function execute(
        InputInterface $input,
        OutputInterface $output
    ): int {
        $productsData = $this->loadProductsFromCsv(); // 10000 lignes
        
        foreach ($productsData as $data) {
            $product = new Product();
            $product->setName($data['name']);
            $product->setPrice($data['price']);
            
            // PROBLÈME : Doctrine garde toutes les entités en mémoire
            $this->entityManager->persist($product);
        }
        
        // PROBLÈME : Flush de 10000 entités d'un coup
        $this->entityManager->flush();
        
        return Command::SUCCESS;
    }
}
```

#### Profil Xdebug révèle

```
Fonction                           Self Time    Calls
─────────────────────────────────────────────────────
EntityManager::flush()             5000ms       1
  └─ UnitOfWork::commit()          4800ms       1
      └─ Memory allocation         4500ms       -

Total Memory: 512 MB (limite atteinte!)
```

> **Le problème** : Doctrine garde TOUTES les entités en mémoire avant le flush. Avec 10000 produits, on sature la RAM.

#### Solution : batch processing

```php
protected function execute(
    InputInterface $input,
    OutputInterface $output
): int {
    $productsData = $this->loadProductsFromCsv();
    $batchSize = 100; // Traiter par paquets de 100
    $i = 0;
    
    foreach ($productsData as $data) {
        $product = new Product();
        $product->setName($data['name']);
        $product->setPrice($data['price']);
        
        $this->entityManager->persist($product);
        
        // Flush tous les 100 produits
        if (($i % $batchSize) === 0) {
            $this->entityManager->flush();
            // CRUCIAL : Libérer la mémoire
            $this->entityManager->clear();
        }
        
        $i++;
    }
    
    // Flush final pour les derniers éléments
    $this->entityManager->flush();
    $this->entityManager->clear();
    
    return Command::SUCCESS;
}
```

#### Nouveau profil

```
Fonction                           Self Time    Calls
─────────────────────────────────────────────────────
EntityManager::flush()             800ms        100
  └─ UnitOfWork::commit()          750ms        100

Total Memory: 25 MB (stable tout le long!)
```

**Gain :** 84% de temps en moins, mémoire divisée par 20 !

---

## 7.4 Symfony Debug Toolbar et Profiler

### Le Profiler Symfony : votre tableau de bord de performance

Imaginez le tableau de bord d'une voiture de Formule 1 : vitesse, tours/minute, température du moteur, pression des
pneus... Tout en un coup d'œil. Le Symfony Profiler, c'est exactement ça pour votre application.

Le Profiler est **activé automatiquement en environnement dev** avec le framework Symfony. Il apparaît en bas de chaque
page sous forme de barre d'outils.

```plantuml
@startuml
skinparam backgroundColor #FFFFFF

rectangle "Barre d'outils Debug" {
    rectangle "🕐 Response\n180ms" as time
    rectangle "🗄️ DB\n5 queries\n45ms" as db
    rectangle "🧠 Memory\n12 MB" as mem
    rectangle "📧 Email\n2 sent" as email
    rectangle "🔥 Cache\n15 hits" as cache
}

note top of db
  Cliquer pour voir les
  requêtes SQL détaillées
end note

note bottom of time
  Timeline complète
  de la requête
end note
@enduml
```

### Les panels essentiels

#### 1. Panel Timeline

Le panel Timeline vous montre **exactement** ce qui se passe pendant une requête, milliseconde par milliseconde.

```
┌────────────────────────────────────────────────┐
│ Timeline                                       │
├────────────────────────────────────────────────┤
│ 0ms    kernel.request ──────────┐ (30ms)       │
│                                  ↓             │
│ 30ms   security ───────┐ (20ms)                │
│                         ↓                      │
│ 50ms   controller ─────────────────────┐       │
│                                         ↓      │
│ 150ms  kernel.response ──┐ (10ms)              │
│                           ↓                    │
│ 160ms  FIN                                     │
└────────────────────────────────────────────────┘
```

**Utilisez-le pour :**

- Identifier quel événement Symfony prend du temps
- Voir si un listener est trop lent
- Détecter des appels externes qui bloquent

#### 2. Panel Database

C'est LE panel le plus important pour l'optimisation backend.

**Il montre :**

```php
// Exemple de requêtes affichées dans le panel

// Requête 1 : 2ms
SELECT * FROM user WHERE id = ?

// Requête 2 : 45ms ⚠️ SLOW !
SELECT * FROM product 
LEFT JOIN category ON product.category_id = category.id
WHERE product.active = 1
// Pas d'index sur 'active' !

// Requête 3-102 : Problème N+1 détecté ! 🔴
SELECT * FROM review WHERE product_id = ?
SELECT * FROM review WHERE product_id = ?
SELECT * FROM review WHERE product_id = ?
// ... répété 100 fois
```

**Indicateurs clés :**

- Nombre total de requêtes (objectif : < 10 par page)
- Temps total SQL (objectif : < 50ms)
- Requêtes similaires répétées (N+1 !)
- Requêtes non indexées

> **L'analogie de la bibliothèque** : Si vous cherchez un livre sans index (table des matières), vous devez lire tous
> les livres un par un. Avec un index, vous trouvez directement la page.

#### 3. Panel Performance

```
┌────────────────────────────────────────┐
│ Performance                            │
├────────────────────────────────────────┤
│ Response Time: 180ms                   │
│ Controller: ProductController::list    │
│                                        │
│ Memory Usage: 12 MB                    │
│ Peak Memory: 15 MB                     │
│                                        │
│ Opcache: ✓ Enabled                    │
│ Realpath Cache: 4096 / 16K files      │
└────────────────────────────────────────┘
```

### Exemple pratique : diagnostiquer une page lente

#### Scénario

Vous recevez ce ticket : *"La page de détail produit est super lente, ça prend 3 secondes à charger !"*

#### Étape 1 : Ouvrir le Profiler

```bash
# Naviguer vers la page
http://localhost:8000/product/42

# Cliquer sur la barre de debug en bas
# Ou accéder directement au profiler
http://localhost:8000/_profiler/latest
```

#### Étape 2 : Analyser la Timeline

```
0ms     kernel.request (5ms)
5ms     security.firewall (15ms)
20ms    controller.action ────────────────────────────┐
                                                       ↓
                                                  (2950ms) ⚠️
2970ms  kernel.response (30ms)
3000ms  FIN
```

**Constat** : 98% du temps est dans le controller. Creusons plus.

#### Étape 3 : Panel Database

```
Queries: 156 ⚠️
Time: 2.8 seconds ⚠️

Requêtes similaires répétées :
├─ SELECT * FROM review WHERE product_id = ? (100x)
├─ SELECT * FROM product_image WHERE product_id = ? (50x)
└─ SELECT * FROM category WHERE id = ? (5x)
```

**Diagnostic** : Problème N+1 massif !

#### Étape 4 : Examiner le code

```php
// src/Controller/ProductController.php

#[Route('/product/{id}', name: 'product_show')]
public function show(Product $product): Response
{
    // $product est chargé automatiquement (1 requête)
    
    return $this->render('product/show.html.twig', [
        'product' => $product,
        // Dans Twig, on accède aux relations
        // ce qui déclenche du lazy loading
    ]);
}
```

```twig
{# templates/product/show.html.twig #}

<h1>{{ product.name }}</h1>
<p>{{ product.category.name }}</p> {# Lazy load #}

<h2>Images</h2>
{% for image in product.images %} {# 50 requêtes SQL ! #}
    <img src="{{ image.url }}" />
{% endfor %}

<h2>Avis ({{ product.reviews|length }})</h2> {# 100 requêtes ! #}
{% for review in product.reviews %}
    <div>{{ review.comment }}</div>
{% endfor %}
```

#### Étape 5 : Corriger avec eager loading

```php
// src/Repository/ProductRepository.php

public function findOneWithRelations(int $id): ?Product
{
    return $this->createQueryBuilder('p')
        ->where('p.id = :id')
        ->setParameter('id', $id)
        // Charger toutes les relations en une requête
        ->leftJoin('p.category', 'c')
        ->addSelect('c')
        ->leftJoin('p.images', 'i')
        ->addSelect('i')
        ->leftJoin('p.reviews', 'r')
        ->addSelect('r')
        ->getQuery()
        ->getOneOrNullResult();
}
```

```php
// src/Controller/ProductController.php (modifié)

#[Route('/product/{id}', name: 'product_show')]
public function show(
    int $id,
    ProductRepository $productRepository
): Response {
    $product = $productRepository->findOneWithRelations($id);
    
    if (!$product) {
        throw $this->createNotFoundException();
    }
    
    return $this->render('product/show.html.twig', [
        'product' => $product,
    ]);
}
```

#### Étape 6 : Vérifier l'amélioration

```
Nouveau profil :
Queries: 1 ✓
Time: 25ms ✓
Response Time: 120ms ✓

Gain : 96% !
```

---

## 7.5 Optimisation backend (Symfony)

### Les leviers d'optimisation Symfony

Imaginez que vous optimisez une chaîne de production industrielle. Vous pouvez accélérer chaque machine (le code),
réduire les allers-retours (les requêtes), mettre en cache les pièces fréquentes (cache), et huiler les rouages (
OpCache). Appliquons cette méthodologie à Symfony.

```mermaid
graph TB
    A[Requête HTTP] --> B{Cache HTTP ?}
    B -->|Hit| Z[Réponse]
    B -->|Miss| C{OpCache ?}
    C -->|Activé| D[Code précompilé]
    C -->|Désactivé| E[Parsing PHP lent]
    D --> F{Cache App ?}
    E --> F
    F -->|Hit| Z
    F -->|Miss| G[Doctrine]
    G --> H{Cache Doctrine ?}
    H -->|Hit| I[Résultats en mémoire]
    H -->|Miss| J[Requête BDD]
    I --> Z
    J --> Z
    style B fill: #90EE90
    style F fill: #90EE90
    style H fill: #90EE90
```

### 1. OpCache : le turbo gratuit

OpCache est comme un cache de recettes déjà préparées. Au lieu de relire la recette (parser le code PHP) à chaque fois,
vous l'avez déjà en tête.

#### Configuration OpCache

```ini
; /etc/php/8.2/cli/php.ini et fpm/php.ini

; Activer OpCache
opcache.enable=1
opcache.enable_cli=1

; Mémoire allouée (128MB minimum)
opcache.memory_consumption=128

; Nombre de fichiers max (ajuster selon votre projet)
opcache.max_accelerated_files=20000

; Valider les timestamps en dev, désactiver en prod
opcache.validate_timestamps=0  ; Production
; opcache.validate_timestamps=1  ; Développement

; Durée du cache (inutile si validate_timestamps=0)
opcache.revalidate_freq=2

; Optimisations supplémentaires
opcache.fast_shutdown=1
opcache.interned_strings_buffer=16
```

**Impact :** Gain de **30-50%** sur le temps de réponse, **SANS AUCUN CHANGEMENT DE CODE**.

> **Vérification** : `php -i | grep opcache` ou via le Symfony Profiler (panel Performance)

### 2. Optimisation de l'autoloader Composer

```bash
# En production, TOUJOURS générer l'autoloader optimisé
composer install --no-dev --optimize-autoloader --classmap-authoritative

# Dump optimisé de l'autoloader
composer dump-autoload --optimize --classmap-authoritative
```

**Ce que ça fait :**

- **optimize** : Convertit PSR-4/PSR-0 en classmap
- **classmap-authoritative** : Ne cherche pas sur le filesystem, plus rapide

**Impact :** Gain de **10-15%** sur le bootstrap de l'application.

### 3. Cache application avec Symfony Cache

#### Cache de résultats coûteux

Imaginez que vous calculez chaque jour la météo pour demain. Pourquoi recalculer toutes les heures ? Stockez le résultat
et réutilisez-le.

```php
// src/Service/StatisticsService.php

namespace App\Service;

use Psr\Cache\CacheItemPoolInterface;

class StatisticsService
{
    public function __construct(
        private CacheItemPoolInterface $cache,
        private ProductRepository $productRepository
    ) {}
    
    /**
     * Calcul lourd : statistiques sur 1 million de produits
     * Temps sans cache : 5 secondes
     * Temps avec cache : 5ms
     */
    public function getProductStatistics(): array
    {
        // Clé de cache unique
        $cacheKey = 'product_statistics';
        
        // Essayer de récupérer du cache
        $cacheItem = $this->cache->getItem($cacheKey);
        
        // Si en cache, retourner directement
        if ($cacheItem->isHit()) {
            return $cacheItem->get();
        }
        
        // Sinon, calculer (opération coûteuse)
        $statistics = $this->calculateStatistics();
        
        // Mettre en cache pour 1 heure
        $cacheItem->set($statistics);
        $cacheItem->expiresAfter(3600);
        $this->cache->save($cacheItem);
        
        return $statistics;
    }
    
    private function calculateStatistics(): array
    {
        // Calculs lourds ici
        $totalProducts = $this->productRepository->count([]);
        $averagePrice = $this->productRepository->getAveragePrice();
        // ... autres calculs
        
        return [
            'total' => $totalProducts,
            'average_price' => $averagePrice,
            // ...
        ];
    }
}
```

#### Configuration du cache

```yaml
# config/packages/cache.yaml

framework:
  cache:
    # APCu pour le cache local (très rapide)
    app: cache.adapter.apcu

    # Redis pour cache partagé entre serveurs
    # app: cache.adapter.redis
    # default_redis_provider: redis://localhost

    pools:
      # Pool spécifique pour les statistiques
      # Durée de vie plus longue
      cache.statistics:
        adapter: cache.app
        default_lifetime: 3600
```

### 4. Cache HTTP avec headers

```php
// src/Controller/ProductController.php

use Symfony\Component\HttpFoundation\Response;

#[Route('/product/{id}', name: 'product_show')]
public function show(Product $product): Response
{
    $response = $this->render('product/show.html.twig', [
        'product' => $product,
    ]);
    
    // Cache côté client (navigateur)
    // et reverse proxy (Varnish, CDN)
    $response->setSharedMaxAge(3600);  // 1h cache public
    $response->setMaxAge(600);          // 10min cache navigateur
    
    // ETag pour validation
    $response->setETag(
        md5($product->getUpdatedAt()->format('c'))
    );
    
    // Last-Modified pour validation
    $response->setLastModified($product->getUpdatedAt());
    
    // Vérifier si le client a déjà la version actuelle
    if ($response->isNotModified($this->get('request_stack')
        ->getCurrentRequest())) {
        return $response; // Retourne 304 Not Modified
    }
    
    return $response;
}
```

**Impact :** Le serveur ne génère même pas la page si elle n'a pas changé. Retour 304 en **< 5ms**.

### 5. Réduction du nombre de bundles

Chaque bundle Symfony a un coût de chargement. En production, désactivez les bundles de dev.

```php
// config/bundles.php

return [
    // Bundles de production
    Symfony\Bundle\FrameworkBundle\FrameworkBundle::class => ['all' => true],
    Doctrine\Bundle\DoctrineBundle\DoctrineBundle::class => ['all' => true],
    
    // Bundles de dev uniquement
    Symfony\Bundle\WebProfilerBundle\WebProfilerBundle::class => 
        ['dev' => true, 'test' => true],
    Symfony\Bundle\DebugBundle\DebugBundle::class => 
        ['dev' => true],
    Symfony\Bundle\MakerBundle\MakerBundle::class => 
        ['dev' => true],
];
```

### 6. Lazy Services

```yaml
# config/services.yaml

services:
  # Service lourd qui n'est pas toujours utilisé
  App\Service\HeavyService:
    lazy: true  # Instancié uniquement si appelé
```

**Avant lazy :**

- L'application instancie HeavyService à chaque requête
- Coût : +50ms de bootstrap

**Après lazy :**

- HeavyService n'est instancié que si on l'appelle
- Coût : 0ms si non utilisé

---

## 7.6 Profiling frontend (React)

### Les outils de profiling React

Imaginez que vous construisez une voiture. Vous avez optimisé le moteur (backend), mais si les roues sont carrées (
frontend), la voiture n'ira nulle part. Le frontend est AUSSI important.

#### 1. React DevTools Profiler

React DevTools inclut un Profiler qui enregistre **pourquoi** et **quand** vos composants re-render.

**Installation :**

```bash
# Extension Chrome ou Firefox
# Chercher "React Developer Tools"
```

**Utilisation :**

```jsx
// src/App.jsx - Activer le Profiler en dev

import React, {Profiler} from 'react';

function onRenderCallback(
    id,              // "ProductList" - identifiant du Profiler
    phase,           // "mount" ou "update"
    actualDuration,  // Temps de rendu de ce composant
    baseDuration,    // Temps de rendu estimé sans memo
    startTime,       // Quand React a commencé à rendre
    commitTime,      // Quand React a commit ce rendu
    interactions     // Set des interactions en cours
) {
    console.log(`${id} rendered in ${actualDuration}ms`);
}

function App() {
    return (
        <Profiler id="ProductList" onRender={onRenderCallback}>
            <ProductList/>
        </Profiler>
    );
}
```

**Lecture du Profiler :**

```
┌────────────────────────────────────────────┐
│ Flamegraph React Profiler                  │
├────────────────────────────────────────────┤
│ App (2ms)                                  │
│  └─ ProductList (150ms) ⚠️                  │
│      ├─ ProductCard (5ms) × 100            │
│      │    └─ ProductImage (2ms)            │
│      └─ Pagination (3ms)                   │
└────────────────────────────────────────────┘
```

> **Interprétation** : ProductList prend 150ms à render. C'est normal si on affiche 100 produits pour la première fois (
> mount), mais si c'est un re-render sans changement de données, c'est un problème !

#### 2. Chrome DevTools Performance

L'outil Performance de Chrome est comme une caméra haute vitesse pour votre app. Il capture TOUT : JavaScript, layout,
paint, etc.

**Workflow :**

```
1. Ouvrir DevTools (F12)
2. Onglet "Performance"
3. Cliquer sur "Record" (cercle)
4. Interagir avec l'app (cliquer, scroller)
5. Stop
6. Analyser le flamegraph
```

**Métriques clés :**

- **FPS** : Frames per second (objectif : 60 FPS)
- **CPU** : Temps JavaScript vs Rendering vs Idle
- **Network** : Requêtes pendant l'interaction

#### 3. Lighthouse et Core Web Vitals

Lighthouse vous donne une note sur 100 et des recommandations.

```bash
# Via Chrome DevTools
# Onglet "Lighthouse" > "Analyze page load"

# Ou via CLI
npm install -g lighthouse
lighthouse https://votre-app.com --view
```

**Core Web Vitals (métriques Google) :**

```
┌────────────────────────────────────────────┐
│ LCP (Largest Contentful Paint)             │
│ Temps avant affichage du contenu principal │
│ Cible : < 2.5s                             │
├────────────────────────────────────────────┤
│ FID (First Input Delay)                    │
│ Temps de réaction au premier clic          │
│ Cible : < 100ms                            │
├────────────────────────────────────────────┤
│ CLS (Cumulative Layout Shift)              │
│ Stabilité visuelle (pas de "saut")         │
│ Cible : < 0.1                              │
└────────────────────────────────────────────┘
```

### Exemple pratique : profiler une liste de produits lente

#### Situation initiale {id="situation-initiale_1"}

```jsx
// src/components/ProductList.jsx

import React, {useState, useEffect} from 'react';

function ProductList() {
    const [products, setProducts] = useState([]);
    const [filter, setFilter] = useState('');

    useEffect(() => {
        fetch('/api/products')
            .then(res => res.json())
            .then(setProducts);
    }, []);

    // PROBLÈME : Filtrage recalculé à chaque render !
    const filteredProducts = products.filter(product =>
        product.name.toLowerCase().includes(filter.toLowerCase())
    );

    return (
        <div>
            <input
                value={filter}
                onChange={e => setFilter(e.target.value)}
                placeholder="Rechercher..."
            />

            {/* PROBLÈME : 1000 composants rendus ! */}
            {filteredProducts.map(product => (
                <ProductCard key={product.id} product={product}/>
            ))}
        </div>
    );
}

function ProductCard({product}) {
    // PROBLÈME : Composant re-render même si product n'a pas changé
    console.log('Rendering product:', product.id);

    return (
        <div className="product-card">
            <img src={product.imageUrl} alt={product.name}/>
            <h3>{product.name}</h3>
            <p>{product.price} €</p>
        </div>
    );
}
```

#### Analyse React Profiler

```
Profiler Results:
└─ ProductList update (850ms) ⚠️
    └─ ProductCard × 1000 (0.8ms chacun)
    
Pourquoi ? Chaque frappe clavier re-render TOUT !
```

#### Solution 1 : useMemo pour le filtrage

```jsx
import React, {useState, useEffect, useMemo} from 'react';

function ProductList() {
    const [products, setProducts] = useState([]);
    const [filter, setFilter] = useState('');

    useEffect(() => {
        fetch('/api/products')
            .then(res => res.json())
            .then(setProducts);
    }, []);

    // useMemo : ne recalcule que si products ou filter changent
    const filteredProducts = useMemo(() => {
        console.log('Filtering products...');
        return products.filter(product =>
            product.name.toLowerCase().includes(filter.toLowerCase())
        );
    }, [products, filter]); // Dépendances

    return (
        <div>
            <input
                value={filter}
                onChange={e => setFilter(e.target.value)}
                placeholder="Rechercher..."
            />

            {filteredProducts.map(product => (
                <ProductCard key={product.id} product={product}/>
            ))}
        </div>
    );
}
```

**Impact :** Le filtrage n'est recalculé que quand nécessaire, pas à chaque render.

#### Solution 2 : React.memo pour ProductCard

```jsx
import React from 'react';

// React.memo empêche le re-render si les props n'ont pas changé
const ProductCard = React.memo(function ProductCard({product}) {
    console.log('Rendering product:', product.id);

    return (
        <div className="product-card">
            <img src={product.imageUrl} alt={product.name}/>
            <h3>{product.name}</h3>
            <p>{product.price} €</p>
        </div>
    );
});

export default ProductCard;
```

**Impact :** Si `product` n'a pas changé, le composant ne re-render pas.

#### Solution 3 : Virtualisation avec react-window

Pour 1000 produits, on ne devrait rendre que ce qui est **visible à l'écran**.

```bash
npm install react-window
```

```jsx
import {FixedSizeList as List} from 'react-window';

function ProductList() {
    const [products, setProducts] = useState([]);
    const [filter, setFilter] = useState('');

    useEffect(() => {
        fetch('/api/products')
            .then(res => res.json())
            .then(setProducts);
    }, []);

    const filteredProducts = useMemo(() => {
        return products.filter(product =>
            product.name.toLowerCase().includes(filter.toLowerCase())
        );
    }, [products, filter]);

    // Fonction de rendu pour chaque élément
    const Row = ({index, style}) => (
        <div style={style}>
            <ProductCard product={filteredProducts[index]}/>
        </div>
    );

    return (
        <div>
            <input
                value={filter}
                onChange={e => setFilter(e.target.value)}
                placeholder="Rechercher..."
            />

            {/* Ne rend que les éléments visibles + buffer */}
            <List
                height={600}        // Hauteur du conteneur
                itemCount={filteredProducts.length}
                itemSize={100}      // Hauteur de chaque produit
                width="100%"
            >
                {Row}
            </List>
        </div>
    );
}
```

**Impact :** Au lieu de rendre 1000 composants, on en rend ~10 (ceux visibles). Gain de **95%** en temps de rendu !

#### Résultats après optimisation

```
AVANT :
- Premier render : 850ms
- Frappe clavier : 850ms (re-render complet)
- Scroll : laggy (calcul de 1000 positions)

APRÈS :
- Premier render : 45ms
- Frappe clavier : 12ms (useMemo + memo)
- Scroll : fluide 60 FPS (virtualisation)
```

---

## 7.7 Optimisation frontend avancée

### 1. Code Splitting et Lazy Loading

Imaginez une bibliothèque où vous devez porter TOUS les livres pour lire un seul chapitre. Absurde, non ? Le code
splitting, c'est charger uniquement ce dont vous avez besoin.

#### Route-based splitting

```jsx
// src/App.jsx

import React, {Suspense, lazy} from 'react';
import {BrowserRouter, Routes, Route} from 'react-router-dom';

// Composants chargés immédiatement (essentiels)
import Header from './components/Header';
import Footer from './components/Footer';

// Composants chargés à la demande (lazy)
const HomePage = lazy(() => import('./pages/HomePage'));
const ProductPage = lazy(() => import('./pages/ProductPage'));
const AdminPage = lazy(() => import('./pages/AdminPage'));

function App() {
    return (
        <BrowserRouter>
            <Header/>

            {/* Suspense affiche un loader pendant le chargement */}
            <Suspense fallback={<div>Chargement...</div>}>
                <Routes>
                    <Route path="/" element={<HomePage/>}/>
                    <Route path="/product/:id" element={<ProductPage/>}/>
                    {/* AdminPage n'est chargé que si on visite /admin */}
                    <Route path="/admin" element={<AdminPage/>}/>
                </Routes>
            </Suspense>

            <Footer/>
        </BrowserRouter>
    );
}
```

**Impact :**

```
AVANT :
Bundle : app.js (2.5 MB)
Temps de chargement initial : 8s

APRÈS :
Bundles :
├─ main.js (300 KB) - Chargé immédiatement
├─ HomePage.chunk.js (150 KB) - Chargé si besoin
├─ ProductPage.chunk.js (200 KB) - Chargé si besoin
└─ AdminPage.chunk.js (1.8 MB) - Chargé si besoin

Temps de chargement initial : 1.2s (gain de 85%)
```

### 2. Optimisation des images

```jsx
// src/components/ProductImage.jsx

function ProductImage({src, alt}) {
    return (
        <picture>
            {/* Format WebP moderne (50% plus léger) */}
            <source
                srcSet={`${src}.webp`}
                type="image/webp"
            />

            {/* Fallback JPEG */}
            <img
                src={`${src}.jpg`}
                alt={alt}
                // Lazy loading natif du navigateur
                loading="lazy"
                // Réserve l'espace pour éviter CLS
                width="400"
                height="300"
            />
        </picture>
    );
}
```

### 3. Service Worker et mise en cache

```javascript
// public/service-worker.js

const CACHE_NAME = 'app-v1';
const CACHE_URLS = [
    '/',
    '/static/css/main.css',
    '/static/js/main.js',
    '/logo.png'
];

// Installation : mise en cache des ressources statiques
self.addEventListener('install', event => {
    event.waitUntil(
        caches.open(CACHE_NAME)
            .then(cache => cache.addAll(CACHE_URLS))
    );
});

// Interception des requêtes : cache-first strategy
self.addEventListener('fetch', event => {
    event.respondWith(
        caches.match(event.request)
            .then(response => {
                // Retourner du cache si disponible
                if (response) {
                    return response;
                }

                // Sinon, fetch depuis le réseau
                return fetch(event.request);
            })
    );
});
```

**Impact :** Visites suivantes = chargement instantané depuis le cache.

---

## 7.8 Optimisation de la base de données

### Le problème N+1 en profondeur

Le problème N+1 est LE problème de performance le plus fréquent. Imaginez que vous faites vos courses : vous achetez le
pain, vous rentrez chez vous. Puis vous repartez pour le lait. Puis pour les œufs. Absurde, non ?

#### Exemple de problème N+1

```php
// 1 requête pour récupérer les commandes
$orders = $entityManager->getRepository(Order::class)->findAll();

foreach ($orders as $order) {
    // N requêtes supplémentaires (1 par commande)
    echo $order->getCustomer()->getName();
    echo $order->getCustomer()->getEmail();
}

// Résultat : 1 + N requêtes
// Pour 100 commandes = 101 requêtes SQL !
```

#### Solution : JOINs et SELECT

```php
// src/Repository/OrderRepository.php

public function findAllWithCustomer(): array
{
    return $this->createQueryBuilder('o')
        // JOIN pour charger le client en même temps
        ->leftJoin('o.customer', 'c')
        ->addSelect('c')
        ->getQuery()
        ->getResult();
}

// Résultat : 1 seule requête SQL !
```

### Indexation : la clé de la vitesse

Un index, c'est comme l'index d'un livre. Sans lui, vous devez lire toutes les pages pour trouver un mot. Avec, vous
allez directement à la bonne page.

#### Quand créer un index ?

```php
// src/Entity/Product.php

use Doctrine\ORM\Mapping as ORM;

#[ORM\Entity]
#[ORM\Table(name: 'product')]
// Index sur 'sku' car recherché fréquemment
#[ORM\Index(name: 'idx_sku', columns: ['sku'])]
// Index composite sur category + active
#[ORM\Index(name: 'idx_category_active', columns: ['category_id', 'active'])]
class Product
{
    #[ORM\Column(type: 'string', length: 50, unique: true)]
    private string $sku;
    
    #[ORM\Column(type: 'boolean')]
    private bool $active;
    
    #[ORM\ManyToOne(targetEntity: Category::class)]
    private Category $category;
}
```

**Règles pour les index :**

1. Colonnes utilisées dans `WHERE`, `ORDER BY`, `JOIN`
2. Colonnes avec forte cardinalité (beaucoup de valeurs uniques)
3. Pas trop d'index (ralentit les INSERT/UPDATE)

#### EXPLAIN : analyser les requêtes

```sql
-- Analyser une requête lente
EXPLAIN
SELECT *
FROM product
WHERE category_id = 5
  AND active = true;

-- Résultat SANS index :
┌──────┬────────┬─────────┬──────────┐
│ type
│
rows
│ key
│ Extra
│
├──────┼────────┼─────────┼──────────┤
│ ALL
│ 100000
│ NULL
│ Using
│
│      │        │         │ where
│
└──────┴────────┴─────────┴──────────┘
SCAN COMPLET ! Très lent.

-- Résultat AVEC index idx_category_active :
┌────────┬──────┬──────────────────────┬──────────┐
│ type
│ rows
│ key
│ Extra
│
├────────┼──────┼──────────────────────┼──────────┤
│ ref
│ 42
│ idx_category_active
│          │
└────────┴──────┴──────────────────────┴──────────┘
Index utilisé ! Rapide.
```

### Pagination efficace

```php
// src/Repository/ProductRepository.php

public function findPaginated(int $page, int $limit = 20): array
{
    return $this->createQueryBuilder('p')
        ->setFirstResult(($page - 1) * $limit)  // Offset
        ->setMaxResults($limit)                  // Limit
        ->getQuery()
        ->getResult();
}
```

> **Attention aux grands offsets** : `OFFSET 100000` est lent car PostgreSQL doit lire 100000 lignes pour les ignorer.
> Pour de la pagination profonde, utilisez la pagination par curseur.

---

## 7.9 Monitoring continu des performances

### Pourquoi le monitoring continu ?

Imaginez un médecin qui ne vous ausculte qu'une fois par an. Entre-temps, vous pourriez développer une maladie grave
sans le savoir. Le monitoring continu, c'est avoir un médecin qui surveille votre santé en permanence.

```mermaid
graph LR
    A[Application] --> B[Collecte Métriques]
    B --> C[Analyse]
    C --> D{Seuils dépassés ?}
    D -->|Non| E[OK]
    D -->|Oui| F[Alerte]
    F --> G[Investigation]
    G --> H[Optimisation]
    H --> A
    style D fill: #FFE1E1
    style F fill: #FF6B6B
    style H fill: #90EE90
```

### Budgets de performance

Définissez des seuils à ne pas dépasser :

```yaml
# performance-budget.yml

budgets:
  # Page d'accueil
  homepage:
    firstContentfulPaint: 1.5s
    largestContentfulPaint: 2.5s
    totalBundleSize: 300KB
    maxRequests: 50

  # Page produit
  product:
    firstContentfulPaint: 1.0s
    largestContentfulPaint: 2.0s
    apiResponseTime: 200ms
    databaseQueries: 10
```

### Tests de performance automatisés

```javascript
// tests/performance/homepage.spec.js

const {test, expect} = require('@playwright/test');

test('homepage performance', async ({page}) => {
    // Naviguer vers la page
    const response = await page.goto('https://your-app.com');

    // Vérifier le temps de réponse serveur
    expect(response.status()).toBe(200);
    const timing = await page.evaluate(() =>
        performance.timing.responseEnd - performance.timing.requestStart
    );
    expect(timing).toBeLessThan(500); // < 500ms

    // Vérifier les Core Web Vitals
    const metrics = await page.evaluate(() => ({
        lcp: performance.getEntriesByType('largest-contentful-paint')[0]
            ?.renderTime,
        fid: performance.getEntriesByType('first-input')[0]?.processingStart,
    }));

    expect(metrics.lcp).toBeLessThan(2500); // < 2.5s
});
```

### Alerting sur dégradations

```yaml
# config/monitoring/alerts.yml

alerts:
  - name: "Response time too high"
    condition: avg_response_time > 500ms
    duration: 5min
    notification:
      - slack: '#tech-alerts'
      - email: 'team@example.com'

  - name: "Database queries spike"
    condition: avg_queries_per_request > 20
    duration: 10min
    notification:
      - slack: '#database-alerts'
```

---

## Conclusion

### Ce que vous avez appris

Dans ce module, vous avez découvert l'art du profiling et de l'optimisation, une compétence essentielle pour tout
développeur professionnel. Vous êtes maintenant capables de :

1. **Profiler scientifiquement** : Mesurer avant d'optimiser, comparer avant/après
2. **Utiliser les bons outils** : Blackfire pour la prod, Xdebug pour le dev, Chrome DevTools pour le front
3. **Identifier les goulots** : Problèmes N+1, manque d'index, re-renders inutiles
4. **Optimiser méthodiquement** : Backend, frontend, base de données
5. **Monitorer en continu** : Ne pas optimiser une fois, mais surveiller toujours
<!--
### Pistes pour aller plus loin

**Approfondissement technique :**

- Étudier les patterns avancés de cache (cache warming, cache tags)
- Explorer WebAssembly pour des calculs lourds en frontend
- Apprendre le sharding et le partitioning de base de données
- Maîtriser les CDN et edge computing

**Outils avancés :**

- New Relic ou Datadog pour l'APM complet
- K6 ou Artillery pour les tests de charge
- webpack-bundle-analyzer pour optimiser le bundle
- pg_stat_statements pour analyser PostgreSQL

**Concepts théoriques :**

- Complexité algorithmique (Big O notation)
- Architecture microservices et communication async
- Event sourcing et CQRS
- Théorie des files d'attente
-->
> **Rappelez-vous** : *"Premature optimization is the root of all evil"* - Donald Knuth. Mais l'optimisation **informée
par des données** est la clé du succès.

---

## Questions techniques pour l'examen CDA

### Question 1

**Quelle est la différence entre Blackfire et Xdebug pour le profiling ?**

**Réponse suggérée :**
Blackfire et Xdebug sont tous deux des outils de profiling PHP, mais avec des cas d'usage différents :

- **Blackfire** est conçu pour la production : il a un impact minimal sur les performances (overhead <1%), fonctionne
  via un agent externe, et offre une interface web avec recommandations automatiques. C'est un outil SaaS avec un modèle
  freemium.
- **Xdebug** est conçu pour le développement : il ralentit significativement l'application (overhead 10-50x), génère des
  fichiers cachegrind locaux, et nécessite des outils tiers pour la visualisation (QCachegrind). C'est gratuit et
  open-source.

En production, on utilise Blackfire. En développement local, Xdebug suffit.

### Question 2

**Qu'est-ce qu'un problème N+1 et comment le détecter ?**

**Réponse suggérée :**
Le problème N+1 survient quand on exécute 1 requête pour récupérer N entités, puis N requêtes supplémentaires pour
récupérer leurs relations. Par exemple, récupérer 100 commandes puis une requête par commande pour obtenir le client
associé = 101 requêtes au total.

**Détection :**

- Symfony Profiler : panel Database montre des requêtes identiques répétées
- Blackfire : détecte automatiquement et alerte "N+1 Query detected"
- Logs SQL : activer `doctrine.dbal.logging` et observer les requêtes

**Solution :** Utiliser `JOIN` et `addSelect()` dans QueryBuilder pour faire du eager loading.

### Question 3

**Expliquez le fonctionnement d'OpCache et son impact sur les performances.**

**Réponse suggérée :**
OpCache est un système de cache de bytecode PHP intégré depuis PHP 5.5. Quand PHP exécute un fichier :

1. Sans OpCache : parser le code PHP → compiler en bytecode → exécuter (répété à chaque requête)
2. Avec OpCache : parser → compiler → **stocker en mémoire** → exécuter (parsing et compilation faits une seule fois)

**Impact :** Gain de 30-50% sur le temps de réponse car on saute les phases de parsing et compilation. En production,
toujours activer OpCache avec `opcache.validate_timestamps=0` pour éviter même la vérification des fichiers modifiés.

**Configuration clé :** `opcache.memory_consumption` (128MB minimum) et `opcache.max_accelerated_files` (adapter au
projet).

### Question 4

**Quels sont les trois Core Web Vitals et que mesurent-ils ?**

**Réponse suggérée :**
Les Core Web Vitals sont trois métriques définies par Google pour mesurer l'expérience utilisateur :

1. **LCP (Largest Contentful Paint)** : Temps avant affichage du plus grand élément de contenu visible (image, bloc de
   texte). Cible : < 2.5s. Mesure la **vitesse de chargement perçue**.

2. **FID (First Input Delay)** : Délai entre la première interaction utilisateur (clic, tap) et la réponse du
   navigateur. Cible : < 100ms. Mesure l'**interactivité**.

3. **CLS (Cumulative Layout Shift)** : Mesure les décalages visuels inattendus (ex: bouton qui bouge quand une image se
   charge). Cible : < 0.1. Mesure la **stabilité visuelle**.

Ces métriques impactent le référencement Google (SEO) et doivent être optimisées.

### Question 5

**Comment optimiser une requête Doctrine qui fait un SCAN complet de table ?**

**Réponse suggérée :**
Un SCAN complet signifie que PostgreSQL/MySQL lit toutes les lignes de la table au lieu d'utiliser un index. Solutions :

1. **Créer un index** sur les colonnes du WHERE :

```php
#[ORM\Index(name: 'idx_category_active', columns: ['category_id', 'active'])]
```

2. **Vérifier avec EXPLAIN** :

```sql
EXPLAIN
SELECT *
FROM product
WHERE category_id = 5;
```

Si `type = ALL`, il manque un index.

3. **Index composite** pour plusieurs colonnes fréquemment filtrées ensemble.

4. **Éviter les fonctions dans WHERE** : `WHERE LOWER(name) = 'test'` ne peut pas utiliser d'index. Stocker les valeurs
   en lowercase directement.

### Question 6

**Qu'est-ce que React.memo et quand l'utiliser ?**

**Réponse suggérée :**
`React.memo` est un Higher-Order Component qui empêche le re-render d'un composant si ses props n'ont pas changé. C'est
une optimisation de performance.

**Sans memo :**

```jsx
function ProductCard({product}) {
    return <div>{product.name}</div>;
}

// Re-render à chaque fois que le parent re-render
```

**Avec memo :**

```jsx
const ProductCard = React.memo(function ProductCard({product}) {
    return <div>{product.name}</div>;
});
// Re-render UNIQUEMENT si product change (shallow comparison)
```

**Quand l'utiliser :**

- Composants "lourds" à render
- Composants avec beaucoup d'instances (ex: liste de 100 cartes)
- Props qui changent rarement

**Quand ne PAS l'utiliser :**

- Composants légers (overhead de memo > bénéfice)
- Props qui changent à chaque render
- Optimisation prématurée (mesurer d'abord !)

### Question 7

**Expliquez la différence entre useMemo et useCallback.**

**Réponse suggérée :**
`useMemo` et `useCallback` sont des hooks d'optimisation React qui memoïzent des valeurs, mais avec des cas d'usage
différents :

**useMemo :** Memoïze le **résultat** d'un calcul coûteux

```jsx
const expensiveValue = useMemo(() => {
    return products.filter(p => p.price > 100);
}, [products]); // Recalcule uniquement si products change
```

**useCallback :** Memoïze une **fonction** pour éviter de la recréer

```jsx
const handleClick = useCallback(() => {
    console.log(selectedProduct);
}, [selectedProduct]); // Nouvelle fonction uniquement si selectedProduct change
```

**Différence clé :**

- `useMemo(() => fn)` retourne le résultat de `fn`
- `useCallback(fn)` retourne `fn` elle-même

**Usage typique :**

- `useMemo` : calculs lourds, filtrage, tri
- `useCallback` : fonctions passées en props à des composants mémoïzés

### Question 8

**Qu'est-ce que le code splitting et comment l'implémenter avec React.lazy ?**

**Réponse suggérée :**
Le code splitting est la technique de diviser le bundle JavaScript en plusieurs fichiers (chunks) chargés à la demande,
au lieu d'un gros fichier monolithique.

**Sans code splitting :**

```
Bundle : app.js (2.5 MB) → chargé entièrement au démarrage
Temps de chargement initial : 8s
```

**Avec code splitting :**

```jsx
import {lazy, Suspense} from 'react';

// Chargé à la demande
const AdminPage = lazy(() => import('./AdminPage'));

function App() {
    return (
        <Suspense fallback={<div>Loading...</div>}>
            <AdminPage/>
        </Suspense>
    );
}
```

**Résultat :**

```
Bundles :
- main.js (300 KB) → chargé au démarrage
- AdminPage.chunk.js (1.8 MB) → chargé uniquement si accès à /admin
Temps de chargement initial : 1.2s
```

**Cas d'usage :** Routes, modals, composants conditionnels rarement affichés.

### Question 9

**Comment fonctionne la mise en cache HTTP avec les headers Cache-Control ?**

**Réponse suggérée :**
Le header `Cache-Control` contrôle la mise en cache d'une ressource HTTP. Il définit qui peut mettre en cache (
navigateur, proxy, CDN) et pour combien de temps.

**Directives principales :**

```php
// Cache privé (navigateur seulement)
$response->headers->set('Cache-Control', 'private, max-age=3600');
// max-age=3600 : cache pendant 1h

// Cache public (navigateurs + CDN)
$response->headers->set('Cache-Control', 'public, max-age=86400');
// max-age=86400 : cache pendant 24h

// Pas de cache
$response->headers->set('Cache-Control', 'no-store');

// Validation obligatoire
$response->headers->set('Cache-Control', 'no-cache'); // Demande au serveur si la ressource est à jour
```

**Avec ETag pour validation :**

```php
$etag = md5($content);
$response->setETag($etag);
$response->setPublic();

if ($response->isNotModified($request)) {
    return $response; // 304 Not Modified, pas de contenu renvoyé
}
```

**Bénéfice :** Réduire la bande passante, accélérer le chargement, diminuer la charge serveur.

### Question 10

**Qu'est-ce qu'un index composite et quand est-il plus efficace qu'un index simple ?**

**Réponse suggérée :**
Un index composite (ou multi-colonnes) indexe plusieurs colonnes ensemble. Il est plus efficace qu'un index simple quand
on filtre ou trie fréquemment sur plusieurs colonnes simultanément.

**Exemple :**

```php
#[ORM\Index(name: 'idx_category_active', columns: ['category_id', 'active'])]
```

**Requête optimisée :**

```sql
SELECT *
FROM product
WHERE category_id = 5
  AND active = true;
-- Utilise idx_category_active efficacement
```

**Règle de la "leftmost prefix" :** Un index composite (A, B, C) peut servir pour :

- WHERE A
- WHERE A AND B
- WHERE A AND B AND C

Mais PAS pour :

- WHERE B (saute A)
- WHERE C (saute A et B)

**Quand l'utiliser :**

- Colonnes souvent filtrées ensemble dans WHERE
- Ordre important : colonne la plus sélective en premier
- Éviter trop d'index (ralentit INSERT/UPDATE)

### Question 11

**Expliquez le principe de virtualisation des listes avec react-window.**

**Réponse suggérée :**
La virtualisation (ou "windowing") consiste à ne rendre que les éléments **visibles à l'écran** dans une longue liste,
au lieu de rendre tous les éléments.

**Sans virtualisation :**

```jsx
{
    products.map(p => <ProductCard product={p}/>)
}
// 10 000 composants rendus = lag !
```

**Avec react-window :**

```jsx
import {FixedSizeList} from 'react-window';

<FixedSizeList
    height={600}          // Hauteur du conteneur visible
    itemCount={10000}     // Nombre total d'éléments
    itemSize={100}        // Hauteur de chaque élément
>
    {({index, style}) => (
        <div style={style}>
            <ProductCard product={products[index]}/>
        </div>
    )}
</FixedSizeList>
// Rend uniquement ~10 composants (ceux visibles + buffer)
```

**Bénéfice :** Passage de 10 000 DOM nodes à ~10, scroll fluide 60 FPS, temps de rendu divisé par 100.

**Cas d'usage :** Listes longues (> 100 éléments), tableaux, feeds infinis.

### Question 12

**Comment détecter et corriger une fuite mémoire dans une application Symfony ?**

**Réponse suggérée :**
Une fuite mémoire survient quand l'application alloue de la mémoire sans la libérer, causant une croissance continue de
la consommation.

**Détection :**

1. Observer l'usage mémoire croissant avec le temps
2. Profiler avec Blackfire : vérifier "Memory" dans le rapport
3. Xdebug : analyser les allocations mémoire
4. Monitoring : graphe mémoire en production

**Causes courantes en Symfony :**

**1. Doctrine garde les entités en mémoire :**

```php
// ❌ FUITE dans un import de 100 000 produits
foreach ($data as $item) {
    $product = new Product();
    $em->persist($product);
}
$em->flush(); // Toutes les entités en mémoire !

// ✅ SOLUTION : batch + clear
foreach ($data as $i => $item) {
    $product = new Product();
    $em->persist($product);
    
    if ($i % 100 === 0) {
        $em->flush();
        $em->clear(); // Libère la mémoire
    }
}
```

**2. Event listeners qui accumulent des données :**

```php
// ❌ FUITE : listener qui stocke tous les événements
class AuditListener {
    private array $events = []; // Grandit indéfiniment !
    
    public function onKernelRequest(RequestEvent $event) {
        $this->events[] = $event; // Jamais vidé
    }
}
```

**Solution :** Limiter la taille des collections, flush régulièrement vers DB/log.

### Question 13

**Quelle est la différence entre un index B-Tree et un index Hash en base de données ?**

**Réponse suggérée :**
Les index B-Tree et Hash sont deux structures de données pour indexer, mais avec des cas d'usage différents :

**Index B-Tree (par défaut) :**

- Structure arborescente triée
- Supporte : `=`, `<`, `>`, `<=`, `>=`, `BETWEEN`, `LIKE 'prefix%'`
- Utilisable pour `ORDER BY`
- Exemple : index sur `created_at` pour trier par date

**Index Hash :**

- Table de hachage
- Supporte UNIQUEMENT : `=`
- Très rapide pour égalité exacte
- Ne supporte PAS : `<`, `>`, `LIKE`, `ORDER BY`
- Exemple : index sur UUID

**En pratique :**

- PostgreSQL/MySQL utilisent B-Tree par défaut (plus polyvalent)
- Hash est rare car B-Tree est suffisant dans 99% des cas
- Utiliser Hash uniquement pour égalité stricte sur grandes tables

**PostgreSQL :**

```sql
CREATE INDEX idx_email_hash ON users USING HASH (email);
-- Utile si on fait UNIQUEMENT SELECT WHERE email = 'exact@match.com'
```

### Question 14

**Qu'est-ce qu'un Service Worker et comment peut-il améliorer les performances ?**

**Réponse suggérée :**
Un Service Worker est un script JavaScript qui s'exécute en arrière-plan, indépendamment de la page web, et agit comme
un proxy entre l'application et le réseau.

**Cas d'usage pour les performances :**

**1. Mise en cache des ressources statiques :**

```javascript
self.addEventListener('install', event => {
    event.waitUntil(
        caches.open('v1').then(cache => {
            return cache.addAll([
                '/css/main.css',
                '/js/app.js',
                '/images/logo.png'
            ]);
        })
    );
});
```

**2. Stratégie cache-first :**

```javascript
self.addEventListener('fetch', event => {
    event.respondWith(
        caches.match(event.request)
            .then(response => response || fetch(event.request))
    );
});
// Charge du cache si disponible, sinon réseau
```

**Bénéfices :**

- Chargement instantané des visites suivantes (depuis cache)
- Fonctionne offline
- Réduit la bande passante

**Limitations :**

- Nécessite HTTPS (sauf localhost)
- Gestion du cache manuelle (invalidation)

### Question 15

**Comment diagnostiquer et optimiser un temps de "Time To First Byte" (TTFB) élevé ?**

**Réponse suggérée :**
Le TTFB (Time To First Byte) est le temps entre la requête HTTP et la réception du premier octet de réponse. Il mesure
la **performance serveur**.

**TTFB élevé (> 600ms) indique :**

- Serveur surchargé (CPU, RAM)
- Code backend lent
- Requêtes base de données lentes
- Latence réseau

**Diagnostic :**

**1. Identifier la cause avec le Symfony Profiler :**

```
Timeline :
├─ kernel.request (5ms)
├─ security (10ms)
├─ controller (500ms) ← Problème ici !
└─ kernel.response (5ms)
TTFB : 520ms
```

**2. Profiler avec Blackfire :** Identifier les fonctions lentes

**3. Panel Database :** Vérifier les requêtes SQL

**Solutions courantes :**

```php
// ❌ LENT : Requête non optimisée
$products = $repository->findAll(); // 50ms
foreach ($products as $p) {
    $p->getCategory()->getName(); // +1ms × 1000 = 1000ms
}
// TTFB : 1050ms

// ✅ RAPIDE : Eager loading
$products = $repository->findAllWithCategory(); // 80ms
// TTFB : 80ms
```

**Optimisations serveur :**

- OpCache activé
- Caching des résultats coûteux
- Mise à niveau du serveur (plus de RAM/CPU)
- CDN pour les assets statiques