# Testing Avancé avec BDD (Behat)

## Objectifs pédagogiques

À l'issue de ce module, vous serez capable de :

- Comprendre et appliquer les principes du Behavior-Driven Development (BDD)
- Écrire des scénarios de test en langage Gherkin compréhensibles par tous
- Installer et configurer Behat dans un projet Symfony
- Créer des contextes et implémenter des steps de test
- Utiliser Mink pour tester des interfaces web
- Intégrer Behat dans un pipeline CI/CD
- Collaborer efficacement entre équipes métier et technique

## Introduction : Pourquoi le BDD change la donne

Imaginez que vous construisez une maison. L'architecte dessine des plans,
mais utilise un langage technique que le client ne comprend pas toujours.
Résultat ? Des malentendus, des modifications tardives, et parfois...
une maison qui ne correspond pas aux attentes.

Le BDD (Behavior-Driven Development) résout ce problème en créant un
**langage commun** entre tous les acteurs d'un projet : développeurs,
testeurs, product owners, et même clients. Au lieu de parler de "tests
unitaires" ou de "couverture de code", on parle de **comportements
attendus** de l'application, dans un langage que tout le monde comprend.

Behat est l'outil PHP qui permet de mettre en œuvre cette approche.
Il transforme vos spécifications métier en tests automatisés, créant
ainsi une documentation vivante de votre application.

> **En production**, le BDD permet de réduire drastiquement les bugs en
> production, d'améliorer la collaboration entre équipes, et de créer
> une documentation toujours à jour.

## Notions abordées et correspondance REAC

Ce module couvre les compétences suivantes du référentiel CDA :

| Notion | Compétence REAC | Description |
|--------|-----------------|-------------|
| BDD et Gherkin | Développer des composants d'accès aux données | Tests d'intégration avec la base de données |
| Behat avec Symfony | Développer la partie back-end d'une application web | Tests fonctionnels de l'API et des services |
| Mink | Développer une application web | Tests end-to-end de l'interface utilisateur |
| CI/CD | Préparer le déploiement d'une application web | Automatisation des tests dans le pipeline |

---

## 2.1 Introduction au Behavior-Driven Development

### Le problème que résout le BDD

Avez-vous déjà vécu cette situation ? Le développement est terminé,
les tests passent au vert, mais lors de la démonstration, le product
owner dit : "Ce n'est pas du tout ce que je voulais !"

Ce scénario classique illustre un problème fondamental : **la
compréhension différente des besoins** entre les équipes métier et
technique.

```plantuml
@startuml
!define RECTANGLE class

skinparam backgroundColor transparent
skinparam rectangleFontSize 11
skinparam rectangleBackgroundColor LightBlue

rectangle "Product Owner" as PO #LightGreen
rectangle "Développeur" as DEV #LightBlue
rectangle "Testeur" as QA #LightYellow

PO --> DEV : "Je veux pouvoir filtrer"
DEV --> QA : "J'ai fait un filtre"
QA --> PO : "Le filtre fonctionne"
PO --> DEV : "Mais ce n'est pas\nce que je voulais!" #Red

note right of PO
  Incompréhension
  entre les parties
end note
@enduml
```

### Exemple concret : La fonctionnalité de panier

Prenons un exemple classique : un panier d'achat e-commerce.

**Approche traditionnelle** (spécification technique) :
```
TestPanier::testAjoutProduit()
  - Vérifie que la méthode addItem() 
    incrémente le compteur
  - Vérifie que le total est recalculé
```

**Approche BDD** (comportement métier) :
```gherkin
Fonctionnalité: Gestion du panier
  En tant que client
  Je veux ajouter des produits au panier
  Afin de préparer ma commande

  Scénario: Ajout d'un produit au panier vide
    Étant donné que mon panier est vide
    Quand j'ajoute "iPhone 15" au panier
    Alors mon panier contient 1 produit
    Et le total est de "999.00 EUR"
```

Voyez-vous la différence ? Le second format est compréhensible par
**tous les membres de l'équipe**, y compris ceux qui ne programment pas.

### La théorie derrière le BDD

Le BDD a été formalisé par Dan North en 2006. Il repose sur trois
piliers fondamentaux :

#### 1. Les Trois Amigos

Avant de développer une fonctionnalité, trois rôles se réunissent :

- **Product Owner** : définit la valeur métier
- **Développeur** : évalue la faisabilité technique
- **Testeur** : identifie les cas limites

```plantuml
@startuml
skinparam backgroundColor transparent

!define PERSON actor

PERSON "Product\nOwner" as PO
PERSON "Développeur" as DEV
PERSON "Testeur" as QA

PO -down-> DEV : Valeur métier
DEV -down-> QA : Faisabilité
QA -up-> PO : Cas limites

note as N1
  Session collaborative
  pour définir les
  comportements attendus
end note
@enduml
```

#### 2. La structure Given-When-Then

Chaque scénario suit cette structure logique :

- **Given** (Étant donné) : le contexte initial
- **When** (Quand) : l'action effectuée
- **Then** (Alors) : le résultat attendu

Cette structure force à penser en termes de **cause → action → effet**.

#### 3. Outside-In Development

Le BDD encourage à développer de l'extérieur vers l'intérieur :

1. Écrire le scénario (comportement visible)
2. Faire échouer le test
3. Implémenter juste assez de code
4. Faire passer le test
5. Refactorer

> Cette approche garantit que vous ne développez que ce qui apporte
> de la valeur métier.

### BDD vs TDD : Quelle différence ?

```plantuml
@startuml
skinparam backgroundColor transparent

rectangle "TDD" {
  [Tests unitaires]
  [Code]
  [Refactor]
  
  [Tests unitaires] --> [Code]
  [Code] --> [Refactor]
  [Refactor] --> [Tests unitaires]
  
  note bottom
    Focus: Comment
    le code fonctionne
  end note
}

rectangle "BDD" {
  [Scénarios métier]
  [Tests d'acceptation]
  [Implémentation]
  
  [Scénarios métier] --> [Tests d'acceptation]
  [Tests d'acceptation] --> [Implémentation]
  [Implémentation] --> [Scénarios métier]
  
  note bottom
    Focus: Pourquoi
    et ce que fait l'application
  end note
}
@enduml
```

**TDD** se concentre sur la qualité technique du code.  
**BDD** se concentre sur la valeur métier et les comportements.

> Ils sont complémentaires ! Utilisez le BDD pour les tests
> fonctionnels et le TDD pour les tests unitaires.

---

## 2.2 Installation et configuration de Behat

### Préparation de l'environnement

Avant de plonger dans Behat, assurez-vous d'avoir un projet Symfony
fonctionnel. Imaginez Behat comme un inspecteur qualité qui va
vérifier que votre application se comporte correctement.

### Installation via Composer

```bash
# Installation de Behat et ses dépendances
composer require --dev behat/behat

# Installation de l'extension Symfony pour Behat
composer require --dev friends-of-behat/symfony-extension

# Installation de Mink pour les tests web
composer require --dev behat/mink behat/mink-extension
composer require --dev friends-of-behat/mink-extension

# Driver pour tester sans navigateur
composer require --dev behat/mink-browserkit-driver

# Driver pour tester avec un vrai navigateur
composer require --dev behat/mink-selenium2-driver
```

> **Note** : L'installation peut prendre quelques minutes. Behat
> télécharge plusieurs dépendances pour offrir toutes ses
> fonctionnalités.

### Initialisation de Behat

```bash
# Création de la structure de base
vendor/bin/behat --init
```

Cette commande crée :
```
features/
├── bootstrap/
│   └── FeatureContext.php
```

### Configuration initiale (behat.yml)

Créez le fichier `behat.yml` à la racine du projet :

```yaml
# behat.yml
default:
  suites:
    default:
      contexts:
        - FeatureContext
        - App\Tests\Behat\UserContext
      
  extensions:
    # Extension Symfony pour accéder aux services
    FriendsOfBehat\SymfonyExtension:
      bootstrap: tests/bootstrap.php
    
    # Extension Mink pour les tests web
    Behat\MinkExtension:
      base_url: 'http://localhost:8000'
      sessions:
        symfony:
          symfony: ~
        
        # Session pour tests JavaScript (optionnel)
        selenium2:
          selenium2:
            browser: chrome
            capabilities:
              browserName: chrome
              browser: chrome
              version: ''
      
      # Navigateur par défaut
      default_session: symfony
      javascript_session: selenium2
```

**Explication du contexte** :

- `suites` : permet d'organiser vos tests (API, frontend, admin...)
- `SymfonyExtension` : donne accès au container Symfony dans les tests
- `MinkExtension` : permet d'interagir avec des pages web
- `base_url` : URL de votre application en dev
- `sessions` : différents modes d'exécution (avec/sans JavaScript)

### Structure des dossiers

Organisez vos tests de manière cohérente :

```
features/
├── bootstrap/
│   ├── FeatureContext.php
│   └── ApiContext.php
├── user/
│   ├── registration.feature
│   └── authentication.feature
├── product/
│   ├── catalog.feature
│   └── cart.feature
└── admin/
    └── user_management.feature

tests/
├── Behat/
│   ├── UserContext.php
│   ├── ProductContext.php
│   └── ApiContext.php
└── bootstrap.php
```

### Configuration pour Symfony

Créez un fichier `tests/bootstrap.php` :

```php
<?php
// tests/bootstrap.php

use Symfony\Component\Dotenv\Dotenv;

require dirname(__DIR__) . '/vendor/autoload.php';

// Charger les variables d'environnement pour les tests
if (file_exists(dirname(__DIR__) . '/config/bootstrap.php')) {
    require dirname(__DIR__) . '/config/bootstrap.php';
} elseif (method_exists(Dotenv::class, 'bootEnv')) {
    (new Dotenv())->bootEnv(dirname(__DIR__) . '/.env');
}

// Définir l'environnement de test
$_SERVER['APP_ENV'] = $_ENV['APP_ENV'] = 'test';
$_SERVER['APP_DEBUG'] = $_ENV['APP_DEBUG'] = '1';
```

### Configuration avancée pour différents environnements

```yaml
# behat.yml
default:
  suites:
    api:
      paths: ['%paths.base%/features/api']
      contexts:
        - App\Tests\Behat\ApiContext
    
    frontend:
      paths: ['%paths.base%/features/frontend']
      contexts:
        - App\Tests\Behat\FrontendContext
      filters:
        tags: '@frontend'
  
  extensions:
    FriendsOfBehat\SymfonyExtension: ~
    
    Behat\MinkExtension:
      base_url: 'http://localhost:8000'
      sessions:
        symfony:
          symfony: ~

# Profile pour l'intégration continue
ci:
  extensions:
    Behat\MinkExtension:
      base_url: 'http://web:80'
      sessions:
        symfony:
          symfony: ~

# Profile pour tester avec un vrai navigateur
javascript:
  extensions:
    Behat\MinkExtension:
      javascript_session: selenium2
```

**Utilisation des profiles** :

```bash
# Exécution normale
vendor/bin/behat

# Exécution en CI
vendor/bin/behat --profile=ci

# Tests JavaScript
vendor/bin/behat --profile=javascript
```

> **Astuce** : Créez des profiles différents pour le développement,
> la CI, et les tests JavaScript. Cela évite de modifier la
> configuration à chaque contexte.

### Vérification de l'installation

```bash
# Liste toutes les définitions de steps disponibles
vendor/bin/behat -dl

# Exécute les tests (devrait être vide pour l'instant)
vendor/bin/behat
```

---

## 2.3 Écriture de Features Gherkin

### Le langage Gherkin : parler humain aux machines

Imaginez que vous racontez une histoire à un enfant : "Il était une
fois un utilisateur qui voulait acheter un produit..." Le langage
Gherkin fonctionne exactement comme ça : il raconte des histoires
que tout le monde comprend, et que Behat sait exécuter.

### Syntaxe de base

Créez votre première feature :

```gherkin
# features/user/registration.feature

# language: fr
Fonctionnalité: Inscription utilisateur
  En tant que visiteur
  Je veux pouvoir créer un compte
  Afin d'accéder aux fonctionnalités réservées aux membres

  Contexte:
    Étant donné que je suis sur la page d'inscription

  Scénario: Inscription avec des données valides
    Quand je remplis "email" avec "john@example.com"
    Et je remplis "password" avec "SecureP@ss123"
    Et je remplis "passwordConfirm" avec "SecureP@ss123"
    Et je clique sur "S'inscrire"
    Alors je devrais voir "Compte créé avec succès"
    Et je devrais être connecté

  Scénario: Inscription avec un email déjà utilisé
    Étant donné qu'un utilisateur existe avec l'email 
      "existing@example.com"
    Quand je remplis "email" avec "existing@example.com"
    Et je remplis "password" avec "SecureP@ss123"
    Et je remplis "passwordConfirm" avec "SecureP@ss123"
    Et je clique sur "S'inscrire"
    Alors je devrais voir "Cet email est déjà utilisé"
```

**Explication du contexte** :

- `# language: fr` : indique à Behat d'utiliser les mots-clés français
- `Fonctionnalité` : titre et description de la fonctionnalité
- `En tant que / Je veux / Afin de` : pattern User Story
- `Contexte` : steps exécutés avant chaque scénario
- `Scénario` : un cas de test spécifique

### Structure d'une Feature

```plantuml
@startuml
skinparam backgroundColor transparent

rectangle "Feature" {
  rectangle "En-tête" #LightBlue {
    [Titre]
    [Description]
    [Rôle]
  }
  
  rectangle "Contexte (optionnel)" #LightGreen {
    [Steps communs]
  }
  
  rectangle "Scénarios" #LightYellow {
    rectangle "Scénario 1" {
      [Given]
      [When]
      [Then]
    }
    rectangle "Scénario 2" {
      [Given]
      [When]
      [Then]
    }
  }
}
@enduml
```

### Les mots-clés Gherkin

| Mot-clé | Usage | Exemple |
|---------|-------|---------|
| `Étant donné` (Given) | Contexte initial | "que je suis connecté" |
| `Quand` (When) | Action | "je clique sur le bouton" |
| `Alors` (Then) | Vérification | "je devrais voir un message" |
| `Et` (And) | Continuation | "et je devrais être redirigé" |
| `Mais` (But) | Contraste | "mais pas de message d'erreur" |

### Scénarios avec tables de données

Pour tester plusieurs cas similaires, utilisez des tables :

```gherkin
# features/product/validation.feature

# language: fr
Fonctionnalité: Validation des produits

  Scénario: Validation du prix
    Étant donné que je suis sur la page de création de produit
    Quand je crée un produit avec les données suivantes:
      | nom          | prix    | stock |
      | iPhone 15    | 999.00  | 50    |
      | MacBook Pro  | 2499.00 | 20    |
      | AirPods Pro  | 279.00  | 100   |
    Alors tous les produits devraient être créés
    Et je devrais voir 3 produits dans la liste
```

### Scenario Outline : éviter la répétition

Quand vous avez plusieurs variations du même scénario :

```gherkin
# features/user/authentication.feature

# language: fr
Fonctionnalité: Authentification

  Plan du scénario: Tentatives de connexion invalides
    Étant donné que je suis sur la page de connexion
    Quand je me connecte avec <email> et <password>
    Alors je devrais voir le message <message>
    Et je ne devrais pas être connecté

    Exemples:
      | email              | password    | message                |
      | ""                 | "password"  | "Email requis"         |
      | "user@example.com" | ""          | "Mot de passe requis"  |
      | "invalid"          | "password"  | "Email invalide"       |
      | "user@example.com" | "wrong"     | "Identifiants incorrects" |
```

**Avantage** : Un seul scénario génère 4 tests !

### Tags pour organiser et filtrer

```gherkin
# features/product/cart.feature

# language: fr
@cart @critical
Fonctionnalité: Panier d'achat

  @javascript
  Scénario: Ajout d'un produit avec AJAX
    Étant donné que je suis sur la page d'un produit
    Quand je clique sur "Ajouter au panier"
    Alors je devrais voir une notification "Produit ajouté"
    Et le compteur du panier devrait afficher "1"

  @slow
  Scénario: Ajout de 100 produits
    Quand j'ajoute 100 produits au panier
    Alors le panier devrait contenir 100 produits
```

**Exécution sélective** :

```bash
# Exécuter uniquement les tests critiques
vendor/bin/behat --tags=critical

# Exclure les tests lents
vendor/bin/behat --tags='~slow'

# Tests JavaScript uniquement
vendor/bin/behat --tags=javascript
```

### Background vs Contexte global

```gherkin
# features/admin/products.feature

# language: fr
Fonctionnalité: Gestion des produits (Admin)

  Contexte:
    Étant donné que je suis connecté en tant qu'administrateur
    Et que je suis sur le tableau de bord admin

  Scénario: Création d'un produit
    Quand je vais sur "Nouveau produit"
    Et je remplis le formulaire produit
    Et je clique sur "Créer"
    Alors le produit devrait être créé

  Scénario: Modification d'un produit
    Étant donné qu'un produit "iPhone" existe
    Quand je modifie le produit "iPhone"
    Et je change le prix à "899.00"
    Et je clique sur "Sauvegarder"
    Alors le prix devrait être mis à jour
```

Le `Contexte` est exécuté avant chaque scénario de cette feature.

### Bonnes pratiques d'écriture

#### 1. Soyez déclaratif, pas impératif

**Mauvais** (trop détaillé) :
```gherkin
Quand je clique sur le menu "Utilisateurs"
Et je clique sur "Ajouter un utilisateur"
Et je remplis "nom" avec "Dupont"
Et je remplis "prenom" avec "Jean"
Et je clique sur "Enregistrer"
```

**Bon** (orienté métier) :
```gherkin
Quand je crée un utilisateur "Jean Dupont"
```

#### 2. Un scénario = un comportement

Chaque scénario doit tester **une seule chose**.

#### 3. Utilisez des données réalistes

```gherkin
# Bon
Étant donné qu'un utilisateur "Jean Dupont" 
  avec l'email "jean.dupont@example.com"

# Moins bon
Étant donné qu'un utilisateur "test123" avec l'email "test@test.com"
```

#### 4. Évitez les dépendances entre scénarios

Chaque scénario doit être **indépendant** et exécutable seul.

---

## 2.4 Contextes et définitions de steps

### Le FeatureContext : le chef d'orchestre

Le FeatureContext est la classe PHP qui transforme vos phrases
Gherkin en actions concrètes. C'est comme un traducteur entre le
langage humain et le code.

### Création d'un contexte basique

```php
<?php
// features/bootstrap/FeatureContext.php

use Behat\Behat\Context\Context;
use Behat\Gherkin\Node\TableNode;

/**
 * Defines application features from the specific context.
 */
class FeatureContext implements Context
{
    private array $products = [];
    private ?string $lastResponse = null;

    /**
     * @Given que je suis sur la page d'accueil
     */
    public function queJeSuisSurLaPageDaccueil(): void
    {
        // Code pour aller sur la page d'accueil
        $this->visit('/');
    }

    /**
     * @When j'ajoute un produit {string} au prix de {float}
     */
    public function jajouteUnProduit(
        string $name, 
        float $price
    ): void {
        $this->products[] = [
            'name' => $name,
            'price' => $price,
        ];
    }

    /**
     * @Then je devrais avoir {int} produit(s)
     */
    public function jeDevraisAvoirProduits(int $count): void
    {
        if (count($this->products) !== $count) {
            throw new \Exception(
                sprintf(
                    'Expected %d products, got %d',
                    $count,
                    count($this->products)
                )
            );
        }
    }
}
```

**Explication du contexte** :

- Les annotations `@Given`, `@When`, `@Then` lient les phrases
  Gherkin aux méthodes PHP
- Les paramètres `{string}`, `{float}`, `{int}` capturent les valeurs
- Les méthodes lèvent des exceptions en cas d'échec

### Patterns de capture

```php
<?php

/**
 * Capture d'une chaîne entre guillemets
 * @When je recherche {string}
 * Usage: Quand je recherche "iPhone"
 */
public function jeRecherche(string $term): void
{
    // ...
}

/**
 * Capture d'un nombre entier
 * @Then je devrais voir {int} résultat(s)
 * Usage: Alors je devrais voir 5 résultats
 */
public function jeDevraisVoirResultats(int $count): void
{
    // ...
}

/**
 * Capture d'un nombre décimal
 * @Then le total devrait être {float} euros
 * Usage: Alors le total devrait être 99.99 euros
 */
public function leTotalDevraitEtre(float $amount): void
{
    // ...
}

/**
 * Capture avec expression régulière personnalisée
 * @When je me connecte avec l'email :email
 * Usage: Quand je me connecte avec l'email john@example.com
 */
public function jeMeConnecteAvecEmail(string $email): void
{
    // ...
}
```

### Gestion de l'état entre les steps

```php
<?php
// tests/Behat/UserContext.php

namespace App\Tests\Behat;

use App\Entity\User;
use Behat\Behat\Context\Context;
use Doctrine\ORM\EntityManagerInterface;

class UserContext implements Context
{
    private EntityManagerInterface $entityManager;
    private ?User $currentUser = null;
    private ?string $lastError = null;

    public function __construct(EntityManagerInterface $entityManager)
    {
        // Injection de dépendance grâce à SymfonyExtension
        $this->entityManager = $entityManager;
    }

    /**
     * @Given qu'un utilisateur {string} existe
     */
    public function quunUtilisateurExiste(string $email): void
    {
        $user = new User();
        $user->setEmail($email);
        $user->setPassword('hashed_password');
        
        $this->entityManager->persist($user);
        $this->entityManager->flush();
        
        // Sauvegarder pour utilisation ultérieure
        $this->currentUser = $user;
    }

    /**
     * @When je supprime cet utilisateur
     */
    public function jeSupprimeCetUtilisateur(): void
    {
        if (!$this->currentUser) {
            throw new \Exception('No current user to delete');
        }
        
        $this->entityManager->remove($this->currentUser);
        $this->entityManager->flush();
    }

    /**
     * @Then l'utilisateur ne devrait plus exister
     */
    public function lutilisateurNeDevraitPlusExister(): void
    {
        $user = $this->entityManager
            ->getRepository(User::class)
            ->find($this->currentUser->getId());
        
        if ($user !== null) {
            throw new \Exception('User still exists');
        }
    }
}
```

### Tables de données

```php
<?php

/**
 * @When je crée les produits suivants:
 */
public function jeCreeLesProduitssuivants(TableNode $table): void
{
    // $table->getHash() retourne un tableau associatif
    foreach ($table->getHash() as $row) {
        $product = new Product();
        $product->setName($row['nom']);
        $product->setPrice((float) $row['prix']);
        $product->setStock((int) $row['stock']);
        
        $this->entityManager->persist($product);
    }
    
    $this->entityManager->flush();
}
```

**Usage** :
```gherkin
Quand je crée les produits suivants:
  | nom         | prix    | stock |
  | iPhone 15   | 999.00  | 50    |
  | MacBook Pro | 2499.00 | 20    |
```

### Contextes partagés et composition

```php
<?php
// tests/Behat/ApiContext.php

namespace App\Tests\Behat;

use Behat\Behat\Context\Context;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\HttpKernel\KernelInterface;

class ApiContext implements Context
{
    private KernelInterface $kernel;
    private ?Response $response = null;

    public function __construct(KernelInterface $kernel)
    {
        $this->kernel = $kernel;
    }

    /**
     * @When j'envoie une requête :method à :url
     */
    public function jenvoieUneRequete(
        string $method, 
        string $url
    ): void {
        $request = Request::create($url, $method);
        $this->response = $this->kernel->handle($request);
    }

    /**
     * @When j'envoie une requête :method à :url avec:
     */
    public function jenvoieUneRequeteAvec(
        string $method,
        string $url,
        TableNode $data
    ): void {
        $payload = json_encode($data->getHash()[0]);
        
        $request = Request::create(
            $url,
            $method,
            [],
            [],
            [],
            ['CONTENT_TYPE' => 'application/json'],
            $payload
        );
        
        $this->response = $this->kernel->handle($request);
    }

    /**
     * @Then le code de réponse devrait être :code
     */
    public function leCodeDeReponseDev raitEtre(int $code): void
    {
        if ($this->response->getStatusCode() !== $code) {
            throw new \Exception(
                sprintf(
                    'Expected status code %d, got %d',
                    $code,
                    $this->response->getStatusCode()
                )
            );
        }
    }

    /**
     * Getter pour partager la réponse avec d'autres contextes
     */
    public function getResponse(): ?Response
    {
        return $this->response;
    }
}
```

### Configuration de plusieurs contextes

```yaml
# behat.yml
default:
  suites:
    api:
      paths: ['%paths.base%/features/api']
      contexts:
        - App\Tests\Behat\ApiContext
        - App\Tests\Behat\DatabaseContext

    frontend:
      paths: ['%paths.base%/features/frontend']
      contexts:
        - App\Tests\Behat\FrontendContext
        - App\Tests\Behat\DatabaseContext
```

---

## 2.5 Mink pour les tests web

### Mink : votre navigateur automatisé

Mink est comme un robot qui utilise votre application web exactement
comme le ferait un humain : il clique sur des boutons, remplit des
formulaires, et vérifie ce qu'il voit à l'écran.

### Installation des drivers

```bash
# Driver pour tests sans JavaScript
composer require --dev behat/mink-browserkit-driver

# Driver pour tests JavaScript (Selenium)
composer require --dev behat/mink-selenium2-driver

# Driver Goutte (deprecated mais encore utilisé)
composer require --dev behat/mink-goutte-driver
```

### Configuration dans behat.yml

```yaml
# behat.yml
default:
  extensions:
    Behat\MinkExtension:
      base_url: 'http://localhost:8000'
      sessions:
        # Session Symfony (rapide, sans JS)
        symfony:
          symfony: ~
        
        # Session Goutte (HTTP pur, sans JS)
        goutte:
          goutte: ~
        
        # Session Selenium (avec JavaScript)
        selenium2:
          selenium2:
            browser: chrome
            wd_host: 'http://selenium:4444/wd/hub'
      
      default_session: symfony
      javascript_session: selenium2
```

### Contexte Mink de base

```php
<?php
// tests/Behat/FrontendContext.php

namespace App\Tests\Behat;

use Behat\MinkExtension\Context\MinkContext;

/**
 * MinkContext fournit des steps prédéfinis
 * pour la navigation web
 */
class FrontendContext extends MinkContext
{
    /**
     * @When je vais sur la page de connexion
     */
    public function jeVaisSurLaPageDeConnexion(): void
    {
        $this->visitPath('/login');
    }

    /**
     * @When je me connecte avec :email et :password
     */
    public function jeMeConnecteAvec(
        string $email,
        string $password
    ): void {
        $this->fillField('email', $email);
        $this->fillField('password', $password);
        $this->pressButton('Se connecter');
    }

    /**
     * @Then je devrais voir mon tableau de bord
     */
    public function jeDevraisVoirMonTableauDeBord(): void
    {
        $this->assertSession()
            ->pageTextContains('Tableau de bord');
        $this->assertSession()
            ->addressEquals('/dashboard');
    }
}
```

### Navigation et interaction

```php
<?php

// Visiter une URL
$this->visit('/products');
$this->visitPath('/products'); // Utilise base_url

// Trouver un élément
$element = $this->getSession()
    ->getPage()
    ->find('css', '.product-card');

// Cliquer sur un élément
$this->clickLink('En savoir plus');
$this->pressButton('Ajouter au panier');

// Remplir des formulaires
$this->fillField('nom', 'Dupont');
$this->selectFieldOption('pays', 'France');
$this->checkField('cgu');
$this->uncheckField('newsletter');

// Attendre (pour AJAX)
$this->getSession()->wait(
    5000,
    "$('.notification').is(':visible')"
);
```

### Assertions sur le DOM

```php
<?php

// Texte visible
$this->assertSession()
    ->pageTextContains('Produit ajouté');
$this->assertSession()
    ->pageTextNotContains('Erreur');

// Présence d'éléments
$this->assertSession()
    ->elementExists('css', '.alert-success');
$this->assertSession()
    ->elementNotExists('css', '.alert-error');

// Nombre d'éléments
$this->assertSession()
    ->elementsCount('css', '.product-card', 10);

// Valeur de champ
$this->assertSession()
    ->fieldValueEquals('email', 'john@example.com');

// URL et statut
$this->assertSession()
    ->addressEquals('/dashboard');
$this->assertSession()
    ->statusCodeEquals(200);
```

### Tests JavaScript avec Selenium

```gherkin
# features/cart/ajax.feature

# language: fr
@javascript
Fonctionnalité: Panier AJAX

  Scénario: Ajout au panier sans rechargement
    Étant donné que je suis sur la page d'un produit
    Quand je clique sur "Ajouter au panier"
    Alors je devrais voir une notification "Produit ajouté"
    Et le compteur du panier devrait afficher "1"
    Mais la page ne devrait pas être rechargée
```

```php
<?php

/**
 * @Then le compteur du panier devrait afficher {string}
 */
public function leCompteurDuPanierDevraitAfficher(
    string $count
): void {
    $this->getSession()->wait(
        3000,
        "$('#cart-count').text() === '$count'"
    );
    
    $counter = $this->getSession()
        ->getPage()
        ->find('css', '#cart-count');
    
    if ($counter->getText() !== $count) {
        throw new \Exception(
            sprintf(
                'Expected cart count %s, got %s',
                $count,
                $counter->getText()
            )
        );
    }
}

/**
 * @Then la page ne devrait pas être rechargée
 */
public function laPageNeDevraitPasEtreRechargee(): void
{
    // Vérifier qu'un élément injecté en JS est toujours présent
    $this->assertSession()
        ->elementExists('css', '.ajax-loaded-element');
}
```

### Captures d'écran pour le debugging

```php
<?php

/**
 * @AfterStep
 */
public function takeScreenshotAfterFailedStep($event): void
{
    if (!$event->getTestResult()->isPassed()) {
        $driver = $this->getSession()->getDriver();
        
        if ($driver instanceof Selenium2Driver) {
            $screenshot = $driver->getScreenshot();
            $filename = sprintf(
                'failure_%s_%s.png',
                time(),
                uniqid()
            );
            
            file_put_contents(
                '/tmp/behat/' . $filename,
                $screenshot
            );
            
            echo "Screenshot saved: $filename\n";
        }
    }
}
```

---

## 2.6 Fonctionnalités avancées

### Hooks : contrôler le cycle de vie

Les hooks permettent d'exécuter du code à des moments précis du
cycle de vie des tests.

```php
<?php
// tests/Behat/DatabaseContext.php

namespace App\Tests\Behat;

use Behat\Behat\Context\Context;
use Behat\Behat\Hook\Scope\BeforeScenarioScope;
use Behat\Behat\Hook\Scope\AfterScenarioScope;
use Doctrine\ORM\EntityManagerInterface;
use Doctrine\ORM\Tools\SchemaTool;

class DatabaseContext implements Context
{
    private EntityManagerInterface $entityManager;

    public function __construct(EntityManagerInterface $entityManager)
    {
        $this->entityManager = $entityManager;
    }

    /**
     * @BeforeScenario
     */
    public function resetDatabase(BeforeScenarioScope $scope): void
    {
        // Créer un schéma vide
        $metadata = $this->entityManager
            ->getMetadataFactory()
            ->getAllMetadata();
        
        $tool = new SchemaTool($this->entityManager);
        $tool->dropDatabase();
        $tool->createSchema($metadata);
    }

    /**
     * @AfterScenario
     */
    public function clearEntityManager(AfterScenarioScope $scope): void
    {
        $this->entityManager->clear();
    }

    /**
     * @BeforeScenario @fixtures
     */
    public function loadFixtures(BeforeScenarioScope $scope): void
    {
        // Charger des fixtures pour les scénarios taggés @fixtures
        // ...
    }
}
```

### Transformations de paramètres

```php
<?php

/**
 * Transforme une date relative en DateTime
 * 
 * @Transform :date
 */
public function transformDate(string $date): \DateTime
{
    return new \DateTime($date);
}

/**
 * Usage dans un step
 * 
 * @When je crée un événement pour :date
 */
public function jeCreUnEvenementPour(\DateTime $date): void
{
    // $date est déjà un objet DateTime
    // ...
}
```

**Feature** :
```gherkin
Quand je crée un événement pour "tomorrow"
Quand je crée un événement pour "2025-12-31"
Quand je crée un événement pour "+1 week"
```

### Formatters personnalisés

```php
<?php
// tests/Behat/Formatter/CustomFormatter.php

namespace App\Tests\Behat\Formatter;

use Behat\Testwork\Output\Formatter;
use Behat\Testwork\Output\Printer\OutputPrinter;

class CustomFormatter implements Formatter
{
    private OutputPrinter $printer;

    public function __construct(OutputPrinter $printer)
    {
        $this->printer = $printer;
    }

    public function getName(): string
    {
        return 'custom';
    }

    // Implémentation des autres méthodes...
}
```

### Tests d'API REST avec Behat

```gherkin
# features/api/products.feature

# language: fr
@api
Fonctionnalité: API Produits

  Scénario: Récupérer la liste des produits
    Quand j'envoie une requête GET à "/api/products"
    Alors le code de réponse devrait être 200
    Et la réponse devrait être du JSON
    Et la réponse devrait contenir 10 produits

  Scénario: Créer un produit
    Quand j'envoie une requête POST à "/api/products" avec:
      | nom         | iPhone 15 |
      | prix        | 999.00    |
      | description | Nouveau   |
    Alors le code de réponse devrait être 201
    Et la réponse devrait contenir "id"
    Et le produit devrait exister en base
```

```php
<?php
// tests/Behat/ApiContext.php

/**
 * @Then la réponse devrait être du JSON
 */
public function laReponseDev raitEtreDuJson(): void
{
    $contentType = $this->response
        ->headers
        ->get('Content-Type');
    
    if (!str_contains($contentType, 'application/json')) {
        throw new \Exception(
            "Response is not JSON: $contentType"
        );
    }
}

/**
 * @Then la réponse devrait contenir {int} produit(s)
 */
public function laReponseDevraitContenirProduits(int $count): void
{
    $data = json_decode(
        $this->response->getContent(),
        true
    );
    
    if (count($data) !== $count) {
        throw new \Exception(
            sprintf(
                'Expected %d products, got %d',
                $count,
                count($data)
            )
        );
    }
}

/**
 * @Then le produit devrait exister en base
 */
public function leProduitDevraitExisterEnBase(): void
{
    $data = json_decode(
        $this->response->getContent(),
        true
    );
    
    $product = $this->entityManager
        ->getRepository(Product::class)
        ->find($data['id']);
    
    if (!$product) {
        throw new \Exception('Product not found in database');
    }
}
```

---

## 2.7 Intégration continue et rapports

### Exécution dans Docker

**Dockerfile pour Behat** :

```docker
# docker/behat/Dockerfile
FROM php:8.2-cli

# Installation des extensions PHP nécessaires
RUN apt-get update && apt-get install -y \
    git \
    unzip \
    libpq-dev \
    && docker-php-ext-install pdo pdo_pgsql

# Installation de Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

WORKDIR /app

# Installation de Chrome pour Selenium (optionnel)
RUN apt-get install -y wget gnupg \
    && wget -q -O - \
       https://dl-ssl.google.com/linux/linux_signing_key.pub \
       | apt-key add - \
    && echo "deb http://dl.google.com/linux/chrome/deb/ \
       stable main" \
       >> /etc/apt/sources.list.d/google.list \
    && apt-get update \
    && apt-get install -y google-chrome-stable

CMD ["vendor/bin/behat"]
```

**docker-compose.yml** :

```yaml
# docker-compose.test.yml
version: '3.8'

services:
  behat:
    build:
      context: .
      dockerfile: docker/behat/Dockerfile
    volumes:
      - .:/app
    depends_on:
      - db
      - selenium
    environment:
      DATABASE_URL: postgresql://user:pass@db:5432/test_db
      APP_ENV: test

  selenium:
    image: selenium/standalone-chrome:latest
    ports:
      - "4444:4444"
    shm_size: 2gb

  db:
    image: postgres:15
    environment:
      POSTGRES_DB: test_db
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
```

### GitHub Actions

```yaml
# .github/workflows/behat.yml
name: Behat Tests

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  behat:
    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_DB: test_db
          POSTGRES_USER: user
          POSTGRES_PASSWORD: pass
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

      selenium:
        image: selenium/standalone-chrome:latest
        options: --shm-size=2g

    steps:
      - uses: actions/checkout@v3

      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.2'
          extensions: pdo, pdo_pgsql
          coverage: none

      - name: Install dependencies
        run: composer install --prefer-dist --no-progress

      - name: Run database migrations
        run: php bin/console doctrine:migrations:migrate --no-interaction
        env:
          DATABASE_URL: postgresql://user:pass@localhost:5432/test_db

      - name: Run Behat tests
        run: vendor/bin/behat --format=progress --format=junit --out=test-results
        env:
          DATABASE_URL: postgresql://user:pass@localhost:5432/test_db

      - name: Upload test results
        if: always()
        uses: actions/upload-artifact@v3
        with:
          name: behat-results
          path: test-results/
```

### Génération de rapports HTML

```bash
# Installation d'un formatter HTML
composer require --dev emuse/behat-html-formatter
```

```yaml
# behat.yml
default:
  formatters:
    html:
      output_path: reports/behat

  extensions:
    emuse\BehatHTMLFormatter\BehatHTMLFormatterExtension:
      name: html
      renderer: Twig
      file_name: index
      print_args: true
      print_outp: true
      loop_break: true
```

```bash
# Exécution avec génération de rapport
vendor/bin/behat --format=html
```

### Documentation vivante

```yaml
# behat.yml pour documentation
documentation:
  formatters:
    pretty: ~
    html:
      output_path: docs/features
```

**Script de génération** :

```bash
#!/bin/bash
# scripts/generate-docs.sh

# Générer la documentation à partir des features
vendor/bin/behat --dry-run \
  --format=html \
  --out=docs/features \
  --profile=documentation

# Générer un index
echo "# Documentation des fonctionnalités" > docs/index.md
echo "" >> docs/index.md

find features -name "*.feature" | while read feature; do
  echo "- [$feature]($feature)" >> docs/index.md
done
```

---

## Conclusion

Vous venez de découvrir comment le BDD et Behat transforment la manière
de tester et de documenter vos applications. Le BDD n'est pas qu'un outil
technique : c'est une philosophie qui place la **communication** et la
**valeur métier** au cœur du développement.

### Ce que vous avez appris

- Les **principes du BDD** et sa différence avec le TDD
- Le **langage Gherkin** pour écrire des scénarios compréhensibles par tous
- L'installation et la configuration de **Behat** avec Symfony
- La création de **contextes** et l'implémentation de steps
- L'utilisation de **Mink** pour tester des interfaces web
- Les **fonctionnalités avancées** (hooks, transformations, tests d'API)
- L'**intégration dans la CI/CD** et la génération de rapports

<!--
### Pour aller plus loin
-->

#### Lectures recommandées

- **"BDD in Action"** de John Ferguson Smart
- Documentation officielle Behat : https://docs.behat.org
- **"The Cucumber Book"** (Gherkin est inspiré de Cucumber)

#### Pratiques à explorer

- **SpecFlow** pour .NET (équivalent de Behat)
- **Cucumber** pour Ruby/JavaScript
- **Feature mapping** pour organiser vos features
- **Example mapping** pour affiner vos scénarios

#### Évolutions possibles

- Tests de **performance** avec Behat
- Tests de **sécurité** automatisés
- **Contract testing** avec Pact
- **Visual regression testing**

> **L'objectif ultime** du BDD est de créer une **documentation vivante**
> de votre application : vos tests racontent l'histoire de ce que fait
> votre application, dans un langage que tout le monde comprend.

---

## Questions techniques pour l'examen CDA

### Question 1 : Différence BDD vs TDD

**Question** : Quelle est la principale différence entre le BDD et le TDD ?

**Réponse suggérée** :  
Le TDD (Test-Driven Development) se concentre sur **comment** le code
fonctionne techniquement, en écrivant des tests unitaires avant le code.
Le BDD (Behavior-Driven Development) se concentre sur **pourquoi**
l'application existe et **ce qu'elle fait**, en décrivant les
comportements attendus dans un langage compréhensible par tous les
acteurs du projet (métier et technique). Le BDD inclut les tests
fonctionnels et d'acceptation, tandis que le TDD se limite généralement
aux tests unitaires.

### Question 2 : Structure Gherkin

**Question** : Expliquez la structure Given-When-Then et son importance.

**Réponse suggérée** :  
Given-When-Then structure chaque scénario de test :
- **Given** (Étant donné) : définit le contexte initial et les préconditions
- **When** (Quand) : décrit l'action ou l'événement qui se produit
- **Then** (Alors) : vérifie le résultat attendu

Cette structure force à penser en termes de **cause → action → effet**,
ce qui améliore la clarté des tests et assure qu'on teste des
comportements métier concrets plutôt que des détails d'implémentation.

### Question 3 : Contexte vs Background

**Question** : Quelle est la différence entre un Contexte (Background)
et un step Given ?

**Réponse suggérée** :  
Le **Background** (Contexte) est exécuté **avant chaque scénario**
d'une feature. Il évite de répéter les mêmes steps Given dans tous les
scénarios. Un **step Given** s'applique à un scénario spécifique.
Utilisez le Background pour les préconditions communes à tous les
scénarios d'une fonctionnalité.

### Question 4 : Scenario Outline

**Question** : À quoi sert un Scenario Outline et quand l'utiliser ?

**Réponse suggérée** :  
Un **Scenario Outline** permet de tester plusieurs variations du même
scénario avec différents jeux de données, en utilisant des **Exemples**
sous forme de table. On l'utilise quand on a le même comportement à
tester mais avec plusieurs valeurs différentes (par exemple, tester la
validation d'un formulaire avec différents types d'erreurs). Cela évite
de dupliquer le scénario et rend les tests plus maintenables.

### Question 5 : Tags Behat

**Question** : Comment organisez-vous vos tests avec les tags Behat ?

**Réponse suggérée** :  
Les **tags** permettent de catégoriser et filtrer les tests :
- `@javascript` : tests nécessitant JavaScript
- `@api` : tests d'API
- `@critical` : tests critiques à exécuter en priorité
- `@slow` : tests lents à exclure en développement

On peut exécuter des tests sélectifs avec `--tags=critical` ou exclure
des tests avec `--tags='~slow'`. Cela optimise le temps d'exécution et
permet d'adapter la suite de tests au contexte (dev, CI, production).

### Question 6 : FeatureContext

**Question** : Qu'est-ce qu'un FeatureContext et quel est son rôle ?

**Réponse suggérée** :  
Le **FeatureContext** est une classe PHP qui **traduit** les phrases
Gherkin en actions concrètes. Il contient les méthodes annotées avec
`@Given`, `@When`, `@Then` qui correspondent aux steps des scénarios.
C'est le pont entre le langage métier (Gherkin) et le code technique
(PHP). On peut avoir plusieurs contextes pour organiser les tests
(ApiContext, DatabaseContext, etc.).

### Question 7 : Mink sessions

**Question** : Quelle est la différence entre les sessions Symfony et
Selenium2 dans Mink ?

**Réponse suggérée** :  
La session **Symfony** utilise le kernel Symfony directement, sans
navigateur réel. Elle est **rapide** mais ne supporte pas JavaScript.
La session **Selenium2** utilise un vrai navigateur (Chrome, Firefox)
piloté par Selenium, ce qui permet de tester le **JavaScript** mais
est plus lent. On utilise Symfony pour les tests fonctionnels simples
et Selenium2 (avec le tag `@javascript`) pour les tests nécessitant
des interactions AJAX ou du rendu JavaScript.

### Question 8 : Hooks Behat

**Question** : Qu'est-ce qu'un hook et donnez des exemples d'usage.

**Réponse suggérée** :  
Un **hook** est une méthode qui s'exécute automatiquement à un moment
précis du cycle de vie des tests :
- `@BeforeScenario` : avant chaque scénario (ex: réinitialiser la BDD)
- `@AfterScenario` : après chaque scénario (ex: nettoyer les données)
- `@BeforeStep` / `@AfterStep` : avant/après chaque step
- `@BeforeSuite` / `@AfterSuite` : avant/après toute la suite

Exemple d'usage : réinitialiser la base de données avant chaque scénario
pour garantir l'isolation des tests.

### Question 9 : Table Node

**Question** : Comment utiliser un TableNode dans Behat ?

**Réponse suggérée** :  
Un **TableNode** permet de passer des données tabulaires depuis Gherkin
vers PHP. Dans le contexte, on utilise `$table->getHash()` pour obtenir
un tableau associatif. Exemple :

```php
public function jeCreeLesUtilisateurs(TableNode $table): void
{
    foreach ($table->getHash() as $row) {
        $user = new User();
        $user->setEmail($row['email']);
        // ...
    }
}
```

C'est utile pour créer plusieurs entités en une seule step ou tester
plusieurs cas avec des données structurées.

### Question 10 : Tests d'API avec Behat

**Question** : Comment testez-vous une API REST avec Behat ?

**Réponse suggérée** :  
On crée un **ApiContext** qui envoie des requêtes HTTP et vérifie les
réponses. On utilise le kernel Symfony ou Guzzle pour faire les appels.
Les steps typiques sont :
- `j'envoie une requête GET/POST à "/api/products"`
- `le code de réponse devrait être 200`
- `la réponse devrait être du JSON`
- `la réponse devrait contenir "id"`

On peut également vérifier que les données sont bien en base après
l'appel API, combinant ainsi test d'API et test d'intégration.

### Question 11 : Transformations

**Question** : À quoi servent les transformations dans Behat ?

**Réponse suggérée** :  
Les **transformations** (annotées avec `@Transform`) permettent de
convertir automatiquement les paramètres des steps avant qu'ils ne
soient passés aux méthodes. Par exemple, transformer une chaîne de
date en objet `DateTime`, ou un nom d'utilisateur en entité `User`.
Cela évite de répéter la logique de conversion dans chaque step et
rend le code plus propre et maintenable.

### Question 12 : Intégration CI/CD

**Question** : Comment intégrez-vous Behat dans un pipeline CI/CD ?

**Réponse suggérée** :  
Dans le pipeline CI/CD (GitHub Actions, GitLab CI...), on :
1. **Configure** l'environnement (PHP, dépendances, services)
2. **Initialise** la base de données de test
3. **Lance** Behat avec formatters appropriés (progress, junit)
4. **Collecte** les rapports et artéfacts
5. **Fail** le build si des tests échouent

On peut utiliser Docker pour garantir un environnement reproductible et
Selenium dans un conteneur pour les tests JavaScript.

### Question 13 : Feature vivante

**Question** : Qu'est-ce qu'une "documentation vivante" avec Behat ?

**Réponse suggérée** :  
Une **documentation vivante** signifie que les fichiers `.feature`
servent à la fois de :
- **Spécifications** : définition des besoins métier
- **Tests automatisés** : vérification que l'application fonctionne
- **Documentation** : description à jour de ce que fait l'application

Contrairement à une documentation classique qui devient obsolète, les
features Behat sont **exécutées régulièrement**, donc si elles passent,
c'est que la documentation est à jour. On peut générer des rapports
HTML pour partager cette documentation.

### Question 14 : Isolation des tests

**Question** : Comment garantir l'isolation entre les scénarios Behat ?

**Réponse suggérée** :  
L'isolation garantit qu'un scénario n'impacte pas les autres. On utilise :
- `@BeforeScenario` pour **réinitialiser** la base de données
- **Transactions** (begin/rollback) pour annuler les changements
- **Base de données dédiée** pour les tests
- `EntityManager::clear()` pour vider le cache Doctrine
- Éviter les **données partagées** entre scénarios

Chaque scénario doit pouvoir s'exécuter **indépendamment** et dans
**n'importe quel ordre**.

### Question 15 : Performances Behat

**Question** : Comment optimiser les performances des tests Behat ?

**Réponse suggérée** :  
Plusieurs stratégies :
- Utiliser la **session Symfony** plutôt que Selenium quand possible
- **Paralléliser** les tests (avec ParaTest ou CI matrix)
- **Taguer** les tests lents et les exécuter séparément
- Utiliser des **transactions** au lieu de recréer le schéma
- **Limiter** les tests E2E au strict nécessaire
- **Mutualiser** les contextes entre features
- Utiliser du **caching** (Composer, Docker layers)

Le but est d'avoir des tests rapides qui s'exécutent fréquemment sans
ralentir le développement.