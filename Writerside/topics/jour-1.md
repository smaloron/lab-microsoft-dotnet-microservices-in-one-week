# Jour 1 : Fondations et Architecture Microservices .NET 9

---

## 1. Le projet fil rouge : ShopFlow

ShopFlow est un système de commande e-commerce découpé en microservices.
Nous le construisons progressivement cette semaine — service par service.

### 1.1 Architecture globale

```mermaid
graph TB
    Client["Client Web / Mobile"]
    Gateway["API Gateway<br>Authentification & Routing"]

    Client -->|HTTPS| Gateway

    Gateway -->|REST| OS["Order Service<br>Cycle de vie des commandes"]
    Gateway -->|REST| PS["Product Service<br>Catalogue & inventaire"]
    Gateway -->|REST| US["User Service<br>Gestion des comptes"]

    OS -->|"Events (async)"| PayS["Payment Service<br>Traitement des paiements"]
    OS -->|"Events (async)"| NS["Notification Service<br>Email & SMS"]

    OS --- DB1[("Order DB")]
    PS --- DB2[("Product DB")]
    US --- DB3[("User DB")]
    PayS --- DB4[("Payment DB")]
    NS --- DB5[("Notif DB")]
```

> **Règle fondamentale :** chaque service possède sa propre base de données.
> Aucune base de données n'est partagée entre deux services.

### 1.2 Périmètre du Jour 1

| Pattern | Rôle dans le code | Analogie |
|---|---|---|
| **DDD** | Découpe le domaine en contextes cohérents | Le plan urbain d'une ville |
| **Clean Architecture** | Organise le code en couches isolées | Les étages d'un bâtiment |
| **CQRS** | Sépare les chemins lecture / écriture | Deux guichets spécialisés dans un restaurant |

Aujourd'hui nous construisons le **Order Service** — le service le plus complexe de ShopFlow.

---

## 2. Du monolithe aux microservices

### 2.1 L'évolution architecturale

> **Analogie — la ville qui grandit.**
> Au départ, un petit village : un seul bâtiment suffit pour tout (mairie, école, hôpital).
> Quand la population grandit, on construit des bâtiments spécialisés, chacun avec sa propre responsabilité.
> C'est exactement ce qui arrive avec les architectures logicielles.

```mermaid
graph LR
    subgraph Mono["Monolithe"]
        direction TB
        mUI["UI"]
        mBL["Business Logic"]
        mDB[("DB unique")]
        mUI --> mBL --> mDB
    end

    subgraph MM["Modular Monolith"]
        direction TB
        mmO["Module Orders"]
        mmP["Module Products"]
        mmPay["Module Payments"]
        mmDB[("DB unique")]
        mmO --> mmDB
        mmP --> mmDB
        mmPay --> mmDB
    end

    subgraph MS["Microservices"]
        direction TB
        msO["Order Svc"]
        msP["Product Svc"]
        msPay["Payment Svc"]
        msO --- dbO[("DB")]
        msP --- dbP[("DB")]
        msPay --- dbPay[("DB")]
    end

    Mono -->|"le code grandit…"| MM
    MM -->|"les équipes multiplient…"| MS
```

**Étape intermédiaire recommandée :** le Modular Monolith.
On organise le code en modules avec des frontières claires *avant* de passer aux microservices.
Le déploiement reste unique, mais la structure anticipe la future séparation.

### 2.2 Quand utiliser les microservices ?

| Microservices justifiés | Pas encore justifiés |
|---|---|
| Scalabilité différenciée nécessaire (catalogue 10× plus trafic que commandes) | Projet en phase démarrage (frontières inconnues) |
| Plusieurs équipes autonomes | Équipe petite (complexité réseau > bénéfice) |
| Monolithe devenu vraiment difficile à maintenir | Système simple sans besoin de scalabilité différenciée |

### 2.3 Les 3 pièges classiques

```mermaid
graph TD
    subgraph Piege1["Piège 1 — Distributed Monolith"]
        A["Svc A"] -->|"appel sync"| B["Svc B"] -->|"appel sync"| C["Svc C"]
        A --- sDB[("DB partagée")]
        B --- sDB
        C --- sDB
    end

    subgraph Piege2["Piège 2 — Nano-services"]
        n1["GetUser"] -->|HTTP| n2["GetEmail"]
        n1 -->|HTTP| n3["FormatName"]
        n1 -->|HTTP| n4["GetAddress"]
    end

    subgraph Piege3["Piège 3 — Couplage caché"]
        s1["Svc Orders"] -.->|"lit directement"| fich["ichier partagé"]
        s2["Svc Payments"] -.->|"écrit directement"| fich
    end
```

| Piège                    | Symptôme                                     | Conséquence                                                 |
|--------------------------|----------------------------------------------|-------------------------------------------------------------|
| **Distributed Monolith** | Appels sync en chaîne, DB partagée           | Pire que le monolithe : complexité réseau *et* couplage     |
| **Nano-services**        | Chaque service fait une chose triviale       | Latence réseau entre eux dépasse la valeur de la séparation |
| **Couplage caché**       | Deux services partagent un fichier ou une DB | Déploiement indépendant impossible                          |

---

## 3. Domain-Driven Design (DDD)

### 3.1 L'Ubiquitous Language

> **Analogie — le plan d'un architecte.**
> Un architecte et son client utilisent un vocabulaire commun : « salon », « chambre », « terrasse ».
> Si l'architecte parlait de « zone A », « zone B », « zone C », la communication serait impossible.
> Le DDD impose la même discipline : le code parle le même langage que le métier.

| Code qui parle métier      | Code opaque               |
|----------------------------|---------------------------|
| `order.Confirm()`          | `order.SetStatus(3)`      |
| `OrderPlaced` (événement)  | `StatusChanged`           |
| `Money` (montant + devise) | `double price`            |
| `order.Cancel()`           | `order.UpdateFlag(false)` |

### 3.2 Les Bounded Contexts

> **Analogie — les mots qui changent de sens selon le contexte.**
> « Commande » dans un restaurant = ce que vous voulez manger.
> « Commande » dans une armée = ordre militaire.
> Même mot, deux réalités totalement différentes.

```mermaid
graph LR
    subgraph Orders["Bounded Context : Orders"]
        oOrd["Order<br>(id, statut, items, total)"]
        oProd["Product<br>(id, prix au moment<br>de la commande)"]
    end

    subgraph Products["Bounded Context : Products"]
        pProd["Product<br>(id, nom, description,<br>images, prix actuel,<br>inventaire)"]
    end

    subgraph Payments["Bounded Context : Payments"]
        payOrd["Order<br>(id, montant,<br>statut paiement)"]
    end

    oProd -. "même mot,<br>modèle différent" .-> pProd
    oOrd -. "même mot,<br>modèle différent" .-> payOrd
```

> **Point clé :** « Product » dans Orders ≠ « Product » dans Products.
> Chaque contexte a sa propre représentation, adaptée à ses besoins.
> C'est pourquoi chaque service possède sa propre base de données.

### 3.3 Entités vs Value Objects

```mermaid
graph LR

    subgraph Entite["Entité"]
        e["identifiée par un ID<br>────────────────────────<br><strong>Order</strong><br>id: Guid ←identité unique<br>status:enum<br>→ Mutable au fil du temps"]
    end

    subgraph VO["Value Object"]
        v["identifiée par ses valeurs<br>────────────────────────<br><strong>Money</strong><br>amount: 29.99<br>currency: EUR<br>→Immutable, pas d'ID"]
    end
```

```c#
// Value Object — Immutable, défini par ses valeurs
public record Money(decimal Amount, string Currency)
{
    // Validation dans le constructeur compact
    public Money
    {
        if (Amount < 0)
            throw new ArgumentException("Le montant doit être positif");
        if (string.IsNullOrWhiteSpace(Currency) || Currency.Length != 3)
            throw new ArgumentException("Code devise ISO 4217 invalide");
    }

    // Les opérations retournent un NOUVEAU Money → immutabilité garantie
    public Money Add(Money other)
    {
        if (Currency != other.Currency)
            throw new InvalidOperationException(
                $"Impossible d'additionner {Currency} et {other.Currency}");

        return new Money(Amount + other.Amount, Currency);
    }

    public Money Multiply(int factor) => new(Amount * factor, Currency);
}
```

> **Pourquoi l'immutabilité ?**
> Si deux `OrderItem` partagent le même objet `Money` et qu'on en modifie un, l'autre change aussi — comportement invisible et dangereux.
> Avec l'immutabilité, chaque modification crée un **nouveau** `Money`. Zéro surprise.

### 3.4 Aggregate et Aggregate Root

> **Analogie — une famille et le chef de famille.**
> L'Aggregate = la famille entière.
> L'Aggregate Root = le chef de famille : toute décision concernant la famille passe par lui.
> L'extérieur ne parle jamais directement à un membre — toujours via le chef.

```mermaid
graph TB
    subgraph Agg["Aggregate : Order"]
        AR["Aggregate Root<br>Order<br>— garantit les invariants"]
        E1["OrderItem 1<br>(produit A, qté 2)"]
        E2["OrderItem 2<br>(produit B, qté 1)"]
        V1["Money<br>(TotalAmount)"]
        V2["OrderStatus<br>(Confirmed)"]

        AR --> E1
        AR --> E2
        AR --> V1
        AR --> V2
    end

    Ext["Code externe"] -->|"SEUL chemin<br>d'accès autorisé"| AR
```

```c#
// Aggregate Root — point d'entrée unique, garant des règles métier
public class Order
{
    private readonly List<OrderItem> _items = new();
    private readonly List<DomainEvent> _uncommittedEvents = new();

    public Guid Id { get; }
    public Guid CustomerId { get; }
    public OrderStatus Status { get; private set; }

    // TotalAmount est CALCULÉ à partir des items — pas stocké séparément
    public Money TotalAmount => _items.Aggregate(
        new Money(0, "EUR"),
        (total, item) => total.Add(item.LineTotal));

    public IReadOnlyList<OrderItem> Items => _items.AsReadOnly();

    // Factory method — seul moyen de créer une commande valide
    public static Order Create(Guid customerId)
    {
        var order = new Order(Guid.NewGuid(), customerId);
        order.Status = OrderStatus.Pending;
        order._uncommittedEvents.Add(new OrderPlaced(order.Id, order.TotalAmount));
        return order;
    }

    // Règle métier encodée : pas d'item sur une commande annulée ou payée
    public void AddItem(Guid productId, int quantity, Money unitPrice)
    {
        if (Status == OrderStatus.Cancelled)
            throw new InvalidOperationException(
                "Impossible d'ajouter des items à une commande annulée");
        if (Status == OrderStatus.Paid)
            throw new InvalidOperationException(
                "Impossible de modifier une commande déjà payée");

        _items.Add(new OrderItem(productId, quantity, unitPrice));
    }

    // Règle métier encodée : transitions d'état validées
    public void Cancel()
    {
        if (!Status.CanTransitionTo(OrderStatus.Cancelled))
            throw new InvalidOperationException(
                $"Transition {Status} → Cancelled non autorisée");

        Status = OrderStatus.Cancelled;
        _uncommittedEvents.Add(new OrderCancelled(Id));
    }

    private Order(Guid id, Guid customerId) { Id = id; CustomerId = customerId; }
}
```

### 3.5 Domain Events

Les Domain Events signalent qu'un fait important s'est produit dans le domaine.
Ils sont émis par l'Aggregate Root et consommés ultérieurement (messaging, notifications, etc.).

```c#
// Classe de base pour tous les Domain Events
public abstract record DomainEvent
{
    public Guid EventId    { get; } = Guid.NewGuid();
    public DateTimeOffset OccurredAt { get; } = DateTimeOffset.UtcNow;
}

// Événements émis par l'Order Aggregate
public record OrderPlaced(Guid OrderId, Money TotalAmount) : DomainEvent;
public record OrderCancelled(Guid OrderId) : DomainEvent;
```

```mermaid
sequenceDiagram
    participant C as Controller
    participant H as Handler
    participant O as Order (Aggregate Root)
    participant R as Repository
    participant EB as Event Bus (Jour 3)

    C->>H: CreateOrderCommand
    H->>O: Order.Create() + AddItem()
    O-->>O: event OrderPlaced (liste interne)
    H->>R: SaveAsync(order)
    R-->>R: persiste + récupère les events
    R->>EB: publie OrderPlaced vers d'autres services
    H-->>C: retourne OrderId
```

### 3.6 Context Mapping — comment les contextes parlent entre eux

```mermaid
graph LR
    subgraph Prod["Products BC (Fournisseur)"]
        P["Product Aggregate<br>(détail complet)"]
    end

    subgraph ACL["Anti-Corruption Layer"]
        Adapt["ProductAdapter<br>traduit le modèle Products<br>vers le modèle Orders"]
    end

    subgraph Ord["Orders BC (Client)"]
        O["Order Aggregate"]
    end

    subgraph Pay["Payments BC"]
        Pa["Payment Aggregate"]
    end

    P -->|"Customer-Supplier"| Adapt
    Adapt -->|"fournit: ProductId + prix"| O
    O -->|"émet: OrderPlaced event"| Pa
```

> **Anti-Corruption Layer (ACL) :** quand Orders a besoin d'un prix de produit, un adaptateur **traduit** entre les deux mondes.
> Orders est protégé contre les changements internes de Products.

---

## 4. Clean Architecture

### 4.1 Les cercles concentriques

> **Analogie — les anneaux d'un archer.**
> Le bullseye (centre) est le domaine — la cible la plus précieuse, la plus pure.
> Les cercles extérieurs peuvent changer fréquemment sans affecter le centre.
> Les flèches ne vont qu'vers le centre — jamais vers l'extérieur.

```mermaid
graph TD
    subgraph Pres["Presentation (cercle extérieur)"]
        pC["Controllers"]
        pM["Middlewares"]
    end
    subgraph Infra["Infrastructure"]
        iEF["EF Core (Repository impl.)"]
        iHTTP["Clients HTTP"]
        iDI["Config DI"]
    end
    subgraph App["pplication"]
        aCmd["Commands"]
        aQry["Queries"]
        aH["Handlers"]
    end
    subgraph Dom["Domain (centre — cercle intérieur)"]
        dE["Entities / Aggregates"]
        dVO["Value Objects"]
        dR["Repository Interfaces"]
        dEv["Domain Events"]
    end

    Pres -->|"dépend de "| App
    App -->|"dépend de "| Dom
    Infra -->|"implémente "| Dom

    Pres -.->|"JAMAIS"| Dom
    Infra -.->|"JAMAIS"| App
    Dom -.->|"JAMAIS"| Infra
```

### 4.2 La règle de la dépendance

**Les couches internes ne connaissent jamais les couches extérieures.**
Le domaine ne connaît pas Infrastructure. Application ne connaît pas Presentation.

Comment ? Via la **Dependency Inversion** :

```mermaid
sequenceDiagram
    participant DI as Conteneur DI
    participant Pres as Presentation
    participant App as Application
    participant Dom as Domain (interface)
    participant Infra as Infrastructure (implémentation)

    DI-->>DI: "IOrderRepository → OrderRepository (EF Core)"
    Pres->>App: appelle Handler
    App->>Dom: utilise IOrderRepository (interface)
    Dom-->>Infra: le DI injecte OrderRepository
    Infra-->>App: retourne les données
```

```c#
// Domain — connaît RIEN de l'extérieur (pas de using Microsoft.EntityFrameworkCore)
// Fichier : Domain/Repositories/IOrderRepository.cs
public interface IOrderRepository
{
    Task<Order?> GetByIdAsync(Guid id, CancellationToken ct = default);
    Task AddAsync(Order order, CancellationToken ct = default);
    Task SaveChangesAsync(CancellationToken ct = default);
}

// Infrastructure — implémente l'interface, connaît EF Core
// Fichier : Infrastructure/Persistence/OrderRepository.cs
public class OrderRepository : IOrderRepository
{
    private readonly OrderDbContext _context;
    public OrderRepository(OrderDbContext context) => _context = context;

    public Task<Order?> GetByIdAsync(Guid id, CancellationToken ct = default)
        => _context.Orders
            .Include(o => o.Items)
            .FirstOrDefaultAsync(o => o.Id == id, ct);

    public async Task AddAsync(Order order, CancellationToken ct = default)
        => _context.Orders.Add(order);

    public Task SaveChangesAsync(CancellationToken ct = default)
        => _context.SaveChangesAsync(ct);
}
```

> **Si demain on change de base de données (SQLite → PostgreSQL → MongoDB),
> seul Infrastructure change.** Domain et Application restent identiques.

### 4.3 Structure du projet .NET 9

```
OrderService/
├── Domain/                              ← Zéro dépendance externe
│   ├── Entities/
│   │   ├── Order.cs                     ← Aggregate Root
│   │   └── OrderItem.cs                 ← Entité subordonnée
│   ├── ValueObjects/
│   │   ├── Money.cs                     ← Immutable
│   │   └── OrderStatus.cs              ← Transitions validées
│   ├── Events/
│   │   ├── OrderPlaced.cs              ← Domain Event
│   │   └── OrderCancelled.cs
│   └── Repositories/
│       └── IOrderRepository.cs          ← Interface UNIQUEMENT
├── Application/                         ← Orchestre le domaine
│   ├── Commands/
│   │   └── CreateOrderCommand.cs
│   ├── Queries/
│   │   └── GetOrderByIdQuery.cs
│   ├── Dtos/
│   │   └── OrderDto.cs                  ← Projection pour la lecture
│   └── Handlers/
│       ├── CreateOrderCommandHandler.cs
│       └── GetOrderByIdQueryHandler.cs
├── Infrastructure/                      ← Détails techniques
│   ├── Persistence/
│   │   ├── OrderDbContext.cs
│   │   └── OrderRepository.cs           ← Implémente IOrderRepository
│   └── DependencyInjection.cs
└── Presentation/                        ← Porte d'entrée HTTP
    └── Controllers/
        └── OrdersController.cs
```

---

## 5. CQRS — Command Query Responsibility Segregation

### 5.1 Le problème qu'il résout

> **Analogie — un restaurant avec un seul guichet.**
> Le même employé prend vos commandes *et* traite vos réclamations.
> Quand le restaurant est plein, tout se bloque.
> **Solution :** deux guichets spécialisés — un rapide pour les commandes, un détaillé pour les réclamations.

Dans un système classique, le même modèle sert à lire *et* à écrire.
À mesure que le système grandit, les deux besoins divergent et le modèle unique devient un goulot d'étranglement.

### 5.2 La séparation : deux chemins, deux modèles

```mermaid
graph TD
    subgraph Sans["Sans CQRS — un seul modèle surchargé"]
        SM["Modèle unique Order"]
        W["Write : valider, charger<br>toutes les règles métier"] -->|"même objet"| SM
        R["Read : afficher une liste,<br>DTO simple suffisant"] -->|"même objet"| SM
    end

    subgraph Avec["Avec CQRS — deux modèles spécialisés"]
        WM["Write Model<br>Normalisé, cohérent,<br>validé"]
        RM["Read Model<br>Dénormalisé, rapide,<br>optimisé pour l'affichage"]
        CMD["Command → Handler"] -->|"modifie"| WM
        WM -->|"met à jour (sync ou async)"| RM
        QRY["Query → Handler"] -->|"lit uniquement"| RM
    end
```

| Propriété | Command | Query |
|---|---|---|
| **Effet** | Change l'état du système | Lit l'état sans le modifier |
| **Retour** | Un ID ou void | Un DTO / des données |
| **Exemple** | `CreateOrderCommand` | `GetOrderByIdQuery` |
| **Optimisation** | Cohérence, validation | Vitesse, projection |
| **Nom** | Actif (`Create…`, `Cancel…`) | Passif (`Get…`, `List…`) |

### 5.3 Le flux complet — de la requête HTTP au domaine

```mermaid
sequenceDiagram
    participant HTTP as "HTTP Request"
    participant C as "Controller"
    participant H as "Handler"
    participant A as "Order (Aggregate)"
    participant R as "Repository"

    HTTP->>C: "POST /orders { customerId, productId, qty, prix }"
    C->>C: "crée CreateOrderCommand"
    C->>H: "handler.HandleAsync(cmd)"
    H->>A: "Order.Create() + AddItem()"
    A-->>A: "valide les invariants métier"
    H->>R: "AddAsync() + SaveChangesAsync()"
    R-->>H: "persisté"
    H-->>C: "retourne OrderId"
    C-->>HTTP: "201 Created { id: '…' }"
```

### 5.4 Implémentation — Commands

```c#
// Command — objet de données pur, aucune logique
public record CreateOrderCommand(
    Guid CustomerId,
    Guid ProductId,
    int Quantity,
    decimal UnitPrice,
    string Currency = "EUR");

// Handler — orchestre le domaine, ne connaît pas l'HTTP
public class CreateOrderCommandHandler
{
    private readonly IOrderRepository _repository;

    public CreateOrderCommandHandler(IOrderRepository repository)
        => _repository = repository;

    public async Task<Guid> HandleAsync(CreateOrderCommand cmd, CancellationToken ct = default)
    {
        // 1. Créer l'Aggregate via factory method
        var order = Order.Create(cmd.CustomerId);

        // 2. Appliquer la logique métier (les règles sont dans l'Aggregate)
        order.AddItem(cmd.ProductId, cmd.Quantity, new Money(cmd.UnitPrice, cmd.Currency));

        // 3. Persister via le Repository (interface du domaine)
        await _repository.AddAsync(order, ct);
        await _repository.SaveChangesAsync(ct);

        // 4. Retourner l'identifiant — jamais les données complètes
        return order.Id;
    }
}
```

### 5.5 Implémentation — Queries

```c#
// Query — objet de données pour la lecture
public record GetOrderByIdQuery(Guid OrderId);

// DTO — représentation aplatie, optimisée pour l'affichage
public record OrderDto(
    Guid Id, Guid CustomerId, string Status,
    decimal TotalAmount, string Currency,
    List<OrderItemDto> Items);

public record OrderItemDto(Guid ProductId, int Quantity, decimal UnitPrice);

// Handler de lecture — peut être optimisé indépendamment du Write Model
public class GetOrderByIdQueryHandler
{
    private readonly IOrderRepository _repository;

    public GetOrderByIdQueryHandler(IOrderRepository repository)
        => _repository = repository;

    public async Task<OrderDto?> HandleAsync(GetOrderByIdQuery query, CancellationToken ct = default)
    {
        var order = await _repository.GetByIdAsync(query.OrderId, ct);
        if (order is null) return null;

        // Projection vers un DTO — pas besoin de charger les règles métier
        return new OrderDto(
            Id: order.Id,
            CustomerId: order.CustomerId,
            Status: order.Status.ToString(),
            TotalAmount: order.TotalAmount.Amount,
            Currency: order.TotalAmount.Currency,
            Items: order.Items.Select(i =>
                new OrderItemDto(i.ProductId, i.Quantity, i.UnitPrice.Amount)
            ).ToList()
        );
    }
}
```

### 5.6 Le Controller — assemblage final

```c#
// Controller — ne fait QUE recevoir, déléguer, retourner
// Aucune logique métier ici
[ApiController]
[Route("api/orders")]
public class OrdersController : ControllerBase
{
    private readonly CreateOrderCommandHandler _createHandler;
    private readonly GetOrderByIdQueryHandler  _getHandler;

    public OrdersController(
        CreateOrderCommandHandler createHandler,
        GetOrderByIdQueryHandler getHandler)
    {
        _createHandler = createHandler;
        _getHandler    = getHandler;
    }

    [HttpPost]
    [ProducesResponseType(StatusCodes.Status201Created)]
    public async Task<IActionResult> Create([FromBody] CreateOrderCommand command)
    {
        var orderId = await _createHandler.HandleAsync(command);
        return CreatedAtAction(nameof(GetById), new { id = orderId }, new { Id = orderId });
    }

    [HttpGet("{id:guid}")]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<IActionResult> GetById(Guid id)
    {
        var order = await _getHandler.HandleAsync(new GetOrderByIdQuery(id));
        return order is not null ? Ok(order) : NotFound($"Commande {id} non trouvée");
    }
}
```

> **Demain avec MediatR :** tout le « plomberie » que vous venez de coder à la main
> (instanciation des handlers, passage des commands/queries) sera automatisé en quelques lignes.
> Le pattern reste identique — seule la mécanisation change.

---



## Synthèse du jour

```mermaid
graph TD
    subgraph J1["Jour 1 — Ce que nous avons installé"]
        DDD["DDD<br>Bounded Contexts<br>Aggregates + Value Objects<br>Domain Events<br>Ubiquitous Language"]
        CA["Clean Architecture<br>4 couches concentriques<br>Règle de la dépendance<br>Dependency Inversion"]
        CQRS["CQRS<br>Commands → Write Model<br>Queries → Read Model<br>Handlers manuels"]
    end

    subgraph J2["Jour 2 — Ce qui arrive demain"]
        Med["MediatR<br>automatise le CQRS"]
        Com["Refit + gRPC<br>communication entre services"]
        GW["API Gateway<br>avec YARP"]
    end

    J1 -->|"base pour"| J2
```

> **À faire avant demain :** finaliser le LAB 1.
> Un point de départ sera fourni si nécessaire pour que tous puissent continuer le Jour 2 sans être bloqués.