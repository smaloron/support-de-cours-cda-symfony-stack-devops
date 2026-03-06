# Logging et Monitoring en Production

## Objectifs pédagogiques

À l'issue de ce module, vous serez capable de :

- Comprendre l'importance du logging et du monitoring en production
- Implémenter un système de logging structuré avec Monolog dans Symfony
- Mettre en place un tracking des erreurs avec Sentry
- Déployer et configurer une stack ELK pour la centralisation des logs
- Créer des dashboards de monitoring avec Prometheus et Grafana
- Définir des alertes pertinentes pour réagir aux incidents
- Corréler les logs, métriques et traces pour investiguer efficacement

## Introduction : Pourquoi le logging et le monitoring sont essentiels

Imaginez que vous conduisez une voiture sans tableau de bord. Pas de compteur de vitesse, pas de jauge d'essence, pas de voyant moteur. Vous roulez à l'aveugle, sans savoir si tout va bien ou si un problème se prépare. C'est exactement ce qui se passe quand vous mettez une application en production sans logging ni monitoring.

En production, vos utilisateurs sont partout dans le monde, à toute heure. Quand quelque chose ne fonctionne pas, vous devez le savoir **avant** qu'ils ne vous appellent ou ne partent chez la concurrence. Le logging et le monitoring sont vos yeux et vos oreilles en production. Ils vous permettent de :

- **Détecter les problèmes** avant qu'ils n'impactent tous vos utilisateurs
- **Diagnostiquer rapidement** la cause d'une erreur
- **Comprendre le comportement** de votre application sous charge
- **Prouver** que votre application fonctionne correctement (ou pas)
- **Anticiper** les problèmes de performance ou de capacité

Pensez au logging comme à la boîte noire d'un avion : elle enregistre tout ce qui se passe pour pouvoir reconstituer les événements en cas d'incident. Le monitoring, lui, est comme les instruments de bord du pilote : ils donnent une vue en temps réel de l'état du système.

## Notions abordées et correspondance avec le REAC

| Notion | Description | Compétences REAC |
|--------|-------------|------------------|
| Logging structuré | Enregistrement formaté des événements applicatifs | C7 - Préparer et exécuter les plans de tests |
| Monolog | Bibliothèque de logging pour PHP/Symfony | C8 - Préparer et exécuter le déploiement |
| ELK Stack | Centralisation et analyse des logs | C8 - Préparer et exécuter le déploiement |
| Sentry | Tracking et monitoring des erreurs | C8 - Préparer et exécuter le déploiement |
| APM | Monitoring des performances applicatives | C8 - Préparer et exécuter le déploiement |
| Métriques et observabilité | Collecte de données pour la surveillance | C8 - Préparer et exécuter le déploiement |
| Alerting | Notification automatique des incidents | C8 - Préparer et exécuter le déploiement |

## 8.1 Introduction au logging

### L'histoire du développeur aveugle

Rappelez-vous votre première application mise en production. Un vendredi soir, vous recevez un appel : "L'application ne marche pas !". Vous vous connectez au serveur, mais comment savoir ce qui s'est passé ? Sans logs, c'est comme essayer de résoudre une enquête policière sans témoin, sans caméra, sans preuve.

Le logging est l'art d'enregistrer ce qui se passe dans votre application. Mais attention : logger, ce n'est pas simplement faire des `console.log()` partout ! C'est une discipline qui demande de la réflexion.

### Les niveaux de log : une question de gravité

Tout comme les alertes météo ont différents niveaux (vigilance jaune, orange, rouge), les logs ont des niveaux de gravité. Voici les principaux :

```plantuml
@startuml
!define LEVEL_WIDTH 200
skinparam rectangleBackgroundColor<<DEBUG>> LightBlue
skinparam rectangleBackgroundColor<<INFO>> LightGreen
skinparam rectangleBackgroundColor<<WARNING>> Yellow
skinparam rectangleBackgroundColor<<ERROR>> Orange
skinparam rectangleBackgroundColor<<CRITICAL>> Red

rectangle "DEBUG\nInformations détaillées pour le débogage" <<DEBUG>> as debug
rectangle "INFO\nÉvénements normaux intéressants" <<INFO>> as info
rectangle "WARNING\nAvertissements, situations anormales non bloquantes" <<WARNING>> as warning
rectangle "ERROR\nErreurs qui nécessitent attention" <<ERROR>> as error
rectangle "CRITICAL\nProblèmes graves nécessitant action immédiate" <<CRITICAL>> as critical

debug -down-> info
info -down-> warning
warning -down-> error
error -down-> critical
@enduml
```

### Structured logging vs unstructured logging

**Unstructured logging** (ce qu'il ne faut PAS faire) :

```php
// Logs non structurés - difficiles à analyser
error_log("User login failed");
error_log("Error in payment processing: " . $error);
```

**Structured logging** (la bonne pratique) :

```php
// Logs structurés - facilement analysables
$logger->error('User login failed', [
    'user_id' => $userId,
    'ip_address' => $request->getClientIp(),
    'attempt_number' => $attemptCount,
    'timestamp' => new \DateTime()
]);

$logger->error('Payment processing failed', [
    'order_id' => $orderId,
    'amount' => $amount,
    'error_code' => $error->getCode(),
    'error_message' => $error->getMessage(),
    'payment_method' => 'credit_card'
]);
```

Pourquoi le structured logging est-il meilleur ? Imaginez que vous cherchez tous les échecs de paiement pour un montant supérieur à 100€. Avec des logs structurés, vous pouvez filtrer facilement. Avec des logs non structurés, bonne chance pour extraire les montants des messages texte !

### Bonnes pratiques de logging

> Ne loggez pas tout, loggez l'essentiel !

Trop de logs tue le log. Si vous enregistrez chaque ligne de code exécutée, vous vous noyerez dans l'information. Voici quelques règles d'or :

1. **Loggez les événements métier importants** : création de compte, commande passée, paiement effectué
2. **Loggez toutes les erreurs** : exceptions, échecs d'appels API, timeouts
3. **Loggez les actions sensibles** : connexion, modification de droits, suppression de données
4. **Ne loggez JAMAIS de données sensibles** : mots de passe, numéros de carte bancaire, données personnelles non masquées

```php
// MAUVAIS : données sensibles en clair
$logger->info('User registered', [
    'email' => $email,
    'password' => $password,  // DANGER !
    'credit_card' => $card    // DANGER !
]);

// BON : données masquées ou omises
$logger->info('User registered', [
    'email' => $email,
    'password_hash' => '***',  // Masqué
    'registration_ip' => $ip,
    'user_agent' => $userAgent
]);
```

## 8.2 Monolog avec Symfony

### L'orchestre symphonique du logging

Monolog, c'est comme un chef d'orchestre pour vos logs. Il coordonne différents musiciens (handlers) qui jouent sur différents instruments (destinations) selon la partition (configuration). Un log peut être envoyé à la fois dans un fichier, vers Slack, et dans Sentry, tout ça grâce à Monolog.

### Installation et configuration de base

Monolog est déjà inclus avec Symfony, mais voyons comment le configurer :

```yaml
# config/packages/monolog.yaml
monolog:
    channels:
        # Canaux personnalisés pour organiser vos logs
        - deprecation
        - payment
        - security

when@dev:
    monolog:
        handlers:
            # En développement : tout dans des fichiers
            main:
                type: stream
                path: "%kernel.logs_dir%/%kernel.environment%.log"
                level: debug
                channels: ["!event"]
            
            console:
                type: console
                process_psr_3_messages: false
                channels: ["!event", "!doctrine"]

when@prod:
    monolog:
        handlers:
            # En production : stratégie différente
            main:
                type: fingers_crossed
                action_level: error
                handler: nested
                excluded_http_codes: [404, 405]
                buffer_size: 50
            
            nested:
                type: stream
                path: "%kernel.logs_dir%/%kernel.environment%.log"
                level: debug
                formatter: monolog.formatter.json
            
            # Logs critiques vers un fichier séparé
            critical:
                type: stream
                path: "%kernel.logs_dir%/critical.log"
                level: critical
                formatter: monolog.formatter.json
            
            # Notifications Slack pour les erreurs critiques
            slack:
                type: slack
                token: '%env(SLACK_WEBHOOK_URL)%'
                channel: '#alerts'
                level: critical
                bot_name: 'Production Bot'
```

### Les handlers : des destinations multiples

Pensez aux handlers comme à des portes de sortie pour vos logs. Chaque porte mène à une destination différente :

```plantuml
@startuml
skinparam componentStyle rectangle

component "Application" as app
component "StreamHandler\n(Fichier)" as stream
component "SlackHandler\n(Slack)" as slack
component "SentryHandler\n(Sentry)" as sentry
component "GelfHandler\n(Graylog)" as gelf

app --> stream : logs DEBUG+
app --> slack : logs CRITICAL
app --> sentry : logs ERROR+
app --> gelf : tous les logs
@enduml
```

### Channels : organiser vos logs par thématique

Les channels, c'est comme avoir différents cahiers pour différentes matières à l'école. Un pour les maths (paiements), un pour l'histoire (audit), un pour la chimie (sécurité).

```php
namespace App\Controller;

use Psr\Log\LoggerInterface;
use Symfony\Component\HttpFoundation\Response;

class PaymentController
{
    public function __construct(
        // Logger principal
        private LoggerInterface $logger,
        // Logger spécifique au canal "payment"
        private LoggerInterface $paymentLogger
    ) {}
    
    public function processPayment(int $orderId): Response
    {
        // Log général
        $this->logger->info('Payment process started', [
            'order_id' => $orderId
        ]);
        
        try {
            // Logique de paiement
            $result = $this->paymentService->charge($orderId);
            
            // Log métier dans le canal payment
            $this->paymentLogger->info('Payment successful', [
                'order_id' => $orderId,
                'amount' => $result->getAmount(),
                'transaction_id' => $result->getTransactionId(),
                'payment_method' => $result->getMethod()
            ]);
            
            return new Response('Payment processed');
            
        } catch (\Exception $e) {
            // Log d'erreur avec contexte complet
            $this->paymentLogger->error('Payment failed', [
                'order_id' => $orderId,
                'error' => $e->getMessage(),
                'error_code' => $e->getCode(),
                'trace' => $e->getTraceAsString()
            ]);
            
            throw $e;
        }
    }
}
```

Pour injecter un logger spécifique à un canal :

```yaml
# config/services.yaml
services:
    # Configuration automatique
    _defaults:
        autowire: true
        autoconfigure: true

    # Logger pour le canal payment
    App\Controller\PaymentController:
        arguments:
            $paymentLogger: '@monolog.logger.payment'
```

### Processors : enrichir vos logs automatiquement

Les processors ajoutent automatiquement des informations à tous vos logs. C'est comme avoir un assistant qui note toujours la date, l'heure et la météo à côté de chaque entrée de votre journal.

```php
namespace App\Logging;

use Monolog\LogRecord;
use Monolog\Processor\ProcessorInterface;
use Symfony\Component\Security\Core\Security;

/**
 * Processeur qui ajoute automatiquement l'utilisateur courant
 * à tous les logs
 */
class UserProcessor implements ProcessorInterface
{
    public function __construct(private Security $security)
    {
    }
    
    public function __invoke(LogRecord $record): LogRecord
    {
        $user = $this->security->getUser();
        
        if ($user) {
            $record->extra['user'] = [
                'id' => $user->getId(),
                'email' => $user->getEmail(),
                'roles' => $user->getRoles()
            ];
        }
        
        return $record;
    }
}
```

```yaml
# config/services.yaml
services:
    App\Logging\UserProcessor:
        tags:
            - { name: monolog.processor }
```

### Formatters : personnaliser le format de sortie

Les formatters transforment vos logs en différents formats. JSON est particulièrement utile pour les outils d'analyse.

```php
namespace App\Logging;

use Monolog\Formatter\JsonFormatter;
use Monolog\LogRecord;

/**
 * Formatter personnalisé qui ajoute un timestamp ISO 8601
 * et structure les logs pour Elasticsearch
 */
class ElasticsearchFormatter extends JsonFormatter
{
    public function format(LogRecord $record): string
    {
        // Restructuration pour Elasticsearch
        $formatted = [
            '@timestamp' => $record->datetime->format('c'),
            'level' => $record->level->getName(),
            'message' => $record->message,
            'context' => $record->context,
            'extra' => $record->extra,
            'channel' => $record->channel
        ];
        
        return $this->toJson($formatted) . "\n";
    }
}
```

### Exemple complet : système de logging robuste

Voici un exemple réel d'utilisation dans un service :

```php
namespace App\Service;

use Psr\Log\LoggerInterface;

class OrderService
{
    public function __construct(
        private LoggerInterface $logger,
        private PaymentService $paymentService,
        private InventoryService $inventoryService,
        private NotificationService $notificationService
    ) {}
    
    public function createOrder(array $items, User $user): Order
    {
        // Log de début avec contexte
        $this->logger->info('Starting order creation', [
            'user_id' => $user->getId(),
            'items_count' => count($items),
            'total_amount' => $this->calculateTotal($items)
        ]);
        
        try {
            // Vérification du stock
            $this->logger->debug('Checking inventory');
            $this->inventoryService->reserve($items);
            
            // Création de la commande
            $order = new Order();
            $order->setUser($user);
            $order->setItems($items);
            
            // Traitement du paiement
            $this->logger->info('Processing payment', [
                'order_id' => $order->getId(),
                'amount' => $order->getTotal()
            ]);
            
            $payment = $this->paymentService->charge(
                $order->getTotal(),
                $user->getPaymentMethod()
            );
            
            $order->setPayment($payment);
            
            // Envoi de la notification
            $this->logger->debug('Sending confirmation email');
            $this->notificationService->sendOrderConfirmation($order);
            
            // Log de succès
            $this->logger->info('Order created successfully', [
                'order_id' => $order->getId(),
                'user_id' => $user->getId(),
                'amount' => $order->getTotal(),
                'payment_id' => $payment->getId()
            ]);
            
            return $order;
            
        } catch (InsufficientStockException $e) {
            // Erreur métier - WARNING car pas critique
            $this->logger->warning('Insufficient stock for order', [
                'user_id' => $user->getId(),
                'items' => $items,
                'error' => $e->getMessage()
            ]);
            
            throw $e;
            
        } catch (PaymentException $e) {
            // Échec de paiement - ERROR
            $this->logger->error('Payment failed', [
                'user_id' => $user->getId(),
                'order_id' => $order->getId() ?? null,
                'amount' => $order->getTotal(),
                'error_code' => $e->getCode(),
                'error_message' => $e->getMessage()
            ]);
            
            // Libération du stock
            $this->inventoryService->release($items);
            
            throw $e;
            
        } catch (\Exception $e) {
            // Erreur inattendue - CRITICAL
            $this->logger->critical('Unexpected error during order creation', [
                'user_id' => $user->getId(),
                'error' => $e->getMessage(),
                'trace' => $e->getTraceAsString()
            ]);
            
            throw $e;
        }
    }
}
```

## 8.3 Logging côté React

### Pourquoi logger côté frontend ?

Vous pensez peut-être : "Le frontend, c'est juste de l'affichage, pas besoin de logs". Erreur ! Les bugs frontend peuvent être les plus difficiles à diagnostiquer. L'utilisateur voit une erreur, mais vous, vous ne voyez rien sur le serveur. Le logging frontend est votre filet de sécurité.

### Console et logging en production

En développement, `console.log()` est votre ami. Mais en production, c'est plus compliqué :

```javascript
// utils/logger.js

/**
 * Logger personnalisé qui adapte son comportement selon l'environnement
 */
class Logger {
    constructor() {
        this.isDevelopment = process.env.NODE_ENV === 'development';
        this.isProduction = process.env.NODE_ENV === 'production';
    }
    
    /**
     * Log de débogage - uniquement en développement
     */
    debug(message, context = {}) {
        if (this.isDevelopment) {
            console.log('[DEBUG]', message, context);
        }
    }
    
    /**
     * Information - en développement dans la console,
     * en production envoyé au backend
     */
    info(message, context = {}) {
        if (this.isDevelopment) {
            console.info('[INFO]', message, context);
        } else {
            this.sendToBackend('info', message, context);
        }
    }
    
    /**
     * Avertissement - toujours enregistré
     */
    warn(message, context = {}) {
        console.warn('[WARN]', message, context);
        
        if (this.isProduction) {
            this.sendToBackend('warning', message, context);
        }
    }
    
    /**
     * Erreur - toujours enregistrée et envoyée au backend
     */
    error(message, error = null, context = {}) {
        console.error('[ERROR]', message, error, context);
        
        const errorContext = {
            ...context,
            message: message,
            stack: error?.stack,
            name: error?.name,
            url: window.location.href,
            userAgent: navigator.userAgent,
            timestamp: new Date().toISOString()
        };
        
        if (this.isProduction) {
            this.sendToBackend('error', message, errorContext);
        }
    }
    
    /**
     * Envoi des logs au backend
     */
    async sendToBackend(level, message, context) {
        try {
            await fetch('/api/logs', {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json',
                },
                body: JSON.stringify({
                    level,
                    message,
                    context,
                    timestamp: new Date().toISOString()
                })
            });
        } catch (e) {
            // Si l'envoi échoue, on ne veut pas créer une boucle infinie
            console.error('Failed to send log to backend:', e);
        }
    }
}

export const logger = new Logger();
```

### Utilisation dans les composants React

```javascript
// components/ProductList.jsx
import { useEffect, useState } from 'react';
import { logger } from '../utils/logger';

export function ProductList() {
    const [products, setProducts] = useState([]);
    const [loading, setLoading] = useState(true);
    
    useEffect(() => {
        logger.debug('ProductList component mounted');
        loadProducts();
        
        return () => {
            logger.debug('ProductList component unmounted');
        };
    }, []);
    
    const loadProducts = async () => {
        try {
            logger.info('Loading products');
            
            const response = await fetch('/api/products');
            
            if (!response.ok) {
                throw new Error(`HTTP error! status: ${response.status}`);
            }
            
            const data = await response.json();
            
            setProducts(data);
            setLoading(false);
            
            logger.info('Products loaded successfully', {
                count: data.length
            });
            
        } catch (error) {
            logger.error('Failed to load products', error, {
                component: 'ProductList',
                action: 'loadProducts'
            });
            
            setLoading(false);
        }
    };
    
    const handleAddToCart = (productId) => {
        logger.info('Product added to cart', {
            productId,
            component: 'ProductList'
        });
        
        // Logique d'ajout au panier
    };
    
    if (loading) {
        return <div>Loading...</div>;
    }
    
    return (
        <div className="product-list">
            {products.map(product => (
                <ProductCard 
                    key={product.id}
                    product={product}
                    onAddToCart={handleAddToCart}
                />
            ))}
        </div>
    );
}
```

### Error Boundary avec logging

Les Error Boundaries React permettent de capturer les erreurs des composants enfants :

```javascript
// components/ErrorBoundary.jsx
import React from 'react';
import { logger } from '../utils/logger';

export class ErrorBoundary extends React.Component {
    constructor(props) {
        super(props);
        this.state = { hasError: false, error: null };
    }
    
    static getDerivedStateFromError(error) {
        return { hasError: true, error };
    }
    
    componentDidCatch(error, errorInfo) {
        // Log de l'erreur avec le contexte complet
        logger.error('React Error Boundary caught an error', error, {
            componentStack: errorInfo.componentStack,
            errorBoundary: this.props.name || 'unnamed'
        });
    }
    
    render() {
        if (this.state.hasError) {
            return (
                <div className="error-fallback">
                    <h2>Oups, quelque chose s'est mal passé</h2>
                    <p>
                        Nous avons été notifiés de l'erreur 
                        et allons la corriger rapidement.
                    </p>
                    <button 
                        onClick={() => window.location.reload()}
                    >
                        Recharger la page
                    </button>
                </div>
            );
        }
        
        return this.props.children;
    }
}

// Utilisation
function App() {
    return (
        <ErrorBoundary name="App">
            <Header />
            <ErrorBoundary name="MainContent">
                <MainContent />
            </ErrorBoundary>
            <Footer />
        </ErrorBoundary>
    );
}
```

### Endpoint backend pour recevoir les logs

```php
namespace App\Controller\Api;

use Psr\Log\LoggerInterface;
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\Routing\Annotation\Route;

class LogController
{
    #[Route('/api/logs', methods: ['POST'])]
    public function log(
        Request $request, 
        LoggerInterface $logger
    ): JsonResponse {
        $data = json_decode($request->getContent(), true);
        
        $level = $data['level'] ?? 'info';
        $message = $data['message'] ?? 'Frontend log';
        $context = $data['context'] ?? [];
        
        // Enrichissement avec des données serveur
        $context['client_ip'] = $request->getClientIp();
        $context['user_agent'] = $request->headers->get('User-Agent');
        $context['source'] = 'frontend';
        
        // Log selon le niveau
        match($level) {
            'debug' => $logger->debug($message, $context),
            'info' => $logger->info($message, $context),
            'warning' => $logger->warning($message, $context),
            'error' => $logger->error($message, $context),
            default => $logger->info($message, $context)
        };
        
        return new JsonResponse(['status' => 'ok']);
    }
}
```

## 8.4 ELK Stack (Elasticsearch, Logstash, Kibana)

### L'analogie de la bibliothèque géante

Imaginez une bibliothèque avec des millions de livres (vos logs) éparpillés dans un désordre total. Impossible de trouver quoi que ce soit ! ELK, c'est comme avoir :

- **Logstash** : le bibliothécaire qui récupère les livres, les nettoie, les organise
- **Elasticsearch** : le système de classement ultra-rapide qui indexe tout
- **Kibana** : le moteur de recherche et les écrans tactiles qui vous permettent de tout retrouver en un clin d'œil

```plantuml
@startuml
!define RECTANGLE class

skinparam componentStyle rectangle

component "Application\nSymfony/React" as app
component "Filebeat" as filebeat
component "Logstash" as logstash
database "Elasticsearch" as elastic
component "Kibana" as kibana
actor "Développeur" as dev

app --> filebeat : Logs fichiers
filebeat --> logstash : Forward logs
logstash --> elastic : Index logs
elastic --> kibana : Query logs
dev --> kibana : Visualise & Recherche

note right of logstash
  Parsing, filtrage,
  enrichissement
end note

note right of elastic
  Stockage et
  indexation rapide
end note
@enduml
```

### Architecture ELK

Voici un fichier Docker Compose pour déployer la stack complète :

```yaml
# docker-compose.elk.yml
version: '3.8'

services:
    # Elasticsearch : moteur de recherche et stockage
    elasticsearch:
        image: docker.elastic.co/elasticsearch/elasticsearch:8.11.0
        container_name: elasticsearch
        environment:
            - discovery.type=single-node
            - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
            - xpack.security.enabled=false
        ports:
            - "9200:9200"
            - "9300:9300"
        volumes:
            - elasticsearch_data:/usr/share/elasticsearch/data
        networks:
            - elk

    # Logstash : traitement des logs
    logstash:
        image: docker.elastic.co/logstash/logstash:8.11.0
        container_name: logstash
        volumes:
            - ./logstash/config/logstash.yml:/usr/share/logstash/config/logstash.yml
            - ./logstash/pipeline:/usr/share/logstash/pipeline
        ports:
            - "5044:5044"  # Beats
            - "5000:5000"  # TCP input
            - "9600:9600"  # Monitoring
        environment:
            - "LS_JAVA_OPTS=-Xms256m -Xmx256m"
        networks:
            - elk
        depends_on:
            - elasticsearch

    # Kibana : interface de visualisation
    kibana:
        image: docker.elastic.co/kibana/kibana:8.11.0
        container_name: kibana
        ports:
            - "5601:5601"
        environment:
            - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
        networks:
            - elk
        depends_on:
            - elasticsearch

    # Filebeat : collecte des logs fichiers
    filebeat:
        image: docker.elastic.co/beats/filebeat:8.11.0
        container_name: filebeat
        user: root
        volumes:
            - ./filebeat/filebeat.yml:/usr/share/filebeat/filebeat.yml
            - ./var/log:/var/log:ro  # Logs de l'application
            - filebeat_data:/usr/share/filebeat/data
        networks:
            - elk
        depends_on:
            - logstash

volumes:
    elasticsearch_data:
    filebeat_data:

networks:
    elk:
        driver: bridge
```

### Configuration Logstash

Le pipeline Logstash définit comment traiter les logs :

```ruby
# logstash/pipeline/symfony.conf

# INPUT : d'où viennent les logs
input {
    # Depuis Filebeat
    beats {
        port => 5044
    }
    
    # Ou directement en TCP
    tcp {
        port => 5000
        codec => json
    }
}

# FILTER : transformation et enrichissement
filter {
    # Si c'est un log JSON Symfony
    if [type] == "symfony" {
        # Parse le JSON
        json {
            source => "message"
        }
        
        # Extraction du niveau de log
        mutate {
            add_field => { 
                "log_level" => "%{[context][level]}" 
            }
        }
        
        # Si c'est une erreur, on extrait la stack trace
        if [context][exception] {
            mutate {
                add_field => {
                    "exception_class" => "%{[context][exception][class]}"
                    "exception_message" => "%{[context][exception][message]}"
                }
            }
        }
        
        # Ajout d'un timestamp parsé
        date {
            match => [ "timestamp", "ISO8601" ]
            target => "@timestamp"
        }
        
        # Enrichissement géographique de l'IP
        if [context][ip] {
            geoip {
                source => "[context][ip]"
                target => "geoip"
            }
        }
    }
    
    # Logs React/Frontend
    if [type] == "frontend" {
        json {
            source => "message"
        }
        
        # Parse du User-Agent pour extraire le navigateur
        useragent {
            source => "[context][userAgent]"
            target => "user_agent"
        }
    }
}

# OUTPUT : où envoyer les logs traités
output {
    # Vers Elasticsearch
    elasticsearch {
        hosts => ["elasticsearch:9200"]
        # Index par jour et par type
        index => "%{type}-%{+YYYY.MM.dd}"
    }
    
    # Aussi dans la console pour le debug
    stdout {
        codec => rubydebug
    }
}
```

### Configuration Filebeat

Filebeat collecte les logs des fichiers et les envoie à Logstash :

```yaml
# filebeat/filebeat.yml
filebeat.inputs:
    # Logs Symfony
    - type: log
      enabled: true
      paths:
          - /var/log/symfony/prod.log
      fields:
          type: symfony
      fields_under_root: true
      json.keys_under_root: true
      json.add_error_key: true
    
    # Logs Nginx
    - type: log
      enabled: true
      paths:
          - /var/log/nginx/access.log
      fields:
          type: nginx
      fields_under_root: true

# Sortie vers Logstash
output.logstash:
    hosts: ["logstash:5044"]

# Ou directement vers Elasticsearch (plus simple mais moins flexible)
# output.elasticsearch:
#     hosts: ["elasticsearch:9200"]
#     index: "symfony-%{+yyyy.MM.dd}"

# Logging de Filebeat lui-même
logging.level: info
logging.to_files: true
logging.files:
    path: /var/log/filebeat
    name: filebeat
    keepfiles: 7
```

### Création de dashboards Kibana

Une fois les logs dans Elasticsearch, Kibana permet de créer des visualisations :

> **Astuce** : Accédez à Kibana sur `http://localhost:5601`

Voici comment créer un dashboard de monitoring :

1. **Découverte des données** : Menu "Discover" pour explorer vos logs
2. **Création d'index pattern** : `symfony-*` pour tous les index Symfony
3. **Création de visualisations** :

```javascript
// Exemple de requête Kibana pour les erreurs par heure
{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "log_level": "error"
          }
        },
        {
          "range": {
            "@timestamp": {
              "gte": "now-24h",
              "lte": "now"
            }
          }
        }
      ]
    }
  },
  "aggs": {
    "errors_over_time": {
      "date_histogram": {
        "field": "@timestamp",
        "interval": "1h"
      }
    }
  }
}
```

### Alertes avec Kibana

Vous pouvez créer des alertes pour être notifié des anomalies :

```yaml
# Exemple de règle d'alerte (Kibana alerting)
name: "Too many errors"
alert_type: "logs.alert.document.count"
params:
    count:
        comparator: ">"
        value: 100
    timeSize: 5
    timeUnit: "m"
    criteria:
        - field: "log_level"
          comparator: "eq"
          value: "error"
actions:
    - id: "slack-alert"
      group: "default"
      params:
          message: "Plus de 100 erreurs en 5 minutes !"
```

## 8.5 Alternative : Graylog

### Graylog vs ELK : le match

Graylog est une alternative à ELK, souvent considérée comme plus simple à mettre en place :

| Critère | ELK | Graylog |
|---------|-----|---------|
| Complexité | Plus complexe (3 composants) | Plus simple (1 composant principal) |
| Performances | Excellent avec gros volumes | Bon pour volumes moyens |
| Interface | Kibana (puissant mais complexe) | Interface intuitive |
| Coût | Gratuit (version open source) | Gratuit (version open source) |
| Communauté | Très large | Moyenne |

### Installation avec Docker

```yaml
# docker-compose.graylog.yml
version: '3.8'

services:
    # MongoDB pour les métadonnées
    mongo:
        image: mongo:6.0
        volumes:
            - mongo_data:/data/db
        networks:
            - graylog

    # Elasticsearch pour le stockage des logs
    elasticsearch:
        image: docker.elastic.co/elasticsearch/elasticsearch:7.17.0
        environment:
            - http.host=0.0.0.0
            - discovery.type=single-node
            - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
        volumes:
            - es_data:/usr/share/elasticsearch/data
        networks:
            - graylog

    # Graylog server
    graylog:
        image: graylog/graylog:5.2
        environment:
            # Mot de passe admin (SHA2 de "admin")
            - GRAYLOG_PASSWORD_SECRET=somepasswordpepper
            - GRAYLOG_ROOT_PASSWORD_SHA2=8c6976e5b5410415bde908bd4dee15dfb167a9c873fc4bb8a81f6f2ab448a918
            - GRAYLOG_HTTP_EXTERNAL_URI=http://127.0.0.1:9000/
        entrypoint: /usr/bin/tini -- wait-for-it elasticsearch:9200 -- /docker-entrypoint.sh
        networks:
            - graylog
        depends_on:
            - mongo
            - elasticsearch
        ports:
            # Interface web
            - 9000:9000
            # Syslog TCP
            - 1514:1514
            # GELF TCP
            - 12201:12201
            # GELF UDP
            - 12201:12201/udp
        volumes:
            - graylog_data:/usr/share/graylog/data

volumes:
    mongo_data:
    es_data:
    graylog_data:

networks:
    graylog:
        driver: bridge
```

### Configuration Symfony avec Graylog

```yaml
# config/packages/monolog.yaml
when@prod:
    monolog:
        handlers:
            graylog:
                type: gelf
                publisher:
                    hostname: graylog
                    port: 12201
                formatter: monolog.formatter.gelf_message
                level: debug
```

### Création de Streams dans Graylog

Les streams permettent de router les logs selon des règles :

```json
{
    "title": "Erreurs de paiement",
    "description": "Tous les logs liés aux échecs de paiement",
    "rules": [
        {
            "field": "channel",
            "type": 1,
            "value": "payment"
        },
        {
            "field": "level",
            "type": 6,
            "value": 3
        }
    ]
}
```

## 8.6 Sentry : error tracking

### Sentry, le garde du corps de votre application

Sentry est spécialisé dans le tracking d'erreurs. C'est comme avoir un garde du corps qui vous alerte dès qu'un problème survient, avec tous les détails pour le résoudre.

```plantuml
@startuml
actor "Utilisateur" as user
component "Application" as app
component "Sentry SDK" as sdk
cloud "Sentry.io" as sentry
actor "Développeur" as dev

user -> app : Action
app -> sdk : Exception levée
sdk -> sentry : Envoi erreur enrichie
sentry -> dev : Notification (email/Slack)
dev -> sentry : Investigation

note right of sdk
  - Stack trace
  - Breadcrumbs
  - Contexte utilisateur
  - Variables locales
end note
@enduml
```

### Installation et configuration Symfony

```bash
composer require sentry/sentry-symfony
```

```yaml
# config/packages/sentry.yaml
sentry:
    dsn: '%env(SENTRY_DSN)%'
    
    # Environnement (dev, staging, prod)
    environment: '%kernel.environment%'
    
    # Release pour tracker les versions
    release: '%env(APP_VERSION)%'
    
    options:
        # Taux d'échantillonnage (1.0 = 100%)
        traces_sample_rate: 1.0
        
        # Profiling des performances
        profiles_sample_rate: 0.1
        
        # Exclusion de certaines exceptions
        excluded_exceptions:
            - Symfony\Component\HttpKernel\Exception\NotFoundHttpException
            - Symfony\Component\Security\Core\Exception\AccessDeniedException
        
        # Tags automatiques
        tags:
            application: 'my-app'
        
        # Callback pour filtrer les données sensibles
        before_send: 'App\Sentry\BeforeSendCallback'
```

### Callback pour anonymiser les données sensibles

```php
namespace App\Sentry;

use Sentry\Event;
use Sentry\EventHint;

class BeforeSendCallback
{
    /**
     * Filtre les données sensibles avant l'envoi à Sentry
     */
    public function __invoke(Event $event, EventHint $hint): ?Event
    {
        // Anonymisation des emails
        if ($event->getUser()) {
            $user = $event->getUser();
            $user->setEmail($this->anonymizeEmail($user->getEmail()));
        }
        
        // Suppression des mots de passe des breadcrumbs
        $breadcrumbs = $event->getBreadcrumbs();
        foreach ($breadcrumbs as $breadcrumb) {
            $data = $breadcrumb->getMetadata();
            if (isset($data['password'])) {
                $data['password'] = '[FILTERED]';
                $breadcrumb->setMetadata($data);
            }
        }
        
        return $event;
    }
    
    private function anonymizeEmail(?string $email): ?string
    {
        if (!$email) {
            return null;
        }
        
        // exemple@domaine.com -> e***e@d***e.com
        [$local, $domain] = explode('@', $email);
        $local = substr($local, 0, 1) . 
                 '***' . 
                 substr($local, -1);
        
        [$domainName, $tld] = explode('.', $domain);
        $domain = substr($domainName, 0, 1) . 
                  '***' . 
                  substr($domainName, -1) . 
                  '.' . $tld;
        
        return $local . '@' . $domain;
    }
}
```

### Utilisation dans le code

```php
namespace App\Controller;

use Sentry\State\Scope;
use function Sentry\captureException;
use function Sentry\captureMessage;
use function Sentry\configureScope;

class OrderController
{
    public function process(int $orderId): Response
    {
        // Configuration du contexte Sentry pour cette requête
        configureScope(function (Scope $scope) use ($orderId): void {
            $scope->setTag('order_id', $orderId);
            $scope->setContext('order', [
                'id' => $orderId,
                'status' => 'processing'
            ]);
        });
        
        try {
            // Logique métier
            $order = $this->orderService->process($orderId);
            
            // Message informatif (pas une erreur)
            captureMessage('Large order processed', [
                'level' => 'info',
                'extra' => [
                    'order_id' => $orderId,
                    'amount' => $order->getAmount()
                ]
            ]);
            
        } catch (\Exception $e) {
            // Capture de l'exception avec contexte
            captureException($e);
            
            // Ou capture avec contexte additionnel
            configureScope(function (Scope $scope) use ($e): void {
                $scope->setLevel('fatal');
                $scope->setExtra('additional_info', 'Critical error');
            });
            
            throw $e;
        }
        
        return new Response('OK');
    }
}
```

### Installation côté React

```bash
npm install @sentry/react
```

```javascript
// src/index.jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import * as Sentry from '@sentry/react';
import App from './App';

// Initialisation de Sentry
Sentry.init({
    dsn: process.env.REACT_APP_SENTRY_DSN,
    environment: process.env.NODE_ENV,
    
    // Intégrations React
    integrations: [
        // Routing avec React Router
        new Sentry.BrowserTracing({
            routingInstrumentation: Sentry.reactRouterV6Instrumentation(
                React.useEffect,
                useLocation,
                useNavigationType,
                createRoutesFromChildren,
                matchRoutes
            ),
        }),
        // Profiling des composants React
        new Sentry.Replay({
            maskAllText: true,
            blockAllMedia: true,
        }),
    ],
    
    // Performance monitoring
    tracesSampleRate: 1.0,
    
    // Session replay
    replaysSessionSampleRate: 0.1,
    replaysOnErrorSampleRate: 1.0,
    
    // Filtrage des erreurs
    beforeSend(event, hint) {
        // Ne pas envoyer les erreurs de développement
        if (process.env.NODE_ENV === 'development') {
            return null;
        }
        
        // Filtrer certains types d'erreurs
        if (event.exception) {
            const error = hint.originalException;
            if (error && error.message.includes('ResizeObserver')) {
                return null; // Erreur bénigne du navigateur
            }
        }
        
        return event;
    }
});

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
    <React.StrictMode>
        <Sentry.ErrorBoundary 
            fallback={<ErrorFallback />}
            showDialog
        >
            <App />
        </Sentry.ErrorBoundary>
    </React.StrictMode>
);
```

### Breadcrumbs : le fil d'Ariane

Les breadcrumbs sont comme les miettes de pain du Petit Poucet : ils vous montrent le chemin parcouru avant l'erreur.

```javascript
// utils/analytics.js
import * as Sentry from '@sentry/react';

export function trackUserAction(action, data) {
    // Ajout d'un breadcrumb manuel
    Sentry.addBreadcrumb({
        category: 'user-action',
        message: action,
        data: data,
        level: 'info'
    });
}

// Utilisation
function ProductPage({ productId }) {
    useEffect(() => {
        trackUserAction('View product', { productId });
    }, [productId]);
    
    const handleAddToCart = () => {
        trackUserAction('Add to cart', { productId });
        // Logique d'ajout
    };
}
```

### Source maps pour le debugging

Les source maps permettent de voir le code original (TypeScript, JSX) au lieu du code compilé :

```javascript
// vite.config.js ou webpack.config.js
import { sentryVitePlugin } from "@sentry/vite-plugin";

export default {
    build: {
        sourcemap: true,
    },
    plugins: [
        sentryVitePlugin({
            org: "your-org",
            project: "your-project",
            authToken: process.env.SENTRY_AUTH_TOKEN,
        }),
    ],
};
```

## 8.7 Monitoring applicatif (APM)

### APM : les instruments de bord de votre application

Application Performance Monitoring (APM), c'est comme avoir le tableau de bord complet d'une voiture de course : vitesse, température moteur, consommation, pression des pneus. Tout pour optimiser les performances.

```plantuml
@startuml
skinparam componentStyle rectangle

component "Application" as app
component "APM Agent" as agent
database "APM Server" as server
component "Dashboard" as dash
actor "Ops Team" as ops

app -> agent : Métriques automatiques
agent -> server : Envoi périodique
server -> dash : Visualisation
ops -> dash : Monitoring

note right of agent
  - Temps de réponse
  - Requêtes DB
  - Appels externes
  - Utilisation CPU/RAM
end note
@enduml
```

### Solutions APM populaires

1. **Elastic APM** (intégré à la stack ELK)
2. **New Relic**
3. **Datadog**
4. **AppDynamics**

### Exemple avec Elastic APM

```yaml
# docker-compose.apm.yml
version: '3.8'

services:
    apm-server:
        image: docker.elastic.co/apm/apm-server:8.11.0
        ports:
            - "8200:8200"
        environment:
            - output.elasticsearch.hosts=["elasticsearch:9200"]
        networks:
            - elk
        depends_on:
            - elasticsearch
```

```yaml
# config/packages/elastic_apm.yaml
elastic_apm:
    app_name: 'my-symfony-app'
    app_version: '1.0.0'
    server_url: 'http://apm-server:8200'
    secret_token: '%env(ELASTIC_APM_SECRET_TOKEN)%'
    
    # Transactions à tracker
    transactions:
        sample_rate: 1.0
    
    # Capture des erreurs
    capture_errors: true
    
    # Distributed tracing
    distributed_tracing:
        enabled: true
```

### Métriques business personnalisées

Au-delà des métriques techniques, vous pouvez tracker des métriques métier :

```php
namespace App\Service;

use Elastic\Apm\ElasticApm;

class OrderService
{
    public function createOrder(array $items): Order
    {
        // Création d'une transaction APM personnalisée
        $transaction = ElasticApm::getCurrentTransaction();
        $transaction->setName('CreateOrder');
        $transaction->setType('business');
        
        // Ajout de labels métier
        $transaction->context()->setLabel('order_value', $this->calculateTotal($items));
        $transaction->context()->setLabel('items_count', count($items));
        
        // Span pour mesurer une partie spécifique
        $span = $transaction->beginCurrentSpan(
            'payment_processing',
            'payment'
        );
        
        try {
            $payment = $this->processPayment($items);
            $span->setLabel('payment_method', $payment->getMethod());
        } finally {
            $span->end();
        }
        
        return $order;
    }
}
```

## 8.8 Métriques et observabilité

### Les Golden Signals

Google a défini 4 "Golden Signals" pour monitorer un système :

```plantuml
@startuml
skinparam rectangleBackgroundColor LightBlue

rectangle "LATENCY\nCombien de temps ?" as latency
rectangle "TRAFFIC\nCombien de requêtes ?" as traffic
rectangle "ERRORS\nCombien d'échecs ?" as errors
rectangle "SATURATION\nQuelle capacité restante ?" as saturation

latency -[hidden]-> traffic
traffic -[hidden]-> errors
errors -[hidden]-> saturation
@enduml
```

### Prometheus : la collecte de métriques

Prometheus est l'outil de référence pour collecter des métriques :

```yaml
# docker-compose.monitoring.yml
version: '3.8'

services:
    prometheus:
        image: prom/prometheus:latest
        ports:
            - "9090:9090"
        volumes:
            - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
            - prometheus_data:/prometheus
        command:
            - '--config.file=/etc/prometheus/prometheus.yml'
            - '--storage.tsdb.path=/prometheus'
        networks:
            - monitoring

    grafana:
        image: grafana/grafana:latest
        ports:
            - "3000:3000"
        environment:
            - GF_SECURITY_ADMIN_PASSWORD=admin
        volumes:
            - grafana_data:/var/lib/grafana
            - ./grafana/dashboards:/etc/grafana/provisioning/dashboards
            - ./grafana/datasources:/etc/grafana/provisioning/datasources
        networks:
            - monitoring
        depends_on:
            - prometheus

    # Node exporter pour les métriques système
    node-exporter:
        image: prom/node-exporter:latest
        ports:
            - "9100:9100"
        networks:
            - monitoring

volumes:
    prometheus_data:
    grafana_data:

networks:
    monitoring:
        driver: bridge
```

### Configuration Prometheus

```yaml
# prometheus/prometheus.yml
global:
    scrape_interval: 15s
    evaluation_interval: 15s

# Règles d'alerting
rule_files:
    - 'alerts.yml'

scrape_configs:
    # Métriques de Prometheus lui-même
    - job_name: 'prometheus'
      static_configs:
          - targets: ['localhost:9090']
    
    # Métriques système (node-exporter)
    - job_name: 'node'
      static_configs:
          - targets: ['node-exporter:9100']
    
    # Métriques de l'application Symfony
    - job_name: 'symfony'
      static_configs:
          - targets: ['app:9091']
      metrics_path: '/metrics'
```

### Exposition de métriques dans Symfony

```bash
composer require artprima/prometheus-metrics-bundle
```

```yaml
# config/packages/prometheus_metrics.yaml
artprima_prometheus_metrics:
    namespace: app
    
    # Métriques par défaut
    default_metrics_enabled: true
    
    # Métriques personnalisées
    metrics:
        orders_total:
            type: counter
            help: 'Total number of orders'
            labels: ['status']
        
        order_value:
            type: histogram
            help: 'Order value distribution'
            buckets: [10, 50, 100, 500, 1000]
        
        active_users:
            type: gauge
            help: 'Number of active users'
```

### Utilisation dans le code {id="utilisation-dans-le-code_1"}

```php
namespace App\Service;

use Artprima\PrometheusMetricsBundle\Metrics\MetricsCollectorInterface;

class OrderService
{
    public function __construct(
        private MetricsCollectorInterface $metricsCollector
    ) {}
    
    public function createOrder(array $items): Order
    {
        $order = new Order();
        // ... création de la commande
        
        // Incrémentation du compteur
        $this->metricsCollector
            ->getCounter('orders_total')
            ->inc(['status' => 'created']);
        
        // Enregistrement de la valeur
        $this->metricsCollector
            ->getHistogram('order_value')
            ->observe($order->getTotal());
        
        return $order;
    }
    
    public function updateActiveUsers(int $count): void
    {
        $this->metricsCollector
            ->getGauge('active_users')
            ->set($count);
    }
}
```

### Dashboards Grafana

Grafana permet de visualiser les métriques Prometheus. Voici un exemple de configuration de datasource :

```yaml
# grafana/datasources/prometheus.yml
apiVersion: 1

datasources:
    - name: Prometheus
      type: prometheus
      access: proxy
      url: http://prometheus:9090
      isDefault: true
```

Exemple de requête Grafana pour visualiser le nombre de requêtes par seconde :

```promql
# Taux de requêtes par seconde sur 5 minutes
rate(http_requests_total[5m])

# Latence P95 des requêtes
histogram_quantile(0.95, 
  rate(http_request_duration_seconds_bucket[5m])
)

# Taux d'erreurs
sum(rate(http_requests_total{status=~"5.."}[5m])) 
/ 
sum(rate(http_requests_total[5m]))
```

## 8.9 Alerting

### L'art de bien alerter

Imaginez un détecteur de fumée qui sonne toutes les 5 minutes, même quand tout va bien. Au bout d'un moment, vous l'ignorez ou vous l'éteignez. C'est le danger d'un mauvais système d'alerting : trop d'alertes = fatigue d'alerte = alertes ignorées.

### Règles d'alerting avec Prometheus

```yaml
# prometheus/alerts.yml
groups:
    - name: app_alerts
      interval: 30s
      rules:
          # Taux d'erreur trop élevé
          - alert: HighErrorRate
            expr: |
                sum(rate(http_requests_total{status=~"5.."}[5m])) 
                / 
                sum(rate(http_requests_total[5m])) > 0.05
            for: 5m
            labels:
                severity: critical
            annotations:
                summary: "Taux d'erreur élevé ({{ $value }})"
                description: "Plus de 5% des requêtes échouent depuis 5 minutes"
          
          # Latence trop élevée
          - alert: HighLatency
            expr: |
                histogram_quantile(0.95, 
                  rate(http_request_duration_seconds_bucket[5m])
                ) > 2
            for: 10m
            labels:
                severity: warning
            annotations:
                summary: "Latence P95 élevée ({{ $value }}s)"
                description: "95% des requêtes prennent plus de 2 secondes"
          
          # Service down
          - alert: ServiceDown
            expr: up == 0
            for: 1m
            labels:
                severity: critical
            annotations:
                summary: "Service {{ $labels.job }} est down"
                description: "Le service ne répond plus depuis 1 minute"
          
          # Espace disque faible
          - alert: DiskSpaceLow
            expr: |
                (node_filesystem_avail_bytes / node_filesystem_size_bytes) 
                < 0.1
            for: 5m
            labels:
                severity: warning
            annotations:
                summary: "Espace disque faible ({{ $value }})"
                description: "Moins de 10% d'espace disque disponible"
```

### AlertManager : gestion des notifications

```yaml
# alertmanager/alertmanager.yml
global:
    resolve_timeout: 5m
    
    # Configuration Slack
    slack_api_url: 'YOUR_SLACK_WEBHOOK_URL'

# Routes : qui reçoit quoi
route:
    receiver: 'default'
    group_by: ['alertname', 'cluster', 'service']
    group_wait: 10s
    group_interval: 10s
    repeat_interval: 12h
    
    routes:
        # Alertes critiques : Slack + PagerDuty
        - match:
              severity: critical
          receiver: 'critical-alerts'
          continue: true
        
        # Alertes warning : seulement Slack
        - match:
              severity: warning
          receiver: 'warning-alerts'

# Receivers : comment notifier
receivers:
    - name: 'default'
      email_configs:
          - to: 'team@example.com'
    
    - name: 'critical-alerts'
      slack_configs:
          - channel: '#alerts-critical'
            title: 'ALERTE CRITIQUE'
            text: '{{ range .Alerts }}{{ .Annotations.description }}{{ end }}'
            send_resolved: true
      
      pagerduty_configs:
          - service_key: 'YOUR_PAGERDUTY_KEY'
    
    - name: 'warning-alerts'
      slack_configs:
          - channel: '#alerts-warning'
            title: 'Avertissement'
            send_resolved: true

# Inhibition : éviter le spam
inhibit_rules:
    # Si ServiceDown, ne pas alerter sur HighErrorRate
    - source_match:
          alertname: 'ServiceDown'
      target_match:
          alertname: 'HighErrorRate'
      equal: ['service']
```

### Bonnes pratiques d'alerting

1. **Alerter sur les symptômes, pas les causes** : "Le site est lent" plutôt que "CPU à 80%"
2. **Définir des seuils pertinents** : basés sur l'impact utilisateur
3. **Éviter le bruit** : regrouper, inhiber, throttler
4. **Rendre les alertes actionnables** : inclure des runbooks
5. **Tester régulièrement** : les alertes doivent fonctionner quand on en a besoin

```yaml
# Exemple d'alerte bien documentée
- alert: DatabaseConnectionPoolExhausted
  expr: db_connection_pool_active / db_connection_pool_max > 0.9
  for: 5m
  labels:
      severity: warning
      team: backend
  annotations:
      summary: "Pool de connexions DB presque saturé"
      description: |
          Le pool de connexions à la base de données est utilisé à {{ $value }}%.
          
          Impact: Les nouvelles requêtes risquent d'être bloquées.
          
          Actions possibles:
          1. Vérifier s'il y a une fuite de connexions
          2. Analyser les requêtes longues (slow query log)
          3. Augmenter la taille du pool si nécessaire
          
          Runbook: https://wiki.example.com/runbooks/db-pool
```

## 8.10 Corrélation et investigation

### Le détective numérique

Quand un bug survient en production, vous devez être un détective. Vous avez des indices éparpillés : des logs ici, des métriques là, des traces ailleurs. La corrélation, c'est l'art de relier tous ces indices pour reconstituer l'histoire complète.

### Request ID : le fil rouge

Un Request ID unique permet de suivre une requête à travers tous les systèmes :

```plantuml
@startuml
participant "Client" as client
participant "Load Balancer" as lb
participant "Symfony" as symfony
participant "Database" as db
participant "Cache" as cache
participant "External API" as api

client -> lb : GET /orders/123
lb -> symfony : X-Request-ID: abc-123
activate symfony

symfony -> db : Query (Request: abc-123)
db --> symfony : Result

symfony -> cache : GET (Request: abc-123)
cache --> symfony : Cache miss

symfony -> api : POST (Request: abc-123)
api --> symfony : Response

symfony --> lb : 200 OK
deactivate symfony
lb --> client : Response

note right of symfony
  Tous les logs incluent
  X-Request-ID: abc-123
end note
@enduml
```

### Implémentation dans Symfony

```php
namespace App\EventSubscriber;

use Symfony\Component\EventDispatcher\EventSubscriberInterface;
use Symfony\Component\HttpKernel\Event\RequestEvent;
use Symfony\Component\HttpKernel\Event\ResponseEvent;
use Symfony\Component\HttpKernel\KernelEvents;

/**
 * Ajoute un Request ID unique à chaque requête
 */
class RequestIdSubscriber implements EventSubscriberInterface
{
    public static function getSubscribedEvents(): array
    {
        return [
            KernelEvents::REQUEST => ['onKernelRequest', 1000],
            KernelEvents::RESPONSE => ['onKernelResponse', -1000]
        ];
    }
    
    public function onKernelRequest(RequestEvent $event): void
    {
        if (!$event->isMainRequest()) {
            return;
        }
        
        $request = $event->getRequest();
        
        // Récupération ou génération du Request ID
        $requestId = $request->headers->get('X-Request-ID') 
                  ?? $this->generateRequestId();
        
        // Stockage dans les attributs de la requête
        $request->attributes->set('request_id', $requestId);
    }
    
    public function onKernelResponse(ResponseEvent $event): void
    {
        if (!$event->isMainRequest()) {
            return;
        }
        
        $request = $event->getRequest();
        $response = $event->getResponse();
        
        // Ajout du Request ID dans la réponse
        $requestId = $request->attributes->get('request_id');
        $response->headers->set('X-Request-ID', $requestId);
    }
    
    private function generateRequestId(): string
    {
        return sprintf(
            '%04x%04x-%04x-%04x-%04x-%04x%04x%04x',
            mt_rand(0, 0xffff),
            mt_rand(0, 0xffff),
            mt_rand(0, 0xffff),
            mt_rand(0, 0x0fff) | 0x4000,
            mt_rand(0, 0x3fff) | 0x8000,
            mt_rand(0, 0xffff),
            mt_rand(0, 0xffff),
            mt_rand(0, 0xffff)
        );
    }
}
```

### Processor Monolog pour le Request ID

```php
namespace App\Logging;

use Monolog\LogRecord;
use Monolog\Processor\ProcessorInterface;
use Symfony\Component\HttpFoundation\RequestStack;

class RequestIdProcessor implements ProcessorInterface
{
    public function __construct(private RequestStack $requestStack)
    {
    }
    
    public function __invoke(LogRecord $record): LogRecord
    {
        $request = $this->requestStack->getCurrentRequest();
        
        if ($request) {
            $record->extra['request_id'] = 
                $request->attributes->get('request_id');
        }
        
        return $record;
    }
}
```

### Distributed Tracing avec Jaeger

Pour les architectures microservices, le distributed tracing permet de suivre une requête à travers plusieurs services :

```yaml
# docker-compose.tracing.yml
version: '3.8'

services:
    jaeger:
        image: jaegertracing/all-in-one:latest
        ports:
            - "5775:5775/udp"  # accept zipkin.thrift
            - "6831:6831/udp"  # accept jaeger.thrift
            - "6832:6832/udp"  # serve configs
            - "5778:5778"      # serve configs
            - "16686:16686"    # UI
            - "14268:14268"    # accept jaeger.thrift
            - "14250:14250"    # accept model.proto
        environment:
            - COLLECTOR_ZIPKIN_HOST_PORT=:9411
```

### Requêtes de corrélation Elasticsearch

Voici comment rechercher tous les événements liés à une requête :

```json
{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "extra.request_id": "abc-123"
          }
        }
      ]
    }
  },
  "sort": [
    {
      "@timestamp": {
        "order": "asc"
      }
    }
  ]
}
```

### Post-mortem : apprendre de ses erreurs

Après chaque incident majeur, documentez ce qui s'est passé :

```markdown
# Post-Mortem: Panne de la base de données - 2024-02-06

## Résumé
Le 6 février 2024 à 14:32 UTC, la base de données principale est devenue 
inaccessible pendant 27 minutes, affectant 100% des utilisateurs.

## Timeline
- **14:32**: Première alerte "DatabaseConnectionFailed"
- **14:33**: Équipe ops notifiée via PagerDuty
- **14:35**: Investigation débutée
- **14:42**: Cause identifiée (disque plein)
- **14:45**: Début de la purge des logs
- **14:59**: Service restauré
- **15:05**: Confirmation du retour à la normale

## Cause racine
Le disque de la base de données s'est retrouvé plein à cause d'une 
accumulation de fichiers de logs WAL (Write-Ahead Logging) qui n'étaient 
plus archivés depuis 3 jours suite à un changement de configuration.

## Impact
- **Durée**: 27 minutes
- **Utilisateurs affectés**: 100% (environ 5000 utilisateurs actifs)
- **Requêtes échouées**: ~45,000
- **Revenu perdu**: Estimé à 12,000€

## Ce qui a bien fonctionné
- Alerting rapide (< 1 minute)
- Équipe mobilisée rapidement
- Communication claire entre les équipes
- Restauration sans perte de données

## Ce qui doit être amélioré
- Monitoring de l'espace disque (alerte trop tardive)
- Archivage automatique des WAL logs
- Documentation du processus de restauration
- Tests de disaster recovery

## Actions correctives
- [ ] Mise en place d'alertes d'espace disque à 70%, 80%, 90%
- [ ] Configuration de l'archivage automatique WAL
- [ ] Augmentation de la taille du disque de 500GB à 1TB
- [ ] Simulation mensuelle de pannes (chaos engineering)
- [ ] Mise à jour du runbook de recovery

## Leçons apprises
L'absence de monitoring proactif de l'espace disque nous a coûté cher. 
Nous devons surveiller toutes les ressources critiques, pas seulement 
les métriques applicatives.
```

## Conclusion

Le logging et le monitoring ne sont pas une option, c'est une nécessité absolue en production. C'est la différence entre conduire les yeux ouverts et conduire les yeux fermés.

### Ce que vous avez appris

- **Logging structuré** : Comment enregistrer des logs exploitables avec Monolog
- **Centralisation** : Utilisation d'ELK ou Graylog pour agréger tous vos logs
- **Error tracking** : Sentry pour capturer et analyser les erreurs
- **Métriques** : Prometheus et Grafana pour surveiller les performances
- **Alerting** : Comment être notifié intelligemment des problèmes
- **Corrélation** : Relier logs, métriques et traces pour investiguer efficacement

<!--

### Pour aller plus loin


Maintenant que vous maîtrisez les bases, explorez :

1. **OpenTelemetry** : Standard unifié pour logs, métriques et traces
2. **Chaos Engineering** : Tester la résilience en production (Chaos Monkey)
3. **SRE (Site Reliability Engineering)** : Philosophie Google de la fiabilité
4. **Observability as Code** : GitOps pour la configuration du monitoring
5. **FinOps** : Optimisation des coûts de monitoring en cloud
-->


**Ressources recommandées :**
- Livre : "Site Reliability Engineering" (Google)
- Livre : "The Art of Monitoring" (James Turnbull)
- Blog : Honeycomb.io blog (observability)
- Conférence : Monitorama

## Questions techniques pour l'examen CDA

### Question 1 : Niveaux de log
**Question** : Quels sont les niveaux de log standards et quand les utiliser ? Donnez un exemple concret pour chaque niveau.

**Réponse suggérée** :
Les niveaux de log standards (PSR-3) sont :
- **DEBUG** : Informations détaillées pour le débogage. Ex: "SQL query executed: SELECT * FROM users"
- **INFO** : Événements normaux intéressants. Ex: "User logged in successfully"
- **NOTICE** : Événements normaux mais significatifs. Ex: "Email queue is growing slower than usual"
- **WARNING** : Avertissements non bloquants. Ex: "API response time is higher than expected (500ms)"
- **ERROR** : Erreurs nécessitant attention. Ex: "Payment processing failed for order #123"
- **CRITICAL** : Problèmes graves. Ex: "Database connection lost"
- **ALERT** : Action immédiate requise. Ex: "Disk space critical (95% full)"
- **EMERGENCY** : Système inutilisable. Ex: "All application servers are down"

### Question 2 : Structured vs Unstructured logging
**Question** : Expliquez la différence entre structured et unstructured logging. Pourquoi le structured logging est-il préférable ?

**Réponse suggérée** :
- **Unstructured** : Texte libre, difficile à parser. Ex: `"User john@example.com failed login at 14:32"`
- **Structured** : Format standardisé (JSON), facilement analysable. Ex: `{"message": "Login failed", "user": "john@example.com", "timestamp": "2024-02-06T14:32:00Z"}`

Avantages du structured logging :
1. Facilité de recherche et filtrage
2. Agrégation et statistiques possibles
3. Corrélation entre événements
4. Compatible avec les outils d'analyse (ELK, Splunk)

### Question 3 : Monolog handlers
**Question** : Qu'est-ce qu'un handler dans Monolog ? Citez 3 types de handlers et leurs cas d'usage.

**Réponse suggérée** :
Un handler détermine où et comment les logs sont enregistrés. Exemples :
- **StreamHandler** : Écriture dans un fichier. Usage : logs de développement
- **SlackHandler** : Envoi vers Slack. Usage : alertes critiques en temps réel
- **FingersCrossedHandler** : N'enregistre que si un certain niveau est atteint. Usage : éviter le spam de logs en production
- **GelfHandler** : Envoi vers Graylog/Logstash. Usage : centralisation des logs
- **SentryHandler** : Envoi vers Sentry. Usage : tracking d'erreurs

### Question 4 : ELK Stack
**Question** : Décrivez le rôle de chaque composant de la stack ELK (Elasticsearch, Logstash, Kibana).

**Réponse suggérée** :
- **Elasticsearch** : Moteur de recherche et de stockage distribué. Indexe les logs pour des recherches ultra-rapides.
- **Logstash** : Pipeline de traitement. Parse, filtre, enrichit et transforme les logs avant l'indexation.
- **Kibana** : Interface de visualisation et d'exploration. Permet de créer des dashboards, graphiques et alertes.
- **Beats** (bonus) : Agents légers de collecte (Filebeat, Metricbeat).

### Question 5 : Sentry breadcrumbs
**Question** : Qu'est-ce qu'un breadcrumb dans Sentry et pourquoi est-ce utile ?

**Réponse suggérée** :
Les breadcrumbs sont un historique chronologique des événements précédant une erreur. Ils permettent de comprendre le contexte :
- Navigation utilisateur
- Actions effectuées
- Requêtes API
- Logs applicatifs

Exemple : Pour une erreur "Payment failed", les breadcrumbs montrent :
1. User viewed product page
2. User added to cart
3. User clicked checkout
4. Address validation passed
5. Payment API called → ERROR

Cela aide à reproduire et diagnostiquer l'erreur.

### Question 6 : Golden Signals
**Question** : Quels sont les 4 "Golden Signals" du monitoring selon Google ? Donnez un exemple de métrique pour chacun.

**Réponse suggérée** :
1. **Latency** (Latence) : Temps de réponse. Ex: P95 response time = 200ms
2. **Traffic** (Trafic) : Volume de requêtes. Ex: 1000 req/s
3. **Errors** (Erreurs) : Taux d'échec. Ex: 0.1% error rate
4. **Saturation** (Saturation) : Utilisation des ressources. Ex: CPU at 75%

Ces 4 métriques donnent une vue d'ensemble de la santé d'un système.

### Question 7 : Prometheus vs logs
**Question** : Quelle est la différence entre les logs et les métriques (Prometheus) ? Quand utiliser l'un ou l'autre ?

**Réponse suggérée** :
- **Logs** : Événements discrets avec contexte. Ex: "User X did action Y at time Z"
    - Usage : Debugging, audit, investigation détaillée
    - Coût : Stockage important

- **Métriques** : Valeurs numériques agrégées. Ex: "500 requests/second"
    - Usage : Monitoring temps réel, alerting, tendances
    - Coût : Stockage léger

Utiliser les deux ensemble : métriques pour détecter (alertes), logs pour investiguer (pourquoi).

### Question 8 : Request ID
**Question** : À quoi sert un Request ID dans une architecture distribuée ? Comment l'implémenter ?

**Réponse suggérée** :
Un Request ID est un identifiant unique pour suivre une requête à travers tous les services.

Avantages :
- Corrélation des logs entre services
- Debugging de bout en bout
- Mesure de latence globale

Implémentation :
1. Générer un UUID au point d'entrée (load balancer ou premier service)
2. Injecter dans les headers HTTP (X-Request-ID)
3. Logger dans tous les services avec ce Request ID
4. Propager aux services appelés

### Question 9 : Alerting fatigue
**Question** : Qu'est-ce que l'alerting fatigue et comment l'éviter ?

**Réponse suggérée** :
L'alerting fatigue survient quand il y a trop d'alertes, souvent non critiques, ce qui pousse les équipes à les ignorer.

Conséquences :
- Vraies alertes manquées
- Burn-out des équipes
- Dégradation de la confiance dans le système

Prévention :
1. **Seuils pertinents** : Basés sur l'impact utilisateur
2. **Grouping** : Regrouper les alertes similaires
3. **Inhibition** : Ne pas alerter sur des symptômes si la cause est connue
4. **Throttling** : Limiter la fréquence des notifications
5. **Runbooks** : Rendre les alertes actionnables

### Question 10 : Données sensibles dans les logs
**Question** : Pourquoi ne doit-on jamais logger de données sensibles ? Quelles données sont concernées ?

**Réponse suggérée** :
Risques :
- Violation RGPD (amendes jusqu'à 4% du CA)
- Fuite de données en cas de compromission
- Non-respect de PCI-DSS (paiements)
- Perte de confiance clients

Données concernées :
- Mots de passe (même hashés)
- Numéros de carte bancaire
- Données de santé
- Données personnelles identifiables non nécessaires

Bonnes pratiques :
- Masquer : email → e***@d***.com
- Hash : ID utilisateur → SHA256(ID)
- Omettre : Ne jamais logger les mots de passe
- Filtrer : Processor Monolog ou beforeSend Sentry

### Question 11 : APM
**Question** : Qu'est-ce que l'APM (Application Performance Monitoring) et en quoi diffère-t-il du simple logging ?

**Réponse suggérée** :
L'APM est un monitoring centré sur les performances et l'expérience utilisateur.

Différences avec le logging :
- **APM** : Métriques agrégées, traces distribuées, profiling
- **Logs** : Événements discrets, debugging

APM fournit :
- Temps de réponse par endpoint
- Requêtes DB les plus lentes
- Dépendances entre services (service map)
- Profiling du code (flame graphs)

Outils : Elastic APM, New Relic, Datadog, Dynatrace

### Question 12 : Post-mortem
**Question** : Qu'est-ce qu'un post-mortem et pourquoi est-il important ?

**Réponse suggérée** :
Un post-mortem est une analyse rétrospective d'un incident majeur.

Objectifs :
- Comprendre la cause racine
- Documenter les actions correctives
- Apprendre pour éviter la récurrence
- Partager les connaissances

Structure typique :
1. Résumé de l'incident
2. Timeline détaillée
3. Cause racine (root cause analysis)
4. Impact business et technique
5. Ce qui a bien/mal fonctionné
6. Actions correctives avec responsables et deadlines
7. Leçons apprises

Principe : "Blameless post-mortem" (pas de recherche de coupable, focus sur l'amélioration du système).

### Question 13 : Observability
**Question** : Quelle est la différence entre monitoring et observability ?

**Réponse suggérée** :
- **Monitoring** : Surveille des métriques prédéfinies connues à l'avance. Ex: "Le CPU est-il à 80%?"
    - Approche réactive
    - Questions prédéfinies

- **Observability** : Capacité à comprendre l'état interne d'un système à partir de ses outputs externes.
    - Approche proactive
    - Permet de répondre à des questions inattendues

Les 3 piliers de l'observability :
1. **Logs** : Événements discrets
2. **Metrics** : Valeurs agrégées
3. **Traces** : Chemins d'exécution

L'observability permet d'investiguer des problèmes qu'on n'avait pas anticipés.

### Question 14 : Log rotation
**Question** : Qu'est-ce que la rotation des logs et pourquoi est-elle nécessaire ?

**Réponse suggérée** :
La rotation des logs consiste à archiver et supprimer régulièrement les anciens fichiers de logs.

Raisons :
- **Espace disque** : Les logs peuvent remplir le disque
- **Performance** : Fichiers trop volumineux difficiles à lire
- **Conformité** : Limites de rétention légales (RGPD: 13 mois max pour certaines données)

Stratégies :
- Par taille : Rotation quand le fichier atteint 100MB
- Par temps : Rotation quotidienne/hebdomadaire
- Compression : gzip des anciens logs

Outil Linux : `logrotate`

```
/var/log/symfony/*.log {
    daily
    rotate 7
    compress
    delaycompress
    missingok
    notifempty
}
```

### Question 15 : Distributed Tracing
**Question** : Qu'est-ce que le distributed tracing et quand est-il nécessaire ?

**Réponse suggérée** :
Le distributed tracing suit le parcours d'une requête à travers plusieurs microservices.

Cas d'usage :
- Architectures microservices
- Appels à des services externes
- Debugging de latence

Fonctionnement :
1. Génération d'un Trace ID unique
2. Création de Spans (segments) pour chaque opération
3. Propagation du contexte entre services
4. Visualisation en waterfall

Exemple :
```
Trace ID: abc-123
├─ Span: API Gateway (100ms)
   ├─ Span: Auth Service (20ms)
   ├─ Span: User Service (30ms)
   └─ Span: Payment Service (40ms)
      └─ Span: External Payment API (35ms)
```

Outils : Jaeger, Zipkin, OpenTelemetry