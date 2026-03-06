# Temps Réel avec WebSockets et SSE

## Objectifs pédagogiques

À l'issue de ce module, vous serez capable de :

- Comprendre les différentes technologies de communication temps réel
- Implémenter des Server-Sent Events (SSE) dans une application Symfony/React
- Mettre en place un serveur WebSocket avec Ratchet
- Intégrer Mercure pour une solution moderne de communication temps réel
- Développer des fonctionnalités temps réel côté React
- Créer un système de chat complet
- Mettre en œuvre des notifications en temps réel
- Gérer la performance et la scalabilité des connexions temps réel
- Sécuriser les communications WebSocket et SSE

## Introduction : Pourquoi le temps réel est essentiel

Imaginez que vous attendez un colis important. Préféreriez-vous rafraîchir constamment la page de suivi toutes les 5
minutes pour vérifier son statut, ou recevoir automatiquement une notification dès qu'il change d'état ? C'est
exactement la différence entre une application web classique et une application temps réel.

Dans le monde moderne du web, les utilisateurs s'attendent à des expériences interactives et réactives. Les applications
de messagerie, les tableaux de bord collaboratifs, les notifications instantanées, les flux d'actualités en direct :
tous ces cas d'usage nécessitent une communication bidirectionnelle ou unidirectionnelle en temps réel entre le serveur
et le client.

Ce module vous permettra de maîtriser les technologies qui rendent ces interactions possibles, transformant vos
applications en expériences vivantes et engageantes.

## Notions abordées et correspondance REAC

Ce module couvre les compétences suivantes du Référentiel Emploi Activités Compétences (REAC) du titre Concepteur
Développeur d'Application :

| Notion abordée             | Compétence REAC                                      |
|----------------------------|------------------------------------------------------|
| Communication temps réel   | Développer les composants d'accès aux données        |
| WebSockets et SSE          | Développer la partie front-end d'une application web |
| Architecture temps réel    | Concevoir une application                            |
| Sécurité des connexions    | Sécuriser les composants d'accès aux données         |
| Performance et scalabilité | Optimiser les performances                           |

## 6.1 Introduction au temps réel

### Qu'est-ce qu'une communication en temps réel ?

Pensez à une conversation téléphonique : vous parlez, l'autre personne vous entend immédiatement et peut vous répondre.
C'est une communication bidirectionnelle en temps réel. Maintenant, imaginez une radio : le présentateur parle, vous
l'entendez immédiatement, mais vous ne pouvez pas lui répondre. C'est une communication unidirectionnelle en temps réel.

Sur le web, le modèle classique HTTP fonctionne plutôt comme l'envoi de lettres : le client (navigateur) envoie une
requête, attend, et reçoit une réponse. Pour obtenir de nouvelles informations, il doit envoyer une nouvelle requête. Ce
modèle n'est pas adapté quand on veut être notifié instantanément de changements côté serveur.

### Les cas d'usage du temps réel

Avant de plonger dans les technologies, comprenons où le temps réel apporte une vraie valeur :

**Messagerie instantanée et chat**

```
Utilisateur A tape un message → Le message apparaît 
instantanément chez Utilisateur B
```

**Notifications en temps réel**

```
Action côté serveur → Notification immédiate 
dans l'interface utilisateur
```

**Tableaux de bord collaboratifs**

```
Utilisateur A modifie un document → Les modifications 
apparaissent en direct chez Utilisateur B
```

**Flux d'actualités en direct**

```
Nouvelle publication → Apparition automatique dans 
le fil sans rafraîchissement
```

**Indicateurs de présence**

```
Utilisateur se connecte/déconnecte → Mise à jour 
du statut en ligne pour tous
```

### Les technologies disponibles

```mermaid
graph TB
    A[Communication Temps Réel] -------> B[Long Polling]
    A --> C[Server-Sent Events SSE]
    A ----> D[WebSockets]
    A -------> E[Solutions modernes]
    B --> B1[Requêtes HTTP répétées]
    B --> B2[Inefficace]
    C --> C1[Unidirectionnel]
    C --> C2[HTTP standard]
    C --> C3[Bon pour notifications]
    D --> D1[Bidirectionnel]
    D --> D2[Protocole dédié]
    D --> D3[Faible latence]
    E --> E1[Mercure]
    E --> E2[WebRTC]
```

> Chaque technologie a ses avantages et ses cas d'usage. Le choix dépend de vos besoins spécifiques.
> {style="note"}

### Long Polling : l'ancienne méthode

Le Long Polling est une technique où le client envoie une requête HTTP au serveur qui la garde ouverte jusqu'à avoir de
nouvelles données à envoyer.

**Fonctionnement :**

```mermaid
sequenceDiagram
    participant Client
    participant Serveur
    Client ->> Serveur: Requête HTTP
    Note over Serveur: Attend un événement...
    Note over Serveur: Événement se produit
    Serveur ->> Client: Réponse avec données
    Client ->> Serveur: Nouvelle requête immédiate
```

**Inconvénients :**

- Consommation excessive de ressources serveur
- Latence due aux reconnexions constantes
- Complexité de gestion des timeouts
- Inefficace pour une communication fréquente

> Le Long Polling était la solution avant l'arrivée des WebSockets et SSE. Aujourd'hui, il est principalement utilisé
> comme fallback pour les navigateurs anciens.
> {style="warning"}

### Server-Sent Events vs WebSockets

Comparons ces deux technologies principales :

| Critère            | Server-Sent Events                   | WebSockets                    |
|--------------------|--------------------------------------|-------------------------------|
| Direction          | Unidirectionnelle (serveur → client) | Bidirectionnelle              |
| Protocole          | HTTP standard                        | Protocole WebSocket (ws://)   |
| Reconnexion        | Automatique                          | Manuelle                      |
| Support navigateur | Excellent (sauf IE)                  | Excellent                     |
| Complexité         | Simple                               | Plus complexe                 |
| Cas d'usage        | Notifications, flux de données       | Chat, jeux en temps réel      |
| Proxy/Firewall     | Compatible                           | Peut nécessiter configuration |

### Choisir la bonne technologie

Posez-vous ces questions :

**1. Ai-je besoin d'une communication bidirectionnelle ?**

- Non → SSE suffit probablement
- Oui → WebSockets recommandé

**2. Quelle est la fréquence des messages ?**

- Occasionnelle (notifications) → SSE
- Très fréquente (chat, gaming) → WebSockets

**3. Quel est mon environnement réseau ?**

- Proxys/firewalls stricts → SSE plus compatible
- Environnement ouvert → WebSockets

**4. Quelle complexité puis-je gérer ?**

- Simple et rapide → SSE
- Solution complète → Mercure ou WebSockets avec bibliothèque

```plantuml
@startuml
start

:Besoin de communication temps réel;

if (Communication bidirectionnelle ?) then (oui)
  if (Très haute fréquence ?) then (oui)
    :WebSockets;
    stop
  else (non)
    :WebSockets ou Mercure;
    stop
  endif
else (non)
  if (Simple à implémenter ?) then (oui)
    :Server-Sent Events;
    stop
  else (non)
    :Mercure;
    stop
  endif
endif

@enduml
```

## 6.2 Server-Sent Events (SSE)

### Comprendre le principe des SSE

Imaginez une station de radio qui diffuse en continu : vous allumez votre poste et vous recevez le flux audio sans
interruption. Les Server-Sent Events fonctionnent de la même manière : le client établit une connexion HTTP persistante
avec le serveur, et le serveur peut envoyer des messages à tout moment.

**Caractéristiques clés :**

- Connexion HTTP persistante
- Format de message simple (text/event-stream)
- Reconnexion automatique
- Support natif dans les navigateurs
- Léger et efficace pour les flux unidirectionnels

### Avantages et limitations

**Avantages :**

- Simple à implémenter côté serveur et client
- Utilise HTTP standard (pas de problème avec proxys)
- Reconnexion automatique intégrée
- Identifiants d'événements pour reprendre après déconnexion
- Faible overhead

**Limitations :**

- Unidirectionnel uniquement (serveur vers client)
- Limite de 6 connexions par domaine (HTTP/1.1)
- Pas de support binaire (texte uniquement)
- Pas de support Internet Explorer

> Pour envoyer des données du client vers le serveur avec SSE, utilisez des requêtes HTTP classiques (POST/PUT) en
> parallèle.
> {style="tip"}

### Implémentation côté Symfony

Créons un contrôleur qui envoie des événements SSE :

```php
<?php
// src/Controller/NotificationController.php

namespace App\Controller;

use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\StreamedResponse;
use Symfony\Component\Routing\Annotation\Route;

class NotificationController extends AbstractController
{
    #[Route('/api/notifications/stream', name: 'notifications_stream')]
    public function stream(): StreamedResponse
    {
        $response = new StreamedResponse();
        
        // Configuration des en-têtes pour SSE
        $response->headers->set('Content-Type', 'text/event-stream');
        $response->headers->set('Cache-Control', 'no-cache');
        $response->headers->set('X-Accel-Buffering', 'no');
        
        $response->setCallback(function () {
            // Fonction pour envoyer un événement
            $sendEvent = function (
                string $data, 
                string $event = 'message', 
                ?string $id = null
            ) {
                if ($id) {
                    echo "id: {$id}\n";
                }
                echo "event: {$event}\n";
                echo "data: {$data}\n\n";
                
                // Force l'envoi immédiat
                ob_flush();
                flush();
            };
            
            // Envoi d'un événement de connexion
            $sendEvent(
                json_encode(['type' => 'connected']), 
                'system'
            );
            
            // Simulation d'envoi périodique
            $counter = 0;
            while (true) {
                // Vérifier si le client est toujours connecté
                if (connection_aborted()) {
                    break;
                }
                
                // Simuler une notification
                $notification = [
                    'id' => ++$counter,
                    'message' => 'Notification #' . $counter,
                    'timestamp' => time(),
                ];
                
                $sendEvent(
                    json_encode($notification),
                    'notification',
                    (string) $counter
                );
                
                // Attendre 5 secondes
                sleep(5);
            }
        });
        
        return $response;
    }
}
```

**Explication du code :**

1. **StreamedResponse** : Permet d'envoyer des données progressivement sans attendre la fin de l'exécution
2. **Headers SSE** :
    - `Content-Type: text/event-stream` indique le format SSE
    - `Cache-Control: no-cache` empêche la mise en cache
    - `X-Accel-Buffering: no` désactive le buffering Nginx
3. **Format des messages** : Chaque événement suit le format `event:`, `data:`, `id:`
4. **ob_flush() et flush()** : Forcent l'envoi immédiat des données
5. **connection_aborted()** : Détecte si le client s'est déconnecté

### Exemple avec intégration Redis

Pour un système réel, vous récupérez les événements depuis Redis Pub/Sub :

```php
<?php
// src/Controller/NotificationController.php

namespace App\Controller;

use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\StreamedResponse;
use Symfony\Component\Routing\Annotation\Route;
use Predis\Client as RedisClient;

class NotificationController extends AbstractController
{
    public function __construct(
        private RedisClient $redis
    ) {}
    
    #[Route('/api/notifications/stream', name: 'notifications_stream')]
    public function stream(): StreamedResponse
    {
        $response = new StreamedResponse();
        $response->headers->set('Content-Type', 'text/event-stream');
        $response->headers->set('Cache-Control', 'no-cache');
        
        $response->setCallback(function () {
            $userId = $this->getUser()->getId();
            $channel = "notifications:user:{$userId}";
            
            // Subscribe to Redis channel
            $pubsub = $this->redis->pubSubLoop();
            $pubsub->subscribe($channel);
            
            foreach ($pubsub as $message) {
                if ($message->kind === 'message') {
                    echo "data: {$message->payload}\n\n";
                    ob_flush();
                    flush();
                }
                
                if (connection_aborted()) {
                    break;
                }
            }
            
            $pubsub->unsubscribe();
        });
        
        return $response;
    }
}
```

**Ce code :**

- S'abonne à un canal Redis spécifique à l'utilisateur
- Transmet chaque message Redis comme événement SSE
- Se désinscrit proprement à la déconnexion

### Implémentation côté React avec EventSource

L'API EventSource est native dans les navigateurs modernes :

```javascript
// hooks/useNotifications.js

import {useEffect, useState} from 'react';

export function useNotifications() {
    const [notifications, setNotifications] = useState([]);
    const [isConnected, setIsConnected] = useState(false);

    useEffect(() => {
        // Créer la connexion EventSource
        const eventSource = new EventSource(
            '/api/notifications/stream',
            {withCredentials: true}
        );

        // Événement de connexion
        eventSource.addEventListener('open', () => {
            console.log('SSE connection opened');
            setIsConnected(true);
        });

        // Événement système
        eventSource.addEventListener('system', (event) => {
            const data = JSON.parse(event.data);
            console.log('System event:', data);
        });

        // Événement notification
        eventSource.addEventListener('notification', (event) => {
            const notification = JSON.parse(event.data);

            setNotifications(prev => [notification, ...prev]);

            // Afficher une notification navigateur si autorisé
            if (Notification.permission === 'granted') {
                new Notification('Nouvelle notification', {
                    body: notification.message,
                });
            }
        });

        // Gestion des erreurs et reconnexion
        eventSource.addEventListener('error', (error) => {
            console.error('SSE error:', error);
            setIsConnected(false);

            // EventSource reconnecte automatiquement
            // sauf si on appelle close()
        });

        // Nettoyage à la destruction du composant
        return () => {
            eventSource.close();
        };
    }, []);

    return {notifications, isConnected};
}
```

**Utilisation dans un composant :**

```javascript
// components/NotificationCenter.jsx

import React from 'react';
import {useNotifications} from '../hooks/useNotifications';

function NotificationCenter() {
    const {notifications, isConnected} = useNotifications();

    return (
        <div className="notification-center">
            <div className="status">
                {isConnected ? (
                    <span className="connected">Connecté</span>
                ) : (
                    <span className="disconnected">Déconnecté</span>
                )}
            </div>

            <div className="notifications-list">
                {notifications.length === 0 ? (
                    <p>Aucune notification</p>
                ) : (
                    notifications.map(notif => (
                        <div key={notif.id} className="notification-item">
                            <p>{notif.message}</p>
                            <small>
                                {new Date(notif.timestamp * 1000)
                                    .toLocaleString()}
                            </small>
                        </div>
                    ))
                )}
            </div>
        </div>
    );
}

export default NotificationCenter;
```

### Cas d'usage appropriés pour SSE

**Excellents cas d'usage :**

- Notifications utilisateur
- Flux d'actualités
- Mise à jour de tableaux de bord
- Indicateurs de progression
- Flux de logs
- Alertes système

**Mauvais cas d'usage :**

- Chat bidirectionnel (préférer WebSockets)
- Jeux en temps réel (latence critique)
- Collaboration intensive (Google Docs)

## 6.3 WebSockets avec Ratchet

### Comprendre les WebSockets

Si les SSE sont comme une radio (émission unidirectionnelle), les WebSockets sont comme un téléphone : une conversation
bidirectionnelle en temps réel. Une fois la connexion établie, le client et le serveur peuvent s'envoyer des messages à
tout moment, sans la surcharge du protocole HTTP.

**Le protocole WebSocket :**

```mermaid
sequenceDiagram
    participant Client
    participant Serveur
    Client ->> Serveur: HTTP Upgrade Request
    Serveur ->> Client: HTTP 101 Switching Protocols
    Note over Client, Serveur: Connexion WebSocket établie
    Client ->> Serveur: Message 1
    Serveur ->> Client: Message 2
    Client ->> Serveur: Message 3
    Serveur ->> Client: Message 4
    Note over Client, Serveur: Communication bidirectionnelle
    Client ->> Serveur: Close
    Serveur ->> Client: Close ACK
```

**Avantages des WebSockets :**

- Communication bidirectionnelle full-duplex
- Très faible latence
- Overhead minimal après la connexion
- Support de données binaires
- Un seul port (généralement 80/443)

### Installation et configuration de Ratchet

Ratchet est une bibliothèque PHP pour créer des applications WebSocket en temps réel.

```bash
composer require cboden/ratchet
```

**Structure de base d'un serveur WebSocket :**

```php
<?php
// src/WebSocket/ChatServer.php

namespace App\WebSocket;

use Ratchet\MessageComponentInterface;
use Ratchet\ConnectionInterface;

class ChatServer implements MessageComponentInterface
{
    protected $clients;

    public function __construct()
    {
        // SplObjectStorage stocke les connexions
        $this->clients = new \SplObjectStorage;
    }

    /**
     * Appelé quand un nouveau client se connecte
     */
    public function onOpen(ConnectionInterface $conn)
    {
        // Ajouter le client à la liste
        $this->clients->attach($conn);
        
        echo "Nouvelle connexion: {$conn->resourceId}\n";
        
        // Envoyer un message de bienvenue
        $conn->send(json_encode([
            'type' => 'system',
            'message' => 'Bienvenue sur le chat!',
        ]));
    }

    /**
     * Appelé quand un message est reçu
     */
    public function onMessage(
        ConnectionInterface $from, 
        $message
    ) {
        echo "Message reçu de {$from->resourceId}: {$message}\n";
        
        // Décoder le message JSON
        $data = json_decode($message, true);
        
        // Broadcaster aux autres clients
        foreach ($this->clients as $client) {
            // Ne pas renvoyer au même client
            if ($from !== $client) {
                $client->send($message);
            }
        }
    }

    /**
     * Appelé quand une connexion se ferme
     */
    public function onClose(ConnectionInterface $conn)
    {
        // Retirer le client de la liste
        $this->clients->detach($conn);
        
        echo "Connexion fermée: {$conn->resourceId}\n";
    }

    /**
     * Appelé en cas d'erreur
     */
    public function onError(
        ConnectionInterface $conn, 
        \Exception $e
    ) {
        echo "Erreur: {$e->getMessage()}\n";
        
        // Fermer la connexion en erreur
        $conn->close();
    }
}
```

**Script de lancement du serveur :**

```php
<?php
// bin/websocket-server.php

require dirname(__DIR__) . '/vendor/autoload.php';

use App\WebSocket\ChatServer;
use Ratchet\Server\IoServer;
use Ratchet\Http\HttpServer;
use Ratchet\WebSocket\WsServer;

$server = IoServer::factory(
    new HttpServer(
        new WsServer(
            new ChatServer()
        )
    ),
    8080  // Port du serveur WebSocket
);

echo "Serveur WebSocket démarré sur le port 8080\n";

$server->run();
```

**Lancement :**

```bash
php bin/websocket-server.php
```

> Le serveur WebSocket doit tourner en continu, comme un service. En production, utilisez Supervisor pour le gérer.
> {style="warning"}

### Gestion des connexions et broadcasting

Améliorons notre serveur pour gérer les utilisateurs et les salons :

```php
<?php
// src/WebSocket/AdvancedChatServer.php

namespace App\WebSocket;

use Ratchet\MessageComponentInterface;
use Ratchet\ConnectionInterface;

class AdvancedChatServer implements MessageComponentInterface
{
    protected $clients;
    protected $rooms;

    public function __construct()
    {
        $this->clients = new \SplObjectStorage;
        $this->rooms = [];
    }

    public function onOpen(ConnectionInterface $conn)
    {
        $this->clients->attach($conn, [
            'userId' => null,
            'username' => null,
            'rooms' => [],
        ]);
        
        echo "Nouvelle connexion: {$conn->resourceId}\n";
    }

    public function onMessage(
        ConnectionInterface $from, 
        $message
    ) {
        $data = json_decode($message, true);
        
        if (!isset($data['type'])) {
            return;
        }
        
        switch ($data['type']) {
            case 'auth':
                $this->handleAuth($from, $data);
                break;
                
            case 'join_room':
                $this->handleJoinRoom($from, $data);
                break;
                
            case 'leave_room':
                $this->handleLeaveRoom($from, $data);
                break;
                
            case 'message':
                $this->handleMessage($from, $data);
                break;
        }
    }

    protected function handleAuth(
        ConnectionInterface $conn, 
        array $data
    ): void {
        // Récupérer les infos du client
        $clientData = $this->clients[$conn];
        
        // Mettre à jour les informations
        $clientData['userId'] = $data['userId'] ?? null;
        $clientData['username'] = $data['username'] ?? 'Anonymous';
        
        $this->clients[$conn] = $clientData;
        
        // Confirmation
        $conn->send(json_encode([
            'type' => 'auth_success',
            'username' => $clientData['username'],
        ]));
    }

    protected function handleJoinRoom(
        ConnectionInterface $conn, 
        array $data
    ): void {
        $roomId = $data['roomId'] ?? null;
        
        if (!$roomId) {
            return;
        }
        
        // Créer le salon s'il n'existe pas
        if (!isset($this->rooms[$roomId])) {
            $this->rooms[$roomId] = new \SplObjectStorage;
        }
        
        // Ajouter le client au salon
        $this->rooms[$roomId]->attach($conn);
        
        // Mettre à jour les données client
        $clientData = $this->clients[$conn];
        $clientData['rooms'][] = $roomId;
        $this->clients[$conn] = $clientData;
        
        // Notifier le salon
        $this->broadcastToRoom($roomId, [
            'type' => 'user_joined',
            'username' => $clientData['username'],
            'roomId' => $roomId,
        ], $conn);
        
        // Confirmation au client
        $conn->send(json_encode([
            'type' => 'room_joined',
            'roomId' => $roomId,
        ]));
    }

    protected function handleLeaveRoom(
        ConnectionInterface $conn, 
        array $data
    ): void {
        $roomId = $data['roomId'] ?? null;
        
        if (!$roomId || !isset($this->rooms[$roomId])) {
            return;
        }
        
        // Retirer du salon
        $this->rooms[$roomId]->detach($conn);
        
        // Mettre à jour les données client
        $clientData = $this->clients[$conn];
        $clientData['rooms'] = array_filter(
            $clientData['rooms'],
            fn($r) => $r !== $roomId
        );
        $this->clients[$conn] = $clientData;
        
        // Notifier le salon
        $this->broadcastToRoom($roomId, [
            'type' => 'user_left',
            'username' => $clientData['username'],
            'roomId' => $roomId,
        ]);
    }

    protected function handleMessage(
        ConnectionInterface $from, 
        array $data
    ): void {
        $roomId = $data['roomId'] ?? null;
        $message = $data['message'] ?? '';
        
        if (!$roomId || !isset($this->rooms[$roomId])) {
            return;
        }
        
        $clientData = $this->clients[$from];
        
        // Broadcaster le message au salon
        $this->broadcastToRoom($roomId, [
            'type' => 'message',
            'username' => $clientData['username'],
            'message' => $message,
            'timestamp' => time(),
        ]);
    }

    protected function broadcastToRoom(
        string $roomId, 
        array $data,
        ?ConnectionInterface $exclude = null
    ): void {
        if (!isset($this->rooms[$roomId])) {
            return;
        }
        
        $message = json_encode($data);
        
        foreach ($this->rooms[$roomId] as $client) {
            if ($exclude !== $client) {
                $client->send($message);
            }
        }
    }

    public function onClose(ConnectionInterface $conn)
    {
        $clientData = $this->clients[$conn];
        
        // Notifier tous les salons
        foreach ($clientData['rooms'] as $roomId) {
            if (isset($this->rooms[$roomId])) {
                $this->rooms[$roomId]->detach($conn);
                
                $this->broadcastToRoom($roomId, [
                    'type' => 'user_left',
                    'username' => $clientData['username'],
                    'roomId' => $roomId,
                ]);
            }
        }
        
        $this->clients->detach($conn);
        
        echo "Connexion fermée: {$conn->resourceId}\n";
    }

    public function onError(
        ConnectionInterface $conn, 
        \Exception $e
    ) {
        echo "Erreur: {$e->getMessage()}\n";
        $conn->close();
    }
}
```

**Ce serveur avancé gère :**

- L'authentification des utilisateurs
- Les salons de discussion
- Le broadcasting par salon
- Les notifications de présence

### Intégration avec Symfony

Pour intégrer WebSocket avec votre application Symfony existante :

```php
<?php
// src/WebSocket/SymfonyAwareChatServer.php

namespace App\WebSocket;

use Ratchet\MessageComponentInterface;
use Ratchet\ConnectionInterface;
use Doctrine\ORM\EntityManagerInterface;
use App\Repository\UserRepository;
use App\Repository\MessageRepository;

class SymfonyAwareChatServer implements MessageComponentInterface
{
    public function __construct(
        private EntityManagerInterface $entityManager,
        private UserRepository $userRepository,
        private MessageRepository $messageRepository
    ) {}

    public function onMessage(
        ConnectionInterface $from, 
        $message
    ) {
        $data = json_decode($message, true);
        
        if ($data['type'] === 'message') {
            // Sauvegarder en base de données
            $user = $this->userRepository->find(
                $data['userId']
            );
            
            $messageEntity = new Message();
            $messageEntity->setUser($user);
            $messageEntity->setContent($data['message']);
            $messageEntity->setRoomId($data['roomId']);
            $messageEntity->setCreatedAt(new \DateTime());
            
            $this->entityManager->persist($messageEntity);
            $this->entityManager->flush();
            
            // Broadcaster le message
            // ...
        }
    }
    
    // ... autres méthodes
}
```

**Script de lancement avec container Symfony :**

```php
<?php
// bin/websocket-server.php

use Symfony\Component\Dotenv\Dotenv;

require dirname(__DIR__) . '/vendor/autoload.php';

// Charger les variables d'environnement
(new Dotenv())->bootEnv(dirname(__DIR__) . '/.env');

// Booter le kernel Symfony
$kernel = new \App\Kernel($_SERVER['APP_ENV'], 
    (bool) $_SERVER['APP_DEBUG']
);
$kernel->boot();
$container = $kernel->getContainer();

// Récupérer le serveur WebSocket du container
$chatServer = $container->get(
    'App\WebSocket\SymfonyAwareChatServer'
);

// Lancer le serveur
$server = IoServer::factory(
    new HttpServer(
        new WsServer($chatServer)
    ),
    8080
);

$server->run();
```

### Client WebSocket en JavaScript natif

```javascript
// services/websocket.js

class WebSocketService {
    constructor(url) {
        this.url = url;
        this.ws = null;
        this.listeners = new Map();
        this.reconnectAttempts = 0;
        this.maxReconnectAttempts = 5;
        this.reconnectDelay = 1000;
    }

    connect() {
        return new Promise((resolve, reject) => {
            this.ws = new WebSocket(this.url);

            this.ws.onopen = () => {
                console.log('WebSocket connecté');
                this.reconnectAttempts = 0;
                resolve();
            };

            this.ws.onmessage = (event) => {
                try {
                    const data = JSON.parse(event.data);
                    this.handleMessage(data);
                } catch (error) {
                    console.error('Erreur de parsing:', error);
                }
            };

            this.ws.onerror = (error) => {
                console.error('WebSocket erreur:', error);
                reject(error);
            };

            this.ws.onclose = () => {
                console.log('WebSocket fermé');
                this.attemptReconnect();
            };
        });
    }

    attemptReconnect() {
        if (
            this.reconnectAttempts < this.maxReconnectAttempts
        ) {
            this.reconnectAttempts++;

            const delay = this.reconnectDelay *
                this.reconnectAttempts;

            console.log(
                `Reconnexion dans ${delay}ms...`
            );

            setTimeout(() => {
                this.connect();
            }, delay);
        } else {
            console.error('Max reconnexions atteint');
            this.emit('max_reconnect');
        }
    }

    send(type, data) {
        if (
            this.ws &&
            this.ws.readyState === WebSocket.OPEN
        ) {
            this.ws.send(JSON.stringify({
                type,
                ...data,
            }));
        } else {
            console.error('WebSocket non connecté');
        }
    }

    on(event, callback) {
        if (!this.listeners.has(event)) {
            this.listeners.set(event, []);
        }
        this.listeners.get(event).push(callback);
    }

    off(event, callback) {
        if (this.listeners.has(event)) {
            const callbacks = this.listeners.get(event);
            const index = callbacks.indexOf(callback);
            if (index > -1) {
                callbacks.splice(index, 1);
            }
        }
    }

    handleMessage(data) {
        this.emit(data.type, data);
    }

    emit(event, data) {
        if (this.listeners.has(event)) {
            this.listeners.get(event).forEach(callback => {
                callback(data);
            });
        }
    }

    disconnect() {
        if (this.ws) {
            this.ws.close();
            this.ws = null;
        }
    }
}

export default WebSocketService;
```

**Hook React pour WebSocket :**

```javascript
// hooks/useWebSocket.js

import {useEffect, useRef, useState} from 'react';
import WebSocketService from '../services/websocket';

export function useWebSocket(url) {
    const wsRef = useRef(null);
    const [isConnected, setIsConnected] = useState(false);

    useEffect(() => {
        // Créer l'instance
        wsRef.current = new WebSocketService(url);

        // Se connecter
        wsRef.current.connect()
            .then(() => setIsConnected(true))
            .catch(error => {
                console.error('Connexion échouée:', error);
                setIsConnected(false);
            });

        // Gérer la déconnexion
        wsRef.current.on('max_reconnect', () => {
            setIsConnected(false);
        });

        // Nettoyage
        return () => {
            if (wsRef.current) {
                wsRef.current.disconnect();
            }
        };
    }, [url]);

    const send = (type, data) => {
        wsRef.current?.send(type, data);
    };

    const on = (event, callback) => {
        wsRef.current?.on(event, callback);
    };

    const off = (event, callback) => {
        wsRef.current?.off(event, callback);
    };

    return {
        send,
        on,
        off,
        isConnected,
        ws: wsRef.current
    };
}
```

## 6.4 Mercure : solution moderne

### Introduction à Mercure

Imaginez que vous voulez créer un système de notifications pour votre application. Avec les WebSockets classiques, vous
devez gérer vous-même le serveur, la scalabilité, la reconnexion, la sécurité... C'est complexe ! Mercure est comme un
service postal automatisé : vous lui donnez vos messages, il s'occupe de les distribuer efficacement à tous les
destinataires.

**Mercure est :**

- Un protocole open-source basé sur Server-Sent Events
- Un hub de distribution de mises à jour en temps réel
- Compatible avec tous les frameworks et langages
- Intégré nativement avec Symfony
- Scalable et performant

**Architecture Mercure :**

```mermaid
graph LR
    A[Application Symfony] -->|Publie| B[Hub Mercure]
    B -->|SSE| C[Client React 1]
    B -->|SSE| D[Client React 2]
    B -->|SSE| E[Client React 3]
    style B fill: #f9f, stroke: #333, stroke-width: 4px
```

### Avantages de Mercure

**Par rapport aux WebSockets classiques :**

- Pas besoin de gérer un serveur WebSocket
- Reconnexion automatique
- Authorization intégrée (JWT)
- Compatible avec tous les proxys HTTP
- Découverte automatique (Well-Known URL)

**Par rapport aux SSE manuels :**

- Hub centralisé
- Gestion automatique des abonnements
- Support des topics privés
- Historique des événements manqués

### Installation du hub Mercure

**Avec Docker (recommandé) :**

```yaml
# docker-compose.yml

services:
  mercure:
    image: dunglas/mercure
    restart: unless-stopped
    environment:
      # Configuration du hub
      SERVER_NAME: ':80'
      MERCURE_PUBLISHER_JWT_KEY: '!ChangeThisMercureHubJWTSecretKey!'
      MERCURE_SUBSCRIBER_JWT_KEY: '!ChangeThisMercureHubJWTSecretKey!'
      # Autoriser les requêtes anonymes
      MERCURE_EXTRA_DIRECTIVES: |
        anonymous
        cors_origins *
    ports:
      - "3000:80"
    volumes:
      - mercure_data:/data
      - mercure_config:/config

volumes:
  mercure_data:
  mercure_config:
```

**Démarrage :**

```bash
docker-compose up -d mercure
```

Le hub est accessible sur `http://localhost:3000/.well-known/mercure`

> En production, utilisez des clés JWT sécurisées et configurez CORS correctement !
> {style="warning"}

### Configuration Symfony avec Mercure

**Installation du bundle :**

```bash
composer require symfony/mercure-bundle
```

**Configuration :**

```yaml
# config/packages/mercure.yaml

mercure:
  hubs:
    default:
      url: '%env(MERCURE_URL)%'
      public_url: '%env(MERCURE_PUBLIC_URL)%'
      jwt:
        secret: '%env(MERCURE_JWT_SECRET)%'
        publish: [ '*' ]
```

**Variables d'environnement :**

```
# .env

# URL interne du hub (depuis le backend)
MERCURE_URL=http://mercure/.well-known/mercure

# URL publique (depuis le navigateur)
MERCURE_PUBLIC_URL=http://localhost:3000/.well-known/mercure

# Clé JWT (la même que dans docker-compose)
MERCURE_JWT_SECRET=!ChangeThisMercureHubJWTSecretKey!
```

### Publication de mises à jour

```php
<?php
// src/Service/NotificationService.php

namespace App\Service;

use Symfony\Component\Mercure\HubInterface;
use Symfony\Component\Mercure\Update;

class NotificationService
{
    public function __construct(
        private HubInterface $hub
    ) {}

    public function notifyUser(
        int $userId, 
        string $message
    ): void {
        // Le topic identifie le canal de notification
        $topic = "https://example.com/users/{$userId}/notifications";
        
        // Les données à envoyer
        $data = json_encode([
            'type' => 'notification',
            'message' => $message,
            'timestamp' => time(),
        ]);
        
        // Créer la mise à jour
        $update = new Update(
            $topic,
            $data,
            private: true  // Topic privé (nécessite auth)
        );
        
        // Publier
        $this->hub->publish($update);
    }

    public function broadcastToAll(string $message): void {
        // Topic public
        $topic = 'https://example.com/notifications/global';
        
        $data = json_encode([
            'type' => 'broadcast',
            'message' => $message,
            'timestamp' => time(),
        ]);
        
        $update = new Update(
            $topic,
            $data,
            private: false  // Topic public
        );
        
        $this->hub->publish($update);
    }
}
```

**Utilisation dans un contrôleur :**

```php
<?php
// src/Controller/NotificationController.php

namespace App\Controller;

use App\Service\NotificationService;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Annotation\Route;

class NotificationController extends AbstractController
{
    #[Route('/api/notify', methods: ['POST'])]
    public function notify(
        NotificationService $notificationService
    ): Response {
        $user = $this->getUser();
        
        $notificationService->notifyUser(
            $user->getId(),
            'Nouvelle notification pour vous !'
        );
        
        return $this->json([
            'status' => 'sent'
        ]);
    }
}
```

### Souscription côté client

**Hook React pour Mercure :**

```javascript
// hooks/useMercure.js

import {useEffect, useState} from 'react';

export function useMercure(topic, onMessage) {
    const [isConnected, setIsConnected] = useState(false);
    const [error, setError] = useState(null);

    useEffect(() => {
        // URL du hub Mercure (publique)
        const hubUrl = new URL(
            process.env.REACT_APP_MERCURE_PUBLIC_URL
        );

        // Ajouter le topic en paramètre
        hubUrl.searchParams.append('topic', topic);

        // Créer l'EventSource
        const eventSource = new EventSource(
            hubUrl.toString(),
            {withCredentials: true}
        );

        eventSource.onopen = () => {
            console.log('Mercure connecté à', topic);
            setIsConnected(true);
            setError(null);
        };

        eventSource.onmessage = (event) => {
            try {
                const data = JSON.parse(event.data);
                onMessage(data);
            } catch (err) {
                console.error('Erreur de parsing:', err);
            }
        };

        eventSource.onerror = (err) => {
            console.error('Mercure erreur:', err);
            setIsConnected(false);
            setError(err);
        };

        return () => {
            eventSource.close();
        };
    }, [topic, onMessage]);

    return {isConnected, error};
}
```

**Utilisation dans un composant :**

```javascript
// components/UserNotifications.jsx

import React, {useState} from 'react';
import {useMercure} from '../hooks/useMercure';

function UserNotifications({userId}) {
    const [notifications, setNotifications] = useState([]);

    // Topic privé pour cet utilisateur
    const topic = `https://example.com/users/${userId}/notifications`;

    const handleMessage = (data) => {
        setNotifications(prev => [data, ...prev]);

        // Afficher une notification navigateur
        if (Notification.permission === 'granted') {
            new Notification('Nouvelle notification', {
                body: data.message,
            });
        }
    };

    const {isConnected, error} = useMercure(
        topic,
        handleMessage
    );

    return (
        <div className="notifications-container">
            {error && (
                <div className="error">
                    Erreur de connexion
                </div>
            )}

            <div className="status">
                {isConnected ? '🟢 Connecté' : '🔴 Déconnecté'}
            </div>

            <div className="notifications-list">
                {notifications.map((notif, index) => (
                    <div key={index} className="notification">
                        <p>{notif.message}</p>
                        <small>
                            {new Date(notif.timestamp * 1000)
                                .toLocaleString()}
                        </small>
                    </div>
                ))}
            </div>
        </div>
    );
}

export default UserNotifications;
```

### Authorization et sécurité

Pour les topics privés, vous devez fournir un JWT valide :

```php
<?php
// src/Service/MercureAuthService.php

namespace App\Service;

use Lcobucci\JWT\Configuration;
use Lcobucci\JWT\Signer\Hmac\Sha256;
use Lcobucci\JWT\Signer\Key\InMemory;

class MercureAuthService
{
    public function __construct(
        private string $mercureJwtSecret
    ) {}

    public function generateToken(
        array $subscribe = [], 
        array $publish = []
    ): string {
        $config = Configuration::forSymmetricSigner(
            new Sha256(),
            InMemory::plainText($this->mercureJwtSecret)
        );
        
        $now = new \DateTimeImmutable();
        
        $token = $config->builder()
            ->issuedAt($now)
            ->expiresAt($now->modify('+1 hour'))
            ->withClaim('mercure', [
                'subscribe' => $subscribe,
                'publish' => $publish,
            ])
            ->getToken(
                $config->signer(), 
                $config->signingKey()
            );
        
        return $token->toString();
    }

    public function generateUserToken(int $userId): string
    {
        // Autoriser à s'abonner à ses propres notifications
        return $this->generateToken(
            subscribe: [
                "https://example.com/users/{$userId}/*"
            ]
        );
    }
}
```

**Endpoint pour obtenir le token :**

```php
<?php
// src/Controller/MercureController.php

namespace App\Controller;

use App\Service\MercureAuthService;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Annotation\Route;

class MercureController extends AbstractController
{
    #[Route('/api/mercure/token', methods: ['GET'])]
    public function getToken(
        MercureAuthService $mercureAuth
    ): Response {
        $user = $this->getUser();
        
        if (!$user) {
            return $this->json(
                ['error' => 'Non authentifié'], 
                401
            );
        }
        
        $token = $mercureAuth->generateUserToken(
            $user->getId()
        );
        
        return $this->json([
            'token' => $token
        ]);
    }
}
```

**Client React avec authorization :**

```javascript
// hooks/useMercureAuth.js

import {useEffect, useState} from 'react';
import axios from 'axios';

export function useMercureAuth(topic, onMessage) {
    const [isConnected, setIsConnected] = useState(false);
    const [error, setError] = useState(null);

    useEffect(() => {
        let eventSource = null;

        async function connect() {
            try {
                // Récupérer le token JWT
                const response = await axios.get(
                    '/api/mercure/token'
                );
                const token = response.data.token;

                // Construire l'URL avec le token
                const hubUrl = new URL(
                    process.env.REACT_APP_MERCURE_PUBLIC_URL
                );
                hubUrl.searchParams.append('topic', topic);

                // Créer EventSource avec header Authorization
                // Note: EventSource ne supporte pas les headers
                // On passe le token en cookie ou query param
                const urlWithToken = `${hubUrl.toString()}&authorization=${token}`;

                eventSource = new EventSource(urlWithToken);

                eventSource.onopen = () => {
                    setIsConnected(true);
                    setError(null);
                };

                eventSource.onmessage = (event) => {
                    const data = JSON.parse(event.data);
                    onMessage(data);
                };

                eventSource.onerror = (err) => {
                    setIsConnected(false);
                    setError(err);
                };
            } catch (err) {
                console.error('Erreur connexion Mercure:', err);
                setError(err);
            }
        }

        connect();

        return () => {
            if (eventSource) {
                eventSource.close();
            }
        };
    }, [topic, onMessage]);

    return {isConnected, error};
}
```

> Alternative : utilisez le cookie `.well-known/mercure` pour passer le JWT automatiquement.
> {style="tip"}

## 6.5 Intégration React

### Bibliothèques côté client

Pour les WebSockets, plusieurs bibliothèques facilitent l'intégration :

**Socket.io :**

- Abstraction haut niveau
- Fallback automatique (polling si WebSocket indisponible)
- Rooms et namespaces
- Reconnexion automatique

**SockJS :**

- Compatibilité maximale
- Multiples transports (WebSocket, XHR, iframe)
- API WebSocket-like

**Native WebSocket API :**

- Léger et standard
- Pas de dépendances
- Contrôle total

### Hooks personnalisés pour WebSocket/SSE

**Hook générique pour connexion temps réel :**

```javascript
// hooks/useRealtimeConnection.js

import {useEffect, useRef, useState, useCallback} from 'react';

export function useRealtimeConnection({
                                          url,
                                          type = 'websocket', // 'websocket' ou 'sse'
                                          onMessage,
                                          onOpen,
                                          onClose,
                                          onError,
                                          reconnect = true,
                                          maxReconnectAttempts = 5,
                                      }) {
    const connectionRef = useRef(null);
    const [isConnected, setIsConnected] = useState(false);
    const [reconnectAttempts, setReconnectAttempts] = useState(0);

    const connect = useCallback(() => {
        if (type === 'websocket') {
            connectionRef.current = new WebSocket(url);

            connectionRef.current.onopen = () => {
                setIsConnected(true);
                setReconnectAttempts(0);
                onOpen?.();
            };

            connectionRef.current.onmessage = (event) => {
                const data = JSON.parse(event.data);
                onMessage?.(data);
            };

            connectionRef.current.onerror = (error) => {
                onError?.(error);
            };

            connectionRef.current.onclose = () => {
                setIsConnected(false);
                onClose?.();

                if (reconnect &&
                    reconnectAttempts < maxReconnectAttempts) {
                    setTimeout(() => {
                        setReconnectAttempts(prev => prev + 1);
                        connect();
                    }, 1000 * (reconnectAttempts + 1));
                }
            };
        } else if (type === 'sse') {
            connectionRef.current = new EventSource(url);

            connectionRef.current.onopen = () => {
                setIsConnected(true);
                setReconnectAttempts(0);
                onOpen?.();
            };

            connectionRef.current.onmessage = (event) => {
                const data = JSON.parse(event.data);
                onMessage?.(data);
            };

            connectionRef.current.onerror = (error) => {
                setIsConnected(false);
                onError?.(error);

                // SSE reconnecte automatiquement
                // Sauf si on ferme la connexion
            };
        }
    }, [
        url,
        type,
        onMessage,
        onOpen,
        onClose,
        onError,
        reconnect,
        maxReconnectAttempts,
        reconnectAttempts
    ]);

    useEffect(() => {
        connect();

        return () => {
            if (connectionRef.current) {
                if (type === 'websocket') {
                    connectionRef.current.close();
                } else {
                    connectionRef.current.close();
                }
            }
        };
    }, [connect, type]);

    const send = useCallback((data) => {
        if (
            connectionRef.current &&
            type === 'websocket' &&
            connectionRef.current.readyState === WebSocket.OPEN
        ) {
            connectionRef.current.send(
                typeof data === 'string'
                    ? data
                    : JSON.stringify(data)
            );
        }
    }, [type]);

    return {
        isConnected,
        send,
        reconnectAttempts,
    };
}
```

**Utilisation :**

```javascript
// components/RealtimeDemo.jsx

import React, {useState} from 'react';
import {useRealtimeConnection} from '../hooks/useRealtimeConnection';

function RealtimeDemo() {
    const [messages, setMessages] = useState([]);
    const [input, setInput] = useState('');

    const {isConnected, send} = useRealtimeConnection({
        url: 'ws://localhost:8080',
        type: 'websocket',
        onMessage: (data) => {
            setMessages(prev => [...prev, data]);
        },
        onOpen: () => {
            console.log('Connecté !');
        },
        onError: (error) => {
            console.error('Erreur:', error);
        },
    });

    const handleSubmit = (e) => {
        e.preventDefault();

        if (input.trim() && isConnected) {
            send({
                type: 'message',
                content: input,
            });
            setInput('');
        }
    };

    return (
        <div>
            <div className="status">
                {isConnected ? '🟢' : '🔴'}
                {isConnected ? 'Connecté' : 'Déconnecté'}
            </div>

            <div className="messages">
                {messages.map((msg, i) => (
                    <div key={i}>{msg.content}</div>
                ))}
            </div>

            <form onSubmit={handleSubmit}>
                <input
                    value={input}
                    onChange={(e) => setInput(e.target.value)}
                    disabled={!isConnected}
                />
                <button type="submit" disabled={!isConnected}>
                    Envoyer
                </button>
            </form>
        </div>
    );
}

export default RealtimeDemo;
```

### Gestion de la reconnexion

**Stratégie de reconnexion exponentielle :**

```javascript
// utils/reconnection.js

export class ReconnectionManager {
    constructor(options = {}) {
        this.baseDelay = options.baseDelay || 1000;
        this.maxDelay = options.maxDelay || 30000;
        this.maxAttempts = options.maxAttempts || 10;
        this.attempts = 0;
        this.timeoutId = null;
    }

    getDelay() {
        // Backoff exponentiel avec jitter
        const exponentialDelay = Math.min(
            this.baseDelay * Math.pow(2, this.attempts),
            this.maxDelay
        );

        // Ajouter du jitter pour éviter les reconnexions
        // simultanées
        const jitter = Math.random() * 1000;

        return exponentialDelay + jitter;
    }

    scheduleReconnect(callback) {
        if (this.attempts >= this.maxAttempts) {
            console.error('Max tentatives atteint');
            return false;
        }

        const delay = this.getDelay();
        console.log(
            `Reconnexion dans ${delay}ms ` +
            `(tentative ${this.attempts + 1}/${this.maxAttempts})`
        );

        this.timeoutId = setTimeout(() => {
            this.attempts++;
            callback();
        }, delay);

        return true;
    }

    reset() {
        this.attempts = 0;
        if (this.timeoutId) {
            clearTimeout(this.timeoutId);
            this.timeoutId = null;
        }
    }

    cancel() {
        if (this.timeoutId) {
            clearTimeout(this.timeoutId);
            this.timeoutId = null;
        }
    }
}
```

**Hook avec reconnexion intelligente :**

```javascript
// hooks/useSmartWebSocket.js

import {useEffect, useRef, useState} from 'react';
import {ReconnectionManager} from '../utils/reconnection';

export function useSmartWebSocket(url) {
    const wsRef = useRef(null);
    const reconnectManagerRef = useRef(
        new ReconnectionManager()
    );
    const [isConnected, setIsConnected] = useState(false);
    const [lastError, setLastError] = useState(null);

    const connect = () => {
        wsRef.current = new WebSocket(url);

        wsRef.current.onopen = () => {
            console.log('WebSocket connecté');
            setIsConnected(true);
            setLastError(null);
            reconnectManagerRef.current.reset();
        };

        wsRef.current.onerror = (error) => {
            console.error('WebSocket erreur:', error);
            setLastError(error);
        };

        wsRef.current.onclose = (event) => {
            console.log('WebSocket fermé:', event.code);
            setIsConnected(false);

            // Ne pas reconnectersi fermeture normale
            if (event.code === 1000) {
                return;
            }

            // Tenter de se reconnecter
            reconnectManagerRef.current.scheduleReconnect(
                connect
            );
        };
    };

    useEffect(() => {
        connect();

        return () => {
            reconnectManagerRef.current.cancel();
            if (wsRef.current) {
                wsRef.current.close(1000);
            }
        };
    }, [url]);

    return {
        ws: wsRef.current,
        isConnected,
        lastError,
    };
}
```

### Gestion de l'état avec les événements temps réel

**Pattern Redux pour événements temps réel :**

```javascript
// store/realtimeSlice.js

import {createSlice} from '@reduxjs/toolkit';

const realtimeSlice = createSlice({
    name: 'realtime',
    initialState: {
        isConnected: false,
        messages: [],
        notifications: [],
        users: {},
    },
    reducers: {
        connectionEstablished: (state) => {
            state.isConnected = true;
        },
        connectionLost: (state) => {
            state.isConnected = false;
        },
        messageReceived: (state, action) => {
            state.messages.push(action.payload);
        },
        notificationReceived: (state, action) => {
            state.notifications.unshift(action.payload);
        },
        userJoined: (state, action) => {
            const {userId, username} = action.payload;
            state.users[userId] = {
                username,
                online: true,
                joinedAt: Date.now(),
            };
        },
        userLeft: (state, action) => {
            const {userId} = action.payload;
            if (state.users[userId]) {
                state.users[userId].online = false;
            }
        },
    },
});

export const {
    connectionEstablished,
    connectionLost,
    messageReceived,
    notificationReceived,
    userJoined,
    userLeft,
} = realtimeSlice.actions;

export default realtimeSlice.reducer;
```

**Middleware pour gérer les événements WebSocket :**

```javascript
// store/websocketMiddleware.js

import {
    connectionEstablished,
    connectionLost,
    messageReceived,
    notificationReceived,
    userJoined,
    userLeft,
} from './realtimeSlice';

export const websocketMiddleware = (ws) => {
    return (store) => {
        // Gérer les événements WebSocket
        ws.on('open', () => {
            store.dispatch(connectionEstablished());
        });

        ws.on('close', () => {
            store.dispatch(connectionLost());
        });

        ws.on('message', (data) => {
            const {type, ...payload} = data;

            switch (type) {
                case 'message':
                    store.dispatch(messageReceived(payload));
                    break;
                case 'notification':
                    store.dispatch(notificationReceived(payload));
                    break;
                case 'user_joined':
                    store.dispatch(userJoined(payload));
                    break;
                case 'user_left':
                    store.dispatch(userLeft(payload));
                    break;
            }
        });

        return (next) => (action) => {
            // Intercepter certaines actions pour envoyer
            // via WebSocket
            if (action.type === 'realtime/sendMessage') {
                ws.send({
                    type: 'message',
                    ...action.payload,
                });
            }

            return next(action);
        };
    };
};
```

## 6.6 Cas pratique : système de chat

### Architecture complète

Créons un système de chat complet avec toutes les fonctionnalités modernes.

**Architecture :**

```mermaid
graph TB
    subgraph Frontend
        A[React App]
        B[WebSocket Client]
        C[State Management]
    end

    subgraph Backend
        D[Symfony API]
        E[WebSocket Server]
        F[Redis Pub/Sub]
    end

    subgraph Database
        G[(PostgreSQL)]
        H[(Redis)]
    end

    A --> B
    B --> E
    A --> D
    D --> G
    E --> F
    F --> H
    D --> H
    style E fill: #f96, stroke: #333
    style F fill: #f96, stroke: #333
```

### Modèle de données

```php
<?php
// src/Entity/ChatRoom.php

namespace App\Entity;

use Doctrine\ORM\Mapping as ORM;
use Doctrine\Common\Collections\ArrayCollection;
use Doctrine\Common\Collections\Collection;

#[ORM\Entity]
#[ORM\Table(name: 'chat_rooms')]
class ChatRoom
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column(type: 'integer')]
    private ?int $id = null;

    #[ORM\Column(type: 'string', length: 255)]
    private string $name;

    #[ORM\Column(type: 'string', 
        length: 500, 
        nullable: true)]
    private ?string $description = null;

    #[ORM\Column(type: 'boolean')]
    private bool $isPrivate = false;

    #[ORM\OneToMany(
        mappedBy: 'room', 
        targetEntity: ChatMessage::class
    )]
    private Collection $messages;

    #[ORM\ManyToMany(
        targetEntity: User::class, 
        inversedBy: 'chatRooms'
    )]
    #[ORM\JoinTable(name: 'chat_room_members')]
    private Collection $members;

    #[ORM\Column(type: 'datetime')]
    private \DateTime $createdAt;

    public function __construct()
    {
        $this->messages = new ArrayCollection();
        $this->members = new ArrayCollection();
        $this->createdAt = new \DateTime();
    }

    // Getters et setters...
}
```

```php
<?php
// src/Entity/ChatMessage.php

namespace App\Entity;

use Doctrine\ORM\Mapping as ORM;

#[ORM\Entity]
#[ORM\Table(name: 'chat_messages')]
class ChatMessage
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column(type: 'integer')]
    private ?int $id = null;

    #[ORM\ManyToOne(
        targetEntity: ChatRoom::class, 
        inversedBy: 'messages'
    )]
    #[ORM\JoinColumn(nullable: false)]
    private ChatRoom $room;

    #[ORM\ManyToOne(targetEntity: User::class)]
    #[ORM\JoinColumn(nullable: false)]
    private User $author;

    #[ORM\Column(type: 'text')]
    private string $content;

    #[ORM\Column(type: 'datetime')]
    private \DateTime $createdAt;

    #[ORM\Column(type: 'datetime', nullable: true)]
    private ?\DateTime $editedAt = null;

    #[ORM\Column(type: 'boolean')]
    private bool $isDeleted = false;

    public function __construct()
    {
        $this->createdAt = new \DateTime();
    }

    // Getters et setters...
}
```

### Backend : API REST et WebSocket

**Contrôleur REST pour l'historique :**

```php
<?php
// src/Controller/ChatController.php

namespace App\Controller;

use App\Entity\ChatRoom;
use App\Entity\ChatMessage;
use App\Repository\ChatRoomRepository;
use App\Repository\ChatMessageRepository;
use Doctrine\ORM\EntityManagerInterface;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Annotation\Route;

#[Route('/api/chat')]
class ChatController extends AbstractController
{
    #[Route('/rooms', methods: ['GET'])]
    public function getRooms(
        ChatRoomRepository $roomRepository
    ): Response {
        $user = $this->getUser();
        
        // Récupérer les salons accessibles
        $rooms = $roomRepository
            ->findAccessibleByUser($user);
        
        return $this->json($rooms, 200, [], [
            'groups' => ['chat:read']
        ]);
    }

    #[Route('/rooms/{id}/messages', methods: ['GET'])]
    public function getMessages(
        ChatRoom $room,
        Request $request,
        ChatMessageRepository $messageRepository
    ): Response {
        // Vérifier l'accès
        $this->denyAccessUnlessGranted('view', $room);
        
        $page = $request->query->getInt('page', 1);
        $limit = 50;
        
        $messages = $messageRepository
            ->findByRoom(
                $room, 
                $page, 
                $limit
            );
        
        return $this->json($messages, 200, [], [
            'groups' => ['message:read']
        ]);
    }

    #[Route('/rooms/{id}/messages', methods: ['POST'])]
    public function postMessage(
        ChatRoom $room,
        Request $request,
        EntityManagerInterface $em
    ): Response {
        $this->denyAccessUnlessGranted('write', $room);
        
        $data = json_decode(
            $request->getContent(), 
            true
        );
        
        $message = new ChatMessage();
        $message->setRoom($room);
        $message->setAuthor($this->getUser());
        $message->setContent($data['content']);
        
        $em->persist($message);
        $em->flush();
        
        return $this->json($message, 201, [], [
            'groups' => ['message:read']
        ]);
    }
}
```

**Serveur WebSocket avec gestion des salons :**

```php
<?php
// src/WebSocket/ChatServer.php

namespace App\WebSocket;

use Ratchet\MessageComponentInterface;
use Ratchet\ConnectionInterface;
use Predis\Client as RedisClient;

class ChatServer implements MessageComponentInterface
{
    private \SplObjectStorage $clients;
    private array $rooms;
    private RedisClient $redis;

    public function __construct(RedisClient $redis)
    {
        $this->clients = new \SplObjectStorage;
        $this->rooms = [];
        $this->redis = $redis;
        
        // S'abonner aux événements Redis
        $this->listenToRedis();
    }

    private function listenToRedis(): void
    {
        // Dans un thread séparé ou avec ReactPHP
        $pubsub = $this->redis->pubSubLoop();
        $pubsub->subscribe('chat:*');
        
        foreach ($pubsub as $message) {
            if ($message->kind === 'message') {
                $this->handleRedisMessage(
                    $message->channel, 
                    $message->payload
                );
            }
        }
    }

    private function handleRedisMessage(
        string $channel, 
        string $payload
    ): void {
        // Extraire le room ID du channel
        // Format: chat:room:123
        preg_match('/chat:room:(\d+)/', $channel, $matches);
        $roomId = $matches[1] ?? null;
        
        if (!$roomId || !isset($this->rooms[$roomId])) {
            return;
        }
        
        // Broadcaster aux clients du salon
        foreach ($this->rooms[$roomId] as $client) {
            $client->send($payload);
        }
    }

    public function onOpen(ConnectionInterface $conn)
    {
        $this->clients->attach($conn, [
            'user' => null,
            'rooms' => [],
        ]);
        
        echo "Nouvelle connexion: {$conn->resourceId}\n";
    }

    public function onMessage(
        ConnectionInterface $from, 
        $message
    ) {
        $data = json_decode($message, true);
        
        switch ($data['type'] ?? null) {
            case 'auth':
                $this->handleAuth($from, $data);
                break;
            case 'join':
                $this->handleJoin($from, $data);
                break;
            case 'leave':
                $this->handleLeave($from, $data);
                break;
            case 'message':
                $this->handleMessage($from, $data);
                break;
            case 'typing':
                $this->handleTyping($from, $data);
                break;
        }
    }

    private function handleAuth(
        ConnectionInterface $conn, 
        array $data
    ): void {
        // Valider le token JWT
        // Récupérer les infos utilisateur
        
        $clientData = $this->clients[$conn];
        $clientData['user'] = [
            'id' => $data['userId'],
            'username' => $data['username'],
        ];
        $this->clients[$conn] = $clientData;
        
        $conn->send(json_encode([
            'type' => 'auth_success',
        ]));
    }

    private function handleJoin(
        ConnectionInterface $conn, 
        array $data
    ): void {
        $roomId = $data['roomId'];
        
        if (!isset($this->rooms[$roomId])) {
            $this->rooms[$roomId] = new \SplObjectStorage;
        }
        
        $this->rooms[$roomId]->attach($conn);
        
        $clientData = $this->clients[$conn];
        $clientData['rooms'][] = $roomId;
        $this->clients[$conn] = $clientData;
        
        // Notifier le salon
        $this->broadcastToRoom($roomId, [
            'type' => 'user_joined',
            'user' => $clientData['user'],
        ], $conn);
    }

    private function handleMessage(
        ConnectionInterface $from, 
        array $data
    ): void {
        $roomId = $data['roomId'];
        $content = $data['content'];
        
        $clientData = $this->clients[$from];
        
        // Publier sur Redis pour sync multi-instances
        $this->redis->publish(
            "chat:room:{$roomId}",
            json_encode([
                'type' => 'message',
                'roomId' => $roomId,
                'user' => $clientData['user'],
                'content' => $content,
                'timestamp' => time(),
            ])
        );
    }

    private function handleTyping(
        ConnectionInterface $from, 
        array $data
    ): void {
        $roomId = $data['roomId'];
        $isTyping = $data['isTyping'];
        
        $clientData = $this->clients[$from];
        
        $this->broadcastToRoom($roomId, [
            'type' => 'typing',
            'user' => $clientData['user'],
            'isTyping' => $isTyping,
        ], $from);
    }

    private function broadcastToRoom(
        string $roomId, 
        array $data,
        ?ConnectionInterface $exclude = null
    ): void {
        if (!isset($this->rooms[$roomId])) {
            return;
        }
        
        $message = json_encode($data);
        
        foreach ($this->rooms[$roomId] as $client) {
            if ($exclude !== $client) {
                $client->send($message);
            }
        }
    }

    public function onClose(ConnectionInterface $conn)
    {
        $clientData = $this->clients[$conn];
        
        // Quitter tous les salons
        foreach ($clientData['rooms'] as $roomId) {
            if (isset($this->rooms[$roomId])) {
                $this->rooms[$roomId]->detach($conn);
                
                $this->broadcastToRoom($roomId, [
                    'type' => 'user_left',
                    'user' => $clientData['user'],
                ]);
            }
        }
        
        $this->clients->detach($conn);
    }

    public function onError(
        ConnectionInterface $conn, 
        \Exception $e
    ) {
        echo "Erreur: {$e->getMessage()}\n";
        $conn->close();
    }
}
```

### Frontend React

**Hook pour le chat :**

```javascript
// hooks/useChat.js

import {useEffect, useReducer, useCallback} from 'react';
import WebSocketService from '../services/websocket';

const initialState = {
    rooms: [],
    currentRoom: null,
    messages: {},
    typingUsers: {},
    isConnected: false,
};

function chatReducer(state, action) {
    switch (action.type) {
        case 'CONNECTED':
            return {...state, isConnected: true};

        case 'DISCONNECTED':
            return {...state, isConnected: false};

        case 'SET_ROOMS':
            return {...state, rooms: action.payload};

        case 'SET_CURRENT_ROOM':
            return {...state, currentRoom: action.payload};

        case 'ADD_MESSAGE':
            const {roomId, message} = action.payload;
            return {
                ...state,
                messages: {
                    ...state.messages,
                    [roomId]: [
                        ...(state.messages[roomId] || []),
                        message,
                    ],
                },
            };

        case 'SET_TYPING':
            const {roomId: room, userId, isTyping} = action.payload;
            const roomTyping = state.typingUsers[room] || {};

            if (isTyping) {
                roomTyping[userId] = true;
            } else {
                delete roomTyping[userId];
            }

            return {
                ...state,
                typingUsers: {
                    ...state.typingUsers,
                    [room]: roomTyping,
                },
            };

        default:
            return state;
    }
}

export function useChat(userId, username) {
    const [state, dispatch] = useReducer(
        chatReducer,
        initialState
    );
    const wsRef = useRef(null);

    useEffect(() => {
        // Connexion WebSocket
        wsRef.current = new WebSocketService(
            'ws://localhost:8080'
        );

        wsRef.current.connect().then(() => {
            dispatch({type: 'CONNECTED'});

            // Authentification
            wsRef.current.send('auth', {
                userId,
                username,
            });
        });

        // Écouter les événements
        wsRef.current.on('message', (data) => {
            dispatch({
                type: 'ADD_MESSAGE',
                payload: {
                    roomId: data.roomId,
                    message: data,
                },
            });
        });

        wsRef.current.on('typing', (data) => {
            dispatch({
                type: 'SET_TYPING',
                payload: data,
            });
        });

        wsRef.current.on('user_joined', (data) => {
            // Gérer l'arrivée d'utilisateurs
        });

        wsRef.current.on('user_left', (data) => {
            // Gérer le départ d'utilisateurs
        });

        return () => {
            if (wsRef.current) {
                wsRef.current.disconnect();
            }
        };
    }, [userId, username]);

    const joinRoom = useCallback((roomId) => {
        wsRef.current?.send('join', {roomId});
        dispatch({
            type: 'SET_CURRENT_ROOM',
            payload: roomId
        });
    }, []);

    const leaveRoom = useCallback((roomId) => {
        wsRef.current?.send('leave', {roomId});
    }, []);

    const sendMessage = useCallback((roomId, content) => {
        wsRef.current?.send('message', {
            roomId,
            content
        });
    }, []);

    const sendTyping = useCallback((roomId, isTyping) => {
        wsRef.current?.send('typing', {
            roomId,
            isTyping
        });
    }, []);

    return {
        ...state,
        joinRoom,
        leaveRoom,
        sendMessage,
        sendTyping,
    };
}
```

**Composant Chat :**

```javascript
// components/Chat.jsx

import React, {useState, useEffect, useRef} from 'react';
import {useChat} from '../hooks/useChat';

function Chat({userId, username}) {
    const {
        rooms,
        currentRoom,
        messages,
        typingUsers,
        isConnected,
        joinRoom,
        sendMessage,
        sendTyping,
    } = useChat(userId, username);

    const [inputValue, setInputValue] = useState('');
    const messagesEndRef = useRef(null);
    const typingTimeoutRef = useRef(null);

    // Auto-scroll vers le bas
    useEffect(() => {
        messagesEndRef.current?.scrollIntoView({
            behavior: 'smooth'
        });
    }, [messages[currentRoom]]);

    const handleSubmit = (e) => {
        e.preventDefault();

        if (inputValue.trim() && currentRoom) {
            sendMessage(currentRoom, inputValue);
            setInputValue('');

            // Arrêter l'indicateur de frappe
            sendTyping(currentRoom, false);
        }
    };

    const handleInputChange = (e) => {
        setInputValue(e.target.value);

        // Indicateur de frappe
        sendTyping(currentRoom, true);

        // Arrêter après 2s d'inactivité
        if (typingTimeoutRef.current) {
            clearTimeout(typingTimeoutRef.current);
        }

        typingTimeoutRef.current = setTimeout(() => {
            sendTyping(currentRoom, false);
        }, 2000);
    };

    const currentMessages = messages[currentRoom] || [];
    const typingList = Object.keys(
        typingUsers[currentRoom] || {}
    );

    return (
        <div className="chat-container">
            <div className="sidebar">
                <h3>Salons</h3>
                {rooms.map(room => (
                    <div
                        key={room.id}
                        className={
                            currentRoom === room.id
                                ? 'room active'
                                : 'room'
                        }
                        onClick={() => joinRoom(room.id)}
                    >
                        {room.name}
                    </div>
                ))}
            </div>

            <div className="chat-main">
                <div className="chat-header">
                    <div className="status">
                        {isConnected ? '🟢' : '🔴'}
                    </div>
                    <h2>
                        {rooms.find(r => r.id === currentRoom)?.name}
                    </h2>
                </div>

                <div className="messages-container">
                    {currentMessages.map((msg, index) => (
                        <div key={index} className="message">
                            <strong>{msg.user.username}:</strong>
                            <span>{msg.content}</span>
                            <small>
                                {new Date(msg.timestamp * 1000)
                                    .toLocaleTimeString()}
                            </small>
                        </div>
                    ))}

                    {typingList.length > 0 && (
                        <div className="typing-indicator">
                            {typingList.join(', ')}
                            {typingList.length === 1
                                ? ' est en train d\'écrire...'
                                : ' sont en train d\'écrire...'}
                        </div>
                    )}

                    <div ref={messagesEndRef}/>
                </div>

                <form
                    className="message-input"
                    onSubmit={handleSubmit}
                >
                    <input
                        type="text"
                        value={inputValue}
                        onChange={handleInputChange}
                        placeholder="Écrivez un message..."
                        disabled={!isConnected || !currentRoom}
                    />
                    <button
                        type="submit"
                        disabled={!isConnected || !currentRoom}
                    >
                        Envoyer
                    </button>
                </form>
            </div>
        </div>
    );
}

export default Chat;
```

### Gestion des salons et utilisateurs

**Repository personnalisé :**

```php
<?php
// src/Repository/ChatRoomRepository.php

namespace App\Repository;

use App\Entity\ChatRoom;
use App\Entity\User;
use Doctrine\Bundle\DoctrineBundle\Repository\ServiceEntityRepository;
use Doctrine\Persistence\ManagerRegistry;

class ChatRoomRepository extends ServiceEntityRepository
{
    public function __construct(ManagerRegistry $registry)
    {
        parent::__construct($registry, ChatRoom::class);
    }

    /**
     * Trouve les salons accessibles par un utilisateur
     */
    public function findAccessibleByUser(
        User $user
    ): array {
        return $this->createQueryBuilder('r')
            ->leftJoin('r.members', 'm')
            ->where('r.isPrivate = :false')
            ->orWhere('m.id = :userId')
            ->setParameter('false', false)
            ->setParameter('userId', $user->getId())
            ->orderBy('r.name', 'ASC')
            ->getQuery()
            ->getResult();
    }

    /**
     * Vérifie si un utilisateur peut accéder
     */
    public function canUserAccess(
        ChatRoom $room, 
        User $user
    ): bool {
        if (!$room->getIsPrivate()) {
            return true;
        }
        
        return $room->getMembers()->contains($user);
    }
}
```

### Historique des messages

**Service pour charger l'historique :**

```javascript
// services/chatApi.js

import axios from 'axios';

class ChatAPI {
    async getRooms() {
        const response = await axios.get('/api/chat/rooms');
        return response.data;
    }

    async getMessages(roomId, page = 1) {
        const response = await axios.get(
            `/api/chat/rooms/${roomId}/messages`,
            {params: {page}}
        );
        return response.data;
    }

    async postMessage(roomId, content) {
        const response = await axios.post(
            `/api/chat/rooms/${roomId}/messages`,
            {content}
        );
        return response.data;
    }
}

export default new ChatAPI();
```

**Hook avec chargement de l'historique :**

```javascript
// hooks/useChatWithHistory.js

import {useEffect, useState} from 'react';
import {useChat} from './useChat';
import ChatAPI from '../services/chatApi';

export function useChatWithHistory(userId, username) {
    const chat = useChat(userId, username);
    const [isLoadingHistory, setIsLoadingHistory] = useState(false);

    // Charger les salons au démarrage
    useEffect(() => {
        ChatAPI.getRooms().then(rooms => {
            dispatch({type: 'SET_ROOMS', payload: rooms});
        });
    }, []);

    // Charger l'historique quand on rejoint un salon
    const joinRoomWithHistory = async (roomId) => {
        setIsLoadingHistory(true);

        try {
            const messages = await ChatAPI.getMessages(roomId);

            // Ajouter les messages à l'état
            messages.forEach(message => {
                dispatch({
                    type: 'ADD_MESSAGE',
                    payload: {roomId, message},
                });
            });

            // Rejoindre le salon WebSocket
            chat.joinRoom(roomId);
        } catch (error) {
            console.error('Erreur chargement historique:', error);
        } finally {
            setIsLoadingHistory(false);
        }
    };

    return {
        ...chat,
        joinRoom: joinRoomWithHistory,
        isLoadingHistory,
    };
}
```

### Notifications de présence

**Indicateur de présence :**

```javascript
// components/PresenceIndicator.jsx

import React from 'react';

function PresenceIndicator({users, onlineUsers}) {
    return (
        <div className="presence-list">
            <h4>Utilisateurs en ligne</h4>
            <ul>
                {users.map(user => (
                    <li key={user.id}>
                        <span className={
                            onlineUsers.includes(user.id)
                                ? 'status online'
                                : 'status offline'
                        }>
                            {onlineUsers.includes(user.id) ? '🟢' : '⚫'}
                        </span>
                        {user.username}
                    </li>
                ))}
            </ul>
        </div>
    );
}

export default PresenceIndicator;
```

### Indicateurs de frappe

Le code pour gérer les indicateurs de frappe a déjà été intégré dans les exemples précédents. Voici un composant dédié :

```javascript
// components/TypingIndicator.jsx

import React from 'react';

function TypingIndicator({typingUsers}) {
    if (typingUsers.length === 0) {
        return null;
    }

    let text;
    if (typingUsers.length === 1) {
        text = `${typingUsers[0]} est en train d'écrire...`;
    } else if (typingUsers.length === 2) {
        text = `${typingUsers[0]} et ${typingUsers[1]} sont en train d'écrire...`;
    } else {
        text = `${typingUsers.length} personnes sont en train d'écrire...`;
    }

    return (
        <div className="typing-indicator">
            <div className="typing-dots">
                <span></span>
                <span></span>
                <span></span>
            </div>
            <span>{text}</span>
        </div>
    );
}

export default TypingIndicator;
```

**CSS pour l'animation :**

```css
.typing-indicator {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 8px;
    color: #666;
    font-size: 14px;
}

.typing-dots {
    display: flex;
    gap: 4px;
}

.typing-dots span {
    width: 6px;
    height: 6px;
    background-color: #999;
    border-radius: 50%;
    animation: typing 1.4s infinite;
}

.typing-dots span:nth-child(2) {
    animation-delay: 0.2s;
}

.typing-dots span:nth-child(3) {
    animation-delay: 0.4s;
}

@keyframes typing {
    0%, 60%, 100% {
        transform: translateY(0);
        opacity: 0.5;
    }
    30% {
        transform: translateY(-10px);
        opacity: 1;
    }
}
```

## 6.7 Cas pratique : notifications en temps réel

### Système de notifications push

**Modèle de notification :**

```php
<?php
// src/Entity/Notification.php

namespace App\Entity;

use Doctrine\ORM\Mapping as ORM;

#[ORM\Entity]
#[ORM\Table(name: 'notifications')]
class Notification
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column(type: 'integer')]
    private ?int $id = null;

    #[ORM\ManyToOne(targetEntity: User::class)]
    #[ORM\JoinColumn(nullable: false)]
    private User $user;

    #[ORM\Column(type: 'string', length: 50)]
    private string $type; // 'info', 'success', 'warning', 'error'

    #[ORM\Column(type: 'string', length: 255)]
    private string $title;

    #[ORM\Column(type: 'text')]
    private string $message;

    #[ORM\Column(type: 'json', nullable: true)]
    private ?array $data = null;

    #[ORM\Column(type: 'boolean')]
    private bool $isRead = false;

    #[ORM\Column(type: 'datetime')]
    private \DateTime $createdAt;

    #[ORM\Column(type: 'datetime', nullable: true)]
    private ?\DateTime $readAt = null;

    public function __construct()
    {
        $this->createdAt = new \DateTime();
    }

    // Getters et setters...
}
```

**Service de notification :**

```php
<?php
// src/Service/NotificationService.php

namespace App\Service;

use App\Entity\Notification;
use App\Entity\User;
use Doctrine\ORM\EntityManagerInterface;
use Symfony\Component\Mercure\HubInterface;
use Symfony\Component\Mercure\Update;

class NotificationService
{
    public function __construct(
        private EntityManagerInterface $em,
        private HubInterface $mercureHub
    ) {}

    public function notify(
        User $user,
        string $type,
        string $title,
        string $message,
        ?array $data = null
    ): Notification {
        // Créer en base
        $notification = new Notification();
        $notification->setUser($user);
        $notification->setType($type);
        $notification->setTitle($title);
        $notification->setMessage($message);
        $notification->setData($data);

        $this->em->persist($notification);
        $this->em->flush();

        // Envoyer en temps réel via Mercure
        $this->sendRealtime($user, $notification);

        return $notification;
    }

    private function sendRealtime(
        User $user, 
        Notification $notification
    ): void {
        $topic = "https://example.com/users/{$user->getId()}/notifications";

        $payload = [
            'id' => $notification->getId(),
            'type' => $notification->getType(),
            'title' => $notification->getTitle(),
            'message' => $notification->getMessage(),
            'data' => $notification->getData(),
            'createdAt' => $notification->getCreatedAt()
                ->format('c'),
        ];

        $update = new Update(
            $topic,
            json_encode($payload),
            private: true
        );

        $this->mercureHub->publish($update);
    }

    public function markAsRead(
        Notification $notification
    ): void {
        $notification->setIsRead(true);
        $notification->setReadAt(new \DateTime());

        $this->em->flush();
    }

    public function getUnreadCount(User $user): int
    {
        return $this->em
            ->getRepository(Notification::class)
            ->count([
                'user' => $user,
                'isRead' => false,
            ]);
    }
}
```

### Toast et alertes

**Hook pour les toasts :**

```javascript
// hooks/useToast.js

import {useState, useCallback} from 'react';

export function useToast() {
    const [toasts, setToasts] = useState([]);

    const addToast = useCallback((toast) => {
        const id = Date.now() + Math.random();
        const newToast = {
            id,
            type: toast.type || 'info',
            title: toast.title,
            message: toast.message,
            duration: toast.duration || 5000,
        };

        setToasts(prev => [...prev, newToast]);

        // Auto-dismiss
        if (newToast.duration > 0) {
            setTimeout(() => {
                removeToast(id);
            }, newToast.duration);
        }

        return id;
    }, []);

    const removeToast = useCallback((id) => {
        setToasts(prev => prev.filter(t => t.id !== id));
    }, []);

    return {
        toasts,
        addToast,
        removeToast,
    };
}
```

**Composant Toast :**

```javascript
// components/ToastContainer.jsx

import React from 'react';
import './ToastContainer.css';

function Toast({toast, onClose}) {
    const icons = {
        info: 'ℹ️',
        success: '✅',
        warning: '⚠️',
        error: '❌',
    };

    return (
        <div className={`toast toast-${toast.type}`}>
            <div className="toast-icon">
                {icons[toast.type]}
            </div>
            <div className="toast-content">
                <div className="toast-title">{toast.title}</div>
                <div className="toast-message">{toast.message}</div>
            </div>
            <button
                className="toast-close"
                onClick={() => onClose(toast.id)}
            >
                ×
            </button>
        </div>
    );
}

function ToastContainer({toasts, onClose}) {
    return (
        <div className="toast-container">
            {toasts.map(toast => (
                <Toast
                    key={toast.id}
                    toast={toast}
                    onClose={onClose}
                />
            ))}
        </div>
    );
}

export default ToastContainer;
```

**Intégration avec notifications temps réel :**

```javascript
// components/NotificationManager.jsx

import React from 'react';
import {useMercure} from '../hooks/useMercure';
import {useToast} from '../hooks/useToast';
import ToastContainer from './ToastContainer';

function NotificationManager({userId}) {
    const {toasts, addToast, removeToast} = useToast();

    const topic = `https://example.com/users/${userId}/notifications`;

    useMercure(topic, (notification) => {
        // Afficher un toast
        addToast({
            type: notification.type,
            title: notification.title,
            message: notification.message,
        });

        // Notification navigateur
        if (Notification.permission === 'granted') {
            new Notification(notification.title, {
                body: notification.message,
                icon: '/icon.png',
            });
        }
    });

    return (
        <ToastContainer
            toasts={toasts}
            onClose={removeToast}
        />
    );
}

export default NotificationManager;
```

### Badge de compteur

**Hook pour le compteur non-lu :**

```javascript
// hooks/useNotificationCount.js

import {useState, useEffect} from 'react';
import axios from 'axios';
import {useMercure} from './useMercure';

export function useNotificationCount(userId) {
    const [count, setCount] = useState(0);

    // Charger le compteur initial
    useEffect(() => {
        axios.get('/api/notifications/unread-count')
            .then(response => {
                setCount(response.data.count);
            });
    }, []);

    // Mettre à jour en temps réel
    const topic = `https://example.com/users/${userId}/notifications`;

    useMercure(topic, (notification) => {
        setCount(prev => prev + 1);
    });

    const markAsRead = async (notificationId) => {
        await axios.post(
            `/api/notifications/${notificationId}/read`
        );
        setCount(prev => Math.max(0, prev - 1));
    };

    const markAllAsRead = async () => {
        await axios.post('/api/notifications/read-all');
        setCount(0);
    };

    return {
        count,
        markAsRead,
        markAllAsRead,
    };
}
```

**Composant Badge :**

```javascript
// components/NotificationBadge.jsx

import React from 'react';
import {useNotificationCount} from '../hooks/useNotificationCount';
import './NotificationBadge.css';

function NotificationBadge({userId}) {
    const {count} = useNotificationCount(userId);

    return (
        <div className="notification-badge">
            <button className="notification-button">
                🔔
                {count > 0 && (
                    <span className="badge-count">
                        {count > 99 ? '99+' : count}
                    </span>
                )}
            </button>
        </div>
    );
}

export default NotificationBadge;
```

### Marquage comme lu

**API endpoint :**

```php
<?php
// src/Controller/NotificationController.php

namespace App\Controller;

use App\Entity\Notification;
use App\Service\NotificationService;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Annotation\Route;

#[Route('/api/notifications')]
class NotificationController extends AbstractController
{
    #[Route('/{id}/read', methods: ['POST'])]
    public function markAsRead(
        Notification $notification,
        NotificationService $notificationService
    ): Response {
        $this->denyAccessUnlessGranted('view', $notification);

        $notificationService->markAsRead($notification);

        return $this->json(['status' => 'ok']);
    }

    #[Route('/read-all', methods: ['POST'])]
    public function markAllAsRead(
        NotificationService $notificationService
    ): Response {
        $user = $this->getUser();

        // Marquer toutes comme lues
        $qb = $this->getDoctrine()
            ->getRepository(Notification::class)
            ->createQueryBuilder('n')
            ->update()
            ->set('n.isRead', ':true')
            ->set('n.readAt', ':now')
            ->where('n.user = :user')
            ->andWhere('n.isRead = :false')
            ->setParameter('true', true)
            ->setParameter('false', false)
            ->setParameter('now', new \DateTime())
            ->setParameter('user', $user);

        $qb->getQuery()->execute();

        return $this->json(['status' => 'ok']);
    }

    #[Route('/unread-count', methods: ['GET'])]
    public function getUnreadCount(
        NotificationService $notificationService
    ): Response {
        $user = $this->getUser();
        $count = $notificationService->getUnreadCount($user);

        return $this->json(['count' => $count]);
    }
}
```

## 6.8 Performance et scalabilité

### Gestion de nombreuses connexions

Quand votre application grandit, vous devez gérer potentiellement des milliers de connexions simultanées. C'est comme
gérer un grand restaurant : au début, un serveur suffit, mais quand la salle se remplit, vous avez besoin
d'organisation.

**Problématiques :**

- Limite des connexions par serveur
- Consommation mémoire
- Synchronisation entre instances
- Distribution de charge

**Solutions :**

```mermaid
graph TB
    A[Load Balancer] --> B[WS Server 1]
    A --> C[WS Server 2]
    A --> D[WS Server 3]
    B --> E[Redis Pub/Sub]
    C --> E
    D --> E
    style E fill: #f96, stroke: #333
```

### Load balancing avec sticky sessions

Pour les WebSockets, vous devez maintenir la même connexion entre un client et un serveur. C'est le concept de "sticky
session".

**Configuration Nginx :**

```nginx
# nginx.conf

upstream websocket {
    ip_hash;  # Sticky sessions basées sur l'IP
    
    server ws1.example.com:8080;
    server ws2.example.com:8080;
    server ws3.example.com:8080;
}

server {
    listen 80;
    server_name ws.example.com;

    location / {
        proxy_pass http://websocket;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        
        # Timeouts
        proxy_read_timeout 86400;
        proxy_send_timeout 86400;
    }
}
```

**Alternative : sticky basée sur cookie :**

```nginx
upstream websocket {
    least_conn;  # Connexion au serveur le moins chargé
    
    server ws1.example.com:8080;
    server ws2.example.com:8080;
}

map $cookie_route $backend_server {
    "1" ws1.example.com:8080;
    "2" ws2.example.com:8080;
    default ws1.example.com:8080;
}

server {
    location / {
        proxy_pass http://$backend_server;
        # ... autres directives
    }
}
```

### Redis pub/sub pour la synchronisation

Pour synchroniser plusieurs instances de serveur WebSocket, utilisez Redis Pub/Sub :

**Architecture :**

Quand un utilisateur envoie un message :

1. Le serveur WebSocket reçoit le message
2. Il le publie sur un canal Redis
3. Tous les serveurs abonnés au canal le reçoivent
4. Chaque serveur le transmet à ses clients connectés

**Implémentation avec ReactPHP :**

```php
<?php
// src/WebSocket/ScalableWebSocketServer.php

namespace App\WebSocket;

use Ratchet\ConnectionInterface;
use Ratchet\MessageComponentInterface;
use Clue\React\Redis\Client as RedisClient;
use React\EventLoop\LoopInterface;

class ScalableWebSocketServer 
    implements MessageComponentInterface
{
    private \SplObjectStorage $clients;
    private RedisClient $redis;
    private RedisClient $subscriber;

    public function __construct(
        LoopInterface $loop,
        string $redisUrl
    ) {
        $this->clients = new \SplObjectStorage;
        
        // Connexion Redis pour publier
        $factory = new \Clue\React\Redis\Factory($loop);
        $this->redis = $factory->createLazyClient($redisUrl);
        
        // Connexion Redis pour s'abonner
        $this->subscriber = $factory->createLazyClient($redisUrl);
        
        // S'abonner aux événements Redis
        $this->subscribeToRedis();
    }

    private function subscribeToRedis(): void
    {
        $this->subscriber->on('message', function ($channel, $payload) {
            $data = json_decode($payload, true);
            
            // Ne pas renvoyer aux clients du même serveur
            $serverId = $data['serverId'] ?? null;
            $currentServerId = getenv('SERVER_ID');
            
            if ($serverId === $currentServerId) {
                return;
            }
            
            // Broadcaster aux clients locaux
            $this->broadcastToClients($data);
        });
        
        $this->subscriber->subscribe('websocket:broadcast');
    }

    public function onMessage(
        ConnectionInterface $from, 
        $message
    ) {
        $data = json_decode($message, true);
        
        // Ajouter l'ID du serveur
        $data['serverId'] = getenv('SERVER_ID');
        
        // Publier sur Redis
        $this->redis->publish(
            'websocket:broadcast',
            json_encode($data)
        );
        
        // Broadcaster localement
        $this->broadcastToClients($data);
    }

    private function broadcastToClients(array $data): void
    {
        $message = json_encode($data);
        
        foreach ($this->clients as $client) {
            $client->send($message);
        }
    }

    // ... autres méthodes
}
```

### Monitoring des connexions

**Service de monitoring :**

```php
<?php
// src/Service/WebSocketMonitor.php

namespace App\Service;

use Predis\Client as RedisClient;

class WebSocketMonitor
{
    public function __construct(
        private RedisClient $redis
    ) {}

    public function recordConnection(
        string $serverId
    ): void {
        $key = "ws:stats:{$serverId}:connections";
        $this->redis->incr($key);
        $this->redis->expire($key, 3600);
    }

    public function recordDisconnection(
        string $serverId
    ): void {
        $key = "ws:stats:{$serverId}:connections";
        $this->redis->decr($key);
    }

    public function getTotalConnections(): int
    {
        $keys = $this->redis->keys('ws:stats:*:connections');
        $total = 0;
        
        foreach ($keys as $key) {
            $total += (int) $this->redis->get($key);
        }
        
        return $total;
    }

    public function getServerStats(): array
    {
        $keys = $this->redis->keys('ws:stats:*:connections');
        $stats = [];
        
        foreach ($keys as $key) {
            preg_match('/ws:stats:(.*):connections/', $key, $matches);
            $serverId = $matches[1];
            
            $stats[$serverId] = [
                'connections' => (int) $this->redis->get($key),
            ];
        }
        
        return $stats;
    }
}
```

**Dashboard de monitoring :**

```php
<?php
// src/Controller/MonitoringController.php

namespace App\Controller;

use App\Service\WebSocketMonitor;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Annotation\Route;

class MonitoringController extends AbstractController
{
    #[Route('/admin/websocket-stats', methods: ['GET'])]
    public function stats(
        WebSocketMonitor $monitor
    ): Response {
        return $this->json([
            'total' => $monitor->getTotalConnections(),
            'servers' => $monitor->getServerStats(),
        ]);
    }
}
```

## 6.9 Sécurité

### Authentification des connexions

**Avec JWT dans WebSocket :**

```javascript
// Client-side
const token = localStorage.getItem('jwt');
const ws = new WebSocket(
    `ws://localhost:8080?token=${token}`
);
```

```php
<?php
// Server-side

namespace App\WebSocket;

use Ratchet\ConnectionInterface;
use Ratchet\MessageComponentInterface;
use Firebase\JWT\JWT;
use Firebase\JWT\Key;

class SecureWebSocketServer 
    implements MessageComponentInterface
{
    private string $jwtSecret;

    public function __construct(string $jwtSecret)
    {
        $this->jwtSecret = $jwtSecret;
    }

    public function onOpen(ConnectionInterface $conn)
    {
        // Extraire le token de la query string
        $queryString = $conn->httpRequest->getUri()->getQuery();
        parse_str($queryString, $query);
        
        $token = $query['token'] ?? null;
        
        if (!$token) {
            $conn->close();
            return;
        }
        
        try {
            // Valider le JWT
            $decoded = JWT::decode(
                $token,
                new Key($this->jwtSecret, 'HS256')
            );
            
            // Stocker les infos utilisateur
            $conn->user = $decoded->user;
            
            echo "Connexion authentifiée: {$decoded->user->id}\n";
            
        } catch (\Exception $e) {
            echo "Token invalide: {$e->getMessage()}\n";
            $conn->close();
        }
    }
    
    // ... autres méthodes
}
```

### Validation des messages

**Validation côté serveur :**

```php
<?php
// src/WebSocket/Validator/MessageValidator.php

namespace App\WebSocket\Validator;

class MessageValidator
{
    public function validate(array $data): bool
    {
        // Vérifier la structure
        if (!isset($data['type'])) {
            return false;
        }
        
        // Vérifier selon le type
        switch ($data['type']) {
            case 'message':
                return $this->validateMessage($data);
            case 'join':
                return $this->validateJoin($data);
            default:
                return false;
        }
    }

    private function validateMessage(array $data): bool
    {
        if (!isset($data['content']) || 
            !is_string($data['content'])) {
            return false;
        }
        
        // Limite de longueur
        if (strlen($data['content']) > 1000) {
            return false;
        }
        
        // Pas de contenu vide
        if (trim($data['content']) === '') {
            return false;
        }
        
        return true;
    }

    private function validateJoin(array $data): bool
    {
        return isset($data['roomId']) && 
               is_numeric($data['roomId']);
    }
}
```

**Sanitization :**

```php
<?php
// src/WebSocket/Sanitizer/MessageSanitizer.php

namespace App\WebSocket\Sanitizer;

class MessageSanitizer
{
    public function sanitize(string $content): string
    {
        // Supprimer les balises HTML
        $content = strip_tags($content);
        
        // Encoder les entités HTML
        $content = htmlspecialchars(
            $content, 
            ENT_QUOTES, 
            'UTF-8'
        );
        
        // Trim
        $content = trim($content);
        
        return $content;
    }
}
```

### Rate limiting

**Limitation par utilisateur :**

```php
<?php
// src/WebSocket/RateLimiter.php

namespace App\WebSocket;

use Predis\Client as RedisClient;

class RateLimiter
{
    public function __construct(
        private RedisClient $redis,
        private int $maxRequests = 10,
        private int $windowSeconds = 60
    ) {}

    public function isAllowed(string $userId): bool
    {
        $key = "ratelimit:{$userId}";
        $current = (int) $this->redis->get($key);
        
        if ($current >= $this->maxRequests) {
            return false;
        }
        
        $this->redis->incr($key);
        $this->redis->expire($key, $this->windowSeconds);
        
        return true;
    }

    public function getRemainingRequests(string $userId): int
    {
        $key = "ratelimit:{$userId}";
        $current = (int) $this->redis->get($key);
        
        return max(0, $this->maxRequests - $current);
    }
}
```

**Utilisation dans le serveur :**

```php
<?php
// src/WebSocket/RateLimitedServer.php

public function onMessage(
    ConnectionInterface $from, 
    $message
) {
    $userId = $from->user->id ?? null;
    
    if (!$userId) {
        $from->close();
        return;
    }
    
    // Vérifier le rate limit
    if (!$this->rateLimiter->isAllowed($userId)) {
        $from->send(json_encode([
            'type' => 'error',
            'message' => 'Rate limit dépassé',
        ]));
        return;
    }
    
    // Traiter le message normalement
    // ...
}
```

### Protection contre les attaques

**XSS (Cross-Site Scripting) :**

- Sanitiser tous les messages avant de les afficher
- Utiliser `textContent` au lieu de `innerHTML`
- Encoder les entités HTML

**CSRF (Cross-Site Request Forgery) :**

- Valider l'origine de la connexion WebSocket
- Utiliser des tokens CSRF pour les requêtes HTTP

**Injection :**

- Valider et sanitiser tous les inputs
- Utiliser des requêtes préparées pour la base de données

**DoS (Denial of Service) :**

- Rate limiting
- Limites de taille des messages
- Timeouts pour les connexions inactives

## Conclusion

Félicitations ! Vous avez parcouru l'univers fascinant du temps réel sur le web. De la simple notification aux systèmes
de chat complexes, vous disposez maintenant des connaissances pour créer des applications interactives et engageantes.

### Ce que vous avez appris

Vous maîtrisez désormais :

- Les différentes technologies de communication temps réel (SSE, WebSockets, Mercure)
- L'implémentation de Server-Sent Events avec Symfony et React
- La création de serveurs WebSocket avec Ratchet
- L'utilisation de Mercure pour une solution moderne
- Le développement de fonctionnalités temps réel complètes (chat, notifications)
- La gestion de la performance et de la scalabilité
- La sécurisation des communications temps réel

<!--
### Aller plus loin

Le temps réel ouvre de nombreuses possibilités :

**Technologies avancées :**

- **WebRTC** pour la communication peer-to-peer (audio/vidéo)
- **GraphQL Subscriptions** pour des requêtes temps réel
- **gRPC streaming** pour des performances optimales

**Patterns d'architecture :**

- **CQRS** (Command Query Responsibility Segregation) avec événements
- **Event Sourcing** pour l'historique complet
- **Microservices** communiquant en temps réel
-->

**Outils et plateformes :**

- **Pusher**, **Ably**, **PubNub** : solutions SaaS temps réel
- **Socket.io** : abstraction WebSocket populaire
- **SignalR** : solution Microsoft pour .NET

**Ressources recommandées :**

- Documentation Mercure : https://mercure.rocks
- Ratchet : http://socketo.me
- WebSocket RFC 6455 : https://tools.ietf.org/html/rfc6455
- MDN WebSocket API : https://developer.mozilla.org/en-US/docs/Web/API/WebSocket

> Le temps réel transforme l'expérience utilisateur. Utilisez-le judicieusement là où il apporte une vraie valeur, sans
> surcharger inutilement votre infrastructure.
> {style="tip"}

## Questions techniques d'examen

### Question 1 : Différences entre technologies

**Q : Quelles sont les principales différences entre Server-Sent Events (SSE) et WebSockets ? Dans quels cas d'usage
privilégieriez-vous l'un plutôt que l'autre ?**

**Réponse suggérée :**

SSE (Server-Sent Events) :

- Communication unidirectionnelle (serveur → client)
- Utilise HTTP standard (compatible proxys/firewalls)
- Reconnexion automatique intégrée
- Léger et simple à implémenter
- Limité à 6 connexions par domaine (HTTP/1.1)
- Format texte uniquement

WebSockets :

- Communication bidirectionnelle full-duplex
- Protocole dédié (ws:// ou wss://)
- Nécessite gestion manuelle de la reconnexion
- Plus complexe mais plus flexible
- Pas de limite de connexions
- Support binaire et texte

Cas d'usage SSE : notifications, flux d'actualités, tableaux de bord, tout ce qui est principalement unidirectionnel du
serveur vers le client.

Cas d'usage WebSockets : chat, jeux en temps réel, collaboration simultanée, tout ce qui nécessite une communication
bidirectionnelle fréquente.

### Question 2 : Architecture Mercure

**Q : Expliquez l'architecture de Mercure et ses avantages par rapport à une implémentation WebSocket custom.**

**Réponse suggérée :**

Mercure est un protocole basé sur SSE avec un hub centralisé qui gère la distribution des mises à jour en temps réel.

Architecture :

- L'application backend publie des mises à jour sur le hub Mercure
- Le hub distribue ces mises à jour aux clients abonnés via SSE
- Les clients s'abonnent à des topics spécifiques
- Support JWT pour l'authorization

Avantages :

1. **Pas de serveur WebSocket à gérer** : le hub est standalone
2. **Scalabilité** : le hub gère la complexité de la distribution
3. **Sécurité intégrée** : authorization via JWT
4. **Historique** : possibilité de récupérer les événements manqués
5. **Discovery** : Well-Known URL pour la découverte automatique
6. **Compatibilité** : basé sur SSE donc compatible proxys HTTP

### Question 3 : Reconnexion

**Q : Comment gérer la reconnexion automatique dans une application WebSocket ? Quelles stratégies de backoff
utiliseriez-vous ?**

**Réponse suggérée :**

Stratégies de reconnexion :

1. **Backoff exponentiel** : augmenter progressivement le délai entre les tentatives

```
Tentative 1 : 1s
Tentative 2 : 2s
Tentative 3 : 4s
Tentative 4 : 8s
...
Max : 30s
```

2. **Jitter** : ajouter une variation aléatoire pour éviter les reconnexions simultanées de tous les clients

3. **Limite de tentatives** : arrêter après X tentatives et notifier l'utilisateur

4. **Détection de la cause** : distinguer fermeture normale (1000) vs erreur réseau

Implémentation :

- Stocker le nombre de tentatives
- Calculer le délai : `min(baseDelay * 2^attempts, maxDelay) + random(0, 1000)`
- Réinitialiser le compteur après une connexion réussie
- Permettre la reconnexion manuelle si le max est atteint

### Question 4 : Sécurité WebSocket

**Q : Quelles sont les principales vulnérabilités de sécurité dans une application WebSocket et comment les prévenir ?**

**Réponse suggérée :**

Vulnérabilités principales :

1. **Authentification faible**
    - Problème : connexions non authentifiées
    - Solution : JWT dans la connexion, validation côté serveur

2. **XSS (Cross-Site Scripting)**
    - Problème : injection de scripts via messages
    - Solution : sanitiser tous les messages, encoder HTML, utiliser textContent

3. **CSRF (Cross-Site Request Forgery)**
    - Problème : connexions depuis d'autres domaines
    - Solution : valider Origin header, utiliser tokens

4. **DoS (Denial of Service)**
    - Problème : flood de messages, connexions multiples
    - Solution : rate limiting, limites de taille, timeouts

5. **Injection**
    - Problème : SQL injection via messages
    - Solution : requêtes préparées, validation des inputs

6. **Man-in-the-Middle**
    - Problème : interception de communications
    - Solution : utiliser WSS (WebSocket Secure) avec TLS/SSL

### Question 5 : Scalabilité

**Q : Comment scaler une application WebSocket pour gérer des milliers de connexions simultanées ?**

**Réponse suggérée :**

Stratégies de scalabilité :

1. **Load Balancing avec sticky sessions**
    - Utiliser ip_hash ou cookie-based routing
    - Garantir qu'un client se connecte toujours au même serveur

2. **Redis Pub/Sub pour synchronisation**
    - Publier les messages sur Redis
    - Tous les serveurs s'abonnent et redistribuent localement
    - Permet la communication inter-serveurs

3. **Optimisation des ressources**
    - Utiliser des serveurs asynchrones (Node.js, ReactPHP)
    - Limiter la mémoire par connexion
    - Implémenter des timeouts pour connexions inactives

4. **Architecture microservices**
    - Séparer le serveur WebSocket de l'API REST
    - Dédier des serveurs au temps réel
    - Scaler indépendamment selon les besoins

5. **Monitoring et alertes**
    - Surveiller le nombre de connexions
    - Détecter les pics de charge
    - Auto-scaling si possible

### Question 6 : Mercure vs WebSocket

**Q : Dans quels scénarios choisiriez-vous Mercure plutôt qu'une implémentation WebSocket custom, et inversement ?**

**Réponse suggérée :**

Choisir Mercure quand :

- Communication principalement unidirectionnelle (serveur → client)
- Besoin de simplicité et rapidité de mise en œuvre
- Budget/temps de développement limité
- Pas besoin de communication bidirectionnelle intensive
- Environnement réseau avec proxys/firewalls stricts
- Besoin d'authorization granulaire par topic

Exemples : notifications, tableaux de bord, flux d'actualités

Choisir WebSocket quand :

- Communication bidirectionnelle intensive
- Jeux en temps réel ou collaboration très interactive
- Besoin de contrôle total sur le protocole
- Envoi de données binaires (images, audio)
- Latence critique (< 100ms)
- Logique métier complexe côté serveur WebSocket

Exemples : chat très actif, jeux multijoueurs, édition collaborative

### Question 7 : Performance SSE

**Q : Quelles sont les limites de performance des Server-Sent Events et comment les contourner ?**

**Réponse suggérée :**

Limites SSE :

1. **Limite de 6 connexions par domaine (HTTP/1.1)**
    - Problème : navigateur ne peut avoir que 6 connexions SSE simultanées
    - Solution : utiliser HTTP/2 (pas de limite), ou domaines multiples

2. **Unidirectionnel uniquement**
    - Problème : pas de communication client → serveur via SSE
    - Solution : combiner avec requêtes HTTP classiques (POST/PUT)

3. **Texte uniquement**
    - Problème : pas de support binaire natif
    - Solution : encoder en Base64 (overhead), ou utiliser WebSocket

4. **Reconnexion automatique peut être agressive**
    - Problème : tentatives immédiates de reconnexion
    - Solution : configurer retry côté serveur, implémenter backoff

5. **Pas de support IE**
    - Problème : Internet Explorer ne supporte pas SSE
    - Solution : polyfill ou fallback vers long polling

### Question 8 : Chat en temps réel

**Q : Décrivez l'architecture complète d'un système de chat en temps réel avec gestion des salons, de l'historique, et
des indicateurs de frappe.**

**Réponse suggérée :**

Architecture complète :

**Backend :**

- API REST Symfony pour l'historique et la gestion des salons
- Serveur WebSocket (Ratchet) pour la communication temps réel
- PostgreSQL pour la persistance (messages, salons, utilisateurs)
- Redis Pub/Sub pour la synchronisation multi-instances
- Redis Cache pour les données temporaires (indicateurs de frappe)

**Entités :**

- ChatRoom (id, name, members)
- ChatMessage (id, room, author, content, createdAt)
- User (id, username)

**WebSocket Events :**

- `join` : rejoindre un salon
- `leave` : quitter un salon
- `message` : envoyer un message
- `typing` : indicateur de frappe
- `user_joined`, `user_left` : notifications de présence

**Frontend React :**

- Hook `useChat` pour gérer l'état
- WebSocketService pour la connexion
- Composants : ChatRoomList, MessageList, MessageInput, TypingIndicator
- State management (Redux/Context) pour messages, salons, utilisateurs

**Flux de données :**

1. Utilisateur envoie un message via WebSocket
2. Serveur valide, persiste en DB, publie sur Redis
3. Tous les serveurs reçoivent via Redis Pub/Sub
4. Chaque serveur broadcast aux clients du salon
5. Frontend affiche le message et met à jour l'état

### Question 9 : Rate Limiting

**Q : Pourquoi le rate limiting est-il crucial pour les WebSockets et comment l'implémenter efficacement ?**

**Réponse suggérée :**

Importance du rate limiting :

1. **Protection DoS** : empêcher un client malveillant de surcharger le serveur
2. **Équité** : garantir que tous les utilisateurs ont accès aux ressources
3. **Stabilité** : éviter les pics de charge qui déstabilisent le système
4. **Coûts** : limiter la consommation de bande passante et CPU

Implémentation :

**Algorithmes :**

- Token Bucket : nombre de requêtes par fenêtre glissante
- Leaky Bucket : débit constant
- Fixed Window : compteur par fenêtre de temps fixe

**Avec Redis :**

```php
// Clé : ratelimit:{userId}:{window}
// Valeur : nombre de requêtes dans la fenêtre
$key = "ratelimit:{$userId}:" . floor(time() / 60);
$count = $redis->incr($key);
$redis->expire($key, 60);

if ($count > $maxRequests) {
    // Rejeter la requête
}
```

**Niveaux de limitation :**

- Par utilisateur (le plus courant)
- Par IP (pour les non-authentifiés)
- Par salon (éviter le spam dans un salon)
- Global (protection serveur)

**Gestion des erreurs :**

- Envoyer un message d'erreur explicite au client
- Indiquer le temps avant de pouvoir réessayer
- Logger les violations pour détecter les abus

### Question 10 : Monitoring

**Q : Quelles métriques devriez-vous surveiller pour une application temps réel en production et pourquoi ?**

**Réponse suggérée :**

Métriques essentielles :

**Connexions :**

- Nombre de connexions actives (par serveur et global)
- Taux de connexions/déconnexions par minute
- Durée moyenne des connexions
- Distribution géographique

**Performance :**

- Latence des messages (time to delivery)
- Throughput (messages/seconde)
- Utilisation CPU et mémoire par serveur
- Taille moyenne des messages

**Erreurs :**

- Taux d'erreurs de connexion
- Taux de messages rejetés (validation, rate limit)
- Reconnexions fréquentes (problème réseau?)
- Timeouts

**Business :**

- Messages échangés par salon
- Utilisateurs actifs
- Temps passé en ligne
- Engagement (messages par utilisateur)

**Outils :**

- Prometheus + Grafana pour les métriques
- ELK Stack pour les logs
- Sentry pour le tracking d'erreurs
- New Relic/Datadog pour APM

**Alertes :**

- Connexions actives > seuil (scaler)
- Taux d'erreur > 5%
- Latence > 500ms
- Serveur down

### Question 11 : Redis Pub/Sub

**Q : Expliquez le rôle de Redis Pub/Sub dans une architecture WebSocket multi-instances. Quelles sont ses limites ?**

**Réponse suggérée :**

Rôle de Redis Pub/Sub :

**Synchronisation multi-instances :**
Quand un utilisateur envoie un message :

1. Instance A reçoit le message via WebSocket
2. Instance A publie sur Redis (channel `chat:room:123`)
3. Instances A, B, C sont toutes abonnées au channel
4. Instances B et C reçoivent le message via Redis
5. Chaque instance broadcast à ses clients locaux

**Avantages :**

- Permet la scalabilité horizontale
- Pas de single point of failure (si une instance tombe)
- Latence faible (< 10ms)
- Simple à implémenter

**Limites :**

1. **Pas de persistance** : si aucun subscriber, le message est perdu
2. **Pas de garantie de livraison** : fire-and-forget
3. **Pas d'ordre strict** : en cas de réseau instable
4. **Performance** : limité à ~1M messages/sec par instance Redis
5. **Pas de replay** : impossible de récupérer les messages passés

**Alternatives pour certains cas :**

- **Redis Streams** : persistance + replay des messages
- **RabbitMQ** : garanties de livraison, ACK
- **Apache Kafka** : haute performance, persistance, replay
- **NATS** : très haute performance, distribution géographique

### Question 12 : Sticky Sessions

**Q : Qu'est-ce qu'une sticky session et pourquoi est-elle nécessaire pour le load balancing de WebSockets ?**

**Réponse suggérée :**

**Définition :**
Une sticky session (ou session affinity) garantit qu'un client se connecte toujours au même serveur backend durant toute
sa session.

**Pourquoi c'est nécessaire pour WebSocket :**

WebSocket maintient une connexion persistante. Si un load balancer distribue les requêtes sans sticky session :

- Connexion initiale va au serveur A
- Message suivant pourrait aller au serveur B
- Serveur B ne connaît pas cette connexion → erreur

**Méthodes d'implémentation :**

1. **IP Hash** (Nginx) :

```nginx
upstream websocket {
    ip_hash;
    server ws1:8080;
    server ws2:8080;
}
```

- Avantage : simple
- Inconvénient : plusieurs utilisateurs derrière le même proxy ont la même IP

2. **Cookie-based** :

```nginx
upstream websocket {
    hash $cookie_route;
    server ws1:8080;
    server ws2:8080;
}
```

- Avantage : plus précis que l'IP
- Inconvénient : nécessite un cookie

3. **URL-based** : inclure l'ID serveur dans l'URL

```
ws://example.com/ws/server1
ws://example.com/ws/server2
```

**Problématiques :**

- **Déséquilibre de charge** : un serveur peut avoir plus de connexions
- **Perte de connexions** : si un serveur tombe, toutes ses connexions sont perdues
- **Scaling** : ajouter/retirer un serveur redistribue certaines connexions

**Solutions :**

- Consistent hashing pour minimiser la redistribution
- Health checks pour détecter les serveurs down
- Redis Pub/Sub pour synchronisation inter-serveurs

### Question 13 : Notifications navigateur

**Q : Comment intégrer les notifications navigateur (Web Notifications API) avec un système de notifications temps
réel ? Quelles permissions sont nécessaires ?**

**Réponse suggérée :**

**Web Notifications API :**
Permet d'afficher des notifications système même quand l'onglet n'est pas actif.

**Permissions :**

```javascript
// Demander la permission
if (Notification.permission === 'default') {
    Notification.requestPermission().then(permission => {
        if (permission === 'granted') {
            // Permission accordée
        }
    });
}
```

États possibles :

- `default` : l'utilisateur n'a pas encore choisi
- `granted` : permission accordée
- `denied` : permission refusée

**Intégration avec temps réel :**

```javascript
// Hook React
function useRealtimeNotifications(userId) {
    useEffect(() => {
        // S'abonner aux notifications via SSE/WebSocket
        const eventSource = new EventSource(`/notifications/${userId}`);

        eventSource.onmessage = (event) => {
            const notification = JSON.parse(event.data);

            // Afficher une notification navigateur
            if (Notification.permission === 'granted') {
                new Notification(notification.title, {
                    body: notification.message,
                    icon: '/icon.png',
                    badge: '/badge.png',
                    tag: notification.id, // Éviter les doublons
                    requireInteraction: false, // Auto-dismiss
                    data: notification.data, // Données custom
                });
            }
        };

        return () => eventSource.close();
    }, [userId]);
}
```

**Bonnes pratiques :**

1. **Demander la permission au bon moment** : après une action utilisateur, pas au chargement de la page
2. **Respecter le choix** : ne pas harceler si refusé
3. **Notifications pertinentes** : ne notifier que ce qui est important
4. **Tag pour éviter les doublons** : même tag = remplace la notification précédente
5. **Action handlers** :

```javascript
notification.onclick = () => {
    window.focus();
    // Naviguer vers la notification
};
```

**Service Workers** :
Pour les notifications en background (même si la page est fermée), utilisez Service Workers :

```javascript
// service-worker.js
self.addEventListener('push', (event) => {
    const data = event.data.json();

    event.waitUntil(
        self.registration.showNotification(data.title, {
            body: data.message,
            icon: '/icon.png',
        })
    );
});
```

### Question 14 : Testing

**Q : Comment testeriez-vous une application WebSocket ? Quels outils et stratégies utiliseriez-vous ?**

**Réponse suggérée :**

**Types de tests :**

1. **Tests unitaires du serveur WebSocket**

```php
// Mock des connexions
$mockConnection = $this->createMock(ConnectionInterface::class);
$mockConnection->expects($this->once())
    ->method('send')
    ->with($this->stringContains('welcome'));

$server = new ChatServer();
$server->onOpen($mockConnection);
```

2. **Tests d'intégration**

```javascript
// Client de test
const WebSocket = require('ws');

describe('WebSocket Server', () => {
    it('should broadcast messages', (done) => {
        const ws1 = new WebSocket('ws://localhost:8080');
        const ws2 = new WebSocket('ws://localhost:8080');

        ws2.on('message', (data) => {
            expect(JSON.parse(data).message).toBe('hello');
            done();
        });

        ws1.on('open', () => {
            ws1.send(JSON.stringify({
                type: 'message',
                message: 'hello'
            }));
        });
    });
});
```

3. **Tests E2E avec Cypress**

```javascript
describe('Chat', () => {
    it('should send and receive messages', () => {
        cy.visit('/chat');

        // Attendre la connexion WebSocket
        cy.get('.status').should('contain', 'Connecté');

        // Envoyer un message
        cy.get('input').type('Hello world');
        cy.get('button[type="submit"]').click();

        // Vérifier qu'il apparaît
        cy.get('.messages').should('contain', 'Hello world');
    });
});
```

4. **Tests de charge**

```javascript
// Avec artillery
// artillery.yml
config:
    target: 'ws://localhost:8080'
phases:
    -duration
:
60
arrivalRate: 10
engines:
    ws:

        scenarios:
            -engine
:
ws
flow:
    -send
:
payload: '{"type":"message","content":"test"}'
- think
:
1
```

**Outils :**

- Jest/PHPUnit : tests unitaires
- Cypress : tests E2E
- Artillery/k6 : tests de charge
- Postman : tests manuels WebSocket

**Stratégies :**

- Tester la reconnexion automatique
- Tester le rate limiting
- Tester la scalabilité (plusieurs instances)
- Tester les cas d'erreur (déconnexion, timeout)
- Tester la sécurité (authentification, validation)

### Question 15 : Migration SSE vers WebSocket

**Q : Vous avez une application utilisant SSE et vous devez migrer vers WebSocket pour ajouter la bidirectionnalité.
Quelle stratégie de migration adopteriez-vous ?**

**Réponse suggérée :**

**Stratégie de migration progressive :**

**Phase 1 : Préparation (sans interruption)**

1. Implémenter le serveur WebSocket en parallèle
2. Créer une couche d'abstraction côté client :

```javascript
// RealtimeService.js
class RealtimeService {
    constructor(type = 'sse') {
        this.type = type;
        this.connection = null;
    }

    connect() {
        if (this.type === 'sse') {
            this.connection = new EventSource('/stream');
        } else {
            this.connection = new WebSocket('ws://...');
        }
    }

    send(data) {
        if (this.type === 'websocket') {
            this.connection.send(JSON.stringify(data));
        } else {
            // Fallback sur HTTP POST
            fetch('/api/message', {
                method: 'POST',
                body: JSON.stringify(data)
            });
        }
    }
}
```

**Phase 2 : Test A/B**

3. Feature flag pour activer WebSocket pour un pourcentage d'utilisateurs

```javascript
const useWebSocket = user.id % 100 < 10; // 10% des utilisateurs
const service = new RealtimeService(
    useWebSocket ? 'websocket' : 'sse'
);
```

4. Monitorer les performances et erreurs
5. Comparer les métriques (latence, erreurs, satisfaction)

**Phase 3 : Migration graduelle**

6. Augmenter progressivement le pourcentage WebSocket
7. Garder SSE comme fallback en cas de problème
8. Former l'équipe sur les nouveaux outils

**Phase 4 : Finalisation**

9. Migrer 100% vers WebSocket
10. Maintenir SSE quelques semaines en lecture seule
11. Retirer complètement SSE

**Points d'attention :**

- **Compatibilité** : tester tous les navigateurs/versions
- **Proxys/Firewalls** : vérifier que WebSocket fonctionne
- **Monitoring** : avoir des dashboards pour comparer
- **Rollback** : pouvoir revenir à SSE rapidement
- **Documentation** : mettre à jour toute la doc
- **Communication** : informer les utilisateurs si nécessaire

---

Ces questions couvrent les aspects théoriques et pratiques du temps réel, de l'architecture à la sécurité, en passant
par la performance et le testing. Elles permettent d'évaluer une compréhension approfondie des technologies et leur
application dans des contextes réels de développement.