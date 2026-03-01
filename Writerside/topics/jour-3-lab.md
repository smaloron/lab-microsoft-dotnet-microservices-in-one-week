# LAB 3 - Messaging Asynchrone et Saga Pattern

## Introduction

Ce lab vous guide dans l'implémentation d'un système de messaging asynchrone avec MassTransit et RabbitMQ, puis dans la
création d'une Saga d'orchestration pour gérer le processus de commande dans l'architecture ShopFlow.

Durée estimée : 2 heures

## Objectifs

- Configurer RabbitMQ comme message broker
- Intégrer MassTransit dans les microservices
- Remplacer les appels synchrones par des événements asynchrones
- Implémenter une Saga d'orchestration avec compensation
- Tester les scénarios nominaux et d'erreur

## Architecture Cible

```mermaid
graph TB
    subgraph "Order Service"
        OS[Order API]
        OSDB[(Order DB)]
    end

    subgraph "Payment Service"
        PS[Payment API]
        PC[PaymentRequested Consumer]
        PSDB[(Payment DB)]
    end

    subgraph "Orchestration Service"
        SAGA[Order Saga]
        SMD[(Saga State DB)]
    end

    subgraph "Message Broker"
        RMQ[RabbitMQ]
    end

    OS -->|OrderPlaced| RMQ
    RMQ -->|OrderPlaced| SAGA
    SAGA -->|PaymentRequested| RMQ
    RMQ -->|PaymentRequested| PC
    PC -->|PaymentCompleted/Failed| RMQ
    RMQ -->|PaymentCompleted/Failed| SAGA
    SAGA -->|OrderConfirmed/Cancelled| RMQ
    OS --- OSDB
    PS --- PSDB
    PC --- PS
    SAGA --- SMD
```

## Prérequis

- .NET 9 SDK installé
- Docker Desktop en cours d'exécution
- Visual Studio 2022 ou Rider
- Projet ShopFlow du Jour 2 fonctionnel

---

## Étape 1 - Configuration de RabbitMQ (10 minutes)

### 1.1 Création du fichier Docker Compose

Créez ou modifiez votre fichier `docker-compose.yml` à la racine de la solution :

```yaml
version: '3.8'

services:
  rabbitmq:
    image: rabbitmq:3-management
    container_name: shopflow-rabbitmq
    ports:
      - "5672:5672"    # Port AMQP
      - "15672:15672"  # Port Management UI
    environment:
      RABBITMQ_DEFAULT_USER: guest
      RABBITMQ_DEFAULT_PASS: guest
    volumes:
      - rabbitmq-data:/var/lib/rabbitmq
    networks:
      - shopflow-network

networks:
  shopflow-network:
    driver: bridge

volumes:
  rabbitmq-data:
```

### 1.2 Démarrage du conteneur

Ouvrez un terminal à la racine de votre solution et exécutez :

```bash
docker-compose up -d rabbitmq
```

Vérifiez que le conteneur est bien démarré :

```bash
docker ps
```

### 1.3 Accès à la Management UI

Ouvrez votre navigateur et accédez à : `http://localhost:15672`

- Username : `guest`
- Password : `guest`

Vous devriez voir le tableau de bord RabbitMQ.

```mermaid
graph LR
    A[Docker Compose] -->|Démarre| B[RabbitMQ Container]
    B -->|Port 5672| C[AMQP Protocol]
    B -->|Port 15672| D[Management UI]
    D -->|Accès Web| E[Monitoring & Debug]
```

---

## Étape 2 - Création du projet de contracts (15 minutes)

### 2.1 Structure du projet

Créez un nouveau projet Class Library pour les contracts de messages :

```bash
dotnet new classlib -n ShopFlow.Contracts -f net9.0
```

Ajoutez-le à votre solution :

```bash
dotnet sln add ShopFlow.Contracts/ShopFlow.Contracts.csproj
```

### 2.2 Définition des événements

Créez la structure de dossiers suivante dans le projet Contracts :

```
ShopFlow.Contracts/
├── Events/
│   ├── OrderPlaced.cs
│   ├── PaymentRequested.cs
│   ├── PaymentCompleted.cs
│   ├── PaymentFailed.cs
│   ├── OrderConfirmed.cs
│   └── OrderCancelled.cs
└── ShopFlow.Contracts.csproj
```

#### OrderPlaced.cs

1. Déclarez ces classes dans un projet ou dossier dédié `ShopFlow.Contracts.Events`.
   Les événements sont des **contrats partagés** entre les services :
   les placer dans un espace de noms isolé permet de les distribuer facilement
   sous forme de package NuGet commun à tous les services qui en ont besoin.

2. Utilisez le mot-clé `record` plutôt que `class` pour définir `OrderPlaced` et `OrderItem`.
   Un `record` est immuable par nature et fournit automatiquement l'égalité par valeur.
   Ce sont des caractéristiques essentielles pour un événement : une fois publié,
   il ne doit jamais être modifié.

3. Utilisez `init` plutôt que `set` sur toutes les propriétés.
   `init` permet de renseigner les propriétés uniquement lors de l'initialisation de l'objet.
   Après construction, l'événement devient entièrement immuable,
   ce qui garantit qu'il ne sera pas altéré lors de son transit dans le bus de messages.

4. Typez `OrderId` et `CustomerId` avec `Guid` plutôt qu'avec `string`.
   Un `Guid` exprime explicitement l'intention d'un identifiant unique universel
   et évite les erreurs de format qu'un `string` laisserait passer silencieusement.

5. Initialisez `Items` avec `= new()` directement dans la déclaration.
   Cette valeur par défaut garantit que la liste n'est jamais `null`,
   ce qui évite les `NullReferenceException` lors de la désérialisation
   d'un événement dont la liste d'items serait absente.

6. Séparez `OrderItem` dans son propre `record`.
   Encapsuler les lignes de commande dans un type dédié plutôt qu'un dictionnaire ou un tuple
   rend le contrat plus lisible et plus facile à faire évoluer indépendamment.

> Ces contrats doivent être **versionnés avec soin** : modifier le nom d'une propriété
> ou son type peut casser tous les consommateurs de l'événement.
> Préférez toujours ajouter de nouvelles propriétés plutôt qu'en modifier d'existantes.
{style="warning"}

```c#
namespace ShopFlow.Contracts.Events;

public record OrderPlaced
{
    public Guid OrderId { get; init; }
    public Guid CustomerId { get; init; }
    public decimal TotalAmount { get; init; }
    public DateTime OrderDate { get; init; }
    public List<OrderItem> Items { get; init; } = new();
}

public record OrderItem
{
    public Guid ProductId { get; init; }
    public int Quantity { get; init; }
    public decimal UnitPrice { get; init; }
}
```

#### PaymentRequested.cs

1. Placez ce contrat dans le même namespace `ShopFlow.Contracts.Events` que `OrderPlaced`.
   Tous les événements du système partagent cet espace de noms commun
   pour faciliter leur distribution et leur découverte entre les services.

2. Utilisez `record` et `init` sur toutes les propriétés, pour les mêmes raisons
   que pour `OrderPlaced` : immuabilité garantie et égalité par valeur.

3. Déclarez `OrderId` et `CustomerId` en `Guid` pour relier cet événement
   aux entités du domaine de façon typée et non ambiguë.

4. Utilisez `decimal` pour `Amount`, cohérent avec les autres contrats du système.

5. Initialisez `PaymentMethod` à `"CreditCard"` directement dans la déclaration.
   Comme pour `Currency` dans la Command, cette valeur par défaut exprime
   le cas le plus courant sans le rendre obligatoire pour l'émetteur de l'événement.

6. Ajoutez `RequestedAt` de type `DateTime` pour horodater l'événement.
   Dans un système événementiel, il est essentiel de savoir **quand** un événement
   a été émis, indépendamment du moment où il sera consommé.

> Remarquez la distinction entre `OrderPlaced` et `PaymentRequested` :
> ce sont deux événements distincts qui représentent deux moments différents
> dans le cycle de vie d'une commande. Cette granularité est intentionnelle :
> chaque événement doit représenter **un seul fait métier**.
{style="note"}

```c#
namespace ShopFlow.Contracts.Events;

public record PaymentRequested
{
    public Guid OrderId { get; init; }
    public Guid CustomerId { get; init; }
    public decimal Amount { get; init; }
    public string PaymentMethod { get; init; } = "CreditCard";
    public DateTime RequestedAt { get; init; }
}
```

#### PaymentCompleted.cs

1. Placez ce contrat dans le même namespace `ShopFlow.Contracts.Events` que les événements précédents.

2. Utilisez `record` et `init` sur toutes les propriétés,
   conformément à la convention établie pour tous les événements du système.

3. Conservez `OrderId` en `Guid` pour relier cet événement à la commande d'origine.
   Un consommateur qui reçoit `PaymentCompleted` doit pouvoir retrouver
   la commande concernée sans ambiguïté.

4. Ajoutez `PaymentId` en `Guid` pour identifier le paiement lui-même,
   distinct de l'identifiant de la commande.
   Un même `OrderId` pourrait théoriquement donner lieu à plusieurs tentatives de paiement :
   `PaymentId` permet de les distinguer.

5. Initialisez `TransactionId` avec `string.Empty` plutôt que `null`.
   Cet identifiant est fourni par le prestataire de paiement externe :
   en cas d'absence, une chaîne vide est préférable à `null`
   pour éviter les vérifications défensives chez les consommateurs.

6. Ajoutez `CompletedAt` de type `DateTime` pour horodater la fin du paiement.
   Combiné au `RequestedAt` de `PaymentRequested`, cela permet de calculer
   la durée effective du traitement du paiement.

> Remarquez la progression naturelle des événements : `OrderPlaced` → `PaymentRequested` → `PaymentCompleted`.
> Chaque événement représente une étape franchie dans le cycle de vie de la commande.
> C'est cette chronologie qui constitue le **flux événementiel** de votre système.
{style="note"}

```c#
namespace ShopFlow.Contracts.Events;

public record PaymentCompleted
{
    public Guid OrderId { get; init; }
    public Guid PaymentId { get; init; }
    public decimal Amount { get; init; }
    public string TransactionId { get; init; } = string.Empty;
    public DateTime CompletedAt { get; init; }
}
```

#### PaymentFailed.cs

1. Placez ce contrat dans le même namespace `ShopFlow.Contracts.Events` que les événements précédents.

2. Utilisez `record` et `init` sur toutes les propriétés,
   conformément à la convention établie pour tous les événements du système.

3. Conservez uniquement `OrderId` comme identifiant, sans `PaymentId`.
   En cas d'échec, le paiement n'a pas abouti : il n'existe pas encore
   d'identifiant de paiement côté prestataire à propager.

4. Ajoutez `Reason` pour décrire l'échec en langage naturel.
   Ce champ est destiné à être lu par un humain, par exemple
   pour afficher un message à l'utilisateur ou alimenter un log métier.

5. Ajoutez `ErrorCode` pour catégoriser l'échec de façon programmatique.
   Contrairement à `Reason`, ce champ est destiné à être interprété par le code :
   un consommateur peut s'en servir pour décider d'une action corrective
   sans avoir à analyser un texte libre.

6. Initialisez `Reason` et `ErrorCode` avec `string.Empty` pour les mêmes raisons
   que `TransactionId` dans `PaymentCompleted` : éviter les `null` chez les consommateurs.

7. Ajoutez `FailedAt` de type `DateTime` pour horodater l'échec.

> `PaymentFailed` complète le flux événementiel initié par `PaymentRequested` :
> chaque demande de paiement se termine soit par `PaymentCompleted`, soit par `PaymentFailed`.
> Ces deux événements sont **mutuellement exclusifs** et doivent être traités
> comme

```c#
namespace ShopFlow.Contracts.Events;

public record PaymentFailed
{
    public Guid OrderId { get; init; }
    public string Reason { get; init; } = string.Empty;
    public string ErrorCode { get; init; } = string.Empty;
    public DateTime FailedAt { get; init; }
}
```

#### OrderConfirmed.cs

```c#
namespace ShopFlow.Contracts.Events;

public record OrderConfirmed
{
    public Guid OrderId { get; init; }
    public DateTime ConfirmedAt { get; init; }
}
```

#### OrderCancelled.cs

```c#
namespace ShopFlow.Contracts.Events;

public record OrderCancelled
{
    public Guid OrderId { get; init; }
    public string Reason { get; init; } = string.Empty;
    public DateTime CancelledAt { get; init; }
}
```

### 2.3 Diagramme du flow d'événements

```mermaid
sequenceDiagram
    participant Client
    participant OrderService
    participant RabbitMQ
    participant Saga
    participant PaymentService
    Client ->> OrderService: POST /orders
    OrderService ->> OrderService: Créer commande
    OrderService ->> RabbitMQ: Publish OrderPlaced
    OrderService -->> Client: 202 Accepted
    RabbitMQ ->> Saga: Deliver OrderPlaced
    Saga ->> Saga: Transition → PaymentPending
    Saga ->> RabbitMQ: Publish PaymentRequested
    RabbitMQ ->> PaymentService: Deliver PaymentRequested
    PaymentService ->> PaymentService: Traiter paiement

    alt Paiement réussi
        PaymentService ->> RabbitMQ: Publish PaymentCompleted
        RabbitMQ ->> Saga: Deliver PaymentCompleted
        Saga ->> Saga: Transition → Completed
        Saga ->> RabbitMQ: Publish OrderConfirmed
    else Paiement échoué
        PaymentService ->> RabbitMQ: Publish PaymentFailed
        RabbitMQ ->> Saga: Deliver PaymentFailed
        Saga ->> Saga: Transition → Cancelled
        Saga ->> RabbitMQ: Publish OrderCancelled
    end
```

---

## Étape 3 - Intégration de MassTransit dans Order Service (20 minutes)

### 3.1 Installation des packages NuGet

Dans le projet Order Service :

```bash
cd ShopFlow.OrderService
dotnet add package MassTransit
dotnet add package MassTransit.RabbitMQ
dotnet add reference ../ShopFlow.Contracts/ShopFlow.Contracts.csproj
```

### 3.2 Configuration dans Program.cs

Ajoutez la configuration MassTransit dans `Program.cs`1. Installez le package NuGet **MassTransit.RabbitMQ** et ajoutez `using MassTransit;` en haut du fichier.
Ce package embarque à la fois le cœur de MassTransit et le transport RabbitMQ.

2. Enregistrez MassTransit dans le conteneur DI avec `builder.Services.AddMassTransit(x => { ... })`.
   Cette méthode est le point d'entrée unique pour toute la configuration du bus de messages,
   aussi bien les transports que les consommateurs.

3. Déclarez RabbitMQ comme transport avec `x.UsingRabbitMq((context, cfg) => { ... })`.
   MassTransit supporte plusieurs transports (Azure Service Bus, Amazon SQS, etc.) :
   c'est ici que vous choisissez lequel utiliser pour ce service.

4. Configurez la connexion RabbitMQ avec `cfg.Host(...)` en lui fournissant
   l'adresse de l'hôte, le virtual host `"/"` et les credentials.
   Le virtual host `"/"` est celui créé par défaut dans RabbitMQ :
   en production, créez un virtual host dédié par environnement ou par application.

5. Appelez `cfg.ConfigureEndpoints(context)` pour laisser MassTransit
   créer et configurer automatiquement les queues pour chaque consommateur enregistré.
   Sans cette ligne, les consommateurs ne seraient pas connectés à leurs queues
   et ne recevraient aucun message.

> Les credentials `guest` / `guest` sont ceux créés par défaut par RabbitMQ.
> Ils ne fonctionnent que depuis `localhost` et ne doivent jamais être utilisés en production.
> Externalisez-les dans votre `appsettings.json` ou dans vos secrets d'environnement.
{style="warning"}

> Contrairement à MediatR qui dispatche des messages **en mémoire**,
> MassTransit les fait transiter par RabbitMQ : les messages persistent dans les queues
> et peuvent être consommés par des services dans des processus ou machines distincts.
{style="note"}



```c#
using MassTransit;

var builder = WebApplication.CreateBuilder(args);

// ... autres configurations ...

// Configuration MassTransit
builder.Services.AddMassTransit(x =>
{
    x.UsingRabbitMq((context, cfg) =>
    {
        cfg.Host("localhost", "/", h =>
        {
            h.Username("guest");
            h.Password("guest");
        });

        // Configuration automatique des endpoints
        cfg.ConfigureEndpoints(context);
    });
});

var app = builder.Build();

// ... reste de la configuration ...

app.Run();
```

### 3.3 Publication d'événements depuis le OrderController

Modifiez votre `OrderController` pour publier l'événement `OrderPlaced`

1. Ajoutez `using MassTransit;` et `using ShopFlow.Contracts.Events;` en haut du fichier.
   MassTransit fournit `IPublishEndpoint`, et le projet de contrats partagés
   expose les événements à publier.

2. Injectez `IPublishEndpoint` dans le constructeur aux côtés de `OrderDbContext` et `ILogger`.
   `IPublishEndpoint` est l'interface MassTransit utilisée pour publier des événements
   vers le bus de messages. Elle est automatiquement enregistrée dans le conteneur DI
   lors de l'appel à `AddMassTransit()`.

3. Ajoutez une validation en début de méthode pour vérifier que la liste `Items` n'est pas vide.
   On retourne un `400 Bad Request` immédiatement si la commande est invalide,
   avant toute interaction avec la base de données ou le bus de messages.

4. Construisez l'entité `Order` à partir de la requête entrante en générant
   un nouvel `Id` avec `Guid.NewGuid()` et en initialisant le statut à `"Pending"`.
   La commande n'est pas encore traitée : elle est en attente de confirmation de paiement.

5. Calculez `TotalAmount` après la construction des `Items` avec `Sum(i => i.Quantity * i.UnitPrice)`.
   Le montant total est une valeur calculée côté serveur, jamais fournie par l'appelant,
   pour éviter toute manipulation côté client.

6. Persistez la commande en base avec `_context.Orders.Add(order)` suivi de `SaveChangesAsync()`.
   La commande est sauvegardée **avant** la publication de l'événement :
   si la publication échoue, la commande existe déjà et peut être retrouvée.

7. Publiez l'événement `OrderPlaced` via `_publishEndpoint.Publish(...)` en mappant
   les propriétés de l'entité vers le contrat partagé.
   Notez le mapping explicite des `Items` vers `ShopFlow.Contracts.Events.OrderItem`
   pour lever toute ambiguïté entre le type du domaine et celui du contrat.

8. Retournez `Accepted(...)` avec un `202 Accepted` plutôt qu'un `201 Created`.
   Ce code HTTP exprime que la demande a bien été reçue mais que le traitement
   est asynchrone : la commande est en attente de paiement, elle n'est pas encore finalisée.

9. Créez les records `CreateOrderRequest` et `CreateOrderItemRequest` avec `init`
   pour représenter les données entrantes.
   Ces types sont distincts des entités du domaine et des contrats d'événements :
   ils ne décrivent que ce que l'appelant doit fournir pour créer une commande.

> Remarquez l'ordre des opérations : **persister d'abord, publier ensuite**.
> Si la publication échoue après la persistence, un mécanisme de retry ou d'outbox pattern
> peut republier l'événement. L'inverse — publier avant de persister — exposerait
> les consommateurs à un événement pour une commande qui n'existe pas encore en base.
{style="warning"}

```plantuml
@startuml

skinparam class {
    BackgroundColor #F8F9FA
    BorderColor #495057
    ArrowColor #495057
}
skinparam note {
    BackgroundColor #FFF9C4
    BorderColor #F9A825
}

class OrdersController {
    - _context : OrderDbContext
    - _publishEndpoint : IPublishEndpoint
    - _logger : ILogger<OrdersController>
    --
    + OrdersController(context, publishEndpoint, logger)
    --
    + CreateOrder(request : CreateOrderRequest) : Task<IActionResult>
}

class "ControllerBase" as ControllerBase <<ASP.NET Core>> {}

class OrderDbContext <<EF Core>> {
    + Orders : DbSet<Order>
}

interface IPublishEndpoint <<MassTransit>> {
    + Publish(message) : Task
}

class Order {
    + Id : Guid
    + CustomerId : Guid
    + OrderDate : DateTime
    + Status : string
    + TotalAmount : decimal
    + Items : List<OrderItem>
}

class OrderItem {
    + ProductId : Guid
    + Quantity : int
    + UnitPrice : decimal
}

class OrderPlaced <<Event / MassTransit>> {
    + OrderId : Guid
    + CustomerId : Guid
    + TotalAmount : decimal
    + OrderDate : DateTime
    + Items : List<OrderItem>
}

class CreateOrderRequest <<record>> {
    + CustomerId : Guid
    + Items : List<CreateOrderItemRequest>
}

class CreateOrderItemRequest <<record>> {
    + ProductId : Guid
    + Quantity : int
    + UnitPrice : decimal
}

OrdersController --|> ControllerBase
OrdersController --> OrderDbContext : persiste
OrdersController --> IPublishEndpoint : publie
OrdersController ..> CreateOrderRequest : reçoit (FromBody)
OrdersController ..> Order : crée
OrdersController ..> OrderPlaced : publie
Order "1" *-- "*" OrderItem : Items
CreateOrderRequest "1" *-- "*" CreateOrderItemRequest : Items

note top of OrdersController
  **Contrôleur REST** avec publication d'événement MassTransit.
  Suit le pattern **Transactional Outbox** simplifié :
  1. Persistance en base (EF Core)
  2. Publication de l'événement (MassTransit)
  
  ⚠ Les deux opérations ne sont pas dans
  une transaction distribuée : si le Publish échoue
  après le SaveChanges, l'événement est perdu.
  En production, utiliser l'**Outbox Pattern** natif
  de MassTransit pour garantir l'atomicité.
end note

note right of OrdersController::CreateOrder
  **POST /api/orders**

  **Étape 1 — Validation**
  Vérifie que la liste Items n'est pas vide.
  → **400 Bad Request** si aucun item.

  **Étape 2 — Construction de l'Order**
  Id généré via Guid.NewGuid().
  Status initialisé à **"Pending"**.
  OrderDate en **UTC**.
  TotalAmount calculé via Sum(Quantity * UnitPrice).
  Les Items sont projetés depuis CreateOrderItemRequest.

  **Étape 3 — Persistance**
  Add() + SaveChangesAsync() → INSERT en base.

  **Étape 4 — Publication de l'événement**
  OrderPlaced publié via IPublishEndpoint.
  MassTransit route l'événement vers tous
  les consumers abonnés (Stock, Notification…).
  Les Items sont re-mappés vers le contrat
  partagé ShopFlow.Contracts.Events.OrderItem.

  **Étape 5 — Retour**
  **202 Accepted** (et non 201 Created) :
  signale que la commande est reçue
  mais le traitement est **asynchrone**.
end note

note left of OrderPlaced
  **Événement de domaine** publié sur le bus.
  Défini dans **ShopFlow.Contracts.Events**
  (assembly partagée entre les services).
  Découple OrderService des consumers :
  Stock, Notification, Invoice…
  n'ont pas besoin de connaître OrdersController.
end note

note bottom of CreateOrderRequest
  Déclaré en **record** (C# 9+) :
  immutable par défaut via **init**.
  Items initialisé à **new()** pour éviter
  les NullReferenceException si le client
  omet le champ dans le JSON.
end note

@enduml
```

```c#
using MassTransit;
using Microsoft.AspNetCore.Mvc;
using ShopFlow.Contracts.Events;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly OrderDbContext _context;
    private readonly IPublishEndpoint _publishEndpoint;
    private readonly ILogger<OrdersController> _logger;

    public OrdersController(
        OrderDbContext context,
        IPublishEndpoint publishEndpoint,
        ILogger<OrdersController> logger)
    {
        _context = context;
        _publishEndpoint = publishEndpoint;
        _logger = logger;
    }

    [HttpPost]
    public async Task<IActionResult> CreateOrder([FromBody] CreateOrderRequest request)
    {
        // Validation
        if (request.Items == null || !request.Items.Any())
        {
            return BadRequest("Order must contain at least one item");
        }

        // Créer la commande dans la base de données
        var order = new Order
        {
            Id = Guid.NewGuid(),
            CustomerId = request.CustomerId,
            OrderDate = DateTime.UtcNow,
            Status = "Pending",
            Items = request.Items.Select(i => new OrderItem
            {
                ProductId = i.ProductId,
                Quantity = i.Quantity,
                UnitPrice = i.UnitPrice
            }).ToList()
        };

        order.TotalAmount = order.Items.Sum(i => i.Quantity * i.UnitPrice);

        _context.Orders.Add(order);
        await _context.SaveChangesAsync();

        _logger.LogInformation("Order {OrderId} created for customer {CustomerId}", 
            order.Id, order.CustomerId);

        // Publier l'événement OrderPlaced
        await _publishEndpoint.Publish(new OrderPlaced
        {
            OrderId = order.Id,
            CustomerId = order.CustomerId,
            TotalAmount = order.TotalAmount,
            OrderDate = order.OrderDate,
            Items = order.Items.Select(i => new ShopFlow.Contracts.Events.OrderItem
            {
                ProductId = i.ProductId,
                Quantity = i.Quantity,
                UnitPrice = i.UnitPrice
            }).ToList()
        });

        _logger.LogInformation("OrderPlaced event published for order {OrderId}", order.Id);

        return Accepted(new { orderId = order.Id, status = "Processing" });
    }
}

public record CreateOrderRequest
{
    public Guid CustomerId { get; init; }
    public List<CreateOrderItemRequest> Items { get; init; } = new();
}

public record CreateOrderItemRequest
{
    public Guid ProductId { get; init; }
    public int Quantity { get; init; }
    public decimal UnitPrice { get; init; }
}
```

### 3.4 Diagramme de la publication d'événement

```mermaid
graph TD
    A[Client POST /orders] --> B[OrderController.CreateOrder]
    B --> C{Validation}
    C -->|Invalid| D[Return 400 BadRequest]
    C -->|Valid| E[Créer Order Entity]
    E --> F[SaveChanges DB]
    F --> G[IPublishEndpoint.Publish]
    G --> H[MassTransit Pipeline]
    H --> I[Sérialisation JSON]
    I --> J[RabbitMQ Exchange]
    J --> K[Return 202 Accepted]
```

### 3.5 Test de la publication

Démarrez le Order Service :

```bash
dotnet run --project ShopFlow.OrderService
```

Créez une commande avec curl ou Postman :

```bash
curl -X POST http://localhost:5001/api/orders \
  -H "Content-Type: application/json" \
  -d '{
    "customerId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "items": [
      {
        "productId": "3fa85f64-5717-4562-b3fc-2c963f66afa7",
        "quantity": 2,
        "unitPrice": 29.99
      }
    ]
  }'
```

Vérifiez dans la Management UI de RabbitMQ (`http://localhost:15672`) :

- Onglet "Exchanges" : vous devriez voir un exchange nommé `ShopFlow.Contracts.Events:OrderPlaced`
- Onglet "Queues" : pas encore de queue car aucun consumer n'est configuré

---

## Étape 4 - Création du service d'orchestration avec Saga (35 minutes)

### 4.1 Création du projet

Créez un nouveau projet pour l'orchestration :

```bash
dotnet new webapi -n ShopFlow.Orchestration -f net9.0
dotnet sln add ShopFlow.Orchestration/ShopFlow.Orchestration.csproj
```

### 4.2 Installation des packages

```bash
cd ShopFlow.Orchestration
dotnet add package MassTransit
dotnet add package MassTransit.RabbitMQ
dotnet add package MassTransit.EntityFrameworkCore
dotnet add package Microsoft.EntityFrameworkCore.Sqlite
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add reference ../ShopFlow.Contracts/ShopFlow.Contracts.csproj
```

### 4.3 Définition de l'état de la Saga

Créez le dossier `Sagas` et ajoutez `OrderSagaState.cs`

1. Placez cette classe dans un namespace dédié `ShopFlow.Orchestration.Sagas`.
   Les Sagas constituent un composant architectural à part entière :
   les isoler dans leur propre namespace reflète cette responsabilité distincte.

2. Ajoutez `using MassTransit;` pour accéder à l'interface `SagaStateMachineInstance`.

3. Faites implémenter à `OrderSagaState` l'interface `SagaStateMachineInstance`.
   Cette interface impose la propriété `CorrelationId` qui est l'identifiant unique
   de chaque instance de Saga. MassTransit l'utilise pour retrouver l'état
   correspondant à un événement entrant parmi toutes les instances en cours.

4. Déclarez `CurrentState` en `string`.
   MassTransit gère lui-même la valeur de cette propriété pour refléter l'état courant
   de la Saga : `"Initial"`, `"PaymentPending"`, `"Completed"`, etc.
   Vous ne devez jamais la modifier manuellement.

5. Regroupez les propriétés en trois blocs distincts : données de la commande,
   données du paiement, et métadonnées.
   Ce regroupement est une convention de lisibilité : l'état d'une Saga
   accumule des données de plusieurs événements au fil du temps,
   il est important de distinguer leur origine.

6. Typez `PaymentId` et `TransactionId` en nullable (`Guid?`, `string?`).
   Ces propriétés sont renseignées uniquement lorsque le paiement aboutit :
   elles sont `null` tant que la Saga n'a pas reçu `PaymentCompleted`.

7. Ajoutez `PaymentTimeoutTokenId` de type `Guid?`.
   MassTransit utilise ce token pour identifier et annuler le timer de timeout
   associé à cette instance de Saga si le paiement arrive avant l'expiration.
   Sans lui, le timeout ne pourrait pas être annulé proprement.

8. Ajoutez `UpdatedAt` et `FailureReason` en nullable.
   `UpdatedAt` n'a de valeur qu'après la première transition d'état,
   et `FailureReason` uniquement si la Saga se termine en échec.

> `CorrelationId` correspond à `OrderId` dans vos événements.
> C'est ce lien qui permet à MassTransit de router chaque événement
> vers la bonne instance de Saga parmi toutes celles en cours d'exécution.
{style="note"}

> Cette classe est persistée en base de données entre chaque transition d'état.
> Elle doit donc rester sérialisable : évitez les types complexes non sérialisables
> et préférez les types primitifs ou les types valeur simples.
{style="warning"}

```plantuml
@startuml

skinparam class {
    BackgroundColor #F8F9FA
    BorderColor #495057
    ArrowColor #495057
}
skinparam note {
    BackgroundColor #FFF9C4
    BorderColor #F9A825
}

class OrderSaga {
    + PaymentPending : State
    + Completed : State
    + Cancelled : State
    --
    + OrderPlaced : Event<OrderPlaced>
    + PaymentCompleted : Event<PaymentCompleted>
    + PaymentFailed : Event<PaymentFailed>
    --
    + PaymentTimeout : Schedule<OrderSagaState, PaymentTimeoutExpired>
}

class "MassTransitStateMachine<OrderSagaState>" as StateMachine <<MassTransit>> {}

class OrderSagaState {
    + CorrelationId : Guid
    + CurrentState : string
    + PaymentTimeoutTokenId : Guid?
}

class PaymentTimeoutExpired <<record>> {
    + OrderId : Guid
}

class OrderPlaced <<Event>> {}
class PaymentCompleted <<Event>> {}
class PaymentFailed <<Event>> {}
class PaymentRequested <<Event>> {}
class OrderConfirmed <<Event>> {}
class OrderCancelled <<Event>> {}

OrderSaga --|> StateMachine
OrderSaga --> OrderSagaState : gère l'état
OrderSaga ..> PaymentTimeoutExpired : schedule / reçoit
OrderSaga ..> OrderPlaced : écoute
OrderSaga ..> PaymentCompleted : écoute
OrderSaga ..> PaymentFailed : écoute
OrderSaga ..> PaymentRequested : publie
OrderSaga ..> OrderConfirmed : publie
OrderSaga ..> OrderCancelled : publie

note top of OrderSaga
  **Saga MassTransit** orchestrant le flux de commande.
  Coordonne les interactions entre OrderService
  et PaymentService sans couplage direct entre eux.
  Chaque événement est corrélé via **OrderId**
  pour retrouver la bonne instance de saga.
  SetCompletedWhenFinalized() : les instances
  finalisées sont supprimées de la persistance.
end note

note right of OrderSaga::PaymentTimeout
  **Schedule** MassTransit : timer de 5 minutes
  déclenché à l'entrée dans PaymentPending.
  Stocké via **PaymentTimeoutTokenId** dans l'état
  pour pouvoir être annulé (Unschedule) si le
  paiement arrive avant expiration.
end note

note right of OrderSagaState
  **PaymentTimeoutTokenId** : Guid? nullable.
  Stocke le token du timer planifié pour
  permettre son annulation via Unschedule()
  si un événement de paiement arrive
  avant les 5 minutes.
  Absent (null) si aucun timeout actif.
end note

note bottom of PaymentTimeoutExpired
  Événement **interne** à la saga, jamais publié
  vers l'extérieur. Déclenché automatiquement
  par MassTransit après le délai configuré (5min).
  Corrélé via OrderId comme les autres événements.
end note

@enduml
```

```c#
using MassTransit;

namespace ShopFlow.Orchestration.Sagas;

public class OrderSagaState : SagaStateMachineInstance
{
    public Guid CorrelationId { get; set; }
    
    public string CurrentState { get; set; } = string.Empty;
    
    // Données de la commande
    public Guid CustomerId { get; set; }
    public decimal TotalAmount { get; set; }
    public DateTime OrderDate { get; set; }
    
    // Données du paiement
    public Guid? PaymentId { get; set; }
    public string? TransactionId { get; set; }
    
    // Métadonnées
    public DateTime CreatedAt { get; set; }
    public DateTime? UpdatedAt { get; set; }
    public string? FailureReason { get; set; }
    
    // Token pour les timeouts
    public Guid? PaymentTimeoutTokenId { get; set; }
}
```

### 4.4 Implémentation de la State Machine

Créez `OrderSaga.cs` dans le dossier `Sagas`

1. Faites hériter `OrderSaga` de `MassTransitStateMachine<OrderSagaState>`.
   Cette classe de base fournie par MassTransit est le cœur du pattern Saga :
   elle connecte les événements, les états et les transitions en un flux cohérent
   et persisté.

2. Dans le constructeur, appelez `InstanceState(x => x.CurrentState)` en premier.
   Cette ligne indique à MassTransit quelle propriété de `OrderSagaState`
   doit être utilisée pour stocker et lire l'état courant de la Saga.

3. Configurez la corrélation de chaque événement avec `Event(() => ..., x => x.CorrelateById(...))`.
   La corrélation est le mécanisme qui permet à MassTransit de router chaque événement entrant
   vers la bonne instance de Saga. Ici, `OrderId` est la clé de corrélation :
   tous les événements portant le même `OrderId` seront routés vers la même instance.

4. Configurez le timeout avec `Schedule(() => PaymentTimeout, ...)` en précisant
   la propriété qui stocke le token (`PaymentTimeoutTokenId`), le délai (`5 minutes`)
   et la corrélation du message de timeout.
   Un `Schedule` est un timer que la Saga peut armer et annuler :
   il protège le système contre un paiement qui ne répondrait jamais.

5. Déclarez le bloc `Initially(...)` pour définir ce qui se passe
   lorsque la Saga reçoit son premier événement `OrderPlaced`.
   `Initially` correspond à l'état `Initial` créé automatiquement par MassTransit :
   c'est le point d'entrée de toute nouvelle instance de Saga.

6. À l'intérieur du bloc `Initially`, enchaînez les actions via le **fluent API** :
    - `.Then(...)` pour mettre à jour l'état de la Saga avec les données de l'événement
    - `.PublishAsync(...)` pour publier `PaymentRequested` vers le bus
    - `.Schedule(...)` pour armer le timer de timeout
    - `.TransitionTo(PaymentPending)` pour passer à l'état suivant

> L'ordre des appels dans la chaîne fluent est l'ordre d'exécution.
> Placez toujours `TransitionTo` en fin de chaîne, après toutes les actions.
{style="warning"}

7. Déclarez le bloc `During(PaymentPending, ...)` pour définir les réactions
   aux événements reçus lorsque la Saga est dans cet état.
   Les événements reçus dans un état non attendu sont simplement ignorés par MassTransit.

8. Dans `During(PaymentPending)`, gérez trois cas distincts avec autant de `When(...)` :
    - `PaymentCompleted` → annuler le timeout, mettre à jour l'état, publier `OrderConfirmed`, transitionner vers `Completed`
    - `PaymentFailed` → annuler le timeout, enregistrer la raison, publier `OrderCancelled`, transitionner vers `Cancelled`
    - `PaymentTimeout.Received` → enregistrer le motif, publier `OrderCancelled`, transitionner vers `Cancelled`

9. Appelez `.Unschedule(PaymentTimeout)` en premier dans les cas `PaymentCompleted` et `PaymentFailed`.
   Si le paiement répond avant l'expiration du timer, celui-ci doit être annulé
   pour éviter qu'il ne déclenche une annulation après coup.

10. Terminez chaque branche finale avec `.Finalize()` suivi de `SetCompletedWhenFinalized()`
    dans le constructeur. Ces deux appels combinés indiquent à MassTransit
    que l'instance de Saga peut être supprimée de la persistance une fois finalisée.

11. Déclarez les propriétés `State`, `Event<T>` et `Schedule<,>` en bas de la classe avec `null!`.
    MassTransit les initialise automatiquement via réflexion lors de la construction.
    `null!` supprime l'avertissement du compilateur sur les propriétés non nullables
    sans valeur initiale, tout en exprimant que leur initialisation est garantie à l'exécution.

12. Créez `PaymentTimeoutExpired` comme `record` avec uniquement `OrderId`.
    C'est un événement **interne** à la Saga : il ne transite pas par le bus externe
    mais est géré directement par MassTransit via son mécanisme de scheduling.

> Remarquez que la Saga ne contient **aucune logique métier** :
> elle orchestre uniquement des événements et des transitions.
> Toute logique métier reste dans les services consommateurs de ces événements.
{style="note"}

> `Console.WriteLine` est utilisé ici à des fins pédagogiques uniquement.
> En production, remplacez ces appels par `ILogger` injecté dans le constructeur.
{style="warning"}

```plantuml
@startuml

skinparam class {
    BackgroundColor #F8F9FA
    BorderColor #495057
    ArrowColor #495057
}
skinparam note {
    BackgroundColor #FFF9C4
    BorderColor #F9A825
}

class OrderSaga {
    + PaymentPending : State
    + Completed : State
    + Cancelled : State
    --
    + OrderPlaced : Event<OrderPlaced>
    + PaymentCompleted : Event<PaymentCompleted>
    + PaymentFailed : Event<PaymentFailed>
    --
    + PaymentTimeout : Schedule<OrderSagaState, PaymentTimeoutExpired>
}

class "MassTransitStateMachine<OrderSagaState>" as StateMachine <<MassTransit>> {}

class OrderSagaState {
    + CorrelationId : Guid
    + CurrentState : string
    + PaymentTimeoutTokenId : Guid?
}

class PaymentTimeoutExpired <<record>> {
    + OrderId : Guid
}

class OrderPlaced <<Event>> {}
class PaymentCompleted <<Event>> {}
class PaymentFailed <<Event>> {}
class PaymentRequested <<Event>> {}
class OrderConfirmed <<Event>> {}
class OrderCancelled <<Event>> {}

OrderSaga --|> StateMachine
OrderSaga --> OrderSagaState : gère l'état
OrderSaga ..> PaymentTimeoutExpired : schedule / reçoit
OrderSaga ..> OrderPlaced : écoute
OrderSaga ..> PaymentCompleted : écoute
OrderSaga ..> PaymentFailed : écoute
OrderSaga ..> PaymentRequested : publie
OrderSaga ..> OrderConfirmed : publie
OrderSaga ..> OrderCancelled : publie

note top of OrderSaga
  **Saga MassTransit** orchestrant le flux de commande.
  Coordonne les interactions entre OrderService
  et PaymentService sans couplage direct entre eux.
  Chaque événement est corrélé via **OrderId**
  pour retrouver la bonne instance de saga.
  SetCompletedWhenFinalized() : les instances
  finalisées sont supprimées de la persistance.
end note

note right of OrderSaga::PaymentTimeout
  **Schedule** MassTransit : timer de 5 minutes
  déclenché à l'entrée dans PaymentPending.
  Stocké via **PaymentTimeoutTokenId** dans l'état
  pour pouvoir être annulé (Unschedule) si le
  paiement arrive avant expiration.
end note

note right of OrderSagaState
  **PaymentTimeoutTokenId** : Guid? nullable.
  Stocke le token du timer planifié pour
  permettre son annulation via Unschedule()
  si un événement de paiement arrive
  avant les 5 minutes.
  Absent (null) si aucun timeout actif.
end note

note bottom of PaymentTimeoutExpired
  Événement **interne** à la saga, jamais publié
  vers l'extérieur. Déclenché automatiquement
  par MassTransit après le délai configuré (5min).
  Corrélé via OrderId comme les autres événements.
end note

@enduml
```



```c#
using MassTransit;
using ShopFlow.Contracts.Events;

namespace ShopFlow.Orchestration.Sagas;

public class OrderSaga : MassTransitStateMachine<OrderSagaState>
{
    public OrderSaga()
    {
        // Définir la propriété d'état
        InstanceState(x => x.CurrentState);

        // Configurer les événements et leur corrélation
        Event(() => OrderPlaced, x => x.CorrelateById(ctx => ctx.Message.OrderId));
        Event(() => PaymentCompleted, x => x.CorrelateById(ctx => ctx.Message.OrderId));
        Event(() => PaymentFailed, x => x.CorrelateById(ctx => ctx.Message.OrderId));

        // Définir le timeout pour le paiement
        Schedule(() => PaymentTimeout, x => x.PaymentTimeoutTokenId, s =>
        {
            s.Delay = TimeSpan.FromMinutes(5);
            s.Received = r => r.CorrelateById(ctx => ctx.Message.OrderId);
        });

        // État initial : attente de OrderPlaced
        Initially(
            When(OrderPlaced)
                .Then(context =>
                {
                    context.Saga.CustomerId = context.Message.CustomerId;
                    context.Saga.TotalAmount = context.Message.TotalAmount;
                    context.Saga.OrderDate = context.Message.OrderDate;
                    context.Saga.CreatedAt = DateTime.UtcNow;
                    
                    Console.WriteLine($"[SAGA] Order {context.Saga.CorrelationId} received, " +
                                    $"amount: {context.Message.TotalAmount:C}");
                })
                .PublishAsync(context => context.Init<PaymentRequested>(new
                {
                    OrderId = context.Saga.CorrelationId,
                    CustomerId = context.Message.CustomerId,
                    Amount = context.Message.TotalAmount,
                    PaymentMethod = "CreditCard",
                    RequestedAt = DateTime.UtcNow
                }))
                .Schedule(PaymentTimeout, context => new PaymentTimeoutExpired
                {
                    OrderId = context.Saga.CorrelationId
                })
                .TransitionTo(PaymentPending)
                .Then(context => Console.WriteLine($"[SAGA] Transitioned to PaymentPending " +
                                                  $"for order {context.Saga.CorrelationId}"))
        );

        // État PaymentPending : attente de la réponse du Payment Service
        During(PaymentPending,
            When(PaymentCompleted)
                .Unschedule(PaymentTimeout)
                .Then(context =>
                {
                    context.Saga.PaymentId = context.Message.PaymentId;
                    context.Saga.TransactionId = context.Message.TransactionId;
                    context.Saga.UpdatedAt = DateTime.UtcNow;
                    
                    Console.WriteLine($"[SAGA] Payment completed for order {context.Saga.CorrelationId}, " +
                                    $"transaction: {context.Message.TransactionId}");
                })
                .PublishAsync(context => context.Init<OrderConfirmed>(new
                {
                    OrderId = context.Saga.CorrelationId,
                    ConfirmedAt = DateTime.UtcNow
                }))
                .TransitionTo(Completed)
                .Finalize(),

            When(PaymentFailed)
                .Unschedule(PaymentTimeout)
                .Then(context =>
                {
                    context.Saga.FailureReason = context.Message.Reason;
                    context.Saga.UpdatedAt = DateTime.UtcNow;
                    
                    Console.WriteLine($"[SAGA] Payment failed for order {context.Saga.CorrelationId}, " +
                                    $"reason: {context.Message.Reason}");
                })
                .PublishAsync(context => context.Init<OrderCancelled>(new
                {
                    OrderId = context.Saga.CorrelationId,
                    Reason = $"Payment failed: {context.Message.Reason}",
                    CancelledAt = DateTime.UtcNow
                }))
                .TransitionTo(Cancelled)
                .Finalize(),

            When(PaymentTimeout.Received)
                .Then(context =>
                {
                    context.Saga.FailureReason = "Payment timeout after 5 minutes";
                    context.Saga.UpdatedAt = DateTime.UtcNow;
                    
                    Console.WriteLine($"[SAGA] Payment timeout for order {context.Saga.CorrelationId}");
                })
                .PublishAsync(context => context.Init<OrderCancelled>(new
                {
                    OrderId = context.Saga.CorrelationId,
                    Reason = "Payment timeout after 5 minutes",
                    CancelledAt = DateTime.UtcNow
                }))
                .TransitionTo(Cancelled)
                .Finalize()
        );

        // Définir les états finaux
        SetCompletedWhenFinalized();
    }

    // Déclaration des états
    public State PaymentPending { get; private set; } = null!;
    public State Completed { get; private set; } = null!;
    public State Cancelled { get; private set; } = null!;

    // Déclaration des événements
    public Event<OrderPlaced> OrderPlaced { get; private set; } = null!;
    public Event<PaymentCompleted> PaymentCompleted { get; private set; } = null!;
    public Event<PaymentFailed> PaymentFailed { get; private set; } = null!;

    // Déclaration du schedule pour le timeout
    public Schedule<OrderSagaState, PaymentTimeoutExpired> PaymentTimeout { get; private set; } = null!;
}

// Événement interne pour le timeout
public record PaymentTimeoutExpired
{
    public Guid OrderId { get; init; }
}
```

### 4.5 Diagramme de la State Machine

```plantuml
@startuml

skinparam state {
    BackgroundColor #E8F5E9
    BorderColor #388E3C
}
skinparam note {
    BackgroundColor #FFF9C4
    BorderColor #F9A825
}

[*] --> Initial

Initial --> PaymentPending : **OrderPlaced**\n→ Copie données saga\n→ Publie PaymentRequested\n→ Schedule timeout 5min

state PaymentPending {
}

PaymentPending --> Completed : **PaymentCompleted**\n→ Unschedule timeout\n→ Stocke TransactionId\n→ Publie OrderConfirmed\n→ Finalize()

PaymentPending --> Cancelled : **PaymentFailed**\n→ Unschedule timeout\n→ Stocke FailureReason\n→ Publie OrderCancelled\n→ Finalize()

PaymentPending --> Cancelled : **PaymentTimeout** (5min)\n→ FailureReason="timeout"\n→ Publie OrderCancelled\n→ Finalize()

Completed --> [*]
Cancelled --> [*]

note right of PaymentPending
  Seul état d'attente de la saga.
  3 transitions possibles :
  la première reçue finalise la saga.
  **Unschedule()** annule le timer
  si le paiement arrive avant 5 min.
end note

note right of Completed
  État final
  Finalize() → instance supprimée
  de la DB (SetCompletedWhenFinalized)
end note

note right of Cancelled
  État final
  Atteint via PaymentFailed
  ou timeout de 5 minutes.
  Finalize() → instance supprimée.
end note

@enduml
```
### 4.6 Configuration du DbContext pour la Saga

Créez `SagaDbContext.cs` :1. Créez un dossier `Data` dans votre projet d'orchestration et placez-y ce fichier.
La persistance de la Saga est une responsabilité technique distincte :
l'isoler dans un dossier dédié reflète cette séparation.

2. Ajoutez les `using` nécessaires : `MassTransit`, `MassTransit.EntityFrameworkCoreIntegration`,
   `Microsoft.EntityFrameworkCore` et le namespace de vos Sagas.
   `MassTransit.EntityFrameworkCoreIntegration` est le package qui fournit
   les classes de base pour la persistance EF Core des Sagas.

3. Faites hériter `SagaDbContext` de `SagaDbContext` fourni par MassTransit
   plutôt que du `DbContext` classique d'Entity Framework Core.
   Cette classe de base gère automatiquement la configuration nécessaire
   pour persister les états de Saga, notamment la gestion de la concurrence optimiste.

4. Surchargez la propriété abstraite `Configurations` pour y retourner
   via `yield return` chaque mapping de Saga déclaré dans votre projet.
   C'est le point d'entrée qui connecte votre `DbContext` à vos configurations de tables.
   Si vous ajoutez une nouvelle Saga, c'est ici que vous déclarerez son mapping.

5. Créez `OrderSagaStateMap` en héritant de `SagaClassMap<OrderSagaState>`.
   `SagaClassMap` est l'équivalent de `IEntityTypeConfiguration` d'EF Core
   spécialisé pour les Sagas : MassTransit y applique automatiquement
   la configuration de base (`CorrelationId` comme clé primaire, etc.).

6. Surchargez la méthode `Configure` pour préciser les contraintes des colonnes.
   Seules les propriétés nécessitant une configuration spécifique sont déclarées ici :
   `CurrentState` est limité à 64 caractères, `TransactionId` à 128
   et `FailureReason` à 500.

> Ne surchargez pas `CurrentState` avec plus de 64 caractères sans raison :
> les noms d'états MassTransit sont courts par convention.
> Une valeur trop grande gaspille de l'espace en base sans bénéfice.
{style="note"}

> Après avoir créé ce `DbContext`, pensez à générer une migration EF Core
> pour créer la table correspondante en base de données.
> La table sera nommée d'après votre `OrderSagaState` par convention.
{style="warning"}



```c#
using MassTransit;
using MassTransit.EntityFrameworkCoreIntegration;
using Microsoft.EntityFrameworkCore;
using ShopFlow.Orchestration.Sagas;

namespace ShopFlow.Orchestration.Data;

public class SagaDbContext : SagaDbContext
{
    public SagaDbContext(DbContextOptions<SagaDbContext> options)
        : base(options)
    {
    }

    protected override IEnumerable<ISagaClassMap> Configurations
    {
        get
        {
            yield return new OrderSagaStateMap();
        }
    }
}

public class OrderSagaStateMap : SagaClassMap<OrderSagaState>
{
    protected override void Configure(EntityTypeBuilder<OrderSagaState> entity, ModelBuilder model)
    {
        entity.Property(x => x.CurrentState).HasMaxLength(64);
        entity.Property(x => x.TransactionId).HasMaxLength(128);
        entity.Property(x => x.FailureReason).HasMaxLength(500);
    }
}
```

### 4.7 Configuration dans Program.cs

Configurez MassTransit avec la Saga dans `Program.cs`

1. Enregistrez le `SagaDbContext` avec `builder.Services.AddDbContext<SagaDbContext>(...)`.
   La Saga a besoin d'une base de données pour persister son état entre chaque transition.
   SQLite est utilisé ici pour sa simplicité en développement : aucune installation requise,
   la base est un simple fichier `saga.db` créé à la racine du projet.

2. Enregistrez la State Machine avec `x.AddSagaStateMachine<OrderSaga, OrderSagaState>()`.
   Les deux paramètres génériques représentent respectivement la machine à états
   et la classe d'état persistée. MassTransit a besoin des deux pour orchestrer
   les transitions et retrouver l'instance correspondante à chaque événement entrant.

3. Enchaînez `.EntityFrameworkRepository(r => { ... })` directement sur l'enregistrement de la Saga.
   C'est ici que vous indiquez à MassTransit comment persister les états :
   `r.ExistingDbContext<SagaDbContext>()` réutilise le contexte déclaré à l'étape précédente,
   et `r.UseSqlite()` configure le fournisseur de base de données correspondant.

> `ExistingDbContext` est essentiel : sans lui, MassTransit créerait son propre contexte
> indépendant, ce qui provoquerait des conflits avec celui enregistré dans le conteneur DI.
{style="warning"}

4. Conservez la configuration RabbitMQ avec `cfg.ConfigureEndpoints(context)`.
   Cette ligne crée automatiquement la queue dédiée à la Saga
   en plus des queues des autres consommateurs enregistrés.

5. Créez la base de données au démarrage avec `dbContext.Database.EnsureCreated()`
   dans un scope de services résolu manuellement.
   `EnsureCreated` crée le schéma si la base n'existe pas encore,
   sans passer par le système de migrations EF Core.

> `EnsureCreated` est adapté au développement et aux démonstrations.
> En production, préférez `dbContext.Database.Migrate()` pour appliquer
> les migrations de façon contrôlée et versionnée.
{style="warning"}

> Remarquez que l'ensemble de la configuration MassTransit — transport, Saga et repository —
> est déclaré dans un seul bloc `AddMassTransit`. C'est intentionnel :
> MassTransit a besoin de connaître tous ses composants ensemble pour les connecter correctement.
{style="note"}

```c#
using MassTransit;
using Microsoft.EntityFrameworkCore;
using ShopFlow.Orchestration.Data;
using ShopFlow.Orchestration.Sagas;

var builder = WebApplication.CreateBuilder(args);

// Configuration de la base de données pour la Saga
builder.Services.AddDbContext<SagaDbContext>(options =>
    options.UseSqlite("Data Source=saga.db"));

// Configuration de MassTransit avec la Saga
builder.Services.AddMassTransit(x =>
{
    // Enregistrer la State Machine
    x.AddSagaStateMachine<OrderSaga, OrderSagaState>()
        .EntityFrameworkRepository(r =>
        {
            r.ExistingDbContext<SagaDbContext>();
            r.UseSqlite();
        });

    x.UsingRabbitMq((context, cfg) =>
    {
        cfg.Host("localhost", "/", h =>
        {
            h.Username("guest");
            h.Password("guest");
        });

        // Configuration automatique des endpoints
        cfg.ConfigureEndpoints(context);
    });
});

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

// Créer la base de données au démarrage
using (var scope = app.Services.CreateScope())
{
    var dbContext = scope.ServiceProvider.GetRequiredService<SagaDbContext>();
    dbContext.Database.EnsureCreated();
}

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseAuthorization();
app.MapControllers();

app.Run();
```

### 4.8 Migration et initialisation de la base de données

Créez la base de données :

```bash
dotnet ef migrations add InitialCreate --project ShopFlow.Orchestration
dotnet ef database update --project ShopFlow.Orchestration
```

---

## Étape 5 - Implémentation du Payment Service Consumer (15 minutes)

### 5.1 Installation des packages dans Payment Service

```bash
cd ShopFlow.PaymentService
dotnet add package MassTransit
dotnet add package MassTransit.RabbitMQ
dotnet add reference ../ShopFlow.Contracts/ShopFlow.Contracts.csproj
```

### 5.2 Création du Consumer

Créez le dossier `Consumers` et ajoutez `PaymentRequestedConsumer.cs` :

1. Créez un dossier `Consumers` dans votre projet de payment service et placez-y ce fichier.
   Par convention, les consommateurs MassTransit sont regroupés dans un dossier dédié
   pour les distinguer des handlers MediatR et des autres services.

2. Ajoutez `using MassTransit;` et `using ShopFlow.Contracts.Events;`.
   MassTransit fournit `IConsumer<T>` et `ConsumeContext<T>`,
   et le projet de contrats partagés expose les événements à consommer et à publier.

3. Faites implémenter à `PaymentRequestedConsumer` l'interface `IConsumer<PaymentRequested>`.
   C'est le contrat MassTransit pour un consommateur : il déclare quel type de message
   cette classe est capable de traiter. MassTransit se charge de router automatiquement
   les messages `PaymentRequested` vers cette implémentation.

4. Injectez `IPublishEndpoint` dans le constructeur aux côtés de `ILogger`.
   Le consommateur doit publier un événement en retour selon le résultat du traitement :
   `PaymentCompleted` ou `PaymentFailed`. `IPublishEndpoint` est le même mécanisme
   que celui utilisé dans le Controller de commandes.

5. Implémentez la méthode `Consume(ConsumeContext<PaymentRequested> context)`.
   `ConsumeContext<T>` encapsule le message entrant et expose des métadonnées
   sur l'appel comme les headers, le `CorrelationId` ou les informations de retry.
   Accédez au message via `context.Message`.

6. Simulez un délai de traitement avec `await Task.Delay(TimeSpan.FromSeconds(2))`.
   Ce délai représente le temps qu'un vrai prestataire de paiement prendrait à répondre.
   Il permet également de valider que le timeout de la Saga fonctionne correctement.

7. Gérez le cas d'échec sur le montant en premier avec un `return` anticipé après la publication de `PaymentFailed`.
   Le `return` est essentiel : sans lui, l'exécution continuerait
   vers le bloc de succès malgré l'échec.

8. Ajoutez une simulation d'échec aléatoire à 10% avec `new Random().Next(100) < 10`.
   Ce mécanisme reproduit les erreurs intermittentes d'un vrai prestataire de paiement
   et permet de tester le comportement de la Saga face aux échecs imprévisibles.

9. En cas de succès, générez un `PaymentId` avec `Guid.NewGuid()` et un `TransactionId`
   horodaté suffixé des 8 premiers caractères du GUID.
   Ce format `TXN-{date}-{guid}` produit un identifiant lisible et unique,
   simulant le format retourné par un vrai prestataire.

10. Publiez `PaymentCompleted` ou `PaymentFailed` selon le résultat,
    en renseignant tous les champs définis dans les contrats partagés.
    C'est ces événements que la Saga consomme pour effectuer ses transitions d'état.

> Remarquez qu'il n'y a pas de `try/catch` dans ce consommateur.
> En cas d'exception non gérée, MassTransit intercepte l'erreur et applique
> automatiquement sa politique de retry avant de router le message vers une dead-letter queue.
{style="note"}

> `new Random()` instancié à chaque appel peut produire des séquences peu aléatoires
> en cas d'appels rapprochés. En production, utilisez `Random.Shared` disponible depuis .NET 6
> pour une instance thread-safe partagée.
{style="warning"}


```plantuml
@startuml

skinparam class {
    BackgroundColor #F8F9FA
    BorderColor #495057
    ArrowColor #495057
}
skinparam note {
    BackgroundColor #FFF9C4
    BorderColor #F9A825
}

class PaymentRequestedConsumer {
    - _logger : ILogger<PaymentRequestedConsumer>
    - _publishEndpoint : IPublishEndpoint
    --
    + PaymentRequestedConsumer(logger, publishEndpoint)
    --
    + Consume(context : ConsumeContext<PaymentRequested>) : Task
}

interface "IConsumer<PaymentRequested>" as IConsumer <<MassTransit>> {
    + Consume(context : ConsumeContext<PaymentRequested>) : Task
}

interface IPublishEndpoint <<MassTransit>> {
    + Publish(message) : Task
}

class PaymentRequested <<Event>> {
    + OrderId : Guid
    + Amount : decimal
    + PaymentMethod : string
}

class PaymentCompleted <<Event>> {
    + OrderId : Guid
    + PaymentId : Guid
    + Amount : decimal
    + TransactionId : string
    + CompletedAt : DateTime
}

class PaymentFailed <<Event>> {
    + OrderId : Guid
    + Reason : string
    + ErrorCode : string
    + FailedAt : DateTime
}

PaymentRequestedConsumer ..|> IConsumer
PaymentRequestedConsumer --> IPublishEndpoint : publie
PaymentRequestedConsumer ..> PaymentRequested : consomme
PaymentRequestedConsumer ..> PaymentCompleted : publie si succès
PaymentRequestedConsumer ..> PaymentFailed : publie si échec

note top of PaymentRequestedConsumer
  **Consumer MassTransit** du PaymentService.
  Abonné à l'événement **PaymentRequested** publié
  par la Saga OrderSaga.
  Simule un traitement de paiement et publie
  en retour soit **PaymentCompleted** soit **PaymentFailed**
  que la Saga consommera pour progresser.
end note

note left of PaymentRequestedConsumer::Consume
  Simule un délai de traitement de **2 secondes**
  (Task.Delay) avant toute décision.

  **Cas 1 — Échec métier** (Amount > 1000€)
  → LogWarning
  → Publie PaymentFailed
    ErrorCode = "AMOUNT_TOO_HIGH"
  → return immédiat

  **Cas 2 — Échec aléatoire** (10% de probabilité)
  → Simule une erreur de passerelle de paiement
  → LogWarning
  → Publie PaymentFailed
    ErrorCode = "GATEWAY_ERROR"
  → return immédiat

  **Cas 3 — Succès** (90% restants, Amount <= 1000€)
  → Génère PaymentId (Guid) et TransactionId
    format : "TXN-{yyyyMMddHHmmss}-{8 premiers chars Guid}"
  → LogInformation
  → Publie PaymentCompleted avec Amount et TransactionId

  ⚠ new Random() instancié dans la méthode :
  en production, injecter via DI ou utiliser
  Random.Shared (thread-safe depuis .NET 6).
end note

note left of PaymentFailed
  Deux codes d'erreur distincts :
  **AMOUNT_TOO_HIGH** → règle métier déterministe
  **GATEWAY_ERROR** → erreur technique aléatoire
  La Saga traite les deux identiquement
  (transition vers Cancelled).
end note

note left of PaymentCompleted
  TransactionId formaté pour être
  lisible et traceable :
  "TXN-20240315143022-a1b2c3d4"
  Combine timestamp UTC + début du Guid
  pour unicité et lisibilité des logs.
end note

@enduml
```

```c#
using MassTransit;
using ShopFlow.Contracts.Events;

namespace ShopFlow.PaymentService.Consumers;

public class PaymentRequestedConsumer : IConsumer<PaymentRequested>
{
    private readonly ILogger<PaymentRequestedConsumer> _logger;
    private readonly IPublishEndpoint _publishEndpoint;

    public PaymentRequestedConsumer(
        ILogger<PaymentRequestedConsumer> logger,
        IPublishEndpoint publishEndpoint)
    {
        _logger = logger;
        _publishEndpoint = publishEndpoint;
    }

    public async Task Consume(ConsumeContext<PaymentRequested> context)
    {
        var message = context.Message;
        
        _logger.LogInformation(
            "Processing payment for Order {OrderId}, Amount: {Amount:C}",
            message.OrderId,
            message.Amount);

        // Simuler un délai de traitement
        await Task.Delay(TimeSpan.FromSeconds(2));

        // Logique de simulation : échec si montant > 1000€
        if (message.Amount > 1000m)
        {
            _logger.LogWarning(
                "Payment failed for Order {OrderId}: Amount exceeds limit",
                message.OrderId);

            await _publishEndpoint.Publish(new PaymentFailed
            {
                OrderId = message.OrderId,
                Reason = "Amount exceeds payment limit of 1000€",
                ErrorCode = "AMOUNT_TOO_HIGH",
                FailedAt = DateTime.UtcNow
            });

            return;
        }

        // Simuler un échec aléatoire (10% de chance)
        var random = new Random();
        if (random.Next(100) < 10)
        {
            _logger.LogWarning(
                "Payment failed for Order {OrderId}: Random failure simulation",
                message.OrderId);

            await _publishEndpoint.Publish(new PaymentFailed
            {
                OrderId = message.OrderId,
                Reason = "Payment gateway temporary error",
                ErrorCode = "GATEWAY_ERROR",
                FailedAt = DateTime.UtcNow
            });

            return;
        }

        // Paiement réussi
        var paymentId = Guid.NewGuid();
        var transactionId = $"TXN-{DateTime.UtcNow:yyyyMMddHHmmss}-{paymentId.ToString()[..8]}";

        _logger.LogInformation(
            "Payment completed for Order {OrderId}, Transaction: {TransactionId}",
            message.OrderId,
            transactionId);

        await _publishEndpoint.Publish(new PaymentCompleted
        {
            OrderId = message.OrderId,
            PaymentId = paymentId,
            Amount = message.Amount,
            TransactionId = transactionId,
            CompletedAt = DateTime.UtcNow
        });
    }
}
```

### 5.3 Configuration dans Program.cs du Payment Service

1. Ajoutez `using ShopFlow.PaymentService.Consumers;` pour accéder à `PaymentRequestedConsumer`.

2. Enregistrez le consommateur avec `x.AddConsumer<PaymentRequestedConsumer>()`
   à l'intérieur du bloc `AddMassTransit`.
   Cette ligne rend le consommateur visible de MassTransit :
   sans elle, les messages `PaymentRequested` arriveraient dans la queue
   sans jamais être traités.

3. Conservez `cfg.ConfigureEndpoints(context)` après la configuration de l'hôte RabbitMQ.
   C'est cette ligne qui crée automatiquement la queue dédiée à `PaymentRequestedConsumer`
   et la connecte à l'exchange RabbitMQ correspondant.
   Le nom de la queue est dérivé du nom du consommateur par convention MassTransit.

> Comparez ce `Program.cs` avec celui du service d'orchestration :
> la structure `AddMassTransit` est identique, seul le contenu change.
> Le service d'orchestration enregistre une Saga avec `AddSagaStateMachine`,
> le payment service enregistre un consommateur simple avec `AddConsumer`.
> C'est la même mécanique appliquée à deux responsabilités différentes.
{style="note"}

> Si vous ajoutez de nouveaux consommateurs à ce service,
> déclarez-les avec autant de `x.AddConsumer<T>()` supplémentaires
> avant l'appel à `UsingRabbitMq`. `ConfigureEndpoints` créera automatiquement
> une queue dédiée pour chacun d'eux.
{style="tip"}



```c#
using MassTransit;
using ShopFlow.PaymentService.Consumers;

var builder = WebApplication.CreateBuilder(args);

// Configuration MassTransit avec le consumer
builder.Services.AddMassTransit(x =>
{
    // Enregistrer le consumer
    x.AddConsumer<PaymentRequestedConsumer>();

    x.UsingRabbitMq((context, cfg) =>
    {
        cfg.Host("localhost", "/", h =>
        {
            h.Username("guest");
            h.Password("guest");
        });

        // Configuration automatique des endpoints
        cfg.ConfigureEndpoints(context);
    });
});

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseAuthorization();
app.MapControllers();

app.Run();
```

### 5.4 Diagramme du flux de traitement du paiement

```mermaid
flowchart TD
    A[PaymentRequested arrive] --> B[Consumer démarre]
    B --> C[Simuler délai 2s]
    C --> D{Montant > 1000?}
    D -->|Oui| E[Publier PaymentFailed<br/>AMOUNT_TOO_HIGH]
    D -->|Non| F{Échec aléatoire<br/>10% chance?}
    F -->|Oui| G[Publier PaymentFailed<br/>GATEWAY_ERROR]
    F -->|Non| H[Générer PaymentId]
    H --> I[Générer TransactionId]
    I --> J[Publier PaymentCompleted]
    E --> K[Fin]
    G --> K
    J --> K
```

---

## Étape 6 - Tests et Validation (20 minutes)

### 6.1 Démarrage de tous les services

Ouvrez 3 terminaux et démarrez les services dans cet ordre :

Terminal 1 - Orchestration Service :

```bash
cd ShopFlow.Orchestration
dotnet run
```

Terminal 2 - Payment Service :

```bash
cd ShopFlow.PaymentService
dotnet run
```

Terminal 3 - Order Service :

```bash
cd ShopFlow.OrderService
dotnet run
```

### 6.2 Scénario 1 : Commande réussie (montant < 1000€)

Créez une commande avec un montant total < 1000€ :

```bash
curl -X POST http://localhost:5001/api/orders \
  -H "Content-Type: application/json" \
  -d '{
    "customerId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "items": [
      {
        "productId": "3fa85f64-5717-4562-b3fc-2c963f66afa7",
        "quantity": 2,
        "unitPrice": 49.99
      }
    ]
  }'
```

Observez les logs dans les 3 services :

Order Service :

```
Order 3fa85f64-5717-4562-b3fc-2c963f66afa6 created
OrderPlaced event published
```

Orchestration Service :

```
[SAGA] Order 3fa85f64-5717-4562-b3fc-2c963f66afa6 received, amount: €99.98
[SAGA] Transitioned to PaymentPending
[SAGA] Payment completed, transaction: TXN-20260202143025-a1b2c3d4
```

Payment Service :

```
Processing payment for Order 3fa85f64-5717-4562-b3fc-2c963f66afa6, Amount: €99.98
Payment completed, Transaction: TXN-20260202143025-a1b2c3d4
```

### 6.3 Scénario 2 : Commande échouée (montant > 1000€)

Créez une commande avec un montant > 1000€ :

```bash
curl -X POST http://localhost:5001/api/orders \
  -H "Content-Type: application/json" \
  -d '{
    "customerId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "items": [
      {
        "productId": "3fa85f64-5717-4562-b3fc-2c963f66afa7",
        "quantity": 10,
        "unitPrice": 150.00
      }
    ]
  }'
```

Observez les logs :

Orchestration Service :

```
[SAGA] Order ... received, amount: €1,500.00
[SAGA] Transitioned to PaymentPending
[SAGA] Payment failed, reason: Amount exceeds payment limit of 1000€
```

Payment Service :

```
Processing payment for Order ..., Amount: €1,500.00
Payment failed: Amount exceeds limit
```

### 6.4 Vérification dans RabbitMQ Management UI

Accédez à `http://localhost:15672` et vérifiez :

**Onglet Exchanges :**

- `ShopFlow.Contracts.Events:OrderPlaced`
- `ShopFlow.Contracts.Events:PaymentRequested`
- `ShopFlow.Contracts.Events:PaymentCompleted`
- `ShopFlow.Contracts.Events:PaymentFailed`
- `ShopFlow.Contracts.Events:OrderConfirmed`
- `ShopFlow.Contracts.Events:OrderCancelled`

**Onglet Queues :**

- Queue pour OrderSaga
- Queue pour PaymentRequestedConsumer

Cliquez sur une queue pour voir les messages en attente ou l'historique des messages.

### 6.5 Diagramme de vérification

```mermaid
graph TB
subgraph "Scénario Succès"
S1[Créer commande 99€] --> S2[OrderPlaced publié]
S2 --> S3[Saga: PaymentPending]
S3 --> S4[PaymentRequested publié]
S4 --> S5[Consumer traite]
S5 --> S6[PaymentCompleted publié]
S6 --> S7[Saga: Completed]
S7 --> S8[OrderConfirmed publié]
end

subgraph "Scénario Échec"
E1[Créer commande 1500€] --> E2[OrderPlaced publié]
E2 --> E3[Saga: PaymentPending]
E3 --> E4[PaymentRequested publié]
E4 --> E5[Consumer détecte montant]
E5 --> E6[PaymentFailed publié]
E6 --> E7[Saga: Cancelled]
E7 --> E8[OrderCancelled publié]
end
```

### 6.6 Vérification de la persistance de la Saga

Ouvrez la base de données SQLite de la Saga :

```bash
sqlite3 ShopFlow.Orchestration/saga.db
```

Requête pour voir l'état des Sagas :

```sql
SELECT CorrelationId,
       CurrentState,
       TotalAmount,
       TransactionId,
       FailureReason,
       CreatedAt
FROM OrderSagaState
ORDER BY CreatedAt DESC LIMIT 10;
```

Vous devriez voir les Sagas dans différents états : `Completed` ou `Cancelled`.

---

## Étape 7 - Tests avancés (15 minutes bonus)

### 7.1 Test du Timeout

Pour tester le timeout, modifiez temporairement le `PaymentRequestedConsumer` pour qu'il ne réponde jamais :

```c#
public async Task Consume(ConsumeContext<PaymentRequested> context)
{
    _logger.LogInformation("Received PaymentRequested, but simulating no response (timeout test)");
    
    // Ne rien faire - laisser le timeout se déclencher
    await Task.Delay(TimeSpan.FromMinutes(6));
}
```

Créez une commande et attendez 5 minutes. Vous devriez voir dans les logs de l'Orchestration Service :

```
[SAGA] Payment timeout for order ...
[SAGA] Transitioned to Cancelled
OrderCancelled published with reason: Payment timeout after 5 minutes
```

### 7.2 Test de résilience : redémarrage du Payment Service

1. Créez une commande
2. Arrêtez le Payment Service immédiatement (Ctrl+C)
3. Le message `PaymentRequested` reste dans la queue RabbitMQ
4. Redémarrez le Payment Service après 30 secondes
5. Le consumer reçoit le message et le traite normalement

Cela démontre le découplage temporel : la Saga a publié l'événement, mais le Payment Service n'a pas besoin d'être
disponible immédiatement.

### 7.3 Test d'idempotence

Pour tester l'idempotence, vous pouvez manuellement republier un événement `PaymentCompleted` avec le même OrderId
depuis la Management UI de RabbitMQ :

1. Allez dans l'onglet "Exchanges"
2. Cliquez sur l'exchange `ShopFlow.Contracts.Events:PaymentCompleted`
3. Publiez manuellement un message avec un OrderId existant

La Saga devrait ignorer le message dupliqué car elle est déjà dans l'état `Completed`.

---

## Diagrammes récapitulatifs

### Vue d'ensemble du système complet

```mermaid
graph TB
    subgraph "Client Layer"
        CLIENT[Client HTTP]
    end

    subgraph "Order Service"
        OAPI[Orders API]
        ODB[(Orders DB)]
    end

    subgraph "Orchestration Service"
        SAGA[Order Saga<br/>State Machine]
        SAGADB[(Saga State DB)]
    end

    subgraph "Payment Service"
        PCONS[PaymentRequested<br/>Consumer]
        PDB[(Payments DB)]
    end

    subgraph "Message Broker"
        RMQ[RabbitMQ]
    end

    CLIENT -->|POST /orders| OAPI
    OAPI -->|Store| ODB
    OAPI -->|Publish OrderPlaced| RMQ
    RMQ -->|Consume OrderPlaced| SAGA
    SAGA -->|Store state| SAGADB
    SAGA -->|Publish PaymentRequested| RMQ
    RMQ -->|Consume PaymentRequested| PCONS
    PCONS -->|Store payment| PDB
    PCONS -->|Publish PaymentCompleted/Failed| RMQ
    RMQ -->|Consume Payment events| SAGA
    SAGA -->|Publish OrderConfirmed/Cancelled| RMQ
    style SAGA fill: #ff9
    style RMQ fill: #f9f
```

### Cycle de vie complet d'une commande

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant O as Order Service
    participant R as RabbitMQ
    participant S as Saga
    participant P as Payment Service
    C ->> O: POST /orders
    activate O
    O ->> O: Créer Order (DB)
    O ->> R: Publish OrderPlaced
    O -->> C: 202 Accepted
    deactivate O
    R ->> S: Deliver OrderPlaced
    activate S
    S ->> S: Transition → PaymentPending
    S ->> S: Save State (DB)
    S ->> R: Publish PaymentRequested
    S ->> S: Schedule Timeout (5min)
    deactivate S
    R ->> P: Deliver PaymentRequested
    activate P
    P ->> P: Process Payment

    alt Payment Success
        P ->> R: Publish PaymentCompleted
        R ->> S: Deliver PaymentCompleted
        activate S
        S ->> S: Cancel Timeout
        S ->> S: Transition → Completed
        S ->> R: Publish OrderConfirmed
        deactivate S

    else Payment Failure
        P ->> R: Publish PaymentFailed
        R ->> S: Deliver PaymentFailed
        activate S
        S ->> S: Cancel Timeout
        S ->> S: Transition → Cancelled
        S ->> R: Publish OrderCancelled
        deactivate S
    end
    deactivate P
```

### Gestion des erreurs et compensations

```mermaid
flowchart TD
    A[OrderPlaced] --> B[Saga: PaymentPending]
    B --> C[Publish PaymentRequested]
    C --> D{Payment Service}
    D -->|Success| E[PaymentCompleted]
    D -->|Business Error| F[PaymentFailed]
    D -->|Timeout 5min| G[Timeout Event]
    E --> H[Saga: Completed]
    H --> I[Publish OrderConfirmed]
    I --> J[Fin Normale]
    F --> K[Saga: Cancelled]
    G --> K
    K --> L[Publish OrderCancelled]
    L --> M{Compensations}
    M -->|Si stock réservé| N[Libérer le stock]
    M -->|Si paiement prélevé| O[Rembourser]
    M --> P[Notifier le client]
    N --> Q[Fin avec Compensation]
    O --> Q
    P --> Q
    style K fill: #faa
    style H fill: #afa
```

---

## Points de vérification et troubleshooting

### Checklist de vérification

Après avoir complété le lab, vérifiez que :

- [ ] RabbitMQ est accessible sur `http://localhost:15672`
- [ ] Tous les exchanges sont créés automatiquement par MassTransit
- [ ] Les queues sont créées pour chaque consumer
- [ ] Les messages sont consommés (compteur "Ready" à 0)
- [ ] La base de données de la Saga contient les états persistés
- [ ] Les logs montrent les transitions d'état de la Saga
- [ ] Le scénario de succès fonctionne (montant < 1000€)
- [ ] Le scénario d'échec fonctionne (montant > 1000€)
- [ ] Les événements OrderConfirmed et OrderCancelled sont publiés

### Problèmes courants et solutions

**Problème 1 : Les messages restent dans la queue et ne sont pas consommés**

Solution :

```c#
// Vérifier que le consumer est bien enregistré
x.AddConsumer<PaymentRequestedConsumer>();

// Vérifier que ConfigureEndpoints est appelé
cfg.ConfigureEndpoints(context);
```

**Problème 2 : La Saga ne trouve pas l'instance existante**

Solution : Vérifier que le CorrelationId est bien propagé :

```c#
Event(() => PaymentCompleted, x => x.CorrelateById(ctx => ctx.Message.OrderId));
```

**Problème 3 : Erreur "Cannot find saga"**

Solution : Vérifier que la base de données de la Saga est créée :

```c#
// Dans Program.cs
using (var scope = app.Services.CreateScope())
{
    var dbContext = scope.ServiceProvider.GetRequiredService<SagaDbContext>();
    dbContext.Database.EnsureCreated();
}
```

**Problème 4 : Les timeouts ne fonctionnent pas**

Solution : Vérifier la configuration du scheduler :

```c#
Schedule(() => PaymentTimeout, x => x.PaymentTimeoutTokenId, s =>
{
    s.Delay = TimeSpan.FromMinutes(5);
    s.Received = r => r.CorrelateById(ctx => ctx.Message.OrderId);
});
```

### Commandes utiles pour le debugging

Vérifier les logs MassTransit avec plus de détails :

```c#
// Dans appsettings.json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "MassTransit": "Debug"
    }
  }
}
```

Nettoyer la base de données de la Saga :

```bash
rm ShopFlow.Orchestration/saga.db
dotnet ef database update --project ShopFlow.Orchestration
```

Purger toutes les queues dans RabbitMQ :

```bash
docker exec shopflow-rabbitmq rabbitmqctl purge_queue <queue-name>
```

---

## Validation de votre compréhension

---

### Quiz (20 questions)

#### Section A — MassTransit et Messaging Asynchrone

##### **Question 1**

Quelle est la différence fondamentale entre la communication synchrone du Lab 2 (Refit/gRPC) et la communication
asynchrone du Lab 3 ?

- a) La communication asynchrone est toujours plus rapide que la communication synchrone
- b) La communication asynchrone ne peut pas transporter autant de données que la synchrone
- c) En communication synchrone, l'appelant attend la réponse immédiatement ; en asynchrone, il publie un message et
  continue sans attendre — les services n'ont pas besoin d'être disponibles simultanément
- d) La communication asynchrone ne supporte pas les transactions

##### Réponse 1 {collapsible="true"}

> **Réponse : c**
>
> C'est la distinction clé : avec Refit ou gRPC (Lab 2), l'Order Service attendait la réponse du Product Service avant
> de continuer — si ce dernier était indisponible, l'appel échouait. Avec MassTransit et RabbitMQ, l'Order Service publie
`OrderPlaced` et retourne immédiatement `202 Accepted`. Le Payment Service peut être arrêté et redémarré sans perdre le
> message, qui attend dans la queue.

---

##### **Question 2**

À quoi sert `IPublishEndpoint` dans l'Order Service ?

- a) À publier un événement sur le bus de messages sans connaître ses consommateurs — MassTransit se charge de router le
  message vers toutes les queues abonnées
- b) À appeler directement le Payment Service via HTTP
- c) À sauvegarder l'événement dans la base de données locale avant envoi
- d) À définir le schéma des messages échangés entre services

##### Réponse 2 {collapsible="true"}

> **Réponse : a**
>
> `IPublishEndpoint.Publish<T>()` envoie le message sur l'exchange RabbitMQ correspondant au type `T`. L'Order Service
> ne sait pas qui consomme `OrderPlaced` — c'est le contrat de découplage. MassTransit crée automatiquement l'exchange et
> route les messages vers toutes les queues des consommateurs abonnés, présents ou futurs.

---

##### **Question 3**

Pourquoi l'Order Controller retourne-t-il `202 Accepted` et non `201 Created` après création d'une commande ?

- a) Parce que la commande est créée en base de données avant la publication, donc c'est déjà un `201`
- b) Pour indiquer que le client doit réessayer sa requête après un délai
- c) Parce que la spécification REST impose le `202` pour tous les endpoints POST
- d) Parce que le traitement complet (paiement, confirmation) n'est pas encore terminé — la commande est reçue mais son
  cycle de vie se poursuit de façon asynchrone

##### Réponse 3 {collapsible="true"}

> **Réponse : d**
>
> `202 Accepted` signifie sémantiquement "votre requête a été acceptée mais le traitement est en cours". La commande est
> bien persistée en base de données, mais son statut final (`Confirmed` ou `Cancelled`) dépend du résultat du paiement
> asynchrone. Retourner `201 Created` suggèrerait que le processus est terminé, ce qui serait inexact.

---

##### **Question 4**

Que se passe-t-il dans RabbitMQ si le Payment Service est arrêté au moment où la Saga publie `PaymentRequested` ?

- a) MassTransit lève une exception et annule automatiquement la commande
- b) Le message est stocké dans la queue de la RabbitMQ et sera consommé dès que le Payment Service redémarre, sans
  perte de données
- c) Le message est perdu car RabbitMQ ne persiste pas les messages par défaut
- d) MassTransit retente l'envoi toutes les secondes jusqu'à l'expiration d'un timeout de 30 secondes

##### Réponse 4 {collapsible="true"}

> **Réponse : b**
>
> C'est l'un des avantages fondamentaux du messaging asynchrone : le découplage temporel. RabbitMQ persiste les messages
> dans les queues (durables). Quand le Payment Service redémarre, MassTransit se reconnecte et consomme les messages en
> attente. Le test de résilience du lab (section 7.2) démontre exactement ce comportement.

---

##### **Question 5**

Dans le `PaymentRequestedConsumer`, pourquoi appelle-t-on `context.Message` plutôt que d'injecter le message
directement ?

- a) Pour des raisons de performance : `context.Message` est mis en cache par MassTransit
- b) Parce que l'injection directe n'est pas supportée dans les consumers MassTransit
- c) Le `ConsumeContext<T>` encapsule le message et fournit également des métadonnées (MessageId, CorrelationId,
  headers) et des méthodes utilitaires (`Publish`, `Send`, `RespondAsync`) que l'on ne peut pas obtenir avec un simple
  `T`
- d) Pour permettre la désérialisation lazy du message depuis RabbitMQ

##### Réponse 5 {collapsible="true"}

> **Réponse : c**
>
> `ConsumeContext<PaymentRequested>` est bien plus qu'un simple wrapper. Il expose `context.Message` pour le payload,
> mais aussi `context.CorrelationId`, `context.Headers`, et des méthodes comme `context.Publish()` pour republier depuis
> l'intérieur du consumer. Cette richesse contextuelle est indispensable pour le tracing et la propagation du contexte
> dans un système distribué.

---

#### Section B — Contrats et Événements

##### **Question 6**

Pourquoi les événements comme `OrderPlaced` ou `PaymentCompleted` sont-ils définis dans un projet `ShopFlow.Contracts`
séparé ?

- a) Pour que chaque service partage le même contrat de message sans dupliquer les définitions, garantissant que
  producteurs et consommateurs parlent le même langage
- b) Parce que MassTransit impose que les contrats soient dans un projet distinct
- c) Pour améliorer les performances de sérialisation
- d) Pour éviter les conflits de namespace entre les projets

##### Réponse 6 {collapsible="true"}

> **Réponse : a**
>
> Le projet `ShopFlow.Contracts` est le point de vérité partagé. Sans lui, chaque service définirait sa propre version
> de `OrderPlaced`, risquant des désynchronisations silencieuses. En référençant le même projet, si on ajoute un champ à
`OrderPlaced`, la compilation échoue immédiatement dans tous les projets non mis à jour — exactement comme le `.proto`
> en gRPC, mais pour le messaging asynchrone.

---

##### **Question 7**

Pourquoi les événements du projet Contracts utilisent-ils des `record` avec des propriétés `init` plutôt que des `class`
avec des setters ?

- a) Parce que MassTransit ne sait pas désérialiser les classes avec des setters
- b) Parce que les `record` sont plus légers en mémoire que les `class` pour les messages réseau
- c) RabbitMQ impose le format `record` pour la sérialisation JSON
- d) Pour garantir l'immutabilité des messages — un événement représente un fait passé qui ne doit pas être modifié
  après création, et l'égalité par valeur simplifie les tests

##### Réponse 7 {collapsible="true"}

> **Réponse : d**
>
> Un événement de domaine est un fait immuable : "la commande a été passée à telle heure avec tel montant". Utiliser
`record` avec `init` empêche toute modification après création, ce qui est correct sémantiquement. L'égalité par valeur
> des `record` facilite aussi les assertions dans les tests unitaires : `Assert.Equal(expectedEvent, actualEvent)` compare
> les données, pas les références.

---

##### **Question 8**

Quelle est la différence entre publier `OrderPlaced` depuis l'Order Service et publier `PaymentRequested` depuis la
Saga ?

- a) Les deux publications sont identiques — la Saga et le contrôleur utilisent exactement la même API MassTransit
- b) L'Order Service publie un événement métier (quelque chose qui s'est passé) ; la Saga publie une commande de
  traitement (une demande à exécuter) — la distinction est sémantique même si l'API MassTransit est similaire
- c) La Saga doit utiliser `ISendEndpoint` tandis que le contrôleur utilise `IPublishEndpoint`
- d) La Saga ne peut pas publier de messages, elle ne fait que réagir aux événements entrants

##### Réponse 8 {collapsible="true"}

> **Réponse : b**
>
> `OrderPlaced` est un événement ("quelque chose s'est produit, qui le veut ?"). `PaymentRequested` est sémantiquement
> une commande adressée au Payment Service ("traite ce paiement"). Dans ce lab, les deux utilisent `Publish` /
`PublishAsync`, mais en production on pourrait envisager `Send` pour `PaymentRequested` afin d'adresser directement une
> queue spécifique. La nuance DDD entre Event et Command reste importante même dans le messaging.

---

#### Section C — Saga Pattern et State Machine

##### **Question 9**

Qu'est-ce qu'une Saga d'orchestration et en quoi diffère-t-elle d'une Saga de chorégraphie ?

- a) Une Saga d'orchestration est plus rapide car elle utilise un seul service
- b) Une Saga de chorégraphie nécessite MassTransit, une Saga d'orchestration non
- c) Dans une Saga d'orchestration, un coordinateur central (la State Machine) dirige le flux et décide des actions
  suivantes ; dans une chorégraphie, chaque service réagit aux événements et décide lui-même de la suite, sans
  coordinateur
- d) La chorégraphie persiste l'état en base de données, l'orchestration non

##### Réponse 9 {collapsible="true"}

> **Réponse : c**
>
> L'orchestration centralise la logique du flux dans la Saga — si le flux change, on ne modifie qu'un seul endroit. La
> chorégraphie distribue cette logique dans chaque service (Order Service écoute `PaymentCompleted`, Payment Service
> écoute `OrderPlaced`, etc.) — plus découplée mais plus difficile à déboguer quand le flux est complexe. Ce lab
> implémente l'orchestration via `MassTransitStateMachine<OrderSagaState>`.

---

##### **Question 10**

Quel est le rôle du `CorrelationId` dans la Saga ?

- a) Un identifiant unique pour chaque instance de la Saga, permettant à MassTransit de retrouver et mettre à jour la
  bonne instance d'état lors de la réception d'un événement comme `PaymentCompleted`
- b) Un identifiant aléatoire généré par RabbitMQ pour chaque message
- c) L'identifiant de la queue RabbitMQ sur laquelle les messages sont routés
- d) Le numéro de version du contrat de message pour gérer la compatibilité

##### Réponse 10 {collapsible="true"}

> **Réponse : a**
>
> La Saga gère potentiellement des milliers d'instances simultanées (`OrderSagaState`), une par commande. Quand
`PaymentCompleted` arrive avec `OrderId = X`, MassTransit utilise
`Event(() => PaymentCompleted, x => x.CorrelateById(ctx => ctx.Message.OrderId))` pour retrouver l'instance de Saga dont
> le `CorrelationId == X` en base de données, et lui applique la transition d'état appropriée.

---

##### **Question 11**

Que se passe-t-il si la Saga reçoit un `PaymentCompleted` dont l'`OrderId` ne correspond à aucune instance en base de
données ?

- a) MassTransit crée automatiquement une nouvelle instance de Saga pour cet `OrderId`
- b) MassTransit lève une exception fatale qui arrête le service d'orchestration
- c) Le message est ignoré silencieusement par RabbitMQ
- d) MassTransit déplace le message dans la dead-letter queue par défaut, car aucune instance de Saga ne peut le traiter
  dans l'état `Initially` (qui attend `OrderPlaced`, pas `PaymentCompleted`)

##### Réponse 11 {collapsible="true"}

> **Réponse : d**
>
> Seul le bloc `Initially(When(OrderPlaced)...)` peut créer une nouvelle instance de Saga. Si `PaymentCompleted` arrive
> sans instance existante (message en retard, doublon après nettoyage de DB), MassTransit ne sait pas comment le traiter
> et le route vers la dead-letter queue. Ce comportement est configurable — on peut ignorer ces messages avec
`.Ignore(PaymentCompleted)` dans le bloc `Initially`.

---

##### **Question 12**

Pourquoi persiste-t-on l'état de la Saga en base de données (SQLite via EF Core) plutôt qu'en mémoire ?

- b) Pour permettre la reprise après crash — si l'Orchestration Service redémarre alors qu'une Saga est en état
  `PaymentPending`, elle retrouve son état en base de données et peut continuer à recevoir `PaymentCompleted` ou
  `PaymentFailed` normalement
- a) Parce que MassTransit impose obligatoirement une base de données pour fonctionner
- c) Pour améliorer les performances en évitant de recalculer l'état à chaque événement
- d) Parce que SQLite est plus rapide que la mémoire pour les lectures fréquentes

##### Réponse 12 {collapsible="true"}

> **Réponse : b**
>
> Si l'état est en mémoire, un redémarrage perd toutes les Sagas en cours. En persistant dans SQLite via
`MassTransit.EntityFrameworkCore`, chaque transition d'état est sauvegardée (`CurrentState`, `PaymentId`,
`FailureReason`, etc.). Un redémarrage ne perd rien — les événements en attente dans RabbitMQ seront appliqués sur les
> instances retrouvées en base. C'est la garantie de durabilité du système.

---

##### **Question 13**

À quoi sert le `Schedule` `PaymentTimeout` dans la Saga et que se passe-t-il lorsqu'il se déclenche ?

- a) Il limite le nombre de retries du Payment Service à 5 tentatives en 5 minutes
- b) Il log automatiquement un warning après 5 minutes d'attente sans réponse
- c) Il programme un événement différé `PaymentTimeoutExpired` qui sera déclenché par MassTransit après 5 minutes si
  aucun `PaymentCompleted` ou `PaymentFailed` n'est reçu ; la Saga transite alors vers `Cancelled` et publie
  `OrderCancelled`
- d) Il définit le délai de retry automatique de MassTransit en cas d'erreur dans le consumer

##### Réponse 13 {collapsible="true"}

> **Réponse : c**
>
> Le `Schedule` est un mécanisme de timeout intelligent : quand la Saga transite en `PaymentPending`, elle programme
> l'envoi de `PaymentTimeoutExpired` après 5 minutes via `Schedule(PaymentTimeout, ...)`. Si `PaymentCompleted` ou
`PaymentFailed` arrive avant, la Saga appelle `Unschedule(PaymentTimeout)` pour annuler le timer. Sinon, le timeout se
> déclenche, force la transition vers `Cancelled` et publie `OrderCancelled` avec la raison
`"Payment timeout after 5 minutes"`.

---

#### Section D — Résilience et Cas Limites

##### **Question 14**

Dans le `PaymentRequestedConsumer`, un échec aléatoire de 10% est simulé. Que fait MassTransit par défaut si le consumer
lève une exception non attrapée ?

- a) MassTransit retente automatiquement la livraison du message selon une politique de retry configurable, avant de
  déplacer le message en dead-letter queue après épuisement des retries
- b) Le message est perdu définitivement
- c) MassTransit arrête le consumer jusqu'à redémarrage manuel du service
- d) RabbitMQ retente la livraison toutes les secondes pendant 1 heure

##### Réponse 14 {collapsible="true"}

> **Réponse : a**
>
> MassTransit configure par défaut une politique de retry (3 tentatives avec backoff exponentiel). Si toutes les
> tentatives échouent, le message est déplacé vers une dead-letter queue (nommée `<queue-name>_error` par convention
> MassTransit). Ce comportement est configurable via `UseMessageRetry(r => r.Intervals(1000, 2000, 5000))` dans la
> configuration du bus. La dead-letter queue permet d'inspecter et rejouer les messages échoués manuellement.

---

##### **Question 15**

Qu'est-ce que le test d'idempotence (section 7.3) cherche à valider ?

- a) Que la Saga peut traiter un volume élevé de messages simultanément sans dégradation de performance
- b) Que le système fonctionne correctement même si RabbitMQ redémarre en cours de traitement
- c) Que le timeout de 5 minutes se déclenche correctement en cas d'absence de réponse
- d) Que recevoir deux fois le même événement `PaymentCompleted` pour une commande déjà `Completed` ne corrompt pas
  l'état — la Saga ignore le doublon car elle n'est plus dans un état où elle peut traiter cet événement

##### Réponse 15 {collapsible="true"}

> **Réponse : d**
>
> L'idempotence garantit que traiter un message deux fois produit le même résultat que le traiter une fois. Une Saga
> dans l'état `Completed` n'a pas de clause `When(PaymentCompleted)` dans son bloc `During(Completed, ...)`, donc
> MassTransit ignore le message ou le route en dead-letter. C'est crucial dans un système distribué où les messages
> peuvent être livrés plus d'une fois (at-least-once delivery).

---

##### **Question 16**

Quelle est la différence entre l'état `Cancelled` et l'appel à `Finalize()` dans la Saga ?

- b) `Cancelled` est un état métier (la commande a été annulée) ; `Finalize()` est une instruction MassTransit qui
  marque l'instance de Saga comme terminée — `SetCompletedWhenFinalized()` supprime alors l'enregistrement de la base de
  données pour libérer de l'espace
- a) `Finalize()` annule tous les messages en attente dans la queue RabbitMQ liés à cet `OrderId`
- c) `Cancelled` et `Finalize()` sont deux façons identiques d'arrêter une Saga
- d) `Finalize()` déclenche automatiquement les compensations (remboursement, libération de stock)

##### Réponse 16 {collapsible="true"}

> **Réponse : b**
>
> `Cancelled` est un état de la state machine que l'on peut interroger et logger. `Finalize()` est une instruction qui
> indique à MassTransit que cette instance de Saga n'a plus de travail à faire. Couplé à `SetCompletedWhenFinalized()`,
> l'enregistrement dans `SagaDbContext` est supprimé automatiquement, évitant l'accumulation d'entrées terminées dans la
> base de données.

---

#### Section E — Architecture et Mise en Pratique

##### **Question 17**

Un étudiant décide de ne pas créer de projet `ShopFlow.Contracts` et de dupliquer les événements (`OrderPlaced`,
`PaymentCompleted`) dans chaque service. Quel problème concret cela cause-t-il ?

- a) MassTransit ne peut pas router les messages si les classes sont dans des namespaces différents — les exchanges
  RabbitMQ ne se matchent plus, et les messages ne sont jamais consommés
- b) Les performances de sérialisation JSON sont dégradées par les namespaces différents
- c) RabbitMQ refuse les messages dont le type n'est pas enregistré dans un projet central
- d) Il n'y a aucun problème, la duplication est une pratique courante en microservices

##### Réponse 17 {collapsible="true"}

> **Réponse : a**
>
> MassTransit construit le nom de l'exchange RabbitMQ à partir du nom complet du type (`Namespace.TypeName`). Si l'Order
> Service publie `ShopFlow.OrderService.Events.OrderPlaced` et que la Saga consomme
`ShopFlow.OtherNamespace.Events.OrderPlaced`, les deux exchanges sont différents — les messages ne transitent jamais
> vers le bon consumer. C'est un bug silencieux et difficile à détecter. Le projet `ShopFlow.Contracts` impose un
> namespace unique et partagé.

---

##### **Question 18**

Pourquoi le lab utilise-t-il `docker-compose` pour RabbitMQ plutôt que d'installer RabbitMQ directement sur la machine ?

- d) Pour reproduire un environnement identique sur toutes les machines de développement, éviter les conflits avec
  d'autres services locaux, et pouvoir nettoyer complètement l'environnement avec `docker-compose down -v` sans laisser
  de traces sur le système hôte
- a) Parce que RabbitMQ n'est disponible que sur Docker et n'a pas d'installeur Windows/macOS natif
- b) Pour des raisons de sécurité : Docker isole RabbitMQ du reste du système
- c) Parce que MassTransit ne peut se connecter qu'à un RabbitMQ Docker

##### Réponse 18 {collapsible="true"}

> **Réponse : d**
>
> Docker Compose résout le problème classique du "ça marche sur ma machine" : le fichier `docker-compose.yml` dans le
> dépôt garantit que tous les développeurs utilisent exactement la même version de RabbitMQ avec la même configuration.
`docker-compose down -v` nettoie complètement la queue, les exchanges et les messages — idéal pour recommencer un lab
> proprement. En production, on utiliserait un cluster RabbitMQ managé (ex: CloudAMQP, AWS MQ).

---

##### **Question 19**

Dans le flux complet du lab, qu'est-ce qui garantit que la Saga ne perd pas l'`OrderId` entre la réception de
`OrderPlaced` et la réception ultérieure de `PaymentCompleted` ?

- a) Le `CorrelationId` de `OrderSagaState` est égal à l'`OrderId` et est persisté en base de données dès la transition
  initiale — MassTransit retrouve l'instance via ce champ lors de chaque événement corrélé suivant
- b) MassTransit stocke automatiquement l'`OrderId` dans les headers RabbitMQ de tous les messages suivants
- c) La Saga conserve l'`OrderId` dans une variable statique partagée entre toutes les instances
- d) L'`OrderId` est re-envoyé dans chaque message du flux grâce à la propagation automatique de MassTransit

##### Réponse 19 {collapsible="true"}

> **Réponse : a**
>
> Quand `OrderPlaced` arrive, la Saga crée une nouvelle `OrderSagaState` avec `CorrelationId = OrderId` et la persiste
> en SQLite. Quand `PaymentCompleted` arrive avec `OrderId = X`, MassTransit exécute la requête
`SELECT * FROM OrderSagaState WHERE CorrelationId = X` et charge l'instance correspondante. C'est la combinaison
`CorrelateById` + persistance EF Core qui assure la continuité d'état entre deux événements potentiellement espacés de
> plusieurs secondes.

---

##### **Question 20**

Quelle amélioration architecturale permettrait de garantir qu'un événement publié dans RabbitMQ et une écriture en base
de données locale sont toujours cohérents, même en cas de crash entre les deux opérations ?

- a) Augmenter le timeout de la transaction EF Core pour laisser plus de temps à la publication RabbitMQ
- b) L'Outbox Pattern : persister le message à publier dans la même transaction que l'écriture en base de données, puis
  le publier sur RabbitMQ dans un processus séparé — si l'application crashe après la transaction DB mais avant la
  publication, le message est rejoué depuis l'outbox au redémarrage
- c) Utiliser `Task.WhenAll` pour exécuter la sauvegarde DB et la publication RabbitMQ en parallèle
- d) Configurer un retry automatique sur la publication MassTransit en cas d'échec réseau

##### Réponse 20 {collapsible="true"}

> **Réponse : b**
>
> L'Outbox Pattern est la solution classique au problème de la double écriture distribuée. Dans le lab, l'Order Service
> fait `_context.SaveChangesAsync()` puis `_publishEndpoint.Publish(...)` — si le crash survient entre les deux, la
> commande est en base de données mais `OrderPlaced` n'est jamais publié, la Saga ne démarre jamais. Avec l'Outbox, le
> message est stocké dans une table `OutboxMessages` dans la même transaction DB, puis un worker le publie sur RabbitMQ de
> façon garantie. MassTransit supporte ce pattern nativement via `UseInboxOutbox()`.

---

### Exercices de modification (5 exercices)

> **Consigne :** Pour chaque exercice, l'étudiant indique les fichiers modifiés et justifie ses choix d'implémentation.

---

#### Exercice 1 — Ajouter un nouvel événement `OrderShipped` dans les Contracts

**Énoncé**
Le flux actuel se termine à `OrderConfirmed`. Ajouter un événement `OrderShipped` dans `ShopFlow.Contracts` avec les
propriétés `OrderId`, `TrackingNumber` (string) et `ShippedAt` (DateTime). Faire évoluer la Saga pour qu'elle passe de
l'état `Completed` à un nouvel état `Shipped` lors de la réception de cet événement, puis se finalise.

---

##### Correction 1 {collapsible="true"}

> **Fichier à créer : `ShopFlow.Contracts/Events/OrderShipped.cs`**

```c#
namespace ShopFlow.Contracts.Events;

public record OrderShipped
{
    public Guid OrderId { get; init; }
    public string TrackingNumber { get; init; } = string.Empty;
    public DateTime ShippedAt { get; init; }
}
```

> **Fichier à modifier : `ShopFlow.Orchestration/Sagas/OrderSaga.cs`**

```c#
// 1. Déclarer le nouvel état
public State Shipped { get; private set; } = null!;

// 2. Déclarer le nouvel événement
public Event<OrderShipped> OrderShipped { get; private set; } = null!;

// 3. Dans le constructeur, configurer la corrélation
Event(() => OrderShipped, x => x.CorrelateById(ctx => ctx.Message.OrderId));

// 4. Ajouter la transition depuis Completed
During(Completed,
    When(OrderShipped)
        .Then(context =>
        {
            context.Saga.UpdatedAt = DateTime.UtcNow;
            Console.WriteLine($"[SAGA] Order {context.Saga.CorrelationId} shipped, " +
                             $"tracking: {context.Message.TrackingNumber}");
        })
        .TransitionTo(Shipped)
        .Finalize()
);
```

> **Pourquoi ajouter l'événement dans `ShopFlow.Contracts` ?** Parce que c'est le contrat partagé entre le service qui
> publie `OrderShipped` (un futur Shipping Service) et la Saga qui le consomme. Sans ce projet central, les deux services
> définiraient des types différents et RabbitMQ ne router ait pas les messages correctement.

---

#### Exercice 2 — Ajouter une compensation dans la Saga lors d'un `PaymentFailed`

**Énoncé**
Actuellement, quand le paiement échoue, la Saga transite en `Cancelled` et publie `OrderCancelled` mais ne publie pas
d'événement de libération de stock. Ajouter un événement `StockReleaseRequested` dans les Contracts et faire en sorte
que la Saga le publie **en plus** de `OrderCancelled` lors d'un `PaymentFailed`. Implémenter un consumer
`StockReleaseRequestedConsumer` dans le Product Service qui logue la libération.

---

##### Correction 2 {collapsible="true"}

> **Fichier à créer : `ShopFlow.Contracts/Events/StockReleaseRequested.cs`**

```c#
namespace ShopFlow.Contracts.Events;

public record StockReleaseRequested
{
    public Guid OrderId { get; init; }
    public List<OrderItem> Items { get; init; } = new();
    public string Reason { get; init; } = string.Empty;
    public DateTime RequestedAt { get; init; }
}
```

> **Modification dans `OrderSagaState.cs`** — stocker les items pour la compensation :

```c#
// Ajouter la propriété pour stocker les items lors de OrderPlaced
public string ItemsJson { get; set; } = string.Empty; // sérialisé en JSON
```

> **Modification dans `OrderSaga.cs`** — publier la compensation lors de `PaymentFailed` :

```c#
During(PaymentPending,
    When(PaymentFailed)
        .Unschedule(PaymentTimeout)
        .Then(context =>
        {
            context.Saga.FailureReason = context.Message.Reason;
            context.Saga.UpdatedAt = DateTime.UtcNow;
        })
        // Compensation : libérer le stock
        .PublishAsync(context => context.Init<StockReleaseRequested>(new
        {
            OrderId = context.Saga.CorrelationId,
            Reason = $"Payment failed: {context.Message.Reason}",
            RequestedAt = DateTime.UtcNow
        }))
        // Événement métier : annuler la commande
        .PublishAsync(context => context.Init<OrderCancelled>(new
        {
            OrderId = context.Saga.CorrelationId,
            Reason = context.Message.Reason,
            CancelledAt = DateTime.UtcNow
        }))
        .TransitionTo(Cancelled)
        .Finalize()
);
```

> **Fichier à créer : `ShopFlow.ProductService/Consumers/StockReleaseRequestedConsumer.cs`**

```c#
using MassTransit;
using ShopFlow.Contracts.Events;

public class StockReleaseRequestedConsumer : IConsumer<StockReleaseRequested>
{
    private readonly ILogger<StockReleaseRequestedConsumer> _logger;

    public StockReleaseRequestedConsumer(ILogger<StockReleaseRequestedConsumer> logger)
        => _logger = logger;

    public async Task Consume(ConsumeContext<StockReleaseRequested> context)
    {
        _logger.LogInformation(
            "Releasing stock for cancelled order {OrderId}. Reason: {Reason}",
            context.Message.OrderId,
            context.Message.Reason);

        // En production : mettre à jour les quantités en base de données
        await Task.CompletedTask;
    }
}
```

> **Ne pas oublier** d'enregistrer le consumer dans le `Program.cs` du Product Service :

```c#
x.AddConsumer<StockReleaseRequestedConsumer>();
```

---

#### Exercice 3 — Exposer un endpoint API pour consulter l'état d'une Saga

**Énoncé**
Ajouter un endpoint `GET /api/orders/{orderId}/status` dans le service d'orchestration qui interroge la base de données
SQLite et retourne le `CurrentState`, le `TotalAmount` et le `TransactionId` de la Saga correspondante. Retourner 404 si
aucune Saga n'existe pour cet `OrderId`.

---

##### Correction 3 {collapsible="true"}

> **Fichier à créer : `ShopFlow.Orchestration/Controllers/SagaStatusController.cs`**

```c#
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using ShopFlow.Orchestration.Data;

[ApiController]
[Route("api/orders")]
public class SagaStatusController : ControllerBase
{
    private readonly SagaDbContext _dbContext;
    private readonly ILogger<SagaStatusController> _logger;

    public SagaStatusController(SagaDbContext dbContext, ILogger<SagaStatusController> logger)
    {
        _dbContext = dbContext;
        _logger = logger;
    }

    [HttpGet("{orderId:guid}/status")]
    public async Task<IActionResult> GetOrderStatus(Guid orderId)
    {
        _logger.LogInformation("Querying saga status for order {OrderId}", orderId);

        var saga = await _dbContext.Set<OrderSagaState>()
            .FirstOrDefaultAsync(s => s.CorrelationId == orderId);

        if (saga == null)
            return NotFound(new { message = $"No saga found for order {orderId}" });

        return Ok(new
        {
            orderId = saga.CorrelationId,
            currentState = saga.CurrentState,
            totalAmount = saga.TotalAmount,
            transactionId = saga.TransactionId,
            failureReason = saga.FailureReason,
            createdAt = saga.CreatedAt,
            updatedAt = saga.UpdatedAt
        });
    }
}
```

> **Remarque architecturale :** Interroger directement le `SagaDbContext` depuis un contrôleur est acceptable dans un
> lab. En production, on appliquerait le CQRS — une `GetSagaStatusQuery` avec son handler passerait par le pipeline
> MediatR, permettant l'ajout de caching, logging et validation transversaux. La base de données de la Saga est souvent
> considérée comme un détail d'implémentation interne : en production on exposerait un read model dédié plutôt que l'état
> brut de la Saga.

---

#### Exercice 4 — Ajouter une politique de retry dans le `PaymentRequestedConsumer`

**Énoncé**
Actuellement, si le consumer lève une exception non gérée, MassTransit utilise la politique de retry par défaut.
Configurer explicitement une politique de retry pour le consumer `PaymentRequestedConsumer` : 3 tentatives avec des
intervalles de 1s, 2s, 5s. Après épuisement des retries, logger un message d'erreur indiquant que le message sera
déplacé en dead-letter queue.

---

##### Correction 4 {collapsible="true"}

> **Fichier à modifier : `ShopFlow.PaymentService/Program.cs`**

```c#
builder.Services.AddMassTransit(x =>
{
    x.AddConsumer<PaymentRequestedConsumer>();

    x.UsingRabbitMq((context, cfg) =>
    {
        cfg.Host("localhost", "/", h =>
        {
            h.Username("guest");
            h.Password("guest");
        });

        // Politique de retry spécifique pour PaymentRequestedConsumer
        cfg.ReceiveEndpoint("payment-requested", e =>
        {
            e.UseMessageRetry(r =>
            {
                r.Intervals(
                    TimeSpan.FromSeconds(1),
                    TimeSpan.FromSeconds(2),
                    TimeSpan.FromSeconds(5));

                // Logger avant chaque retry
                r.Handle<Exception>(ex =>
                {
                    Console.WriteLine($"[RETRY] Payment processing failed: {ex.Message}. Retrying...");
                    return true; // Retenter pour toutes les exceptions
                });
            });

            e.ConfigureConsumer<PaymentRequestedConsumer>(context);
        });
    });
});
```

> **Pourquoi configurer le retry au niveau du `ReceiveEndpoint` et non dans le consumer ?** Le consumer contient la
> logique métier, pas les préoccupations de résilience. Configurer le retry dans `Program.cs` suit le même principe que le
`ValidationBehavior` du Lab 2 : les cross-cutting concerns (résilience, logging, retry) s'appliquent en dehors du code
> métier. Si la politique de retry change, on modifie la configuration sans toucher au consumer.

---

#### Exercice 5 — Ajouter un `NotificationConsumer` qui réagit à `OrderConfirmed`

**Énoncé**
Créer un nouveau projet `ShopFlow.NotificationService` avec un consumer `OrderConfirmedConsumer` qui écoute l'événement
`OrderConfirmed`. Le consumer doit simuler l'envoi d'un email en loguant :
`"Email sent to customer {CustomerId} for confirmed order {OrderId}"`. Pour récupérer le `CustomerId`, il faudra
enrichir l'événement `OrderConfirmed` dans les Contracts avec cette propriété.

---

##### Correction 5 {collapsible="true"}

> **Étape 1 — Enrichir `ShopFlow.Contracts/Events/OrderConfirmed.cs`**

```c#
namespace ShopFlow.Contracts.Events;

public record OrderConfirmed
{
    public Guid OrderId { get; init; }
    public Guid CustomerId { get; init; }     // propriété ajoutée
    public string TransactionId { get; init; } = string.Empty; // propriété ajoutée
    public DateTime ConfirmedAt { get; init; }
}
```

> **Étape 2 — Mettre à jour la publication dans `OrderSaga.cs`** pour inclure les nouvelles propriétés :

```c#
During(PaymentPending,
    When(PaymentCompleted)
        .Unschedule(PaymentTimeout)
        .Then(context =>
        {
            context.Saga.PaymentId = context.Message.PaymentId;
            context.Saga.TransactionId = context.Message.TransactionId;
            context.Saga.UpdatedAt = DateTime.UtcNow;
        })
        .PublishAsync(context => context.Init<OrderConfirmed>(new
        {
            OrderId = context.Saga.CorrelationId,
            CustomerId = context.Saga.CustomerId,         // maintenant disponible
            TransactionId = context.Saga.TransactionId,   // maintenant disponible
            ConfirmedAt = DateTime.UtcNow
        }))
        .TransitionTo(Completed)
        .Finalize()
);
```

> **Étape 3 — Créer le projet et le consumer**

```bash
dotnet new webapi -n ShopFlow.NotificationService -f net9.0
dotnet sln add ShopFlow.NotificationService/ShopFlow.NotificationService.csproj
cd ShopFlow.NotificationService
dotnet add package MassTransit
dotnet add package MassTransit.RabbitMQ
dotnet add reference ../ShopFlow.Contracts/ShopFlow.Contracts.csproj
```

> **Fichier à créer : `ShopFlow.NotificationService/Consumers/OrderConfirmedConsumer.cs`**

```c#
using MassTransit;
using ShopFlow.Contracts.Events;

public class OrderConfirmedConsumer : IConsumer<OrderConfirmed>
{
    private readonly ILogger<OrderConfirmedConsumer> _logger;

    public OrderConfirmedConsumer(ILogger<OrderConfirmedConsumer> logger)
        => _logger = logger;

    public async Task Consume(ConsumeContext<OrderConfirmed> context)
    {
        _logger.LogInformation(
            "Email sent to customer {CustomerId} for confirmed order {OrderId}. " +
            "Transaction: {TransactionId}",
            context.Message.CustomerId,
            context.Message.OrderId,
            context.Message.TransactionId);

        // En production : appel SMTP, SendGrid, etc.
        await Task.CompletedTask;
    }
}
```

> **`Program.cs` du Notification Service**

```c#
using MassTransit;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddMassTransit(x =>
{
    x.AddConsumer<OrderConfirmedConsumer>();

    x.UsingRabbitMq((context, cfg) =>
    {
        cfg.Host("localhost", "/", h =>
        {
            h.Username("guest");
            h.Password("guest");
        });

        cfg.ConfigureEndpoints(context);
    });
});

var app = builder.Build();
app.Run();
```

> **Point clé :** L'ajout du Notification Service démontre la puissance du découplage par événements — ni la Saga ni
> l'Order Service n'ont besoin d'être modifiés pour ajouter ce nouveau comportement. Le Notification Service s'abonne
> simplement à `OrderConfirmed` et MassTransit crée automatiquement une nouvelle queue pour lui. C'est le principe
> Open/Closed appliqué à l'architecture événementielle.

---

## Conclusion et prochaines étapes

### Ce que vous avez appris

- Configurer et utiliser RabbitMQ comme message broker
- Intégrer MassTransit dans des microservices .NET
- Publier des événements de domaine avec `IPublishEndpoint`
- Créer des consumers pour traiter des événements asynchrones
- Implémenter une Saga d'orchestration avec state machine
- Gérer les compensations en cas d'erreur
- Configurer des timeouts pour les opérations longues
- Persister l'état de la Saga avec Entity Framework Core

### Architecture après le Lab 3

Vous avez maintenant une architecture événementielle complète avec :

1. Communication asynchrone entre services via RabbitMQ
2. Découplage temporel (les services n'ont pas besoin d'être disponibles simultanément)
3. Orchestration centralisée des processus métier complexes
4. Gestion des erreurs avec compensation automatique
5. Résilience : les messages sont garantis même en cas de panne

### Améliorations possibles

- Ajouter un Notification Service pour consommer `OrderConfirmed` et envoyer des emails
- Implémenter l'outbox pattern pour garantir la cohérence entre la DB et les messages
- Ajouter plus de compensations (libération de stock, remboursement)
- Implémenter le retry avec politiques exponentielles
- Ajouter des métriques et du monitoring
- Créer des endpoints API pour interroger l'état des Sagas

### Transition vers le Jour 4

Le Jour 4 abordera :

- **Résilience** : patterns avec Polly (retry, circuit breaker, bulkhead)
- **Sécurité** : JWT, OAuth2, Keycloak pour l'authentification distribuée
- **Observabilité** : logs structurés, tracing distribué, métriques

Ces concepts s'appuieront sur l'architecture messaging que vous avez construite aujourd'hui.

---

## Annexes

### Annexe A : Structure complète des projets

```
ShopFlow/
├── ShopFlow.Contracts/
│   ├── Events/
│   │   ├── OrderPlaced.cs
│   │   ├── PaymentRequested.cs
│   │   ├── PaymentCompleted.cs
│   │   ├── PaymentFailed.cs
│   │   ├── OrderConfirmed.cs
│   │   └── OrderCancelled.cs
│   └── ShopFlow.Contracts.csproj
│
├── ShopFlow.OrderService/
│   ├── Controllers/
│   │   └── OrdersController.cs
│   ├── Data/
│   │   └── OrderDbContext.cs
│   ├── Models/
│   │   ├── Order.cs
│   │   └── OrderItem.cs
│   ├── Program.cs
│   └── ShopFlow.OrderService.csproj
│
├── ShopFlow.Orchestration/
│   ├── Sagas/
│   │   ├── OrderSaga.cs
│   │   └── OrderSagaState.cs
│   ├── Data/
│   │   └── SagaDbContext.cs
│   ├── Program.cs
│   └── ShopFlow.Orchestration.csproj
│
├── ShopFlow.PaymentService/
│   ├── Consumers/
│   │   └── PaymentRequestedConsumer.cs
│   ├── Program.cs
│   └── ShopFlow.PaymentService.csproj
│
├── docker-compose.yml
└── ShopFlow.sln
```

### Annexe B : Commandes Docker utiles

Démarrer uniquement RabbitMQ :

```bash
docker-compose up -d rabbitmq
```

Voir les logs de RabbitMQ :

```bash
docker logs -f shopflow-rabbitmq
```

Redémarrer RabbitMQ :

```bash
docker-compose restart rabbitmq
```

Arrêter et supprimer les volumes :

```bash
docker-compose down -v
```

### Annexe C : Ressources supplémentaires

Documentation officielle :

- MassTransit : https://masstransit.io/
- RabbitMQ : https://www.rabbitmq.com/documentation.html
- Saga Pattern : https://microservices.io/patterns/data/saga.html

Tutoriels vidéo :

- MassTransit Getting Started : https://www.youtube.com/masstransit
- Understanding Sagas : https://www.youtube.com/watch?v=xDuwrtwYHu8

Articles de référence :

- Event-Driven Architecture : Martin Fowler
- Saga Pattern Explained : Chris Richardson

