# Jour 3 : Messaging Asynchrone et Données

## Objectif du jour

Découpler temporellement les services avec du messaging asynchrone via MassTransit, gérer l'isolation des données entre services, puis orchestrer un flux métier complexe avec le Saga Pattern.


## 1. Le besoin du messaging asynchrone

### 1.1 Le problème du couplage temporel

#### Analogie : La salle d'attente

Imaginez une clinique médicale où tous les patients doivent voir simultanément trois médecins différents. Si l'un des médecins est absent, aucun patient ne peut être traité. C'est exactement ce qui se passe avec des appels synchrones entre microservices.

#### Architecture actuelle - Appels synchrones

```mermaid
sequenceDiagram
    participant Client
    participant OrderService
    participant ProductService
    participant PaymentService
    
    Client->>OrderService: POST /orders
    activate OrderService
    OrderService->>ProductService: GET /stock
    activate ProductService
    ProductService-->>OrderService: Stock disponible
    deactivate ProductService
    OrderService->>PaymentService: ProcessPayment
    activate PaymentService
    PaymentService-->>OrderService: Paiement OK
    deactivate PaymentService
    OrderService-->>Client: Order Created
    deactivate OrderService
```

**Problèmes :**
- Si Product Service est en panne : aucune commande
- Si Payment Service est lent : tous les clients attendent
- Le client attend la fin de toutes les opérations
- Couplage temporel = fragilité

#### Architecture avec messaging asynchrone

```mermaid
sequenceDiagram
    participant Client
    participant OrderService
    participant Broker as Message Broker
    participant PaymentService
    participant NotificationService
    
    Client->>OrderService: POST /orders
    activate OrderService
    OrderService->>OrderService: Create Order (local)
    OrderService->>Broker: Publish OrderPlaced
    OrderService-->>Client: 202 Accepted
    deactivate OrderService
    
    Broker->>PaymentService: OrderPlaced
    PaymentService->>Broker: PaymentCompleted
    
    Broker->>NotificationService: OrderPlaced
    NotificationService->>NotificationService: Send Email
```

**Avantages :**
- Réponse immédiate au client (202 Accepted)
- Services indépendants et résilients
- Messages conservés si service indisponible
- Ajout de services sans modifier les producteurs

### 1.2 Message Queue vs Message Broker

#### Message Queue (Work Queue)

Un message est consommé par un seul consommateur. Idéal pour la répartition de charge.

```mermaid
graph LR
    P[Producer] -->|Send| Q[Queue]
    Q -->|Compete| C1[Worker 1]
    Q -->|Compete| C2[Worker 2]
    Q -->|Compete| C3[Worker 3]
```

#### Message Broker (Pub/Sub)

Un message est distribué à plusieurs consommateurs. Idéal pour les événements de domaine.

```mermaid
graph LR
    P[Producer] -->|Publish| T[Topic/Exchange]
    T -->|Copy| C1[Payment Service]
    T -->|Copy| C2[Notification Service]
    T -->|Copy| C3[Analytics Service]
```

### 1.3 Patterns de messaging essentiels

#### Pattern 1 : Pub/Sub

```c#
// Publication - tous les abonnés reçoivent l'événement
await _publishEndpoint.Publish(new OrderPlacedEvent
{
    OrderId = orderId,
    CustomerId = customerId,
    TotalAmount = totalAmount
});

// Consommateurs indépendants
public class PaymentConsumer : IConsumer<OrderPlacedEvent> { }
public class NotificationConsumer : IConsumer<OrderPlacedEvent> { }
```

#### Pattern 2 : Work Queue

```c#
// Envoi vers une queue spécifique
var endpoint = await _sendEndpointProvider
    .GetSendEndpoint(new Uri("queue:image-processing"));

await endpoint.Send(new ProcessImageCommand
{
    ImageId = imageId,
    Operations = new[] { "Resize", "Watermark" }
});

// Plusieurs workers se disputent les messages
public class ImageProcessorConsumer : IConsumer<ProcessImageCommand> { }
```

#### Pattern 3 : Request/Reply

```c#
// Requête asynchrone avec réponse
var response = await _client.GetResponse<StockValidationResult>(
    new ValidateStockRequest
    {
        ProductId = productId,
        Quantity = quantity
    });

return response.Message.IsAvailable;
```

### 1.4 Propriétés critiques

#### Guaranteed Delivery

Le message ne se perd pas, même si le consommateur est indisponible.

```c#
services.AddMassTransit(x =>
{
    x.UsingRabbitMq((context, cfg) =>
    {
        cfg.Durable = true; // Messages persistés
        cfg.UseMessageRetry(r => r.Intervals(
            TimeSpan.FromSeconds(5),
            TimeSpan.FromSeconds(15),
            TimeSpan.FromSeconds(30)
        ));
    });
});
```

#### Idempotency

Un message peut être livré plusieurs fois. Le consommateur doit être idempotent.

```c#
public async Task Consume(ConsumeContext<ProcessPaymentCommand> context)
{
    // Vérifier si déjà traité
    var existing = await _repository.GetByOrderIdAsync(context.Message.OrderId);
    if (existing != null)
        return; // Déjà traité
    
    // Traitement réel
    await ProcessPaymentAsync(context.Message);
}
```

### 1.5 Comparatif des brokers

| Critère | RabbitMQ | Kafka | Azure Service Bus |
|---------|----------|-------|-------------------|
| Modèle | Broker (routing) | Log distribuée | Broker (managed) |
| Throughput | ~20k msg/s | ~1M msg/s | ~10k msg/s |
| Ordering | Par queue | Par partition | Par session |
| Rétention | Jusqu'à consommation | Jours/semaines | Jusqu'à consommation |
| Meilleur pour | Routing complexe | Event streaming | Cloud Azure |

---

## 2. MassTransit Deep Dive

### 2.1 Architecture de MassTransit

MassTransit est une abstraction qui permet de changer de broker sans modifier le code.

```mermaid
graph TD
    A[Application] -->|API| MT[MassTransit]
    MT -->|Transport| RMQ[RabbitMQ]
    MT -->|Transport| KF[Kafka]
    MT -->|Transport| ASB[Azure Service Bus]
```

### 2.2 Configuration de base

```c#
services.AddMassTransit(x =>
{
    x.AddConsumer<OrderPlacedConsumer>();
    
    x.UsingRabbitMq((context, cfg) =>
    {
        cfg.Host("localhost", "/", h =>
        {
            h.Username("guest");
            h.Password("guest");
        });
        
        // Convention over configuration
        cfg.ConfigureEndpoints(context);
    });
});
```

### 2.3 IPublishEndpoint vs ISendEndpoint

#### IPublishEndpoint - Domain Events

```c#
// Publish : "quelque chose s'est passé"
await _publishEndpoint.Publish(new OrderPlacedEvent
{
    OrderId = order.Id,
    CustomerId = order.CustomerId,
    TotalAmount = order.TotalAmount
});

// Tous les abonnés reçoivent l'événement
```

#### ISendEndpoint - Commands

```c#
// Send : "fais cette action"
var endpoint = await _sendEndpointProvider
    .GetSendEndpoint(new Uri("queue:payment-service"));

await endpoint.Send(new ProcessPaymentCommand
{
    OrderId = orderId,
    Amount = amount
});

// Un seul consommateur reçoit la commande
```

### 2.4 Consumer et gestion des erreurs

#### Consumer de base

```c#
public class OrderPlacedConsumer : IConsumer<OrderPlacedEvent>
{
    private readonly ILogger<OrderPlacedConsumer> _logger;
    private readonly IOrderRepository _repository;
    
    public async Task Consume(ConsumeContext<OrderPlacedEvent> context)
    {
        var orderEvent = context.Message;
        
        _logger.LogInformation(
            "Processing order {OrderId}", orderEvent.OrderId);
        
        await _repository.UpdateOrderStatusAsync(
            orderEvent.OrderId, OrderStatus.Confirmed);
        
        await context.Publish(new OrderConfirmedEvent
        {
            OrderId = orderEvent.OrderId,
            ConfirmedAt = DateTime.UtcNow
        });
    }
}
```

#### Retry Policy

```c#
x.AddConsumer<OrderPlacedConsumer>(cfg =>
{
    cfg.UseMessageRetry(r =>
    {
        r.Intervals(
            TimeSpan.FromSeconds(5),
            TimeSpan.FromSeconds(15),
            TimeSpan.FromMinutes(1)
        );
        r.Handle<TimeoutException>();
        r.Ignore<InvalidOperationException>();
    });
});
```

#### Circuit Breaker

```c#
cfg.UseCircuitBreaker(cb =>
{
    cb.TripThreshold = 15;      // Ouvrir après 15 échecs
    cb.ActiveThreshold = 10;     // 10 requêtes en half-open
    cb.ResetInterval = TimeSpan.FromMinutes(5);
});
```

#### Error Queue

```mermaid
graph LR
    P[Producer] --> Q[Main Queue]
    Q --> C[Consumer]
    C -->|Success| S[Success]
    C -->|Retry| Q
    C -->|Max Retries| E[Error Queue]
```

### 2.5 Outbox Pattern

Garantit que les événements sont publiés si et seulement si la transaction réussit.

```c#
x.AddEntityFrameworkOutbox<OrderDbContext>(o =>
{
    o.UseSqlServer();
    o.DuplicateDetectionWindow = TimeSpan.FromMinutes(30);
});

// Dans le Consumer
using var transaction = await _dbContext.Database.BeginTransactionAsync();
try
{
    // Modifier les données
    orderEntity.Status = OrderStatus.Confirmed;
    
    // Publier (enregistré dans l'outbox)
    await context.Publish(new OrderConfirmedEvent { /* ... */ });
    
    // Tout est sauvegardé atomiquement
    await _dbContext.SaveChangesAsync();
    await transaction.CommitAsync();
}
catch
{
    await transaction.RollbackAsync();
    throw;
}
```

---

## 3. Isolation et partage de données

### 3.1 Le principe Database per Service

Chaque microservice possède sa propre base de données.

```mermaid
graph TD
    subgraph "Order Service"
        OA[Order API]
        ODB[(Order DB)]
        OA -->|Owns| ODB
    end
    
    subgraph "Product Service"
        PA[Product API]
        PDB[(Product DB)]
        PA -->|Owns| PDB
    end
    
    OA -.->|No Access| PDB
    PA -.->|No Access| ODB
    
    OA -->|Events| MB[Message Broker]
    PA -->|Events| MB
```

**Avantages :**
- Autonomie technologique
- Scalabilité indépendante
- Résilience accrue
- Évolution sans impact

**Inconvénients :**
- Pas de transactions distribuées
- Pas de JOIN entre services
- Cohérence éventuelle
- Complexité accrue

### 3.2 Patterns de gestion des données

#### Pattern 1 : Event-Driven Synchronization

```c#
// Product Service publie un changement
await _publishEndpoint.Publish(new ProductUpdatedEvent
{
    ProductId = product.Id,
    Name = product.Name,
    Price = product.Price
});

// Order Service maintient une copie locale
public class ProductUpdatedConsumer : IConsumer<ProductUpdatedEvent>
{
    public async Task Consume(ConsumeContext<ProductUpdatedEvent> context)
    {
        var productView = await _dbContext.ProductViews
            .FirstOrDefaultAsync(p => p.ProductId == context.Message.ProductId)
            ?? new ProductView { ProductId = context.Message.ProductId };
        
        productView.Name = context.Message.Name;
        productView.Price = context.Message.Price;
        
        await _dbContext.SaveChangesAsync();
    }
}
```

#### Pattern 2 : CQRS

Séparer les modèles d'écriture et de lecture.

```mermaid
graph TD
    subgraph "Command Side"
        C[Command] --> CS[Service]
        CS --> WDB[(Write DB)]
        CS -->|Events| EB[Event Bus]
    end
    
    subgraph "Query Side"
        EB --> QS[Query Service]
        QS --> RDB[(Read DB)]
        Q[Query] --> QS
    end
```

```c#
// Command Side - écrit
public async Task Consume(ConsumeContext<CreateOrderCommand> context)
{
    var order = new Order { /* ... */ };
    await _dbContext.Orders.AddAsync(order);
    await _dbContext.SaveChangesAsync();
    
    await context.Publish(new OrderCreatedEvent { /* ... */ });
}

// Query Side - lit depuis une vue optimisée (MongoDB)
public class OrderCreatedEventHandler : IConsumer<OrderCreatedEvent>
{
    public async Task Consume(ConsumeContext<OrderCreatedEvent> context)
    {
        var collection = _mongoDatabase.GetCollection<OrderView>("orders");
        await collection.InsertOneAsync(new OrderView { /* ... */ });
    }
}
```

#### Pattern 3 : API Composition

```c#
// Composer les données de plusieurs services
public async Task<OrderDetailsDto> GetOrderDetailsAsync(Guid orderId)
{
    var order = await _orderClient.GetOrderAsync(orderId);
    
    var customerTask = _customerClient.GetCustomerAsync(order.CustomerId);
    var productTasks = order.Items
        .Select(i => _productClient.GetProductAsync(i.ProductId))
        .ToList();
    
    await Task.WhenAll(customerTask, Task.WhenAll(productTasks));
    
    return new OrderDetailsDto
    {
        Order = order,
        Customer = await customerTask,
        Products = productTasks.Select(t => t.Result).ToList()
    };
}
```

---

## 4. Saga Pattern

### 4.1 Introduction aux Sagas

Une Saga coordonne des transactions distribuées avec compensations en cas d'échec.

#### Analogie : Le chef d'orchestre

Un chef d'orchestre coordonne plusieurs musiciens. Si un musicien se trompe, le chef peut demander de reprendre depuis un point précis.

#### Le problème

```mermaid
graph TD
    A[Create Order] --> B[Reserve Stock]
    B --> C[Process Payment]
    C --> D[Send Notification]
    
    C -.->|FAILURE| E[Comment annuler?]
```

Sans transactions distribuées, comment garantir la cohérence ?

### 4.2 Choreography vs Orchestration

#### Choreography - Danse distribuée

Chaque service réagit aux événements.

```mermaid
sequenceDiagram
    OS->>Broker: OrderCreated
    Broker->>PS: OrderCreated
    PS->>Broker: StockReserved
    Broker->>PAS: StockReserved
    PAS->>Broker: PaymentCompleted
```

**Avantages :** Découplage fort
**Inconvénients :** Flux difficile à comprendre

#### Orchestration - Chef d'orchestre

Un orchestrateur coordonne.

```mermaid
sequenceDiagram
    C->>Saga: Create Order
    Saga->>PS: Reserve Stock
    PS-->>Saga: OK
    Saga->>PAS: Process Payment
    PAS-->>Saga: OK
    Saga-->>C: Complete
```

**Avantages :** Flux lisible, compensations centralisées
**Inconvénients :** Point central (mais stateless)

### 4.3 Implementation avec MassTransit

#### État de la Saga

```c#
public class OrderSagaState : SagaStateMachineInstance
{
    public Guid CorrelationId { get; set; }
    public string CurrentState { get; set; }
    public Guid CustomerId { get; set; }
    public decimal TotalAmount { get; set; }
    public DateTime CreatedAt { get; set; }
    public Guid? PaymentTimeoutTokenId { get; set; }
}
```

#### State Machine

```c#
public class OrderSaga : MassTransitStateMachine<OrderSagaState>
{
    public State Processing { get; private set; }
    public State PaymentPending { get; private set; }
    public State Completed { get; private set; }
    public State Cancelled { get; private set; }
    
    public Event<OrderPlacedEvent> OrderPlaced { get; private set; }
    public Event<PaymentCompletedEvent> PaymentCompleted { get; private set; }
    public Event<PaymentFailedEvent> PaymentFailed { get; private set; }
    
    public Schedule<OrderSagaState, PaymentTimeoutExpired> PaymentTimeout { get; private set; }
    
    public OrderSaga()
    {
        InstanceState(x => x.CurrentState);
        
        Event(() => OrderPlaced, x => x.CorrelateById(m => m.Message.OrderId));
        Event(() => PaymentCompleted, x => x.CorrelateById(m => m.Message.OrderId));
        Event(() => PaymentFailed, x => x.CorrelateById(m => m.Message.OrderId));
        
        Schedule(() => PaymentTimeout, x => x.PaymentTimeoutTokenId, s =>
        {
            s.Delay = TimeSpan.FromMinutes(5);
            s.Received = r => r.CorrelateById(c => c.Message.OrderId);
        });
        
        Initially(
            When(OrderPlaced)
                .Then(context =>
                {
                    context.Instance.CustomerId = context.Data.CustomerId;
                    context.Instance.TotalAmount = context.Data.TotalAmount;
                })
                .Publish(context => new PaymentRequestedEvent
                {
                    OrderId = context.Instance.CorrelationId,
                    Amount = context.Instance.TotalAmount
                })
                .Schedule(PaymentTimeout, context => new PaymentTimeoutExpired
                {
                    OrderId = context.Instance.CorrelationId
                })
                .TransitionTo(PaymentPending)
        );
        
        During(PaymentPending,
            When(PaymentCompleted)
                .Unschedule(PaymentTimeout)
                .Publish(context => new OrderConfirmedEvent
                {
                    OrderId = context.Instance.CorrelationId
                })
                .TransitionTo(Completed)
                .Finalize(),
            
            When(PaymentFailed)
                .Unschedule(PaymentTimeout)
                .Publish(context => new OrderCancelledEvent
                {
                    OrderId = context.Instance.CorrelationId,
                    Reason = "Payment failed"
                })
                .TransitionTo(Cancelled)
                .Finalize(),
            
            When(PaymentTimeout.Received)
                .Publish(context => new OrderCancelledEvent
                {
                    OrderId = context.Instance.CorrelationId,
                    Reason = "Timeout"
                })
                .TransitionTo(Cancelled)
                .Finalize()
        );
        
        SetCompletedWhenFinalized();
    }
}
```

#### Diagramme d'état

```mermaid
stateDiagram-v2
    [*] --> Processing: OrderPlaced
    Processing --> PaymentPending: PaymentRequested
    PaymentPending --> Completed: PaymentCompleted
    PaymentPending --> Cancelled: PaymentFailed
    PaymentPending --> Cancelled: Timeout
    Completed --> [*]
    Cancelled --> [*]
```

#### Configuration

```c#
services.AddMassTransit(x =>
{
    x.AddSagaStateMachine<OrderSaga, OrderSagaState>()
        .EntityFrameworkRepository(r =>
        {
            r.ConcurrencyMode = ConcurrencyMode.Optimistic;
            r.UseSqlServer(connectionString);
        });
    
    x.UsingRabbitMq((context, cfg) =>
    {
        cfg.Host("localhost");
        cfg.ConfigureEndpoints(context);
    });
});
```

### 4.4 Gestion des compensations

#### Scénario avec compensation

```mermaid
sequenceDiagram
    Saga->>PS: Reserve Stock
    PS-->>Saga: Stock Reserved
    Saga->>PAS: Process Payment
    PAS-->>Saga: Payment Failed
    
    rect rgb(255, 200, 200)
        Note over Saga: COMPENSATION
        Saga->>PS: Release Stock
        PS-->>Saga: Stock Released
    end
```

#### Code de compensation

```c#
During(StockReserved,
    When(PaymentFailed)
        .TransitionTo(Compensating)
        .Publish(context => new ReleaseStockCommand
        {
            OrderId = context.Instance.CorrelationId
        })
);

During(Compensating,
    When(StockReleased)
        .Publish(context => new OrderCancelledEvent
        {
            OrderId = context.Instance.CorrelationId,
            Reason = "Payment failed - stock released"
        })
        .TransitionTo(Cancelled)
        .Finalize()
);
```

---



## Synthèse du jour

Aujourd'hui, nous avons :

1. **Compris le messaging asynchrone**
    - Résolution du couplage temporel
    - Patterns Pub/Sub et Work Queue
    - Propriétés critiques (Delivery, Ordering, Idempotency)

2. **Maîtrisé MassTransit**
    - Configuration et abstraction des brokers
    - Publish vs Send
    - Gestion des erreurs (Retry, Circuit Breaker, Error Queue)
    - Outbox Pattern pour la cohérence

3. **Géré l'isolation des données**
    - Database per Service
    - Event-Driven Synchronization
    - CQRS et API Composition

4. **Implémenté le Saga Pattern**
    - Orchestration des transactions distribuées
    - State Machine avec MassTransit
    - Compensations et timeouts

## Transition vers le Jour 4

Demain, nous aborderons trois concerns transversaux critiques :
- **Résilience** : gérer les pannes avec Polly
- **Sécurité** : sécuriser l'architecture avec JWT et OAuth2
- **Observabilité** : surveiller et debugger en production

Finalisez votre LAB 3 avant demain matin.