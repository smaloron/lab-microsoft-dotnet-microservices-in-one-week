# LAB 1 - Order Service avec DDD, Clean Architecture et CQRS

---

## Introduction et concepts clés

### Qu'allons-nous construire ?

Nous allons créer un **Order Service** (service de gestion de commandes) en suivant trois patterns architecturaux
majeurs :

#### 1. **Domain-Driven Design (DDD)**

- Notre code est organisé autour du **domaine métier** (les commandes)
- Les règles métier sont dans le **Domain**, pas éparpillées partout
- Utilisation de **Value Objects** pour éviter les "primitive obsession"
- Les **Entités** protègent leur cohérence interne

#### 2. **Clean Architecture**

- **Séparation en couches** avec règle de dépendance stricte
- Le Domain ne dépend de RIEN (c'est le cœur)
- L'Infrastructure dépend du Domain (mais pas l'inverse !)
- Facile à tester et à faire évoluer

#### 3. **CQRS (Command Query Responsibility Segregation)**

- **Séparation lecture/écriture**
- Commands : modifient l'état (CreateOrder, CancelOrder)
- Queries : lisent l'état (GetOrderById)
- Pas besoin de MediatR pour commencer (on fera du CQRS manuel)

### Architecture des couches

```
┌─────────────────────────────────────────┐
│   Presentation (API REST)               │  ← Contrôleurs, DTOs externes
│   - Controllers                         │
│   - Program.cs                          │
└────────────┬────────────────────────────┘
             │ dépend de ↓
┌────────────▼────────────────────────────┐
│   Application (Use Cases)               │  ← Commands, Queries, Handlers
│   - Commands / Queries                  │
│   - Handlers                            │
│   - DTOs                                │
└────────────┬────────────────────────────┘
             │ dépend de ↓
┌────────────▼────────────────────────────┐
│   Domain (Cœur métier)                  │  ← Entités, Value Objects, Events
│   - Entities (Order, OrderItem)         │  NE DÉPEND DE RIEN
│   - Value Objects (Money, Status)       │
│   - Domain Events                       │
│   - Interfaces Repository               │
└─────────────────────────────────────────┘
             △
             │ implémente
┌────────────┴────────────────────────────┐
│   Infrastructure (Détails techniques)   │  ← EF Core, Repositories
│   - DbContext                           │
│   - Repository implementations          │
└─────────────────────────────────────────┘
```


### Pourquoi cette architecture ?

**Testabilité** : Le Domain peut être testé sans base de données  
**Maintenabilité** : Chaque couche a une responsabilité claire  
**Évolutivité** : On peut changer la DB sans toucher au Domain  
**Compréhension** : Les règles métier sont au même endroit

---

## Étape 1 : Initialisation de la solution

### Objectif

Créer la structure de base avec les 4 projets et configurer les dépendances correctement.

### 1.1 Créer le dossier racine

```bash
# Créer et se placer dans le dossier du projet
mkdir ShopFlow
cd ShopFlow
```

### 1.2 Créer la solution

```bash
# Une solution .NET est un conteneur pour organiser plusieurs projets
dotnet new sln -n ShopFlow
```

**Explication :** La solution (.sln) est comme un "dossier logique" qui regroupe tous nos projets. Cela facilite la
compilation et l'organisation.

### 1.3 Créer les 4 projets

```bash
# 1. Domain : Le cœur métier (bibliothèque de classes)
dotnet new classlib -n OrderService.Domain --force

# 2. Application : Les cas d'usage (bibliothèque de classes)
dotnet new classlib -n OrderService.Application --force

# 3. Infrastructure : Les détails techniques (bibliothèque de classes)
dotnet new classlib -n OrderService.Infrastructure --force

# 4. Presentation : L'API REST (projet Web API)
dotnet new webapi -n OrderService.Presentation --force
```

**Pourquoi ces types de projets ?**

- `classlib` : Bibliothèque de classes réutilisable, pas d'exécution directe
- `webapi` : Projet ASP.NET Core avec contrôleurs et serveur HTTP intégré

### 1.4 Ajouter les projets à la solution

```bash
dotnet sln add OrderService.Domain \
              OrderService.Application \
              OrderService.Infrastructure \
              OrderService.Presentation
```

### 1.5 Configurer les références (TRÈS IMPORTANT !)

```bash
# Application peut utiliser Domain
dotnet add OrderService.Application reference OrderService.Domain

# Infrastructure peut utiliser Domain (pour implémenter les repositories)
dotnet add OrderService.Infrastructure reference OrderService.Domain

# Presentation peut utiliser Application (pour les handlers)
dotnet add OrderService.Presentation reference OrderService.Application

# Presentation peut utiliser Infrastructure (pour la DI et DbContext)
dotnet add OrderService.Presentation reference OrderService.Infrastructure
```

**RÈGLE D'OR : Le Domain ne référence RIEN !**

```
✅ Autorisé :
   Application → Domain
   Infrastructure → Domain
   Presentation → Application
   Presentation → Infrastructure

❌ INTERDIT :
   Domain → Application
   Domain → Infrastructure
   Infrastructure → Application
```

### 1.6 Installer Entity Framework Core

```bash
# Dans Infrastructure : packages EF Core
dotnet add OrderService.Infrastructure package Microsoft.EntityFrameworkCore
dotnet add OrderService.Infrastructure package Microsoft.EntityFrameworkCore.Sqlite
dotnet add OrderService.Infrastructure package Microsoft.EntityFrameworkCore.Design
```

**Pourquoi SQLite ?** Pour ce lab, SQLite est parfait : pas de serveur à installer, fichier local, facile à déboguer.

### 1.7 Vérifier la structure

```bash
# Lister les projets
dotnet sln list

# Compiler pour vérifier que tout est OK
dotnet build
```

Vous devriez voir :

```
OrderService.Domain/
OrderService.Application/
OrderService.Infrastructure/
OrderService.Presentation/
ShopFlow.sln
```

**✅ Checkpoint :** Compilation réussie ? Passez à l'étape suivante !

---

## Étape 2 : Value Objects

### Qu'est-ce qu'un Value Object ?

Un **Value Object** est un objet défini uniquement par ses valeurs, pas par une identité.

**Exemples :**

- ✅ `Money(50, "EUR")` et `Money(50, "EUR")` sont identiques (même valeur)
- ❌ `Order(id=1)` et `Order(id=2)` sont différents (identité différente)

**Caractéristiques :**

- **Immutable** (non modifiable après création)
- **Validation** à la construction
- **Comportements métier** (ex: additionner des Money)

### 2.1 Créer le Value Object Money

Créez le fichier `OrderService.Domain/ValueObjects/Money.cs`

```mermaid
classDiagram
    class Money {
        <<ValueObject>>
        - decimal Amount
        - string Currency

        + Money(decimal Amount, string Currency)
        + Money Add(Money other)
        + Money Multiply(int factor)
        + Money Subtract(Money other)
        + string ToString()
    }

```

#### Le code du Value Object Money {collapsible="true"}

```c#
namespace OrderService.Domain.ValueObjects;

/// <summary>
/// Value Object représentant une somme d'argent avec sa devise.
/// Immutable et avec validation des règles métier.
/// </summary>
/// <param name="Amount">Le montant (doit être >= 0)</param>
/// <param name="Currency">Code devise ISO 4217 (ex: EUR, USD, GBP)</param>
public record Money(decimal Amount, string Currency)
{
    // Le constructeur primaire des records permet une syntaxe concise
    // Mais on ajoute un constructeur avec validation

    /// <summary>
    /// Constructeur avec validation des règles métier
    /// </summary>
    public Money : this(Amount, Currency)  // Appelle le constructeur primaire
    {
        // Règle 1 : Le montant ne peut pas être négatif
        if (Amount < 0)
            throw new ArgumentException(
                $"Le montant doit être positif ou nul. Valeur reçue : {Amount}",
                nameof(Amount));

        // Règle 2 : La devise doit respecter la norme ISO 4217 (3 lettres)
        if (string.IsNullOrWhiteSpace(Currency) || Currency.Length != 3)
            throw new ArgumentException(
                "Le code devise doit être une chaîne ISO 4217 valide (ex: EUR, USD, GBP)",
                nameof(Currency));
    }

    /// <summary>
    /// Additionne deux montants de même devise
    /// </summary>
    /// <exception cref="InvalidOperationException">Si les devises diffèrent</exception>
    public Money Add(Money other)
    {
        // Règle 3 : On ne peut additionner que des montants dans la même devise
        if (Currency != other.Currency)
            throw new InvalidOperationException(
                $"Impossible d'additionner {Currency} et {other.Currency}. " +
                $"Convertissez d'abord vers une devise commune.");

        // Retourne un NOUVEAU Money (immutabilité)
        return new Money(Amount + other.Amount, Currency);
    }

    /// <summary>
    /// Multiplie le montant par un facteur entier (pour les quantités)
    /// </summary>
    public Money Multiply(int factor)
    {
        if (factor < 0)
            throw new ArgumentException("Le facteur doit être positif", nameof(factor));

        return new Money(Amount * factor, Currency);
    }

    /// <summary>
    /// Soustrait un montant (pratique pour les remboursements)
    /// </summary>
    public Money Subtract(Money other)
    {
        if (Currency != other.Currency)
            throw new InvalidOperationException(
                $"Impossible de soustraire {other.Currency} de {Currency}");

        if (Amount < other.Amount)
            throw new InvalidOperationException(
                $"Impossible de soustraire {other.Amount} {other.Currency} " +
                $"de {Amount} {Currency} (résultat négatif)");

        return new Money(Amount - other.Amount, Currency);
    }

    /// <summary>
    /// Représentation textuelle lisible
    /// </summary>
    public override string ToString() => $"{Amount:F2} {Currency}";
}
```

**Pourquoi un record ?**

- Syntaxe concise
- Égalité par valeur automatique : `money1 == money2` compare les valeurs
- Immutabilité par défaut
- Méthode `ToString()` générée automatiquement (qu'on peut override)

**Test mental :**

```c#
var price1 = new Money(50, "EUR");
var price2 = new Money(30, "EUR");
var total = price1.Add(price2);  // 80 EUR 

var priceUSD = new Money(40, "USD");
var invalid = price1.Add(priceUSD);  // Exception !
```

### 2.2 Créer l'énumération OrderStatus

Créez le fichier `OrderService.Domain/ValueObjects/OrderStatus.cs`

> Le Domain expose des états (OrderStatus)
> et fournit des règles de transition explicites, testables, et fermées.

**Diagramme de classe :**

```mermaid
classDiagram
    class OrderStatus {
        <<enumeration>>
        Pending
        Confirmed
        Paid
        Cancelled
    }

    class OrderStatusExtensions {
        <<static>>
        - Transitions : Dictionary~OrderStatus, HashSet~OrderStatus~~
        + CanTransitionTo(current : OrderStatus, next : OrderStatus) bool
        + GetAllowedTransitions(current : OrderStatus) IReadOnlySet~OrderStatus~
        + IsTerminal(status : OrderStatus) bool
    }

    OrderStatusExtensions ..> OrderStatus : uses
```

**Diagramme d'états transitions :**

```plantuml
@startuml
hide empty description

[*] --> Pending

Pending --> Confirmed : confirm
Pending --> Cancelled : cancel

Confirmed --> Paid : pay
Confirmed --> Cancelled : cancel

Paid --> [*]
Cancelled --> [*]

note right of Pending
État initial
Transitions autorisées :
- Pending → Confirmed
- Pending → Cancelled
end note

note right of Confirmed
Transitions autorisées :
- Confirmed → Paid
- Confirmed → Cancelled
end note

note right of Paid
État terminal
Aucune transition possible
end note

note right of Cancelled
État terminal
Aucune transition possible
end note

@enduml

```

#### Le code de l'énumération OrderStatus {collapsible="true"}

```c#
namespace OrderService.Domain.ValueObjects;

/// <summary>
/// Représente les différents états possibles d'une commande.
/// Suit un workflow métier précis (machine à états).
/// </summary>
public enum OrderStatus
{
    /// <summary>
    /// Commande créée, en attente de confirmation
    /// </summary>
    Pending = 0,

    /// <summary>
    /// Commande confirmée par le client, en attente de paiement
    /// </summary>
    Confirmed = 1,

    /// <summary>
    /// Commande payée (état terminal - plus de modifications possibles)
    /// </summary>
    Paid = 2,

    /// <summary>
    /// Commande annulée (état terminal)
    /// </summary>
    Cancelled = 3
}

/// <summary>
/// Extension methods pour gérer les transitions d'état valides.
/// Implémente une machine à états finis (FSM).
/// </summary>
public static class OrderStatusExtensions
{
    /// <summary>
    /// Définit les transitions d'état autorisées.
    /// Clé = état actuel, Valeur = états possibles suivants
    /// </summary>
    private static readonly Dictionary<OrderStatus, HashSet<OrderStatus>> Transitions = new()
    {
        // Depuis Pending, on peut aller vers Confirmed ou Cancelled
        [OrderStatus.Pending] = new()
        {
            OrderStatus.Confirmed,
            OrderStatus.Cancelled
        },

        // Depuis Confirmed, on peut aller vers Paid ou Cancelled
        [OrderStatus.Confirmed] = new()
        {
            OrderStatus.Paid,
            OrderStatus.Cancelled
        },

        // Paid est un état terminal : aucune transition possible
        [OrderStatus.Paid] = new(),

        // Cancelled est aussi un état terminal
        [OrderStatus.Cancelled] = new()
    };

    /// <summary>
    /// Vérifie si une transition d'état est autorisée par les règles métier
    /// </summary>
    /// <param name="current">État actuel de la commande</param>
    /// <param name="next">État souhaité</param>
    /// <returns>true si la transition est autorisée, false sinon</returns>
    public static bool CanTransitionTo(this OrderStatus current, OrderStatus next)
    {
        // Règle métier : certaines transitions sont interdites
        // Ex: on ne peut pas passer de Cancelled à Paid
        return Transitions[current].Contains(next);
    }

    /// <summary>
    /// Retourne la liste des états accessibles depuis l'état actuel
    /// </summary>
    public static IReadOnlySet<OrderStatus> GetAllowedTransitions(this OrderStatus current)
    {
        return Transitions[current];
    }

    /// <summary>
    /// Vérifie si l'état est terminal (aucune transition possible)
    /// </summary>
    public static bool IsTerminal(this OrderStatus status)
    {
        return status == OrderStatus.Paid || status == OrderStatus.Cancelled;
    }
}
```

**Test mental :**

```c#
var status = OrderStatus.Pending;
status.CanTransitionTo(OrderStatus.Confirmed);  // true 
status.CanTransitionTo(OrderStatus.Paid);       // false 
```

**Checkpoint :** Vos deux Value Objects compilent ? Parfait ! Passons aux Entités.

---

## Étape 3 : Entités Domain

### Qu'est-ce qu'une Entité ?

Une **Entité** a une **identité** qui persiste dans le temps, contrairement aux Value Objects.

**Différence clé :**

- Value Object : `Money(50, "EUR")` == `Money(50, "EUR")` (même valeur = identique)
- Entité : `Order(id=1)` ≠ `Order(id=2)` même si tous les autres champs sont identiques

**Responsabilités d'une Entité :**

1. **Protéger ses invariants** (règles métier toujours vraies)
2. **Encapsuler son état** (pas de setters publics !)
3. **Exposer des méthodes métier** (pas juste des getters/setters)

### 3.1 Créer l'entité OrderItem


Créez le fichier `OrderService.Domain/Entities/OrderItem.cs` 

```mermaid
classDiagram
    class OrderItem {
        +Guid Id
        +Guid ProductId
        +int Quantity
        +Money UnitPrice
        +Money LineTotal
        -OrderItem(Guid productId, int quantity, Money unitPrice)
        -OrderItem()
        +static OrderItem Create(Guid productId, int quantity, Money unitPrice)
        +void UpdateQuantity(int newQuantity)
    }

    class Money {
        <<ValueObject>>
    }

    OrderItem --> Money : uses

```

#### Le code de l'entité OrderItem {collapsible="true"}

```c#
namespace OrderService.Domain.Entities;

using OrderService.Domain.ValueObjects;

/// <summary>
/// Représente une ligne de commande (un produit avec quantité et prix).
/// Entité enfant de Order (ne peut exister indépendamment).
/// </summary>
public class OrderItem
{
    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    // PROPRIÉTÉS PRIVÉES (Encapsulation stricte)
    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

    /// <summary>
    /// Identifiant unique de la ligne de commande
    /// </summary>
    public Guid Id { get; private set; }

    /// <summary>
    /// Identifiant du produit commandé (référence vers le catalogue)
    /// </summary>
    public Guid ProductId { get; private set; }

    /// <summary>
    /// Quantité commandée (doit être > 0)
    /// </summary>
    public int Quantity { get; private set; }

    /// <summary>
    /// Prix unitaire au moment de la commande (snapshot)
    /// </summary>
    public Money UnitPrice { get; private set; }

    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    // PROPRIÉTÉS CALCULÉES (Logique métier)
    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

    /// <summary>
    /// Calcule le total de cette ligne (quantité × prix unitaire)
    /// </summary>
    public Money LineTotal => UnitPrice.Multiply(Quantity);

    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    // CONSTRUCTEUR (avec validation)
    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

    /// <summary>
    /// Crée une nouvelle ligne de commande.
    /// Privé pour forcer l'utilisation via Order.AddItem()
    /// </summary>
    /// <exception cref="ArgumentException">Si quantity <= 0</exception>
    private OrderItem(Guid productId, int quantity, Money unitPrice)
    {
        // Invariant 1 : La quantité doit être strictement positive
        if (quantity <= 0)
            throw new ArgumentException(
                $"La quantité doit être strictement positive. Valeur reçue : {quantity}",
                nameof(quantity));

        // Invariant 2 : Le prix unitaire ne peut être null (déjà garanti par le type)
        ArgumentNullException.ThrowIfNull(unitPrice, nameof(unitPrice));

        Id = Guid.NewGuid();
        ProductId = productId;
        Quantity = quantity;
        UnitPrice = unitPrice;
    }

    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    // FACTORY METHOD (Pattern Factory)
    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

    /// <summary>
    /// Crée une nouvelle ligne de commande de manière contrôlée
    /// </summary>
    public static OrderItem Create(Guid productId, int quantity, Money unitPrice)
    {
        return new OrderItem(productId, quantity, unitPrice);
    }

    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    // MÉTHODES MÉTIER
    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

    /// <summary>
    /// Modifie la quantité commandée (cas d'usage : ajustement avant confirmation)
    /// </summary>
    public void UpdateQuantity(int newQuantity)
    {
        if (newQuantity <= 0)
            throw new ArgumentException(
                "La nouvelle quantité doit être strictement positive",
                nameof(newQuantity));

        Quantity = newQuantity;
    }

    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    // CONSTRUCTEUR POUR EF CORE (sans paramètres)
    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

    /// <summary>
    /// Constructeur requis par Entity Framework Core pour la désérialisation.
    /// NE JAMAIS utiliser directement dans le code métier !
    /// </summary>
    private OrderItem()
    {
        // EF Core va hydrater les propriétés via réflexion
        UnitPrice = null!; // null-forgiving operator (EF Core initialisera)
    }
}
```

**Points importants :**

1. **Pas de setters publics** : L'état ne peut être modifié que via des méthodes métier
2. **Validation à la construction** : Impossible de créer un OrderItem invalide
3. **Property calculée `LineTotal`** : Pas besoin de stocker, on calcule à la volée
4. **Constructeur privé pour EF Core** : Nécessaire pour la désérialisation

### 3.2 Créer l'entité Order (Aggregate Root)

Créez le fichier `OrderService.Domain/Entities/Order.cs`

```mermaid
classDiagram
    class Order {
        -List~OrderItem~ _items
        -List~DomainEvent~ _domainEvents

        +Guid Id
        +Guid CustomerId
        +DateTimeOffset OrderDate
        +OrderStatus Status
        +Money TotalAmount

        +IReadOnlyList~OrderItem~ Items
        +IReadOnlyList~DomainEvent~ DomainEvents

        -Order(Guid customerId)
        -Order()

        +static Order Create(Guid customerId)
        +void AddItem(Guid productId, int quantity, Money unitPrice)
        +void Confirm()
        +void MarkAsPaid()
        +void Cancel(string? reason)
        -void RecalculateTotal()
        -void AddDomainEvent(DomainEvent event)
        +void ClearDomainEvents()
    }

    class OrderItem {
        +Guid Id
        +Guid ProductId
        +int Quantity
        +Money UnitPrice
        +Money LineTotal
        +static OrderItem Create(Guid productId, int quantity, Money unitPrice)
        +void UpdateQuantity(int newQuantity)
    }

    class Money {
        <<ValueObject>>
        +decimal Amount
        +string Currency
        +Money Add(Money other)
        +Money Multiply(int factor)
        +Money Subtract(Money other)
    }

    class OrderStatus {
        <<enumeration>>
        Pending
        Confirmed
        Paid
        Cancelled
    }

    class DomainEvent {
        <<abstract>>
    }

    class OrderPlaced {
        <<DomainEvent>>
    }

    class OrderCancelled {
        <<DomainEvent>>
    }

    Order "1" *-- "0..*" OrderItem : contains
    Order --> Money : uses
    Order --> OrderStatus : state
    Order --> DomainEvent : queues
    DomainEvent <|-- OrderPlaced
    DomainEvent <|-- OrderCancelled

```

#### **Règles métier :**
<!--
##### Create(customerId)

Client valide
: `customerId` ne doit pas être vide  
→ sinon : exception, la commande n’est pas créée.

État initial
: toute commande créée est obligatoirement à l’état `Pending`.

Montant initial
: le montant total est initialisé à `0 EUR`.

Horodatage
: la date de commande est fixée à la date courante (`UtcNow`).

Identité
: un nouvel identifiant unique est généré pour la commande.


##### AddItem(productId, quantity, unitPrice)

Commande modifiable
: une ligne ne peut être ajoutée que si la commande est à l’état `Pending`  
→ sinon : exception.

Cohérence de devise
: la devise du produit ajouté doit être identique à celle de la commande  
→ sinon : exception.

Création contrôlée
: la ligne de commande est créée via la factory `OrderItem.Create`.

Recalcul du total
: après ajout, le montant total est recalculé à partir des lignes existantes.


##### Confirm()

Transition autorisée
: la transition `Pending → Confirmed` doit être autorisée par la machine à états  
→ sinon : exception.

Commande non vide
: une commande sans aucune ligne ne peut pas être confirmée  
→ sinon : exception.

Changement d’état
: si les règles sont respectées, l’état devient `Confirmed`.

Événement métier
: un événement de domaine `OrderPlaced` est ajouté.


##### MarkAsPaid()

Transition autorisée
: la transition `Confirmed → Paid` doit être autorisée par la machine à états  
→ sinon : exception.

État terminal
: la commande passe à l’état `Paid` et ne peut plus être modifiée.


##### Cancel(reason)

Transition autorisée
: la transition vers `Cancelled` doit être autorisée par la machine à états  
→ sinon : exception.

États concernés
: seules les commandes `Pending` ou `Confirmed` peuvent être annulées.

Changement d’état
: l’état devient `Cancelled`.

Événement métier
: un événement de domaine `OrderCancelled` est ajouté.


##### RecalculateTotal()

Commande vide
: si aucune ligne n’est présente, le total est fixé à `0 EUR`.

Commande non vide
: le total est la somme de tous les `LineTotal` (agrégation via `Money.Add`).
-->

##### Invariants globaux de l’Aggregate Order

Commande modifiable
: une commande est modifiable uniquement à l’état `Pending`.

Commande confirmable
: une commande est confirmable uniquement si elle contient au moins une ligne.

États terminaux
: les états `Paid` et `Cancelled` sont terminaux et irréversibles.

Devise unique
: toutes les lignes d’une commande partagent une seule devise.

Transitions d’état
: toute évolution de statut passe par la machine à états (`CanTransitionTo`).

#### Contrats des méthodes – Aggregate Order

##### Create(customerId)

Client valide
: `customerId` ne doit pas être vide  
→ sinon : exception.

État initial
: la commande est créée à l’état `Pending`.

Montant initial
: le montant total est initialisé à `0 EUR`.

Horodatage
: la date de commande est fixée à l’instant courant (`UtcNow`).

Identité
: un identifiant unique est généré.


##### AddItem(productId, quantity, unitPrice)

Commande modifiable
: la commande doit être à l’état `Pending`  
→ sinon : exception.

Cohérence de devise
: la devise du produit doit correspondre à celle de la commande  
→ sinon : exception.

Création contrôlée
: la ligne est créée via `OrderItem.Create`.

Effet
: la ligne est ajoutée à la commande.

Post-condition
: le montant total est recalculé.


##### Confirm()

Transition autorisée
: la transition `Pending → Confirmed` doit être autorisée  
→ sinon : exception.

Commande non vide
: la commande doit contenir au moins une ligne  
→ sinon : exception.

Effet
: l’état devient `Confirmed`.

Événement
: un événement `OrderPlaced` est ajouté.


##### MarkAsPaid()

Transition autorisée
: la transition `Confirmed → Paid` doit être autorisée  
→ sinon : exception.

Effet
: l’état devient `Paid` (état terminal).


##### Cancel(reason)

Transition autorisée
: la transition vers `Cancelled` doit être autorisée  
→ sinon : exception.

États concernés
: seules les commandes `Pending` ou `Confirmed` peuvent être annulées.

Effet
: l’état devient `Cancelled`.

Événement
: un événement `OrderCancelled` est ajouté.


##### RecalculateTotal()

Commande vide
: si aucune ligne n’est présente, le total est fixé à `0 EUR`.

Commande non vide
: le total est la somme de tous les `LineTotal`.


#### Scénarios métier – Aggregate Order

##### Création de commande

Given
: un identifiant client valide

When
: je crée une commande

Then
: la commande est à l’état `Pending`
: le montant total est `0 EUR`


##### Refus de création sans client

Given
: un identifiant client vide

When
: je crée une commande

Then
: une exception est levée


##### Ajout d’un item sur commande Pending

Given
: une commande à l’état `Pending`

When
: j’ajoute un produit avec une devise cohérente

Then
: la ligne est ajoutée
: le montant total est recalculé


##### Refus d’ajout sur commande Confirmed

Given
: une commande à l’état `Confirmed`

When
: j’ajoute un produit

Then
: une exception est levée


##### Confirmation d’une commande valide

Given
: une commande `Pending` avec au moins une ligne

When
: je confirme la commande

Then
: l’état devient `Confirmed`
: un événement `OrderPlaced` est ajouté


##### Refus de confirmation d’une commande vide

Given
: une commande `Pending` sans ligne

When
: je confirme la commande

Then
: une exception est levée


##### Paiement d’une commande confirmée

Given
: une commande à l’état `Confirmed`

When
: je marque la commande comme payée

Then
: l’état devient `Paid`


##### Refus de paiement d’une commande Pending

Given
: une commande à l’état `Pending`

When
: je marque la commande comme payée

Then
: une exception est levée


##### Annulation d’une commande Pending

Given
: une commande à l’état `Pending`

When
: j’annule la commande

Then
: l’état devient `Cancelled`
: un événement `OrderCancelled` est ajouté


##### Refus d’annulation d’une commande Paid

Given
: une commande à l’état `Paid`

When
: j’annule la commande

Then
: une exception est levée



#### Code de l'entité Order {collapsible="true"}

```c#
namespace OrderService.Domain.Entities;

using OrderService.Domain.ValueObjects;
using OrderService.Domain.Events;

/// <summary>
/// Entité principale (Aggregate Root) représentant une commande.
/// Protège la cohérence de toutes ses lignes de commande.
/// </summary>
public class Order
{
    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    // CHAMPS PRIVÉS (Backend fields pour EF Core)
    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

    private readonly List<OrderItem> _items = new();
    private readonly List<DomainEvent> _domainEvents = new();

    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    // PROPRIÉTÉS D'IDENTIFICATION
    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

    /// <summary>
    /// Identifiant unique de la commande
    /// </summary>
    public Guid Id { get; private set; }

    /// <summary>
    /// Identifiant du client ayant passé la commande
    /// </summary>
    public Guid CustomerId { get; private set; }

    /// <summary>
    /// Date de création de la commande
    /// </summary>
    public DateTimeOffset OrderDate { get; private set; }

    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    // ÉTAT DE LA COMMANDE
    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

    /// <summary>
    /// État actuel de la commande (Pending, Confirmed, Paid, Cancelled)
    /// </summary>
    public OrderStatus Status { get; private set; }

    /// <summary>
    /// Montant total de la commande (somme de tous les LineTotal)
    /// </summary>
    public Money TotalAmount { get; private set; }

    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    // COLLECTIONS ENFANTS (Aggregate)
    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

    /// <summary>
    /// Lignes de commande (en lecture seule pour l'extérieur)
    /// </summary>
    public IReadOnlyList<OrderItem> Items => _items.AsReadOnly();

    /// <summary>
    /// Événements du domaine en attente de publication
    /// </summary>
    public IReadOnlyList<DomainEvent> DomainEvents => _domainEvents.AsReadOnly();

    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    // CONSTRUCTEUR PRIVÉ
    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

    /// <summary>
    /// Constructeur privé : on force l'utilisation de la méthode Create()
    /// </summary>
    private Order(Guid customerId)
    {
        Id = Guid.NewGuid();
        CustomerId = customerId;
        OrderDate = DateTimeOffset.UtcNow;
        Status = OrderStatus.Pending;  // 🎯 État initial obligatoire
        TotalAmount = new Money(0, "EUR");  // Initialisé à 0
    }

    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    // FACTORY METHOD (Point d'entrée pour créer une commande)
    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

    /// <summary>
    /// Crée une nouvelle commande pour un client
    /// </summary>
    /// <param name="customerId">Identifiant du client</param>
    /// <returns>Une nouvelle commande à l'état Pending</returns>
    public static Order Create(Guid customerId)
    {
        // Validation : le client doit exister
        if (customerId == Guid.Empty)
            throw new ArgumentException(
                "L'identifiant du client ne peut pas être vide",
                nameof(customerId));

        var order = new Order(customerId);

        // Lever un événement "commande créée" (pour l'Event Sourcing plus tard)
        // order.AddDomainEvent(new OrderCreated(order.Id, order.CustomerId));

        return order;
    }

    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    // MÉTHODES MÉTIER (Business Logic)
    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

    /// <summary>
    /// Ajoute un produit à la commande
    /// </summary>
    /// <param name="productId">Identifiant du produit</param>
    /// <param name="quantity">Quantité souhaitée</param>
    /// <param name="unitPrice">Prix unitaire au moment de la commande</param>
    /// <exception cref="InvalidOperationException">Si la commande est déjà confirmée</exception>
    public void AddItem(Guid productId, int quantity, Money unitPrice)
    {
        // Règle 1 : On ne peut ajouter des items que si la commande est Pending
        if (Status != OrderStatus.Pending)
            throw new InvalidOperationException(
                $"Impossible d'ajouter des items à une commande au statut {Status}. " +
                $"Seules les commandes Pending peuvent être modifiées.");

        // Règle 2 : Vérifier que la devise du nouveau produit correspond
        if (unitPrice.Currency != TotalAmount.Currency)
            throw new InvalidOperationException(
                $"La devise du produit ({unitPrice.Currency}) ne correspond pas " +
                $"à celle de la commande ({TotalAmount.Currency}).");

        // Créer la ligne de commande
        var item = OrderItem.Create(productId, quantity, unitPrice);
        _items.Add(item);

        // Recalculer le total
        RecalculateTotal();
    }

    /// <summary>
    /// Confirme la commande (transition Pending → Confirmed)
    /// </summary>
    public void Confirm()
    {
        // Règle métier : on ne peut confirmer que depuis Pending
        if (!Status.CanTransitionTo(OrderStatus.Confirmed))
            throw new InvalidOperationException(
                $"Impossible de confirmer une commande au statut {Status}. " +
                $"Seules les commandes Pending peuvent être confirmées.");

        // Règle métier : une commande vide ne peut être confirmée
        if (_items.Count == 0)
            throw new InvalidOperationException(
                "Impossible de confirmer une commande sans articles.");

        Status = OrderStatus.Confirmed;

        // Lever un événement
        AddDomainEvent(new OrderPlaced(Id, TotalAmount));
    }

    /// <summary>
    /// Marque la commande comme payée (transition Confirmed → Paid)
    /// </summary>
    public void MarkAsPaid()
    {
        if (!Status.CanTransitionTo(OrderStatus.Paid))
            throw new InvalidOperationException(
                $"Impossible de marquer comme payée une commande au statut {Status}.");

        Status = OrderStatus.Paid;
    }

    /// <summary>
    /// Annule la commande (depuis Pending ou Confirmed)
    /// </summary>
    /// <param name="reason">Raison de l'annulation (optionnel)</param>
    public void Cancel(string? reason = null)
    {
        if (!Status.CanTransitionTo(OrderStatus.Cancelled))
            throw new InvalidOperationException(
                $"Impossible d'annuler une commande au statut {Status}. " +
                $"Les commandes Paid ou déjà Cancelled ne peuvent être annulées.");

        Status = OrderStatus.Cancelled;

        // Lever un événement
        AddDomainEvent(new OrderCancelled(Id));
    }

    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    // MÉTHODES PRIVÉES (Logique interne)
    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

    /// <summary>
    /// Recalcule le montant total de la commande
    /// </summary>
    private void RecalculateTotal()
    {
        if (_items.Count == 0)
        {
            TotalAmount = new Money(0, "EUR");
            return;
        }

        // Somme de tous les LineTotal
        var total = _items
            .Select(item => item.LineTotal)
            .Aggregate((acc, current) => acc.Add(current));

        TotalAmount = total;
    }

    /// <summary>
    /// Ajoute un événement du domaine à la file d'attente
    /// </summary>
    private void AddDomainEvent(DomainEvent @event)
    {
        _domainEvents.Add(@event);
    }

    /// <summary>
    /// Vide la file d'événements (appelé après publication)
    /// </summary>
    public void ClearDomainEvents()
    {
        _domainEvents.Clear();
    }

    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    // CONSTRUCTEUR POUR EF CORE
    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

    /// <summary>
    /// Constructeur sans paramètres requis par EF Core
    /// </summary>
    private Order()
    {
        TotalAmount = null!;  // EF Core va initialiser
    }
}
```

**Concepts clés :**

1. **Aggregate Root** : `Order` contrôle toutes les `OrderItem`, on ne peut pas modifier un item directement
2. **Invariants protégés** : Impossible d'avoir une commande dans un état incohérent
3. **Domain Events** : Permet de notifier d'autres parties du système sans couplage
4. **Encapsulation totale** : Aucun setter public, que des méthodes métier explicites

**Checkpoint :** Vos entités compilent ? Testons mentalement :

```c#
var order = Order.Create(Guid.NewGuid());
order.AddItem(productId, 2, new Money(50, "EUR"));  // 100 EUR
order.Confirm();  // Status = Confirmed, événement levé
order.Cancel();   // Status = Cancelled
order.Confirm();  // Exception : transition interdite !
```

---

## Étape 4 : Domain Events

### Pourquoi des événements ?

Les **Domain Events** permettent de découpler le code :

- Quand une commande est placée, on peut envoyer un email... mais l'entité `Order` ne doit pas savoir comment !
- Solution : `Order` lève un événement `OrderPlaced`, et un handler ailleurs enverra l'email

### 4.1 Créer la classe de base

Créez le fichier `OrderService.Domain/Events/DomainEvent.cs`

```plantuml
@startuml
skinparam classAttributeIconSize 0

abstract class DomainEvent {
  +EventId : Guid
  +OccurredAt : DateTimeOffset
}

@enduml

```

```c#
namespace OrderService.Domain.Events;

/// <summary>
/// Classe de base abstraite pour tous les événements du domaine.
/// Un événement représente quelque chose qui s'est passé dans le passé.
/// </summary>
/// <remarks>
/// Caractéristiques d'un Domain Event :
/// - Immutable (record)
/// - Nommé au passé (OrderPlaced, OrderCancelled)
/// - Contient toutes les infos nécessaires pour réagir
/// - Ne contient PAS de logique métier
/// </remarks>
public abstract record DomainEvent
{
    /// <summary>
    /// Identifiant unique de l'événement (pour le déduplication)
    /// </summary>
    public Guid EventId { get; } = Guid.NewGuid();

    /// <summary>
    /// Date/heure UTC à laquelle l'événement s'est produit
    /// </summary>
    public DateTimeOffset OccurredAt { get; } = DateTimeOffset.UtcNow;
}
```

### 4.2 Créer les événements spécifiques

Créez le fichier `OrderService.Domain/Events/OrderPlaced.cs` :

```c#
namespace OrderService.Domain.Events;

using OrderService.Domain.ValueObjects;

/// <summary>
/// Événement levé quand une commande est confirmée (placée).
/// Peut déclencher : envoi d'email, déduction du stock, notification, etc.
/// </summary>
/// <param name="OrderId">Identifiant de la commande confirmée</param>
/// <param name="TotalAmount">Montant total de la commande</param>
public record OrderPlaced(Guid OrderId, Money TotalAmount) : DomainEvent;
```

Créez le fichier `OrderService.Domain/Events/OrderCancelled.cs` :

```c#
namespace OrderService.Domain.Events;

/// <summary>
/// Événement levé quand une commande est annulée.
/// Peut déclencher : remboursement, libération du stock, notification, etc.
/// </summary>
/// <param name="OrderId">Identifiant de la commande annulée</param>
public record OrderCancelled(Guid OrderId) : DomainEvent;
```

**Naming Convention :**

- Toujours au **passé** : `OrderPlaced`, `OrderCancelled` (pas `PlaceOrder`, `CancelOrder`)
- Pourquoi ? Parce qu'un événement décrit ce qui s'est **déjà** passé

**Utilisation future :**

```c#
// Dans un handler (Application layer)
public class OrderPlacedHandler
{
    public async Task Handle(OrderPlaced @event)
    {
        // Envoyer un email de confirmation
        await _emailService.SendOrderConfirmation(@event.OrderId);
        
        // Déduire du stock
        await _stockService.Reserve(@event.OrderId);
    }
}
```

> Le caractère `@` est utilisé ici car `event' est un mot réservé de c#

**Checkpoint :** Vos événements sont créés ? Le Domain layer est terminé !

---

## Étape 5 : Repository Pattern

### Qu'est-ce qu'un Repository ?

Le **Repository Pattern** abstrait l'accès aux données :

- Le Domain définit **l'interface** (le contrat)
- L'Infrastructure fournit **l'implémentation** (EF Core, Dapper, etc.)

**Avantages :**

- Le Domain ne dépend pas d'EF Core
- Facile à tester (mocks)
- Peut changer de technologie sans toucher au Domain

### 5.1 Créer l'interface Repository (dans Domain)

Créez le fichier `OrderService.Domain/Repositories/IOrderRepository.cs` :

```mermaid
classDiagram
    direction LR

    class IOrderRepository {
        <<interface>>
        +GetByIdAsync(orderId: Guid, cancellationToken: CancellationToken) Task~Order?~
        +GetByCustomerIdAsync(customerId: Guid, cancellationToken: CancellationToken) Task~List~Order~~
        +AddAsync(order: Order, cancellationToken: CancellationToken) Task
        +UpdateAsync(order: Order, cancellationToken: CancellationToken) Task
        +DeleteAsync(order: Order, cancellationToken: CancellationToken) Task
        +SaveChangesAsync(cancellationToken: CancellationToken) Task~int~
    }

    class Order
    class Guid
    class CancellationToken

    IOrderRepository ..> Order : uses
    IOrderRepository ..> Guid : uses
    IOrderRepository ..> CancellationToken : uses
```

```plantuml
@startuml
skinparam style strictuml
skinparam classAttributeIconSize 0

package "OrderService.Domain.Repositories" {

  interface IOrderRepository {

    + GetByIdAsync(
        orderId : Guid,
        cancellationToken : CancellationToken
      ) : Task<Order?>

    + GetByCustomerIdAsync(
        customerId : Guid,
        cancellationToken : CancellationToken
      ) : Task<List<Order>>

    + AddAsync(
        order : Order,
        cancellationToken : CancellationToken
      ) : Task

    + UpdateAsync(
        order : Order,
        cancellationToken : CancellationToken
      ) : Task

    + DeleteAsync(
        order : Order,
        cancellationToken : CancellationToken
      ) : Task

    + SaveChangesAsync(
        cancellationToken : CancellationToken
      ) : Task<int>
  }
}

package "OrderService.Domain.Entities" {
  class Order
}

class Guid
class CancellationToken

IOrderRepository ..> Order : uses
IOrderRepository ..> Guid : uses
IOrderRepository ..> CancellationToken : uses

@enduml
```

#### Interface `IOrderRepository` {collapsible="true"}}

```c#
namespace OrderService.Domain.Repositories;

using OrderService.Domain.Entities;

/// <summary>
/// Contrat pour la persistance des commandes.
/// Définit les opérations d'accès aux données sans spécifier comment.
/// </summary>
/// <remarks>
/// Pattern Repository :
/// - Abstrait la source de données
/// - Vocabulaire métier (pas de "SELECT", "INSERT")
/// - Interface dans Domain, implémentation dans Infrastructure
/// </remarks>
public interface IOrderRepository
{
    /// <summary>
    /// Récupère une commande par son identifiant
    /// </summary>
    /// <param name="orderId">Identifiant de la commande</param>
    /// <param name="cancellationToken">Token d'annulation</param>
    /// <returns>La commande si trouvée, null sinon</returns>
    Task<Order?> GetByIdAsync(Guid orderId, CancellationToken cancellationToken = default);

    /// <summary>
    /// Récupère toutes les commandes d'un client
    /// </summary>
    /// <param name="customerId">Identifiant du client</param>
    /// <param name="cancellationToken">Token d'annulation</param>
    /// <returns>Liste des commandes du client</returns>
    Task<List<Order>> GetByCustomerIdAsync(Guid customerId, CancellationToken cancellationToken = default);

    /// <summary>
    /// Ajoute une nouvelle commande
    /// </summary>
    /// <param name="order">La commande à ajouter</param>
    /// <param name="cancellationToken">Token d'annulation</param>
    Task AddAsync(Order order, CancellationToken cancellationToken = default);

    /// <summary>
    /// Met à jour une commande existante
    /// </summary>
    /// <param name="order">La commande à mettre à jour</param>
    /// <param name="cancellationToken">Token d'annulation</param>
    Task UpdateAsync(Order order, CancellationToken cancellationToken = default);

    /// <summary>
    /// Supprime une commande (soft delete recommandé en production)
    /// </summary>
    /// <param name="order">La commande à supprimer</param>
    /// <param name="cancellationToken">Token d'annulation</param>
    Task DeleteAsync(Order order, CancellationToken cancellationToken = default);

    /// <summary>
    /// Sauvegarde tous les changements en attente (Unit of Work)
    /// </summary>
    /// <param name="cancellationToken">Token d'annulation</param>
    /// <returns>Nombre d'entités affectées</returns>
    Task<int> SaveChangesAsync(CancellationToken cancellationToken = default);
}
```

**Points importants :**

- Vocabulaire métier : `GetByIdAsync`, pas `SelectById`
- Pas de détails techniques : on ne sait pas si c'est SQL, MongoDB, etc.
- `CancellationToken` : permet d'annuler les requêtes longues

### 5.2 Créer le DbContext (dans Infrastructure)

Créez le fichier `OrderService.Infrastructure/Persistence/OrderDbContext.cs` :

**La classe `OrderDBContext`**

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

class OrderDbContext {
    + Orders : DbSet<Order>
    --
    + OrderDbContext(options : DbContextOptions<OrderDbContext>)
    --
    # OnModelCreating(modelBuilder : ModelBuilder) : void
}

class "DbContext" as DbContext <<EF Core>> {
}

class Order <<Entity>> {
    + Id : Guid
    + CustomerId : Guid
    + Status : OrderStatus
    + TotalAmount : Money
    + OrderDate : DateTime
    + DomainEvents : List<IDomainEvent>
    - _items : List<OrderItem>
}

class OrderItem <<Entity>> {
    + Id : Guid
    + UnitPrice : Money
    + LineTotal : Money
    ~ «shadow» OrderId : Guid
}

class Money <<Value Object>> {
    + Amount : decimal
    + Currency : string
}

enum OrderStatus {
    Pending = 0
    Confirmed = 1
    ...
}

OrderDbContext --|> DbContext
OrderDbContext "1" --> "*" Order : Orders (DbSet)
Order "1" *-- "*" OrderItem : _items\n«backing field»
Order *-- Money : TotalAmount\n«owned»
OrderItem *-- Money : UnitPrice\n«owned»
Order --> OrderStatus : Status

note top of OrderDbContext
  Contexte EF Core principal.
  Configure le mapping objet-relationnel
  via la **Fluent API** dans OnModelCreating.
end note

note right of OrderDbContext::Orders
  **DbSet** = représentation en mémoire de la table **Orders**.
  Pas de DbSet<OrderItem> car les items sont
  toujours accédés via leur Order parent.
  EF Core crée quand même la table automatiquement.
end note

note right of OrderDbContext::OnModelCreating
  Centralise toute la configuration du mapping :
  - Clés primaires & index
  - Conversion de types
  - Owned Entities (Value Objects)
  - Relations & clés étrangères
end note

note bottom of Order
  **Clé primaire** : HasKey(o => o.Id)
  **Index** : HasIndex(o => o.CustomerId) pour les recherches rapides.
  **Status** converti en int (.HasConversion<int>()).
  **DomainEvents** ignoré (non persisté).
  **TotalAmount** aplati dans la table Orders
  via OwnsOne → colonnes "TotalAmount" et "Currency".
end note

note bottom of OrderItem
  **Clé primaire** : HasKey(i => i.Id)
  **OrderId** est une **shadow property** (pas de propriété C#,
  mais colonne existante en DB).
  **UnitPrice** aplati via OwnsOne → colonnes "UnitPrice" et "Currency".
  **LineTotal** ignoré car propriété calculée (non stockée).
end note

note right of Order::"_items"
  Relation **One-to-Many** configurée via le
  **backing field privé** "_items".
  **WithOne()** : OrderItem n'a pas de navigation inverse.
  **HasForeignKey("OrderId")** : shadow property.
  **Cascade Delete** : les items sont supprimés
  automatiquement avec leur Order parent.
end note

note right of Money
  **Value Object** mappé en **Owned Entity Type**.
  Pas de table dédiée : ses propriétés sont
  "flatées" directement dans la table parente.
  Amount → HasPrecision(18, 2)
  Currency → MaxLength(3), ISO 4217 (EUR, USD…)
end note

@enduml
```

**Les entités mappées**

```plantuml
@startuml

skinparam classAttributeIconSize 0

enum OrderStatus {
    Pending = 0
    Confirmed = 1
}

class Money {
    +Amount : decimal
    +Currency : string
}

class Order {
    +Id : Guid
    +CustomerId : Guid
    +Status : OrderStatus
    +TotalAmount : Money
    +DomainEvents : List<DomainEvent>
    -_items : List<OrderItem>
}

class OrderItem {
    +Id : Guid
    +UnitPrice : Money
    +LineTotal : decimal
}

Order "1" *-- "0..*" OrderItem : _items (backing field)
Order *-- Money : TotalAmount
OrderItem *-- Money : UnitPrice
Order --> OrderStatus : Status

@enduml
```

#### DbContext `OrderDbContext` {collapsible="true"}

```c#
namespace OrderService.Infrastructure.Persistence;

using Microsoft.EntityFrameworkCore;
using OrderService.Domain.Entities;
using OrderService.Domain.ValueObjects;

/// <summary>
/// Contexte de base de données pour les commandes.
/// Configure le mapping objet-relationnel avec EF Core.
/// </summary>
public class OrderDbContext : DbContext
{
    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    // DBSETS (Collections en mémoire = tables en DB)
    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

    /// <summary>
    /// Table des commandes
    /// </summary>
    public DbSet<Order> Orders { get; set; } = null!;

    /// <summary>
    /// Table des lignes de commande (pas besoin de DbSet si pas d'accès direct)
    /// EF Core va la créer automatiquement via la navigation d'Order
    /// </summary>
    // public DbSet<OrderItem> OrderItems { get; set; } = null!;

    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    // CONSTRUCTEUR
    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

    public OrderDbContext(DbContextOptions<OrderDbContext> options) : base(options)
    {
    }

    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    // CONFIGURATION DU MAPPING (Fluent API)
    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

    /// <summary>
    /// Configure le mapping entre les entités C# et les tables SQL
    /// </summary>
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);

        // ────────────────────────────────────────────────────────────────
        // Configuration de l'entité Order
        // ────────────────────────────────────────────────────────────────

        var orderEntity = modelBuilder.Entity<Order>();

        // Clé primaire
        orderEntity.HasKey(o => o.Id);

        // Index sur CustomerId pour les recherches rapides
        orderEntity.HasIndex(o => o.CustomerId);

        // Conversion de l'enum OrderStatus en int pour la DB
        orderEntity
            .Property(o => o.Status)
            .HasConversion<int>();  // Pending=0, Confirmed=1, etc.

        // ────────────────────────────────────────────────────────────────
        // Mapping du Value Object Money (Owned Entity Type)
        // ────────────────────────────────────────────────────────────────

        // TotalAmount est un Value Object, on le "flatten" dans la table Order
        orderEntity.OwnsOne(o => o.TotalAmount, money =>
        {
            // Colonnes dans la table Orders :
            // - TotalAmount (decimal)
            // - Currency (string)
            money.Property(m => m.Amount)
                .HasColumnName("TotalAmount")
                .HasPrecision(18, 2);  // 2 décimales pour les montants

            money.Property(m => m.Currency)
                .HasColumnName("Currency")
                .HasMaxLength(3)  // ISO 4217 : EUR, USD, etc.
                .IsRequired();
        });

        // ────────────────────────────────────────────────────────────────
        // Relation Order → OrderItems (One-to-Many)
        // ────────────────────────────────────────────────────────────────

        // Accès via le backing field privé _items
        orderEntity
            .HasMany<OrderItem>("_items")  // Nom du champ privé
            .WithOne()  // OrderItem n'a pas de navigation vers Order
            .HasForeignKey("OrderId")  // Clé étrangère (shadow property)
            .OnDelete(DeleteBehavior.Cascade);  // Supprimer les items si on supprime l'order

        // Ignorer les domain events (pas persistés)
        orderEntity.Ignore(o => o.DomainEvents);

        // ────────────────────────────────────────────────────────────────
        // Configuration de l'entité OrderItem
        // ────────────────────────────────────────────────────────────────

        var orderItemEntity = modelBuilder.Entity<OrderItem>();

        // Clé primaire
        orderItemEntity.HasKey(i => i.Id);

        // Shadow property pour la clé étrangère
        orderItemEntity.Property<Guid>("OrderId");

        // Mapping du Value Object UnitPrice
        orderItemEntity.OwnsOne(i => i.UnitPrice, money =>
        {
            money.Property(m => m.Amount)
                .HasColumnName("UnitPrice")
                .HasPrecision(18, 2);

            money.Property(m => m.Currency)
                .HasColumnName("Currency")
                .HasMaxLength(3)
                .IsRequired();
        });

        // Ignorer la propriété calculée LineTotal (pas stockée)
        orderItemEntity.Ignore(i => i.LineTotal);
    }
}
```

**Concepts EF Core importants :**

1. **OwnsOne** : Pour les Value Objects, on "flatten" les propriétés dans la table parente
2. **Shadow Properties** : EF Core crée automatiquement `OrderId` dans OrderItem sans qu'on l'ajoute à la classe
3. **Backing Fields** : Accès au champ privé `_items` pour respecter l'encapsulation
4. **Ignore** : Les propriétés calculées ne sont pas stockées

### 5.3 Implémenter le Repository (dans Infrastructure)

Créez le fichier `OrderService.Infrastructure/Repositories/OrderRepository.cs` :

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

class OrderRepository {
    - _context : OrderDbContext
    --
    + OrderRepository(context : OrderDbContext)
    --
    + GetByIdAsync(orderId : Guid, cancellationToken : CancellationToken) : Task<Order?>
    + GetByCustomerIdAsync(customerId : Guid, cancellationToken : CancellationToken) : Task<List<Order>>
    --
    + AddAsync(order : Order, cancellationToken : CancellationToken) : Task
    + UpdateAsync(order : Order, cancellationToken : CancellationToken) : Task
    + DeleteAsync(order : Order, cancellationToken : CancellationToken) : Task
    --
    + SaveChangesAsync(cancellationToken : CancellationToken) : Task<int>
}

interface IOrderRepository {
    + GetByIdAsync(orderId : Guid, ...) : Task<Order?>
    + GetByCustomerIdAsync(customerId : Guid, ...) : Task<List<Order>>
    + AddAsync(order : Order, ...) : Task
    + UpdateAsync(order : Order, ...) : Task
    + DeleteAsync(order : Order, ...) : Task
    + SaveChangesAsync(...) : Task<int>
}

class OrderDbContext {}
class Order {}

OrderRepository ..|> IOrderRepository : implémente
OrderRepository --> OrderDbContext : utilise
OrderRepository ..> Order : manipule

note right of OrderRepository::GetByIdAsync
  Utilise **Include("_items")** pour le eager loading
  de la collection privée _items.
  Sans ça, les OrderItems ne seraient pas chargés.
end note

note right of OrderRepository::GetByCustomerIdAsync
  Retourne les commandes triées par date décroissante
  (plus récentes en premier) via **OrderByDescending**.
end note

note right of OrderRepository::AddAsync
  **Add()** marque uniquement l'entité "à insérer".
  Aucune requête SQL n'est envoyée ici.
  Il faut appeler **SaveChangesAsync()** pour persister.
end note

note right of OrderRepository::UpdateAsync
  EF Core utilise le **Change Tracking** automatiquement.
  **Update()** est souvent superflu si l'entité
  est déjà suivie par le contexte.
  Méthode synchrone → retourne Task.CompletedTask.
end note

note right of OrderRepository::DeleteAsync
  Effectue un **hard delete**.
  En production, préférer un **soft delete**
  avec un flag IsDeleted pour conserver l'historique.
  Méthode synchrone → retourne Task.CompletedTask.
end note

note right of OrderRepository::SaveChangesAsync
  Point central du **Unit of Work**.
  C'est ici que toutes les requêtes SQL sont
  générées et exécutées en **une seule transaction**
  (regroupement de tous les Add/Update/Remove).
end note

note top of OrderRepository
  Implémentation EF Core du repository Order.
  Traduit les opérations métier en requêtes SQL.
  Injecté via le constructeur (DI).
end note

@enduml
```

#### Repository `OrderRepository` {collapsible="true"}

```c#
namespace OrderService.Infrastructure.Repositories;

using Microsoft.EntityFrameworkCore;
using OrderService.Domain.Entities;
using OrderService.Domain.Repositories;
using OrderService.Infrastructure.Persistence;

/// <summary>
/// Implémentation du repository Order utilisant Entity Framework Core.
/// Traduit les opérations métier en requêtes SQL.
/// </summary>
public class OrderRepository : IOrderRepository
{
    private readonly OrderDbContext _context;

    /// <summary>
    /// Constructeur avec injection du DbContext
    /// </summary>
    public OrderRepository(OrderDbContext context)
    {
        _context = context ?? throw new ArgumentNullException(nameof(context));
    }

    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    // MÉTHODES DE LECTURE
    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

    /// <inheritdoc />
    public async Task<Order?> GetByIdAsync(Guid orderId, CancellationToken cancellationToken = default)
    {
        // Include() charge les OrderItems en même temps (eager loading)
        // Sans ça, _items serait vide !
        return await _context.Orders
            .Include("_items")  // Charge la collection privée _items
            .FirstOrDefaultAsync(o => o.Id == orderId, cancellationToken);
    }

    /// <inheritdoc />
    public async Task<List<Order>> GetByCustomerIdAsync(
        Guid customerId,
        CancellationToken cancellationToken = default)
    {
        return await _context.Orders
            .Include("_items")
            .Where(o => o.CustomerId == customerId)
            .OrderByDescending(o => o.OrderDate)  // Plus récentes d'abord
            .ToListAsync(cancellationToken);
    }

    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    // MÉTHODES D'ÉCRITURE
    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

    /// <inheritdoc />
    public async Task AddAsync(Order order, CancellationToken cancellationToken = default)
    {
        // Add() marque l'entité comme "à insérer"
        // Les changements ne sont pas encore en DB !
        await _context.Orders.AddAsync(order, cancellationToken);

        // Pour persister, il faut appeler SaveChangesAsync()
    }

    /// <inheritdoc />
    public Task UpdateAsync(Order order, CancellationToken cancellationToken = default)
    {
        // EF Core suit automatiquement les changements (Change Tracking)
        // Si l'entité est déjà trackée, Update() n'est même pas nécessaire !

        _context.Orders.Update(order);

        // Méthode synchrone car EF Core ne fait qu'un marquage en mémoire
        return Task.CompletedTask;
    }

    /// <inheritdoc />
    public Task DeleteAsync(Order order, CancellationToken cancellationToken = default)
    {
        // En production, préférer un "soft delete" (flag IsDeleted)
        _context.Orders.Remove(order);

        return Task.CompletedTask;
    }

    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    // UNIT OF WORK
    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

    /// <inheritdoc />
    public async Task<int> SaveChangesAsync(CancellationToken cancellationToken = default)
    {
        // C'est ICI que les requêtes SQL sont générées et exécutées !
        // Toutes les Add/Update/Remove sont regroupées en une transaction
        return await _context.SaveChangesAsync(cancellationToken);
    }
}
```

**Pattern Unit of Work :**

```c#
// MAUVAIS ne pas appeller SaveChangesAsync à chaque opération
await repo.AddAsync(order1);
await repo.SaveChangesAsync();  // Transaction prématurée

await repo.AddAsync(order2);
await repo.SaveChangesAsync();  // Inefficace

// BON : une seule transaction à la fin
await repo.AddAsync(order1);
await repo.AddAsync(order2);
await repo.SaveChangesAsync();  // Une seule transaction
```

### 5.4 Enregistrer dans la Dependency Injection

Créez le fichier `OrderService.Infrastructure/DependencyInjection.cs` :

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

class DependencyInjection <<static>> {
    + {static} AddInfrastructure(services : IServiceCollection, configuration : IConfiguration) : IServiceCollection
}

interface IServiceCollection <<Microsoft.Extensions.DI>> {}
interface IConfiguration <<Microsoft.Extensions.Configuration>> {}
class OrderDbContext {}
interface IOrderRepository {}
class OrderRepository {}

DependencyInjection ..> IServiceCollection : étend (extension method)
DependencyInjection ..> IConfiguration : lit
DependencyInjection ..> OrderDbContext : enregistre
DependencyInjection ..> IOrderRepository : lie
DependencyInjection ..> OrderRepository : implémentation

note top of DependencyInjection
  Classe **statique** d'extension.
  Point d'entrée unique pour enregistrer
  tous les services de la couche Infrastructure
  dans le conteneur DI de l'application.
  Appelée au démarrage dans **Program.cs** :
  builder.Services.AddInfrastructure(configuration)
end note

note right of DependencyInjection::AddInfrastructure
  Retourne **IServiceCollection** pour permettre
  le chaînage de méthodes (fluent builder pattern) :
  services.AddInfrastructure(config)
          .AddApplication()
          .AddPresentation()
end note

note bottom of OrderDbContext
  Enregistré via **AddDbContext<OrderDbContext>**.
  Connection string récupérée depuis appsettings.json
  à la clé **"OrderDb"**.
  Lance une **InvalidOperationException** si absente
  (fail-fast : évite un crash tardif difficile à diagnostiquer).
  
  Base de données configurée : **SQLite**
  (facilement remplaçable par SQL Server, PostgreSQL…
  grâce à l'abstraction EF Core).
  
  En mode **DEBUG** uniquement :
  - EnableSensitiveDataLogging → affiche les valeurs
    des paramètres SQL dans les logs
  - EnableDetailedErrors → messages d'erreur enrichis
  ⚠ Ne jamais activer ces options en production
    (fuite de données sensibles).
end note

note bottom of IOrderRepository
  Enregistré en **Scoped** :
  une seule instance créée par requête HTTP,
  partagée entre tous les services de cette requête.
  
  **IOrderRepository** ──► **OrderRepository**
  
  Le code applicatif dépend de l'interface (abstraction),
  jamais de l'implémentation concrète.
  → Respecte le principe **DIP** (Dependency Inversion).
end note

@enduml
```

#### **Le code de `DependencyInjection.cs`** {collapsible="true"}

```c#
namespace OrderService.Infrastructure;

using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using OrderService.Domain.Repositories;
using OrderService.Infrastructure.Persistence;
using OrderService.Infrastructure.Repositories;

/// <summary>
/// Extension methods pour configurer l'Infrastructure dans la DI
/// </summary>
public static class DependencyInjection
{
    /// <summary>
    /// Enregistre tous les services de l'Infrastructure
    /// </summary>
    public static IServiceCollection AddInfrastructure(
        this IServiceCollection services,
        IConfiguration configuration)
    {
        // ────────────────────────────────────────────────────────────────
        // Configuration du DbContext
        // ────────────────────────────────────────────────────────────────

        services.AddDbContext<OrderDbContext>(options =>
        {
            // Récupère la connection string depuis appsettings.json
            var connectionString = configuration.GetConnectionString("OrderDb")
                ?? throw new InvalidOperationException(
                    "La chaîne de connexion 'OrderDb' est manquante dans appsettings.json");

            // Configure SQLite (peut être changé pour SQL Server, PostgreSQL, etc.)
            options.UseSqlite(connectionString);

            // En développement : afficher les requêtes SQL dans la console
            #if DEBUG
            options.EnableSensitiveDataLogging();
            options.EnableDetailedErrors();
            #endif
        });

        // ────────────────────────────────────────────────────────────────
        // Enregistrement des Repositories
        // ────────────────────────────────────────────────────────────────

        // Scoped : une instance par requête HTTP
        services.AddScoped<IOrderRepository, OrderRepository>();

        return services;
    }
}
```

**Checkpoint :** L'Infrastructure est prête ! Passons à la couche Application.

---

## Étape 6 : CQRS Manuel

### Qu'est-ce que CQRS ?

**CQRS = Command Query Responsibility Segregation**

Principe : séparer les opérations d'écriture (Commands) des opérations de lecture (Queries).

**Pourquoi ?**

- **Commands** : modifient l'état, règles métier complexes, retournent peu/pas de données
- **Queries** : lisent l'état, optimisées pour l'affichage, pas de règles métier

```mermaid
flowchart TD
    A[Command<br>CreateOrder] --> B[Handler<br>Use Case]
    B --> C[Repository<br>Write]

    D[Query<br>GetOrderById] --> E[Handler<br>Use Case]
    E --> F[Repository<br>Read]
```


### 6.1 Créer les DTOs (Data Transfer Objects)

Créez le fichier `OrderService.Application/Dtos/OrderDto.cs`

```plantuml
@startuml

class OrderDto {
    +Id : Guid
    +CustomerId : Guid
    +OrderDate : DateTimeOffset
    +Status : string
    +TotalAmount : decimal
    +Currency : string
    +Items : List<OrderItemDto>
}

class OrderItemDto {
    +Id : Guid
    +ProductId : Guid
    +Quantity : int
    +UnitPrice : decimal
    +Currency : string
    +LineTotal : decimal
}

OrderDto "1" *-- "0..*" OrderItemDto : contains

@enduml
```

```c#
namespace OrderService.Application.Dtos;

/// <summary>
/// DTO pour représenter une commande côté API (lecture).
/// Simplifié par rapport à l'entité Order du Domain.
/// </summary>
public class OrderDto
{
    /// <summary>
    /// Identifiant de la commande
    /// </summary>
    public Guid Id { get; init; }

    /// <summary>
    /// Identifiant du client
    /// </summary>
    public Guid CustomerId { get; init; }

    /// <summary>
    /// Date de création
    /// </summary>
    public DateTimeOffset OrderDate { get; init; }

    /// <summary>
    /// Statut actuel (Pending, Confirmed, Paid, Cancelled)
    /// </summary>
    public string Status { get; init; } = string.Empty;

    /// <summary>
    /// Montant total
    /// </summary>
    public decimal TotalAmount { get; init; }

    /// <summary>
    /// Devise du montant total
    /// </summary>
    public string Currency { get; init; } = string.Empty;

    /// <summary>
    /// Lignes de commande
    /// </summary>
    public List<OrderItemDto> Items { get; init; } = new();
}

/// <summary>
/// DTO pour représenter une ligne de commande
/// </summary>
public class OrderItemDto
{
    public Guid Id { get; init; }
    public Guid ProductId { get; init; }
    public int Quantity { get; init; }
    public decimal UnitPrice { get; init; }
    public string Currency { get; init; } = string.Empty;
    public decimal LineTotal { get; init; }
}
```

**Pourquoi des DTOs ?**

- Ne pas exposer directement les entités Domain (couplage)
- Contrôler exactement quelles données sont exposées
- Format adapté au client (JSON, XML, etc.)

### 6.2 Créer la Command CreateOrder

Créez le fichier `OrderService.Application/Commands/CreateOrderCommand.cs` :

```c#
namespace OrderService.Application.Commands;

/// <summary>
/// Command pour créer une nouvelle commande.
/// Représente l'intention de l'utilisateur.
/// </summary>
/// <remarks>
/// Immutable (record) pour éviter les modifications accidentelles.
/// Contient UNIQUEMENT les données nécessaires, pas de logique.
/// </remarks>
public record CreateOrderCommand(
    Guid CustomerId,
    Guid ProductId,
    int Quantity,
    decimal UnitPrice,
    string Currency
);
```

### 6.3 Créer le Handler CreateOrderCommandHandler

Créez le fichier `OrderService.Application/Commands/CreateOrderCommandHandler.cs` :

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

class CreateOrderCommandHandler {
    - _orderRepository : IOrderRepository
    --
    + CreateOrderCommandHandler(orderRepository : IOrderRepository)
    --
    + Handle(command : CreateOrderCommand, cancellationToken : CancellationToken) : Task<Guid>
}

class CreateOrderCommand {
    + CustomerId : Guid
    + ProductId : Guid
    + UnitPrice : decimal
    + Currency : string
    + Quantity : int
}

class Money <<Value Object>> {
    + Amount : decimal
    + Currency : string
}

class Order <<Entity>> {
    + Id : Guid
    + {static} Create(customerId : Guid) : Order
    + AddItem(productId, quantity, unitPrice) : void
    + Confirm() : void
}

interface IOrderRepository {
    + AddAsync(order : Order, ...) : Task
    + SaveChangesAsync(...) : Task<int>
}

CreateOrderCommandHandler --> IOrderRepository : dépend de
CreateOrderCommandHandler ..> CreateOrderCommand : consomme
CreateOrderCommandHandler ..> Money : crée
CreateOrderCommandHandler ..> Order : orchestre

note top of CreateOrderCommandHandler
  **Handler** du cas d'usage "Créer une commande".
  Appartient à la couche **Application**.
  Orchestre les appels dans l'ordre sans
  contenir lui-même de logique métier :
  celle-ci reste dans les **Entités** et **Value Objects**.
end note

note right of CreateOrderCommandHandler::Handle
  Retourne uniquement le **Guid** de la commande créée,
  jamais l'entité complète.
  Cela évite de coupler l'appelant à la structure
  interne du domaine (principe de moindre exposition).
end note

note bottom of CreateOrderCommand
  **Étape 1 — Validation applicative**
  Vérifie que CustomerId et ProductId
  ne sont pas des Guid.Empty.
  ⚠ Ce ne sont pas des règles métier :
  juste des gardes-fous avant d'entrer
  dans le domaine.
end note

note bottom of Money
  **Étape 2 — Création du Value Object**
  new Money(amount, currency)
  Si les valeurs sont invalides (montant négatif,
  devise inconnue…), Money lève lui-même
  une exception → validation métier déléguée
  au Value Object.
end note

note bottom of Order
  **Étape 3 — Factory Method**
  Order.Create(customerId) : garantit qu'une Order
  est toujours créée dans un état valide.
  
  **Étape 4 — AddItem**
  Les règles métier (quantité > 0, prix valide…)
  sont encapsulées dans Order.AddItem,
  pas dans le Handler.
  
  **Étape 5 — Confirm**
  Déclenche une transition d'état
  et lève l'événement **OrderPlaced**.
  ⚠ TODO : les DomainEvents ne sont pas encore
  publiés (prévu avec l'Event Sourcing).
end note

note right of IOrderRepository
  **Étape 6 — Persistance en 2 temps**
  AddAsync → marque l'entité "à insérer" en mémoire.
  SaveChangesAsync → génère et exécute le SQL
  (pattern **Unit of Work**).
  Les deux appels sont nécessaires.
end note

@enduml
```

#### Handler `CreateOrderCommandHandler` {collapsible="true"}

```c#
namespace OrderService.Application.Commands;

using OrderService.Domain.Entities;
using OrderService.Domain.Repositories;
using OrderService.Domain.ValueObjects;

/// <summary>
/// Handler pour traiter la command CreateOrder.
/// Contient toute la logique d'orchestration du cas d'usage.
/// </summary>
public class CreateOrderCommandHandler
{
    private readonly IOrderRepository _orderRepository;

    /// <summary>
    /// Constructeur avec injection des dépendances
    /// </summary>
    public CreateOrderCommandHandler(IOrderRepository orderRepository)
    {
        _orderRepository = orderRepository ?? throw new ArgumentNullException(nameof(orderRepository));
    }

    /// <summary>
    /// Traite la command et retourne l'ID de la commande créée
    /// </summary>
    /// <exception cref="ArgumentException">Si les données sont invalides</exception>
    public async Task<Guid> Handle(
        CreateOrderCommand command,
        CancellationToken cancellationToken = default)
    {
        // ────────────────────────────────────────────────────────────────
        // 1 VALIDATION (règles applicatives, pas métier)
        // ────────────────────────────────────────────────────────────────

        if (command.CustomerId == Guid.Empty)
            throw new ArgumentException("CustomerId invalide", nameof(command.CustomerId));

        if (command.ProductId == Guid.Empty)
            throw new ArgumentException("ProductId invalide", nameof(command.ProductId));

        // Les autres validations sont dans les Value Objects et Entités

        // ────────────────────────────────────────────────────────────────
        // 2 CRÉATION DES VALUE OBJECTS
        // ────────────────────────────────────────────────────────────────

        var unitPrice = new Money(command.UnitPrice, command.Currency);
        // ↑ Si invalide, Money lève une exception

        // ────────────────────────────────────────────────────────────────
        // 3 CRÉATION DE L'ENTITÉ (via Factory Method)
        // ────────────────────────────────────────────────────────────────

        var order = Order.Create(command.CustomerId);

        // ────────────────────────────────────────────────────────────────
        // 4 AJOUT DES ITEMS (règles métier dans Order.AddItem)
        // ────────────────────────────────────────────────────────────────

        order.AddItem(command.ProductId, command.Quantity, unitPrice);

        // On pourrait ajouter d'autres items ici

        // ────────────────────────────────────────────────────────────────
        // 5 CONFIRMATION (transition d'état)
        // ────────────────────────────────────────────────────────────────

        order.Confirm();
        // ↑ Lève l'événement OrderPlaced

        // ────────────────────────────────────────────────────────────────
        // 6 PERSISTANCE
        // ────────────────────────────────────────────────────────────────

        await _orderRepository.AddAsync(order, cancellationToken);
        await _orderRepository.SaveChangesAsync(cancellationToken);

        // TODO : Publier les domain events ici (voir Event Sourcing)

        // ────────────────────────────────────────────────────────────────
        // 7 RETOUR (juste l'ID, pas toute l'entité)
        // ────────────────────────────────────────────────────────────────

        return order.Id;
    }
}
```

**Responsabilités du Handler :**

1. **Validation** (règles applicatives)
2. **Orchestration** (coordonne Domain + Infrastructure)
3. **Persistance** (via le Repository)
4. **Retour** (DTO ou ID)

**Ce que le Handler NE fait PAS :**

- Logique métier (c'est dans le Domain)
- Accès direct à la DB (c'est dans le Repository)
- Gestion d'erreurs HTTP (c'est dans le Controller)

### 6.4 Créer la Query GetOrderById

Créez le fichier `OrderService.Application/Queries/GetOrderByIdQuery.cs` :

```c#
namespace OrderService.Application.Queries;

/// <summary>
/// Query pour récupérer une commande par son ID.
/// Représente une demande de lecture.
/// </summary>
public record GetOrderByIdQuery(Guid OrderId);
```

### 6.5 Créer le Handler GetOrderByIdQueryHandler

Créez le fichier `OrderService.Application/Queries/GetOrderByIdQueryHandler.cs` :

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

class GetOrderByIdQueryHandler {
    - _orderRepository : IOrderRepository
    --
    + GetOrderByIdQueryHandler(orderRepository : IOrderRepository)
    --
    + Handle(query : GetOrderByIdQuery, cancellationToken : CancellationToken) : Task<OrderDto?>
}

class GetOrderByIdQuery {
    + OrderId : Guid
}

class OrderDto {
    + Id : Guid
    + CustomerId : Guid
    + OrderDate : DateTime
    + Status : string
    + TotalAmount : decimal
    + Currency : string
    + Items : List<OrderItemDto>
}

class OrderItemDto {
    + Id : Guid
    + ProductId : Guid
    + Quantity : int
    + UnitPrice : decimal
    + Currency : string
    + LineTotal : decimal
}

class Order <<Entity>> {
    + Id : Guid
    + CustomerId : Guid
    + OrderDate : DateTime
    + Status : OrderStatus
    + TotalAmount : Money
    + Items : IReadOnlyList<OrderItem>
}

interface IOrderRepository {
    + GetByIdAsync(orderId : Guid, ...) : Task<Order?>
}

GetOrderByIdQueryHandler --> IOrderRepository : dépend de
GetOrderByIdQueryHandler ..> GetOrderByIdQuery : consomme
GetOrderByIdQueryHandler ..> Order : lit
GetOrderByIdQueryHandler ..> OrderDto : produit
OrderDto "1" *-- "*" OrderItemDto : Items

note top of GetOrderByIdQueryHandler
  **Handler** du cas d'usage "Lire une commande par ID".
  Appartient à la couche **Application** (côté Query du CQRS).
  Ses deux seules responsabilités :
  récupérer l'entité via le repository,
  puis la projeter en DTO.
  Aucune logique métier ici.
end note

note right of GetOrderByIdQueryHandler::Handle
  Retourne **null** si la commande n'existe pas,
  plutôt que de lever une exception.
  C'est au **appelant** (Controller, Endpoint…)
  de décider quoi faire (404, message d'erreur…).
end note

note bottom of GetOrderByIdQuery
  **Étape 1 — Récupération**
  Appel à GetByIdAsync avec l'OrderId de la query.
  Si le repository retourne null,
  le handler retourne null immédiatement
  sans tenter de mapper.
end note

note bottom of Order
  **Étape 2 — Mapping / Projection**
  L'entité Order (domaine) est transformée
  en OrderDto (contrat applicatif).
  Ce mapping isole la couche présentation
  des détails internes du domaine :
  - **Status** : enum → string (.ToString())
  - **TotalAmount** : Money → decimal + string
  - **Items** : IReadOnlyList<OrderItem> → List<OrderItemDto>
  Chaque OrderItem est projeté via un .Select().
end note

note right of OrderDto
  **DTO (Data Transfer Object)**
  Contrat de sortie stable, indépendant
  du modèle de domaine.
  Les types sont volontairement simples
  (string, decimal) pour faciliter
  la sérialisation JSON.
  Toute évolution interne du domaine
  n'impacte pas ce contrat tant
  que le mapping est maintenu.
end note

note right of OrderItemDto
  **LineTotal** est une propriété calculée
  dans le domaine (UnitPrice × Quantity).
  Elle est ici aplatie en simple decimal,
  le consommateur du DTO n'a pas besoin
  de connaître le Value Object Money.
end note

@enduml
```


#### Handler `GetOrderByIdQueryHandler` {collapsible="true"}

```c#
namespace OrderService.Application.Queries;

using OrderService.Application.Dtos;
using OrderService.Domain.Repositories;

/// <summary>
/// Handler pour traiter la query GetOrderById.
/// Responsable de mapper l'entité Domain vers un DTO.
/// </summary>
public class GetOrderByIdQueryHandler
{
    private readonly IOrderRepository _orderRepository;

    public GetOrderByIdQueryHandler(IOrderRepository orderRepository)
    {
        _orderRepository = orderRepository ?? throw new ArgumentNullException(nameof(orderRepository));
    }

    /// <summary>
    /// Traite la query et retourne le DTO
    /// </summary>
    /// <returns>OrderDto si trouvé, null sinon</returns>
    public async Task<OrderDto?> Handle(
        GetOrderByIdQuery query,
        CancellationToken cancellationToken = default)
    {
        // ────────────────────────────────────────────────────────────────
        // 1 RÉCUPÉRATION depuis le Repository
        // ────────────────────────────────────────────────────────────────

        var order = await _orderRepository.GetByIdAsync(query.OrderId, cancellationToken);

        if (order == null)
            return null;

        // ────────────────────────────────────────────────────────────────
        // 2 MAPPING vers DTO (projection)
        // ────────────────────────────────────────────────────────────────

        var dto = new OrderDto
        {
            Id = order.Id,
            CustomerId = order.CustomerId,
            OrderDate = order.OrderDate,
            Status = order.Status.ToString(),  // Enum → string
            TotalAmount = order.TotalAmount.Amount,
            Currency = order.TotalAmount.Currency,
            Items = order.Items.Select(item => new OrderItemDto
            {
                Id = item.Id,
                ProductId = item.ProductId,
                Quantity = item.Quantity,
                UnitPrice = item.UnitPrice.Amount,
                Currency = item.UnitPrice.Currency,
                LineTotal = item.LineTotal.Amount
            }).ToList()
        };

        return dto;
    }
}
```

**Pourquoi mapper manuellement ?**

- Contrôle total sur ce qui est exposé
- Pas de dépendance à AutoMapper (simplicité)
- Facilite les projections complexes

**Alternative avec AutoMapper :**

```c#
var dto = _mapper.Map<OrderDto>(order);
```

**Checkpoint :** CQRS est en place ! Passons à l'API.

---

## Étape 7 : API et Tests

### 7.1 Créer le Controller

Créez le fichier `OrderService.Presentation/Controllers/OrdersController.cs` :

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
    - _createOrderHandler : CreateOrderCommandHandler
    - _getOrderByIdHandler : GetOrderByIdQueryHandler
    --
    + OrdersController(createOrderHandler, getOrderByIdHandler)
    --
    + CreateOrder(command : CreateOrderCommand, cancellationToken) : Task<IActionResult>
    + GetOrderById(id : Guid, cancellationToken) : Task<IActionResult>
}

class "ControllerBase" as ControllerBase <<ASP.NET Core>> {}

class CreateOrderCommandHandler {
    + Handle(command, cancellationToken) : Task<Guid>
}

class GetOrderByIdQueryHandler {
    + Handle(query, cancellationToken) : Task<OrderDto?>
}

class CreateOrderCommand {
    + CustomerId : Guid
    + ProductId : Guid
    + UnitPrice : decimal
    + Currency : string
    + Quantity : int
}

class GetOrderByIdQuery {
    + OrderId : Guid
}

class OrderDto {}

class CreateOrderResponse {
    + OrderId : Guid
}

OrdersController --|> ControllerBase
OrdersController --> CreateOrderCommandHandler : délègue
OrdersController --> GetOrderByIdQueryHandler : délègue
OrdersController ..> CreateOrderCommand : reçoit (FromBody)
OrdersController ..> GetOrderByIdQuery : crée
OrdersController ..> OrderDto : retourne
OrdersController ..> CreateOrderResponse : retourne

note top of OrdersController
  **Contrôleur REST** de la couche Présentation.
  Trois responsabilités exclusives :
  1. Validation des requêtes HTTP (ModelState)
  2. Délégation aux Handlers (Application)
  3. Transformation des exceptions en codes HTTP
  
  Aucune logique métier ici.
  Annotations : **[ApiController]** [Route("api/[controller]")]
  
  TODO : endpoints manquants
  - GET /api/orders?customerId={id}
  - PUT /api/orders/{id}/cancel
  - POST /api/orders/{id}/pay
end note

note right of OrdersController::CreateOrder
  **POST /api/orders**
  Codes HTTP possibles :
  - **201 Created** → Location header + CreateOrderResponse
  - **400 Bad Request** → ModelState invalide
  - **400 Bad Request** → ArgumentException ou InvalidOperationException
    (validation applicative ou règle métier)
  - **500 Internal Server Error** → exception inattendue
  
  CreatedAtAction génère automatiquement
  le header **Location: /api/orders/{id}**
  pointant vers GetOrderById.
  TODO : logger les exceptions inattendues.
end note

note right of OrdersController::GetOrderById
  **GET /api/orders/{id}**
  Codes HTTP possibles :
  - **200 OK** → OrderDto sérialisé en JSON
  - **404 Not Found** → Handler a retourné null
  - **500 Internal Server Error** → exception inattendue
  
  Construit lui-même le GetOrderByIdQuery
  à partir du paramètre [FromRoute].
  Le null du Handler est ici transformé
  en réponse HTTP 404 explicite.
end note

note bottom of CreateOrderCommand
  Désérialisé automatiquement depuis le **body JSON**
  via **[FromBody]**.
  La validation des Data Annotations est déclenchée
  automatiquement par **[ApiController]** avant
  même d'entrer dans l'action.
  ModelState.IsValid est vérifié en premier garde-fou.
end note

note bottom of CreateOrderResponse
  DTO de réponse minimaliste retourné en **201 Created**.
  Expose uniquement l'**OrderId** pour que le client
  puisse construire l'URL de la ressource créée
  ou effectuer un GET immédiatement après.
end note

@enduml
```

#### Controller `OrdersController` {collapsible="true"}

```c#
namespace OrderService.Presentation.Controllers;

using Microsoft.AspNetCore.Mvc;
using OrderService.Application.Commands;
using OrderService.Application.Queries;
using OrderService.Application.Dtos;

/// <summary>
/// Contrôleur REST pour gérer les commandes.
/// Responsable de :
/// - Validation des requêtes HTTP
/// - Délégation aux Handlers
/// - Transformation des exceptions en codes HTTP appropriés
/// </summary>
[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly CreateOrderCommandHandler _createOrderHandler;
    private readonly GetOrderByIdQueryHandler _getOrderByIdHandler;

    /// <summary>
    /// Constructeur avec injection des handlers
    /// </summary>
    public OrdersController(
        CreateOrderCommandHandler createOrderHandler,
        GetOrderByIdQueryHandler getOrderByIdHandler)
    {
        _createOrderHandler = createOrderHandler ?? throw new ArgumentNullException(nameof(createOrderHandler));
        _getOrderByIdHandler = getOrderByIdHandler ?? throw new ArgumentNullException(nameof(getOrderByIdHandler));
    }

    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    // POST /api/orders - Créer une commande
    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

    /// <summary>
    /// Crée une nouvelle commande
    /// </summary>
    /// <param name="command">Données de la commande</param>
    /// <param name="cancellationToken">Token d'annulation</param>
    /// <returns>201 Created avec l'ID de la commande</returns>
    /// <response code="201">Commande créée avec succès</response>
    /// <response code="400">Données invalides</response>
    /// <response code="500">Erreur serveur</response>
    [HttpPost]
    [ProducesResponseType(typeof(CreateOrderResponse), StatusCodes.Status201Created)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    [ProducesResponseType(StatusCodes.Status500InternalServerError)]
    public async Task<IActionResult> CreateOrder(
        [FromBody] CreateOrderCommand command,
        CancellationToken cancellationToken)
    {
        try
        {
            // ────────────────────────────────────────────────────────────
            // Validation automatique via ModelState (Data Annotations)
            // ────────────────────────────────────────────────────────────

            if (!ModelState.IsValid)
                return BadRequest(ModelState);

            // ────────────────────────────────────────────────────────────
            // Délégation au Handler
            // ────────────────────────────────────────────────────────────

            var orderId = await _createOrderHandler.Handle(command, cancellationToken);

            // ────────────────────────────────────────────────────────────
            // Retour HTTP 201 Created avec Location header
            // ────────────────────────────────────────────────────────────

            return CreatedAtAction(
                nameof(GetOrderById),
                new { id = orderId },
                new CreateOrderResponse { OrderId = orderId });
        }
        catch (ArgumentException ex)
        {
            // Erreurs de validation métier → 400 Bad Request
            return BadRequest(new { error = ex.Message });
        }
        catch (InvalidOperationException ex)
        {
            // Erreurs de règles métier → 400 Bad Request
            return BadRequest(new { error = ex.Message });
        }
        catch (Exception ex)
        {
            // Erreurs inattendues → 500 Internal Server Error
            // TODO : Logger l'exception
            return StatusCode(500, new { error = "Une erreur inattendue s'est produite" });
        }
    }

    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
    // GET /api/orders/{id} - Récupérer une commande
    // ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

    /// <summary>
    /// Récupère une commande par son identifiant
    /// </summary>
    /// <param name="id">Identifiant de la commande</param>
    /// <param name="cancellationToken">Token d'annulation</param>
    /// <returns>200 OK avec les détails de la commande</returns>
    /// <response code="200">Commande trouvée</response>
    /// <response code="404">Commande introuvable</response>
    [HttpGet("{id}")]
    [ProducesResponseType(typeof(OrderDto), StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<IActionResult> GetOrderById(
        [FromRoute] Guid id,
        CancellationToken cancellationToken)
    {
        try
        {
            var query = new GetOrderByIdQuery(id);
            var orderDto = await _getOrderByIdHandler.Handle(query, cancellationToken);

            if (orderDto == null)
                return NotFound(new { error = $"Commande {id} introuvable" });

            return Ok(orderDto);
        }
        catch (Exception ex)
        {
            return StatusCode(500, new { error = "Une erreur inattendue s'est produite" });
        }
    }

    // TODO : Ajouter d'autres endpoints
    // - GET /api/orders?customerId={id} : Liste des commandes d'un client
    // - PUT /api/orders/{id}/cancel : Annuler une commande
    // - POST /api/orders/{id}/pay : Marquer comme payée
}

/// <summary>
/// Réponse après création d'une commande
/// </summary>
public class CreateOrderResponse
{
    public Guid OrderId { get; init; }
}
```

**Responsabilités du Controller :**

1. **Validation** HTTP (ModelState)
2. **Délégation** aux Handlers
3. **Codes HTTP** appropriés (200, 201, 400, 404, 500)
4. **Sérialisation** JSON automatique

### 7.2 Configurer Program.cs

Modifiez le fichier `OrderService.Presentation/Program.cs` :

```c#
using OrderService.Application.Commands;
using OrderService.Application.Queries;
using OrderService.Infrastructure;
using OrderService.Infrastructure.Persistence;

// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// 1 CONSTRUCTION DU BUILDER
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

var builder = WebApplication.CreateBuilder(args);

// ────────────────────────────────────────────────────────────────────
// Services ASP.NET Core standards
// ────────────────────────────────────────────────────────────────────

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();

// Configuration Swagger avec documentation enrichie
builder.Services.AddSwaggerGen(options =>
{
    options.SwaggerDoc("v1", new()
    {
        Title = "Order Service API",
        Version = "v1",
        Description = "API REST pour la gestion des commandes avec DDD et CQRS"
    });

    // Inclure les commentaires XML (si configuré)
    // var xmlFile = $"{Assembly.GetExecutingAssembly().GetName().Name}.xml";
    // var xmlPath = Path.Combine(AppContext.BaseDirectory, xmlFile);
    // options.IncludeXmlComments(xmlPath);
});

// ────────────────────────────────────────────────────────────────────
// Infrastructure Layer
// ────────────────────────────────────────────────────────────────────

builder.Services.AddInfrastructure(builder.Configuration);

// ────────────────────────────────────────────────────────────────────
// Application Layer (Handlers CQRS)
// ────────────────────────────────────────────────────────────────────

// En production, utiliser MediatR pour éviter d'enregistrer manuellement
builder.Services.AddScoped<CreateOrderCommandHandler>();
builder.Services.AddScoped<GetOrderByIdQueryHandler>();

// Alternative avec MediatR :
// builder.Services.AddMediatR(cfg => {
//     cfg.RegisterServicesFromAssembly(typeof(CreateOrderCommandHandler).Assembly);
// });

// ────────────────────────────────────────────────────────────────────
// CORS (si nécessaire pour un frontend)
// ────────────────────────────────────────────────────────────────────

builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowAll", policy =>
    {
        policy.AllowAnyOrigin()
              .AllowAnyMethod()
              .AllowAnyHeader();
    });
});

// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// 2 CONSTRUCTION DE L'APP
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

var app = builder.Build();

// ────────────────────────────────────────────────────────────────────
// Middleware Pipeline
// ────────────────────────────────────────────────────────────────────

// Swagger uniquement en développement (ou toujours si vous voulez)
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI(options =>
    {
        options.SwaggerEndpoint("/swagger/v1/swagger.json", "Order Service API v1");
        options.RoutePrefix = string.Empty;  // Swagger à la racine : http://localhost:5000/
    });
}

app.UseHttpsRedirection();
app.UseCors("AllowAll");
app.UseAuthorization();
app.MapControllers();

// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// 3 INITIALISATION DE LA BASE DE DONNÉES
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

using (var scope = app.Services.CreateScope())
{
    var services = scope.ServiceProvider;
    try
    {
        var context = services.GetRequiredService<OrderDbContext>();
        
        // EnsureCreated() : OK pour un lab, JAMAIS en production !
        // En production, utiliser des Migrations EF Core
        await context.Database.EnsureCreatedAsync();
        
        Console.WriteLine("Base de données créée avec succès");
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Erreur lors de la création de la DB : {ex.Message}");
    }
}

// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// 4 DÉMARRAGE
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

app.Run();

Console.WriteLine("Order Service démarré sur http://localhost:5000");
```

### 7.3 Configurer appsettings.json

Modifiez `OrderService.Presentation/appsettings.json` :

```json
{
  "ConnectionStrings": {
    "OrderDb": "Data Source=orders.db"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.EntityFrameworkCore": "Information"
    }
  },
  "AllowedHosts": "*"
}
```

### 7.4 Lancer l'application

```bash
cd OrderService.Presentation
dotnet run
```

Vous devriez voir :

```
Base de données créée avec succès
Order Service démarré sur http://localhost:5000
```

### 7.5 Tester avec Swagger

Ouvrez votre navigateur : `http://localhost:5000`

#### Test 1 : Créer une commande

**POST /api/orders**

Body :

```json
{
  "customerId": "123e4567-e89b-12d3-a456-426614174000",
  "productId": "789e4567-e89b-12d3-a456-426614174000",
  "quantity": 2,
  "unitPrice": 29.99,
  "currency": "EUR"
}
```

Résultat attendu :

```json
{
  "orderId": "abc12345-..."
}
```

#### Test 2 : Récupérer la commande

**GET /api/orders/{orderId}**

Résultat attendu :

```json
{
  "id": "abc12345-...",
  "customerId": "123e4567-...",
  "orderDate": "2025-02-03T10:30:00Z",
  "status": "Confirmed",
  "totalAmount": 59.98,
  "currency": "EUR",
  "items": [
    {
      "id": "def67890-...",
      "productId": "789e4567-...",
      "quantity": 2,
      "unitPrice": 29.99,
      "currency": "EUR",
      "lineTotal": 59.98
    }
  ]
}
```

#### Test 3 : Tester la validation

**POST /api/orders** avec quantity négative :

```json
{
  "customerId": "123e4567-e89b-12d3-a456-426614174000",
  "productId": "789e4567-e89b-12d3-a456-426614174000",
  "quantity": -1,
  "unitPrice": 29.99,
  "currency": "EUR"
}
```

Résultat attendu :

```json
{
  "error": "La quantité doit être strictement positive. Valeur reçue : -1"
}
```

### 7.6 Tester avec curl ou Postman

```bash
# Créer une commande
curl -X POST http://localhost:5000/api/orders \
  -H "Content-Type: application/json" \
  -d '{
    "customerId": "123e4567-e89b-12d3-a456-426614174000",
    "productId": "789e4567-e89b-12d3-a456-426614174000",
    "quantity": 3,
    "unitPrice": 49.99,
    "currency": "USD"
  }'

# Récupérer la commande (remplacer {id} par l'ID retourné)
curl http://localhost:5000/api/orders/{id}
```

---

## Récapitulatif et bonnes pratiques

### Ce que vous avez construit

**Un Order Service complet** avec :

- Architecture Clean (4 couches séparées)
- DDD (Value Objects, Entités, Aggregate Root, Domain Events)
- CQRS manuel (Commands/Queries séparées)
- Repository Pattern
- API REST documentée avec Swagger

### Architecture finale

```
OrderService.Domain          (Cœur métier — NE DÉPEND DE RIEN)
├── Entities/
│   ├── Order.cs
│   └── OrderItem.cs
├── ValueObjects/
│   ├── Money.cs
│   └── OrderStatus.cs
├── Events/
│   ├── DomainEvent.cs
│   ├── OrderPlaced.cs
│   └── OrderCancelled.cs
└── Repositories/
    └── IOrderRepository.cs

OrderService.Application     (Cas d'usage)
├── Commands/
│   ├── CreateOrderCommand.cs
│   └── CreateOrderCommandHandler.cs
├── Queries/
│   ├── GetOrderByIdQuery.cs
│   └── GetOrderByIdQueryHandler.cs
└── Dtos/
    └── OrderDto.cs

OrderService.Infrastructure  (Détails techniques)
├── Persistence/
│   └── OrderDbContext.cs
├── Repositories/
│   └── OrderRepository.cs
└── DependencyInjection.cs

OrderService.Presentation    (API REST)
├── Controllers/
│   └── OrdersController.cs
├── Program.cs
└── appsettings.json
```

### Bonnes pratiques appliquées

1. **Règle de dépendance** : Le Domain ne dépend de rien
2. **Immutabilité** : Value Objects en `record`, pas de setters publics
3. **Validation** : À la construction des Value Objects et Entités
4. **Encapsulation** : État privé, méthodes métier publiques
5. **Single Responsibility** : Chaque classe a une seule raison de changer
6. **Testabilité** : Interfaces + DI facilitent les tests unitaires

### Prochaines étapes

1. **Ajouter des tests unitaires**
   ```c#
   // Example
   public class OrderTests
   {
       [Fact]
       public void Create_ShouldSetPendingStatus()
       {
           var order = Order.Create(Guid.NewGuid());
           Assert.Equal(OrderStatus.Pending, order.Status);
       }
   }
   ```

2. **Intégrer MediatR** (pour automatiser le dispatch des Commands/Queries)
   ```bash
   dotnet add OrderService.Application package MediatR
   ```

3. **Ajouter FluentValidation** (validation plus puissante)
   ```bash
   dotnet add OrderService.Application package FluentValidation
   ```

4. **Implémenter les Domain Events Handlers**
   ```c#
   public class SendEmailOnOrderPlacedHandler : INotificationHandler<OrderPlaced>
   {
       public async Task Handle(OrderPlaced @event, CancellationToken ct)
       {
           // Envoyer email
       }
   }
   ```

5. **Ajouter des Migrations EF Core** (remplacer EnsureCreated)
   ```bash
   dotnet ef migrations add InitialCreate
   dotnet ef database update
   ```

6. **Implémenter la pagination** pour les listes
7. **Ajouter l'authentification/autorisation**
8. **Containeriser avec Docker**

### Ressources complémentaires

- [Domain-Driven Design - Eric Evans](https://www.domainlanguage.com/ddd/)
- [Clean Architecture - Robert C. Martin](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [CQRS Pattern - Martin Fowler](https://martinfowler.com/bliki/CQRS.html)
- [EF Core Documentation](https://docs.microsoft.com/ef/core/)

### Points clés à retenir

1. **Le Domain est roi** : Toutes les règles métier y sont centralisées
2. **Immutabilité** : Préférer les `record` et les propriétés en lecture seule
3. **Factory Methods** : `Order.Create()` plutôt que `new Order()`
4. **Validation précoce** : Dans les constructeurs, pas dans les setters
5. **CQRS** : Séparer lecture/écriture pour plus de clarté
6. **Repository Pattern** : Abstraire l'accès aux données
7. **DTOs** : Ne jamais exposer les entités Domain directement

---

## Validation de votre compréhension

---

### Quiz (20 questions)

---

#### Section A — Domain-Driven Design

##### **Question 1**
Pourquoi `Money` est-il défini comme un `record` en C# plutôt qu'une `class` ?

- a) Parce que les records sont immutables et l'égalité se base sur les valeurs
- b) Parce que les classes ne supportent pas la validation dans le constructeur
- c) Pour pouvoir utiliser le mot-clé `new` plus facilement
- d) Pour des raisons de performance uniquement

##### Réponse 1 {collapsible="true"}
> **Réponse : d**
>
> Un Value Object est défini par ses valeurs, pas par une identité. Les `record` en C# implémentent automatiquement l'égalité par valeur et favorisent l'immutabilité, ce qui correspond exactement aux caractéristiques d'un Value Object.

---

##### **Question 2**
Que se passe-t-il si on tente d'additionner `Money(50, "EUR")` et `Money(30, "USD")` ?

- a) Le résultat est `Money(80, "EUR")`
- b) Le résultat est `Money(80, "USD")`
- c) Une `InvalidOperationException` est levée
- d) Le code ne compile pas

##### Réponse 2 {collapsible="true"}
> **Réponse : c**
>
> La méthode `Add()` vérifie que les deux devises sont identiques. Si ce n'est pas le cas, elle lève une `InvalidOperationException` avec un message explicite. C'est une règle métier portée par le Value Object lui-même.

---

##### **Question 3**
Quelle est la différence fondamentale entre une **Entité** et un **Value Object** ?

- a) Une entité a une identité unique (ID), un Value Object est défini uniquement par ses valeurs
- b) Une entité est mutable, un Value Object est immuable
- c) Un Value Object ne peut pas avoir de méthodes
- d) Une entité est stockée en base de données, un Value Object non

##### Réponse 3 {collapsible="true"}
> **Réponse : a**
>
> La distinction clé est l'identité. Deux `Order` avec le même contenu mais des IDs différents sont deux entités différentes. Deux `Money(50, "EUR")` sont identiques car ils ont les mêmes valeurs — l'identité n'existe pas pour un Value Object.

---

##### **Question 4**
Pourquoi utilise-t-on `Order.Create()` (factory method) plutôt que `new Order()` directement ?

- a) C# interdit le `new` sur des classes abstraites
- b) Pour nommer explicitement l'intention et garantir qu'une commande est toujours créée dans un état valide
- c) Pour améliorer les performances à l'instanciation
- d) Parce que le constructeur est privé par obligation du pattern

##### Réponse 4 {collapsible="true"}
> **Réponse : b**
>
> La factory method permet de nommer l'action (`Create`), d'encapsuler la logique d'initialisation (assignation du statut `Pending`, génération de l'ID) et de garantir qu'il n'existe aucun chemin de construction d'une `Order` dans un état incohérent.

---

##### **Question 5**
À quoi servent les **Domain Events** comme `OrderPlaced` ?

- a) À déclencher des migrations de base de données
- b) À notifier d'autres parties du système qu'un événement métier significatif s'est produit
- c) À remplacer les DTOs dans la couche Application
- d) À gérer les erreurs HTTP dans le contrôleur

##### Réponse 5 {collapsible="true"}
> **Réponse : b**
>
> Les Domain Events expriment qu'un fait métier s'est produit (une commande a été passée). Ils permettent de déclencher des effets de bord (envoi d'email, mise à jour d'un autre agrégat) sans coupler le Domain à l'Infrastructure.

---

#### Section B — Clean Architecture

##### **Question 6**
Quelle est la règle de dépendance fondamentale de la Clean Architecture implémentée dans ce lab ?

- a) Chaque couche peut dépendre de n'importe quelle autre couche
- b) Les dépendances pointent toujours vers le bas (Presentation → Application → Domain)
- c) Le Domain ne dépend de rien ; les couches externes dépendent des couches internes
- d) L'Infrastructure dépend de l'Application pour accéder aux handlers

##### Réponse 6 {collapsible="true"}
> **Réponse : c**
>
> C'est la règle d'or : les dépendances pointent vers l'intérieur. Le Domain est le cœur et ne connaît aucune autre couche. Chaque couche externe peut dépendre des couches plus internes, jamais l'inverse.

---

##### **Question 7**
Pourquoi `IOrderRepository` est-il défini dans le **Domain** alors que son implémentation est dans **Infrastructure** ?

- a) C'est une erreur de conception, l'interface devrait être dans Application
- b) Pour que le Domain puisse exprimer ce dont il a besoin sans dépendre des détails techniques d'implémentation
- c) Pour des raisons de compatibilité avec Entity Framework Core
- d) Parce que SQLite l'impose

##### Réponse 7 {collapsible="true"}
> **Réponse : b**
>
> C'est le principe d'inversion de dépendance (DIP). Le Domain définit le contrat (`IOrderRepository`) et l'Infrastructure l'implémente. Ainsi, le Domain ne connaît pas EF Core — on pourrait remplacer SQLite par PostgreSQL sans toucher au Domain.

---

##### **Question 8**
Si l'on souhaite envoyer un email quand une commande est créée, dans quelle couche ce code doit-il se trouver ?

- a) Dans `OrderService.Domain`
- b) Dans `OrderService.Application`
- c) Dans `OrderService.Infrastructure`
- d) Directement dans `OrdersController`

##### Réponse 8 {collapsible="true"}
> **Réponse : c**
>
> L'envoi d'email est un détail technique (appel SMTP, service tiers). Il appartient à Infrastructure. Il sera déclenché via un handler de Domain Event ou un service applicatif, mais l'implémentation concrète vit dans Infrastructure.

---

##### **Question 9**
Pourquoi ne doit-on **jamais** exposer une entité Domain (`Order`) directement dans la réponse API ?

- a) Pour éviter d'exposer des détails internes, de créer un couplage fort entre l'API et le Domain, et de violer 
  l'encapsulation
- b) ASP.NET Core ne sait pas sérialiser les entités Domain
- c) Parce que les entités ont des méthodes privées qui bloqueraient la sérialisation JSON
- d) Pour des raisons de performance réseau uniquement

##### Réponse 9 {collapsible="true"}
> **Réponse : a**
>
> Le DTO (`OrderDto`) est un contrat public de l'API, stable et pensé pour le consommateur. L'entité Domain peut évoluer (nouvelles propriétés, refactoring) sans impacter le contrat externe, et inversement.

---

##### **Question 10**
Que se passe-t-il si l'on exécute `dotnet add OrderService.Domain reference OrderService.Infrastructure` ?

- a) Cela fonctionne et c'est une bonne pratique
- b) Cela crée une référence circulaire et viole la règle de dépendance — le projet peut encore compiler mais l'architecture est corrompue
- c) Cela est impossible, .NET refuse les références entre projets d'une même solution
- d) Cela n'a aucun impact car les couches sont isolées

##### Réponse 10 {collapsible="true"}
> **Réponse : b**
>
> .NET Core autorisera techniquement la référence, mais elle crée une dépendance circulaire (Infrastructure → Domain → Infrastructure) qui empêche l'inversion de dépendance et rend le Domain couplé aux détails techniques — l'exact opposé de la Clean Architecture.

---

#### Section C — CQRS

##### **Question 11**
Quelle est la différence entre une **Command** et une **Query** dans ce lab ?


- a) Une Command modifie l'état du système, une Query lit l'état sans le modifier
- b) Ce sont deux noms différents pour la même chose
- c) Une Query s'exécute en asynchrone, une Command en synchrone
- d) Une Command retourne des données, une Query modifie l'état

##### Réponse 11 {collapsible="true"}
> **Réponse : d**
>
> C'est la séparation fondamentale du CQRS. `CreateOrderCommand` modifie la base de données. `GetOrderByIdQuery` ne fait que lire sans effet de bord. Cette séparation améliore la clarté et permet d'optimiser lecture et écriture indépendamment.

---

##### **Question 12**
Dans ce lab, est-ce qu'un handler de Query *pourrait* techniquement modifier la base de données ?

- a) Oui techniquement, mais cela violerait le principe CQRS et introduirait des effets de bord non désirés
- b) Non, c'est techniquement impossible car les Queries n'ont pas accès au repository
- c) Non, Entity Framework Core bloque les écritures depuis un QueryHandler
- d) Oui et c'est autorisé dans le CQRS manuel

##### Réponse 12 {collapsible="true"}
> **Réponse : a**
>
> Dans l'implémentation manuelle du lab, rien n'empêche techniquement un QueryHandler d'appeler une méthode d'écriture. C'est une convention architecturale que l'équipe s'engage à respecter. C'est pourquoi des outils comme MediatR ou des pipelines de validation peuvent renforcer cette règle.

---

##### **Question 13**
Pourquoi `CreateOrderCommand` est-elle un objet séparé et pas un simple paramètre de méthode dans le contrôleur ?

- a) Pour réduire le nombre de paramètres de la méthode du contrôleur
- b) Pour encapsuler l'intention métier, permettre la validation, le logging, et découpler le contrôleur du handler
- c) Parce qu'ASP.NET Core l'exige pour le model binding
- d) Uniquement pour respecter la convention de nommage DDD

##### Réponse 13 {collapsible="true"}
> **Réponse : b**
>
> L'objet Command est un message qui porte l'intention. Il peut traverser des pipelines de validation, être loggé, mis en file d'attente, ou rejoué. Le contrôleur ne connaît pas le handler — il envoie juste un message.

---

##### **Question 14**
Que retourne `CreateOrderCommandHandler` et pourquoi ?

- a) L'entité `Order` complète
- b) Un `OrderDto` avec toutes les données de la commande
- c) Uniquement l'`orderId` (un `Guid`)
- d) Un booléen indiquant le succès de l'opération

##### Réponse 14 {collapsible="true"}
> **Réponse : c**
>
> Conformément au principe CQRS, une Command retourne le minimum nécessaire — ici l'identifiant de la ressource créée. Si le client veut les détails complets, il envoie une Query séparée. Cela respecte la séparation des responsabilités.

---

##### **Question 15**
Dans quel cas utiliserait-on MediatR à la place du CQRS manuel de ce lab ?

- a) MediatR n'apporte rien par rapport au CQRS manuel
- b) Pour automatiser le dispatch des Commands/Queries, ajouter des pipelines (validation, logging), et réduire le couplage entre contrôleurs et handlers
- c) Uniquement pour les projets avec plus de 100 endpoints
- d) Pour remplacer Entity Framework Core

##### Réponse 15 {collapsible="true"}
> **Réponse : b**
>
> MediatR est un médiateur : le contrôleur envoie un message sans connaître son handler. On peut brancher des behaviours (pipeline) pour valider, logger ou gérer les transactions de façon transversale, sans modifier chaque handler.

---

#### Section D — Mise en pratique et cas limites

##### **Question 16**
Un étudiant passe `quantity: 0` à l'endpoint POST. Que se passe-t-il et dans quelle couche l'erreur est-elle levée ?

- a) La requête passe, une commande avec 0 article est créée
- b) Le contrôleur rejette la requête avec une erreur 400
- c) Une exception est levée dans le Domain (`OrderItem.cs`) lors de la validation de la quantité
- d) Entity Framework Core refuse d'insérer la ligne

##### Réponse 16 {collapsible="true"}
> **Réponse : c**
>
> La validation de la quantité (`> 0`) est une règle métier qui appartient au Domain. C'est dans le constructeur de `OrderItem` (ou via le Value Object correspondant) que l'exception est levée — pas dans le contrôleur, pas dans la base de données.

---

##### **Question 17**
Quelle est la différence entre `EnsureCreatedAsync()` (utilisé dans ce lab) et les **Migrations EF Core** ?

- a) Aucune différence, ce sont deux syntaxes pour la même opération
- b) `EnsureCreated` est plus rapide en production
- c) Les Migrations ne fonctionnent qu'avec SQL Server
- d) `EnsureCreated` crée le schéma d'un coup sans historique, les Migrations permettent d'évoluer le schéma de 
  façon incrémentale et versionnée


##### Réponse 17 {collapsible="true"}
> **Réponse : d**
>
> `EnsureCreated` est parfait pour un lab : simple et rapide. En production, les Migrations permettent de faire évoluer le schéma sans perdre les données existantes, avec un historique des changements versionnable dans Git.

---

##### **Question 18**
Pourquoi la couche Presentation référence-t-elle **à la fois** Application et Infrastructure ?

- a) C'est une erreur, Presentation ne devrait référencer qu'Application
- b) Application pour utiliser les handlers, Infrastructure pour enregistrer les services dans la DI (Program.cs)
- c) Infrastructure pour accéder directement au DbContext dans les contrôleurs
- d) Pour des raisons de performance : accès direct aux données depuis le contrôleur

##### Réponse 18 {collapsible="true"}
> **Réponse : b**
>
> Les contrôleurs n'utilisent que les handlers d'Application. Mais `Program.cs` doit enregistrer les implémentations concrètes (DbContext, Repository) dans le conteneur d'injection de dépendances — d'où la référence à Infrastructure dans Presentation uniquement pour la configuration.

---

##### **Question 19**
Qu'est-ce que le pattern **Repository** apporte par rapport à un accès direct au `DbContext` depuis les handlers ?

- a) Il améliore les performances des requêtes SQL
- b) Il empêche les injections SQL
- c) Il permet d'utiliser plusieurs bases de données simultanément
- d) Il abstrait le mécanisme de persistance, rendant le Domain testable sans base de données et l'infrastructure 
   interchangeable

##### Réponse 19 {collapsible="true"}
> **Réponse : d**
>
> Avec le pattern Repository, un handler dépend de `IOrderRepository` (interface Domain) et non de `OrderDbContext` (classe Infrastructure). En test, on peut injecter un faux repository en mémoire sans avoir besoin de SQLite.

---

##### **Question 20**
Dans le contexte de ce lab, qu'est-ce qu'un **Aggregate Root** ?


- a) L'entité principale qui protège la cohérence d'un groupe d'entités liées — ici `Order` qui contrôle l'accès à 
  `OrderItem`
- b) La classe de base dont héritent tous les Value Objects
- c) Le contrôleur qui agrège les réponses de plusieurs handlers
- d) Le DbContext qui regroupe tous les DbSet

##### Réponse 20 {collapsible="true"}
> **Réponse : a**
>
> `Order` est l'Aggregate Root : toutes les opérations sur les `OrderItem` passent par lui (`order.AddItem(...)`, jamais en manipulant directement un `OrderItem`). Cela garantit que les invariants de la commande (ex: total cohérent, statut valide) sont toujours respectés.

---

### Modifications à réaliser (5 exercices)

> **Consigne :** Chaque modification doit être réalisée dans le projet existant. Pour chaque exercice, l'étudiant indiquera les fichiers modifiés et expliquera son choix de couche.

---

#### Exercice 1 — Règle métier : limite d'articles par commande

**Énoncé**
Ajouter une règle métier interdisant d'avoir plus de **10 articles** dans une commande. Si on dépasse cette limite, une exception métier doit être levée.

**Indications**
- Dans quelle couche cette règle doit-elle vivre ?
- Dans quelle méthode exactement ?

---

#### **Correction exercice 1** {collapsible="true"}

La règle appartient au **Domain**, dans `Order.cs`, dans la méthode `AddItem` (ou équivalent). C'est une règle de cohérence de l'agrégat.

```c#
// OrderService.Domain/Entities/Order.cs

public void AddItem(Guid productId, Money unitPrice, int quantity)
{
    // Règle métier : max 10 articles par commande
    if (_items.Count >= 10)
        throw new InvalidOperationException(
            "Une commande ne peut pas contenir plus de 10 articles.");

    var item = new OrderItem(Id, productId, unitPrice, quantity);
    _items.Add(item);
}
```

**Pourquoi dans le Domain ?** Cette règle protège l'invariant de l'agrégat `Order`. Elle doit être vérifiée quel que soit le chemin d'appel (API, batch, tests). La mettre dans le Handler ou le Controller permettrait de la contourner.

---

#### Exercice 2 — Nouvelle Command : annuler une commande

**Énoncé**
Implémenter l'annulation d'une commande via un endpoint `DELETE /api/orders/{id}`. Une commande ne peut être annulée que si son statut est `Confirmed`. Si elle est déjà `Cancelled`, lever une exception.

**Indications**
- Créer une `CancelOrderCommand` et son `CancelOrderCommandHandler`
- Ajouter une méthode `Cancel()` sur l'entité `Order`
- Ajouter le endpoint dans `OrdersController`

---

#### **Correction exercice 2** {collapsible="true"}

**Domain — `Order.cs`**
```c#
public void Cancel()
{
    if (Status == OrderStatus.Cancelled)
        throw new InvalidOperationException("La commande est déjà annulée.");

    if (Status != OrderStatus.Confirmed)
        throw new InvalidOperationException(
            $"Impossible d'annuler une commande avec le statut : {Status}.");

    Status = OrderStatus.Cancelled;
    AddDomainEvent(new OrderCancelled(Id));
}
```

**Application — `Commands/CancelOrderCommand.cs`**
```c#
namespace OrderService.Application.Commands;

public record CancelOrderCommand(Guid OrderId);
```

**Application — `Commands/CancelOrderCommandHandler.cs`**
```c#
namespace OrderService.Application.Commands;

public class CancelOrderCommandHandler
{
    private readonly IOrderRepository _repository;

    public CancelOrderCommandHandler(IOrderRepository repository)
        => _repository = repository;

    public async Task HandleAsync(CancelOrderCommand command)
    {
        var order = await _repository.GetByIdAsync(command.OrderId)
            ?? throw new KeyNotFoundException($"Commande {command.OrderId} introuvable.");

        order.Cancel(); // La règle métier est dans le Domain

        await _repository.UpdateAsync(order);
    }
}
```

**Presentation — `OrdersController.cs`**
```c#
[HttpDelete("{id:guid}")]
public async Task<IActionResult> CancelOrder(Guid id)
{
    var command = new CancelOrderCommand(id);
    await _cancelHandler.HandleAsync(command);
    return NoContent(); // 204
}
```

**Pourquoi `order.Cancel()` dans le Domain ?** La logique de transition d'état est une règle métier. Le handler ne fait qu'orchestrer — récupérer, appliquer, sauvegarder.

---

#### Exercice 3 — Nouvelle Query : liste des commandes d'un client

**Énoncé**
Créer un endpoint `GET /api/orders?customerId={guid}` retournant toutes les commandes d'un client donné, sous forme de liste de `OrderSummaryDto` (id, date, statut, montant total uniquement — pas les items).

**Indications**
- Créer un `OrderSummaryDto`
- Créer `GetOrdersByCustomerQuery` et son handler
- Ajouter la méthode `GetByCustomerIdAsync` dans `IOrderRepository` et son implémentation

---

#### **Correction exercice 3** {collapsible="true"}

**Domain — `IOrderRepository.cs`**
```c#
Task<IEnumerable<Order>> GetByCustomerIdAsync(Guid customerId);
```

**Infrastructure — `OrderRepository.cs`**
```c#
public async Task<IEnumerable<Order>> GetByCustomerIdAsync(Guid customerId)
    => await _context.Orders
        .Where(o => o.CustomerId == customerId)
        .Include(o => o.Items)
        .ToListAsync();
```

**Application — `Dtos/OrderSummaryDto.cs`**
```c#
public record OrderSummaryDto(
    Guid Id,
    DateTime OrderDate,
    string Status,
    decimal TotalAmount,
    string Currency
);
```

**Application — `Queries/GetOrdersByCustomerQuery.cs`**
```c#
public record GetOrdersByCustomerQuery(Guid CustomerId);
```

**Application — `Queries/GetOrdersByCustomerQueryHandler.cs`**
```c#
public async Task<IEnumerable<OrderSummaryDto>> HandleAsync(GetOrdersByCustomerQuery query)
{
    var orders = await _repository.GetByCustomerIdAsync(query.CustomerId);

    return orders.Select(o => new OrderSummaryDto(
        o.Id,
        o.OrderDate,
        o.Status.ToString(),
        o.TotalAmount.Amount,
        o.TotalAmount.Currency
    ));
}
```

**Presentation — `OrdersController.cs`**
```c#
[HttpGet]
public async Task<IActionResult> GetByCustomer([FromQuery] Guid customerId)
{
    var query = new GetOrdersByCustomerQuery(customerId);
    var result = await _getByCustomerHandler.HandleAsync(query);
    return Ok(result);
}
```

---

#### Exercice 4 — Ajouter la validation à la construction d'`OrderItem`

**Énoncé**
Actuellement, rien n'empêche de créer un `OrderItem` avec un `productId` égal à `Guid.Empty`. Ajouter les validations suivantes dans le constructeur d'`OrderItem` :
- `productId` ne peut pas être `Guid.Empty`
- `quantity` doit être strictement positif (> 0)
- `unitPrice` ne peut pas être `null`

---

#### **Correction exercice 4** {collapsible="true"}

```c#
// OrderService.Domain/Entities/OrderItem.cs

public class OrderItem
{
    public Guid Id { get; private set; }
    public Guid OrderId { get; private set; }
    public Guid ProductId { get; private set; }
    public Money UnitPrice { get; private set; }
    public int Quantity { get; private set; }

    public OrderItem(Guid orderId, Guid productId, Money unitPrice, int quantity)
    {
        if (orderId == Guid.Empty)
            throw new ArgumentException("L'identifiant de commande ne peut pas être vide.", nameof(orderId));

        if (productId == Guid.Empty)
            throw new ArgumentException("L'identifiant produit ne peut pas être vide.", nameof(productId));

        if (unitPrice is null)
            throw new ArgumentNullException(nameof(unitPrice), "Le prix unitaire est obligatoire.");

        if (quantity <= 0)
            throw new ArgumentException(
                $"La quantité doit être strictement positive. Valeur reçue : {quantity}",
                nameof(quantity));

        Id = Guid.NewGuid();
        OrderId = orderId;
        ProductId = productId;
        UnitPrice = unitPrice;
        Quantity = quantity;
    }

    public Money LineTotal => UnitPrice.Multiply(Quantity);
}
```

**Pourquoi dans le constructeur ?** La validation précoce ("fail fast") garantit qu'un `OrderItem` ne peut jamais exister dans un état invalide, quelle que soit la façon dont il est créé.

---

#### Exercice 5 — Méthode `Subtract` sur `Money` et remboursement partiel

**Énoncé**
Ajouter une méthode `Subtract(Money other)` au Value Object `Money` avec les règles suivantes :
- Les devises doivent être identiques
- Le résultat ne peut pas être négatif (on ne peut pas rembourser plus que le montant)

Puis créer un endpoint `POST /api/orders/{id}/refund` qui accepte un montant et une devise, et retourne le montant restant dû après remboursement partiel (sans modifier la base de données — c'est une Query de calcul).

---

#### **Correction exercice 5** {collapsible="true"}

**Domain — `Money.cs`**
```c#
public Money Subtract(Money other)
{
    if (Currency != other.Currency)
        throw new InvalidOperationException(
            $"Impossible de soustraire {other.Currency} de {Currency}.");

    if (other.Amount > Amount)
        throw new InvalidOperationException(
            $"Le remboursement ({other.Amount} {other.Currency}) dépasse le montant disponible ({Amount} {Currency}).");

    return new Money(Amount - other.Amount, Currency);
}
```

**Application — `Queries/CalculateRefundQuery.cs`**
```c#
public record CalculateRefundQuery(Guid OrderId, decimal RefundAmount, string Currency);

public record RefundResultDto(decimal RemainingAmount, string Currency, bool IsFullyRefunded);
```

**Application — `Queries/CalculateRefundQueryHandler.cs`**
```c#
public async Task<RefundResultDto> HandleAsync(CalculateRefundQuery query)
{
    var order = await _repository.GetByIdAsync(query.OrderId)
        ?? throw new KeyNotFoundException($"Commande {query.OrderId} introuvable.");

    var refund = new Money(query.RefundAmount, query.Currency);
    var remaining = order.TotalAmount.Subtract(refund);

    return new RefundResultDto(
        remaining.Amount,
        remaining.Currency,
        remaining.Amount == 0
    );
}
```

**Presentation — `OrdersController.cs`**
```c#
[HttpPost("{id:guid}/refund")]
public async Task<IActionResult> CalculateRefund(Guid id, [FromBody] RefundRequest request)
{
    var query = new CalculateRefundQuery(id, request.Amount, request.Currency);
    var result = await _refundHandler.HandleAsync(query);
    return Ok(result);
}

public record RefundRequest(decimal Amount, string Currency);
```

**Pourquoi est-ce une Query et non une Command ?** L'opération ne modifie pas l'état persisté — elle calcule uniquement. Conformément au CQRS, les opérations de lecture/calcul sans effet de bord sont des Queries, même si elles font un calcul métier non trivial.

## Félicitations !

Vous avez construit un **Order Service complet** en suivant les meilleures pratiques de :

- **DDD** (Domain-Driven Design)
- **Clean Architecture** (séparation des responsabilités)
- **CQRS** (séparation lecture/écriture)

Ce lab vous donne une base solide pour créer des microservices maintenables et évolutifs !

---