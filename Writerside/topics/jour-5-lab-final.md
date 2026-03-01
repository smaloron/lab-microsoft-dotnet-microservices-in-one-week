# LAB FINAL - Assemblage Complet de l'Architecture ShopFlow

## Guide Détaillé avec Explications Approfondies

---

## Introduction : Vue d'Ensemble de l'Architecture Complète

### Qu'allons-nous Construire ?

Dans ce lab final, nous allons assembler tous les composants que nous avons construits dans les labs précédents pour
créer une architecture de microservices complète et fonctionnelle. Cette architecture représente un système e-commerce
réel avec :

**Les Services Métier :**

- **Gateway** : Point d'entrée unique pour toutes les requêtes clients
- **Order Service** : Gestion des commandes et orchestration des sagas
- **Product Service** : Catalogue de produits et gestion du stock
- **Payment Service** : Traitement des paiements
- **Notification Service** : Envoi des notifications aux clients

**L'Infrastructure :**

- **Keycloak** : Serveur d'authentification et d'autorisation (OAuth2/OpenID Connect)
- **RabbitMQ** : Message broker pour la communication asynchrone
- **SQL Server** : Bases de données pour chaque service
- **Jaeger** : Système de tracing distribué pour l'observabilité

**Les Patterns Implémentés :**

- API Gateway Pattern
- Saga Pattern (orchestration)
- Circuit Breaker et Resilience
- Event-Driven Architecture
- Service Discovery
- Distributed Tracing
- Health Checks

### Pourquoi Docker Compose ?

Docker Compose nous permet de :

1. **Définir toute l'infrastructure comme code** : Un seul fichier YAML décrit tous les services
2. **Démarrer tout en une commande** : `docker compose up` lance tous les services
3. **Gérer les dépendances** : Les services démarrent dans le bon ordre
4. **Isoler l'environnement** : Pas de conflit avec d'autres installations locales
5. **Reproduire facilement** : N'importe qui peut lancer le système identique

### Architecture Réseau

Tous les services communiquent via un réseau Docker privé :


```mermaid
graph TD
subgraph shopflow-network["Réseau Docker"]

subgraph row1[" "]
direction LR
GW["Gateway<br>:3000"] -->|HTTP| OS["Order Service<br>:5001"]
OS -->|HTTP| PS["Product Service<br>:5002"]
end

subgraph row2[" "]
direction LR
KC["Keycloak<br>:8080"]
PAY["Payment Service<br>:5003"]
NOTIF["Notification Service"]
end

subgraph row3[" "]
direction LR
RMQ["RabbitMQ<br>:5672"]
SQL["SQL Server<br>:1433"]
JAE["Jaeger<br>:16686"]
end

GW --> KC
OS --> PAY
PS --> NOTIF

PAY --> RMQ
NOTIF --> RMQ

end
```

---

## Étape 1 Préparation et Structure du Projet

### 1.1 Comprendre la Structure du Projet

Nous allons organiser notre projet selon une structure claire et maintenable :

```
ShopFlow/
├── src/                          # Code source de tous les microservices
│   ├── Gateway/                  # API Gateway (reverse proxy + auth)
│   │   ├── Gateway.csproj
│   │   ├── Program.cs
│   │   ├── appsettings.json
│   │   └── Dockerfile
│   │
│   ├── OrderService/             # Service de gestion des commandes
│   │   ├── OrderService.csproj
│   │   ├── Program.cs
│   │   ├── Controllers/
│   │   ├── Domain/              # Entités métier
│   │   ├── Sagas/               # Orchestration des sagas
│   │   ├── Infrastructure/       # Accès données, messaging
│   │   ├── appsettings.json
│   │   └── Dockerfile
│   │
│   ├── ProductService/           # Service de catalogue produits
│   │   ├── ProductService.csproj
│   │   ├── Program.cs
│   │   ├── Controllers/
│   │   ├── Domain/
│   │   ├── Infrastructure/
│   │   ├── appsettings.json
│   │   └── Dockerfile
│   │
│   ├── PaymentService/           # Service de paiement
│   │   ├── PaymentService.csproj
│   │   ├── Program.cs
│   │   ├── Controllers/
│   │   ├── Domain/
│   │   ├── Infrastructure/
│   │   ├── appsettings.json
│   │   └── Dockerfile
│   │
│   ├── NotificationService/      # Service de notifications
│   │   ├── NotificationService.csproj
│   │   ├── Program.cs
│   │   ├── Consumers/           # Consommateurs de messages
│   │   ├── Services/
│   │   ├── appsettings.json
│   │   └── Dockerfile
│   │
│   └── SharedKernel/             # Code partagé entre services
│       ├── SharedKernel.csproj
│       ├── Events/              # Définitions des événements
│       ├── ValueObjects/        # Objets valeur réutilisables
│       └── Extensions/          # Extensions et utilitaires
│
├── AppHost/                      # Aspire App Host (optionnel)
│   ├── AppHost.csproj
│   └── Program.cs
│
├── ServiceDefaults/              # Configuration par défaut (optionnel)
│   ├── ServiceDefaults.csproj
│   └── Extensions.cs
│
├── keycloak/                     # Configuration Keycloak
│   └── realm-export.json        # Définition du realm
│
├── docker-compose.yml            # Orchestration Docker
├── docker-compose.override.yml   # Overrides pour développement (optionnel)
├── .env                          # Variables d'environnement
├── .dockerignore                 # Fichiers à ignorer par Docker
├── .gitignore                    # Fichiers à ignorer par Git
└── README.md                     # Documentation du projet
```

**Explication de la Structure :**

1. **src/** : Contient tout le code source
    - Un dossier par microservice
    - Chaque service est autonome et peut être déployé indépendamment
    - SharedKernel contient le code réutilisable (DRY principle)

2. **AppHost/** et **ServiceDefaults/** : Projets .NET Aspire (optionnels)
    - Facilitent l'orchestration en développement
    - Gèrent la configuration commune
    - Alternative à Docker Compose pour le développement local

3. **keycloak/** : Configuration de l'authentification
    - Définit les clients OAuth2
    - Définit les utilisateurs de test
    - Définit les rôles et permissions

4. **Fichiers à la racine** :
    - `docker-compose.yml` : Définit l'infrastructure complète
    - `.env` : Variables d'environnement sensibles (mots de passe, etc.)
    - `.dockerignore` : Optimise les builds Docker

### 1.2 Création de la Structure

Créez la structure complète avec les commandes suivantes :

```bash
# Créer le dossier racine du projet
mkdir ShopFlow
cd ShopFlow

# Créer la structure des dossiers
mkdir -p src/Gateway
mkdir -p src/OrderService/{Controllers,Domain,Sagas,Infrastructure}
mkdir -p src/ProductService/{Controllers,Domain,Infrastructure}
mkdir -p src/PaymentService/{Controllers,Domain,Infrastructure}
mkdir -p src/NotificationService/{Consumers,Services}
mkdir -p src/SharedKernel/{Events,ValueObjects,Extensions}
mkdir -p keycloak

# Créer les fichiers de configuration à la racine
touch docker-compose.yml
touch .env
touch .dockerignore
touch .gitignore
touch README.md
```

**Pourquoi cette organisation ?**

- **Séparation claire** : Chaque service a son propre dossier
- **Autonomie** : Un développeur peut travailler sur un service sans affecter les autres
- **Scalabilité** : Facile d'ajouter de nouveaux services
- **Maintenabilité** : Structure familière pour les développeurs .NET

### 1.3 Configuration du .dockerignore

Créez le fichier `.dockerignore` à la racine :

```docker
# .dockerignore
# Ce fichier indique à Docker quels fichiers ne doivent PAS être copiés
# dans le contexte de build, ce qui accélère les builds

# Fichiers et dossiers .NET
**/bin/
**/obj/
**/out/
**/.vs/
**/.vscode/
**/*.user
**/*.suo

# Dossiers node (si vous avez du frontend)
**/node_modules/
**/npm-debug.log

# Fichiers de test
**/TestResults/
**/*.trx

# Fichiers de base de données locales
**/*.db
**/*.db-shm
**/*.db-wal

# Fichiers de log
**/*.log

# Fichiers Docker
**/Dockerfile*
**/docker-compose*

# Git
**/.git/
**/.gitignore
**/.gitattributes

# Documentation
**/README.md
**/LICENSE

# Environnement
**/.env
**/.env.*

# OS
**/.DS_Store
**/Thumbs.db
```

**Pourquoi c'est important ?**

Chaque fichier copié dans le contexte Docker ralentit le build. En excluant les fichiers inutiles :

- **Build plus rapide** : Moins de données à transférer
- **Images plus petites** : Seulement le code nécessaire
- **Cache efficace** : Docker peut mieux utiliser son cache de layers

### 1.4 Configuration du .gitignore

Créez le fichier `.gitignore` :

```gitignore
# .gitignore
# Fichiers à ne PAS commiter dans Git

# Artefacts de build .NET
**/bin/
**/obj/
**/out/

# User-specific files
*.rsuser
*.suo
*.user
*.userosscache
*.sln.docstates

# Visual Studio
.vs/
*.vsidx
*.vsconfig

# Rider
.idea/

# VS Code
.vscode/
*.code-workspace

# Fichiers de test
**/TestResults/
*.trx

# Databases
*.db
*.db-shm
*.db-wal

# Logs
logs/
*.log

# Environnement (IMPORTANT : ne jamais commiter les secrets)
.env
.env.local
.env.*.local

# OS
.DS_Store
Thumbs.db

# Docker volumes
docker-volumes/
```

**CRITIQUE : La Sécurité des .env**

Le fichier `.env` contient des mots de passe et secrets. **NE JAMAIS le commiter dans Git.**

À la place, créez un fichier `.env.example` avec des valeurs factices :

```bash
# .env.example
# Copiez ce fichier en .env et remplissez avec vos vraies valeurs

SQL_SA_PASSWORD=VotreMotDePasseFort
RABBITMQ_USER=guest
RABBITMQ_PASS=VotreMotDePasseFort
KEYCLOAK_ADMIN=admin
KEYCLOAK_ADMIN_PASSWORD=VotreMotDePasseFort
```

---

## Étape 2 Configuration de Keycloak

### 2.1 Comprendre Keycloak

**Qu'est-ce que Keycloak ?**

Keycloak est un serveur d'authentification et d'autorisation open-source qui implémente :

- **OAuth 2.0** : Protocole d'autorisation
- **OpenID Connect** : Couche d'identité au-dessus d'OAuth 2.0
- **SAML 2.0** : Protocole fédération d'identité

**Pourquoi Keycloak dans notre architecture ?**

1. **Centralisation de l'authentification** : Un seul endroit pour gérer les utilisateurs
2. **SSO (Single Sign-On)** : L'utilisateur se connecte une fois pour tous les services
3. **Tokens JWT** : Tokens sécurisés et auto-contenus
4. **Gestion des rôles** : Contrôle d'accès granulaire (RBAC)
5. **Pas de code d'auth dans les services** : Les services vérifient juste le token JWT

**Comment ça fonctionne ?**

```
┌──────────┐                                    ┌──────────┐
│  Client  │                                    │ Gateway  │
│ (Browser)│                                    │          │
└────┬─────┘                                    └────┬─────┘
     │                                               │
     │ 1. POST /token (username, password)          │
     ├──────────────────────────────────▶┌──────────┴──────┐
     │                                    │   Keycloak      │
     │                                    │   :8080         │
     │ 2. JWT Token                       └──────────┬──────┘
     ◀────────────────────────────────────           │
     │                                               │
     │ 3. GET /api/orders                            │
     │    Authorization: Bearer JWT_TOKEN            │
     ├──────────────────────────────────────────────▶│
     │                                               │
     │                                    4. Valider JWT
     │                                    (vérifier signature,
     │                                     expiration, issuer)
     │                                               │
     │                           5. JWT valide       │
     │                           Forwarder vers      │
     │                           Order Service       │
     │                                               ▼
     │                                    ┌──────────────────┐
     │                                    │  Order Service   │
     │                                    │                  │
     │                                    │  6. Lire claims  │
     │                                    │  du JWT (userId, │
     │ 7. Response                        │  roles, etc.)    │
     ◀────────────────────────────────────┤                  │
                                          └──────────────────┘
```

### 2.2 Configuration du Realm

Un **Realm** dans Keycloak est un espace isolé qui contient :

- Des utilisateurs
- Des clients (applications)
- Des rôles
- Des configurations

Créez le fichier `keycloak/realm-export.json` :

```json
{
  "realm": "shopflow",
  "enabled": true,
  "displayName": "ShopFlow E-Commerce",
  "displayNameHtml": "<div class=\"kc-logo-text\"><span>ShopFlow</span></div>",
  "accessTokenLifespan": 300,
  "ssoSessionIdleTimeout": 1800,
  "ssoSessionMaxLifespan": 36000,
  "offlineSessionIdleTimeout": 2592000,
  "accessCodeLifespan": 60,
  "accessCodeLifespanUserAction": 300,
  "sslRequired": "external",
  "registrationAllowed": false,
  "registrationEmailAsUsername": false,
  "rememberMe": false,
  "verifyEmail": false,
  "loginWithEmailAllowed": true,
  "duplicateEmailsAllowed": false,
  "resetPasswordAllowed": false,
  "editUsernameAllowed": false,
  "bruteForceProtected": false,
  "roles": {
    "realm": [
      {
        "name": "customer",
        "description": "Client standard qui peut passer des commandes",
        "composite": false,
        "clientRole": false
      },
      {
        "name": "admin",
        "description": "Administrateur avec accès complet",
        "composite": false,
        "clientRole": false
      },
      {
        "name": "manager",
        "description": "Gestionnaire avec accès limité",
        "composite": false,
        "clientRole": false
      }
    ]
  },
  "clients": [
    {
      "clientId": "shopflow-api",
      "name": "ShopFlow API Gateway",
      "description": "Client pour l'API Gateway et tous les microservices",
      "enabled": true,
      "clientAuthenticatorType": "client-secret",
      "secret": "shopflow-secret-key-change-in-production",
      "bearerOnly": false,
      "publicClient": false,
      "standardFlowEnabled": false,
      "implicitFlowEnabled": false,
      "directAccessGrantsEnabled": true,
      "serviceAccountsEnabled": true,
      "protocol": "openid-connect",
      "attributes": {
        "access.token.lifespan": "300"
      },
      "redirectUris": [
        "http://localhost:3000/*",
        "http://localhost:5001/*"
      ],
      "webOrigins": [
        "http://localhost:3000",
        "http://localhost:5001"
      ],
      "defaultRoles": [
        "customer"
      ]
    },
    {
      "clientId": "shopflow-frontend",
      "name": "ShopFlow Frontend Web Application",
      "enabled": true,
      "publicClient": true,
      "bearerOnly": false,
      "standardFlowEnabled": true,
      "implicitFlowEnabled": false,
      "directAccessGrantsEnabled": true,
      "protocol": "openid-connect",
      "redirectUris": [
        "http://localhost:4200/*",
        "http://localhost:3000/*"
      ],
      "webOrigins": [
        "http://localhost:4200",
        "http://localhost:3000"
      ]
    }
  ],
  "users": [
    {
      "username": "testuser",
      "enabled": true,
      "emailVerified": true,
      "email": "testuser@shopflow.com",
      "firstName": "Test",
      "lastName": "User",
      "credentials": [
        {
          "type": "password",
          "value": "password123",
          "temporary": false
        }
      ],
      "realmRoles": [
        "customer"
      ],
      "attributes": {
        "customerId": [
          "CUST-001"
        ],
        "phoneNumber": [
          "+33612345678"
        ]
      }
    },
    {
      "username": "admin",
      "enabled": true,
      "emailVerified": true,
      "email": "admin@shopflow.com",
      "firstName": "Admin",
      "lastName": "User",
      "credentials": [
        {
          "type": "password",
          "value": "admin123",
          "temporary": false
        }
      ],
      "realmRoles": [
        "admin",
        "customer"
      ],
      "attributes": {
        "customerId": [
          "ADMIN-001"
        ]
      }
    },
    {
      "username": "manager",
      "enabled": true,
      "emailVerified": true,
      "email": "manager@shopflow.com",
      "firstName": "Manager",
      "lastName": "User",
      "credentials": [
        {
          "type": "password",
          "value": "manager123",
          "temporary": false
        }
      ],
      "realmRoles": [
        "manager",
        "customer"
      ],
      "attributes": {
        "customerId": [
          "MGR-001"
        ]
      }
    }
  ],
  "groups": [
    {
      "name": "premium-customers",
      "path": "/premium-customers",
      "attributes": {
        "discountRate": [
          "10"
        ]
      },
      "realmRoles": []
    },
    {
      "name": "vip-customers",
      "path": "/vip-customers",
      "attributes": {
        "discountRate": [
          "20"
        ],
        "prioritySupport": [
          "true"
        ]
      },
      "realmRoles": []
    }
  ],
  "defaultDefaultClientScopes": [
    "role_list",
    "profile",
    "email"
  ],
  "defaultOptionalClientScopes": [
    "address",
    "phone",
    "offline_access",
    "microprofile-jwt"
  ]
}
```

**Explication Détaillée de la Configuration :**

**1. Paramètres de Session et Tokens :**

```json
"accessTokenLifespan": 300, // Token valide 5 minutes
```

Le token expire après 5 minutes. C'est un bon équilibre entre sécurité et expérience utilisateur.

**Pourquoi pas plus long ?**

- Si le token est volé, l'attaquant n'a que 5 minutes pour l'utiliser
- Après expiration, l'utilisateur doit se reconnecter (ou utiliser un refresh token)

**Pourquoi pas plus court ?**

- Trop court = trop de reconnexions = mauvaise UX
- Overhead réseau avec trop de renouvellements de token

```json
"ssoSessionIdleTimeout": 1800, // 30 minutes d'inactivité
"ssoSessionMaxLifespan": 36000, // 10 heures maximum
```

**2. Clients OAuth 2.0 :**

**Client `shopflow-api` :**

```json
{
  "clientId": "shopflow-api",
  "bearerOnly": false,
  // Peut obtenir des tokens
  "directAccessGrantsEnabled": true,
  // Resource Owner Password Flow
  "serviceAccountsEnabled": true
  // Client Credentials Flow
}
```

Ce client est utilisé par :

- L'API Gateway pour valider les tokens
- Les services backend pour obtenir des tokens (service-to-service)
- Les tests automatisés

**Client `shopflow-frontend` :**

```json
{
  "clientId": "shopflow-frontend",
  "publicClient": true,
  // Pas de secret (code JavaScript visible)
  "standardFlowEnabled": true
  // Authorization Code Flow
}
```

Ce client est utilisé par :

- L'application web frontend (React, Angular, Vue)
- Les applications mobiles

**3. Utilisateurs de Test :**

Nous créons 3 utilisateurs avec différents rôles :

**testuser** : Client standard

- Peut passer des commandes
- Peut voir ses commandes
- Ne peut pas accéder aux fonctions admin

**admin** : Administrateur

- Accès complet à toutes les fonctionnalités
- Peut gérer les produits
- Peut voir toutes les commandes

**manager** : Gestionnaire

- Accès intermédiaire
- Peut voir les statistiques
- Ne peut pas modifier la configuration

**4. Attributes Personnalisés :**

```json
"attributes": {
"customerId": ["CUST-001"],
"phoneNumber": ["+33612345678"]
}
```

Ces attributs sont inclus dans le JWT token et peuvent être utilisés par les services :

```c#
// Dans un contrôleur .NET
var customerId = User.FindFirst("customerId")?.Value;
var phoneNumber = User.FindFirst("phoneNumber")?.Value;
```

**5. Groupes :**

Les groupes permettent de gérer des ensembles d'utilisateurs :

```json
{
  "name": "premium-customers",
  "attributes": {
    "discountRate": [
      "10"
    ]
    // 10% de réduction
  }
}
```

Dans le code, vous pourriez faire :

```c#
if (User.IsInGroup("premium-customers"))
{
    var discount = GetGroupAttribute("discountRate");
    // Appliquer la réduction
}
```

### 2.3 Configuration Alternative : Sans Fichier JSON

Si vous préférez configurer manuellement via l'interface web Keycloak :

**Étapes :**

1. **Accéder à Keycloak** : http://localhost:8080
2. **Se connecter** : admin / admin (credentials dans .env)
3. **Créer un nouveau realm** :
    - Cliquer sur le dropdown en haut à gauche (à côté de "Master")
    - Cliquer sur "Create Realm"
    - Nom : "shopflow"
    - Enabled : On
    - Cliquer "Create"

4. **Créer les clients** :
    - Menu "Clients" → "Create client"
    - Pour chaque client, suivre la configuration du JSON

5. **Créer les rôles** :
    - Menu "Realm roles" → "Create role"
    - Créer : customer, admin, manager

6. **Créer les utilisateurs** :
    - Menu "Users" → "Add user"
    - Remplir les informations
    - Onglet "Credentials" → Set password
    - Onglet "Role mapping" → Assigner les rôles

**Avantage du fichier JSON :**

- Reproductible : même configuration partout
- Versionnable : peut être commité dans Git (sans secrets)
- Automatisable : import automatique au démarrage de Keycloak

---

## Étape 3 Configuration Docker Compose

### 3.1 Comprendre Docker Compose

**Qu'est-ce que Docker Compose ?**

Docker Compose est un outil pour définir et exécuter des applications multi-conteneurs. Au lieu de lancer chaque
conteneur manuellement avec `docker run`, vous définissez tout dans un fichier YAML.

**Concepts Clés :**

1. **Services** : Chaque service est un conteneur (ex: order-service, rabbitmq)
2. **Networks** : Réseaux virtuels pour la communication entre conteneurs
3. **Volumes** : Stockage persistant des données
4. **Environment** : Variables d'environnement pour la configuration
5. **Depends_on** : Ordre de démarrage des services
6. **Health Checks** : Vérification que les services sont prêts

### 3.2 Le Fichier .env

Créez le fichier `.env` à la racine du projet :

```bash
# .env
# Variables d'environnement pour Docker Compose
# NE JAMAIS commiter ce fichier dans Git (contient des secrets)

# ============================================================
# SQL SERVER
# ============================================================
# Mot de passe SA (System Administrator)
# IMPORTANT : Doit respecter la politique de complexité de SQL Server :
# - Au moins 8 caractères
# - Majuscules, minuscules, chiffres et caractères spéciaux
SQL_SA_PASSWORD=YourStrong@Passw0rd123

# ============================================================
# RABBITMQ
# ============================================================
# Credentials pour RabbitMQ
# Par défaut : guest/guest (OK pour développement local)
# En production : changer impérativement
RABBITMQ_USER=guest
RABBITMQ_PASS=guest

# Port de l'interface de management
RABBITMQ_MANAGEMENT_PORT=15672

# Port AMQP pour les connexions
RABBITMQ_PORT=5672

# ============================================================
# KEYCLOAK
# ============================================================
# Credentials pour l'admin Keycloak
KEYCLOAK_ADMIN=admin
KEYCLOAK_ADMIN_PASSWORD=admin

# Base de données Keycloak (utilise PostgreSQL embarqué)
KC_DB=postgres
KC_DB_URL_HOST=keycloak-db
KC_DB_URL_DATABASE=keycloak
KC_DB_USERNAME=keycloak
KC_DB_PASSWORD=keycloak

# ============================================================
# JAEGER
# ============================================================
# Ports Jaeger
JAEGER_UI_PORT=16686
JAEGER_COLLECTOR_PORT=14268
JAEGER_AGENT_PORT=6831

# ============================================================
# SERVICES
# ============================================================
# Ports des microservices
GATEWAY_PORT=3000
ORDER_SERVICE_PORT=5001
PRODUCT_SERVICE_PORT=5002
PAYMENT_SERVICE_PORT=5003
NOTIFICATION_SERVICE_PORT=5004

# ============================================================
# CONFIGURATION ASPNET CORE
# ============================================================
# Environnement : Development, Staging, Production
ASPNETCORE_ENVIRONMENT=Development

# Désactiver HTTPS en développement (simplifie la configuration)
ASPNETCORE_URLS=http://+:80

# ============================================================
# LOGGING
# ============================================================
# Niveau de log : Trace, Debug, Information, Warning, Error, Critical
LOG_LEVEL=Information

# ============================================================
# FEATURE FLAGS (Optionnel)
# ============================================================
# Activer/désactiver certaines fonctionnalités
ENABLE_SWAGGER=true
ENABLE_HEALTH_CHECKS=true
ENABLE_METRICS=true
```

**Notes de Sécurité :**

1. **En développement** : Les mots de passe simples sont OK
2. **En production** :
    - Utiliser des mots de passe forts générés aléatoirement
    - Utiliser des secrets managers (Azure Key Vault, AWS Secrets Manager)
    - Ne jamais exposer les ports de management (RabbitMQ, SQL Server)

### 3.3 Le Fichier docker-compose.yml

Créez le fichier `docker-compose.yml` à la racine :

```yaml
# docker-compose.yml
# Configuration Docker Compose pour ShopFlow
# Version 3.8 est compatible avec Docker Engine 19.03.0+

version: '3.8'

# ============================================================
# RÉSEAUX
# ============================================================
# Définition des réseaux virtuels Docker
networks:
  shopflow-network:
    driver: bridge
    # Le driver bridge crée un réseau privé entre les conteneurs
    # Les conteneurs peuvent se parler par nom de service
    # Exemple : order-service peut appeler http://product-service:80

# ============================================================
# VOLUMES
# ============================================================
# Volumes persistants pour les données
# Sans volumes, toutes les données sont perdues au redémarrage
volumes:
  sqlserver-data:
  # Données SQL Server
  # Contient toutes les bases de données des microservices

  rabbitmq-data:
  # Données RabbitMQ
  # Messages en attente, configurations, utilisateurs

  keycloak-db-data:
  # Base PostgreSQL de Keycloak
  # Utilisateurs, clients, configurations

  jaeger-data:
  # Traces Jaeger (optionnel, peut être in-memory)

# ============================================================
# SERVICES
# ============================================================
services:

  # ----------------------------------------------------------
  # SQL SERVER
  # ----------------------------------------------------------
  # Base de données relationnelle Microsoft SQL Server
  # Utilisée par : Order, Product, Payment services
  sqlserver:
    image: mcr.microsoft.com/mssql/server:2022-latest
    # Image officielle Microsoft SQL Server 2022
    # Alternatives : mysql, postgresql

    container_name: shopflow-sqlserver

    environment:
      # Configuration SQL Server
      ACCEPT_EULA: Y
      # ACCEPT_EULA=Y accepte les termes de licence Microsoft
      # Requis pour démarrer SQL Server

      SA_PASSWORD: ${SQL_SA_PASSWORD}
      # Mot de passe du compte SA (System Administrator)
      # Lu depuis .env

      MSSQL_PID: Developer
      # Edition SQL Server : Developer (gratuite), Express, Standard, Enterprise
      # Developer = toutes les fonctionnalités, mais non-production

    ports:
      - "1433:1433"
      # Format : HOST_PORT:CONTAINER_PORT
      # Le port 1433 de la machine hôte pointe vers le port 1433 du conteneur
      # Permet de se connecter depuis SQL Server Management Studio

    volumes:
      - sqlserver-data:/var/opt/mssql
      # Montage du volume persistant
      # /var/opt/mssql est le dossier des données dans le conteneur

    networks:
      - shopflow-network

    healthcheck:
      # Vérifie que SQL Server est prêt à accepter des connexions
      test: /opt/mssql-tools/bin/sqlcmd -S localhost -U sa -P ${SQL_SA_PASSWORD} -Q "SELECT 1"
      # Exécute une simple requête SQL
      # Si elle réussit, le service est "healthy"

      interval: 30s
      # Vérifier toutes les 30 secondes

      timeout: 10s
      # Si la commande prend plus de 10s, c'est un échec

      retries: 5
      # Nombre d'échecs avant de considérer le conteneur "unhealthy"

      start_period: 60s
      # Temps d'attente avant le premier check
      # SQL Server prend du temps à démarrer

  # ----------------------------------------------------------
  # RABBITMQ
  # ----------------------------------------------------------
  # Message broker pour la communication asynchrone
  # Utilisé par : tous les services pour les événements
  rabbitmq:
    image: rabbitmq:3.12-management-alpine
    # Version 3.12 avec le plugin de management
    # Alpine = image plus légère (basée sur Alpine Linux)

    container_name: shopflow-rabbitmq

    environment:
      RABBITMQ_DEFAULT_USER: ${RABBITMQ_USER}
      RABBITMQ_DEFAULT_PASS: ${RABBITMQ_PASS}
      # Credentials par défaut pour RabbitMQ

      RABBITMQ_DEFAULT_VHOST: /
      # Virtual host par défaut (comme un namespace)

    ports:
      - "${RABBITMQ_PORT}:5672"
      # Port AMQP pour les connexions des applications

      - "${RABBITMQ_MANAGEMENT_PORT}:15672"
      # Port de l'interface web de management
      # Accessible à http://localhost:15672

    volumes:
      - rabbitmq-data:/var/lib/rabbitmq
      # Données persistantes : queues, exchanges, messages

    networks:
      - shopflow-network

    healthcheck:
      test: rabbitmq-diagnostics -q ping
      # Commande fournie par RabbitMQ pour vérifier qu'il est up

      interval: 30s
      timeout: 10s
      retries: 5
      start_period: 60s

  # ----------------------------------------------------------
  # KEYCLOAK DATABASE
  # ----------------------------------------------------------
  # PostgreSQL pour Keycloak
  # Keycloak a besoin d'une base de données pour stocker sa config
  keycloak-db:
    image: postgres:15-alpine
    container_name: shopflow-keycloak-db

    environment:
      POSTGRES_DB: keycloak
      POSTGRES_USER: keycloak
      POSTGRES_PASSWORD: keycloak

    volumes:
      - keycloak-db-data:/var/lib/postgresql/data

    networks:
      - shopflow-network

    healthcheck:
      test: [ "CMD-SHELL", "pg_isready -U keycloak" ]
      interval: 10s
      timeout: 5s
      retries: 5

  # ----------------------------------------------------------
  # KEYCLOAK
  # ----------------------------------------------------------
  # Serveur d'authentification et d'autorisation
  keycloak:
    image: quay.io/keycloak/keycloak:23.0
    # Image officielle Keycloak
    # Version 23.0 = dernière version stable à ce jour

    container_name: shopflow-keycloak

    command:
      - start-dev
      # Mode développement : auto-configuration, pas de HTTPS requis
      # En production : utiliser 'start' et configurer TLS

      - --import-realm
      # Import automatique du realm depuis le fichier JSON

    environment:
      # Credentials admin
      KEYCLOAK_ADMIN: ${KEYCLOAK_ADMIN}
      KEYCLOAK_ADMIN_PASSWORD: ${KEYCLOAK_ADMIN_PASSWORD}

      # Configuration de la base de données
      KC_DB: postgres
      KC_DB_URL: jdbc:postgresql://keycloak-db:5432/keycloak
      KC_DB_USERNAME: keycloak
      KC_DB_PASSWORD: keycloak

      # Configuration du hostname
      KC_HOSTNAME_STRICT: false
      KC_HOSTNAME_STRICT_HTTPS: false
      # Désactive les vérifications strictes en dev

      # Logs
      KC_LOG_LEVEL: INFO

    ports:
      - "8080:8080"
      # Interface web Keycloak
      # Accessible à http://localhost:8080

    volumes:
      # Monter le fichier de configuration du realm
      - ./keycloak/realm-export.json:/opt/keycloak/data/import/realm-export.json:ro
      # :ro = read-only (le conteneur ne peut pas modifier le fichier)

    networks:
      - shopflow-network

    depends_on:
      keycloak-db:
        condition: service_healthy
      # Attend que PostgreSQL soit "healthy" avant de démarrer

    healthcheck:
      test: [ "CMD-SHELL", "curl -f http://localhost:8080/health/ready || exit 1" ]
      interval: 30s
      timeout: 10s
      retries: 10
      start_period: 90s
      # Keycloak prend du temps à démarrer

  # ----------------------------------------------------------
  # JAEGER
  # ----------------------------------------------------------
  # Système de tracing distribué
  # Permet de suivre les requêtes à travers tous les services
  jaeger:
    image: jaegertracing/all-in-one:1.52
    # all-in-one = agent + collector + query + UI dans un seul conteneur
    # En production : séparer les composants

    container_name: shopflow-jaeger

    environment:
      COLLECTOR_ZIPKIN_HOST_PORT: :9411
      # Support du format Zipkin (alternative à Jaeger)

      COLLECTOR_OTLP_ENABLED: true
      # Support du protocole OpenTelemetry (OTLP)

    ports:
      - "${JAEGER_UI_PORT}:16686"
      # Interface web Jaeger
      # Accessible à http://localhost:16686

      - "${JAEGER_COLLECTOR_PORT}:14268"
      # Port pour recevoir les traces (format Jaeger)

      - "14250:14250"
      # Port gRPC pour les traces

      - "${JAEGER_AGENT_PORT}:6831/udp"
      # Port UDP pour l'agent Jaeger compact thrift

      - "4317:4317"
      # Port gRPC pour OTLP (OpenTelemetry Protocol)

      - "4318:4318"
      # Port HTTP pour OTLP

    networks:
      - shopflow-network

    healthcheck:
      test: [ "CMD", "wget", "--spider", "-q", "http://localhost:16686" ]
      interval: 30s
      timeout: 10s
      retries: 5

  # ----------------------------------------------------------
  # GATEWAY
  # ----------------------------------------------------------
  # API Gateway - Point d'entrée unique
  gateway:
    build:
      context: ./src/Gateway
      # Chemin vers le dossier contenant le Dockerfile

      dockerfile: Dockerfile
      # Nom du Dockerfile (optionnel si c'est "Dockerfile")

    container_name: shopflow-gateway

    environment:
      ASPNETCORE_ENVIRONMENT: ${ASPNETCORE_ENVIRONMENT}
      ASPNETCORE_URLS: ${ASPNETCORE_URLS}

      # Configuration Keycloak pour validation JWT
      Authentication__Authority: http://keycloak:8080/realms/shopflow
      # URL du serveur d'autorisation
      # Utilisé pour récupérer les clés publiques de signature JWT

      Authentication__Audience: shopflow-api
      # Audience attendue dans le token JWT
      # Doit correspondre au clientId dans Keycloak

      Authentication__RequireHttpsMetadata: false
      # En dev : accepter HTTP (pas de TLS)
      # En production : true (forcer HTTPS)

      # URLs des services backend
      ReverseProxy__Clusters__orderCluster__Destinations__destination1__Address: http://order-service:80
      ReverseProxy__Clusters__productCluster__Destinations__destination1__Address: http://product-service:80
      ReverseProxy__Clusters__paymentCluster__Destinations__destination1__Address: http://payment-service:80
      # Configuration Yarp (Yet Another Reverse Proxy)
      # Définit où router les requêtes

      # Jaeger
      Jaeger__AgentHost: jaeger
      Jaeger__AgentPort: 6831

    ports:
      - "${GATEWAY_PORT}:80"
      # Port public du Gateway
      # Toutes les requêtes clientes passent par là

    networks:
      - shopflow-network

    depends_on:
      keycloak:
        condition: service_healthy
      rabbitmq:
        condition: service_healthy
      jaeger:
        condition: service_started

    healthcheck:
      test: [ "CMD", "curl", "-f", "http://localhost:80/health" ]
      interval: 30s
      timeout: 10s
      retries: 5
      start_period: 40s

  # ----------------------------------------------------------
  # ORDER SERVICE
  # ----------------------------------------------------------
  # Service de gestion des commandes
  order-service:
    build:
      context: ./src/OrderService
      dockerfile: Dockerfile

    container_name: shopflow-order-service

    environment:
      ASPNETCORE_ENVIRONMENT: ${ASPNETCORE_ENVIRONMENT}
      ASPNETCORE_URLS: ${ASPNETCORE_URLS}

      # Connection string SQL Server
      ConnectionStrings__DefaultConnection: Server=sqlserver;Database=ShopFlow_Orders;User Id=sa;Password=${SQL_SA_PASSWORD};TrustServerCertificate=True;
      # Format connection string SQL Server :
      # - Server : nom du service dans Docker Compose
      # - Database : nom de la base (créée automatiquement)
      # - User Id : utilisateur SQL
      # - Password : mot de passe depuis .env
      # - TrustServerCertificate : accepter les certificats auto-signés

      # Connection string RabbitMQ
      ConnectionStrings__RabbitMQ: amqp://${RABBITMQ_USER}:${RABBITMQ_PASS}@rabbitmq:5672
      # Format AMQP URI :
      # amqp://username:password@hostname:port/vhost

      # Configuration Keycloak
      Authentication__Authority: http://keycloak:8080/realms/shopflow
      Authentication__Audience: shopflow-api
      Authentication__RequireHttpsMetadata: false

      # URLs des autres services (pour les appels HTTP)
      Services__ProductService__BaseUrl: http://product-service:80
      Services__PaymentService__BaseUrl: http://payment-service:80

      # Jaeger
      Jaeger__AgentHost: jaeger
      Jaeger__AgentPort: 6831
      Jaeger__ServiceName: order-service

      # Logging
      Logging__LogLevel__Default: ${LOG_LEVEL}

    ports:
      - "${ORDER_SERVICE_PORT}:80"
      # Exposé pour debug/monitoring
      # En production, seulement le Gateway serait exposé

    networks:
      - shopflow-network

    depends_on:
      sqlserver:
        condition: service_healthy
      rabbitmq:
        condition: service_healthy
      keycloak:
        condition: service_healthy

    healthcheck:
      test: [ "CMD", "curl", "-f", "http://localhost:80/health" ]
      interval: 30s
      timeout: 10s
      retries: 5
      start_period: 60s

  # ----------------------------------------------------------
  # PRODUCT SERVICE
  # ----------------------------------------------------------
  # Service de catalogue produits
  product-service:
    build:
      context: ./src/ProductService
      dockerfile: Dockerfile

    container_name: shopflow-product-service

    environment:
      ASPNETCORE_ENVIRONMENT: ${ASPNETCORE_ENVIRONMENT}
      ASPNETCORE_URLS: ${ASPNETCORE_URLS}

      ConnectionStrings__DefaultConnection: Server=sqlserver;Database=ShopFlow_Products;User Id=sa;Password=${SQL_SA_PASSWORD};TrustServerCertificate=True;
      ConnectionStrings__RabbitMQ: amqp://${RABBITMQ_USER}:${RABBITMQ_PASS}@rabbitmq:5672

      Authentication__Authority: http://keycloak:8080/realms/shopflow
      Authentication__Audience: shopflow-api
      Authentication__RequireHttpsMetadata: false

      Jaeger__AgentHost: jaeger
      Jaeger__AgentPort: 6831
      Jaeger__ServiceName: product-service

      Logging__LogLevel__Default: ${LOG_LEVEL}

    ports:
      - "${PRODUCT_SERVICE_PORT}:80"

    networks:
      - shopflow-network

    depends_on:
      sqlserver:
        condition: service_healthy
      rabbitmq:
        condition: service_healthy
      keycloak:
        condition: service_healthy

    healthcheck:
      test: [ "CMD", "curl", "-f", "http://localhost:80/health" ]
      interval: 30s
      timeout: 10s
      retries: 5
      start_period: 60s

  # ----------------------------------------------------------
  # PAYMENT SERVICE
  # ----------------------------------------------------------
  # Service de traitement des paiements
  payment-service:
    build:
      context: ./src/PaymentService
      dockerfile: Dockerfile

    container_name: shopflow-payment-service

    environment:
      ASPNETCORE_ENVIRONMENT: ${ASPNETCORE_ENVIRONMENT}
      ASPNETCORE_URLS: ${ASPNETCORE_URLS}

      ConnectionStrings__DefaultConnection: Server=sqlserver;Database=ShopFlow_Payments;User Id=sa;Password=${SQL_SA_PASSWORD};TrustServerCertificate=True;
      ConnectionStrings__RabbitMQ: amqp://${RABBITMQ_USER}:${RABBITMQ_PASS}@rabbitmq:5672

      Authentication__Authority: http://keycloak:8080/realms/shopflow
      Authentication__Audience: shopflow-api
      Authentication__RequireHttpsMetadata: false

      # Configuration spécifique Payment
      Payment__MaxAmount: 10000
      # Montant maximum autorisé (en euros)
      # Au-delà, le paiement est rejeté

      Payment__AllowedCurrencies: EUR,USD,GBP
      # Devises acceptées

      Jaeger__AgentHost: jaeger
      Jaeger__AgentPort: 6831
      Jaeger__ServiceName: payment-service

      Logging__LogLevel__Default: ${LOG_LEVEL}

    ports:
      - "${PAYMENT_SERVICE_PORT}:80"

    networks:
      - shopflow-network

    depends_on:
      sqlserver:
        condition: service_healthy
      rabbitmq:
        condition: service_healthy
      keycloak:
        condition: service_healthy

    healthcheck:
      test: [ "CMD", "curl", "-f", "http://localhost:80/health" ]
      interval: 30s
      timeout: 10s
      retries: 5
      start_period: 60s

  # ----------------------------------------------------------
  # NOTIFICATION SERVICE
  # ----------------------------------------------------------
  # Service d'envoi de notifications
  notification-service:
    build:
      context: ./src/NotificationService
      dockerfile: Dockerfile

    container_name: shopflow-notification-service

    environment:
      ASPNETCORE_ENVIRONMENT: ${ASPNETCORE_ENVIRONMENT}
      ASPNETCORE_URLS: ${ASPNETCORE_URLS}

      # Pas de base de données pour ce service
      # Il écoute juste les événements et envoie des emails

      ConnectionStrings__RabbitMQ: amqp://${RABBITMQ_USER}:${RABBITMQ_PASS}@rabbitmq:5672

      # Configuration SMTP (envoi d'emails)
      Smtp__Host: smtp.mailtrap.io
      # Mailtrap = service de test d'emails (inbox fake)
      # En production : utiliser un vrai SMTP (SendGrid, AWS SES, etc.)

      Smtp__Port: 2525
      Smtp__Username: your-mailtrap-username
      Smtp__Password: your-mailtrap-password
      Smtp__EnableSsl: true
      Smtp__FromEmail: noreply@shopflow.com
      Smtp__FromName: ShopFlow E-Commerce

      Jaeger__AgentHost: jaeger
      Jaeger__AgentPort: 6831
      Jaeger__ServiceName: notification-service

      Logging__LogLevel__Default: ${LOG_LEVEL}

    ports:
      - "${NOTIFICATION_SERVICE_PORT}:80"

    networks:
      - shopflow-network

    depends_on:
      rabbitmq:
        condition: service_healthy

    healthcheck:
      test: [ "CMD", "curl", "-f", "http://localhost:80/health" ]
      interval: 30s
      timeout: 10s
      retries: 5
      start_period: 40s
```

**Points Importants :**

1. **Ordre de démarrage** : Les `depends_on` garantissent que les bases de données démarrent avant les services

2. **Health checks** : Essentiels pour savoir quand un service est vraiment prêt

3. **Réseaux** : Tous les services sont sur le même réseau et peuvent se parler

4. **Volumes** : Les données survivent aux redémarrages des conteneurs

5. **Variables d'environnement** : Toute la configuration est externalisée

---

## Étape 4 Création des Dockerfiles

Chaque microservice a besoin d'un Dockerfile pour être conteneurisé.

### 4.1 Dockerfile Multi-Stage Standard

Créez un fichier `Dockerfile` dans chaque service (Gateway, OrderService, ProductService, etc.) :

```docker
# Dockerfile multi-stage pour un service .NET
# Ce Dockerfile utilise plusieurs "stages" pour optimiser la taille finale

# ============================================================
# STAGE 1 : BASE
# ============================================================
# Image de base pour l'exécution
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
# aspnet:8.0 = runtime ASP.NET Core seulement (pas de SDK)
# Plus léger que l'image complète

WORKDIR /app
# Définit le dossier de travail dans le conteneur

EXPOSE 80
EXPOSE 443
# Documente les ports utilisés (informatif, pas obligatoire)

# Configuration non-root user (sécurité)
USER app
# Ne pas exécuter en tant que root

# ============================================================
# STAGE 2 : BUILD
# ============================================================
# Image avec le SDK complet pour compiler le code
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
# sdk:8.0 = SDK complet pour compiler

ARG BUILD_CONFIGURATION=Release
# Argument pour choisir Debug ou Release

WORKDIR /src

# Copier les fichiers de projet et restaurer les dépendances
# On copie d'abord les .csproj pour profiter du cache Docker
COPY ["OrderService.csproj", "."]
# Si le .csproj ne change pas, Docker réutilise le cache
# Évite de re-télécharger tous les packages NuGet à chaque build

RUN dotnet restore "./OrderService.csproj"
# Télécharge tous les packages NuGet

# Copier tout le code source
COPY . .
# Maintenant qu'on a les dépendances, on copie le reste

# Compiler le projet
WORKDIR "/src/."
RUN dotnet build "./OrderService.csproj" \
    -c $BUILD_CONFIGURATION \
    -o /app/build
# -c : configuration (Debug/Release)
# -o : dossier de sortie

# ============================================================
# STAGE 3 : PUBLISH
# ============================================================
# Créer la version publiée (optimisée)
FROM build AS publish
ARG BUILD_CONFIGURATION=Release

RUN dotnet publish "./OrderService.csproj" \
    -c $BUILD_CONFIGURATION \
    -o /app/publish \
    /p:UseAppHost=false
# dotnet publish crée une version optimisée et autonome
# /p:UseAppHost=false : pas besoin de l'exécutable natif

# ============================================================
# STAGE 4 : FINAL
# ============================================================
# Image finale (légère, seulement le runtime + app compilée)
FROM base AS final
WORKDIR /app

# Copier les fichiers publiés depuis le stage "publish"
COPY --from=publish /app/publish .
# --from=publish : prendre les fichiers du stage "publish"
# Tous les stages intermédiaires (build, publish) sont jetés

# Point d'entrée : démarrer l'application
ENTRYPOINT ["dotnet", "OrderService.dll"]
# Commande exécutée au démarrage du conteneur
```

**Pourquoi Multi-Stage ?**

1. **Image finale plus légère** :
    - Stage "build" : ~700 MB (SDK complet)
    - Image finale : ~200 MB (runtime seulement)
    - Économie de 500 MB par image !

2. **Builds plus rapides** :
    - Docker cache les layers
    - Si .csproj ne change pas, restore est skippé
    - Seul le code modifié est recompilé

3. **Sécurité** :
    - Pas d'outils de build dans l'image finale
    - Moins de surface d'attaque

**Adaptation pour chaque service :**

Remplacez `OrderService` par le nom du service :

- Gateway.csproj et Gateway.dll
- ProductService.csproj et ProductService.dll
- etc.

### 4.2 Dockerfile avec Shared Kernel

Si vous utilisez SharedKernel, le Dockerfile est légèrement différent :

```docker
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 80
EXPOSE 443
USER app

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
ARG BUILD_CONFIGURATION=Release
WORKDIR /src

# Copier TOUS les .csproj nécessaires
# Important : OrderService dépend de SharedKernel
COPY ["OrderService/OrderService.csproj", "OrderService/"]
COPY ["SharedKernel/SharedKernel.csproj", "SharedKernel/"]

# Restore avec les dépendances de projet
RUN dotnet restore "OrderService/OrderService.csproj"

# Copier tout le code
COPY . .

# Build
WORKDIR "/src/OrderService"
RUN dotnet build "OrderService.csproj" -c $BUILD_CONFIGURATION -o /app/build

FROM build AS publish
ARG BUILD_CONFIGURATION=Release
RUN dotnet publish "OrderService.csproj" -c $BUILD_CONFIGURATION -o /app/publish /p:UseAppHost=false

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "OrderService.dll"]
```

**Différence Clé :**

```docker
# Copier les deux projets
COPY ["OrderService/OrderService.csproj", "OrderService/"]
COPY ["SharedKernel/SharedKernel.csproj", "SharedKernel/"]
```

Le restore résoudra automatiquement la dépendance de projet.

### 4.3 Optimisation avec .dockerignore

Le fichier `.dockerignore` (créé en Partie 1.3) est crucial.

Sans .dockerignore :

```
COPY . .
```

Copie TOUT : bin/, obj/, .git/, etc. = **lent** et **gros**

Avec .dockerignore :

```
COPY . .
```

Copie seulement les fichiers nécessaires = **rapide** et **petit**

---

## Étape 5 Démarrage et Vérifications

### 5.1 Premier Démarrage

**Étape 1 : Vérifier les prérequis**

```bash
# Vérifier que Docker est installé et en cours d'exécution
docker --version
# Sortie attendue : Docker version 24.x.x

docker compose version
# Sortie attendue : Docker Compose version v2.x.x
```

Si Docker n'est pas installé, téléchargez Docker Desktop depuis https://www.docker.com/products/docker-desktop

**Étape 2 : Naviguer vers le projet**

```bash
cd /chemin/vers/ShopFlow
```

**Étape 3 : Vérifier la configuration**

```bash
# Vérifier que le fichier .env existe
ls -la .env

# Vérifier que le fichier docker-compose.yml existe
ls -la docker-compose.yml

# Vérifier que le realm Keycloak existe
ls -la keycloak/realm-export.json
```

**Étape 4 : Build des images Docker**

```bash
# Build de toutes les images
docker compose build

# Options utiles :
# --no-cache : forcer un rebuild complet (ignore le cache)
# --pull : télécharger les dernières versions des images de base
# --progress=plain : afficher tous les détails du build
```

**Ce qui se passe pendant le build :**

```
[+] Building 125.3s (48/48) FINISHED
 => [gateway internal] load build definition
 => [gateway internal] load .dockerignore
 => [gateway internal] load metadata
 => [gateway 1/8] FROM mcr.microsoft.com/dotnet/aspnet:8.0
 => [gateway 2/8] WORKDIR /app
 => [gateway 3/8] COPY [Gateway.csproj, .]
 => [gateway 4/8] RUN dotnet restore
 => [gateway 5/8] COPY . .
 => [gateway 6/8] RUN dotnet build
 => [gateway 7/8] RUN dotnet publish
 => [gateway 8/8] COPY --from=publish /app/publish .
 => [gateway] exporting to image
 => => exporting layers
 => => writing image sha256:abc123...
 => => naming to docker.io/library/shopflow-gateway
...
(même processus pour chaque service)
```

**Durée attendue :**

- Premier build : 5-10 minutes (téléchargement des images de base + packages NuGet)
- Builds suivants : 1-2 minutes (cache Docker)

**Étape 5 : Démarrer tous les services**

```bash
# Démarrer en mode détaché (background)
docker compose up -d

# -d = detached mode (les conteneurs tournent en arrière-plan)
# Sans -d, les logs s'affichent dans le terminal
```

**Ce qui se passe pendant le démarrage :**

```
[+] Running 11/11
 ✔ Network shopflow_shopflow-network    Created
 ✔ Volume "shopflow_sqlserver-data"     Created
 ✔ Volume "shopflow_rabbitmq-data"      Created
 ✔ Volume "shopflow_keycloak-db-data"   Created
 ✔ Volume "shopflow_jaeger-data"        Created
 ✔ Container shopflow-sqlserver          Started
 ✔ Container shopflow-rabbitmq           Started
 ✔ Container shopflow-keycloak-db        Started
 ✔ Container shopflow-jaeger             Started
 ✔ Container shopflow-keycloak           Started
 ✔ Container shopflow-gateway            Started
 ✔ Container shopflow-order-service      Started
 ✔ Container shopflow-product-service    Started
 ✔ Container shopflow-payment-service    Started
 ✔ Container shopflow-notification-service Started
```

**Ordre de démarrage (grâce aux depends_on) :**

1. **Infrastructure de base** : sqlserver, rabbitmq, keycloak-db, jaeger
2. **Services d'infrastructure** : keycloak (attend keycloak-db)
3. **Services métier** : order-service, product-service, payment-service, notification-service
4. **Gateway** : démarre en dernier (attend tous les services backend)

### 5.2 Vérifier l'État des Services

**Commande principale :**

```bash
docker compose ps
```

**Sortie attendue (tous en "healthy") :**

```
NAME                              STATUS              PORTS
shopflow-gateway                  Up (healthy)        0.0.0.0:3000->80/tcp
shopflow-order-service            Up (healthy)        0.0.0.0:5001->80/tcp
shopflow-product-service          Up (healthy)        0.0.0.0:5002->80/tcp
shopflow-payment-service          Up (healthy)        0.0.0.0:5003->80/tcp
shopflow-notification-service     Up (healthy)        0.0.0.0:5004->80/tcp
shopflow-keycloak                 Up (healthy)        0.0.0.0:8080->8080/tcp
shopflow-sqlserver                Up (healthy)        0.0.0.0:1433->1433/tcp
shopflow-rabbitmq                 Up (healthy)        0.0.0.0:5672->5672/tcp, 0.0.0.0:15672->15672/tcp
shopflow-keycloak-db              Up (healthy)        5432/tcp
shopflow-jaeger                   Up                  0.0.0.0:16686->16686/tcp, ...
```

**Statuts possibles :**

- **Up (healthy)** : Service démarré et health check OK
- **Up (health: starting)** : Service démarré, attend que le health check passe
- **Up** : Service démarré, pas de health check configuré
- **Exit (1)** : Service crashé, vérifier les logs

**Si un service n'est pas "healthy" après 2-3 minutes :**

```bash
# Voir les logs du service problématique
docker compose logs order-service

# Voir les logs en temps réel
docker compose logs -f order-service
```

### 5.3 Vérifications Détaillées

**1. Vérifier RabbitMQ**

Ouvrez dans un navigateur : http://localhost:15672

**Connexion** : guest / guest (depuis .env)

**Vérifications** :

- L'interface se charge (RabbitMQ est up)
- Onglet "Queues" : Vous devriez voir des queues créées automatiquement
    - `order-service.order-placed`
    - `payment-service.payment-completed`
    - `notification-service.order-confirmed`
- Onglet "Connections" : Les services sont connectés

**Si l'interface ne se charge pas :**

```bash
docker compose logs rabbitmq
# Chercher des erreurs de démarrage
```

**2. Vérifier Keycloak**

Ouvrez : http://localhost:8080

**Connexion admin** : admin / admin (depuis .env)

**Vérifications** :

- L'interface se charge
- Cliquer sur le dropdown en haut à gauche
- Le realm "shopflow" est listé
- Cliquer sur "shopflow" pour y entrer
- Menu "Clients" : Vous voyez "shopflow-api" et "shopflow-frontend"
- Menu "Users" : Vous voyez testuser, admin, manager

**Si le realm n'est pas importé :**

```bash
# Vérifier que le fichier est bien monté
docker compose exec keycloak ls -la /opt/keycloak/data/import/

# Vérifier les logs d'import
docker compose logs keycloak | grep import
```

**3. Vérifier Jaeger**

Ouvrez : http://localhost:16686

**Vérifications** :

- L'interface se charge
- Dropdown "Service" : Vous devriez voir les services listés une fois qu'ils ont envoyé des traces
    - gateway
    - order-service
    - product-service
    - payment-service
    - notification-service

**Note** : Les services n'apparaissent dans Jaeger qu'après avoir envoyé au moins une trace.

**4. Vérifier SQL Server**

Option 1 : Avec SQL Server Management Studio (SSMS)

```
Server: localhost,1433
Authentication: SQL Server Authentication
Login: sa
Password: (votre SQL_SA_PASSWORD depuis .env)
```

**Bases attendues** :

- ShopFlow_Orders
- ShopFlow_Products
- ShopFlow_Payments

Option 2 : Avec la ligne de commande

```bash
# Se connecter à SQL Server dans le conteneur
docker compose exec sqlserver /opt/mssql-tools/bin/sqlcmd \
    -S localhost \
    -U sa \
    -P "YourStrong@Passw0rd123"

# Lister les bases de données
1> SELECT name FROM sys.databases;
2> GO

# Sortie attendue :
# master
# tempdb
# model
# msdb
# ShopFlow_Orders
# ShopFlow_Products
# ShopFlow_Payments

# Quitter
1> exit
```

**5. Vérifier le Gateway (Swagger)**

Ouvrez : http://localhost:3000/swagger

**Vérifications** :

- Swagger UI se charge
- Vous voyez tous les endpoints des différents services :
    - `/api/orders/*`
    - `/api/products/*`
    - `/api/payments/*`
- Un bouton "Authorize" est visible en haut (pour JWT)

**6. Vérifier les Health Checks**

Chaque service expose un endpoint `/health` :

```bash
# Gateway
curl http://localhost:3000/health

# Order Service
curl http://localhost:5001/health

# Product Service
curl http://localhost:5002/health

# Payment Service
curl http://localhost:5003/health

# Notification Service
curl http://localhost:5004/health
```

**Réponse attendue** (exemple) :

```json
{
  "status": "Healthy",
  "totalDuration": "00:00:00.0234567",
  "entries": {
    "database": {
      "status": "Healthy",
      "description": "Database connection OK"
    },
    "rabbitmq": {
      "status": "Healthy",
      "description": "RabbitMQ connection OK"
    }
  }
}
```

### 5.4 Commandes Utiles

**Voir tous les logs en temps réel :**

```bash
docker compose logs -f
```

**Voir les logs d'un service spécifique :**

```bash
docker compose logs -f order-service
```

**Voir les 100 dernières lignes de logs :**

```bash
docker compose logs --tail=100 order-service
```

**Redémarrer un service :**

```bash
docker compose restart order-service
```

**Arrêter tous les services :**

```bash
docker compose stop
```

**Arrêter et supprimer les conteneurs :**

```bash
docker compose down
```

**Arrêter, supprimer conteneurs ET volumes (perte de données) :**

```bash
docker compose down -v
```

**Voir l'utilisation des ressources :**

```bash
docker stats
```

---

## Étape 6 Tests End-to-End

Maintenant que tout est démarré, testons le flux complet d'une commande.

### 6.1 Obtenir un Token JWT

**Pourquoi ?**

Tous les endpoints de l'API sont protégés. Vous devez vous authentifier pour obtenir un token JWT.

**Méthode 1 : Avec curl**

```bash
curl -X POST 'http://localhost:8080/realms/shopflow/protocol/openid-connect/token' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'client_id=shopflow-api' \
  -d 'username=testuser' \
  -d 'password=password123' \
  -d 'grant_type=password'
```

**Explication de la requête :**

- **URL** : `http://localhost:8080/realms/shopflow/protocol/openid-connect/token`
    - `/realms/shopflow` : Notre realm
    - `/protocol/openid-connect/token` : Endpoint standard OAuth2/OIDC

- **Headers** : `Content-Type: application/x-www-form-urlencoded`
    - Format standard pour OAuth2

- **Body** :
    - `client_id=shopflow-api` : L'application qui demande le token
    - `username=testuser` : L'utilisateur qui se connecte
    - `password=password123` : Son mot de passe
    - `grant_type=password` : Resource Owner Password Flow (pour tests/CLI)

**Réponse attendue :**

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCIgOiAiSldUIiwia2lkIiA6ICJxVzRf...",
  "expires_in": 300,
  "refresh_expires_in": 1800,
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCIgOiAiSldUIiwia2lkIiA6ICI0Yz...",
  "token_type": "Bearer",
  "not-before-policy": 0,
  "session_state": "f3e5a8b9-...",
  "scope": "profile email"
}
```

**Extraire le token :**

```bash
# Avec jq (outil pour parser JSON)
export TOKEN=$(curl -s -X POST 'http://localhost:8080/realms/shopflow/protocol/openid-connect/token' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'client_id=shopflow-api' \
  -d 'username=testuser' \
  -d 'password=password123' \
  -d 'grant_type=password' | jq -r '.access_token')

echo $TOKEN
```

**Méthode 2 : Avec Postman**

1. Créer une nouvelle requête POST
2. URL : `http://localhost:8080/realms/shopflow/protocol/openid-connect/token`
3. Onglet "Body" → "x-www-form-urlencoded"
4. Ajouter les paramètres :
    - client_id : shopflow-api
    - username : testuser
    - password : password123
    - grant_type : password
5. Send
6. Copier le `access_token` de la réponse

**Méthode 3 : Via Swagger UI**

1. Ouvrir http://localhost:3000/swagger
2. Cliquer sur le bouton "Authorize" en haut
3. Dans "Value", coller : `Bearer VOTRE_TOKEN`
4. Cliquer "Authorize"
5. Maintenant toutes les requêtes depuis Swagger incluront le token

### 6.2 Créer des Produits

**Pourquoi créer des produits d'abord ?**

Pour créer une commande, on a besoin de produits existants dans le catalogue.

**Requête :**

```bash
curl -X POST 'http://localhost:3000/api/products' \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "Laptop Dell XPS 15",
    "description": "Ordinateur portable haute performance",
    "price": 1499.99,
    "stock": 10,
    "category": "Electronics",
    "sku": "DELL-XPS15-2024"
  }'
```

**Explication :**

- **Authorization: Bearer $TOKEN** : Le token JWT pour prouver qu'on est authentifié
- **Content-Type: application/json** : On envoie du JSON
- **Body** : Les données du produit

**Réponse attendue :**

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "Laptop Dell XPS 15",
  "description": "Ordinateur portable haute performance",
  "price": 1499.99,
  "stock": 10,
  "category": "Electronics",
  "sku": "DELL-XPS15-2024",
  "createdAt": "2024-02-04T14:30:00Z",
  "updatedAt": "2024-02-04T14:30:00Z"
}
```

**Notez l'ID du produit** : Vous en aurez besoin pour créer une commande.

**Créons plusieurs produits :**

```bash
# Produit 2
curl -X POST 'http://localhost:3000/api/products' \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "iPhone 15 Pro",
    "description": "Dernier smartphone Apple",
    "price": 1199.99,
    "stock": 25,
    "category": "Electronics",
    "sku": "APPLE-IPHONE15PRO"
  }'

# Produit 3
curl -X POST 'http://localhost:3000/api/products' \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "Casque Sony WH-1000XM5",
    "description": "Casque avec réduction de bruit active",
    "price": 399.99,
    "stock": 50,
    "category": "Electronics",
    "sku": "SONY-WH1000XM5"
  }'
```

**Vérifier les produits créés :**

```bash
curl -X GET 'http://localhost:3000/api/products' \
  -H "Authorization: Bearer $TOKEN"
```

**Réponse attendue :**

```json
[
  {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "name": "Laptop Dell XPS 15",
    ...
  },
  {
    "id": "7b9c2d1e-8a3f-4c5b-9d6e-1f2a3b4c5d6e",
    "name": "iPhone 15 Pro",
    ...
  },
  {
    "id": "9e8d7c6b-5a4f-3e2d-1c0b-9a8f7e6d5c4b",
    "name": "Casque Sony WH-1000XM5",
    ...
  }
]
```

### 6.3 Créer une Commande (Scénario de Succès)

**Requête :**

```bash
curl -X POST 'http://localhost:3000/api/orders' \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "customerId": "CUST-001",
    "items": [
      {
        "productId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        "productName": "Laptop Dell XPS 15",
        "quantity": 1,
        "unitPrice": 1499.99
      },
      {
        "productId": "9e8d7c6b-5a4f-3e2d-1c0b-9a8f7e6d5c4b",
        "productName": "Casque Sony WH-1000XM5",
        "quantity": 2,
        "unitPrice": 399.99
      }
    ],
    "shippingAddress": {
      "street": "123 Rue de Rivoli",
      "city": "Paris",
      "postalCode": "75001",
      "country": "France"
    }
  }'
```

**Explication des données :**

- **customerId** : ID du client (récupéré depuis le token JWT en production)
- **items** : Liste des produits commandés
    - `productId` : ID du produit (copié depuis la réponse de création)
    - `quantity` : Nombre d'unités
    - `unitPrice` : Prix unitaire (doit correspondre au prix du produit)
- **shippingAddress** : Adresse de livraison

**Montant total** :

- Laptop : 1499.99 EUR × 1 = 1499.99 EUR
- Casque : 399.99 EUR × 2 = 799.98 EUR
- **Total : 2299.97 EUR**

**Réponse attendue :**

```json
{
  "id": "ORD-2024-0001",
  "customerId": "CUST-001",
  "status": "Pending",
  "totalAmount": 2299.97,
  "items": [
    {
      "productId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "productName": "Laptop Dell XPS 15",
      "quantity": 1,
      "unitPrice": 1499.99,
      "totalPrice": 1499.99
    },
    {
      "productId": "9e8d7c6b-5a4f-3e2d-1c0b-9a8f7e6d5c4b",
      "productName": "Casque Sony WH-1000XM5",
      "quantity": 2,
      "unitPrice": 399.99,
      "totalPrice": 799.98
    }
  ],
  "shippingAddress": {
    "street": "123 Rue de Rivoli",
    "city": "Paris",
    "postalCode": "75001",
    "country": "France"
  },
  "createdAt": "2024-02-04T14:35:00Z",
  "updatedAt": "2024-02-04T14:35:00Z"
}
```

**Notez l'ID de la commande** : `ORD-2024-0001`

### 6.4 Observer le Flux de la Saga

**Ce qui se passe en coulisses :**

```
Temps   Service                 Action                           Événement Publié
------  ----------------------  -------------------------------  ------------------------
T+0s    Order Service           Commande créée                   OrderPlaced
        (status: Pending)
        
T+0.1s  Saga Orchestrator       Reçoit OrderPlaced
        (Order Service)         Décide : vérifier stock
        
T+0.2s  Saga → Product Service  Appel HTTP: Reserve Stock        -
        
T+0.5s  Product Service         Stock réservé avec succès        StockReserved
        (status: Reserved)
        
T+0.6s  Saga Orchestrator       Reçoit StockReserved
                                Décide : traiter paiement
                                Transition: Pending → PaymentPending
        
T+0.7s  Saga → Payment Service  Publie PaymentRequested          PaymentRequested
        
T+1.0s  Payment Service         Paiement traité                  PaymentCompleted
        
T+1.1s  Saga Orchestrator       Reçoit PaymentCompleted
                                Transition: PaymentPending → Completed
                                Publie OrderConfirmed            OrderConfirmed
        
T+1.2s  Notification Service    Reçoit OrderConfirmed
                                Envoie email de confirmation     -
```

**Observer les logs en temps réel :**

```bash
# Terminal 1 : Order Service
docker compose logs -f order-service

# Terminal 2 : Product Service
docker compose logs -f product-service

# Terminal 3 : Payment Service
docker compose logs -f payment-service

# Terminal 4 : Notification Service
docker compose logs -f notification-service
```

**Logs attendus dans Order Service :**

```
[14:35:00 INF] Creating new order for customer CUST-001
[14:35:00 INF] Order ORD-2024-0001 created with status Pending
[14:35:00 INF] Publishing OrderPlaced event for order ORD-2024-0001
[14:35:00 INF] Saga: Received OrderPlaced for order ORD-2024-0001
[14:35:00 INF] Saga: Calling Product Service to reserve stock
[14:35:00 INF] Saga: Stock reserved successfully
[14:35:00 INF] Saga: Transitioning order ORD-2024-0001 to PaymentPending
[14:35:00 INF] Saga: Publishing PaymentRequested event
[14:35:01 INF] Saga: Received PaymentCompleted for order ORD-2024-0001
[14:35:01 INF] Saga: Transitioning order ORD-2024-0001 to Completed
[14:35:01 INF] Saga: Publishing OrderConfirmed event
```

**Logs attendus dans Product Service :**

```
[14:35:00 INF] Reserving stock for order ORD-2024-0001
[14:35:00 INF] Product 3fa85f64-... : stock before = 10, after = 9
[14:35:00 INF] Product 9e8d7c6b-... : stock before = 50, after = 48
[14:35:00 INF] Stock reserved successfully for order ORD-2024-0001
[14:35:00 INF] Publishing StockReserved event
```

**Logs attendus dans Payment Service :**

```
[14:35:01 INF] Received PaymentRequested for order ORD-2024-0001
[14:35:01 INF] Processing payment: amount = 2299.97 EUR
[14:35:01 INF] Payment validation: amount < 10000 EUR, OK
[14:35:01 INF] Payment processed successfully
[14:35:01 INF] Publishing PaymentCompleted event for order ORD-2024-0001
```

**Logs attendus dans Notification Service :**

```
[14:35:01 INF] Received OrderConfirmed event for order ORD-2024-0001
[14:35:01 INF] Sending confirmation email to testuser@shopflow.com
[14:35:01 INF] Email sent successfully
[14:35:01 INF] Subject: Confirmation de votre commande ORD-2024-0001
```

### 6.5 Vérifier la Commande

**Requête :**

```bash
curl -X GET 'http://localhost:3000/api/orders/ORD-2024-0001' \
  -H "Authorization: Bearer $TOKEN"
```

**Réponse attendue :**

```json
{
  "id": "ORD-2024-0001",
  "customerId": "CUST-001",
  "status": "Completed",
  "totalAmount": 2299.97,
  "items": [
    ...
  ],
  "shippingAddress": {
    ...
  },
  "createdAt": "2024-02-04T14:35:00Z",
  "updatedAt": "2024-02-04T14:35:01Z",
  "completedAt": "2024-02-04T14:35:01Z"
}
```

**Le status est "Completed"** : La saga a réussi !

**Vérifier le stock des produits :**

```bash
curl -X GET 'http://localhost:3000/api/products/3fa85f64-5717-4562-b3fc-2c963f66afa6' \
  -H "Authorization: Bearer $TOKEN"
```

**Stock attendu :**

- Laptop : 10 → 9 (réservé 1)
- Casque : 50 → 48 (réservé 2)

### 6.6 Vérifier dans RabbitMQ

Ouvrez http://localhost:15672 (guest / guest)

**Onglet "Queues" :**

Vous devriez voir des queues avec des messages traités :

```
Name                                Messages Ready    Messages Unacked    Total
order-service.order-placed          0                 0                   1 (total processed)
product-service.stock-reserved      0                 0                   1
payment-service.payment-requested   0                 0                   1
payment-service.payment-completed   0                 0                   1
notification-service.order-confirmed 0                0                   1
```

**"Messages Ready" = 0** : Tous les messages ont été consommés

**"Total" > 0** : Des messages ont été traités

**Si "Messages Ready" > 0** : Des messages sont en attente, un consommateur ne fonctionne peut-être pas.

---

## Étape 7 Scénarios d'Échec

Testons maintenant que la saga gère correctement les échecs.

### 7.1 Scénario : Montant Trop Élevé (Paiement Rejeté)

**Configuration du Payment Service :**

Dans docker-compose.yml, nous avons configuré :

```yaml
Payment__MaxAmount: 10000
```

Le Payment Service rejette tout paiement > 10000 EUR.

**Créer une commande > 10000 EUR :**

```bash
curl -X POST 'http://localhost:3000/api/orders' \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "customerId": "CUST-001",
    "items": [
      {
        "productId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        "productName": "Laptop Dell XPS 15",
        "quantity": 10,
        "unitPrice": 1499.99
      }
    ],
    "shippingAddress": {
      "street": "123 Rue de Rivoli",
      "city": "Paris",
      "postalCode": "75001",
      "country": "France"
    }
  }'
```

**Montant total** : 1499.99 × 10 = **14999.90 EUR** (> 10000 EUR)

**Réponse attendue :**

```json
{
  "id": "ORD-2024-0002",
  "customerId": "CUST-001",
  "status": "Pending",
  "totalAmount": 14999.90,
  ...
}
```

**Attendre quelques secondes, puis vérifier la commande :**

```bash
curl -X GET 'http://localhost:3000/api/orders/ORD-2024-0002' \
  -H "Authorization: Bearer $TOKEN"
```

**Réponse attendue :**

```json
{
  "id": "ORD-2024-0002",
  "customerId": "CUST-001",
  "status": "Cancelled",
  "totalAmount": 14999.90,
  "cancellationReason": "Payment rejected: Amount exceeds maximum allowed (10000 EUR)",
  ...
}
```

**Le status est "Cancelled"** : La saga a détecté l'échec du paiement et a annulé la commande.

**Observer les logs :**

```bash
docker compose logs payment-service | grep "ORD-2024-0002"
```

**Logs attendus :**

```
[14:40:00 INF] Received PaymentRequested for order ORD-2024-0002
[14:40:00 WRN] Payment rejected: amount 14999.90 exceeds maximum 10000.00
[14:40:00 INF] Publishing PaymentFailed event for order ORD-2024-0002
```

```bash
docker compose logs order-service | grep "ORD-2024-0002"
```

```
[14:40:00 INF] Saga: Received PaymentFailed for order ORD-2024-0002
[14:40:00 INF] Saga: Initiating compensation - releasing stock
[14:40:00 INF] Saga: Transitioning order ORD-2024-0002 to Cancelled
[14:40:00 INF] Saga: Publishing OrderCancelled event
```

**Vérifier le stock :**

Le stock des Laptops devrait être revenu à sa valeur originale (la réservation a été annulée).

```bash
curl -X GET 'http://localhost:3000/api/products/3fa85f64-5717-4562-b3fc-2c963f66afa6' \
  -H "Authorization: Bearer $TOKEN"
```

**Stock attendu** : 9 (inchangé, la compensation a relâché les 10 unités réservées)

**Ce que cela démontre :**

1. **Le Payment Service valide les règles métier** : Montant max
2. **La saga détecte l'échec** : PaymentFailed event
3. **La compensation est exécutée** : Stock relâché
4. **La commande est marquée "Cancelled"** : État final cohérent
5. **Le système reste dans un état cohérent** : Pas de stock "bloqué"

### 7.2 Scénario : Stock Insuffisant

**Contexte :**

Un produit a un stock de 9 unités (Laptop). Essayons d'en commander 15.

**Requête :**

```bash
curl -X POST 'http://localhost:3000/api/orders' \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "customerId": "CUST-001",
    "items": [
      {
        "productId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        "productName": "Laptop Dell XPS 15",
        "quantity": 15,
        "unitPrice": 1499.99
      }
    ],
    "shippingAddress": {
      "street": "123 Rue de Rivoli",
      "city": "Paris",
      "postalCode": "75001",
      "country": "France"
    }
  }'
```

**Réponse attendue :**

```json
{
  "type": "https://tools.ietf.org/html/rfc7231#section-6.5.1",
  "title": "Bad Request",
  "status": 400,
  "detail": "Insufficient stock for product 3fa85f64-5717-4562-b3fc-2c963f66afa6. Available: 9, Requested: 15"
}
```

**La commande est rejetée immédiatement** : Validation côté Order Service avant même de créer la commande.

**Ce que cela démontre :**

1. **Validation précoce** : Erreurs détectées tôt dans le flux
2. **Pas de saga inutile** : Pas besoin de démarrer une saga vouée à l'échec
3. **Feedback clair** : Message d'erreur détaillé pour le client

### 7.3 Scénario : Service Indisponible (Circuit Breaker)

**Objectif :**

Voir comment le Circuit Breaker protège le système quand un service est mort.

**Étape 1 : Arrêter le Product Service**

```bash
docker compose stop product-service
```

**Étape 2 : Créer une commande**

```bash
curl -X POST 'http://localhost:3000/api/orders' \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
    "customerId": "CUST-001",
    "items": [
      {
        "productId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        "productName": "Laptop Dell XPS 15",
        "quantity": 1,
        "unitPrice": 1499.99
      }
    ],
    "shippingAddress": {
      "street": "123 Rue de Rivoli",
      "city": "Paris",
      "postalCode": "75001",
      "country": "France"
    }
  }'
```

**Premier appel :**

Le système essaie d'appeler le Product Service, timeout après quelques secondes, puis retry.

**Durée** : ~12 secondes (timeout + retries, voir LAB 4 sur Polly)

**Réponse :**

```json
{
  "type": "https://tools.ietf.org/html/rfc7231#section-6.5.3",
  "title": "Service Unavailable",
  "status": 503,
  "detail": "Product Service is currently unavailable. Please try again later."
}
```

**Faire 5 appels de plus rapidement :**

```bash
for i in {1..5}; do
  curl -X POST 'http://localhost:3000/api/orders' \
    -H "Authorization: Bearer $TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{...}'
  echo ""
done
```

**À partir du 4ème ou 5ème appel :**

**Durée** : < 1 seconde (circuit ouvert, échec immédiat)

**Réponse :**

```json
{
  "type": "https://tools.ietf.org/html/rfc7231#section-6.5.3",
  "title": "Service Unavailable",
  "status": 503,
  "detail": "Circuit breaker is open for Product Service. Service is temporarily unavailable."
}
```

**Observer les logs :**

```bash
docker compose logs order-service | grep "Circuit"
```

```
[14:45:00 WRN] Product Service call failed after 3 retries
[14:45:05 WRN] Product Service call failed after 3 retries
[14:45:10 WRN] Product Service call failed after 3 retries
[14:45:15 ERR] Circuit breaker OPEN for Product Service - too many failures
[14:45:16 INF] Request rejected by circuit breaker (Product Service)
[14:45:17 INF] Request rejected by circuit breaker (Product Service)
```

**Ce que cela démontre :**

1. **Fail-fast après détection de panne** : < 1 seconde au lieu de 12 secondes
2. **Protection du service défaillant** : Plus d'appels HTTP inutiles
3. **Meilleure expérience utilisateur** : Feedback rapide

**Étape 3 : Redémarrer le Product Service**

```bash
docker compose start product-service

# Attendre que le service soit "healthy"
docker compose ps product-service
```

**Attendre 30 secondes** (durée du circuit breaker)

**Refaire un appel :**

```bash
curl -X POST 'http://localhost:3000/api/orders' \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{...}'
```

**Si le service est rétabli** :

La commande devrait réussir. Le circuit se referme automatiquement.

```
[14:46:00 INF] Circuit breaker HALF-OPEN - testing Product Service
[14:46:00 INF] Product Service call succeeded
[14:46:00 INF] Circuit breaker CLOSED - Product Service is healthy again
```

---

## Étape 8 Observabilité avec Jaeger

### 8.1 Comprendre le Tracing Distribué

**Problème sans tracing :**

Quand une requête échoue dans un système de microservices :

- Quel service a causé l'erreur ?
- Combien de temps chaque service a pris ?
- Y a-t-il des appels inutiles ou redondants ?
- Quelle est la chaîne d'appels complète ?

**Solution : Distributed Tracing**

Chaque requête reçoit un **Trace ID** unique qui est propagé à travers tous les services. Chaque service enregistre ses
opérations comme des **Spans** liés à ce Trace ID.

```
Trace ID: abc123-def456-789ghi

├─ Span: gateway.receive_request (5ms)
│
├─ Span: order-service.create_order (180ms)
│  │
│  ├─ Span: order-service.validate_order (10ms)
│  │
│  ├─ Span: order-service.call_product_service (60ms)
│  │  │
│  │  └─ Span: product-service.reserve_stock (55ms)
│  │     │
│  │     └─ Span: product-service.update_database (45ms)
│  │
│  └─ Span: order-service.publish_event (5ms)
│
└─ Span: gateway.send_response (2ms)

Total: 185ms
```

### 8.2 Accéder à l'Interface Jaeger

Ouvrez http://localhost:16686

**Interface Jaeger :**

```
┌─────────────────────────────────────────────────────────┐
│  Jaeger UI                                    [Search]  │
├─────────────────────────────────────────────────────────┤
│  Service:  [gateway          ▼]                         │
│  Operation: [All             ▼]                         │
│  Lookback:  [Last Hour       ▼]                         │
│  Min Duration: [____]  Max Duration: [____]             │
│  Tags: [____________________]                           │
│  Limit Results: [20      ▼]                             │
│                                                          │
│  [Find Traces]                                          │
└─────────────────────────────────────────────────────────┘
```

### 8.3 Rechercher une Trace

**Étape 1 : Sélectionner un service**

Dans le dropdown "Service", sélectionnez **gateway**

**Étape 2 : Filtrer par opération (optionnel)**

Dans "Operation", vous pouvez filtrer par endpoint :

- `POST /api/orders`
- `GET /api/orders/{id}`
- etc.

**Étape 3 : Définir la période**

"Lookback" : Sélectionnez "Last Hour" (ou "Last 15 minutes")

**Étape 4 : Rechercher**

Cliquez sur **"Find Traces"**

**Résultat :**

Une liste de traces s'affiche, triée par durée :

```
Duration    Spans   Services   Started At           Trace ID
250ms       12      5          14:35:00.123         abc123...
2.5s        15      5          14:40:00.456         def456...
50ms        8       4          14:42:00.789         ghi789...
```

**Observation :**

- La trace de 2.5s est probablement celle avec le Product Service arrêté (timeouts + retries)
- La trace de 250ms est une requête normale avec succès
- La trace de 50ms pourrait être une requête GET simple

### 8.4 Analyser une Trace Détaillée

**Cliquez sur une trace** (par exemple, celle de 250ms)

**Vue détaillée :**

```
┌─────────────────────────────────────────────────────────────────────┐
│ Trace: abc123-def456-789ghi                                         │
│ Started: 2024-02-04 14:35:00.123                                    │
│ Duration: 250ms                                                     │
│ Services: 5 (gateway, order-service, product-service, payment-     │
│           service, notification-service)                            │
│ Spans: 12                                                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│ Timeline View:                                                      │
│                                                                      │
│ gateway: POST /api/orders                          [■■■■■■■■■■■■■ ] 250ms
│   |                                                                 │
│   ├─ gateway: validate_jwt                         [■ ] 5ms        │
│   |                                                                 │
│   └─ gateway: proxy_to_order_service               [■■■■■■■■■■■■ ] 240ms
│      |                                                              │
│      └─ order-service: create_order                [■■■■■■■■■■■ ] 235ms
│         |                                                           │
│         ├─ order-service: validate_order           [■ ] 10ms       │
│         |                                                           │
│         ├─ order-service: save_to_database         [■■ ] 25ms      │
│         |                                                           │
│         ├─ order-service: reserve_stock            [■■■■ ] 60ms    │
│         |  |                                                        │
│         |  └─ product-service: reserve_stock       [■■■ ] 55ms     │
│         |     |                                                     │
│         |     └─ product-service: update_database  [■■ ] 45ms      │
│         |                                                           │
│         ├─ order-service: publish_order_placed     [■ ] 5ms        │
│         |                                                           │
│         └─ order-service: saga_state_machine       [■■■■■■ ] 120ms │
│            |                                                        │
│            ├─ payment-service: process_payment     [■■■ ] 50ms     │
│            |  |                                                     │
│            |  └─ payment-service: validate_and_charge [■■ ] 45ms   │
│            |                                                        │
│            ├─ order-service: update_order_status   [■ ] 10ms       │
│            |                                                        │
│            └─ notification-service: send_email     [■■■ ] 50ms     │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Analyse :**

1. **gateway: validate_jwt (5ms)** : Validation du token JWT
    - Très rapide : le JWT est validé localement (vérification de signature)

2. **order-service: validate_order (10ms)** : Validation métier de la commande
    - Vérifications : produits valides, quantités positives, etc.

3. **order-service: save_to_database (25ms)** : Sauvegarde initiale
    - Insertion de la commande avec status "Pending"

4. **order-service → product-service: reserve_stock (60ms)** :
    - Appel HTTP synchrone au Product Service
    - Le plus long : 55ms dans le Product Service dont 45ms en base de données
    - **Optimisation possible** : Mettre un cache devant le Product Service

5. **order-service: publish_order_placed (5ms)** : Publication de l'événement
    - RabbitMQ est rapide : 5ms pour publier

6. **order-service: saga_state_machine (120ms)** : Orchestration de la saga
    - Inclut les appels au Payment Service et Notification Service
    - **payment-service: process_payment (50ms)** : Traitement du paiement
    - **notification-service: send_email (50ms)** : Envoi de l'email

**Durée totale** : 250ms de bout en bout

### 8.5 Identifier un Problème de Performance

**Cliquez sur la trace de 2.5s** (celle avec le timeout)

```
Timeline View:

gateway: POST /api/orders                          [■■■■■■■■■■■■■■■■■] 2500ms
  |
  └─ order-service: create_order                   [■■■■■■■■■■■■■■■■ ] 2490ms
     |
     ├─ order-service: validate_order              [■ ] 10ms
     |
     ├─ order-service: reserve_stock               [■■■■■■■■■■■■■■■ ] 2450ms
     |  |
     |  ├─ HTTP Call: product-service (Attempt 1)  [■■■■■ ] 3000ms TIMEOUT
     |  |
     |  ├─ Wait (backoff)                          [■ ] 1000ms
     |  |
     |  ├─ HTTP Call: product-service (Attempt 2)  [■■■■■ ] 3000ms TIMEOUT
     |  |
     |  ├─ Wait (backoff)                          [■■ ] 2000ms
     |  |
     |  └─ HTTP Call: product-service (Attempt 3)  [■■■■■ ] 3000ms TIMEOUT
     |     
     |     Total: 3s × 3 + 3s backoff = 12s
     |
     └─ order-service: handle_error                [■ ] 5ms

Total: 2500ms (Gateway timeout avant les 3 tentatives complètes)
```

**Analyse du problème :**

1. **Appel au Product Service échoue** : Timeout après 3 secondes
2. **Retry automatique** : 3 tentatives avec backoff exponentiel
3. **Durée totale des retries** : ~12 secondes
4. **Gateway timeout** : Le Gateway a un timeout global de 2.5s, donc il coupe avant

**Solutions possibles :**

1. **Augmenter les ressources du Product Service** : Plus de CPU/RAM
2. **Optimiser la requête SQL** : Index manquants ?
3. **Ajouter un cache** : Redis devant le Product Service
4. **Ajuster les timeouts** : Timeout de 3s peut-être trop long
5. **Circuit Breaker** : Détecter plus vite que le service est mort

### 8.6 Comparer Deux Traces

**Fonctionnalité de Jaeger :**

Vous pouvez comparer deux traces côte à côte pour voir les différences.

**Cas d'usage :**

- Comparer une requête lente vs rapide
- Comparer avant/après une optimisation
- Comparer une requête qui a réussi vs échoué

**Procédure :**

1. Cochez les cases de 2 traces dans la liste
2. Cliquez sur "Compare Traces"
3. Vue côte à côte :

```
Trace A (250ms)                      Trace B (2500ms)
───────────────────────────────────────────────────────────
gateway: 5ms                         gateway: 5ms
order-service: 235ms                 order-service: 2490ms
  validate: 10ms                       validate: 10ms
  reserve_stock: 60ms                  reserve_stock: 2450ms ← PROBLÈME ICI
    product-service: 55ms                product-service: N/A (timeout)
  saga: 120ms                          saga: N/A (échec précoce)
```

**Conclusion immédiate** : Le problème est dans l'appel au Product Service.

### 8.7 Tags et Logs

**Cliquez sur un span spécifique** (par exemple, "product-service: reserve_stock")

**Détails du span :**

```
Span: product-service.reserve_stock
Duration: 55ms
Start: 2024-02-04 14:35:00.180
End: 2024-02-04 14:35:00.235

Tags:
  span.kind: server
  http.method: POST
  http.url: /api/products/reserve
  http.status_code: 200
  order.id: ORD-2024-0001
  product.id: 3fa85f64-5717-4562-b3fc-2c963f66afa6
  product.quantity: 1
  db.system: mssql
  db.name: ShopFlow_Products

Logs:
  14:35:00.180 - Received reserve stock request
  14:35:00.185 - Validating product exists
  14:35:00.190 - Product found, current stock: 10
  14:35:00.195 - Checking if sufficient stock
  14:35:00.200 - Stock sufficient, proceeding with reservation
  14:35:00.205 - Starting database transaction
  14:35:00.230 - Stock updated, new stock: 9
  14:35:00.235 - Transaction committed successfully
```

**Les Tags permettent de :**

- Filtrer les traces par critères (ex: toutes les traces avec http.status_code = 500)
- Corréler avec d'autres systèmes (ex: order.id pour chercher dans les logs)
- Analyser par dimension (ex: performance par product.id)

**Les Logs permettent de :**

- Voir exactement ce qui s'est passé dans le span
- Débugger des problèmes spécifiques
- Chronologie précise des événements

---

## Étape 9 Troubleshooting et Problèmes Courants

### 9.1 Service Ne Démarre Pas

**Symptôme :**

```bash
docker compose ps
# Sortie :
shopflow-order-service  Exit (1)
```

**Diagnostic :**

```bash
# Voir les logs du service
docker compose logs order-service

# Voir les dernières 50 lignes
docker compose logs --tail=50 order-service
```

**Erreurs Courantes :**

**1. Erreur de connexion à SQL Server**

```
Error: Cannot open database "ShopFlow_Orders" requested by the login.
The login failed.
```

**Solutions :**

a. Vérifier que SQL Server est démarré et healthy :

```bash
docker compose ps sqlserver
# Doit être "Up (healthy)"
```

b. Vérifier la connection string dans docker-compose.yml :

```yaml
ConnectionStrings__DefaultConnection: Server=sqlserver;...
```

c. Vérifier le mot de passe dans .env :

```bash
cat .env | grep SQL_SA_PASSWORD
```

d. Se connecter manuellement à SQL Server pour tester :

```bash
docker compose exec sqlserver /opt/mssql-tools/bin/sqlcmd \
    -S localhost -U sa -P "YourStrong@Passw0rd123"
```

**2. Erreur de connexion à RabbitMQ**

```
RabbitMQ.Client.Exceptions.BrokerUnreachableException: 
None of the specified endpoints were reachable
```

**Solutions :**

a. Vérifier que RabbitMQ est démarré :

```bash
docker compose ps rabbitmq
```

b. Vérifier les credentials dans .env :

```bash
cat .env | grep RABBITMQ
```

c. Tester la connexion manuellement :

```bash
# Installer un client AMQP (ex: amqp-tools sur Ubuntu)
sudo apt-get install amqp-tools

# Tester la connexion
amqp-declare-queue -u "amqp://guest:guest@localhost:5672" -q test-queue
```

**3. Erreur de build Docker**

```
failed to solve: failed to compute cache key: 
"/OrderService.csproj" not found
```

**Solution :**

Le Dockerfile ne trouve pas le .csproj. Vérifier le `context` dans docker-compose.yml :

```yaml
order-service:
  build:
    context: ./src/OrderService  # Doit pointer vers le bon dossier
    dockerfile: Dockerfile
```

**4. Port déjà utilisé**

```
Error: Bind for 0.0.0.0:5001 failed: port is already allocated
```

**Solutions :**

a. Voir quel processus utilise le port :

```bash
# Linux/Mac
sudo lsof -i :5001

# Windows
netstat -ano | findstr :5001
```

b. Changer le port dans docker-compose.yml :

```yaml
ports:
  - "5101:80"  # Utiliser 5101 au lieu de 5001
```

c. Arrêter le processus qui utilise le port :

```bash
# Si c'est un ancien conteneur Docker
docker ps -a | grep 5001
docker rm -f <container_id>
```

### 9.2 Token JWT Rejeté

**Symptôme :**

```bash
curl http://localhost:3000/api/orders \
  -H "Authorization: Bearer $TOKEN"

# Réponse :
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer error="invalid_token"
```

**Causes Possibles :**

**1. Token expiré**

Les tokens JWT expirent après 5 minutes (configuration par défaut).

**Solution :**

Obtenir un nouveau token :

```bash
export TOKEN=$(curl -s -X POST 'http://localhost:8080/realms/shopflow/protocol/openid-connect/token' \
  -d 'client_id=shopflow-api' \
  -d 'username=testuser' \
  -d 'password=password123' \
  -d 'grant_type=password' | jq -r '.access_token')
```

**2. Mauvaise configuration de l'Authority**

Le service ne peut pas valider le token car l'URL Keycloak est incorrecte.

**Vérifier dans docker-compose.yml** :

```yaml
Authentication__Authority: http://keycloak:8080/realms/shopflow
```

**Important** : Utiliser `http://keycloak:8080` (nom du service Docker), PAS `http://localhost:8080`

**3. Keycloak pas encore démarré**

Si le service démarre avant Keycloak, il ne peut pas récupérer les clés de validation.

**Solution** :

Redémarrer le service :

```bash
docker compose restart order-service
```

**4. Realm pas importé**

Le realm "shopflow" n'existe pas dans Keycloak.

**Vérifier** :

Ouvrir http://localhost:8080, se connecter, vérifier que le realm existe.

**Solution** :

Réimporter le realm :

```bash
docker compose down keycloak
docker compose up -d keycloak
```

### 9.3 Messages Pas Consommés

**Symptôme :**

Dans RabbitMQ (http://localhost:15672), vous voyez des messages dans "Messages Ready" qui ne sont pas consommés.

```
Queue                              Messages Ready
order-service.order-placed         5
payment-service.payment-requested  3
```

**Diagnostic :**

**1. Vérifier que le consommateur est en cours d'exécution**

```bash
docker compose ps notification-service
# Doit être "Up"
```

**2. Vérifier les logs du consommateur**

```bash
docker compose logs notification-service
```

**Chercher :**

```
Registered consumer for queue: order-service.order-placed
```

Si ce message n'apparaît pas, le consommateur n'est pas enregistré.

**3. Vérifier les connexions RabbitMQ**

Dans l'interface RabbitMQ, onglet "Connections" :

Vous devriez voir une connexion pour chaque service consommateur.

**Causes Possibles :**

**a. Erreur dans le consommateur**

```bash
docker compose logs notification-service | grep Error
```

Si vous voyez :

```
Error processing message: NullReferenceException
```

Le consommateur crash à chaque message. Fixer le bug dans le code.

**b. Dead Letter Queue**

Les messages peuvent être redirigés vers une Dead Letter Queue si le consommateur les rejette.

**Vérifier** :

Dans RabbitMQ, chercher des queues avec "_dlq" ou "_dead_letter".

**c. Binding manquant**

Le consommateur écoute la mauvaise queue ou l'exchange n'est pas bindé.

**Vérifier dans RabbitMQ** :

Onglet "Exchanges" → Cliquer sur l'exchange → Voir les bindings

### 9.4 Problèmes de Performance

**Symptôme :**

Les requêtes sont très lentes (> 5 secondes).

**Diagnostic avec Jaeger :**

1. Ouvrir http://localhost:16686
2. Chercher les traces lentes (> 1 seconde)
3. Analyser quelle opération prend du temps

**Causes Courantes :**

**1. N+1 Query Problem**

Le service fait 1 requête pour récupérer les commandes, puis 1 requête par produit pour récupérer les détails.

**Solution** : Utiliser Eager Loading ou faire un JOIN.

**2. Pas d'index sur la base de données**

Les requêtes SQL font des table scans.

**Solution** :

```sql
-- Se connecter à SQL Server
docker
compose exec sqlserver /opt/mssql-tools/bin/sqlcmd
\
    -S localhost -U sa -P "YourStrong@Passw0rd123"
\
    -d ShopFlow_Orders

-- Voir les index existants
SELECT *
FROM sys.indexes
WHERE object_id = OBJECT_ID('Orders');

-- Créer un index si manquant
CREATE INDEX IX_Orders_CustomerId ON Orders (CustomerId);
CREATE INDEX IX_Orders_Status ON Orders (Status);
```

**3. Trop de logs**

Le service log chaque requête SQL en détail.

**Solution** :

Ajuster le niveau de log dans docker-compose.yml :

```yaml
Logging__LogLevel__Default: Information  # Au lieu de Debug
```

### 9.5 Problèmes Réseau

**Symptôme :**

Un service ne peut pas appeler un autre service.

```
HttpRequestException: No such host is known (product-service)
```

**Causes :**

**1. Services pas sur le même réseau**

Vérifier dans docker-compose.yml que tous les services ont :

```yaml
networks:
  - shopflow-network
```

**2. Mauvais nom de service**

Le nom doit correspondre exactement au nom du service dans docker-compose.yml.

**Test :**

```bash
# Se connecter au conteneur order-service
docker compose exec order-service bash

# Tester la résolution DNS
ping product-service
# Doit résoudre en une IP Docker

# Tester l'accès HTTP
curl http://product-service:80/health
# Doit retourner le health check
```

### 9.6 Conteneur en Restart Loop

**Symptôme :**

```bash
docker compose ps
# Sortie :
shopflow-order-service  Restarting
```

Le conteneur démarre, crash, redémarre, crash, etc.

**Diagnostic :**

```bash
# Voir les logs
docker compose logs order-service

# Voir les derniers redémarrages
docker compose events order-service
```

**Causes Courantes :**

**1. Exception au démarrage**

```
Unhandled exception: NullReferenceException at startup
```

**Solution** : Fixer le bug dans le code.

**2. Health check qui échoue immédiatement**

Le health check échoue avant que le service soit prêt.

**Solution** :

Augmenter `start_period` dans docker-compose.yml :

```yaml
healthcheck:
  test: [ "CMD", "curl", "-f", "http://localhost:80/health" ]
  start_period: 90s  # Augmenté de 60s à 90s
```

**3. Dépendance circulaire**

Service A attend Service B, mais Service B attend Service A.

**Solution** :

Revoir les `depends_on` dans docker-compose.yml.

---

## Étape 10 Checklist Finale et Validation

### 10.1 Checklist Complète

Vérifiez que vous avez bien complété et testé tous les éléments :

**Infrastructure :**

- [ ] Docker et Docker Compose installés
- [ ] Fichier .env créé avec tous les mots de passe
- [ ] Fichier docker-compose.yml complet
- [ ] Dockerfile créé pour chaque service
- [ ] .dockerignore configuré

**Keycloak :**

- [ ] Realm "shopflow" importé
- [ ] Client "shopflow-api" configuré
- [ ] Utilisateurs créés (testuser, admin, manager)
- [ ] Rôles assignés correctement
- [ ] Interface Keycloak accessible (http://localhost:8080)

**Services :**

- [ ] SQL Server démarré et healthy
- [ ] RabbitMQ démarré et healthy
- [ ] Jaeger démarré et accessible
- [ ] Gateway démarré et healthy
- [ ] Order Service démarré et healthy
- [ ] Product Service démarré et healthy
- [ ] Payment Service démarré et healthy
- [ ] Notification Service démarré et healthy

**Health Checks :**

- [ ] Tous les services retournent "Healthy" sur /health
- [ ] SQL Server : Bases de données créées
- [ ] RabbitMQ : Queues créées automatiquement
- [ ] Keycloak : Realm visible

**Authentification :**

- [ ] Token JWT obtenu via Keycloak
- [ ] Token accepté par le Gateway
- [ ] Token validé par les services backend

**Fonctionnalités Métier :**

- [ ] Produits créés avec succès
- [ ] Produits listés correctement
- [ ] Commande créée avec succès (montant < 10000 EUR)
- [ ] Commande passée à "Completed"
- [ ] Stock des produits décrémenté

**Saga :**

- [ ] Événement OrderPlaced publié
- [ ] Stock réservé par Product Service
- [ ] Paiement traité par Payment Service
- [ ] Commande confirmée (status = Completed)
- [ ] Notification envoyée

**Scénarios d'Échec :**

- [ ] Montant > 10000 EUR : Paiement rejeté
- [ ] Commande passée à "Cancelled"
- [ ] Stock relâché (compensation)
- [ ] Stock insuffisant : Commande rejetée immédiatement
- [ ] Service arrêté : Circuit Breaker activé
- [ ] Circuit Breaker : Échecs rapides (<1s)

**Observabilité :**

- [ ] Traces visibles dans Jaeger
- [ ] Tous les services apparaissent dans Jaeger
- [ ] Traces détaillées avec spans pour chaque opération
- [ ] Tags et logs présents dans les spans
- [ ] Traces de succès et d'échec identifiables

**RabbitMQ :**

- [ ] Queues créées automatiquement
- [ ] Messages publiés visibles dans RabbitMQ UI
- [ ] Messages consommés (Messages Ready = 0)
- [ ] Connexions actives pour chaque service

### 10.2 Tests de Régression

Avant de considérer le système comme "production-ready", effectuez ces tests :

**Test 1 : Redémarrage Complet**

```bash
# Arrêter tout
docker compose down

# Supprimer les volumes (reset complet)
docker compose down -v

# Redémarrer
docker compose up -d

# Attendre que tout soit healthy (2-3 minutes)
watch docker compose ps

# Retester tout le workflow
```

**Résultat attendu** : Tout fonctionne comme avant.

**Test 2 : Charge Légère**

```bash
# Créer 50 commandes en parallèle
for i in {1..50}; do
  curl -X POST 'http://localhost:3000/api/orders' \
    -H "Authorization: Bearer $TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{...}' &
done

# Attendre que tout se termine
wait

# Vérifier dans Jaeger : toutes les traces doivent être présentes
```

**Résultat attendu** : Toutes les commandes réussissent.

**Test 3 : Panne et Récupération**

```bash
# Arrêter un service au milieu de l'activité
docker compose stop product-service

# Faire des requêtes (qui vont échouer)
for i in {1..5}; do
  curl -X POST 'http://localhost:3000/api/orders' ...
done

# Redémarrer le service
docker compose start product-service

# Attendre que le circuit se referme (30s)
sleep 30

# Refaire des requêtes (qui doivent réussir)
for i in {1..5}; do
  curl -X POST 'http://localhost:3000/api/orders' ...
done
```

**Résultat attendu** :

- Les requêtes pendant la panne échouent rapidement (circuit ouvert)
- Les requêtes après récupération réussissent
- Aucune corruption de données

**Test 4 : Idempotence**

```bash
# Créer une commande
RESPONSE=$(curl -X POST 'http://localhost:3000/api/orders' \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{...}')

ORDER_ID=$(echo $RESPONSE | jq -r '.id')

# Essayer de recréer la même commande (avec le même ID si supporté)
# Résultat attendu : Erreur "Commande déjà existante" ou commande identique retournée
```

### 10.3 Métriques de Succès

Votre système est considéré comme fonctionnel si :

**Disponibilité :**

- 99% des requêtes réussissent (échecs attendus < 1%)
- Temps de réponse médian < 500ms
- Temps de réponse P99 < 3 secondes

**Résilience :**

- Circuit Breaker s'ouvre en < 10 secondes lors d'une panne
- Circuit Breaker se referme automatiquement après récupération
- Compensations réussies à 100% (pas de données corrompues)

**Observabilité :**

- 100% des requêtes tracées dans Jaeger
- Tous les spans ont des tags pertinents
- Logs structurés et recherchables

**Consistance :**

- 0 commande "fantôme" (créée mais pas dans la base)
- 0 paiement facturé sans commande correspondante
- Stock toujours cohérent avec les commandes

---

## Étape 11 Nettoyage et Arrêt

### 11.1 Arrêt Normal

```bash
# Arrêter tous les services (conteneurs restent)
docker compose stop

# Les volumes sont préservés
# Les données SQL Server, RabbitMQ, etc. sont sauvegardées
```

**Redémarrer plus tard :**

```bash
docker compose start
# Tout revient exactement comme avant
```

### 11.2 Arrêt avec Suppression des Conteneurs

```bash
# Arrêter et supprimer les conteneurs
docker compose down

# Les volumes sont toujours préservés
# Les données restent
```

**Redémarrer :**

```bash
docker compose up -d
# Les conteneurs sont recréés mais les données sont conservées
```

### 11.3 Reset Complet (Suppression des Volumes)

**ATTENTION : Cela supprime TOUTES les données (bases de données, queues, etc.)**

```bash
# Arrêter et supprimer conteneurs + volumes
docker compose down -v
```

**Résultat :**

- Toutes les commandes perdues
- Tous les produits perdus
- Toutes les configurations Keycloak perdues (sauf le realm-export.json)

**Redémarrer :**

```bash
docker compose up -d
# Système complètement vierge, comme au premier démarrage
```

### 11.4 Nettoyage des Images

Si vous voulez libérer de l'espace disque :

```bash
# Supprimer les images des services
docker compose down --rmi local
# Supprime seulement les images construites localement

# Ou supprimer TOUTES les images
docker compose down --rmi all
# Supprime aussi les images de base (mcr.microsoft.com, rabbitmq, etc.)
```

### 11.5 Nettoyage Complet Docker

**ATTENTION : Cela affecte TOUS les conteneurs/images Docker, pas seulement ShopFlow**

```bash
# Supprimer tous les conteneurs arrêtés
docker container prune -f

# Supprimer toutes les images non utilisées
docker image prune -a -f

# Supprimer tous les volumes non utilisés
docker volume prune -f

# Supprimer tous les réseaux non utilisés
docker network prune -f

# Tout en une commande (DANGEREUX)
docker system prune -a -f --volumes
```

---

## Validation de votre compréhension

---

### Quiz (20 questions)

---

#### Section A — Structure du projet et Docker Compose

##### **Question 1**

Quel est le rôle du dossier `SharedKernel` dans la structure du projet ShopFlow ?

- a) Contenir les définitions d'événements, objets valeur et extensions réutilisables par tous les microservices, en
  évitant la duplication de code (principe DRY)
- b) Servir de point d'entrée unique pour toutes les requêtes clientes à la manière d'un API Gateway
- c) Héberger la configuration Docker Compose et les fichiers d'environnement partagés
- d) Stocker les migrations de bases de données communes à tous les services

##### Réponse 1 {collapsible="true"}

> **Réponse : a**
>
> Le `SharedKernel` contient le code réutilisable partagé entre tous les microservices : les définitions d'événements (
> Events/), les objets valeur réutilisables (ValueObjects/) et les extensions/utilitaires (Extensions/). Il évite que
> chaque service redéfinisse ses propres versions des mêmes contrats. Le lab insiste sur ce principe : "Un dossier par
> microservice, chaque service est autonome et peut être déployé indépendamment" — mais le SharedKernel est l'exception
> justifiée par le principe DRY (Don't Repeat Yourself).

---

##### **Question 2**

Dans le `docker-compose.yml`, à quoi sert la directive `depends_on` avec `condition: service_healthy` sur le service
`order-service` ?

- a) Elle force Docker à attendre 60 secondes avant de démarrer `order-service`, indépendamment de l'état réel des
  dépendances
- b) Elle garantit que `order-service` ne démarre qu'après que ses dépendances (sqlserver, rabbitmq, keycloak) aient
  passé leur health check — évitant des erreurs de connexion au démarrage car SQL Server et Keycloak prennent du temps à
  initialiser
- c) Elle empêche `order-service` de démarrer si une des dépendances est en état `Degraded`
- d) Elle configure un ordre de priorité CPU entre les conteneurs pour que les dépendances reçoivent plus de ressources

##### Réponse 2 {collapsible="true"}

> **Réponse : b**
>
> `condition: service_healthy` va plus loin que le simple `depends_on` : sans cette condition, Docker démarrerait les
> services dans l'ordre déclaré, mais n'attendrait pas qu'ils soient prêts à accepter des connexions. SQL Server prend
> jusqu'à 60 secondes pour être pleinement opérationnel, et Keycloak encore plus (~90 secondes). Sans cette directive,
`order-service` essaierait de se connecter à une base de données qui n'a pas encore terminé son initialisation et
> crasherait. Le health check de SQL Server (requête `SELECT 1`) garantit que le moteur est prêt.

---

##### **Question 3**

Quelle est la différence entre `docker compose down`, `docker compose down -v` et `docker compose stop` ?

- a) `stop` supprime les conteneurs, `down` les arrête, `down -v` les arrête et supprime les images
- b) Les trois commandes sont équivalentes, seul l'alias diffère selon la version de Docker Compose
- c) `stop` arrête les conteneurs sans les supprimer (les données sont préservées, redémarrage rapide avec `start`) ;
  `down` arrête et supprime les conteneurs (les volumes et données persistent) ; `down -v` supprime également les
  volumes — perte définitive de toutes les données (bases SQL, queues RabbitMQ, configuration Keycloak)
- d) `stop` et `down` arrêtent uniquement les services métier ; `down -v` arrête aussi l'infrastructure (SQL Server,
  RabbitMQ, Keycloak)

##### Réponse 3 {collapsible="true"}

> **Réponse : c**
>
> La distinction est critique pour éviter des pertes de données accidentelles. Le lab avertit explicitement en
> MAJUSCULES : "ATTENTION : Cela supprime TOUTES les données". `stop` est l'arrêt le plus sûr pour une pause temporaire (
> travail du soir, redémarrage machine) : `docker compose start` restaure exactement l'état précédent. `down` est utile
> pour recréer les conteneurs avec une nouvelle configuration. `down -v` est le "reset factory" — nécessaire pour repartir
> d'un état vierge, mais destructif pour toute donnée existante.

---

##### **Question 4**

Pourquoi le fichier `.env` doit-il toujours figurer dans `.gitignore` et ne jamais être commité dans Git ?

- a) Parce que les variables d'environnement ralentissent le build Docker si elles sont incluses dans le contexte Git
- b) Pour éviter les conflits de merge quand plusieurs développeurs travaillent sur le même projet
- c) Par convention de nommage Docker Compose — les fichiers `.env` sont ignorés automatiquement par
  `docker compose build`
- d) Parce qu'il contient des secrets sensibles (mots de passe SQL, credentials RabbitMQ, mot de passe admin Keycloak) —
  les commiter exposerait ces secrets à quiconque ayant accès au dépôt, y compris via l'historique Git même après
  suppression ultérieure du fichier

##### Réponse 4 {collapsible="true"}

> **Réponse : d**
>
> Le lab qualifie ce point de "CRITIQUE". Un secret commité dans Git est compromis définitivement — même si supprimé
> dans un commit ultérieur, il reste visible dans l'historique (`git log`). La bonne pratique est de commiter un
`.env.example` avec des valeurs factices (placeholders) pour que les développeurs sachent quelles variables configurer,
> et de laisser chaque développeur créer son propre `.env` local. En production, on utilise des gestionnaires de secrets (
> Azure Key Vault, AWS Secrets Manager, HashiCorp Vault) plutôt que des fichiers `.env`.

---

#### Section B — Keycloak, JWT et authentification

##### **Question 5**

Dans le flux d'authentification Keycloak, à quel moment la validation du JWT se produit-elle et qui l'effectue ?

- a) La validation du JWT (vérification de signature, expiration, issuer, audience) est effectuée par le Gateway lors de
  chaque requête entrante — les microservices backend n'ont pas besoin de revalider le token, ils lisent directement les
  claims
- b) Chaque microservice valide lui-même le JWT en appelant Keycloak à chaque requête pour vérifier la validité du token
- c) La validation est effectuée par le navigateur client avant d'envoyer la requête
- d) SQL Server valide le JWT lors de chaque accès à la base de données pour s'assurer que l'utilisateur est bien
  autorisé

##### Réponse 5 {collapsible="true"}

> **Réponse : a**
>
> Le diagramme du lab illustre ce flux : le Gateway reçoit la requête, valide le JWT localement (vérification de la
> signature cryptographique avec les clés publiques Keycloak récupérées au démarrage via le endpoint
`/.well-known/openid-configuration`), puis forward la requête validée aux services backend. La validation est locale et
> ne nécessite pas d'appel réseau à Keycloak pour chaque requête — c'est l'un des avantages majeurs des JWT par rapport
> aux sessions serveur. Les microservices backend n'ont qu'à lire les claims du JWT (userId, roles, etc.) déjà validé.

---

##### **Question 6**

Pourquoi la configuration Docker utilise-t-elle `Authentication__Authority: http://keycloak:8080` (nom de service
Docker) plutôt que `http://localhost:8080` ?

- a) `localhost` est une adresse IPv6 non supportée par .NET 8 dans les conteneurs Docker
- b) Dans un réseau Docker Compose, `localhost` désigne le conteneur lui-même, pas la machine hôte — chaque conteneur a
  son propre espace réseau. Les services communiquent entre eux par leur nom de service (`keycloak`), que Docker résout
  automatiquement via son DNS interne
- c) `localhost` est réservé au traffic HTTPS uniquement dans Docker Compose
- d) L'utilisation du nom de service est obligatoire pour que Keycloak puisse émettre des tokens valides avec le bon
  issuer

##### Réponse 6 {collapsible="true"}

> **Réponse : b**
>
> C'est une subtilité fondamentale du réseau Docker. Dans un conteneur `order-service`, `localhost` pointe vers le
> processus .NET dans ce même conteneur — pas vers Keycloak qui est dans un autre conteneur. `http://keycloak:8080`
> fonctionne car Docker Compose crée un réseau privé (`shopflow-network`) avec un DNS interne qui résout les noms de
> services. Le lab le précise explicitement dans la section troubleshooting : "Important : Utiliser
`http://keycloak:8080` (nom du service Docker), PAS `http://localhost:8080`".

---

##### **Question 7**

Dans le `realm-export.json`, quelle est la différence entre le client `shopflow-api` (`publicClient: false`) et
`shopflow-frontend` (`publicClient: true`) ?

- a) `publicClient: true` signifie que le client est accessible depuis l'internet public, `false` qu'il est réservé au
  réseau privé
- b) Les deux configurations sont identiques ; `publicClient` est un alias déprécié de `bearerOnly`
- c) Un client confidentiel (`publicClient: false`) possède un `secret` partagé avec Keycloak qui ne peut pas être
  exposé — adapté aux backends et APIs. Un client public (`publicClient: true`) n'a pas de secret — conçu pour les
  applications frontend (SPA, mobile) où le secret ne peut pas être gardé confidentiel car le code est accessible côté
  client
- d) `publicClient: false` désactive les redirections OAuth2, `true` les active pour permettre le flux Authorization
  Code

##### Réponse 7 {collapsible="true"}

> **Réponse : c**
>
> La distinction est architecturale. Un frontend Angular/React exécuté dans le navigateur ne peut pas avoir de secret
> OAuth2 — le code JavaScript est visible par n'importe qui avec les outils de développement. `publicClient: true` active
> le flux PKCE (Proof Key for Code Exchange) sans secret. Le backend API Gateway peut en revanche garder le
`shopflow-secret-key` en sécurité dans ses variables d'environnement. Cette séparation suit les recommandations RFC 6749
> sur les clients OAuth2 publics vs confidentiels.

---

##### **Question 8**

Pourquoi le token JWT expire-t-il par défaut après 5 minutes (`accessTokenLifespan: 300`) dans la configuration
ShopFlow ?

- a) Parce que Keycloak impose une limite maximale de 5 minutes non configurable pour des raisons de licence
- b) Pour réduire la charge CPU de SQL Server qui doit valider le token à chaque requête
- c) Pour s'aligner sur les limites de timeout du Gateway YARP configuré à 5 minutes
- d) Pour limiter la fenêtre d'exploitation en cas de vol du token — si un attaquant intercepte un JWT, il ne peut
  l'utiliser que 5 minutes. Un `refresh_token` de 30 minutes permet au client légitime de renouveler silencieusement son
  accès sans redemander les credentials

##### Réponse 8 {collapsible="true"}

> **Réponse : d**
>
> Les tokens JWT sont auto-contenus et ne peuvent pas être révoqués avant expiration (contrairement aux sessions
> serveur). En cas de vol (XSS, man-in-the-middle), une expiration courte limite les dégâts. Le `refresh_token` (1800s =
> 30 minutes) permet de renouveler le token via un appel Keycloak dès que l'`access_token` expire — l'utilisateur ne doit
> pas se reconnecter. En production on peut descendre à 2-3 minutes. Pour des opérations à haute sensibilité (paiement),
> on peut même exiger une revalidation des credentials.

---

#### Section C — Flux end-to-end et Saga Pattern

##### **Question 9**

Lors de la création d'une commande avec succès, dans quel ordre les événements sont-ils publiés et consommés ?

- a) Order Service publie `OrderPlaced` → Product Service consomme et réserve le stock → publie `StockReserved` → Order
  Service (saga) publie `PaymentRequested` → Payment Service traite et publie `PaymentCompleted` → Order Service
  confirme et publie `OrderConfirmed` → Notification Service envoie l'email
- b) Product Service publie d'abord la disponibilité → Order Service crée la commande → Payment Service déduit le
  montant → Keycloak confirme la transaction
- c) Gateway intercepte tous les événements et les orchestre séquentiellement avant de répondre au client
- d) Tous les événements sont publiés simultanément par l'Order Service au moment de la création de commande, les
  services consomment dans n'importe quel ordre

##### Réponse 9 {collapsible="true"}

> **Réponse : a**
>
> Le lab détaille ce flux dans les logs attendus de la section 6.4 : l'Order Service crée la commande et publie
`OrderPlaced` ; le Product Service le consomme et réserve le stock ; la saga dans l'Order Service reçoit `StockReserved`
> et publie `PaymentRequested` ; le Payment Service publie `PaymentCompleted` ; la saga confirme la commande et publie
`OrderConfirmed` ; le Notification Service envoie l'email de confirmation. Cet ordre est déterministe et assuré par la
> Saga — c'est l'essence de l'orchestration vs la chorégraphie.

---

##### **Question 10**

Dans le scénario de paiement rejeté (montant > 10 000 EUR), que fait la saga pour maintenir la cohérence des données ?

- a) Elle laisse le stock réservé en attente jusqu'à la prochaine tentative de paiement dans 24 heures
- b) Elle publie un événement `OrderCancelled` qui déclenche la libération du stock réservé par le Product Service (
  transaction de compensation), et marque la commande comme "Cancelled" avec le motif du rejet
- c) Elle annule directement la transaction SQL Server via un rollback distribué XA
- d) Elle redirige la commande vers un opérateur humain qui gère manuellement la compensation

##### Réponse 10 {collapsible="true"}

> **Réponse : b**
>
> Le lab montre exactement ce mécanisme dans les logs attendus : "Saga: Initiating compensation - releasing stock", "
> Saga: Publishing OrderCancelled event". La saga reçoit `PaymentFailed`, execute la transaction de compensation (relâcher
> le stock), et finalise la commande avec statut "Cancelled" et le `cancellationReason`. Le lab vérifie que le stock est
> bien revenu à sa valeur avant la commande échouée. C'est le principe fondamental du Saga Pattern : en l'absence de
> transactions distribuées ACID, on compense chaque étape accomplie si une étape ultérieure échoue.

---

##### **Question 11**

Pourquoi le scénario "Stock Insuffisant" retourne-t-il une erreur HTTP 400 immédiate plutôt que de démarrer une saga ?

- a) Parce que RabbitMQ rejette les messages dont le montant est invalide avant même la publication
- b) Parce que la validation du stock est effectuée par Keycloak lors de la vérification du rôle `customer`
- c) Parce que l'Order Service valide les données de la commande avant de la créer — une commande demandant plus de
  stock que disponible est une erreur de saisie client (4xx) qui n'a aucune raison de démarrer une saga vouée à l'échec
  dès le premier événement
- d) Parce que le Circuit Breaker du Product Service coupe la communication avant que l'Order Service puisse publier l'
  événement

##### Réponse 11 {collapsible="true"}

> **Réponse : c**
>
> Le lab commente ce choix de conception : "Validation précoce : erreurs détectées tôt dans le flux — Pas de saga
> inutile : pas besoin de démarrer une saga vouée à l'échec". Cette stratégie "fail-fast" est une bonne pratique en
> microservices : détecter et rejeter les requêtes invalides le plus tôt possible dans la chaîne, avant d'engager des
> ressources (transactions DB, messages queue, appels inter-services). La réponse est HTTP 400 avec un message explicite
> sur le produit concerné et les quantités disponibles/demandées.

---

##### **Question 12**

Comment le système garantit-il qu'une commande annulée ne laisse pas de stock "bloqué" indéfiniment ?

- a) Un job planifié vérifie chaque nuit les commandes en état "Pending" depuis plus de 1 heure et libère le stock
  correspondant
- b) Le Circuit Breaker détecte les commandes bloquées et libère automatiquement les ressources après 30 secondes
- c) Keycloak invalide le token JWT de la commande en cours, ce qui déclencheune libération automatique du stock
- d) La saga orchestre une transaction de compensation dès réception de `PaymentFailed` : elle publie explicitement un
  événement de libération de stock, assurant que la séquence de compensation s'exécute de manière déterministe et
  traçable — visible dans Jaeger

##### Réponse 12 {collapsible="true"}

> **Réponse : d**
>
> La cohérence n'est pas gérée par un mécanisme automatique de nettoyage, mais par le design explicite de la saga.
> Chaque transition d'état est accompagnée d'un événement de compensation prévu dans la machine à états. Le lab confirme
> que le stock revient à sa valeur d'origine après annulation. La visibilité dans Jaeger est un élément important : chaque
> compensation est un span traçable, permettant de vérifier que toutes les compensations ont bien été exécutées et
> d'investiguer si ce n'est pas le cas.

---

#### Section D — Tracing distribué avec Jaeger

##### **Question 13**

Qu'est-ce qu'un Trace ID et pourquoi est-il propagé à travers tous les services ?

- a) C'est l'identifiant de session Keycloak, propagé pour que chaque service puisse vérifier l'autorisation de l'
  utilisateur sans rappeler Keycloak
- b) C'est le GUID de la commande SQL, propagé pour permettre à chaque service de retrouver la commande dans sa propre
  base de données
- c) C'est le hash SHA-256 du JWT, propagé pour garantir l'intégrité des données entre services
- d) C'est un identifiant unique attribué à chaque requête entrante au niveau du Gateway, propagé dans les headers HTTP
  à travers tous les services — il permet de corréler tous les spans d'une même requête dans Jaeger et de reconstituer
  la trace complète de bout en bout

##### Réponse 13 {collapsible="true"}

> **Réponse : d**
>
> Le Trace ID est le fil conducteur du tracing distribué. Sans lui, on aurait des logs épars dans cinq services
> différents sans pouvoir les relier. Avec lui, Jaeger peut reconstituer le chemin exact d'une requête : "gateway →
> order-service → product-service → payment-service → notification-service" avec les durées de chaque étape. Le lab
> illustre cela avec un arbre de spans hiérarchiques montrant que `order-service: call_product_service (60ms)` inclut
`product-service: reserve_stock (55ms)` qui inclut `product-service: update_database (45ms)`.

---

##### **Question 14**

Dans la vue Jaeger, pourquoi la trace anormale dure 2,5 secondes alors que les timeouts individuels sont de 3 secondes ?

- a) Parce que Jaeger compresse les spans redondants et affiche la durée sans les backoffs
- b) Parce que le Gateway a un timeout global de 2,5 secondes qui coupe la requête avant que les 3 tentatives de retry
  vers le Product Service (3s × 3 + délais backoff ≈ 12s) n'aient pu s'achever
- c) Parce que Docker Compose throttle les connexions réseau à 2,5 secondes par défaut
- d) Parce que le Circuit Breaker du Product Service coupe les appels après 2,5 secondes de fenêtre de sampling

##### Réponse 14 {collapsible="true"}

> **Réponse : b**
>
> Le lab explique cette situation dans la section 8.5 : le Gateway a un timeout global plus court que la durée théorique
> maximale des retries. Il y a plusieurs niveaux de timeout imbriqués : le timeout individuel par appel (3s), le timeout
> global du pipeline Polly (~12s pour 3 retries + backoffs), et le timeout du Gateway (2.5s). Le Gateway coupe en premier,
> ce qui explique la durée de 2.5s dans la trace. C'est une observation importante : la durée visible dans Jaeger peut
> être inférieure à la durée totale des tentatives côté service, car le client (Gateway) a coupé la connexion.

---

##### **Question 15**

À quoi servent les Tags dans un Span Jaeger (comme `http.status_code`, `order.id`, `product.id`) ?

- a) Ce sont des métadonnées obligatoires que Jaeger utilise pour calculer les durées des spans — sans eux, le timing
  serait incorrect
- b) Ils servent uniquement à l'affichage visuel dans l'interface Jaeger et n'ont aucune valeur fonctionnelle
- c) Ils permettent de filtrer les traces par critères dans Jaeger (ex: toutes les traces avec`http.status_code = 500`),
  de corréler avec d'autres systèmes (retrouver les logs correspondants via `order.id`), et d'analyser les performances
  par dimension (latence par `product.id`)
- d) Ils sont envoyés automatiquement à Keycloak pour tracer les accès aux ressources à des fins de conformité RGPD

##### Réponse 15 {collapsible="true"}

> **Réponse : c**
>
> Le lab liste explicitement ces trois usages pour les tags : "Filtrer les traces par critères", "Corréler avec d'autres
> systèmes", "Analyser par dimension". En pratique, un tag `order.id: ORD-2024-0001` permet de retrouver dans Jaeger
> toutes les traces liées à cette commande spécifique, même si elles viennent de plusieurs services différents. Un tag
`http.status_code: 500` permet d'isoler toutes les requêtes en erreur pour une investigation groupée. C'est la
> différence entre des logs structurés (exploitables) et des logs textuels (difficiles à requêter).

---

##### **Question 16**

Dans la trace détaillée d'une commande réussie, quel span est identifié comme la piste d'optimisation principale et
pourquoi ?

- a) `gateway: validate_jwt (5ms)` — la validation du token est le goulet d'étranglement car effectuée à chaque requête
- b) `order-service: publish_order_placed (5ms)` — la publication RabbitMQ devrait être asynchrone pour ne pas bloquer
- c) `order-service: saga_state_machine (120ms)` — la machine à états est trop complexe et devrait être simplifiée
- d) `order-service → product-service: reserve_stock (60ms)`, dont 45ms en base de données dans Product Service — le lab
  suggère d'ajouter un cache devant le Product Service pour réduire les appels à la base de données qui dominent la
  latence

##### Réponse 16 {collapsible="true"}

> **Réponse : d**
>
> Le lab commente directement dans l'analyse de la trace : "Appel HTTP synchrone au Product Service — Le plus long :55ms
> dans le Product Service dont 45ms en base de données — **Optimisation possible** : Mettre un cache devant le Product
> Service". C'est une démonstration concrète de la valeur du tracing distribué : sans Jaeger, on saurait que la commande
> prend 250ms mais sans savoir où se passe le temps. Avec Jaeger, on identifie précisément que 45ms sur 250ms total (18%
> du temps total) sont dûs à une requête de base de données dans Product Service — information actionnnable pour une
> optimisation ciblée.

---

#### Section E — Troubleshooting et opérations

##### **Question 17**

Un service démarre mais retourne immédiatement `Exit (1)`. Quelle est la première commande à exécuter pour diagnostiquer
le problème ?

- a) `docker compose logs <service-name>` pour consulter les logs du service et identifier l'erreur (connexion DB,
  RabbitMQ, port déjà utilisé, erreur de compilation, etc.)
- b) `docker compose restart <service-name>` — la plupart des erreurs de démarrage se résolvent avec un simple
  redémarrage
- c) `docker compose down -v && docker compose up -d` — un reset complet résout la majorité des problèmes de démarrage
- d) `docker inspect <container-name>` pour examiner la configuration réseau du conteneur

##### Réponse 17 {collapsible="true"}

> **Réponse : a**
>
> Le lab détaille exactement cette procédure dans la section troubleshooting. `docker compose logs <service>` (ou
`--tail=50` pour les dernières lignes) affiche l'erreur exacte. Les causes les plus fréquentes identifiées dans le lab
> sont des erreurs de connexion à SQL Server ("Cannot open database"), des erreurs RabbitMQ (
`BrokerUnreachableException`), des erreurs de build Docker (".csproj not found") ou des conflits de ports ("port is
> already allocated"). Chacune de ces erreurs a un message spécifique reconnaissable dans les logs — un redémarrage
> aveugle ne fait que masquer le problème sans le résoudre.

---

##### **Question 18**

Quand un token JWT est rejeté avec HTTP 401, quelles sont les deux causes les plus probables et comment les distinguer ?

- a) Un token 401 indique toujours un problème dans la base SQL Server de Keycloak — il faut recharger les tables
  d'utilisateurs
- b) La première cause est l'expiration du token (résolution : obtenir un nouveau token via le endpoint Keycloak) ; la
  seconde est une mauvaise `Authentication__Authority` dans Docker Compose (utilisation de `localhost` au lieu du nom de
  service `keycloak`) — on distingue les deux en vérifiant les logs du service concerné
- c) Un 401 indique que le rôle de l'utilisateur dans Keycloak est insuffisant — il faut ajouter le rôle `admin` à
  l'utilisateur
- d) Le 401 est systématiquement causé par un realm non importé — il faut relancer
  `docker compose down keycloak && docker compose up -d keycloak`

##### Réponse 18 {collapsible="true"}

> **Réponse : b**
>
> Le lab liste 4 causes possibles dans la section 9.2, dont les deux principales : expiration (token valide 5 minutes
> par défaut — obtenir un nouveau token avec la commande `curl` documentée) et mauvaise Authority (le service utilise
`localhost:8080` qui ne résout pas depuis l'intérieur du conteneur — corriger en `keycloak:8080` dans
> docker-compose.yml). Les logs du service affichent soit `Token expired` soit des erreurs de résolution DNS/connexion
> Keycloak, ce qui permet de distinguer les deux cas sans ambiguïté.

---

##### **Question 19**

Dans RabbitMQ, que signifie un "Messages Ready" > 0 persistant sur une queue et comment diagnostiquer le problème ?

- a) C'est un comportement normal — RabbitMQ conserve les messages pendant 24h avant de les supprimer automatiquement
- b) Cela signifie que la queue est en mode lecture seule car elle a atteint sa limite de taille configurée
- c) Des messages sont en attente de consommation mais aucun consommateur ne les traite — diagnostic : vérifier que le
  service consommateur est `Up` avec `docker compose ps`, consulter ses logs pour s'assurer que la ligne "Registered
  consumer for queue: ..." apparaît, et vérifier les connexions actives dans l'onglet "Connections" de l'interface
  RabbitMQ
- d) Les messages sont en cours de traitement par plusieurs consommateurs en parallèle — le chiffre correspond au nombre
  de consommateurs actifs

##### Réponse 19 {collapsible="true"}

> **Réponse : c**
>
> Le lab documente exactement ce scénario dans la section 9.3 avec les étapes de diagnostic. Un "Messages Ready"
> persistant après une commande signifie que l'événement est publié mais pas consommé. Les causes documentées incluent :le
> service consommateur crashé (`Exit (1)`), le consommateur démarré mais non enregistré sur la queue (bug de configuration
> MassTransit), ou les credentials RabbitMQ incorrects qui empêchent la connexion. La présence d'une connexion dans l'
> onglet "Connections" pour chaque service consommateur est le signe que la connexion AMQP est établie.

---

##### **Question 20**

Dans le test de "Panne et Récupération" (Test 3), pourquoi doit-on attendre 30 secondes après le redémarrage du Product
Service avant de voir les requêtes réussir ?

- a) Parce que Docker Compose impose un délai de 30 secondes entre les redémarrages de service pour éviter les restart
  loops
- b) Parce que l'image Docker du Product Service doit être reconstruite après chaque redémarrage, ce qui prend environ
  30 secondes
- c) Parce que SQL Server nécessite 30 secondes pour réindexer les tables du Product Service après un redémarrage
  inattendu
- d) Parce que le Circuit Breaker est en état OPEN avec un `BreakDuration` de 30 secondes — pendant ce délai, toutes les
  requêtes vers Product Service sont rejetées immédiatement sans essai HTTP. Après 30 secondes, le circuit passe en
  HALF-OPEN, laisse passer une requête de test, et si elle réussit, se referme pour laisser passer le trafic normal

##### Réponse 20 {collapsible="true"}

> **Réponse : d**
>
> C'est l'intégration directe du Lab 4 (Polly) dans le contexte end-to-end. Le lab précise : "Attendre 30 secondes (
> durée du circuit breaker)" et montre les logs attendus : `Circuit breaker HALF-OPEN - testing Product Service` →
`Circuit breaker CLOSED - Product Service is healthy again`. Le redémarrage du service ne suffit pas à lui seul — l'état
> du Circuit Breaker dans le processus Order Service ne sait pas que Product Service est revenu. Il faut attendre
> l'expiration du `BreakDuration` pour que le circuit teste automatiquement le rétablissement. C'est le cycle complet
> OPEN → HALF-OPEN → CLOSED documenté dans le Lab 4.

---

### Exercices de modification (5 exercices)

> **Consigne :** Pour chaque exercice, l'étudiant indique les fichiers modifiés, justifie ses choix et commente les
> paramètres clés.

---

#### Exercice 1 — Ajouter un service `ReviewService` à l'architecture Docker Compose

**Énoncé**
L'équipe souhaite ajouter un nouveau microservice `ReviewService` qui permet aux clients de laisser des avis sur les
produits. Ce service doit : avoir sa propre base de données `ShopFlow_Reviews` dans SQL Server, s'authentifier via
Keycloak, se connecter à RabbitMQ pour consommer l'événement `OrderConfirmed` (afin de déclencher une invitation à
laisser un avis), et exposer son port sur `5005`. Ajouter ce service dans `docker-compose.yml` en respectant le pattern
des services existants.

---

##### Correction 1 {collapsible="true"}

> **Fichier à modifier : `docker-compose.yml`**

```yaml
# Ajouter dans la section 'services:' après notification-service

# ----------------------------------------------------------
# REVIEW SERVICE
# ----------------------------------------------------------
# Service de gestion des avis clients
review-service:
  build:
    context: ./src/ReviewService
    dockerfile: Dockerfile

  container_name: shopflow-review-service

  environment:
    ASPNETCORE_ENVIRONMENT: ${ASPNETCORE_ENVIRONMENT}
    ASPNETCORE_URLS: ${ASPNETCORE_URLS}

    # Base de données dédiée au ReviewService (isolation des données)
    # Chaque service a sa propre DB — principe de base des microservices
    ConnectionStrings__DefaultConnection: >-
      Server=sqlserver;
      Database=ShopFlow_Reviews;
      User Id=sa;
      Password=${SQL_SA_PASSWORD};
      TrustServerCertificate=True;

    # RabbitMQ pour consommer OrderConfirmed
    ConnectionStrings__RabbitMQ: amqp://${RABBITMQ_USER}:${RABBITMQ_PASS}@rabbitmq:5672

    # Validation JWT via Keycloak
    # Utiliser le nom de service Docker, pas localhost
    Authentication__Authority: http://keycloak:8080/realms/shopflow
    Authentication__Audience: shopflow-api
    Authentication__RequireHttpsMetadata: false

    # Tracing distribué : le service doit s'identifier dans Jaeger
    Jaeger__AgentHost: jaeger
    Jaeger__AgentPort: 6831
    Jaeger__ServiceName: review-service

    Logging__LogLevel__Default: ${LOG_LEVEL}

  ports:
    # HOST_PORT:CONTAINER_PORT
    # Exposé pour debug/monitoring (en production, seul le Gateway serait exposé)
    - "${REVIEW_SERVICE_PORT:-5005}:80"

  networks:
    - shopflow-network

  # Démarrer seulement quand les dépendances sont opérationnelles
  depends_on:
    sqlserver:
      condition: service_healthy   # SQL Server doit répondre à SELECT 1
    rabbitmq:
      condition: service_healthy   # RabbitMQ doit répondre à rabbitmq-diagnostics ping
    keycloak:
      condition: service_healthy   # Keycloak doit répondre à /health/ready

  healthcheck:
    test: [ "CMD", "curl", "-f", "http://localhost:80/health" ]
    interval: 30s
    timeout: 10s
    retries: 5
    start_period: 60s  # Temps pour que .NET démarre et que EF Core migre la DB
```

> **Ajouter dans `.env`**

```bash
# Port du Review Service
REVIEW_SERVICE_PORT=5005
```

> **Ajouter dans le `docker-compose.yml` — configuration Gateway YARP** (pour exposer l'API via Gateway)

```yaml
# Dans la section environment du service gateway :
ReverseProxy__Clusters__reviewCluster__Destinations__destination1__Address: http://review-service:80
```

> **Justifications architecturales :**
>
> La base `ShopFlow_Reviews` est séparée des autres bases — si le schéma évolue (migration), seul le `ReviewService` est
> impacté. `depends_on: service_healthy` est indispensable pour éviter que le service démarre et crashe avant que SQL
> Server soit prêt à accepter des connexions. Le `start_period: 60s` dans le health check laisse le temps à Entity
> Framework Core d'exécuter les migrations de base de données au premier démarrage.

---

#### Exercice 2 — Ajouter un utilisateur `manager` dans le realm Keycloak avec des permissions étendues

**Énoncé**
L'utilisateur `manager` doit exister dans Keycloak avec le mot de passe `manager123`, les rôles `customer` ET `manager`,
et un attribut `department: "operations"`. Il doit pouvoir accéder à tous les endpoints d'administration (
`/api/admin/*`). Modifier le `realm-export.json` pour ajouter cet utilisateur, et expliquer comment le Gateway
validerait le rôle `manager` sur les routes admin.

---

##### Correction 2 {collapsible="true"}

> **Fichier à modifier : `keycloak/realm-export.json`**

```json
// Dans le tableau "users", ajouter après l'utilisateur "admin" :
{
  "username": "manager",
  "enabled": true,
  "emailVerified": true,
  "email": "manager@shopflow.com",
  "firstName": "Operations",
  "lastName": "Manager",
  "credentials": [
    {
      "type": "password",
      "value": "manager123",
      "temporary": false
      // temporary: false = l'utilisateur n'est pas obligé de changer
      // son mot de passe à la première connexion
    }
  ],
  "realmRoles": [
    "customer",
    // Peut passer des commandes comme tout client
    "manager"
    // Accès aux fonctionnalités d'administration
    // Les deux rôles sont cumulatifs
  ],
  "attributes": {
    "department": [
      "operations"
    ],
    // Les attributs personnalisés sont inclus dans le JWT
    // sous le claim "department"
    "managerId": [
      "MGR-001"
    ]
  }
}
```

> **Configuration de la validation de rôle dans le Gateway (`src/Gateway/Program.cs`)** :

```c#
// Configuration des politiques d'autorisation
builder.Services.AddAuthorization(options =>
{
    // Politique pour les routes admin : exige le rôle "manager" ou "admin"
    options.AddPolicy("ManagerOrAdmin", policy =>
        policy.RequireRole("manager", "admin"));
        // Keycloak encode les rôles dans le claim "realm_access.roles"
        // ou dans le claim "roles" selon la configuration du client

    // Politique standard pour les clients
    options.AddPolicy("CustomerPolicy", policy =>
        policy.RequireRole("customer", "manager", "admin"));
});
```

> **Dans la configuration YARP du Gateway** (`appsettings.json`), ajouter une route protégée :

```json
{
  "Routes": {
    "admin-route": {
      "ClusterId": "orderCluster",
      "Match": {
        "Path": "/api/admin/{**catch-all}"
      },
      "AuthorizationPolicy": "ManagerOrAdmin"
      // YARP applique la politique avant de forwarder la requête
      // Si le JWT ne contient pas le rôle requis → HTTP 403 Forbidden
    }
  }
}
```

> **Comment Keycloak encode les rôles dans le JWT ?**
>
> Par défaut, Keycloak place les rôles realm dans le claim `realm_access.roles`. Le Gateway doit mapper ce claim vers le
> claim standard `roles` que ASP.NET Core comprend nativement. Ce mapping est configuré dans `AddJwtBearer` :

```c#
options.TokenValidationParameters.RoleClaimType = "realm_access.roles";
// ou via un ClaimsTransformation si la structure est imbriquée
```

---

#### Exercice 3 — Implémenter le tracing distribué sur le `ReviewService`

**Énoncé**
Le nouveau `ReviewService` doit envoyer ses traces à Jaeger pour être visible dans l'interface de tracing. Implémenter
la configuration OpenTelemetry dans `src/ReviewService/Program.cs` avec les éléments suivants : un span
`review-service.create_review` avec des tags `order.id` et `product.id`, un span `review-service.save_to_database` avec
les tags `db.system: mssql` et `db.name: ShopFlow_Reviews`, et la propagation automatique du Trace ID depuis les headers
HTTP entrants.

---

##### Correction 3 {collapsible="true"}

> **Fichier à modifier : `src/ReviewService/ReviewService.csproj`** (ajouter les packages)

```xml

<ItemGroup>
    <!-- OpenTelemetry SDK de base -->
    <PackageReference Include="OpenTelemetry.Extensions.Hosting" Version="1.7.0"/>

    <!-- Instrumentation ASP.NET Core : spans automatiques pour chaque requête HTTP -->
    <PackageReference Include="OpenTelemetry.Instrumentation.AspNetCore" Version="1.7.0"/>

    <!-- Instrumentation HTTP Client : spans pour les appels sortants -->
    <PackageReference Include="OpenTelemetry.Instrumentation.Http" Version="1.7.0"/>

    <!-- Export vers Jaeger via OTLP (OpenTelemetry Protocol) -->
    <PackageReference Include="OpenTelemetry.Exporter.OpenTelemetryProtocol" Version="1.7.0"/>
</ItemGroup>
```

> **Fichier à modifier : `src/ReviewService/Program.cs`**

```c#
using OpenTelemetry.Resources;
using OpenTelemetry.Trace;
using System.Diagnostics;

// ============================================================
// CONFIGURATION OPENTELEMETRY / JAEGER
// ============================================================

var jaegerHost = builder.Configuration["Jaeger:AgentHost"] ?? "jaeger";
var jaegerPort = int.Parse(builder.Configuration["Jaeger:AgentPort"] ?? "4317");
var serviceName = builder.Configuration["Jaeger:ServiceName"] ?? "review-service";

builder.Services.AddOpenTelemetry()
    .WithTracing(tracingBuilder =>
    {
        tracingBuilder
            // Identifier ce service dans Jaeger
            .SetResourceBuilder(ResourceBuilder.CreateDefault()
                .AddService(serviceName))
            
            // Instrumenter automatiquement les requêtes HTTP entrantes
            // → span créé pour chaque appel à l'API du ReviewService
            .AddAspNetCoreInstrumentation(opts =>
            {
                opts.RecordException = true; // Enregistrer les exceptions dans les spans
            })
            
            // Instrumenter automatiquement les appels HTTP sortants
            // → propager le Trace ID dans les headers des appels inter-services
            .AddHttpClientInstrumentation()
            
            // Enregistrer les sources de spans personnalisés
            // (définis dans les contrôleurs)
            .AddSource("ReviewService.ActivitySource")
            
            // Exporter vers Jaeger via OTLP gRPC (port 4317)
            .AddOtlpExporter(opts =>
            {
                opts.Endpoint = new Uri($"http://{jaegerHost}:{jaegerPort}");
            });
    });

// ============================================================
// SOURCE D'ACTIVITÉ (ActivitySource = équivalent .NET d'un Tracer)
// ============================================================
// Enregistrer comme singleton pour être injecté dans les contrôleurs
builder.Services.AddSingleton(
    new ActivitySource("ReviewService.ActivitySource"));
```

> **Utilisation dans `src/ReviewService/Controllers/ReviewsController.cs`**

```c#
[ApiController]
[Route("api/reviews")]
public class ReviewsController : ControllerBase
{
    private readonly ActivitySource _activitySource;
    private readonly ReviewDbContext _dbContext;

    public ReviewsController(
        ActivitySource activitySource,
        ReviewDbContext dbContext)
    {
        _activitySource = activitySource;
        _dbContext = dbContext;
    }

    [HttpPost]
    public async Task<IActionResult> CreateReview(
        [FromBody] CreateReviewRequest request)
    {
        // Créer un span parent pour l'opération globale
        // Activity.Current contient le span du contexte HTTP entrant
        // (propagé par AddAspNetCoreInstrumentation)
        using var activity = _activitySource.StartActivity(
            "review-service.create_review");
        
        // Ajouter les tags métier pour la recherche dans Jaeger
        activity?.SetTag("order.id", request.OrderId);
        activity?.SetTag("product.id", request.ProductId);
        activity?.SetTag("customer.id", request.CustomerId);
        activity?.SetTag("review.rating", request.Rating);

        // Span enfant pour l'opération de base de données
        using var dbActivity = _activitySource.StartActivity(
            "review-service.save_to_database");
        
        // Tags de base de données (convention OpenTelemetry Semantic Conventions)
        dbActivity?.SetTag("db.system", "mssql");
        dbActivity?.SetTag("db.name", "ShopFlow_Reviews");
        dbActivity?.SetTag("db.operation", "INSERT");
        dbActivity?.SetTag("db.table", "Reviews");

        try
        {
            var review = new Review
            {
                OrderId = request.OrderId,
                ProductId = request.ProductId,
                CustomerId = request.CustomerId,
                Rating = request.Rating,
                Comment = request.Comment,
                CreatedAt = DateTime.UtcNow
            };

            _dbContext.Reviews.Add(review);
            await _dbContext.SaveChangesAsync();

            // Log dans le span pour la traçabilité fine
            dbActivity?.AddEvent(new ActivityEvent("Review saved to database",
                tags: new ActivityTagsCollection
                {
                    ["review.id"] = review.Id.ToString()
                }));

            return CreatedAtAction(
                nameof(GetReview),
                new { id = review.Id },
                review);
        }
        catch (Exception ex)
        {
            // Marquer le span comme erreur pour le rendre visible dans Jaeger
            activity?.SetStatus(ActivityStatusCode.Error, ex.Message);
            activity?.RecordException(ex);
            throw;
        }
    }
}
```

> **Résultat dans Jaeger :** après un `POST /api/reviews`, l'interface affichera :
> ```
> review-service: POST /api/reviews            [■■■] 45ms
>   └─ review-service.create_review            [■■ ] 40ms
>      └─ review-service.save_to_database      [■ ] 30ms
> ```
> Tags filtrables : `order.id`, `product.id`, `db.system: mssql`.

---

#### Exercice 4 — Créer un Dockerfile multi-stage optimisé pour le `ReviewService`

**Énoncé**
Créer le `Dockerfile` pour le `ReviewService` en utilisant le pattern multi-stage build documenté dans le lab. Le
service dépend du projet `SharedKernel`. L'image finale doit être basée sur l'image runtime (pas SDK), utiliser un
utilisateur non-root pour la sécurité, et intégrer un HEALTHCHECK Docker natif. Justifier chaque instruction.

---

##### Correction 4 {collapsible="true"}

> **Fichier à créer : `src/ReviewService/Dockerfile`**

```docker
# ============================================================
# STAGE 1 : BASE
# ============================================================
# Image runtime ASP.NET Core — ne contient PAS le compilateur .NET
# Plus légère que l'image SDK (~200MB vs ~700MB)
# Utilisée comme base de l'image finale
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base

# Dossier de travail dans le conteneur
WORKDIR /app

# Exposer le port 80 (documentation, ne crée pas de règle réseau)
# Docker Compose gère le mapping de ports HOST:80
EXPOSE 80

# ============================================================
# STAGE 2 : BUILD
# ============================================================
# Image SDK — contient compilateur, dotnet CLI, etc.
# Ce stage est TEMPORAIRE : il ne sera pas dans l'image finale
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build

WORKDIR /src

# ============================================================
# OPTIMISATION CACHE DOCKER
# ============================================================
# Copier UNIQUEMENT les fichiers .csproj AVANT le code source
# Si le code change mais pas les dépendances, Docker réutilise
# le cache de la couche 'dotnet restore' → build plus rapide

# Copier les projets en respectant la structure de dossiers
COPY ["ReviewService/ReviewService.csproj", "ReviewService/"]
COPY ["SharedKernel/SharedKernel.csproj", "SharedKernel/"]
# SharedKernel est une dépendance de projet (ProjectReference)
# dotnet restore doit pouvoir le résoudre

# Restaurer les packages NuGet
# Cette couche est mise en cache si les .csproj n'ont pas changé
RUN dotnet restore "ReviewService/ReviewService.csproj"

# Copier tout le code source (après le restore pour optimiser le cache)
COPY . .

# ============================================================
# COMPILATION
# ============================================================
WORKDIR "/src/ReviewService"

# Compiler en mode Release (optimisations activées, symboles de debug exclus)
RUN dotnet build "ReviewService.csproj" \
    -c Release \
    -o /app/build \
    --no-restore  # Éviter une 2ème restauration (déjà faite ci-dessus)

# ============================================================
# STAGE 3 : PUBLISH
# ============================================================
FROM build AS publish

# Publier : compile + copie uniquement les fichiers nécessaires à l'exécution
# --self-contained false = utilise le runtime .NET de l'image de base
# /p:UseAppHost=false = pas de wrapper natif (inutile dans Docker)
RUN dotnet publish "ReviewService.csproj" \
    -c Release \
    -o /app/publish \
    --no-restore \
    --no-build \
    /p:UseAppHost=false

# ============================================================
# STAGE 4 : IMAGE FINALE
# ============================================================
FROM base AS final
# Cette image = base runtime (léger) + artefacts publiés
# Le SDK et les fichiers de build NE SONT PAS dans cette image

WORKDIR /app

# ============================================================
# SÉCURITÉ : Utilisateur non-root
# ============================================================
# Par défaut, les conteneurs tournent en root (UID 0)
# — risque de sécurité si le processus est compromis
# L'utilisateur 'app' existe dans les images Microsoft dotnet
RUN chown -R app:app /app
USER app

# Copier les artefacts publiés depuis le stage publish
COPY --from=publish --chown=app:app /app/publish .

# ============================================================
# HEALTH CHECK DOCKER NATIF
# ============================================================
# Docker surveille ce check pour déterminer l'état du conteneur
# Complémentaire au healthcheck de docker-compose.yml
HEALTHCHECK \
    --interval=30s \       
    --timeout=10s \        
    --start-period=60s \   
    --retries=3 \          
    CMD curl -f http://localhost:80/health || exit 1
# exit 1 = unhealthy, exit 0 = healthy

# Commande de démarrage du service
ENTRYPOINT ["dotnet", "ReviewService.dll"]
```

> **Pourquoi multi-stage ?** L'image finale ne contient que le runtime .NET et le code compilé — pas le SDK (700MB), pas
> les sources, pas les fichiers temporaires de build. Résultat : une image de ~250MB au lieu de ~900MB. Plus petite = pull
> plus rapide, surface d'attaque réduite, moins de vulnérabilités potentielles.

---

#### Exercice 5 — Construire un script de test end-to-end automatisé

**Énoncé**
Écrire un script bash `test-e2e.sh` qui automatise le scénario de test complet suivant : obtenir un token JWT, créer un
produit, créer une commande avec succès, vérifier que le statut de la commande est `"Completed"` et que le stock a bien
été décrémenté, puis créer une commande dépassant 10 000 EUR et vérifier que le statut final est `"Cancelled"`. Le
script doit afficher des messages clairs sur chaque vérification et retourner un code d'erreur si une assertion échoue.

---

##### Correction 5 {collapsible="true"}

> **Fichier à créer : `test-e2e.sh`**

```bash
#!/bin/bash
# test-e2e.sh — Script de test end-to-end ShopFlow
# Usage : chmod +x test-e2e.sh && ./test-e2e.sh

set -e  # Arrêter le script à la première erreur non gérée

# ============================================================
# CONFIGURATION
# ============================================================
GATEWAY_URL="http://localhost:3000"
KEYCLOAK_URL="http://localhost:8080"
REALM="shopflow"
CLIENT_ID="shopflow-api"
USERNAME="testuser"
PASSWORD="password123"
MAX_WAIT_SECONDS=15   # Durée max d'attente pour que la saga se termine

# Couleurs pour la lisibilité
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m' # No Color

# Compteurs de tests
TESTS_PASSED=0
TESTS_FAILED=0

# ============================================================
# FONCTIONS UTILITAIRES
# ============================================================

assert_equals() {
    local description="$1"
    local expected="$2"
    local actual="$3"
    
    if [ "$actual" = "$expected" ]; then
        echo -e "${GREEN}✓ PASS${NC} : $description (valeur : $actual)"
        ((TESTS_PASSED++))
    else
        echo -e "${RED}✗ FAIL${NC} : $description"
        echo -e "  Attendu  : ${GREEN}$expected${NC}"
        echo -e "  Obtenu   : ${RED}$actual${NC}"
        ((TESTS_FAILED++))
    fi
}

# Attendre qu'une condition soit vraie (max $MAX_WAIT_SECONDS secondes)
wait_for_condition() {
    local description="$1"
    local command="$2"
    local expected="$3"
    
    echo -e "${YELLOW}⏳ Attente${NC} : $description (max ${MAX_WAIT_SECONDS}s)..."
    
    local elapsed=0
    while [ $elapsed -lt $MAX_WAIT_SECONDS ]; do
        local result
        result=$(eval "$command" 2>/dev/null || echo "")
        if [ "$result" = "$expected" ]; then
            echo -e "${GREEN}✓ Condition atteinte${NC} après ${elapsed}s"
            return 0
        fi
        sleep 2
        ((elapsed+=2))
    done
    
    echo -e "${RED}✗ Timeout${NC} : $description après ${MAX_WAIT_SECONDS}s (dernier résultat : $result)"
    ((TESTS_FAILED++))
    return 1
}

echo ""
echo "============================================================"
echo "  Tests End-to-End ShopFlow"
echo "  $(date)"
echo "============================================================"
echo ""

# ============================================================
# ÉTAPE 1 : OBTENIR UN TOKEN JWT
# ============================================================
echo "--- Étape 1 : Authentification Keycloak ---"

TOKEN=$(curl -s -X POST \
    "$KEYCLOAK_URL/realms/$REALM/protocol/openid-connect/token" \
    -H 'Content-Type: application/x-www-form-urlencoded' \
    -d "client_id=$CLIENT_ID" \
    -d "username=$USERNAME" \
    -d "password=$PASSWORD" \
    -d 'grant_type=password' | jq -r '.access_token')

if [ -z "$TOKEN" ] || [ "$TOKEN" = "null" ]; then
    echo -e "${RED}✗ FATAL${NC} : Impossible d'obtenir un token JWT. Vérifier que Keycloak est démarré."
    exit 1
fi

echo -e "${GREEN}✓ Token JWT obtenu${NC} (longueur : ${#TOKEN} caractères)"

# ============================================================
# ÉTAPE 2 : CRÉER UN PRODUIT
# ============================================================
echo ""
echo "--- Étape 2 : Création d'un produit ---"

PRODUCT_RESPONSE=$(curl -s -X POST "$GATEWAY_URL/api/products" \
    -H "Authorization: Bearer $TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{
        "name": "Produit Test E2E",
        "description": "Créé par le script de test",
        "price": 100.00,
        "stock": 20,
        "category": "Test",
        "sku": "TEST-E2E-001"
    }')

PRODUCT_ID=$(echo "$PRODUCT_RESPONSE" | jq -r '.id')
PRODUCT_STOCK=$(echo "$PRODUCT_RESPONSE" | jq -r '.stock')

if [ "$PRODUCT_ID" = "null" ] || [ -z "$PRODUCT_ID" ]; then
    echo -e "${RED}✗ FATAL${NC} : Impossible de créer un produit."
    echo "Réponse : $PRODUCT_RESPONSE"
    exit 1
fi

assert_equals "Stock initial du produit" "20" "$PRODUCT_STOCK"
echo -e "  Product ID : $PRODUCT_ID"

# ============================================================
# ÉTAPE 3 : CRÉER UNE COMMANDE (scénario succès)
# ============================================================
echo ""
echo "--- Étape 3 : Commande réussie ---"

ORDER_RESPONSE=$(curl -s -X POST "$GATEWAY_URL/api/orders" \
    -H "Authorization: Bearer $TOKEN" \
    -H 'Content-Type: application/json' \
    -d "{
        \"customerId\": \"CUST-E2E-001\",
        \"items\": [
            {
                \"productId\": \"$PRODUCT_ID\",
                \"productName\": \"Produit Test E2E\",
                \"quantity\": 3,
                \"unitPrice\": 100.00
            }
        ],
        \"shippingAddress\": {
            \"street\": \"1 Rue de Test\",
            \"city\": \"Paris\",
            \"postalCode\": \"75001\",
            \"country\": \"France\"
        }
    }")

ORDER_ID=$(echo "$ORDER_RESPONSE" | jq -r '.id')

if [ "$ORDER_ID" = "null" ] || [ -z "$ORDER_ID" ]; then
    echo -e "${RED}✗ FATAL${NC} : Impossible de créer une commande."
    echo "Réponse : $ORDER_RESPONSE"
    exit 1
fi

echo -e "  Order ID : $ORDER_ID"

# Attendre que la saga se termine (statut passe de Pending à Completed)
wait_for_condition \
    "Commande ORD passe à 'Completed'" \
    "curl -s -H 'Authorization: Bearer $TOKEN' '$GATEWAY_URL/api/orders/$ORDER_ID' | jq -r '.status'" \
    "Completed"

# Vérifier le stock décrémenté
UPDATED_STOCK=$(curl -s -H "Authorization: Bearer $TOKEN" \
    "$GATEWAY_URL/api/products/$PRODUCT_ID" | jq -r '.stock')

assert_equals "Stock après commande (20 - 3 = 17)" "17" "$UPDATED_STOCK"

# ============================================================
# ÉTAPE 4 : COMMANDE REJETÉE (montant > 10 000 EUR)
# ============================================================
echo ""
echo "--- Étape 4 : Commande rejetée (paiement > 10 000 EUR) ---"

# 101 unités × 100 EUR = 10 100 EUR > limite de 10 000 EUR
FAILED_ORDER_RESPONSE=$(curl -s -X POST "$GATEWAY_URL/api/orders" \
    -H "Authorization: Bearer $TOKEN" \
    -H 'Content-Type: application/json' \
    -d "{
        \"customerId\": \"CUST-E2E-001\",
        \"items\": [
            {
                \"productId\": \"$PRODUCT_ID\",
                \"productName\": \"Produit Test E2E\",
                \"quantity\": 101,
                \"unitPrice\": 100.00
            }
        ],
        \"shippingAddress\": {
            \"street\": \"1 Rue de Test\",
            \"city\": \"Paris\",
            \"postalCode\": \"75001\",
            \"country\": \"France\"
        }
    }")

FAILED_ORDER_ID=$(echo "$FAILED_ORDER_RESPONSE" | jq -r '.id')

if [ "$FAILED_ORDER_ID" = "null" ] || [ -z "$FAILED_ORDER_ID" ]; then
    echo -e "${RED}✗ FATAL${NC} : La commande à rejeter n'a pas été créée."
    exit 1
fi

echo -e "  Order ID (à annuler) : $FAILED_ORDER_ID"

# Attendre que la saga se termine avec statut Cancelled
wait_for_condition \
    "Commande > 10000 EUR passe à 'Cancelled'" \
    "curl -s -H 'Authorization: Bearer $TOKEN' '$GATEWAY_URL/api/orders/$FAILED_ORDER_ID' | jq -r '.status'" \
    "Cancelled"

# Vérifier que le stock n'a PAS changé (compensation exécutée)
STOCK_AFTER_CANCEL=$(curl -s -H "Authorization: Bearer $TOKEN" \
    "$GATEWAY_URL/api/products/$PRODUCT_ID" | jq -r '.stock')

assert_equals "Stock inchangé après commande annulée (compensation OK)" "17" "$STOCK_AFTER_CANCEL"

# ============================================================
# RAPPORT FINAL
# ============================================================
echo ""
echo "============================================================"
echo "  Rapport de tests"
echo "============================================================"
echo -e "  Tests réussis  : ${GREEN}$TESTS_PASSED${NC}"
echo -e "  Tests échoués  : ${RED}$TESTS_FAILED${NC}"
echo ""

if [ $TESTS_FAILED -eq 0 ]; then
    echo -e "${GREEN}✓ Tous les tests sont passés ! Architecture fonctionnelle.${NC}"
    exit 0
else
    echo -e "${RED}✗ $TESTS_FAILED test(s) ont échoué. Consulter les détails ci-dessus.${NC}"
    exit 1  # Code de retour non-zéro pour les pipelines CI/CD
fi
```

> **Utilisation :**

```bash
chmod +x test-e2e.sh
./test-e2e.sh
```

> **Sortie attendue :**

```
============================================================
  Tests End-to-End ShopFlow
  Mon Feb 23 14:30:00 UTC 2026
============================================================

--- Étape 1 : Authentification Keycloak ---
✓ Token JWT obtenu (longueur : 1247 caractères)

--- Étape 2 : Création d'un produit ---
✓ PASS : Stock initial du produit (valeur : 20)
  Product ID : 3fa85f64-5717-4562-b3fc-2c963f66afa6

--- Étape 3 : Commande réussie ---
  Order ID : ORD-2024-0001
⏳ Attente : Commande ORD passe à 'Completed' (max 15s)...
✓ Condition atteinte après 4s
✓ PASS : Stock après commande (20 - 3 = 17) (valeur : 17)

--- Étape 4 : Commande rejetée (paiement > 10 000 EUR) ---
  Order ID (à annuler) : ORD-2024-0002
⏳ Attente : Commande > 10000 EUR passe à 'Cancelled' (max 15s)...
✓ Condition atteinte après 6s
✓ PASS : Stock inchangé après commande annulée (compensation OK) (valeur : 17)

============================================================
  Rapport de tests
============================================================
  Tests réussis  : 4
  Tests échoués  : 0

✓ Tous les tests sont passés ! Architecture fonctionnelle.
```

> **Valeur de ce script :** il peut être intégré dans un pipeline CI/CD (GitHub Actions, GitLab CI) pour valider
> automatiquement que l'architecture fonctionne de bout en bout après chaque déploiement. Le code de retour non-zéro en
> cas d'échec (`exit 1`) permet au pipeline de bloquer automatiquement un merge ou un déploiement si les tests échouent.

---


## Conclusion : Architecture Complète et Fonctionnelle

Félicitations ! Vous avez maintenant une architecture de microservices complète et fonctionnelle qui implémente :

**Patterns Architecturaux :**

- API Gateway Pattern avec authentification centralisée
- Saga Pattern avec orchestration pour la cohérence des transactions
- Circuit Breaker Pattern pour la résilience
- Event-Driven Architecture pour le découplage

**Infrastructure :**

- Conteneurisation avec Docker
- Orchestration avec Docker Compose
- Service Discovery automatique
- Persistance avec SQL Server
- Messaging avec RabbitMQ
- Authentification avec Keycloak
- Observabilité avec Jaeger

**Qualités du Système :**

- **Scalabilité** : Chaque service peut être scalé indépendamment
- **Résilience** : Le système survit aux pannes de services individuels
- **Observabilité** : Traçabilité complète des requêtes
- **Sécurité** : Authentification et autorisation centralisées
- **Maintenabilité** : Code organisé, logs structurés, health checks

**Prochaines Étapes :**

1. **Ajout de Métriques** : Prometheus + Grafana pour le monitoring
2. **Alerting** : PagerDuty/Opsgenie pour les alertes de production
3. **CI/CD** : Pipeline automatisé (GitHub Actions, GitLab CI)
4. **Tests Automatisés** : Tests d'intégration, tests de charge
5. **Déploiement Kubernetes** : Passer de Docker Compose à K8s
6. **API Versioning** : Gérer les versions d'API
7. **Rate Limiting** : Protéger contre les abus
8. **Caching** : Redis pour améliorer les performances

Cette architecture représente une base solide pour un système de production. Avec les ajustements appropriés (secrets
management, haute disponibilité, backup/restore), elle peut gérer un trafic important et évoluer avec votre business.

**Ressources Supplémentaires :**

- Documentation Docker Compose : https://docs.docker.com/compose/
- Documentation Keycloak : https://www.keycloak.org/documentation
- Documentation Jaeger : https://www.jaegertracing.io/docs/
- Microservices Patterns : https://microservices.io/patterns/
- .NET Microservices eBook : https://dotnet.microsoft.com/en-us/learn/aspnet/microservices-architecture
