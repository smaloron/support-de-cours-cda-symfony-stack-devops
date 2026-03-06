# Tests End-to-End (E2E)

## Objectifs pédagogiques

À l'issue de ce module, vous serez capable de :

- Comprendre le rôle et l'importance des tests E2E dans le cycle de développement
- Différencier les tests unitaires, d'intégration et E2E
- Installer et configurer Cypress dans un projet Symfony + React
- Écrire des tests E2E complets et maintenables
- Implémenter des scénarios avancés (mocks, authentification, formulaires)
- Organiser vos tests selon les bonnes pratiques
- Intégrer les tests E2E dans votre pipeline CI/CD
- Comparer Cypress et Playwright pour faire un choix éclairé

## Introduction : Pourquoi les tests E2E sont essentiels

Imaginez que vous êtes chef cuisinier dans un restaurant. Vous avez testé chaque ingrédient individuellement (tests unitaires), vous avez vérifié que vos sauces se marient bien avec vos plats (tests d'intégration), mais avez-vous déjà servi le plat complet à un client et observé son expérience du début à la fin ? C'est exactement ce que font les tests E2E.

Les tests End-to-End simulent le parcours réel d'un utilisateur dans votre application. Ils vérifient que toute la chaîne fonctionne : du clic sur un bouton dans le navigateur jusqu'à l'enregistrement en base de données, en passant par les appels API. C'est votre filet de sécurité pour détecter les problèmes que seul un utilisateur réel pourrait rencontrer.

Dans le contexte d'une application Symfony + React, les tests E2E sont particulièrement précieux car ils valident l'intégration complète entre votre frontend et votre backend, chose que ni les tests unitaires ni les tests d'intégration ne peuvent garantir seuls.

## Notions abordées et correspondance REAC

Ce module couvre les compétences suivantes du référentiel CDA :

- **Développer des composants d'accès aux données** : Validation que les données sont correctement récupérées et affichées
- **Développer la partie front-end d'une application web** : Tests des interactions utilisateur et du rendu
- **Développer la partie back-end d'une application web** : Validation des endpoints API
- **Élaborer et mettre en œuvre des composants** : Tests d'intégration des composants dans leur environnement réel
- **Contribuer à la gestion d'un projet informatique** : Mise en place de tests automatisés dans la CI/CD

## 1.1 Introduction aux tests E2E

### Qu'est-ce qu'un test End-to-End ?

Prenons un exemple concret : vous gérez une boutique en ligne. Un test E2E pourrait simuler ce scénario :

1. L'utilisateur arrive sur la page d'accueil
2. Il recherche un produit
3. Il l'ajoute au panier
4. Il procède au paiement
5. Il reçoit une confirmation

Chaque étape implique plusieurs composants : interface React, API Symfony, base de données, peut-être un service de paiement externe. Un test E2E vérifie que tout ce parcours fonctionne de bout en bout.

### Différence entre les types de tests

```mermaid
graph TB
    A[Application complète] --> B[Tests E2E]
    A --> C[Tests d'intégration]
    A --> D[Tests unitaires]
    
    B --> B1[Simulent un utilisateur réel]
    B --> B2[Testent tout le système]
    B --> B3[Lents mais exhaustifs]
    
    C --> C1[Testent plusieurs composants]
    C --> C2[Vérifient les interactions]
    C --> C3[Plus rapides que E2E]
    
    D --> D1[Testent une fonction isolée]
    D --> D2[Très rapides]
    D --> D3[Nombreux et précis]
```

**Tests unitaires** : Vous testez une fonction `calculateTotalPrice()` avec différentes entrées.

```php
// Test unitaire PHP
public function testCalculateTotalPrice(): void
{
    $calculator = new PriceCalculator();
    $total = $calculator->calculateTotalPrice(100, 0.2); // prix, taxe
    
    $this->assertEquals(120, $total);
}
```

**Tests d'intégration** : Vous vérifiez que votre contrôleur Symfony communique correctement avec votre repository.

```php
// Test d'intégration Symfony
public function testCreateOrder(): void
{
    $client = static::createClient();
    $client->request('POST', '/api/orders', [], [], 
        ['CONTENT_TYPE' => 'application/json'],
        json_encode(['productId' => 1, 'quantity' => 2])
    );
    
    $this->assertResponseIsSuccessful();
    $this->assertJsonContains(['status' => 'created']);
}
```

**Tests E2E** : Vous simulez un utilisateur qui parcourt votre site, clique sur des boutons, remplit des formulaires, et vous vérifiez que tout fonctionne dans le navigateur.

```javascript
// Test E2E Cypress
it('should complete a purchase', () => {
  cy.visit('/');
  cy.get('[data-testid="search-input"]').type('laptop');
  cy.get('[data-testid="product-1"]').click();
  cy.get('[data-testid="add-to-cart"]').click();
  cy.get('[data-testid="checkout"]').click();
  cy.get('[data-testid="order-confirmation"]')
    .should('contain', 'Thank you');
});
```

### Cas d'usage et fonctionnalités critiques à tester

Vous ne pouvez pas tout tester avec des tests E2E car ils sont lents et coûteux. Concentrez-vous sur les **parcours critiques** :

**Parcours d'authentification**
- Inscription d'un nouvel utilisateur
- Connexion et déconnexion
- Récupération de mot de passe

**Parcours métier principaux**
- Processus de commande complet
- Création de contenu (article, produit)
- Workflow d'approbation

**Fonctionnalités complexes**
- Formulaires multi-étapes
- Interactions en temps réel (chat, notifications)
- Upload de fichiers avec preview

**Scénarios d'erreur**
- Validation de formulaire
- Gestion des erreurs réseau
- Timeouts et retry

> **Conseil** : Une bonne règle est de tester tout ce qui, s'il cassait, empêcherait vos utilisateurs d'accomplir leur objectif principal sur votre application.

### Panorama des outils

#### Cypress

**Avantages** :
- Syntaxe simple et intuitive
- Excellente expérience développeur
- Débogage facile avec time-travel
- Écosystème riche
- Documentation excellente

**Limites** :
- Exécution uniquement dans Chromium (par défaut)
- Pas de support natif multi-onglets
- Difficultés avec les iframes complexes

```javascript
// Exemple Cypress : syntaxe claire et chainable
cy.get('#email')
  .type('user@example.com')
  .should('have.value', 'user@example.com');
```

#### Playwright

**Avantages** :
- Support multi-navigateurs natif (Chrome, Firefox, Safari)
- Meilleure gestion du parallélisme
- APIs modernes (async/await)
- Support mobile (iOS, Android)

**Limites** :
- Écosystème moins mature que Cypress
- Courbe d'apprentissage légèrement plus raide

```javascript
// Exemple Playwright : async/await moderne
await page.locator('#email').fill('user@example.com');
await expect(page.locator('#email'))
  .toHaveValue('user@example.com');
```

#### Selenium

Le vétéran des tests E2E, toujours utilisé mais progressivement remplacé par Cypress et Playwright.

**Quand utiliser Selenium** :
- Vous avez besoin d'un support très large de navigateurs anciens
- Vous avez une infrastructure Selenium Grid existante
- Vous utilisez des langages autres que JavaScript

**Tableau comparatif**

| Critère | Cypress | Playwright | Selenium |
|---------|---------|------------|----------|
| Facilité d'apprentissage | ★★★★★ | ★★★★☆ | ★★★☆☆ |
| Performance | ★★★★☆ | ★★★★★ | ★★★☆☆ |
| Débogage | ★★★★★ | ★★★★☆ | ★★☆☆☆ |
| Multi-navigateurs | ★★★☆☆ | ★★★★★ | ★★★★★ |
| Communauté | ★★★★★ | ★★★★☆ | ★★★★★ |

> **Notre recommandation** : Pour un projet Symfony + React moderne, commencez avec Cypress pour sa simplicité. Considérez Playwright si vous avez absolument besoin de tester sur Safari ou si la vitesse d'exécution parallèle est critique.

## 1.2 Installation et configuration de Cypress

### Prérequis

Avant d'installer Cypress, assurez-vous d'avoir :

- Node.js >= 18.x
- npm ou yarn
- Un projet Symfony fonctionnel
- Une application React qui communique avec Symfony

### Installation

```bash
# Dans le répertoire de votre projet frontend
npm install --save-dev cypress

# Ou avec yarn
yarn add --dev cypress
```

> **Note** : Cypress fait environ 400 Mo. Le premier téléchargement peut prendre quelques minutes.

### Première ouverture

```bash
npx cypress open
```

Cette commande :
1. Initialise la structure de Cypress
2. Crée les dossiers nécessaires
3. Ouvre l'interface graphique de Cypress

Vous verrez cette structure créée automatiquement :

```
cypress/
├── e2e/                    # Vos tests E2E
│   └── spec.cy.js         # Exemple de test
├── fixtures/              # Données de test (JSON, images)
│   └── example.json
├── support/               # Commandes personnalisées et configuration
│   ├── commands.js        # Commandes réutilisables
│   └── e2e.js            # Configuration globale
└── videos/                # Vidéos des tests (générées automatiquement)
```

### Configuration de base (cypress.config.js)

Créons une configuration adaptée à notre stack Symfony + React :

```javascript
const { defineConfig } = require('cypress');

module.exports = defineConfig({
  e2e: {
    // URL de base de votre application
    baseUrl: 'http://localhost:3000',
    
    // Configuration de l'API backend Symfony
    env: {
      apiUrl: 'http://localhost:8000',
      // Variables d'environnement personnalisées
      testUser: {
        email: 'test@example.com',
        password: 'Test123!'
      }
    },
    
    // Timeout par défaut pour les commandes (4 secondes)
    defaultCommandTimeout: 4000,
    
    // Timeout pour le chargement des pages
    pageLoadTimeout: 60000,
    
    // Viewport par défaut (taille de la fenêtre)
    viewportWidth: 1280,
    viewportHeight: 720,
    
    // Configuration vidéo (enregistrement automatique des tests)
    video: true,
    videoCompression: 32,
    
    // Screenshots en cas d'échec
    screenshotOnRunFailure: true,
    
    // Nettoyage du stockage entre les tests
    experimentalSessionAndOrigin: true,
    
    setupNodeEvents(on, config) {
      // Ici on pourra ajouter des plugins
      return config;
    },
  },
});
```

> **Explication du contexte** :
> - `baseUrl` pointe vers votre application React en développement
> - `apiUrl` dans `env` permet d'accéder à votre API Symfony
> - Les timeouts sont augmentés pour gérer les appels API
> - La vidéo est activée pour déboguer les échecs en CI/CD

### Configuration pour Symfony + React

#### Côté React : Configuration des attributs de test

Pour faciliter la sélection des éléments dans vos tests, ajoutez des attributs `data-testid` :

```jsx
// Dans votre composant React
function LoginForm() {
  return (
    <form data-testid="login-form">
      <input
        type="email"
        name="email"
        data-testid="login-email"
        placeholder="Email"
      />
      <input
        type="password"
        name="password"
        data-testid="login-password"
        placeholder="Mot de passe"
      />
      <button 
        type="submit" 
        data-testid="login-submit"
      >
        Se connecter
      </button>
    </form>
  );
}
```

> **Pourquoi `data-testid` ?** : Contrairement aux classes CSS ou aux IDs, les `data-testid` sont dédiés aux tests. Si vous changez le style, vos tests ne cassent pas.

#### Côté Symfony : Configuration de l'environnement de test

Créez un environnement de test dédié dans Symfony :

```yaml
# config/packages/test/framework.yaml
framework:
    test: true
    session:
        storage_factory_id: session.storage.factory.mock_file
```

```yaml
# .env.test
APP_ENV=test
DATABASE_URL="postgresql://user:pass@127.0.0.1:5432/myapp_test"
```

#### Script npm pour lancer les tests

Ajoutez ces scripts à votre `package.json` :

```json
{
  "scripts": {
    "cypress:open": "cypress open",
    "cypress:run": "cypress run",
    "test:e2e": "start-server-and-test 
                 'npm run dev' 
                 http://localhost:3000 
                 'npm run cypress:run'"
  },
  "devDependencies": {
    "cypress": "^13.0.0",
    "start-server-and-test": "^2.0.0"
  }
}
```

> **Contexte** : `start-server-and-test` démarre votre serveur de dev, attend qu'il soit prêt, puis lance les tests. Pratique pour la CI/CD !

### Configuration avancée : multi-environnements

Vous pouvez avoir différentes configurations selon l'environnement :

```javascript
// cypress.config.js
const { defineConfig } = require('cypress');

module.exports = defineConfig({
  e2e: {
    baseUrl: process.env.CYPRESS_BASE_URL || 'http://localhost:3000',
    env: {
      apiUrl: process.env.CYPRESS_API_URL || 'http://localhost:8000',
      environment: process.env.NODE_ENV || 'development',
    },
    setupNodeEvents(on, config) {
      // Charger différentes configurations selon l'environnement
      if (config.env.environment === 'staging') {
        config.baseUrl = 'https://staging.myapp.com';
        config.env.apiUrl = 'https://api.staging.myapp.com';
      }
      return config;
    },
  },
});
```

Puis lancez avec :

```bash
CYPRESS_BASE_URL=https://staging.myapp.com npm run cypress:run
```

## 1.3 Écriture de tests Cypress

### Syntaxe de base et API Cypress

Créons votre premier test réel. Supposons que vous ayez une page de liste de produits.

```javascript
// cypress/e2e/products.cy.js

describe('Product List Page', () => {
  // Cette fonction s'exécute avant chaque test
  beforeEach(() => {
    // Visite la page des produits
    cy.visit('/products');
  });

  it('should display the product list', () => {
    // Vérifie que le titre est présent
    cy.get('h1').should('contain', 'Nos Produits');
    
    // Vérifie qu'au moins un produit est affiché
    cy.get('[data-testid="product-card"]')
      .should('have.length.greaterThan', 0);
  });

  it('should filter products by category', () => {
    // Clique sur le filtre "Électronique"
    cy.get('[data-testid="filter-electronics"]').click();
    
    // Vérifie que seuls les produits électroniques sont affichés
    cy.get('[data-testid="product-card"]').each(($product) => {
      cy.wrap($product)
        .find('[data-testid="product-category"]')
        .should('contain', 'Électronique');
    });
  });

  it('should search for a product', () => {
    // Tape dans la barre de recherche
    cy.get('[data-testid="search-input"]')
      .type('laptop');
    
    // Appuie sur Entrée
    cy.get('[data-testid="search-input"]')
      .type('{enter}');
    
    // Vérifie que les résultats contiennent "laptop"
    cy.get('[data-testid="product-card"]')
      .first()
      .should('contain', 'laptop');
  });
});
```

> **Contexte** :
> - `describe()` regroupe des tests liés
> - `beforeEach()` prépare l'état avant chaque test (ici, visite la page)
> - `it()` définit un test individuel
> - Les commandes Cypress sont chainables et asynchrones

### Sélecteurs et commandes principales

#### Sélecteurs

Cypress offre plusieurs façons de sélectionner des éléments :

```javascript
// Par data-testid (RECOMMANDÉ)
cy.get('[data-testid="submit-button"]');

// Par sélecteur CSS
cy.get('.btn-primary');
cy.get('#user-profile');

// Par texte visible
cy.contains('Se connecter');
cy.contains('button', 'Valider');

// Par attribut
cy.get('[type="email"]');
cy.get('[aria-label="Fermer"]');

// Combinaisons
cy.get('form').within(() => {
  cy.get('[data-testid="email"]').type('test@example.com');
  cy.get('[data-testid="password"]').type('password');
});
```

> **Meilleure pratique** : Privilégiez `data-testid` pour éviter que vos tests cassent quand vous changez le CSS.

#### Commandes principales

```javascript
// Navigation
cy.visit('/products');
cy.go('back');
cy.reload();

// Interactions
cy.get('[data-testid="input"]').type('Hello');
cy.get('[data-testid="input"]').clear();
cy.get('[data-testid="checkbox"]').check();
cy.get('[data-testid="checkbox"]').uncheck();
cy.get('[data-testid="select"]').select('Option 1');
cy.get('[data-testid="button"]').click();
cy.get('[data-testid="link"]').click({ force: true }); // Ignore visibility

// Attentes
cy.wait(1000); // Attendre 1 seconde (à éviter si possible)
cy.get('[data-testid="loading"]').should('not.exist');

// Alias (pour réutiliser)
cy.get('[data-testid="user-name"]').as('userName');
cy.get('@userName').should('contain', 'John');

// Fenêtres et alertes
cy.window().then((win) => {
  expect(win.localStorage.getItem('token')).to.exist;
});

cy.on('window:alert', (text) => {
  expect(text).to.contains('Success');
});
```

### Assertions et vérifications

Cypress utilise Chai pour les assertions. Voici les plus courantes :

```javascript
// Existence et visibilité
cy.get('[data-testid="modal"]').should('exist');
cy.get('[data-testid="modal"]').should('not.exist');
cy.get('[data-testid="modal"]').should('be.visible');
cy.get('[data-testid="modal"]').should('be.hidden');

// Contenu textuel
cy.get('h1').should('contain', 'Welcome');
cy.get('h1').should('have.text', 'Welcome back, John');

// Attributs
cy.get('[data-testid="link"]')
  .should('have.attr', 'href', '/products');
cy.get('[data-testid="input"]')
  .should('have.value', 'test@example.com');

// Classes CSS
cy.get('[data-testid="button"]')
  .should('have.class', 'btn-primary');
cy.get('[data-testid="button"]')
  .should('not.have.class', 'disabled');

// Nombre d'éléments
cy.get('[data-testid="product-card"]')
  .should('have.length', 10);
cy.get('[data-testid="product-card"]')
  .should('have.length.greaterThan', 5);

// Assertions multiples
cy.get('[data-testid="profile"]').should(($profile) => {
  expect($profile).to.be.visible;
  expect($profile).to.contain('John Doe');
  expect($profile.text()).to.match(/Member since \d{4}/);
});

// Assertions sur des propriétés
cy.get('[data-testid="checkbox"]')
  .should('be.checked');
cy.get('[data-testid="input"]')
  .should('be.disabled');
cy.get('[data-testid="input"]')
  .should('have.focus');
```

### Gestion des fixtures et données de test

Les fixtures sont des fichiers de données statiques utilisés dans vos tests.

```json
// cypress/fixtures/users.json
{
  "validUser": {
    "email": "john.doe@example.com",
    "password": "SecurePass123!",
    "firstName": "John",
    "lastName": "Doe"
  },
  "adminUser": {
    "email": "admin@example.com",
    "password": "AdminPass123!",
    "role": "ROLE_ADMIN"
  }
}
```

```json
// cypress/fixtures/products.json
[
  {
    "id": 1,
    "name": "Laptop Pro 15",
    "price": 1299.99,
    "category": "electronics"
  },
  {
    "id": 2,
    "name": "Wireless Mouse",
    "price": 29.99,
    "category": "accessories"
  }
]
```

Utilisation dans les tests :

```javascript
describe('User Registration', () => {
  it('should register a new user with valid data', () => {
    // Charge les données depuis la fixture
    cy.fixture('users').then((users) => {
      const user = users.validUser;
      
      cy.visit('/register');
      cy.get('[data-testid="first-name"]').type(user.firstName);
      cy.get('[data-testid="last-name"]').type(user.lastName);
      cy.get('[data-testid="email"]').type(user.email);
      cy.get('[data-testid="password"]').type(user.password);
      cy.get('[data-testid="submit"]').click();
      
      cy.url().should('include', '/dashboard');
      cy.contains(`Welcome, ${user.firstName}`).should('be.visible');
    });
  });
});
```

> **Astuce** : Les fixtures sont particulièrement utiles pour les tests avec beaucoup de données ou pour simuler des réponses API complexes.

### Tests sur l'interface rendue

#### Vérification du contenu

```javascript
it('should display product details correctly', () => {
  cy.visit('/products/1');
  
  // Vérification des éléments de base
  cy.get('[data-testid="product-name"]')
    .should('contain', 'Laptop Pro 15');
  
  cy.get('[data-testid="product-price"]')
    .should('contain', '1 299,99 €');
  
  // Vérification du formatage
  cy.get('[data-testid="product-price"]')
    .invoke('text')
    .should('match', /\d{1,3}(\s\d{3})*,\d{2}\s€/);
  
  // Vérification d'images
  cy.get('[data-testid="product-image"]')
    .should('be.visible')
    .and('have.attr', 'src')
    .and('include', 'laptop-pro-15');
});
```

#### Vérification des styles

```javascript
it('should apply correct styles to buttons', () => {
  cy.visit('/products');
  
  cy.get('[data-testid="add-to-cart"]')
    .should('have.css', 'background-color', 'rgb(37, 99, 235)') // blue-600
    .and('have.css', 'color', 'rgb(255, 255, 255)') // white
    .and('have.css', 'border-radius', '8px');
  
  // Test du hover (nécessite une interaction)
  cy.get('[data-testid="add-to-cart"]')
    .trigger('mouseover')
    .should('have.css', 'background-color', 'rgb(29, 78, 216)'); // blue-700
});
```

#### Tests de responsive

```javascript
describe('Responsive Layout', () => {
  const sizes = [
    { device: 'mobile', width: 375, height: 667 },
    { device: 'tablet', width: 768, height: 1024 },
    { device: 'desktop', width: 1920, height: 1080 }
  ];

  sizes.forEach(({ device, width, height }) => {
    it(`should display correctly on ${device}`, () => {
      cy.viewport(width, height);
      cy.visit('/products');
      
      if (device === 'mobile') {
        // Le menu burger doit être visible
        cy.get('[data-testid="mobile-menu-button"]')
          .should('be.visible');
        // Le menu desktop doit être caché
        cy.get('[data-testid="desktop-menu"]')
          .should('not.be.visible');
      } else {
        // Le menu desktop doit être visible
        cy.get('[data-testid="desktop-menu"]')
          .should('be.visible');
        // Le menu burger doit être caché
        cy.get('[data-testid="mobile-menu-button"]')
          .should('not.exist');
      }
    });
  });
});
```

#### Tests d'accessibilité de base

```javascript
it('should have proper accessibility attributes', () => {
  cy.visit('/products');
  
  // Vérification des attributs ARIA
  cy.get('[data-testid="search-input"]')
    .should('have.attr', 'aria-label', 'Rechercher un produit');
  
  cy.get('[data-testid="product-list"]')
    .should('have.attr', 'role', 'list');
  
  cy.get('[data-testid="product-card"]')
    .first()
    .should('have.attr', 'role', 'listitem');
  
  // Test de la navigation au clavier
  cy.get('[data-testid="search-input"]').focus();
  cy.focused().should('have.attr', 'data-testid', 'search-input');
  
  cy.focused().tab();
  cy.focused().should('have.attr', 'data-testid', 'search-button');
});
```

> **Note d'accessibilité** : Pour des tests d'accessibilité plus complets, utilisez le plugin `cypress-axe` qui intègre l'outil Axe pour détecter automatiquement les problèmes d'accessibilité.

## 1.4 Scénarios avancés

### Mocks et stubs d'API (cy.intercept)

Une des fonctionnalités les plus puissantes de Cypress est la capacité d'intercepter et de modifier les requêtes réseau. C'est essentiel pour :

- Tester les états d'erreur
- Accélérer les tests
- Tester sans dépendre du backend

#### Intercepter et stubber une réponse

```javascript
describe('Product API Mocking', () => {
  it('should display products from mocked API', () => {
    // Charge les données depuis une fixture
    cy.fixture('products.json').then((products) => {
      // Intercepte la requête API et renvoie les données mockées
      cy.intercept('GET', '/api/products', {
        statusCode: 200,
        body: products
      }).as('getProducts');
    });
    
    cy.visit('/products');
    
    // Attend que la requête soit terminée
    cy.wait('@getProducts');
    
    // Vérifie que les produits sont affichés
    cy.get('[data-testid="product-card"]')
      .should('have.length', 2);
  });
  
  it('should handle API errors gracefully', () => {
    // Simule une erreur serveur
    cy.intercept('GET', '/api/products', {
      statusCode: 500,
      body: {
        error: 'Internal Server Error'
      }
    }).as('getProductsError');
    
    cy.visit('/products');
    cy.wait('@getProductsError');
    
    // Vérifie qu'un message d'erreur est affiché
    cy.get('[data-testid="error-message"]')
      .should('be.visible')
      .and('contain', 'Une erreur est survenue');
  });
  
  it('should show loading state', () => {
    // Simule une réponse lente
    cy.intercept('GET', '/api/products', (req) => {
      req.reply({
        delay: 2000, // Délai de 2 secondes
        statusCode: 200,
        body: []
      });
    }).as('getProductsSlow');
    
    cy.visit('/products');
    
    // Le spinner de chargement doit être visible
    cy.get('[data-testid="loading-spinner"]')
      .should('be.visible');
    
    cy.wait('@getProductsSlow');
    
    // Le spinner doit disparaître
    cy.get('[data-testid="loading-spinner"]')
      .should('not.exist');
  });
});
```

#### Intercepter et modifier la requête

```javascript
it('should add authentication header to requests', () => {
  // Intercepte et modifie la requête
  cy.intercept('POST', '/api/orders', (req) => {
    // Vérifie que le header d'authentification est présent
    expect(req.headers).to.have.property('authorization');
    expect(req.headers.authorization)
      .to.match(/^Bearer .+/);
    
    // Modifie la requête si nécessaire
    req.body.timestamp = Date.now();
    
    // Laisse la requête passer
    req.continue();
  }).as('createOrder');
  
  cy.visit('/cart');
  cy.get('[data-testid="checkout"]').click();
  
  cy.wait('@createOrder');
});
```

#### Tester différents scénarios de réponse

```javascript
describe('Search functionality', () => {
  beforeEach(() => {
    cy.visit('/products');
  });

  it('should show results when products are found', () => {
    cy.fixture('products.json').then((products) => {
      cy.intercept('GET', '/api/products?search=*', {
        statusCode: 200,
        body: products
      }).as('searchProducts');
    });
    
    cy.get('[data-testid="search-input"]').type('laptop');
    cy.wait('@searchProducts');
    
    cy.get('[data-testid="product-card"]')
      .should('have.length.greaterThan', 0);
  });

  it('should show "no results" when no products match', () => {
    cy.intercept('GET', '/api/products?search=*', {
      statusCode: 200,
      body: []
    }).as('searchProductsEmpty');
    
    cy.get('[data-testid="search-input"]').type('xyz123');
    cy.wait('@searchProductsEmpty');
    
    cy.get('[data-testid="no-results"]')
      .should('be.visible')
      .and('contain', 'Aucun produit trouvé');
  });

  it('should handle timeout errors', () => {
    cy.intercept('GET', '/api/products?search=*', {
      forceNetworkError: true
    }).as('searchProductsTimeout');
    
    cy.get('[data-testid="search-input"]').type('laptop');
    cy.wait('@searchProductsTimeout');
    
    cy.get('[data-testid="error-message"]')
      .should('contain', 'Problème de connexion');
  });
});
```

> **Contexte** : `cy.intercept` est extrêmement puissant. Il permet de tester tous les cas de figure sans modifier votre code ou dépendre d'un backend spécifique. C'est particulièrement utile pour tester les états d'erreur qui sont difficiles à reproduire naturellement.

### Gestion de l'authentification dans les tests

L'authentification est souvent répétée dans de nombreux tests. Optimisons cela.

#### Approche basique (à éviter en production)

```javascript
it('should login and access dashboard', () => {
  cy.visit('/login');
  cy.get('[data-testid="email"]').type('test@example.com');
  cy.get('[data-testid="password"]').type('password');
  cy.get('[data-testid="submit"]').click();
  
  cy.url().should('include', '/dashboard');
});
```

**Problème** : Si vous avez 50 tests qui nécessitent une authentification, vous allez répéter cette séquence 50 fois, ce qui ralentit considérablement vos tests.

#### Commande personnalisée pour l'authentification

```javascript
// cypress/support/commands.js

/**
 * Commande personnalisée pour se connecter via l'UI
 * Utilisation: cy.login('user@example.com', 'password')
 */
Cypress.Commands.add('login', (email, password) => {
  cy.visit('/login');
  cy.get('[data-testid="email"]').type(email);
  cy.get('[data-testid="password"]').type(password);
  cy.get('[data-testid="submit"]').click();
  
  // Attend que la redirection soit terminée
  cy.url().should('not.include', '/login');
});

/**
 * Commande pour se connecter via l'API (plus rapide)
 * Utilisation: cy.loginApi('user@example.com', 'password')
 */
Cypress.Commands.add('loginApi', (email, password) => {
  cy.request({
    method: 'POST',
    url: `${Cypress.env('apiUrl')}/api/login`,
    body: {
      email,
      password
    }
  }).then((response) => {
    // Stocke le token dans le localStorage
    window.localStorage.setItem('authToken', response.body.token);
    window.localStorage.setItem('user', 
      JSON.stringify(response.body.user)
    );
  });
});
```

Utilisation dans les tests :

```javascript
describe('Dashboard Tests', () => {
  beforeEach(() => {
    // Login rapide via API avant chaque test
    cy.loginApi('test@example.com', 'password');
    cy.visit('/dashboard');
  });

  it('should display user information', () => {
    cy.get('[data-testid="user-name"]')
      .should('contain', 'Test User');
  });

  it('should allow user to update profile', () => {
    cy.get('[data-testid="edit-profile"]').click();
    // ... reste du test
  });
});
```

#### Authentification avec session (Cypress 12+)

```javascript
// cypress/support/commands.js

Cypress.Commands.add('loginSession', (email, password) => {
  cy.session([email, password], () => {
    cy.visit('/login');
    cy.get('[data-testid="email"]').type(email);
    cy.get('[data-testid="password"]').type(password);
    cy.get('[data-testid="submit"]').click();
    
    // Attend que le token soit stocké
    cy.window().its('localStorage.authToken').should('exist');
  }, {
    validate() {
      // Vérifie que la session est toujours valide
      cy.window().its('localStorage.authToken').should('exist');
    }
  });
});
```

Avec `cy.session`, Cypress met en cache la session entre les tests, ce qui accélère considérablement l'exécution.

```javascript
describe('Dashboard Tests with Session', () => {
  beforeEach(() => {
    cy.loginSession('test@example.com', 'password');
    cy.visit('/dashboard');
  });

  // Les tests suivants réutilisent la session
  // au lieu de se reconnecter à chaque fois
});
```

> **Meilleure pratique** : Utilisez `cy.session` pour l'authentification dans vos tests. C'est la méthode la plus rapide et la plus fiable.

### Tests de formulaires et validations

Les formulaires sont au cœur de nombreuses applications. Testons-les exhaustivement.

```javascript
describe('Contact Form Validation', () => {
  beforeEach(() => {
    cy.visit('/contact');
  });

  it('should show validation errors for empty fields', () => {
    // Soumet le formulaire sans remplir les champs
    cy.get('[data-testid="submit"]').click();
    
    // Vérifie les messages d'erreur
    cy.get('[data-testid="name-error"]')
      .should('be.visible')
      .and('contain', 'Le nom est obligatoire');
    
    cy.get('[data-testid="email-error"]')
      .should('be.visible')
      .and('contain', "L'email est obligatoire");
    
    cy.get('[data-testid="message-error"]')
      .should('be.visible')
      .and('contain', 'Le message est obligatoire');
  });

  it('should validate email format', () => {
    cy.get('[data-testid="name"]').type('John Doe');
    cy.get('[data-testid="email"]').type('invalid-email');
    cy.get('[data-testid="message"]').type('Hello');
    cy.get('[data-testid="submit"]').click();
    
    cy.get('[data-testid="email-error"]')
      .should('be.visible')
      .and('contain', 'Email invalide');
  });

  it('should validate message length', () => {
    cy.get('[data-testid="name"]').type('John Doe');
    cy.get('[data-testid="email"]').type('john@example.com');
    cy.get('[data-testid="message"]').type('Hi'); // Trop court
    cy.get('[data-testid="submit"]').click();
    
    cy.get('[data-testid="message-error"]')
      .should('be.visible')
      .and('contain', 'minimum 10 caractères');
  });

  it('should submit successfully with valid data', () => {
    // Mock de l'API
    cy.intercept('POST', '/api/contact', {
      statusCode: 200,
      body: { success: true, message: 'Message envoyé' }
    }).as('submitContact');
    
    cy.get('[data-testid="name"]').type('John Doe');
    cy.get('[data-testid="email"]').type('john@example.com');
    cy.get('[data-testid="message"]')
      .type('Ceci est un message de test valide.');
    
    cy.get('[data-testid="submit"]').click();
    
    cy.wait('@submitContact');
    
    // Vérifie le message de succès
    cy.get('[data-testid="success-message"]')
      .should('be.visible')
      .and('contain', 'Message envoyé avec succès');
    
    // Vérifie que le formulaire est réinitialisé
    cy.get('[data-testid="name"]').should('have.value', '');
    cy.get('[data-testid="email"]').should('have.value', '');
    cy.get('[data-testid="message"]').should('have.value', '');
  });

  it('should disable submit button while sending', () => {
    cy.intercept('POST', '/api/contact', (req) => {
      req.reply({
        delay: 2000,
        statusCode: 200,
        body: { success: true }
      });
    }).as('submitContactSlow');
    
    cy.get('[data-testid="name"]').type('John Doe');
    cy.get('[data-testid="email"]').type('john@example.com');
    cy.get('[data-testid="message"]').type('Test message');
    
    cy.get('[data-testid="submit"]').click();
    
    // Le bouton doit être désactivé pendant l'envoi
    cy.get('[data-testid="submit"]')
      .should('be.disabled')
      .and('contain', 'Envoi en cours...');
    
    cy.wait('@submitContactSlow');
    
    // Le bouton redevient actif après l'envoi
    cy.get('[data-testid="submit"]')
      .should('not.be.disabled')
      .and('contain', 'Envoyer');
  });
});
```

### Tests de navigation et routing

```javascript
describe('Navigation and Routing', () => {
  it('should navigate through main pages', () => {
    cy.visit('/');
    
    // Page d'accueil
    cy.url().should('eq', `${Cypress.config('baseUrl')}/`);
    cy.get('h1').should('contain', 'Accueil');
    
    // Navigation vers les produits
    cy.get('[data-testid="nav-products"]').click();
    cy.url().should('include', '/products');
    cy.get('h1').should('contain', 'Produits');
    
    // Navigation vers le panier
    cy.get('[data-testid="nav-cart"]').click();
    cy.url().should('include', '/cart');
    cy.get('h1').should('contain', 'Panier');
    
    // Retour arrière
    cy.go('back');
    cy.url().should('include', '/products');
  });

  it('should handle protected routes', () => {
    // Tente d'accéder à une route protégée sans être connecté
    cy.visit('/dashboard');
    
    // Devrait rediriger vers la page de login
    cy.url().should('include', '/login');
    cy.get('[data-testid="login-message"]')
      .should('contain', 'Veuillez vous connecter');
  });

  it('should redirect after login', () => {
    // Tente d'accéder au dashboard
    cy.visit('/dashboard');
    
    // Redirigé vers login
    cy.url().should('include', '/login');
    
    // Se connecte
    cy.login('test@example.com', 'password');
    
    // Devrait être redirigé vers le dashboard initialement demandé
    cy.url().should('include', '/dashboard');
  });

  it('should show 404 for unknown routes', () => {
    cy.visit('/unknown-page', { failOnStatusCode: false });
    
    cy.get('[data-testid="404-page"]')
      .should('be.visible');
    cy.get('h1').should('contain', 'Page non trouvée');
    
    // Lien pour retourner à l'accueil
    cy.get('[data-testid="back-home"]').click();
    cy.url().should('eq', `${Cypress.config('baseUrl')}/`);
  });
});
```

### Gestion des appels asynchrones

```javascript
describe('Asynchronous Operations', () => {
  it('should wait for data to load', () => {
    cy.intercept('GET', '/api/products', (req) => {
      req.reply({
        delay: 1000,
        body: [{ id: 1, name: 'Product 1' }]
      });
    }).as('getProducts');
    
    cy.visit('/products');
    
    // Cypress attend automatiquement
    cy.wait('@getProducts');
    
    // Les données doivent être affichées
    cy.get('[data-testid="product-card"]')
      .should('have.length', 1);
  });

  it('should handle sequential API calls', () => {
    // Premier appel : récupérer l'utilisateur
    cy.intercept('GET', '/api/user', {
      body: { id: 1, name: 'John' }
    }).as('getUser');
    
    // Deuxième appel : récupérer les commandes de l'utilisateur
    cy.intercept('GET', '/api/users/1/orders', {
      body: [{ id: 101, total: 50.00 }]
    }).as('getOrders');
    
    cy.visit('/profile');
    
    // Attend les deux appels dans l'ordre
    cy.wait('@getUser');
    cy.wait('@getOrders');
    
    cy.get('[data-testid="user-name"]')
      .should('contain', 'John');
    cy.get('[data-testid="order-card"]')
      .should('have.length', 1);
  });

  it('should handle parallel API calls', () => {
    cy.intercept('GET', '/api/products').as('getProducts');
    cy.intercept('GET', '/api/categories').as('getCategories');
    cy.intercept('GET', '/api/promotions').as('getPromotions');
    
    cy.visit('/home');
    
    // Attend tous les appels (dans n'importe quel ordre)
    cy.wait(['@getProducts', '@getCategories', '@getPromotions']);
    
    cy.get('[data-testid="products-section"]')
      .should('be.visible');
    cy.get('[data-testid="categories-section"]')
      .should('be.visible');
    cy.get('[data-testid="promotions-section"]')
      .should('be.visible');
  });

  it('should retry failed requests', () => {
    let attemptCount = 0;
    
    cy.intercept('GET', '/api/products', (req) => {
      attemptCount++;
      
      if (attemptCount < 3) {
        // Simule un échec les 2 premières fois
        req.reply({
          statusCode: 500,
          body: { error: 'Server Error' }
        });
      } else {
        // Succès la 3ème fois
        req.reply({
          statusCode: 200,
          body: [{ id: 1, name: 'Product 1' }]
        });
      }
    }).as('getProducts');
    
    cy.visit('/products');
    
    // Le composant React devrait réessayer automatiquement
    cy.wait('@getProducts');
    cy.wait('@getProducts');
    cy.wait('@getProducts');
    
    // Finalement, les données sont affichées
    cy.get('[data-testid="product-card"]')
      .should('have.length', 1);
  });
});
```

> **Point important** : Cypress attend automatiquement que les éléments existent et soient visibles. Vous n'avez généralement pas besoin d'ajouter des `cy.wait()` explicites, sauf pour les appels réseau avec `cy.intercept`.

## 1.5 Organisation et bonnes pratiques

### Structure des fichiers de test

Une bonne organisation facilite la maintenance. Voici une structure recommandée :

```
cypress/
├── e2e/
│   ├── auth/
│   │   ├── login.cy.js
│   │   ├── register.cy.js
│   │   └── password-reset.cy.js
│   ├── products/
│   │   ├── product-list.cy.js
│   │   ├── product-detail.cy.js
│   │   └── product-search.cy.js
│   ├── cart/
│   │   ├── add-to-cart.cy.js
│   │   └── checkout.cy.js
│   └── admin/
│       ├── user-management.cy.js
│       └── product-management.cy.js
├── fixtures/
│   ├── users.json
│   ├── products.json
│   └── orders.json
├── support/
│   ├── commands/
│   │   ├── auth-commands.js
│   │   ├── cart-commands.js
│   │   └── api-commands.js
│   ├── page-objects/
│   │   ├── LoginPage.js
│   │   ├── ProductListPage.js
│   │   └── CheckoutPage.js
│   ├── commands.js
│   └── e2e.js
└── plugins/
    └── index.js
```

### Page Object Model

Le Page Object Model (POM) est un pattern qui encapsule les interactions avec une page dans une classe. Cela rend vos tests plus lisibles et maintenables.

**Sans POM (approche directe)** :

```javascript
it('should login successfully', () => {
  cy.visit('/login');
  cy.get('[data-testid="email"]').type('test@example.com');
  cy.get('[data-testid="password"]').type('password');
  cy.get('[data-testid="submit"]').click();
  cy.url().should('include', '/dashboard');
});
```

**Avec POM** :

```javascript
// cypress/support/page-objects/LoginPage.js

class LoginPage {
  // Sélecteurs
  get emailInput() {
    return cy.get('[data-testid="email"]');
  }
  
  get passwordInput() {
    return cy.get('[data-testid="password"]');
  }
  
  get submitButton() {
    return cy.get('[data-testid="submit"]');
  }
  
  get errorMessage() {
    return cy.get('[data-testid="error-message"]');
  }
  
  // Actions
  visit() {
    cy.visit('/login');
  }
  
  fillEmail(email) {
    this.emailInput.clear().type(email);
    return this; // Permet le chaînage
  }
  
  fillPassword(password) {
    this.passwordInput.clear().type(password);
    return this;
  }
  
  submit() {
    this.submitButton.click();
    return this;
  }
  
  login(email, password) {
    this.fillEmail(email);
    this.fillPassword(password);
    this.submit();
    return this;
  }
  
  // Assertions
  shouldShowError(message) {
    this.errorMessage.should('be.visible')
      .and('contain', message);
    return this;
  }
  
  shouldRedirectToDashboard() {
    cy.url().should('include', '/dashboard');
    return this;
  }
}

export default LoginPage;
```

Utilisation dans les tests :

```javascript
// cypress/e2e/auth/login.cy.js

import LoginPage from '../../support/page-objects/LoginPage';

describe('Login Tests', () => {
  const loginPage = new LoginPage();

  beforeEach(() => {
    loginPage.visit();
  });

  it('should login successfully with valid credentials', () => {
    loginPage
      .login('test@example.com', 'password')
      .shouldRedirectToDashboard();
  });

  it('should show error with invalid credentials', () => {
    loginPage
      .login('wrong@example.com', 'wrongpassword')
      .shouldShowError('Email ou mot de passe incorrect');
  });

  it('should show error for empty email', () => {
    loginPage
      .fillPassword('password')
      .submit()
      .shouldShowError('Email obligatoire');
  });
});
```

> **Avantages du POM** :
> - Tests plus lisibles (langage métier)
> - Maintenance simplifiée (un changement de sélecteur = un seul endroit à modifier)
> - Réutilisation du code
> - Meilleure séparation des responsabilités

**Exemple plus complet : Page de liste de produits**

```javascript
// cypress/support/page-objects/ProductListPage.js

class ProductListPage {
  visit() {
    cy.visit('/products');
    return this;
  }
  
  getProductCards() {
    return cy.get('[data-testid="product-card"]');
  }
  
  getProductByName(name) {
    return this.getProductCards()
      .contains('[data-testid="product-name"]', name)
      .parents('[data-testid="product-card"]');
  }
  
  searchProduct(query) {
    cy.get('[data-testid="search-input"]')
      .clear()
      .type(query);
    return this;
  }
  
  filterByCategory(category) {
    cy.get('[data-testid="filter-category"]')
      .select(category);
    return this;
  }
  
  sortBy(option) {
    cy.get('[data-testid="sort-select"]')
      .select(option);
    return this;
  }
  
  addToCart(productName) {
    this.getProductByName(productName)
      .find('[data-testid="add-to-cart"]')
      .click();
    return this;
  }
  
  shouldHaveProductCount(count) {
    this.getProductCards()
      .should('have.length', count);
    return this;
  }
  
  shouldShowProduct(name) {
    this.getProductByName(name)
      .should('be.visible');
    return this;
  }
  
  shouldShowNoResults() {
    cy.get('[data-testid="no-results"]')
      .should('be.visible');
    return this;
  }
}

export default ProductListPage;
```

### Custom commands et helpers

Les custom commands sont des fonctions réutilisables que vous pouvez appeler dans tous vos tests.

```javascript
// cypress/support/commands/auth-commands.js

/**
 * Connexion via l'interface utilisateur
 */
Cypress.Commands.add('loginUI', (email, password) => {
  cy.visit('/login');
  cy.get('[data-testid="email"]').type(email);
  cy.get('[data-testid="password"]').type(password);
  cy.get('[data-testid="submit"]').click();
  cy.url().should('not.include', '/login');
});

/**
 * Connexion via API (plus rapide pour les tests)
 */
Cypress.Commands.add('loginAPI', (email, password) => {
  cy.request({
    method: 'POST',
    url: `${Cypress.env('apiUrl')}/api/login`,
    body: { email, password }
  }).then((response) => {
    window.localStorage.setItem('authToken', response.body.token);
    window.localStorage.setItem('user', 
      JSON.stringify(response.body.user)
    );
  });
});

/**
 * Déconnexion
 */
Cypress.Commands.add('logout', () => {
  cy.window().then((win) => {
    win.localStorage.removeItem('authToken');
    win.localStorage.removeItem('user');
  });
  cy.visit('/');
});

/**
 * Vérifie qu'un utilisateur est connecté
 */
Cypress.Commands.add('shouldBeLoggedIn', () => {
  cy.window().its('localStorage.authToken').should('exist');
  cy.get('[data-testid="user-menu"]').should('be.visible');
});

/**
 * Vérifie qu'un utilisateur n'est pas connecté
 */
Cypress.Commands.add('shouldNotBeLoggedIn', () => {
  cy.window().its('localStorage.authToken').should('not.exist');
  cy.get('[data-testid="login-button"]').should('be.visible');
});
```

```javascript
// cypress/support/commands/cart-commands.js

/**
 * Ajoute un produit au panier
 */
Cypress.Commands.add('addToCart', (productId, quantity = 1) => {
  cy.request({
    method: 'POST',
    url: `${Cypress.env('apiUrl')}/api/cart/items`,
    headers: {
      'Authorization': `Bearer ${
        window.localStorage.getItem('authToken')
      }`
    },
    body: { productId, quantity }
  });
});

/**
 * Vide le panier
 */
Cypress.Commands.add('clearCart', () => {
  cy.request({
    method: 'DELETE',
    url: `${Cypress.env('apiUrl')}/api/cart`,
    headers: {
      'Authorization': `Bearer ${
        window.localStorage.getItem('authToken')
      }`
    }
  });
});

/**
 * Vérifie le nombre d'articles dans le panier
 */
Cypress.Commands.add('shouldHaveCartItemCount', (count) => {
  cy.get('[data-testid="cart-count"]')
    .should('contain', count.toString());
});
```

Chargement des commandes :

```javascript
// cypress/support/commands.js

import './commands/auth-commands';
import './commands/cart-commands';
import './commands/api-commands';
```

Utilisation :

```javascript
describe('Shopping Cart', () => {
  beforeEach(() => {
    cy.loginAPI('test@example.com', 'password');
    cy.clearCart();
    cy.visit('/products');
  });

  it('should add product to cart', () => {
    cy.get('[data-testid="product-1"]')
      .find('[data-testid="add-to-cart"]')
      .click();
    
    cy.shouldHaveCartItemCount(1);
  });
});
```

### Parallel testing et optimisation

**Configuration pour les tests parallèles** :

```json
// package.json
{
  "scripts": {
    "test:e2e:parallel": "cypress run --parallel --record --key YOUR_KEY"
  }
}
```

Pour exécuter en parallèle, vous avez besoin de :
1. Un compte Cypress Dashboard
2. Plusieurs runners (machines ou conteneurs)

**Optimisation des tests** :

```javascript
// cypress.config.js
module.exports = defineConfig({
  e2e: {
    // Ne pas attendre les animations
    animationDistanceThreshold: 50,
    
    // Réduire les timeouts si votre app est rapide
    defaultCommandTimeout: 3000,
    
    // Désactiver les vidéos en dev (uniquement en CI)
    video: process.env.CI ? true : false,
    
    // Exclure certains tests en local
    specPattern: process.env.CI 
      ? 'cypress/e2e/**/*.cy.js'
      : 'cypress/e2e/**/!(slow-tests).cy.js'
  }
});
```

### Tests visuels et snapshots

Cypress n'a pas de système de snapshot intégré comme Jest, mais vous pouvez utiliser des plugins.

**Installation** :

```bash
npm install --save-dev @percy/cypress
```

**Configuration** :

```javascript
// cypress/support/e2e.js
import '@percy/cypress';
```

**Utilisation** :

```javascript
describe('Visual Regression Tests', () => {
  it('should match homepage snapshot', () => {
    cy.visit('/');
    cy.percySnapshot('Homepage');
  });

  it('should match product page snapshot', () => {
    cy.visit('/products/1');
    cy.percySnapshot('Product Page');
  });
});
```

> **Alternative** : Pour une solution simple sans service externe, vous pouvez utiliser `cypress-image-snapshot` qui compare des screenshots localement.

```bash
npm install --save-dev cypress-image-snapshot
```

```javascript
// cypress/support/e2e.js
import 'cypress-image-snapshot/command';

// cypress/e2e/visual.cy.js
it('should match visual snapshot', () => {
  cy.visit('/');
  cy.matchImageSnapshot('homepage');
});
```

## 1.6 Cypress en intégration continue

### Exécution dans Docker

Créez un Dockerfile pour exécuter Cypress :

```docker
# cypress.dockerfile
FROM cypress/included:13.6.0

WORKDIR /app

# Copie les fichiers de dépendances
COPY package.json package-lock.json ./

# Installe les dépendances
RUN npm ci

# Copie le code source
COPY . .

# Commande par défaut
CMD ["npx", "cypress", "run"]
```

**docker-compose.yml** :

```yaml
version: '3.8'

services:
  # Votre application React
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    environment:
      - REACT_APP_API_URL=http://backend:8000

  # Votre API Symfony
  backend:
    build: ./backend
    ports:
      - "8000:8000"
    depends_on:
      - database

  database:
    image: postgres:15
    environment:
      POSTGRES_DB: myapp_test
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password

  # Tests Cypress
  cypress:
    build:
      context: ./frontend
      dockerfile: cypress.dockerfile
    depends_on:
      - frontend
      - backend
    environment:
      - CYPRESS_BASE_URL=http://frontend:3000
      - CYPRESS_API_URL=http://backend:8000
    volumes:
      - ./frontend/cypress:/app/cypress
      - ./frontend/cypress/videos:/app/cypress/videos
      - ./frontend/cypress/screenshots:/app/cypress/screenshots
```

Exécution :

```bash
# Lance tous les services
docker-compose up -d frontend backend database

# Attend que les services soient prêts
sleep 10

# Lance les tests Cypress
docker-compose run cypress
```

### Intégration avec GitHub Actions

```yaml
# .github/workflows/e2e-tests.yml
name: E2E Tests

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  cypress-run:
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_DB: myapp_test
          POSTGRES_USER: user
          POSTGRES_PASSWORD: password
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Build Frontend
        run: npm run build

      - name: Start Backend
        run: |
          cd backend
          composer install
          php bin/console doctrine:migrations:migrate --no-interaction
          php -S localhost:8000 -t public &
        env:
          DATABASE_URL: postgresql://user:password@localhost:5432/myapp_test

      - name: Run Cypress tests
        uses: cypress-io/github-action@v6
        with:
          start: npm run dev
          wait-on: 'http://localhost:3000'
          wait-on-timeout: 120
          browser: chrome
          record: true
        env:
          CYPRESS_BASE_URL: http://localhost:3000
          CYPRESS_API_URL: http://localhost:8000
          CYPRESS_RECORD_KEY: ${{ secrets.CYPRESS_RECORD_KEY }}

      - name: Upload Cypress videos
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: cypress-videos
          path: cypress/videos
          retention-days: 7

      - name: Upload Cypress screenshots
        uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: cypress-screenshots
          path: cypress/screenshots
          retention-days: 7
```

> **Contexte** :
> - `services` démarre PostgreSQL pour les tests
> - `wait-on` attend que l'application soit prête
> - `if: always()` pour les vidéos : upload même si les tests réussissent
> - `if: failure()` pour les screenshots : upload uniquement en cas d'échec

### Gestion des rapports et vidéos

**Configuration des rapports HTML** :

```bash
npm install --save-dev mochawesome mochawesome-merge mochawesome-report-generator
```

```javascript
// cypress.config.js
module.exports = defineConfig({
  e2e: {
    reporter: 'mochawesome',
    reporterOptions: {
      reportDir: 'cypress/reports',
      overwrite: false,
      html: true,
      json: true,
      charts: true
    }
  }
});
```

**Script pour fusionner les rapports** :

```json
{
  "scripts": {
    "test:e2e": "cypress run",
    "test:report": "mochawesome-merge cypress/reports/*.json > cypress/reports/report.json && marge cypress/reports/report.json -o cypress/reports/html"
  }
}
```

### Dashboard Cypress

Le Cypress Dashboard est un service cloud qui offre :
- Enregistrement des tests
- Historique des exécutions
- Tests parallèles
- Analytics

**Configuration** :

```bash
npx cypress run --record --key YOUR_PROJECT_KEY
```

```javascript
// cypress.config.js
module.exports = defineConfig({
  projectId: 'abc123', // Votre Project ID du Dashboard
  e2e: {
    // ... autres configs
  }
});
```

Dans GitHub Actions :

```yaml
- name: Run Cypress with Dashboard
  uses: cypress-io/github-action@v6
  with:
    record: true
  env:
    CYPRESS_RECORD_KEY: ${{ secrets.CYPRESS_RECORD_KEY }}
```

## 1.7 Alternative : Playwright

### Différences avec Cypress

| Aspect | Cypress | Playwright |
|--------|---------|------------|
| **Architecture** | S'exécute dans le navigateur | S'exécute hors du navigateur |
| **Multi-navigateurs** | Chrome, Edge, Firefox (limité), Electron | Chrome, Firefox, Safari, Edge |
| **Parallélisme** | Requiert Dashboard | Natif et gratuit |
| **APIs** | Syntaxe chaînée | async/await moderne |
| **Debugging** | Excellent (Time Travel) | Bon (Traces, Videos) |
| **Mobile** | Emulation basique | Vrai mobile (iOS, Android) |
| **Courbe d'apprentissage** | Facile | Moyenne |

### Installation et configuration

```bash
npm init playwright@latest
```

Cette commande :
1. Installe Playwright
2. Crée la structure de base
3. Configure les navigateurs

```
tests/
├── example.spec.ts
playwright.config.ts
```

**Configuration de base** :

```typescript
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  
  // Timeout par test
  timeout: 30000,
  
  // Nombre de retries en cas d'échec
  retries: process.env.CI ? 2 : 0,
  
  // Workers (tests en parallèle)
  workers: process.env.CI ? 1 : undefined,
  
  // Reporter
  reporter: 'html',
  
  use: {
    // URL de base
    baseURL: 'http://localhost:3000',
    
    // Trace en cas d'échec
    trace: 'on-first-retry',
    
    // Screenshots
    screenshot: 'only-on-failure',
    
    // Vidéos
    video: 'retain-on-failure',
  },

  // Configuration des projets (navigateurs)
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
    },
    {
      name: 'webkit',
      use: { ...devices['Desktop Safari'] },
    },
    // Tests mobiles
    {
      name: 'Mobile Chrome',
      use: { ...devices['Pixel 5'] },
    },
  ],

  // Serveur de dev
  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:3000',
    reuseExistingServer: !process.env.CI,
  },
});
```

### Exemples de migration de tests

**Cypress** :

```javascript
describe('Product List', () => {
  beforeEach(() => {
    cy.visit('/products');
  });

  it('should display products', () => {
    cy.get('[data-testid="product-card"]')
      .should('have.length.greaterThan', 0);
    
    cy.get('[data-testid="product-card"]')
      .first()
      .should('contain', 'Laptop');
  });

  it('should add product to cart', () => {
    cy.get('[data-testid="product-1"]')
      .find('[data-testid="add-to-cart"]')
      .click();
    
    cy.get('[data-testid="cart-count"]')
      .should('contain', '1');
  });
});
```

**Playwright (équivalent)** :

```typescript
import { test, expect } from '@playwright/test';

test.describe('Product List', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/products');
  });

  test('should display products', async ({ page }) => {
    const productCards = page.locator('[data-testid="product-card"]');
    
    await expect(productCards).not.toHaveCount(0);
    
    await expect(productCards.first())
      .toContainText('Laptop');
  });

  test('should add product to cart', async ({ page }) => {
    const product = page.locator('[data-testid="product-1"]');
    const addButton = product.locator('[data-testid="add-to-cart"]');
    
    await addButton.click();
    
    const cartCount = page.locator('[data-testid="cart-count"]');
    await expect(cartCount).toContainText('1');
  });
});
```

**Points clés de la migration** :

1. **async/await** : Toutes les opérations sont asynchrones
2. **Locators** : Au lieu de `cy.get()`, utilisez `page.locator()`
3. **Assertions** : `expect(locator).to...` devient `await expect(locator).to...`
4. **Page fixture** : Playwright injecte automatiquement `{ page }`

**Gestion des requêtes réseau** :

```typescript
// Cypress
cy.intercept('GET', '/api/products', { fixture: 'products.json' }).as('getProducts');
cy.wait('@getProducts');

// Playwright
await page.route('/api/products', async route => {
  const products = await fs.readFile('fixtures/products.json', 'utf-8');
  await route.fulfill({
    status: 200,
    contentType: 'application/json',
    body: products
  });
});
```

**Authentification** :

```typescript
// Playwright: sauvegarde de la session
import { test as setup } from '@playwright/test';

setup('authenticate', async ({ page }) => {
  await page.goto('/login');
  await page.fill('[data-testid="email"]', 'test@example.com');
  await page.fill('[data-testid="password"]', 'password');
  await page.click('[data-testid="submit"]');
  
  // Sauvegarde le state (cookies, localStorage)
  await page.context().storageState({ 
    path: 'playwright/.auth/user.json' 
  });
});

// Utilisation dans les tests
test.use({ storageState: 'playwright/.auth/user.json' });
```

> **Conseil** : Si vous démarrez un nouveau projet et que vous avez besoin de tester sur Safari ou de vrais appareils mobiles, Playwright est un excellent choix. Si vous préférez la simplicité et une excellente expérience développeur, Cypress reste une valeur sûre.

## Conclusion

Vous avez maintenant une compréhension solide des tests End-to-End avec Cypress. Vous savez :

- **Pourquoi** les tests E2E sont essentiels pour garantir la qualité de votre application
- **Comment** installer et configurer Cypress dans un projet Symfony + React
- **Comment** écrire des tests clairs, maintenables et exhaustifs
- **Comment** gérer des scénarios complexes (authentification, API, formulaires)
- **Comment** organiser vos tests selon les meilleures pratiques
- **Comment** intégrer Cypress dans votre pipeline CI/CD
- **Quand** considérer Playwright comme alternative

<!-- ### Pour aller plus loin -->

**Ressources officielles** :
- [Documentation Cypress](https://docs.cypress.io)
- [Documentation Playwright](https://playwright.dev)
- [Cypress Real World App](https://github.com/cypress-io/cypress-realworld-app) - Application exemple complète

**Plugins Cypress utiles** :
- `@testing-library/cypress` - Query methods de Testing Library
- `cypress-axe` - Tests d'accessibilité automatisés
- `cypress-file-upload` - Upload de fichiers simplifié
- `cypress-drag-drop` - Simulation de drag & drop

**Bonnes pratiques à retenir** :
1. Testez les parcours critiques, pas tout
2. Utilisez `data-testid` pour les sélecteurs
3. Privilégiez l'authentification via API pour gagner du temps
4. Organisez vos tests avec le Page Object Model
5. Mockez les APIs externes pour des tests stables
6. Intégrez les tests dans votre CI/CD dès le début

**Prochaines étapes** :
- Pratiquez en écrivant des tests pour votre projet actuel
- Explorez le BDD avec Behat (Module 2) pour une approche encore plus orientée métier
- Automatisez l'exécution de vos tests dans Docker et GitHub Actions

Les tests E2E sont un investissement. Ils prennent du temps à écrire, mais ils vous font gagner beaucoup de temps en détectant les bugs avant qu'ils n'arrivent en production. Ils donnent confiance à votre équipe pour livrer des features rapidement et sans crainte.

## Questions techniques pour l'examen CDA

### Question 1 : Différence entre types de tests

**Question** : Expliquez la différence entre tests unitaires, tests d'intégration et tests E2E. Dans quel cas utiliseriez-vous chaque type ?

**Réponse suggérée** :
- **Tests unitaires** : Testent une fonction ou une classe isolée. Très rapides, nombreux. Exemple : tester une fonction de calcul de prix.
- **Tests d'intégration** : Testent l'interaction entre plusieurs composants. Exemple : tester qu'un contrôleur Symfony communique bien avec un repository.
- **Tests E2E** : Simulent un utilisateur réel dans le navigateur, testent toute la chaîne. Plus lents mais garantissent que tout fonctionne ensemble. Exemple : tester un parcours d'achat complet.

On utilise une pyramide de tests : beaucoup de tests unitaires à la base, moins de tests d'intégration, et quelques tests E2E critiques au sommet.

### Question 2 : Sélecteurs dans Cypress

**Question** : Quels sont les différents types de sélecteurs disponibles dans Cypress ? Lequel recommandez-vous et pourquoi ?

**Réponse suggérée** :
Cypress supporte les sélecteurs CSS (`cy.get('.class')`), par attribut (`cy.get('[type="email"]')`), par texte (`cy.contains('Login')`), et par data attributes (`cy.get('[data-testid="submit"]')`).

Je recommande les attributs `data-testid` car ils sont dédiés aux tests et ne dépendent pas du style ou de la structure HTML. Si on change le CSS de notre application, les tests ne cassent pas. C'est plus maintenable.

### Question 3 : cy.intercept

**Question** : À quoi sert `cy.intercept` ? Donnez un exemple d'utilisation.

**Réponse suggérée** :
`cy.intercept` permet d'intercepter et de modifier les requêtes HTTP. On peut :
1. Stubber des réponses pour tester sans backend
2. Simuler des erreurs pour tester la gestion d'erreurs
3. Ajouter des délais pour tester les états de chargement
4. Vérifier qu'une requête a bien été envoyée

Exemple :
```javascript
cy.intercept('GET', '/api/products', {
  statusCode: 500,
  body: { error: 'Server Error' }
}).as('getProducts');
```
Cela permet de tester que l'application affiche bien un message d'erreur quand l'API échoue.

### Question 4 : Authentification dans les tests

**Question** : Pourquoi est-il recommandé de se connecter via API plutôt que via l'interface dans les tests E2E ?

**Réponse suggérée** :
Se connecter via l'interface (remplir le formulaire, cliquer sur submit) est lent. Si on a 50 tests qui nécessitent une authentification, on va répéter cette action 50 fois, ce qui rallonge considérablement le temps d'exécution.

En se connectant via API (`cy.request`), on obtient directement le token d'authentification et on le stocke dans localStorage. C'est beaucoup plus rapide. On ne teste l'interface de login qu'une seule fois dans un test dédié.

On peut aussi utiliser `cy.session` qui met en cache la session entre les tests, ce qui est encore plus performant.

### Question 5 : Page Object Model

**Question** : Qu'est-ce que le Page Object Model ? Quels sont ses avantages ?

**Réponse suggérée** :
Le Page Object Model (POM) est un pattern qui encapsule les interactions avec une page dans une classe ou un objet. Au lieu d'avoir des sélecteurs éparpillés dans tous les tests, on centralise les sélecteurs et les actions dans un seul endroit.

Avantages :
1. **Maintenabilité** : Si un sélecteur change, on le modifie à un seul endroit
2. **Lisibilité** : Les tests utilisent un langage métier (ex: `loginPage.login(email, password)`)
3. **Réutilisabilité** : Les actions sont partagées entre tous les tests
4. **Séparation des responsabilités** : La logique de test est séparée de l'implémentation UI

### Question 6 : Tests et CI/CD

**Question** : Comment intégreriez-vous des tests Cypress dans un pipeline CI/CD GitHub Actions ?

**Réponse suggérée** :
Pour intégrer Cypress dans GitHub Actions :

1. Créer un workflow `.github/workflows/e2e.yml`
2. Installer Node.js et les dépendances
3. Démarrer les services nécessaires (backend, database)
4. Utiliser `cypress-io/github-action` qui gère le démarrage du serveur et l'attente
5. Uploader les vidéos et screenshots en artifacts pour déboguer les échecs
6. Optionnellement, utiliser le Cypress Dashboard pour l'historique et le parallélisme

Configuration importante :
- Utiliser des services Docker pour la database
- Attendre que l'application soit prête avec `wait-on`
- Sauvegarder les artifacts uniquement en cas d'échec pour économiser l'espace

### Question 7 : Fixtures

**Question** : Que sont les fixtures dans Cypress ? Donnez un exemple d'utilisation.

**Réponse suggérée** :
Les fixtures sont des fichiers de données statiques (généralement JSON) utilisés dans les tests. Elles permettent de :
1. Avoir des données de test réutilisables
2. Mocker des réponses API complexes
3. Remplir des formulaires avec des données cohérentes

Exemple :
```javascript
// cypress/fixtures/user.json
{ "email": "test@example.com", "password": "password123" }

// Dans le test
cy.fixture('user').then(user => {
  cy.get('[data-testid="email"]').type(user.email);
});
```

Ou pour mocker une API :
```javascript
cy.intercept('GET', '/api/users', { fixture: 'users.json' });
```

### Question 8 : Assertions

**Question** : Quelles sont les assertions les plus courantes dans Cypress ? Donnez des exemples.

**Réponse suggérée** :
Assertions courantes :
- `should('exist')` / `should('not.exist')` - Vérifie l'existence
- `should('be.visible')` / `should('be.hidden')` - Visibilité
- `should('contain', 'text')` - Contenu textuel
- `should('have.value', 'value')` - Valeur d'un input
- `should('have.class', 'active')` - Présence d'une classe
- `should('have.length', 5)` - Nombre d'éléments
- `should('have.attr', 'href', '/link')` - Attributs

Exemple complet :
```javascript
cy.get('[data-testid="submit"]')
  .should('be.visible')
  .and('not.be.disabled')
  .and('have.class', 'btn-primary');
```

### Question 9 : Gestion des timeouts

**Question** : Comment gérer les timeouts dans Cypress ? Quand augmenter les timeouts ?

**Réponse suggérée** :
Cypress a plusieurs types de timeouts :
- `defaultCommandTimeout` (4s par défaut) : Pour les commandes
- `pageLoadTimeout` (60s par défaut) : Pour le chargement des pages
- `requestTimeout` (5s par défaut) : Pour les requêtes HTTP

On peut augmenter les timeouts :
1. Globalement dans `cypress.config.js`
2. Pour une commande spécifique : `cy.get(..., { timeout: 10000 })`

On augmente les timeouts quand :
- L'application est lente en CI/CD
- On a des appels API longs
- On charge beaucoup de données

Mais attention : des timeouts longs masquent souvent des problèmes de performance. Il vaut mieux optimiser l'application que d'augmenter aveuglément les timeouts.

### Question 10 : Cypress vs Playwright

**Question** : Quelles sont les principales différences entre Cypress et Playwright ? Dans quel contexte choisiriez-vous l'un ou l'autre ?

**Réponse suggérée** :
**Cypress** :
- S'exécute dans le navigateur
- Excellente expérience développeur (Time Travel, débogage facile)
- Syntaxe simple et intuitive
- Limité sur le multi-navigateurs (principalement Chrome)
- Meilleur pour débuter

**Playwright** :
- S'exécute hors du navigateur
- Support natif multi-navigateurs (Chrome, Firefox, Safari)
- Parallélisme gratuit et performant
- Support mobile natif
- async/await moderne mais courbe d'apprentissage plus raide

**Choisir Cypress** : Projets web modernes, équipe débutante en tests E2E, focus sur Chrome/Edge.

**Choisir Playwright** : Besoin de tester sur Safari, tests sur vrais appareils mobiles, besoin de vitesse maximale avec parallélisme.

### Question 11 : Custom commands

**Question** : Qu'est-ce qu'une custom command dans Cypress ? Donnez un exemple.

**Réponse suggérée** :
Une custom command est une fonction réutilisable qu'on ajoute à Cypress pour simplifier les tests. On la déclare dans `cypress/support/commands.js` avec `Cypress.Commands.add()`.

Exemple :
```javascript
Cypress.Commands.add('login', (email, password) => {
  cy.visit('/login');
  cy.get('[data-testid="email"]').type(email);
  cy.get('[data-testid="password"]').type(password);
  cy.get('[data-testid="submit"]').click();
});

// Utilisation dans les tests
cy.login('test@example.com', 'password');
```

Avantages : DRY (Don't Repeat Yourself), code plus lisible, maintenance simplifiée.

### Question 12 : Tests parallèles

**Question** : Comment fonctionne l'exécution parallèle des tests dans Cypress ? Quels sont les avantages ?

**Réponse suggérée** :
L'exécution parallèle dans Cypress nécessite :
1. Le Cypress Dashboard (service payant)
2. Plusieurs runners (machines ou conteneurs)
3. L'option `--parallel` dans la commande

Fonctionnement : Le Dashboard répartit intelligemment les tests entre les runners en fonction de la durée historique de chaque test, pour équilibrer la charge.

Avantages :
- Réduction drastique du temps d'exécution (ex: 30 min → 10 min avec 3 runners)
- Feedback plus rapide en CI/CD
- Détection plus rapide des bugs

Alternative : Playwright offre le parallélisme gratuitement et nativement sans service externe.

### Question 13 : Debugging

**Question** : Quelles sont les techniques de débogage dans Cypress ?

**Réponse suggérée** :
Techniques de débogage :

1. **Time Travel** : Dans l'UI Cypress, on peut voir l'état de l'application à chaque étape
2. **cy.pause()** : Met en pause l'exécution, permet de naviguer dans le temps
3. **cy.debug()** : Affiche les informations de débogage dans la console
4. **Screenshots et vidéos** : Automatiquement générés en cas d'échec
5. **Console logs** : `cy.log('Message')` pour tracer l'exécution
6. **Breakpoints** : Utiliser `debugger` dans le code de test
7. **.then() avec console.log** :
   ```javascript
   cy.get('[data-testid="element"]').then($el => {
     console.log($el); // Inspecte l'élément
   });
   ```

La force de Cypress est son interface visuelle qui permet de voir exactement ce qui s'est passé.

### Question 14 : Tests de responsive

**Question** : Comment tester le responsive design dans Cypress ?

**Réponse suggérée** :
On utilise `cy.viewport()` pour changer la taille de la fenêtre :

```javascript
describe('Responsive Tests', () => {
  const sizes = [
    { device: 'mobile', width: 375, height: 667 },
    { device: 'tablet', width: 768, height: 1024 },
    { device: 'desktop', width: 1920, height: 1080 }
  ];

  sizes.forEach(({ device, width, height }) => {
    it(`works on ${device}`, () => {
      cy.viewport(width, height);
      cy.visit('/');
      // Tests spécifiques selon la taille
    });
  });
});
```

On peut aussi utiliser les presets Cypress :
```javascript
cy.viewport('iphone-x');
cy.viewport('ipad-2');
```

On vérifie que certains éléments sont visibles/cachés selon la taille, que le menu burger apparaît sur mobile, etc.

### Question 15 : Bonnes pratiques

**Question** : Quelles sont les bonnes pratiques à suivre lors de l'écriture de tests E2E avec Cypress ?

**Réponse suggérée** :

1. **Sélecteurs** : Utiliser `data-testid`, pas de classes CSS
2. **Isolation** : Chaque test doit être indépendant
3. **Données** : Nettoyer/préparer les données avant chaque test
4. **Attentes** : Ne pas utiliser `cy.wait(1000)`, laisser Cypress attendre automatiquement
5. **Organisation** : Utiliser le Page Object Model pour la maintenabilité
6. **Authentification** : Se connecter via API, pas via UI (sauf pour tester le login)
7. **Mocks** : Mocker les APIs externes pour des tests stables
8. **Focus** : Tester les parcours critiques, pas tout
9. **CI/CD** : Intégrer les tests dès le début du projet
10. **Documentation** : Nommer clairement les tests (it('should allow user to checkout'))
11. **Parallélisme** : Utiliser l'exécution parallèle pour gagner du temps
12. **Vidéos** : Les garder en cas d'échec uniquement pour économiser l'espace