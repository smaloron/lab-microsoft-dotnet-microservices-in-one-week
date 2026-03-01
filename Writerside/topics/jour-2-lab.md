# LAB 2 - Communication entre services

## Prérequis

Avant de commencer, assurez-vous d'avoir :

- .NET 9 SDK installé
- Visual Studio 2022 / VS Code / Rider
- Le LAB 1 complété (Order Service avec CQRS manuel)
- Postman ou Swagger pour les tests

---

## Vue d'ensemble de l'architecture

```mermaid
%%{init: {"flowchart": {"curve": "linear"}}}%%
flowchart TB
    Client[Client]
    Gateway[YARP Gateway<br/>Port 5000]
    Order[Order Service<br/>Port 5001]
    Product[Product Service<br/>Port 5002]
    Payment[Payment Service<br/>Port 50051]
    Refit[[HTTP / Refit]]
    Grpc[[gRPC]]
    Client --> Gateway
    Gateway --> Order
    Gateway --> Product
    Order --> Refit --> Product
    Order --> Grpc --> Payment

```

---

## ÉTAPE 1 — Intégration de MediatR

### La démarche

Vous allez découvrir comment transformer votre architecture existante
pour tirer parti de MediatR. Chaque étape est volontairement guidée sans vous donner la solution :
l'objectif est que vous compreniez **pourquoi** vous faites chaque modification, pas seulement **comment**.

**1. Enregistrer MediatR dans le conteneur DI**

MediatR a besoin de savoir où chercher vos handlers pour les résoudre automatiquement.
Vous devez donc l'enregistrer dans votre configuration des services.

> Où enregistrez-vous habituellement vos services dans une Web API .NET ?
> C'est exactement là que MediatR doit être déclaré.
> Comment lui indiquer dans quelle assembly chercher vos handlers ?
> {style="tip"}

**2. Transformer vos Commands et Queries**

Vos Commands et Queries doivent maintenant devenir des **messages compréhensibles par MediatR**.
Pour cela, chacune d'elles doit implémenter une interface spécifique fournie par la librairie,
en lui précisant le **type de retour attendu**.

> - Quelle interface MediatR faut-il implémenter sur une Command ?
> - Que représente le paramètre générique que vous devez lui fournir ?
> - Avez-vous besoin de créer un objet de réponse dédié, ou pouvez-vous retourner un type primitif ?
    {style="tip"}

**3. Transformer vos Handlers**

Vos handlers existants doivent eux aussi implémenter une interface MediatR.
Vous remarquerez que la signature de votre méthode `Handle` va **légèrement évoluer**
pour respecter le contrat imposé par la librairie.

> - Quelle interface votre Handler doit-il implémenter ?
> - Quels paramètres génériques devez-vous lui fournir, et dans quel ordre ?
> - Votre méthode `Handle` actuelle accepte-t-elle tous les paramètres attendus par MediatR ?
    {style="tip"}

**4. Refactoriser votre Controller**

C'est ici que le **vrai bénéfice du pattern** devient visible.
Votre Controller ne doit plus dépendre directement de vos Handlers concrets.
À la place, une **unique dépendance** fournie par MediatR suffit pour dispatcher
n'importe quel message vers le bon Handler.

> - Quelle interface devez-vous injecter dans votre Controller ?
> - Quelle méthode appelez-vous pour envoyer un message au mediator ?
> - Imaginez que vous ajoutiez 10 nouvelles features demain :
    >   qu'est-ce que cette approche change concrètement dans votre constructeur ?
    {style="tip"}

**5. Vérifier le câblage**

Lancez votre application et testez vos endpoints existants.
Si MediatR ne parvient pas à résoudre un handler,
il vous le fera savoir via une exception explicite au runtime.

Points de contrôle :

- Votre handler se trouve bien dans l'assembly déclarée à l'étape 2
- Les types génériques de votre Command/Query et de votre Handler sont **cohérents entre eux**
- Votre méthode `Handle` respecte bien la signature attendue

> Si une exception est levée au démarrage, lisez attentivement le message :
> MediatR vous indique précisément quel message n'a pas pu être résolu.
> {style="warning"}

### 1.1 Installation des packages NuGet

Ouvrez un terminal dans le dossier du projet **Order.API** et exécutez :

```bash
dotnet add package MediatR
dotnet add package MediatR.Extensions.Microsoft.DependencyInjection
dotnet add package FluentValidation
dotnet add package FluentValidation.DependencyInjectionExtensions
```

### 1.2 Transformation des Commands en IRequest

1. Importez MediatR
2. La classe `CreateOrderCommand` implémente maintenant `IRequest<CreateOrderResponse>`
   C'est le changement central : la Command devient un message MediatR en implémentant l'interface `IRequest<T>`, où T
   représente le type de retour attendu lorsque ce message sera traité. Auparavant, la classe était un simple POCO sans
   aucun contrat.
3. Ajoutez la classe `CreateOrderResponse`
   Puisque `IRequest<T>` exige un type de retour, une classe de réponse dédiée est créée. Elle encapsule les données
   renvoyées par le Handler une fois la commande traitée — ici l'identifiant de la commande créée et son statut.


> À noter : les propriétés de CreateOrderCommand elle-même (ProductId, Quantity, Price) sont inchangées. C'est bien l'
> intention du pattern : on enrichit le contrat sans altérer la structure des données.


#### Avant (LAB 1) :

```c#
// Application/Commands/CreateOrderCommand.cs
public class CreateOrderCommand
{
    public string ProductId { get; set; }
    public int Quantity { get; set; }
    public decimal Price { get; set; }
}
```

#### Après (avec MediatR) :

```c#
// Application/Commands/CreateOrderCommand.cs
using MediatR;

public class CreateOrderCommand : IRequest<CreateOrderResponse>
{
    public string ProductId { get; set; }
    public int Quantity { get; set; }
    public decimal Price { get; set; }
}

public class CreateOrderResponse
{
    public string OrderId { get; set; }
    public string Status { get; set; }
}
```

### 1.3 Transformation du Handler en IRequestHandler


1. Ajoutez `using MediatR;` en haut du fichier.
   MediatR doit être importé pour que ses interfaces soient accessibles.

2. Faites implémenter à `CreateOrderHandler` l'interface `IRequestHandler<CreateOrderCommand, CreateOrderResponse>`.
   C'est le contrat MediatR pour un handler : il déclare quel message il traite (`CreateOrderCommand`)
   et ce qu'il retourne (`CreateOrderResponse`).

3. Ajoutez `ILogger<CreateOrderHandler>` comme dépendance dans le constructeur.
   Le logger est injecté via le constructeur comme n'importe quel autre service,
   conformément au pattern d'injection de dépendances.

4. Modifiez la signature de la méthode `Handle` pour qu'elle accepte un `CancellationToken` en second paramètre
   et retourne `Task<CreateOrderResponse>` au lieu de `Task<string>`.
   C'est la signature imposée par `IRequestHandler` : le `CancellationToken` permet d'interrompre
   l'opération si nécessaire, et le type de retour doit correspondre au second paramètre générique de l'interface.

5. Renommez le paramètre `command` en `request` dans la méthode `Handle`.
   C'est la convention MediatR : tous les messages entrants sont appelés `request`,
   qu'il s'agisse d'une Command ou d'une Query.

6. Ajoutez les appels de logging avant et après la création de l'ordre.
   Cela permet de tracer l'exécution sans polluer la logique métier,
   en utilisant le logger injecté à l'étape 3.

7. Remplacez le `return order.Id` par un `return new CreateOrderResponse { ... }`.
   Le handler doit désormais retourner l'objet de réponse défini dans la Command,
   et non plus un type primitif.

#### Avant :

```c#
// Application/Handlers/CreateOrderHandler.cs
public class CreateOrderHandler
{
    private readonly IOrderRepository _repository;

    public CreateOrderHandler(IOrderRepository repository)
    {
        _repository = repository;
    }

    public async Task<string> Handle(CreateOrderCommand command)
    {
        var order = new Order
        {
            Id = Guid.NewGuid().ToString(),
            ProductId = command.ProductId,
            Quantity = command.Quantity,
            Price = command.Price,
            Status = "Pending",
            CreatedAt = DateTime.UtcNow
        };

        await _repository.AddAsync(order);
        return order.Id;
    }
}
```

#### Après :

```c#
// Application/Handlers/CreateOrderHandler.cs
using MediatR;

public class CreateOrderHandler : IRequestHandler<CreateOrderCommand, CreateOrderResponse>
{
    private readonly IOrderRepository _repository;
    private readonly ILogger<CreateOrderHandler> _logger;

    public CreateOrderHandler(
        IOrderRepository repository,
        ILogger<CreateOrderHandler> logger)
    {
        _repository = repository;
        _logger = logger;
    }

    public async Task<CreateOrderResponse> Handle(
        CreateOrderCommand request,
        CancellationToken cancellationToken)
    {
        _logger.LogInformation(
            "Creating order for Product {ProductId}, Quantity {Quantity}",
            request.ProductId,
            request.Quantity);

        var order = new Order
        {
            Id = Guid.NewGuid().ToString(),
            ProductId = request.ProductId,
            Quantity = request.Quantity,
            Price = request.Price,
            Status = "Pending",
            CreatedAt = DateTime.UtcNow
        };

        await _repository.AddAsync(order);

        _logger.LogInformation("Order {OrderId} created successfully", order.Id);

        return new CreateOrderResponse
        {
            OrderId = order.Id,
            Status = order.Status
        };
    }
}
```

### 1.4 Transformation de la Query GetOrderByIdQuery

**Query**

1. Créez un nouveau fichier `GetOrderByIdQuery.cs` dans le dossier `Application/Queries/`.
   Les queries sont séparées des commands par convention CQRS :
   elles représentent une **lecture** de données, sans effet de bord.

2. Ajoutez `using MediatR;` en haut du fichier.

3. Faites implémenter à `GetOrderByIdQuery` l'interface `IRequest<OrderDto>`.
   Contrairement à `CreateOrderCommand` qui retournait un objet de réponse dédié,
   une query retourne directement un DTO — un objet qui représente fidèlement
   la donnée lue, sans logique métier.

4. Créez la classe `OrderDto` dans le même fichier avec toutes les propriétés de l'entité `Order`.
   Le DTO sert à découpler ce qui est exposé à l'appelant de l'entité interne.
   On ne retourne jamais l'entité du domaine directement.

**Handler**

5. Créez un nouveau fichier `GetOrderByIdHandler.cs` dans le dossier `Application/Handlers/`.

6. Faites implémenter à `GetOrderByIdHandler` l'interface `IRequestHandler<GetOrderByIdQuery, OrderDto>`.
   Les deux paramètres génériques doivent correspondre exactement à ceux déclarés sur la Query.

7. Injectez `IOrderRepository` et `ILogger<GetOrderByIdHandler>` dans le constructeur,
   de la même façon que pour `CreateOrderHandler`.

8. Implémentez la méthode `Handle` avec la signature imposée par MediatR :
   `GetOrderByIdQuery request` et `CancellationToken cancellationToken`.

9. Gérez le cas où l'ordre n'est pas trouvé en retournant `null` après un log de niveau `Warning`.
   On distingue `LogInformation` pour le cas nominal et `LogWarning` pour une absence de donnée :
   ce n'est pas une erreur, mais c'est un cas qui mérite d'être tracé.

10. Mappez l'entité `Order` vers un `OrderDto` avant de le retourner.
    Ne retournez jamais l'entité du domaine directement : le mapping garantit
    que vous contrôlez ce qui est exposé à l'appelant.

```c#
// Application/Queries/GetOrderByIdQuery.cs
using MediatR;

public class GetOrderByIdQuery : IRequest<OrderDto>
{
    public string OrderId { get; set; }
}

public class OrderDto
{
    public string Id { get; set; }
    public string ProductId { get; set; }
    public int Quantity { get; set; }
    public decimal Price { get; set; }
    public string Status { get; set; }
    public DateTime CreatedAt { get; set; }
}
```

```c#
// Application/Handlers/GetOrderByIdHandler.cs
using MediatR;

public class GetOrderByIdHandler : IRequestHandler<GetOrderByIdQuery, OrderDto>
{
    private readonly IOrderRepository _repository;
    private readonly ILogger<GetOrderByIdHandler> _logger;

    public GetOrderByIdHandler(
        IOrderRepository repository,
        ILogger<GetOrderByIdHandler> logger)
    {
        _repository = repository;
        _logger = logger;
    }

    public async Task<OrderDto> Handle(
        GetOrderByIdQuery request,
        CancellationToken cancellationToken)
    {
        _logger.LogInformation("Fetching order {OrderId}", request.OrderId);

        var order = await _repository.GetByIdAsync(request.OrderId);

        if (order == null)
        {
            _logger.LogWarning("Order {OrderId} not found", request.OrderId);
            return null;
        }

        return new OrderDto
        {
            Id = order.Id,
            ProductId = order.ProductId,
            Quantity = order.Quantity,
            Price = order.Price,
            Status = order.Status,
            CreatedAt = order.CreatedAt
        };
    }
}
```

### 1.5 Refactoring du Controller

***Constructeur**

1. Ajoutez `using MediatR;` en haut du fichier.

2. Remplacez les deux dépendances `CreateOrderHandler` et `GetOrderByIdHandler`
   par une unique dépendance `IMediator`.
   C'est le bénéfice central du pattern : le Controller ne connaît plus aucun Handler concret.
   Peu importe le nombre de features ajoutées à l'avenir, le constructeur ne changera plus.

3. Ajoutez `ILogger<OrdersController>` comme seconde dépendance dans le constructeur.

**La méthode `createOrder`**

4. Remplacez l'appel `_createOrderHandler.Handle(command)` par `_mediator.Send(command)`.
   C'est désormais MediatR qui se charge de trouver et d'appeler le bon Handler.

5. Remplacez le `return Ok(...)` par `return CreatedAtAction(...)` en lui passant
   le nom de l'action `GetOrder`, l'id de la ressource créée, et l'objet réponse.
   Une création de ressource doit retourner un `201 Created` avec l'URL de la ressource,
   et non un `200 OK`.

6. Encadrez l'ensemble de la méthode dans un bloc `try/catch`.
   En cas d'erreur inattendue, on loggue via `_logger.LogError` et on retourne un `500`
   avec un message explicite plutôt que de laisser l'exception remonter.

**La méthode `getOrder`**

7. Extrayez la construction de la Query dans une variable locale avant d'appeler `_mediator.Send()`.
   C'est une question de lisibilité : on sépare la construction du message de son envoi.

8. Remplacez l'appel `_getOrderHandler.Handle(...)` par `_mediator.Send(query)`.

9. Enrichissez le `return NotFound()` avec un objet contenant un message explicite.
   Retourner un corps structuré sur les erreurs facilite la compréhension côté appelant,
   plutôt qu'une réponse vide.

#### Avant :

```c#
// Controllers/OrdersController.cs
[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly CreateOrderHandler _createOrderHandler;
    private readonly GetOrderByIdHandler _getOrderHandler;

    public OrdersController(
        CreateOrderHandler createOrderHandler,
        GetOrderByIdHandler getOrderHandler)
    {
        _createOrderHandler = createOrderHandler;
        _getOrderHandler = getOrderHandler;
    }

    [HttpPost]
    public async Task<IActionResult> CreateOrder([FromBody] CreateOrderCommand command)
    {
        var orderId = await _createOrderHandler.Handle(command);
        return Ok(new { orderId });
    }

    [HttpGet("{id}")]
    public async Task<IActionResult> GetOrder(string id)
    {
        var order = await _getOrderHandler.Handle(new GetOrderByIdQuery { OrderId = id });
        if (order == null) return NotFound();
        return Ok(order);
    }
}
```

#### Après :

```c#
// Controllers/OrdersController.cs
using MediatR;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly IMediator _mediator;
    private readonly ILogger<OrdersController> _logger;

    public OrdersController(
        IMediator mediator,
        ILogger<OrdersController> logger)
    {
        _mediator = mediator;
        _logger = logger;
    }

    [HttpPost]
    public async Task<IActionResult> CreateOrder([FromBody] CreateOrderCommand command)
    {
        try
        {
            var response = await _mediator.Send(command);
            return CreatedAtAction(
                nameof(GetOrder),
                new { id = response.OrderId },
                response);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error creating order");
            return StatusCode(500, new { error = ex.Message });
        }
    }

    [HttpGet("{id}")]
    public async Task<IActionResult> GetOrder(string id)
    {
        var query = new GetOrderByIdQuery { OrderId = id };
        var order = await _mediator.Send(query);

        if (order == null)
            return NotFound(new { message = $"Order {id} not found" });

        return Ok(order);
    }
}
```

### 1.6 Configuration dans Program.cs

1. Ajoutez `using System.Reflection;` en haut du fichier.
   MediatR en a besoin pour scanner l'assembly et y découvrir automatiquement tous vos Handlers.

2. Ajoutez `using MediatR;` en haut du fichier.

3. Enregistrez MediatR dans le conteneur DI avec `builder.Services.AddMediatR(...)`,
   en lui passant `Assembly.GetExecutingAssembly()` via une lambda de configuration.
   Cette ligne est le point d'entrée de toute l'intégration : elle indique à MediatR
   où chercher vos Handlers, vos Commands et vos Queries.
   Sans elle, `_mediator.Send()` lèvera une exception au runtime faute de Handler trouvé.

> Placez l'enregistrement de MediatR avec les autres enregistrements de services,
> avant la ligne `var app = builder.Build()`.
{style="warning"}

> `Assembly.GetExecutingAssembly()` désigne l'assembly courante, c'est-à-dire le projet
> dans lequel se trouve votre `Program.cs`. Si vos Handlers sont dans un projet séparé,
> vous devrez référencer l'assembly correspondante.
{style="note"}



```c#
using System.Reflection;
using MediatR;

var builder = WebApplication.CreateBuilder(args);

// Add services to the container
builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

// Configuration MediatR
builder.Services.AddMediatR(cfg => 
    cfg.RegisterServicesFromAssembly(Assembly.GetExecutingAssembly()));

// Repository (InMemory pour l'exemple)
builder.Services.AddSingleton<IOrderRepository, InMemoryOrderRepository>();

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

### 1.7 Test de l'intégration MediatR

#### Commande de test :

```bash
# Démarrer le service
cd Order.API
dotnet run

# Dans un autre terminal ou via Postman
curl -X POST http://localhost:5001/api/orders \
  -H "Content-Type: application/json" \
  -d '{
    "productId": "PROD-001",
    "quantity": 2,
    "price": 29.99
  }'
```

#### Réponse attendue :

```json
{
  "orderId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "status": "Pending"
}
```

**Point de validation :** Vérifiez dans les logs que vous voyez :

```
info: Creating order for Product PROD-001, Quantity 2
info: Order a1b2c3d4-e5f6-7890-abcd-ef1234567890 created successfully
```

---

## ÉTAPE 2 — Pipeline Validation avec FluentValidation 

### 2.1 Création du Validator

Créez le fichier **Application/Validators/CreateOrderCommandValidator.cs** :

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

class CreateOrderCommandValidator {
    + CreateOrderCommandValidator()
}

class "AbstractValidator<CreateOrderCommand>" as AbstractValidator <<FluentValidation>> {}

class CreateOrderCommand {
    + ProductId : string
    + Quantity : int
    + Price : decimal
}

CreateOrderCommandValidator --|> AbstractValidator
CreateOrderCommandValidator ..> CreateOrderCommand : valide

note top of CreateOrderCommandValidator
  **Validateur FluentValidation** pour CreateOrderCommand.
  Découple les règles de validation du Handler
  et du Contrôleur.
  Enregistré dans la DI, il est exécuté
  automatiquement avant l'entrée dans le Handler
  si intégré au pipeline ASP.NET Core.
end note

note right of CreateOrderCommandValidator::CreateOrderCommandValidator
  Toutes les règles sont déclarées dans le constructeur
  via la **Fluent API** de FluentValidation.
  Chaque RuleFor cible une propriété
  et chaîne les contraintes.
  
  **ProductId**
  - NotEmpty → champ obligatoire
  - MaximumLength(50) → longueur max 50 caractères
  
  **Quantity**
  - GreaterThan(0) → strictement positif
  - LessThanOrEqualTo(1000) → plafond à 1 000
  
  **Price**
  - GreaterThan(0) → strictement positif
  - LessThanOrEqualTo(100000) → plafond à 100 000
  
  Chaque contrainte possède son propre
  **WithMessage()** pour un message d'erreur
  explicite retourné au client.
end note

@enduml
```

#### Le code de `CreateOrderCommandValidator` {collapsible="true"}

```c#
using FluentValidation;

public class CreateOrderCommandValidator : AbstractValidator<CreateOrderCommand>
{
    public CreateOrderCommandValidator()
    {
        RuleFor(x => x.ProductId)
            .NotEmpty()
            .WithMessage("ProductId is required")
            .MaximumLength(50)
            .WithMessage("ProductId cannot exceed 50 characters");

        RuleFor(x => x.Quantity)
            .GreaterThan(0)
            .WithMessage("Quantity must be greater than 0")
            .LessThanOrEqualTo(1000)
            .WithMessage("Quantity cannot exceed 1000");

        RuleFor(x => x.Price)
            .GreaterThan(0)
            .WithMessage("Price must be greater than 0")
            .LessThanOrEqualTo(100000)
            .WithMessage("Price cannot exceed 100,000");
    }
}
```

### 2.2 Création du Validation Behavior

Créez le fichier **Application/Behaviors/ValidationBehavior.cs**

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

class "ValidationBehavior<TRequest, TResponse>" as ValidationBehavior {
    - _validators : IEnumerable<IValidator<TRequest>>
    - _logger : ILogger<ValidationBehavior<TRequest, TResponse>>
    --
    + ValidationBehavior(validators, logger)
    --
    + Handle(request : TRequest, next : RequestHandlerDelegate<TResponse>, cancellationToken) : Task<TResponse>
}

interface "IPipelineBehavior<TRequest, TResponse>" as IPipelineBehavior <<MediatR>> {
    + Handle(request, next, cancellationToken) : Task<TResponse>
}

interface "IValidator<TRequest>" as IValidator <<FluentValidation>> {
    + ValidateAsync(context, cancellationToken) : Task<ValidationResult>
}

interface "IRequest<TResponse>" as IRequest <<MediatR>> {}

class "ValidationContext<TRequest>" as ValidationContext <<FluentValidation>> {}
class "ValidationException" as ValidationException <<FluentValidation>> {}

ValidationBehavior ..|> IPipelineBehavior
ValidationBehavior --> IValidator : exécute en parallèle
ValidationBehavior ..> ValidationContext : crée
ValidationBehavior ..> ValidationException : lève si échec
IPipelineBehavior ..> IRequest : contraint TRequest

note top of ValidationBehavior
  **Behavior MediatR** générique appliqué automatiquement
  à toutes les requêtes du pipeline (TRequest, TResponse).
  Intercepte chaque requête **avant** son Handler
  pour exécuter les validateurs FluentValidation associés.
  Agit comme un **middleware** au niveau applicatif,
  évitant de répéter la validation dans chaque Handler.
end note

note right of ValidationBehavior::Handle
  **Étape 1 — Court-circuit**
  Si aucun validateur n'est enregistré pour TRequest,
  on appelle directement next() sans validation.

  **Étape 2 — Exécution parallèle**
  Task.WhenAll lance tous les ValidateAsync
  simultanément plutôt que séquentiellement.
  Optimise les performances si plusieurs
  validateurs sont enregistrés.

  **Étape 3 — Collecte des erreurs**
  SelectMany aplatit tous les ValidationResult
  en une liste unique de failures.
  Les failures null sont filtrées (Where).

  **Étape 4 — Résultat**
  Si failures → LogWarning + throw ValidationException
  (contient toutes les erreurs, pas seulement la première).
  Si pas de failures → next() appelle le Handler suivant.
end note

note bottom of IValidator
  Les validateurs concrets (ex: CreateOrderCommandValidator)
  sont injectés via **IEnumerable<IValidator<TRequest>>**.
  Plusieurs validateurs peuvent coexister
  pour une même requête : tous sont exécutés.
  L'enregistrement se fait dans la DI :
  services.AddValidatorsFromAssembly(assembly)
end note

note bottom of ValidationException
  Lève une exception unique contenant
  **l'ensemble des erreurs** de validation.
  Doit être interceptée en amont
  (middleware d'exception global, ProblemDetails…)
  pour être transformée en **400 Bad Request**.
  Le LogWarning trace le type de requête
  et tous les messages d'erreur.
end note

@enduml
```

#### Le code de `ValidationBehavior` {collapsible="true"}

```c#
using FluentValidation;
using MediatR;

public class ValidationBehavior<TRequest, TResponse> 
    : IPipelineBehavior<TRequest, TResponse>
    where TRequest : IRequest<TResponse>
{
    private readonly IEnumerable<IValidator<TRequest>> _validators;
    private readonly ILogger<ValidationBehavior<TRequest, TResponse>> _logger;

    public ValidationBehavior(
        IEnumerable<IValidator<TRequest>> validators,
        ILogger<ValidationBehavior<TRequest, TResponse>> logger)
    {
        _validators = validators;
        _logger = logger;
    }

    public async Task<TResponse> Handle(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken)
    {
        if (!_validators.Any())
        {
            return await next();
        }

        var context = new ValidationContext<TRequest>(request);

        var validationResults = await Task.WhenAll(
            _validators.Select(v => v.ValidateAsync(context, cancellationToken)));

        var failures = validationResults
            .SelectMany(r => r.Errors)
            .Where(f => f != null)
            .ToList();

        if (failures.Any())
        {
            _logger.LogWarning(
                "Validation failed for {RequestType}: {Errors}",
                typeof(TRequest).Name,
                string.Join(", ", failures.Select(f => f.ErrorMessage)));

            throw new ValidationException(failures);
        }

        return await next();
    }
}
```

### 2.3 Création d'un middleware de gestion d'erreurs

Créez **Middleware/ErrorHandlingMiddleware.cs** :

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

class ErrorHandlingMiddleware {
    - _next : RequestDelegate
    - _logger : ILogger<ErrorHandlingMiddleware>
    --
    + ErrorHandlingMiddleware(next : RequestDelegate, logger : ILogger)
    --
    + InvokeAsync(context : HttpContext) : Task
    - {static} HandleValidationExceptionAsync(context, exception) : Task
    - {static} HandleExceptionAsync(context, exception) : Task
}

class "RequestDelegate" as RequestDelegate <<ASP.NET Core>> {}
class "HttpContext" as HttpContext <<ASP.NET Core>> {}
class "ValidationException" as ValidationException <<FluentValidation>> {}

ErrorHandlingMiddleware --> RequestDelegate : _next (handler suivant)
ErrorHandlingMiddleware ..> HttpContext : lit/écrit
ErrorHandlingMiddleware ..> ValidationException : intercepte

note top of ErrorHandlingMiddleware
  **Middleware ASP.NET Core** de gestion globale des erreurs.
  Placé en tête du pipeline HTTP pour intercepter
  toutes les exceptions non gérées en aval.
  Evite de répéter les try/catch dans chaque Controller.
  Enregistré dans Program.cs :
  app.UseMiddleware<ErrorHandlingMiddleware>()
end note

note right of ErrorHandlingMiddleware::InvokeAsync
  Appelle **_next(context)** pour passer
  au middleware ou handler suivant.
  Si une exception remonte :
  
  **ValidationException** (FluentValidation)
  → LogWarning (erreur attendue, pas critique)
  → HandleValidationExceptionAsync → **400 Bad Request**
  
  **Exception** (toute autre exception)
  → LogError (erreur inattendue, critique)
  → HandleExceptionAsync → **500 Internal Server Error**
  
  Deux niveaux de log distincts :
  Warning pour la validation (flux normal),
  Error pour les exceptions inattendues.
end note

note left of ValidationException
  **HandleValidationExceptionAsync → 400 Bad Request**
  Content-Type : application/json
  
  Les erreurs sont **groupées par propriété**
  via GroupBy(e => e.PropertyName) :
  {
    "productId": ["ProductId is required"],
    "quantity": ["Must be > 0", "Cannot exceed 1000"]
  }
  
  Structure de réponse (ProblemDetails-like) :
  {
    "type": "ValidationError",
    "title": "One or more validation errors occurred",
    "status": 400,
    "errors": { ... }
  }
  Sérialisé en **camelCase** via JsonNamingPolicy.
end note

note right of RequestDelegate
  **HandleExceptionAsync → 500 Internal Server Error**
  Content-Type : application/json
  
  Structure de réponse :
  {
    "type": "ServerError",
    "title": "An error occurred...",
    "status": 500,
    "detail": "<exception.Message>"
  }
  ⚠ En production, masquer le detail
  pour ne pas exposer les détails internes
  (stack trace, noms de tables, etc.)
  Sérialisé en **camelCase** via JsonNamingPolicy.
end note

@enduml
```

#### Le code de `ErrorHandlingMiddleware` {collapsible="true"}

```c#
using FluentValidation;
using System.Text.Json;

public class ErrorHandlingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<ErrorHandlingMiddleware> _logger;

    public ErrorHandlingMiddleware(
        RequestDelegate next,
        ILogger<ErrorHandlingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (ValidationException ex)
        {
            _logger.LogWarning("Validation error: {Errors}", ex.Message);
            await HandleValidationExceptionAsync(context, ex);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "An unexpected error occurred");
            await HandleExceptionAsync(context, ex);
        }
    }

    private static Task HandleValidationExceptionAsync(
        HttpContext context,
        ValidationException exception)
    {
        context.Response.ContentType = "application/json";
        context.Response.StatusCode = StatusCodes.Status400BadRequest;

        var errors = exception.Errors
            .GroupBy(e => e.PropertyName)
            .ToDictionary(
                g => g.Key,
                g => g.Select(e => e.ErrorMessage).ToArray());

        var response = new
        {
            type = "ValidationError",
            title = "One or more validation errors occurred",
            status = 400,
            errors
        };

        return context.Response.WriteAsync(
            JsonSerializer.Serialize(response, new JsonSerializerOptions
            {
                PropertyNamingPolicy = JsonNamingPolicy.CamelCase
            }));
    }

    private static Task HandleExceptionAsync(
        HttpContext context,
        Exception exception)
    {
        context.Response.ContentType = "application/json";
        context.Response.StatusCode = StatusCodes.Status500InternalServerError;

        var response = new
        {
            type = "ServerError",
            title = "An error occurred while processing your request",
            status = 500,
            detail = exception.Message
        };

        return context.Response.WriteAsync(
            JsonSerializer.Serialize(response, new JsonSerializerOptions
            {
                PropertyNamingPolicy = JsonNamingPolicy.CamelCase
            }));
    }
}
```

### 2.4 Configuration dans Program.cs

**Les nouveaux imports**

1. Ajoutez `using FluentValidation;` en haut du fichier.
   FluentValidation est la librairie qui va permettre de définir des règles de validation
   découplées de vos Commands et Queries.

**La configuration MediatR**

2. Transformez le `AddMediatR(...)` en bloc multi-lignes avec des accolades
   pour pouvoir y ajouter plusieurs instructions de configuration.

3. Ajoutez `cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(ValidationBehavior<,>))`
   à l'intérieur du bloc de configuration MediatR.
   Un Pipeline Behavior est un intercepteur qui s'exécute **avant** chaque Handler.
   Ici, `ValidationBehavior` se chargera de valider automatiquement chaque message
   entrant avant qu'il n'atteigne son Handler, sans que vous ayez à appeler
   la validation manuellement.

> L'ordre des `cfg.` dans le bloc MediatR est important :
> enregistrez d'abord `RegisterServicesFromAssembly`, puis vos Behaviors.
{style="warning"}

**L'enregistrement de FluentValidation**

4. Ajoutez `builder.Services.AddValidatorsFromAssembly(Assembly.GetExecutingAssembly())`.
   Cette ligne scanne l'assembly pour y découvrir automatiquement tous vos validateurs,
   de la même façon que MediatR découvre vos Handlers.

**Le middleware de gestion d'erreurs**

5. Ajoutez `app.UseMiddleware<ErrorHandlingMiddleware>()` **avant** tous les autres middlewares,
   notamment avant `UseSwagger` et `UseAuthorization`.
   Placé en premier, il intercepte toutes les exceptions non gérées de l'application
   et leur applique un traitement uniforme avant de renvoyer une réponse à l'appelant.

> L'ordre des middlewares est critique dans ASP.NET Core : ils s'exécutent
> dans l'ordre dans lequel ils sont déclarés. Un middleware de gestion d'erreurs
> doit toujours être déclaré en premier pour pouvoir capturer les exceptions
> des middlewares suivants.
{style="warning"}

#### Le code de `Program.cs` {collapsible="true"}

```c#
using System.Reflection;
using MediatR;
using FluentValidation;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

// MediatR avec le ValidationBehavior
builder.Services.AddMediatR(cfg =>
{
    cfg.RegisterServicesFromAssembly(Assembly.GetExecutingAssembly());
    cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(ValidationBehavior<,>));
});

// FluentValidation
builder.Services.AddValidatorsFromAssembly(Assembly.GetExecutingAssembly());

builder.Services.AddSingleton<IOrderRepository, InMemoryOrderRepository>();

var app = builder.Build();

// Middleware de gestion d'erreurs
app.UseMiddleware<ErrorHandlingMiddleware>();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseAuthorization();
app.MapControllers();

app.Run();
```

### 2.5 Test de la validation

#### Test avec des données invalides :

```bash
curl -X POST http://localhost:5001/api/orders \
  -H "Content-Type: application/json" \
  -d '{
    "productId": "",
    "quantity": -5,
    "price": 0
  }'
```

#### Réponse attendue (400 Bad Request) :

```json
{
  "type": "ValidationError",
  "title": "One or more validation errors occurred",
  "status": 400,
  "errors": {
    "ProductId": [
      "ProductId is required"
    ],
    "Quantity": [
      "Quantity must be greater than 0"
    ],
    "Price": [
      "Price must be greater than 0"
    ]
  }
}
```

**Point de validation :** La requête doit échouer AVANT d'atteindre le Handler.

---

## ÉTAPE 3 — API Gateway avec YARP

### 3.1 Création du projet Gateway

```bash
# Créer la solution si elle n'existe pas
dotnet new sln -n ShopFlow

# Créer le projet Gateway
dotnet new webapi -n ShopFlow.Gateway -o Gateway
dotnet sln add Gateway/ShopFlow.Gateway.csproj

cd Gateway
```

### 3.2 Installation de YARP

```bash
dotnet add package Yarp.ReverseProxy
```

### 3.3 Configuration dans appsettings.json

#### Comprendre la configuration YARP

**La section `Logging`**

1. Le niveau de log par défaut est `Information` : toutes les traces de niveau Information
   et supérieur (Warning, Error) seront enregistrées.

2. Les logs internes d'ASP.NET Core sont limités à `Warning` pour éviter le bruit,
   tandis que les logs YARP restent à `Information` pour garder une visibilité
   sur le trafic proxifié.

**La section `ReverseProxy`**

La configuration du proxy se divise en deux blocs complémentaires : les **Routes** et les **Clusters**.

**Les Routes**

Les routes définissent les règles d'entrée : quel chemin d'URL doit être intercepté,
et vers quel cluster il doit être redirigé.

3. La route `orders-route` intercepte toutes les requêtes dont le chemin commence par `/api/orders/`.
   Le segment `{**catch-all}` est un paramètre générique qui capture tout ce qui suit,
   quelle que soit la profondeur du chemin.

4. Le `ClusterId` fait le lien entre la route et le cluster cible.
   Ici, `orders-route` pointe vers `order-service`.

5. La section `Transforms` avec `PathPattern` indique que le chemin est conservé tel quel
   lors du transfert vers le service cible. Vous pourriez ici réécrire l'URL
   si le service destination expose ses routes différemment.

6. La route `products-route` suit exactement le même principe pour `/api/products/`,
   en pointant vers `product-service`.

**Les Clusters**

Les clusters définissent les services cibles, c'est-à-dire **où** les requêtes
doivent physiquement être envoyées.

7. Chaque cluster contient une ou plusieurs `Destinations`, ce qui permet
   de configurer du load balancing en ajoutant des entrées `destination2`, `destination3`, etc.

8. `order-service` redirige vers `http://localhost:5001`
   et `product-service` vers `http://localhost:5002`.
   En production, ces adresses pointeraient vers vos services réels
   (conteneurs Docker, machines distantes, etc.).

> En développement, vos microservices tournent sur des ports locaux différents.
> En production, remplacez ces adresses par les URLs de vos services déployés.
{style="note"}

> Une route sans `ClusterId` correspondant lèvera une erreur au démarrage de l'application.
> Vérifiez toujours que chaque `ClusterId` déclaré dans une route existe bien dans `Clusters`.
{style="warning"}

Modifier le contenu de **appsettings.json**

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Yarp": "Information"
    }
  },
  "AllowedHosts": "*",
  "ReverseProxy": {
    "Routes": {
      "orders-route": {
        "ClusterId": "order-service",
        "Match": {
          "Path": "/api/orders/{**catch-all}"
        },
        "Transforms": [
          {
            "PathPattern": "/api/orders/{**catch-all}"
          }
        ]
      },
      "products-route": {
        "ClusterId": "product-service",
        "Match": {
          "Path": "/api/products/{**catch-all}"
        },
        "Transforms": [
          {
            "PathPattern": "/api/products/{**catch-all}"
          }
        ]
      }
    },
    "Clusters": {
      "order-service": {
        "Destinations": {
          "destination1": {
            "Address": "http://localhost:5001"
          }
        }
      },
      "product-service": {
        "Destinations": {
          "destination1": {
            "Address": "http://localhost:5002"
          }
        }
      }
    }
  }
}
```

### 3.4 Configuration dans Program.cs

**Configurer YARP dans le `Program.cs`**

**L'enregistrement des services**

1. Ajoutez `builder.Services.AddReverseProxy()` suivi de `.LoadFromConfig(...)`.
   Ces deux appels enchaînés enregistrent YARP dans le conteneur DI et lui indiquent
   de lire sa configuration depuis la section `ReverseProxy` de votre `appsettings.json`,
   celle que vous avez définie précédemment.

> `GetSection("ReverseProxy")` doit correspondre exactement au nom de la section
> dans votre fichier de configuration. La casse est importante.
{style="warning"}

**Le middleware de logging**

2. Ajoutez un middleware personnalisé avec `app.Use(async (context, next) => { ... })`,
   **après** le bloc Swagger et **avant** `app.MapReverseProxy()`.
   Ce middleware s'intercale dans le pipeline pour tracer chaque requête entrante
   et chaque réponse sortante.

3. À l'intérieur du middleware, résolvez le logger via `context.RequestServices.GetRequiredService<ILogger<Program>>()`.
   On utilise ici la résolution de service à la demande plutôt que l'injection constructeur,
   car un middleware inline n'a pas de constructeur.

4. Loggez la méthode HTTP et le chemin **avant** `await next()`, puis le status code **après**.
   `await next()` transfère l'exécution au middleware suivant dans le pipeline.
   Tout

```c#
var builder = WebApplication.CreateBuilder(args);

// YARP Reverse Proxy
builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));

builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

// Middleware de logging personnalisé
app.Use(async (context, next) =>
{
    var logger = context.RequestServices.GetRequiredService<ILogger<Program>>();
    logger.LogInformation(
        "Gateway received: {Method} {Path}",
        context.Request.Method,
        context.Request.Path);

    await next();

    logger.LogInformation(
        "Gateway responded: {StatusCode}",
        context.Response.StatusCode);
});

// YARP
app.MapReverseProxy();

app.Run("http://localhost:5000");
```

### 3.5 Configuration des ports des services

#### Order.API — Properties/launchSettings.json :

1. Définissez un profil de lancement nommé `http` avec `"commandName": "Project"`.
   Ce nom indique qu'il s'agit d'un lancement direct du projet .NET,
   par opposition à un lancement via Docker ou IIS par exemple.

2. Fixez `"applicationUrl"` à `http://localhost:5001`.
   C'est le port sur lequel ce microservice sera joignable localement.
   Il doit correspondre exactement à l'adresse déclarée dans la configuration
   YARP de votre Gateway pour ce service.

3. Définissez `ASPNETCORE_ENVIRONMENT` à `"Development"`.
   Cette variable d'environnement active les comportements spécifiques au développement,
   notamment l'affichage de Swagger et les pages d'erreurs détaillées.

> Chaque microservice doit écouter sur un port unique.
> Si vous avez un service `order-service` sur `5001`,
> votre `product-service` devra être configuré sur `5002`, et ainsi de suite.
{style="warning"}

> Le `launchSettings.json` est un fichier local à la machine de développement.
> Il ne doit pas être utilisé pour configurer les ports en production :
> préférez les variables d'environnement ou la configuration du conteneur Docker.
{style="note"}
> 
```json
{
  "profiles": {
    "http": {
      "commandName": "Project",
      "applicationUrl": "http://localhost:5001",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
```

#### Product.API — Properties/launchSettings.json :

```json
{
  "profiles": {
    "http": {
      "commandName": "Project",
      "applicationUrl": "http://localhost:5002",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
```

#### Gateway — Properties/launchSettings.json :

```json
{
  "profiles": {
    "http": {
      "commandName": "Project",
      "applicationUrl": "http://localhost:5000",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
```

### 3.6 Démarrage de tous les services

Ouvrez **3 terminaux distincts** :

```bash
# Terminal 1 - Order Service
cd Order.API
dotnet run

# Terminal 2 - Product Service (à créer si pas encore fait)
cd Product.API
dotnet run

# Terminal 3 - Gateway
cd Gateway
dotnet run
```

### 3.7 Test du Gateway

#### Test via le Gateway :

```bash
# Via le Gateway (port 5000)
curl http://localhost:5000/api/orders/12345

# Vous devriez voir dans les logs du Gateway :
# Gateway received: GET /api/orders/12345
# Et dans les logs du Order Service :
# Fetching order 12345
```

**Point de validation :** Les requêtes passent bien par le Gateway et sont routées vers le bon service.

---

## ÉTAPE 4 — Communication Refit : Order → Product

### 4.1 Création du Product Service (si pas encore fait)

```bash
dotnet new webapi -n ShopFlow.Product -o Product.API
dotnet sln add Product.API/ShopFlow.Product.csproj
cd Product.API
```

### 4.2 Implémentation du Product Service

#### Models/Product.cs :

```c#
public class Product
{
    public string Id { get; set; }
    public string Name { get; set; }
    public int StockQuantity { get; set; }
    public decimal Price { get; set; }
}
```

#### Controllers/ProductsController.cs :

**Les données en mémoire**

1. Une liste statique `_products` est initialisée directement dans le Controller
   avec trois produits de démonstration.
   Le mot-clé `static` garantit qu'elle est partagée entre toutes les instances du Controller,
   simulant ainsi une source de données persistante le temps de l'exécution.

> Cette approche est uniquement valable pour un contexte de démonstration.
> En conditions réelles, ces données proviendraient d'un repository
> injecté via le constructeur, comme vous l'avez vu dans le service `order-service`.
{style="warning"}

**L'endpoint `GetProduct`**

2. `GET /api/products/{id}` recherche un produit par son identifiant avec `FirstOrDefault`.
   Si aucun produit ne correspond, un `404 Not Found` est retourné avec un message explicite.
   Dans le cas contraire, le produit est retourné tel quel avec un `200 OK`.

### L'endpoint `CheckStock`

3. `POST /api/products/{id}/check-stock` vérifie si le stock disponible
   est suffisant pour couvrir la quantité demandée.
   L'id du produit est récupéré depuis l'URL, et la quantité souhaitée
   depuis le corps de la requête via `[FromBody]`.

4. La disponibilité est calculée par une simple comparaison :
   `product.StockQuantity >= request.Quantity`.
   Le résultat est encapsulé dans un `CheckStockResponse` qui expose
   toutes les informations utiles à l'appelant : disponibilité, stock actuel
   et quantité demandée.

**Les modèles**

5. `CheckStockRequest` est le modèle entrant : il ne contient que la quantité demandée,
   l'id du produit étant déjà fourni par l'URL.

6. `CheckStockResponse` est le modèle sortant : il retourne une réponse enrichie
   plutôt qu'un simple booléen, ce qui évite à l'appelant de faire
   des appels supplémentaires pour obtenir le contexte.

> Remarquez que ce Controller n'utilise pas MediatR : c'est un microservice
> simple qui n'en a pas besoin pour l'instant. MediatR n'est pas une obligation,
> mais une option à adopter dès que la complexité des handlers le justifie.
{style="note"}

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

class ProductsController {
    - {static} _products : List<Product>
    --
    + GetProduct(id : string) : IActionResult
    + CheckStock(id : string, request : CheckStockRequest) : IActionResult
}

class "ControllerBase" as ControllerBase <<ASP.NET Core>> {}

class Product {
    + Id : string
    + Name : string
    + StockQuantity : int
    + Price : decimal
}

class CheckStockRequest {
    + Quantity : int
}

class CheckStockResponse {
    + ProductId : string
    + Available : bool
    + CurrentStock : int
    + RequestedQuantity : int
}

ProductsController --|> ControllerBase
ProductsController ..> Product : lit
ProductsController ..> CheckStockRequest : reçoit (FromBody)
ProductsController ..> CheckStockResponse : retourne

note top of ProductsController
  **Contrôleur REST** exposant les données produits.
  Annotations : **[ApiController]** [Route("api/[controller]")]
  
  ⚠ Les données sont stockées dans une **liste statique
  en mémoire** (_products).
  Usage réservé au développement / prototype :
  aucune persistance, données perdues au redémarrage,
  non thread-safe en écriture.
  En production, remplacer par un vrai repository.
end note

note right of ProductsController::GetProduct
  **GET /api/products/{id}**
  
  Recherche par Id via FirstOrDefault.
  Codes HTTP possibles :
  - **200 OK** → Product sérialisé en JSON
  - **404 Not Found** → aucun produit avec cet Id
end note

note right of ProductsController::CheckStock
  **POST /api/products/{id}/check-stock**
  
  Vérifie si le stock disponible est suffisant :
  available = StockQuantity >= request.Quantity
  
  Codes HTTP possibles :
  - **200 OK** → CheckStockResponse (même si indisponible,
    c'est une réponse métier valide, pas une erreur HTTP)
  - **404 Not Found** → produit introuvable
  
  ⚠ Méthode POST plutôt que GET car elle reçoit
  un body JSON (CheckStockRequest).
end note

note bottom of Product
  Données de test initialisées en dur :
  - PROD-001 : Laptop, stock 10, 999.99€
  - PROD-002 : Mouse, stock 50, 29.99€
  - PROD-003 : Keyboard, **stock 0** (rupture)
end note

note bottom of CheckStockResponse
  Retourne les 4 informations nécessaires
  au client pour afficher un résultat complet :
  - **Available** : boolean de disponibilité
  - **CurrentStock** : stock réel actuel
  - **RequestedQuantity** : echo de la demande
  Evite au client de recalculer la disponibilité
  lui-même.
end note

@enduml
```


```c#
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private static readonly List<Product> _products = new()
    {
        new Product { Id = "PROD-001", Name = "Laptop", StockQuantity = 10, Price = 999.99m },
        new Product { Id = "PROD-002", Name = "Mouse", StockQuantity = 50, Price = 29.99m },
        new Product { Id = "PROD-003", Name = "Keyboard", StockQuantity = 0, Price = 79.99m }
    };

    [HttpGet("{id}")]
    public IActionResult GetProduct(string id)
    {
        var product = _products.FirstOrDefault(p => p.Id == id);
        if (product == null)
            return NotFound(new { message = $"Product {id} not found" });

        return Ok(product);
    }

    [HttpPost("{id}/check-stock")]
    public IActionResult CheckStock(string id, [FromBody] CheckStockRequest request)
    {
        var product = _products.FirstOrDefault(p => p.Id == id);
        if (product == null)
            return NotFound(new { message = $"Product {id} not found" });

        var available = product.StockQuantity >= request.Quantity;

        return Ok(new CheckStockResponse
        {
            ProductId = id,
            Available = available,
            CurrentStock = product.StockQuantity,
            RequestedQuantity = request.Quantity
        });
    }
}

public class CheckStockRequest
{
    public int Quantity { get; set; }
}

public class CheckStockResponse
{
    public string ProductId { get; set; }
    public bool Available { get; set; }
    public int CurrentStock { get; set; }
    public int RequestedQuantity { get; set; }
}
```

#### Program.cs :

1. Enregistrez `AddControllers()` dans les services.
   Ce microservice est une API REST classique sans MediatR :
   seul le strict nécessaire est enregistré, conformément au principe de simplicité.

2. Ajoutez `AddEndpointsApiExplorer()` et `AddSwaggerGen()` pour exposer
   la documentation de l'API en environnement de développement.

3. Activez Swagger uniquement dans le bloc `app.Environment.IsDevelopment()`.
   En production, la documentation ne doit pas être exposée publiquement.

4. Appelez `app.UseAuthorization()` avant `app.MapControllers()`.
   L'ordre des middlewares est important : l'autorisation doit être
   configurée avant que les routes ne soient mappées.

5. Démarrez l'application sur `http://localhost:5002` avec `app.Run("http://localhost:5002")`.
   Ce port doit correspondre exactement à l'adresse déclarée pour `product-service`
   dans la configuration YARP de votre Gateway.

> Comparez ce `Program.cs` avec celui du `order-service` :
> il est volontairement plus simple, sans MediatR ni middleware de gestion d'erreurs.
> Chaque service n'embarque que ce dont il a réellement besoin.
{style="note"}

```c#
var builder = WebApplication.CreateBuilder(args);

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

app.Run("http://localhost:5002");
```

### 4.3 Configuration Refit dans Order Service

#### Installation :

```bash
cd ../Order.API
dotnet add package Refit.HttpClientFactory
```

#### Création de l'interface Refit :

Créez **Infrastructure/Clients/IProductServiceClient.cs** :

**L'interface `IProductServiceClient`**

1. Installez le package NuGet **Refit** et ajoutez `using Refit;` en haut du fichier.
   Refit est une librairie qui génère automatiquement un client HTTP à partir
   d'une interface C#, sans que vous ayez à écrire le code d'appel HTTP manuellement.

2. Créez une interface `IProductServiceClient` et décorez chaque méthode
   avec un attribut Refit correspondant au verbe HTTP souhaité : `[Get(...)]` ou `[Post(...)]`.
   L'attribut prend en paramètre le chemin de l'endpoint cible.

3. Déclarez `GetProductAsync` avec `[Get("/api/products/{id}")]`.
   Le paramètre `string id` dans la signature de la méthode sera automatiquement
   injecté dans le segment `{id}` de l'URL par Refit.

4. Déclarez `CheckStockAsync` avec `[Post("/api/products/{id}/check-stock")]`.
   Le paramètre `id` est résolu depuis l'URL comme précédemment,
   et le paramètre décoré avec `[Body]` sera sérialisé en JSON
   et envoyé dans le corps de la requête.

> Chaque nom de paramètre de méthode doit correspondre exactement
> au nom du segment entre accolades dans l'URL.
> `string id` correspond à `{id}`, `string productId` ne fonctionnerait pas.
{style="warning"}

**Les DTOs**

5. Créez `ProductDto` avec les propriétés retournées par l'endpoint `GET /api/products/{id}`.
   Ce DTO doit correspondre à la structure JSON renvoyée par le `product-service`.

6. Créez `CheckStockRequestDto` avec uniquement la quantité demandée.
   Il correspond au corps envoyé à l'endpoint `check-stock`,
   de la même façon que le `CheckStockRequest` côté serveur.

7. Créez `CheckStockResponseDto` avec toutes les propriétés retournées par l'endpoint.
   Il doit refléter fidèlement la structure de `CheckStockResponse` côté serveur.

> Remarquez le suffixe `Dto` sur toutes les classes côté client :
> elles sont distinctes des modèles du `product-service`, même si elles se ressemblent.
> Ce découplage est intentionnel — le client ne doit pas dépendre
> des types internes d'un autre service.
{style="note"}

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

interface IProductServiceClient <<Refit>> {
    + GetProductAsync(id : string) : Task<ProductDto>
    + CheckStockAsync(id : string, request : CheckStockRequestDto) : Task<CheckStockResponseDto>
}

class ProductDto {
    + Id : string
    + Name : string
    + StockQuantity : int
    + Price : decimal
}

class CheckStockRequestDto {
    + Quantity : int
}

class CheckStockResponseDto {
    + ProductId : string
    + Available : bool
    + CurrentStock : int
    + RequestedQuantity : int
}

IProductServiceClient ..> ProductDto : retourne
IProductServiceClient ..> CheckStockRequestDto : envoie (Body)
IProductServiceClient ..> CheckStockResponseDto : retourne

note top of IProductServiceClient
  **Client HTTP typé** généré automatiquement par **Refit**.
  L'interface seule suffit : Refit génère l'implémentation
  concrète à l'exécution via reflection.
  Enregistré dans la DI via :
  services.AddRefitClient<IProductServiceClient>()
          .ConfigureHttpClient(c => c.BaseAddress = new Uri(...))
  
  Miroir du **ProductsController** du service distant :
  chaque méthode correspond exactement à un endpoint REST.
end note

note right of IProductServiceClient::GetProductAsync
  **GET /api/products/{id}**
  L'annotation **[Get]** + le paramètre {id}
  sont interpolés dans l'URL automatiquement.
  Lance une **ApiException** si le serveur
  retourne un code HTTP d'erreur (404, 500…).
end note

note right of IProductServiceClient::CheckStockAsync
  **POST /api/products/{id}/check-stock**
  **[Body]** indique à Refit de sérialiser
  CheckStockRequestDto en JSON dans le body
  de la requête HTTP.
  Lance une **ApiException** si le serveur
  retourne un code HTTP d'erreur.
end note

note bottom of ProductDto
  DTO miroir du modèle **Product** exposé
  par le service distant.
  Découplé du modèle de domaine local :
  toute évolution interne n'impacte pas
  ce contrat tant que l'API reste stable.
end note

note bottom of CheckStockResponseDto
  Miroir exact de **CheckStockResponse**
  du ProductsController distant.
  Le suffixe **Dto** distingue explicitement
  les contrats distants des modèles locaux.
end note

@enduml
```


```c#
using Refit;

public interface IProductServiceClient
{
    [Get("/api/products/{id}")]
    Task<ProductDto> GetProductAsync(string id);

    [Post("/api/products/{id}/check-stock")]
    Task<CheckStockResponseDto> CheckStockAsync(string id, [Body] CheckStockRequestDto request);
}

public class ProductDto
{
    public string Id { get; set; }
    public string Name { get; set; }
    public int StockQuantity { get; set; }
    public decimal Price { get; set; }
}

public class CheckStockRequestDto
{
    public int Quantity { get; set; }
}

public class CheckStockResponseDto
{
    public string ProductId { get; set; }
    public bool Available { get; set; }
    public int CurrentStock { get; set; }
    public int RequestedQuantity { get; set; }
}
```

### 4.4 Configuration dans Program.cs

1. Ajoutez `using Refit;` en haut du fichier.

2. Enregistrez le client Refit avec `builder.Services.AddRefitClient<IProductServiceClient>()`,
   suivi de `.ConfigureHttpClient(c => c.BaseAddress = new Uri("http://localhost:5002"))`.
   Ces deux appels enchaînés enregistrent le client HTTP généré par Refit dans le conteneur DI
   et lui indiquent l'adresse de base du `product-service` vers lequel toutes les requêtes seront envoyées.

> L'adresse `http://localhost:5002` doit correspondre exactement au port
> sur lequel le `product-service` est configuré dans son `launchSettings.json`.
{style="warning"}

> Placez l'enregistrement Refit après les autres enregistrements de services
> et avant `var app = builder.Build()`.
{style="note"}

> Grâce à cet enregistrement, `IProductServiceClient` pourra être injecté
> directement dans vos Handlers via le constructeur, comme n'importe quel autre service.
> Refit se charge de générer l'implémentation concrète pour vous.
{style="note"}


```c#
using Refit;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

builder.Services.AddMediatR(cfg =>
{
    cfg.RegisterServicesFromAssembly(Assembly.GetExecutingAssembly());
    cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(ValidationBehavior<,>));
});

builder.Services.AddValidatorsFromAssembly(Assembly.GetExecutingAssembly());
builder.Services.AddSingleton<IOrderRepository, InMemoryOrderRepository>();

// Configuration Refit
builder.Services.AddRefitClient<IProductServiceClient>()
    .ConfigureHttpClient(c => c.BaseAddress = new Uri("http://localhost:5002"));

var app = builder.Build();

app.UseMiddleware<ErrorHandlingMiddleware>();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseAuthorization();
app.MapControllers();

app.Run("http://localhost:5001");
```

### 4.5 Modification du CreateOrderHandler

Mettez à jour **Application/Handlers/CreateOrderHandler.cs** :

**Le constructeur**

1. Ajoutez `IProductServiceClient` comme nouvelle dépendance dans le constructeur.
   Refit ayant été enregistré dans le conteneur DI à l'étape précédente,
   il peut être injecté comme n'importe quel autre service.

**La vérification de stock**

2. Avant de créer la commande, appelez `_productClient.CheckStockAsync()`
   en lui passant l'identifiant du produit et un `CheckStockRequestDto`
   contenant la quantité demandée.
   Cette étape interroge le `product-service` pour s'assurer que le stock est suffisant
   avant d'aller plus loin.

3. Si `stockCheck.Available` est `false`, loggez un `Warning` et levez
   une `InvalidOperationException` avec un message explicite indiquant
   le stock demandé et le stock disponible.
   On interrompt volontairement le traitement : créer une commande
   sans stock disponible n'a pas de sens métier.

4. Encadrez l'appel à `CheckStockAsync` dans un bloc `try/catch`
   qui intercepte spécifiquement `ApiException`.
   `ApiException` est le type d'exception levé par Refit en cas d'erreur HTTP.
   On le distingue des autres exceptions pour lui appliquer un traitement dédié :
   relancer une `InvalidOperationException` avec un message métier clair,
   en conservant l'exception d'origine comme `inner exception` pour la traçabilité.

> Notez la différence entre les deux cas d'erreur :
> - Stock insuffisant → `LogWarning` : c'est un cas métier attendu
> - Erreur HTTP → `LogError` : c'est une défaillance technique inattendue
    {style="note"}

**La création de la commande**

5. Le bloc de création de l'ordre reste inchangé.
   Il n'est atteint que si la vérification de stock a réussi,
   ce qui garantit qu'une commande ne peut être créée
   que lorsque le stock est disponible.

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

class CreateOrderHandler {
    - _repository : IOrderRepository
    - _productClient : IProductServiceClient
    - _logger : ILogger<CreateOrderHandler>
    --
    + CreateOrderHandler(repository, productClient, logger)
    --
    + Handle(request : CreateOrderCommand, cancellationToken) : Task<CreateOrderResponse>
}

interface "IRequestHandler<CreateOrderCommand, CreateOrderResponse>" as IRequestHandler <<MediatR>> {}

interface IOrderRepository {
    + AddAsync(order : Order) : Task
}

interface IProductServiceClient <<Refit>> {
    + CheckStockAsync(id, request) : Task<CheckStockResponseDto>
}

class CreateOrderCommand {
    + ProductId : string
    + Quantity : int
    + Price : decimal
}

class CreateOrderResponse {
    + OrderId : string
    + Status : string
}

class Order {
    + Id : string
    + ProductId : string
    + Quantity : int
    + Price : decimal
    + Status : string
    + CreatedAt : DateTime
}

class CheckStockRequestDto {
    + Quantity : int
}

class CheckStockResponseDto {
    + Available : bool
    + CurrentStock : int
}

class "ApiException" as ApiException <<Refit>> {}

CreateOrderHandler ..|> IRequestHandler
CreateOrderHandler --> IOrderRepository : persiste
CreateOrderHandler --> IProductServiceClient : vérifie le stock
CreateOrderHandler ..> CreateOrderCommand : consomme
CreateOrderHandler ..> CreateOrderResponse : retourne
CreateOrderHandler ..> Order : crée
CreateOrderHandler ..> CheckStockRequestDto : envoie
CreateOrderHandler ..> CheckStockResponseDto : lit
CreateOrderHandler ..> ApiException : intercepte

note top of CreateOrderHandler
  **Handler MediatR** du cas d'usage "Créer une commande".
  Orchestre deux responsabilités dans l'ordre :
  1. Vérification du stock via appel HTTP distant (Refit)
  2. Persistance de la commande si stock suffisant
  
  Dépend de trois services injectés :
  - **IOrderRepository** : persistance locale
  - **IProductServiceClient** : client HTTP vers ProductService
  - **ILogger** : traçabilité de chaque étape
end note

note right of CreateOrderHandler::Handle
  **Étape 1 — Log d'entrée**
  Trace ProductId et Quantity pour le suivi
  opérationnel dès le début du traitement.

  **Étape 2 — Vérification du stock**
  Appel HTTP via Refit : CheckStockAsync.
  Deux cas d'échec distincts :
  - Stock insuffisant (réponse 200 mais Available=false)
    → LogWarning + throw InvalidOperationException
    avec détail du stock demandé vs disponible.
  - Erreur HTTP (ApiException : 404, 500…)
    → LogError + throw InvalidOperationException
    (wrapping pour ne pas exposer ApiException en amont).

  **Étape 3 — Création de l'Order**
  Uniquement si le stock est confirmé disponible.
  Id généré via Guid.NewGuid().
  Status initialisé à **"Pending"**.
  CreatedAt en **UTC** (bonne pratique multi-timezone).

  **Étape 4 — Persistance**
  AddAsync sans SaveChanges explicite :
  la transaction est gérée en amont
  (Unit of Work / middleware).

  **Étape 5 — Retour**
  Retourne uniquement OrderId et Status,
  pas l'entité complète.
end note

note left of IProductServiceClient
  Appel **inter-services** via HTTP.
  Point de couplage réseau : toute
  indisponibilité du ProductService
  bloque la création de commande.
  À renforcer en production avec :
  - **Retry** (Polly)
  - **Circuit Breaker**
  - **Timeout**
end note

note bottom of Order
  Entité créée avec un état initial fixe :
  Status = **"Pending"**
  CreatedAt = **DateTime.UtcNow**
  Id = **Guid.NewGuid().ToString()**
  ⚠ Pas de Factory Method ici :
  la construction est directe via
  un initialiseur d'objet.
end note

@enduml
```

```c#
using MediatR;

public class CreateOrderHandler : IRequestHandler<CreateOrderCommand, CreateOrderResponse>
{
    private readonly IOrderRepository _repository;
    private readonly IProductServiceClient _productClient;
    private readonly ILogger<CreateOrderHandler> _logger;

    public CreateOrderHandler(
        IOrderRepository repository,
        IProductServiceClient productClient,
        ILogger<CreateOrderHandler> logger)
    {
        _repository = repository;
        _productClient = productClient;
        _logger = logger;
    }

    public async Task<CreateOrderResponse> Handle(
        CreateOrderCommand request,
        CancellationToken cancellationToken)
    {
        _logger.LogInformation(
            "Creating order for Product {ProductId}, Quantity {Quantity}",
            request.ProductId,
            request.Quantity);

        // Vérification du stock via Refit
        try
        {
            var stockCheck = await _productClient.CheckStockAsync(
                request.ProductId,
                new CheckStockRequestDto { Quantity = request.Quantity });

            if (!stockCheck.Available)
            {
                _logger.LogWarning(
                    "Insufficient stock for Product {ProductId}. Requested: {Requested}, Available: {Available}",
                    request.ProductId,
                    request.Quantity,
                    stockCheck.CurrentStock);

                throw new InvalidOperationException(
                    $"Insufficient stock for product {request.ProductId}. " +
                    $"Requested: {request.Quantity}, Available: {stockCheck.CurrentStock}");
            }

            _logger.LogInformation(
                "Stock check passed for Product {ProductId}",
                request.ProductId);
        }
        catch (ApiException ex)
        {
            _logger.LogError(ex, "Error checking stock for Product {ProductId}", request.ProductId);
            throw new InvalidOperationException(
                $"Unable to verify stock for product {request.ProductId}", ex);
        }

        // Création de la commande
        var order = new Order
        {
            Id = Guid.NewGuid().ToString(),
            ProductId = request.ProductId,
            Quantity = request.Quantity,
            Price = request.Price,
            Status = "Pending",
            CreatedAt = DateTime.UtcNow
        };

        await _repository.AddAsync(order);

        _logger.LogInformation("Order {OrderId} created successfully", order.Id);

        return new CreateOrderResponse
        {
            OrderId = order.Id,
            Status = order.Status
        };
    }
}
```

### 4.6 Test de la communication Refit

#### Démarrez les services :

```bash
# Terminal 1
cd Product.API && dotnet run

# Terminal 2
cd Order.API && dotnet run

# Terminal 3
cd Gateway && dotnet run
```

#### Test avec stock suffisant :

```bash
curl -X POST http://localhost:5000/api/orders \
  -H "Content-Type: application/json" \
  -d '{
    "productId": "PROD-001",
    "quantity": 2,
    "price": 999.99
  }'
```

**Résultat attendu :** 201 Created

#### Test avec stock insuffisant :

```bash
curl -X POST http://localhost:5000/api/orders \
  -H "Content-Type: application/json" \
  -d '{
    "productId": "PROD-003",
    "quantity": 5,
    "price": 79.99
  }'
```

**Résultat attendu :** 500 avec message "Insufficient stock"

---

## ÉTAPE 5 — Communication gRPC : Order → Payment 

### 5.1 Création du Payment Service

```bash
dotnet new web -n ShopFlow.Payment -o Payment.API
dotnet sln add Payment.API/ShopFlow.Payment.csproj
cd Payment.API
```

### 5.2 Installation des packages gRPC

```bash
dotnet add package Grpc.AspNetCore
dotnet add package Grpc.Tools
```

### 5.3 Création du fichier .proto

Créez le dossier **Protos** et le fichier **Protos/payment.proto** :

### Les métadonnées

1. `syntax = "proto3"` déclare la version du langage Protocol Buffers utilisée.
   Proto3 est la version actuelle et recommandée : elle simplifie la définition
   des messages par rapport à son prédécesseur proto2.

2. `option csharp_namespace = "ShopFlow.Payment.Grpc"` indique le namespace C#
   dans lequel les classes générées seront placées.
   Sans cette option, le namespace serait déduit automatiquement du nom de fichier,
   ce qui donne moins de contrôle sur l'organisation du code généré.

3. `package payment` définit le nom du package protobuf.
   Il évite les conflits de noms si plusieurs fichiers `.proto` définissent
   des messages avec des noms identiques dans un même projet.

**Le service**

4. Le bloc `service PaymentService` déclare le contrat du service gRPC,
   l'équivalent d'une interface en C#.
   Il expose une seule méthode `ProcessPayment` qui prend un `PaymentRequest`
   et retourne un `PaymentResponse`.

> Chaque méthode déclarée dans un `service` génèrera une méthode abstraite
> côté serveur et une méthode d'appel côté client dans le code C# généré.
{style="note"}

**Les messages**

5. `PaymentRequest` définit la structure des données envoyées au service.
   Il contient trois champs : l'identifiant de la commande, le montant et la devise.

6. `PaymentResponse` définit la structure de la réponse retournée.
   Il contient un booléen de succès, un identifiant de transaction
   et un message d'erreur optionnel.

7. Les nombres `= 1`, `= 2`, `= 3` sont les **numéros de champ** protobuf.
   Ils identifient chaque champ de manière unique dans la sérialisation binaire.
   Ils ne représentent pas un ordre ou une valeur, mais une clé stable dans le temps.

> Ne modifiez jamais un numéro de champ une fois le service en production.
> Changer le numéro d'un champ existant corromprait la communication
> avec tous les clients qui utilisent l'ancienne définition.
{style="warning"}

> Préférez `double` pour les montants monétaires dans un contexte de démonstration,
> mais en production, il est recommandé d'utiliser un type entier représentant
> les centimes pour éviter les erreurs d'arrondi liées aux nombres flottants.
{style="note"}

```protobuf
syntax = "proto3";

option csharp_namespace = "ShopFlow.Payment.Grpc";

package payment;

service PaymentService {
  rpc ProcessPayment (PaymentRequest) returns (PaymentResponse);
}

message PaymentRequest {
  string order_id = 1;
  double amount = 2;
  string currency = 3;
}

message PaymentResponse {
  bool success = 1;
  string transaction_id = 2;
  string error_message = 3;
}
```

### 5.4 Configuration du .csproj

Modifiez **ShopFlow.Payment.csproj** :

1. Le SDK `Microsoft.NET.Sdk.Web` est utilisé, comme pour n'importe quelle Web API ASP.NET Core.
   gRPC s'intègre nativement dans le pipeline ASP.NET Core, il ne nécessite pas de SDK particulier.

2. `Nullable` et `ImplicitUsings` sont activés.
   Ce sont les paramètres recommandés pour tout nouveau projet .NET 9 :
   ils renforcent la sécurité du code et réduisent les `using` répétitifs.

3. Ajoutez la référence au package `Grpc.AspNetCore`.
   C'est le seul package nécessaire côté serveur : il embarque tout le nécessaire
   pour exposer un service gRPC dans ASP.NET Core, y compris le compilateur de fichiers `.proto`.

4. Ajoutez un `ItemGroup` avec un élément `<Protobuf>` pointant vers votre fichier `.proto`.
   C'est cette déclaration qui déclenche la **génération automatique du code C#**
   à partir de votre fichier de définition lors de la compilation.

5. L'attribut `Include` contient le chemin relatif vers votre fichier `.proto`.
   Par convention, les fichiers proto sont placés dans un dossier `Protos/` à la racine du projet.

6. L'attribut `GrpcServices="Server"` indique que ce projet est le **serveur** gRPC.
   Il génère uniquement la classe de base abstraite que vous devrez implémenter.
   Si ce projet était un client, la valeur serait `"Client"`.
   Si les deux rôles coexistaient, la valeur serait `"Both"`.

> Après avoir ajouté ou modifié un fichier `.proto`,
> effectuez un rebuild complet du projet pour forcer la régénération du code C#.
> Le code généré se trouve dans le dossier `obj/` et ne doit jamais être modifié manuellement.
{style="warning"}

> Si vous avez plusieurs fichiers `.proto`, déclarez autant d'éléments `<Protobuf>`
> que nécessaire dans le même `ItemGroup`.
{style="note"}

```xml

<Project Sdk="Microsoft.NET.Sdk.Web">

    <PropertyGroup>
        <TargetFramework>net9.0</TargetFramework>
        <Nullable>enable</Nullable>
        <ImplicitUsings>enable</ImplicitUsings>
    </PropertyGroup>

    <ItemGroup>
        <PackageReference Include="Grpc.AspNetCore" Version="2.60.0"/>
    </ItemGroup>

    <!-- Configuration du fichier proto -->
    <ItemGroup>
        <Protobuf Include="Protos\payment.proto" GrpcServices="Server"/>
    </ItemGroup>

</Project>
```

### 5.5 Implémentation du service gRPC

Créez **Services/PaymentGrpcService.cs** :

1. Ajoutez `using Grpc.Core;` et `using ShopFlow.Payment.Grpc;` en haut du fichier.
   `Grpc.Core` fournit les types de base gRPC comme `ServerCallContext`,
   et `ShopFlow.Payment.Grpc` est le namespace du code C# généré à partir de votre fichier `.proto`.

2. Faites hériter `PaymentGrpcService` de `PaymentService.PaymentServiceBase`.
   Cette classe de base abstraite est **générée automatiquement** par le compilateur protobuf
   à partir de votre fichier `.proto`. Elle expose les méthodes à surcharger
   et gère tout le transport gRPC sous-jacent.

3. Injectez `ILogger<PaymentGrpcService>` dans le constructeur comme pour n'importe quel service ASP.NET Core.
   gRPC s'intègre pleinement dans le système d'injection de dépendances,
   vous pouvez donc y injecter tous vos services habituels.

4. Surchargez `ProcessPayment` avec le mot-clé `override` en respectant la signature imposée par la classe de base :
   un `PaymentRequest` et un `ServerCallContext`.
   Le `ServerCallContext` expose les métadonnées de l'appel gRPC entrant,
   comme les headers, le délai d'expiration ou le token d'annulation.

5. La logique de simulation détermine le succès du paiement avec la condition
   `request.Amount > 0 && request.Amount < 10000`.
   En conditions réelles, cet appel serait remplacé par un appel vers un vrai prestataire de paiement.

6. En cas de succès, un identifiant de transaction est généré avec `Guid.NewGuid().ToString()[..8]`.
   La syntaxe `[..8]` est un **range operator** C# qui extrait les 8 premiers caractères du GUID
   pour produire un identifiant court mais suffisamment unique pour une simulation.

7. La méthode retourne `Task.FromResult(new PaymentResponse { ... })` dans les deux cas.
   Comme aucune opération asynchrone n'est réalisée ici, `Task.FromResult` encapsule
   un résultat synchrone dans une `Task` pour satisfaire la signature imposée par la classe de base.

> Remarquez que les champs non renseignés sont explicitement mis à `string.Empty`
> plutôt que laissés à `null`. En proto3, les chaînes ont toujours une valeur par défaut,
> il est donc préférable d'être explicite pour éviter tout comportement inattendu.
{style="note"}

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

class PaymentGrpcService {
    - _logger : ILogger<PaymentGrpcService>
    --
    + PaymentGrpcService(logger : ILogger)
    --
    + ProcessPayment(request : PaymentRequest, context : ServerCallContext) : Task<PaymentResponse>
}

class "PaymentService.PaymentServiceBase" as PaymentServiceBase <<gRPC generated>> {}

class PaymentRequest <<Protobuf>> {
    + OrderId : string
    + Amount : double
    + Currency : string
}

class PaymentResponse <<Protobuf>> {
    + Success : bool
    + TransactionId : string
    + ErrorMessage : string
}

class "ServerCallContext" as ServerCallContext <<Grpc.Core>> {}

PaymentGrpcService --|> PaymentServiceBase
PaymentGrpcService ..> PaymentRequest : reçoit
PaymentGrpcService ..> PaymentResponse : retourne
PaymentGrpcService ..> ServerCallContext : contexte appel

note top of PaymentGrpcService
  **Service gRPC** de traitement des paiements.
  Hérite de **PaymentServiceBase**, classe abstraite
  générée automatiquement par le compilateur Protobuf
  à partir du fichier **.proto**.
  Enregistré dans Program.cs :
  app.MapGrpcService<PaymentGrpcService>()
  
  ⚠ Le traitement est ici une **simulation** :
  aucune intégration réelle avec un PSP
  (Stripe, Adyen…). À remplacer en production.
end note

note right of PaymentGrpcService::ProcessPayment
  **Override** de la méthode abstraite définie
  dans PaymentServiceBase.

  **Règle de validation simulée**
  success = Amount > 0 && Amount < 10 000
  Deux cas de retour :

  ✅ **Succès** (Amount dans la plage valide)
  → LogInformation
  → TransactionId généré : "TXN-" + 8 premiers
    caractères d'un Guid (ex: TXN-a1b2c3d4)
  → PaymentResponse { Success=true, TransactionId, ErrorMessage="" }

  ❌ **Échec** (Amount <= 0 ou >= 10 000)
  → LogWarning
  → PaymentResponse { Success=false, TransactionId="",
    ErrorMessage="Payment amount invalid or exceeds limit" }

  Retourne via **Task.FromResult** (méthode synchrone
  wrappée en Task, pas de vrai async ici).
end note

note bottom of PaymentRequest
  Message **Protobuf** généré depuis le fichier .proto.
  Contrat fortement typé et binaire :
  plus performant que JSON (REST)
  ou XML (SOAP).
  OrderId permet de corréler le paiement
  à la commande dans les logs.
end note

note bottom of PaymentResponse
  **Success=false** n'est pas une exception gRPC :
  c'est une réponse métier normale.
  Pour les erreurs techniques (timeout, service
  indisponible…), gRPC utilise les **StatusCode**
  (ex: StatusCode.Unavailable, StatusCode.Internal)
  via RpcException.
end note

@enduml
```

```c#
using Grpc.Core;
using ShopFlow.Payment.Grpc;

public class PaymentGrpcService : PaymentService.PaymentServiceBase
{
    private readonly ILogger<PaymentGrpcService> _logger;

    public PaymentGrpcService(ILogger<PaymentGrpcService> logger)
    {
        _logger = logger;
    }

    public override Task<PaymentResponse> ProcessPayment(
        PaymentRequest request,
        ServerCallContext context)
    {
        _logger.LogInformation(
            "Processing payment for Order {OrderId}, Amount {Amount} {Currency}",
            request.OrderId,
            request.Amount,
            request.Currency);

        // Simulation de traitement de paiement
        var success = request.Amount > 0 && request.Amount < 10000;

        if (success)
        {
            var transactionId = $"TXN-{Guid.NewGuid().ToString()[..8]}";
            _logger.LogInformation(
                "Payment successful. Transaction ID: {TransactionId}",
                transactionId);

            return Task.FromResult(new PaymentResponse
            {
                Success = true,
                TransactionId = transactionId,
                ErrorMessage = string.Empty
            });
        }
        else
        {
            _logger.LogWarning("Payment failed for Order {OrderId}", request.OrderId);

            return Task.FromResult(new PaymentResponse
            {
                Success = false,
                TransactionId = string.Empty,
                ErrorMessage = "Payment amount invalid or exceeds limit"
            });
        }
    }
}
```

### 5.6 Configuration dans Program.cs

Créez/modifiez **Program.cs** :

1. Enregistrez gRPC dans le conteneur DI avec `builder.Services.AddGrpc()`.
   Cette ligne active le support gRPC dans le pipeline ASP.NET Core.
   Contrairement à une Web API classique, vous n'avez pas besoin de `AddControllers()` :
   les services gRPC ont leur propre système de routing.

2. Mappez votre service avec `app.MapGrpcService<PaymentGrpcService>()`.
   C'est l'équivalent de `app.MapControllers()` pour gRPC :
   cette ligne enregistre votre service comme point d'entrée
   et connecte les appels entrants à la bonne implémentation.

3. Ajoutez `app.MapGet("/", () => "...")` pour exposer une route HTTP GET à la racine.
   Un service gRPC ne répond pas aux requêtes HTTP classiques,
   cette route sert uniquement à confirmer que le service tourne
   lorsqu'on y accède depuis un navigateur.

4. Démarrez l'application sur `http://localhost:50051` avec `app.Run(...)`.
   Le port `50051` est la convention standard pour gRPC,
   comme le port `443` l'est pour HTTPS.

> gRPC requiert HTTP/2. Si vous rencontrez des erreurs de protocole,
> vérifiez que votre configuration Kestrel autorise explicitement HTTP/2
> dans votre `appsettings.json`.
{style="warning"}

> Notez l'absence de `AddControllers()`, `AddSwaggerGen()` ou `UseAuthorization()`.
> Ce `Program.cs` est volontairement minimal : un service gRPC n'expose pas
> d'API REST et n'a pas besoin de ces middlewares.
{style="note"}

```c#
var builder = WebApplication.CreateBuilder(args);

// gRPC
builder.Services.AddGrpc();

var app = builder.Build();

// Mapping du service gRPC
app.MapGrpcService<PaymentGrpcService>();

app.MapGet("/", () => "Payment Service - gRPC running on port 50051");

app.Run("http://localhost:50051");
```

### 5.7 Configuration du client gRPC dans Order Service

#### Installation :

```bash
cd ../Order.API
dotnet add package Grpc.Net.Client
dotnet add package Google.Protobuf
dotnet add package Grpc.Tools
```

#### Copie du fichier proto :

Copiez **payment.proto** dans **Order.API/Protos/** et modifiez **Order.API.csproj** :

```xml

<ItemGroup>
    <!-- Client gRPC -->
    <Protobuf Include="Protos\payment.proto" GrpcServices="Client"/>
</ItemGroup>
```

### 5.8 Création du ProcessPaymentCommand

Créez **Application/Commands/ProcessPaymentCommand.cs** :

1. Créez un nouveau fichier `ProcessPaymentCommand.cs` dans le dossier `Application/Commands/`.

2. Ajoutez `using MediatR;` en haut du fichier.

3. Faites implémenter à `ProcessPaymentCommand` l'interface `IRequest<ProcessPaymentResponse>`.
   Comme pour `CreateOrderCommand`, la Command devient un message MediatR
   en précisant via le paramètre générique le type de retour attendu.

4. Déclarez les trois propriétés `OrderId`, `Amount` et `Currency`.
   Notez que `Currency` est initialisée à `"USD"` directement dans la déclaration.
   Cette valeur par défaut évite à l'appelant de toujours fournir la devise
   lorsque celle-ci est en dollars, sans pour autant la rendre obligatoire.

> Remarquez l'utilisation de `decimal` pour `Amount` plutôt que `double`.
> Contrairement au fichier `.proto` qui utilisait `double` par contrainte du format,
> C# dispose du type `decimal` qui est recommandé pour tout montant monétaire
> car il évite les erreurs d'arrondi des nombres flottants.
{style="note"}

5. Créez la classe `ProcessPaymentResponse` avec les trois propriétés retournées par le Handler :
   le statut de succès, l'identifiant de transaction et un éventuel message d'erreur.
   Cette structure reflète fidèlement le `PaymentResponse` du service gRPC,
   mais reste découplée de celui-ci — le Handler se chargera de faire le mapping.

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

class ProcessPaymentCommand {
    + OrderId : string
    + Amount : decimal
    + Currency : string = "USD"
}

class ProcessPaymentResponse {
    + Success : bool
    + TransactionId : string
    + ErrorMessage : string
}

interface "IRequest<ProcessPaymentResponse>" as IRequest <<MediatR>> {}

ProcessPaymentCommand ..|> IRequest
ProcessPaymentCommand ..> ProcessPaymentResponse : produit

note top of ProcessPaymentCommand
  **Commande MediatR** déclenchant le cas d'usage
  "Traiter un paiement".
  Implémente **IRequest<ProcessPaymentResponse>**
  pour typer fortement la réponse attendue.
  Publiée via :
  await _mediator.Send(new ProcessPaymentCommand { ... })
end note

note right of ProcessPaymentCommand
  **OrderId** : corrèle le paiement à une commande existante.
  **Amount** : en decimal (précision financière)
  plutôt qu'en double (risque d'arrondi).
  **Currency** : valeur par défaut **"USD"**,
  peut être surchargée à l'initialisation.
end note

note bottom of ProcessPaymentResponse
  Réponse en deux cas exclusifs :
  
  ✅ **Succès**
  Success=true, TransactionId="TXN-...", ErrorMessage=""
  
  ❌ **Échec métier**
  Success=false, TransactionId="", ErrorMessage="..."
  
  Le pattern Success/ErrorMessage évite de lever
  une exception pour un échec métier attendu
  (montant invalide, fonds insuffisants…).
end note

@enduml
```

```c#
using MediatR;

public class ProcessPaymentCommand : IRequest<ProcessPaymentResponse>
{
    public string OrderId { get; set; }
    public decimal Amount { get; set; }
    public string Currency { get; set; } = "USD";
}

public class ProcessPaymentResponse
{
    public bool Success { get; set; }
    public string TransactionId { get; set; }
    public string ErrorMessage { get; set; }
}
```

### 5.9 Création du ProcessPaymentHandler

Créez **Application/Handlers/ProcessPaymentHandler.cs**

1. Ajoutez `using ShopFlow.Payment.Grpc;` en plus de `using MediatR;`.
   Ce namespace expose le client gRPC généré automatiquement à partir de votre fichier `.proto`,
   notamment `PaymentService.PaymentServiceClient`.

2. Faites implémenter à `ProcessPaymentHandler` l'interface
   `IRequestHandler<ProcessPaymentCommand, ProcessPaymentResponse>`.
   Le contrat est identique aux handlers précédents : on déclare le message traité
   et le type de retour attendu.

3. Injectez `PaymentService.PaymentServiceClient` dans le constructeur.
   Ce type est **entièrement généré** par le compilateur protobuf à partir de votre fichier `.proto`.
   Il sera enregistré dans le conteneur DI lors de la configuration du canal gRPC dans le `Program.cs`.

4. Dans la méthode `Handle`, construisez un `PaymentRequest` en mappant
   les propriétés de la Command vers le type généré par protobuf.
   Ce mapping est nécessaire, car le Handler ne doit pas exposer les types gRPC
   en dehors de ses propres frontières.

5. Notez le cast explicite `(double)request.Amount` lors du mapping.
   `decimal` ne peut pas être assigné directement à un `double` en C# :
   la conversion doit être explicite, et cette perte de précision
   est acceptable ici, car elle est contrainte par le format protobuf.

6. Appelez `_paymentClient.ProcessPaymentAsync(grpcRequest, cancellationToken: cancellationToken)`.
   Le suffixe `Async` est ajouté automatiquement par le code généré pour toutes les méthodes gRPC.
   Passez le `CancellationToken` reçu par `Handle` pour permettre l'annulation de l'appel distant.

7. Mappez le `grpcResponse` vers un `ProcessPaymentResponse` avant de le retourner.
   Même si les structures se ressemblent, le Handler ne doit jamais retourner
   un type généré par protobuf directement à ses appelants.

8. Encadrez l'ensemble dans un `try/catch` qui logue l'erreur via `LogError` avant de la relancer avec `throw`.
   Contrairement aux handlers précédents qui encapsulaient l'exception dans une `InvalidOperationException`,
   on choisit ici de relancer l'exception telle quelle pour laisser
   le middleware de gestion d'erreurs la traiter de façon uniforme.

> Le `CancellationToken` est particulièrement important pour les appels gRPC distants :
> si l'appelant annule sa requête, le token permet de propager l'annulation
> jusqu'au service distant et d'éviter un traitement inutile.
{style="note"}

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

class ProcessPaymentHandler {
    - _paymentClient : PaymentService.PaymentServiceClient
    - _logger : ILogger<ProcessPaymentHandler>
    --
    + ProcessPaymentHandler(paymentClient, logger)
    --
    + Handle(request : ProcessPaymentCommand, cancellationToken) : Task<ProcessPaymentResponse>
}

interface "IRequestHandler<ProcessPaymentCommand, ProcessPaymentResponse>" as IRequestHandler <<MediatR>> {}

class "PaymentService.PaymentServiceClient" as PaymentServiceClient <<gRPC generated>> {
    + ProcessPaymentAsync(request : PaymentRequest, ...) : AsyncUnaryCall<PaymentResponse>
}

class PaymentRequest <<Protobuf>> {
    + OrderId : string
    + Amount : double
    + Currency : string
}

class PaymentResponse <<Protobuf>> {
    + Success : bool
    + TransactionId : string
    + ErrorMessage : string
}

class ProcessPaymentCommand {
    + OrderId : string
    + Amount : decimal
    + Currency : string
}

class ProcessPaymentResponse {
    + Success : bool
    + TransactionId : string
    + ErrorMessage : string
}

ProcessPaymentHandler ..|> IRequestHandler
ProcessPaymentHandler --> PaymentServiceClient : appel gRPC
ProcessPaymentHandler ..> ProcessPaymentCommand : consomme
ProcessPaymentHandler ..> ProcessPaymentResponse : retourne
ProcessPaymentHandler ..> PaymentRequest : crée
ProcessPaymentHandler ..> PaymentResponse : lit

note top of ProcessPaymentHandler
  **Handler MediatR** du cas d'usage "Traiter un paiement".
  Joue le rôle d'**anti-corruption layer** entre
  le modèle applicatif local (ProcessPaymentCommand)
  et le contrat gRPC distant (PaymentRequest Protobuf).
  Le reste de l'application ne connaît pas gRPC :
  il ne voit que ProcessPaymentCommand/Response.
end note

note right of ProcessPaymentHandler::Handle
  **Étape 1 — Log d'entrée**
  Trace OrderId pour corréler les logs
  entre les services.

  **Étape 2 — Mapping Command → PaymentRequest**
  Conversion nécessaire :
  ⚠ Amount : **decimal → double**
  Protobuf ne supporte pas decimal nativement.
  Risque de perte de précision sur les montants
  avec des virgules flottantes.
  À surveiller en production.

  **Étape 3 — Appel gRPC**
  ProcessPaymentAsync est non-bloquant (async).
  Le cancellationToken est propagé pour permettre
  l'annulation de l'appel réseau si nécessaire.

  **Étape 4 — Mapping PaymentResponse → ProcessPaymentResponse**
  Projection 1-to-1 des champs Success,
  TransactionId et ErrorMessage.

  **Étape 5 — Gestion des erreurs**
  Toute exception est loggée (LogError) puis
  re-levée via **throw** (sans wrapping).
  L'appelant (middleware, controller…) reste
  responsable de la transformation en réponse HTTP.
end note

note left of PaymentServiceClient
  Client **généré automatiquement** par le
  compilateur Protobuf depuis le fichier .proto.
  Enregistré dans la DI via :
  services.AddGrpcClient<PaymentService.PaymentServiceClient>(o =>
    o.Address = new Uri("https://payment-service"))
  
  En production, renforcer avec :
  - **Retry** (Polly + gRPC)
  - **Deadline** (timeout gRPC natif)
  - **TLS** (certificats mutuels)
end note

note bottom of PaymentRequest
  ⚠ **decimal → double** : seul point de friction
  entre le modèle C# et Protobuf.
  Pour des montants financiers critiques,
  envisager de passer le montant en **string**
  ou en **centimes (int)** dans le .proto
  pour éviter tout arrondi flottant.
end note

@enduml
```

```c#
using MediatR;
using ShopFlow.Payment.Grpc;

public class ProcessPaymentHandler : IRequestHandler<ProcessPaymentCommand, ProcessPaymentResponse>
{
    private readonly PaymentService.PaymentServiceClient _paymentClient;
    private readonly ILogger<ProcessPaymentHandler> _logger;

    public ProcessPaymentHandler(
        PaymentService.PaymentServiceClient paymentClient,
        ILogger<ProcessPaymentHandler> logger)
    {
        _paymentClient = paymentClient;
        _logger = logger;
    }

    public async Task<ProcessPaymentResponse> Handle(
        ProcessPaymentCommand request,
        CancellationToken cancellationToken)
    {
        _logger.LogInformation(
            "Processing payment for Order {OrderId} via gRPC",
            request.OrderId);

        try
        {
            var grpcRequest = new PaymentRequest
            {
                OrderId = request.OrderId,
                Amount = (double)request.Amount,
                Currency = request.Currency
            };

            var grpcResponse = await _paymentClient.ProcessPaymentAsync(
                grpcRequest,
                cancellationToken: cancellationToken);

            _logger.LogInformation(
                "Payment response received: Success={Success}, TransactionId={TransactionId}",
                grpcResponse.Success,
                grpcResponse.TransactionId);

            return new ProcessPaymentResponse
            {
                Success = grpcResponse.Success,
                TransactionId = grpcResponse.TransactionId,
                ErrorMessage = grpcResponse.ErrorMessage
            };
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error processing payment for Order {OrderId}", request.OrderId);
            throw;
        }
    }
}
```

### 5.10 Configuration du client gRPC dans Program.cs

Mettez à jour **Order.API/Program.cs**

1. Ajoutez `using Grpc.Net.Client;` et `using ShopFlow.Payment.Grpc;` en haut du fichier.
   `Grpc.Net.Client` fournit `GrpcChannel`, qui représente la connexion vers le service gRPC distant,
   et `ShopFlow.Payment.Grpc` expose le client généré à partir de votre fichier `.proto`.

2. Enregistrez le client gRPC avec `builder.Services.AddSingleton(sp => { ... })`.
   On utilise `AddSingleton` car un channel gRPC est conçu pour être réutilisé
   pendant toute la durée de vie de l'application : créer un channel par requête
   serait coûteux et contre-productif.

3. À l'intérieur de la lambda, créez un canal avec `GrpcChannel.ForAddress("http://localhost:50051")`.
   Le canal représente la connexion persistante vers le service gRPC distant.
   L'adresse doit correspondre exactement au port sur lequel tourne votre `payment-service`.

4. Retournez `new PaymentService.PaymentServiceClient(channel)` depuis la lambda.
   C'est cette instance qui sera injectée dans vos Handlers via le constructeur,
   comme vous l'avez vu dans `ProcessPaymentHandler`.

> En production, externalisez l'adresse `http://localhost:50051` dans votre `appsettings.json`.
> Une adresse codée en dur dans le `Program.cs` est acceptable en développement,
> mais incompatible avec un déploiement multi-environnements.
{style="warning"}

> Contrairement à Refit qui proposait `AddRefitClient<T>()`,
> gRPC nécessite une configuration manuelle du canal et du client.
> Des packages comme `Grpc.Net.ClientFactory` existent pour simplifier
> cette intégration si votre projet devient plus complexe.
{style="note"}

```c#
using Grpc.Net.Client;
using ShopFlow.Payment.Grpc;

var builder = WebApplication.CreateBuilder(args);

// ... autres services ...

// Configuration du client gRPC
builder.Services.AddSingleton(sp =>
{
    var channel = GrpcChannel.ForAddress("http://localhost:50051");
    return new PaymentService.PaymentServiceClient(channel);
});

var app = builder.Build();
// ... reste de la configuration ...
```

### 5.11 Ajout de l'endpoint de paiement

Ajoutez dans **Controllers/OrdersController.cs**

1. Ajoutez un nouvel endpoint `POST /api/orders/{id}/pay` en décorant la méthode avec `[HttpPost("{id}/pay")]`.
   L'identifiant de la commande est récupéré depuis l'URL, et les informations de paiement
   depuis le corps de la requête via `[FromBody]`.

2. Créez la classe `PaymentDto` avec les deux propriétés `Amount` et `Currency`.
   Ce DTO représente uniquement ce que l'appelant doit fournir pour initier un paiement.
   `Currency` est nullable : l'appelant peut ne pas la renseigner,
   la valeur par défaut étant gérée à l'étape suivante.

3. Construisez un `ProcessPaymentCommand` en mappant l'`id` de l'URL et les propriétés du `PaymentDto`.
   Notez l'opérateur `??` sur `payment.Currency` : si la devise n'est pas fournie,
   on retombe sur `"USD"` comme valeur par défaut, de façon cohérente avec la Command.

4. Envoyez la Command via `_mediator.Send(command)` comme pour tous les autres endpoints.
   Le Controller n'a aucune connaissance de gRPC : il délègue entièrement
   au Handler qui se charge de l'appel distant.

5. Traitez explicitement le cas `response.Success == false` avec un `return BadRequest(...)`.
   Un échec de paiement est un cas métier prévisible, pas une erreur technique :
   il mérite donc un `400 Bad Request` avec le message d'erreur retourné par le service,
   plutôt qu'un `500`.

6. Encadrez l'ensemble dans un `try/catch` qui retourne un `500`
   pour les erreurs techniques inattendues, comme une indisponibilité du service gRPC.

> Remarquez la séparation claire entre les deux cas d'erreur :
> - Paiement refusé → `BadRequest` : c'est un cas métier géré
> - Exception non gérée → `StatusCode(500)` : c'est une défaillance technique
    {style="note"}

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
    - _mediator : IMediator
    - _logger : ILogger
    --
    + ProcessPayment(id : string, payment : PaymentDto) : Task<IActionResult>
}

class PaymentDto {
    + Amount : decimal
    + Currency : string
}

class ProcessPaymentCommand {
    + OrderId : string
    + Amount : decimal
    + Currency : string
}

class ProcessPaymentResponse {
    + Success : bool
    + TransactionId : string
    + ErrorMessage : string
}

interface "IMediator" as IMediator <<MediatR>> {
    + Send(request) : Task<TResponse>
}

OrdersController --> IMediator : délègue via Send()
OrdersController ..> PaymentDto : reçoit (FromBody)
OrdersController ..> ProcessPaymentCommand : crée
OrdersController ..> ProcessPaymentResponse : lit
IMediator ..> ProcessPaymentCommand : route vers handler

note top of OrdersController
  **Endpoint REST** ajouté au contrôleur Orders.
  **POST /api/orders/{id}/pay**
  Suit le même pattern que les autres actions :
  construction de la Command, délégation à MediatR,
  transformation du résultat en code HTTP.
  Aucune logique métier ici.
end note

note right of OrdersController::ProcessPayment
  **Étape 1 — Construction de la Command**
  Mappe PaymentDto → ProcessPaymentCommand.
  Currency : opérateur **??** pour fallback "USD"
  si le client n'envoie pas de devise.

  **Étape 2 — Délégation à MediatR**
  _mediator.Send() route la command vers
  ProcessPaymentHandler de façon transparente.

  **Étape 3 — Résultat**
  Deux cas de réponse HTTP :
  - **Success=false** → **400 Bad Request**
    avec le message d'erreur métier.
    ⚠ Pas une exception : c'est un échec
    métier attendu (montant invalide…).
  - **Success=true** → **200 OK**
    avec ProcessPaymentResponse sérialisé.

  **Étape 4 — Erreur technique**
  Toute Exception non gérée → **500**
  avec LogError + message d'erreur brut.
  ⚠ Exposer ex.Message en production
  peut révéler des détails internes sensibles.
end note

note bottom of PaymentDto
  DTO d'entrée minimaliste :
  **Amount** en decimal (précision financière).
  **Currency** nullable : si absent du JSON,
  le ?? dans le Controller applique "USD"
  par défaut.
  Découplé de ProcessPaymentCommand :
  le Controller assure la translation.
end note

@enduml
```

```c#
[HttpPost("{id}/pay")]
public async Task<IActionResult> ProcessPayment(string id, [FromBody] PaymentDto payment)
{
    try
    {
        var command = new ProcessPaymentCommand
        {
            OrderId = id,
            Amount = payment.Amount,
            Currency = payment.Currency ?? "USD"
        };

        var response = await _mediator.Send(command);

        if (!response.Success)
            return BadRequest(new { error = response.ErrorMessage });

        return Ok(response);
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "Error processing payment for order {OrderId}", id);
        return StatusCode(500, new { error = ex.Message });
    }
}

public class PaymentDto
{
    public decimal Amount { get; set; }
    public string Currency { get; set; }
}
```

---

## ÉTAPE 6 — Test End-to-End

### 6.1 Démarrage de tous les services

Ouvrez **4 terminaux** :

```bash
# Terminal 1 - Payment Service
cd Payment.API
dotnet run
# Doit démarrer sur http://localhost:50051

# Terminal 2 - Product Service
cd Product.API
dotnet run
# Doit démarrer sur http://localhost:5002

# Terminal 3 - Order Service
cd Order.API
dotnet run
# Doit démarrer sur http://localhost:5001

# Terminal 4 - Gateway
cd Gateway
dotnet run
# Doit démarrer sur http://localhost:5000
```

### 6.2 Scénario de test complet

#### 1. Créer une commande (avec vérification du stock via Refit)

```bash
curl -X POST http://localhost:5000/api/orders \
  -H "Content-Type: application/json" \
  -d '{
    "productId": "PROD-001",
    "quantity": 2,
    "price": 999.99
  }'
```

**Réponse attendue :**

```json
{
  "orderId": "abc123...",
  "status": "Pending"
}
```

**Dans les logs, vous devriez voir :**

- Gateway : `Gateway received: POST /api/orders`
- Order Service : `Creating order for Product PROD-001, Quantity 2`
- Order Service : `Stock check passed for Product PROD-001`
- Product Service : Requête `POST /api/products/PROD-001/check-stock`

#### 2. Traiter le paiement (via gRPC)

```bash
curl -X POST http://localhost:5000/api/orders/abc123.../pay \
  -H "Content-Type: application/json" \
  -d '{
    "amount": 1999.98,
    "currency": "USD"
  }'
```

**Réponse attendue :**

```json
{
  "success": true,
  "transactionId": "TXN-a1b2c3d4",
  "errorMessage": ""
}
```

**Dans les logs, vous devriez voir :**

- Gateway : `Gateway received: POST /api/orders/abc123.../pay`
- Order Service : `Processing payment for Order abc123... via gRPC`
- Payment Service : `Processing payment for Order abc123..., Amount 1999.98 USD`
- Payment Service : `Payment successful. Transaction ID: TXN-a1b2c3d4`

#### 3. Récupérer la commande

```bash
curl http://localhost:5000/api/orders/abc123...
```

**Réponse attendue :**

```json
{
  "id": "abc123...",
  "productId": "PROD-001",
  "quantity": 2,
  "price": 999.99,
  "status": "Pending",
  "createdAt": "2026-02-02T15:30:00Z"
}
```

### 6.3 Test des cas d'erreur

#### Test avec stock insuffisant :

```bash
curl -X POST http://localhost:5000/api/orders \
  -H "Content-Type: application/json" \
  -d '{
    "productId": "PROD-003",
    "quantity": 10,
    "price": 79.99
  }'
```

**Réponse attendue : 500 Internal Server Error**

```json
{
  "type": "ServerError",
  "title": "An error occurred while processing your request",
  "status": 500,
  "detail": "Insufficient stock for product PROD-003. Requested: 10, Available: 0"
}
```

#### Test avec montant de paiement invalide :

```bash
curl -X POST http://localhost:5000/api/orders/abc123.../pay \
  -H "Content-Type: application/json" \
  -d '{
    "amount": 15000,
    "currency": "USD"
  }'
```

**Réponse attendue : 400 Bad Request**

```json
{
  "error": "Payment amount invalid or exceeds limit"
}
```

---

## Résumé de l'architecture finale

```
┌─────────────────────────────────────────────────────────────┐
│                         CLIENT                              │
└────────────────────────────┬────────────────────────────────┘
                             │
                             ▼
┌────────────────────────────────────────────────────────────┐
│              YARP GATEWAY (Port 5000)                      │
│   • Routing                                                │
│   • Logging                                                │
└────────┬──────────────────────────┬────────────────────────┘
         │                          │
         ▼                          ▼
┌──────────────────┐        ┌──────────────────┐
│  ORDER SERVICE   │        │ PRODUCT SERVICE  │
│   (Port 5001)    │        │   (Port 5002)    │
│                  │        │                  │
│ • MediatR        │─Refit─▶│ • REST API       │
│ • CQRS           │        │ • Stock Check    │
│ • Validation     │        └──────────────────┘
└────────┬─────────┘
         │
         │ gRPC
         ▼
┌──────────────────┐
│ PAYMENT SERVICE  │
│  (Port 50051)    │
│                  │
│ • gRPC Server    │
│ • Payment        │
└──────────────────┘
```

---

## Checklist de validation finale

- [ ] MediatR intégré dans Order Service
- [ ] Validation FluentValidation fonctionnelle (rejette les commandes invalides)
- [ ] Gateway YARP route correctement vers Order et Product
- [ ] Refit appelle Product Service pour vérifier le stock
- [ ] La création de commande échoue si stock insuffisant
- [ ] gRPC client/serveur configurés
- [ ] Payment Service répond aux appels gRPC
- [ ] Flux complet testé : Create → Check Stock → Pay → Get

---

## Validation de votre compréhension

---

### Quiz (20 questions)

#### Section A — MediatR et Pipeline

##### **Question 1**

Quelle est la différence fondamentale entre le handler du Lab 1 et celui du Lab 2 ?

- a) Le handler du Lab 2 est plus rapide car il utilise le multithreading
- b) Le handler du Lab 1 était appelé directement par le contrôleur ; celui du Lab 2 implémente `IRequestHandler` et est
  découvert automatiquement par MediatR
- c) Le handler du Lab 2 n'a plus accès au repository
- d) Le handler du Lab 1 supportait le `CancellationToken`, celui du Lab 2 non

##### Réponse 1 {collapsible="true"}

> **Réponse : b**
>
> Dans le Lab 1, le contrôleur instanciait ou injectait directement le handler concret. Avec MediatR, le contrôleur
> envoie uniquement un message (`IRequest`) via `_mediator.Send()` et ne connaît pas l'existence du handler. MediatR se
> charge de trouver et d'invoquer le `IRequestHandler` correspondant via la DI.

---

##### **Question 2**

Pourquoi le contrôleur du Lab 2 n'injecte-t-il plus `CreateOrderHandler` et `GetOrderByIdHandler` directement ?

- a) Parce que les handlers sont maintenant statiques
- b) Parce qu'ASP.NET Core interdit d'injecter plus d'un service dans un contrôleur
- c) Pour réduire le nombre de dépendances et découpler le contrôleur de l'implémentation — il ne dépend plus que de
  `IMediator`
- d) Pour des raisons de performance : MediatR met les handlers en cache

##### Réponse 2 {collapsible="true"}

> **Réponse : c**
>
> Avec un seul `IMediator`, le contrôleur peut envoyer n'importe quelle Command ou Query sans avoir à déclarer une
> dépendance par handler. Si on ajoute dix nouvelles features, le contrôleur ne change pas — on ajoute seulement des
> handlers. C'est l'application directe du principe ouvert/fermé (OCP).

---

##### **Question 3**

Que se passe-t-il si on enregistre MediatR avec `RegisterServicesFromAssembly` mais qu'on oublie d'enregistrer un
handler ?

- a) MediatR lève une `InvalidOperationException` au runtime lors de l'envoi du message, car aucun handler n'est trouvé
- b) MediatR lève une exception à la compilation
- c) MediatR retourne `null` lors de l'appel à `Send()`
- d) Le contrôleur retourne automatiquement une erreur 404

##### Réponse 3 {collapsible="true"}

> **Réponse : a**
>
> MediatR scanne les assemblies au démarrage pour enregistrer les handlers. Si un `IRequestHandler<TRequest, TResponse>`
> est absent, l'appel à `_mediator.Send()` lèvera une exception au runtime indiquant qu'aucun handler n'est enregistré
> pour ce type de requête.

---

##### **Question 4**

À quoi sert l'interface `IPipelineBehavior<TRequest, TResponse>` dans le contexte de MediatR ?

- a) À définir le contrat des contrôleurs ASP.NET Core
- b) À remplacer le pattern Repository dans la couche Infrastructure
- c) À générer automatiquement la documentation Swagger
- d) À intercepter toutes les requêtes MediatR avant ou après l'exécution du handler, comme un middleware applicatif

##### Réponse 4 {collapsible="true"}

> **Réponse : d**
>
> Un `IPipelineBehavior` s'insère dans la chaîne d'exécution de MediatR : il reçoit la requête, peut effectuer une
> action (validation, logging, gestion de transactions), puis appelle `next()` pour passer au behavior suivant ou au
> handler final. Plusieurs behaviors peuvent être chaînés.

---

##### **Question 5**

Dans le `ValidationBehavior`, pourquoi utilise-t-on `Task.WhenAll` pour exécuter les validateurs ?

- a) Pour garantir que les validateurs s'exécutent dans un ordre déterministe
- b) Parce que `Task.WhenAll` est obligatoire avec FluentValidation
- c) Pour exécuter tous les validateurs en parallèle et collecter l'ensemble des erreurs plutôt qu'arrêter au premier
  échec
- d) Pour améliorer la lisibilité du code uniquement

##### Réponse 5 {collapsible="true"}

> **Réponse : c**
>
> `Task.WhenAll` lance tous les `ValidateAsync` simultanément. Sans cela, une exécution séquentielle s'arrêterait à la
> première `ValidationException`, privant le client des autres erreurs. Avec `Task.WhenAll`, toutes les erreurs de
> toutes
> les règles sont collectées via `SelectMany` et renvoyées en une seule réponse 400.

---

#### Section B — FluentValidation

##### **Question 6**

Quelle est la différence entre valider dans le handler et valider dans un `AbstractValidator` avec un
`ValidationBehavior` ?

- a) Aucune différence fonctionnelle, c'est uniquement une question de style
- b) La validation dans le handler couple la logique de validation au cas d'usage ; le validator est réutilisable,
  testable indépendamment et s'exécute avant le handler via le pipeline
- c) La validation dans un validator est moins performante car elle passe par la réflexion
- d) Le validator ne peut valider que les types primitifs, contrairement au handler

##### Réponse 6 {collapsible="true"}

> **Réponse : b**
>
> En séparant la validation dans un `AbstractValidator<T>`, on applique le principe de responsabilité unique : le
> handler orchestre, le validator valide. Le behavior garantit que le handler n'est jamais appelé avec des données
> invalides, sans que chaque handler ait à le vérifier lui-même.

---

##### **Question 7**

Que se passe-t-il si on envoie une `CreateOrderCommand` avec `Quantity: -5` et `ProductId: ""` ?

- a) Le `ValidationBehavior` intercepte la requête, exécute les validateurs, collecte les deux erreurs et lève une
  `ValidationException` avant d'atteindre le handler
- b) Le handler crée quand même la commande, les données invalides sont ignorées
- c) Le contrôleur rejette la requête au niveau du model binding ASP.NET Core
- d) Entity Framework refuse d'insérer la ligne en base de données

##### Réponse 7 {collapsible="true"}

> **Réponse : a**
>
> Le `ValidationBehavior` est le premier maillon du pipeline MediatR. Il exécute `CreateOrderCommandValidator`, collecte
> toutes les `ValidationFailure` en une seule passe via `Task.WhenAll` et `SelectMany`, puis lève une
`ValidationException`
> si des erreurs existent — le handler n'est jamais invoqué.

---

##### **Question 8**

Pourquoi l'`ErrorHandlingMiddleware` distingue-t-il `ValidationException` des autres exceptions ?

- a) Pour des raisons de performance : les `ValidationException` sont traitées plus rapidement
- b) Parce qu'ASP.NET Core ne peut pas sérialiser les `ValidationException` sans middleware
- c) Pour contourner une limitation de FluentValidation qui ne supporte pas les middlewares
- d) Parce que `ValidationException` représente une erreur prévisible côté client (400), tandis qu'une `Exception`
  générique signale une erreur serveur inattendue (500)

##### Réponse 8 {collapsible="true"}

> **Réponse : d**
>
> Une `ValidationException` indique que le client a envoyé des données incorrectes — c'est une erreur attendue, loggée
> en `Warning`. Une exception non attendue (base de données indisponible, bug) est une erreur serveur, loggée en
`Error`.
> Distinguer les deux permet un monitoring et des réponses HTTP cohérentes.

---

#### Section C — API Gateway avec YARP

##### **Question 9**

Quel est le rôle principal d'une API Gateway comme YARP dans cette architecture ?

- a) Remplacer tous les services backend par un seul service centralisé
- b) Fournir un point d'entrée unique vers les services, en gérant le routage, le logging transversal et potentiellement
  l'authentification
- c) Servir de base de données partagée entre les services
- d) Compiler les fichiers `.proto` pour les clients gRPC

##### Réponse 9 {collapsible="true"}

> **Réponse : b**
>
> L'API Gateway est la porte d'entrée de l'architecture. Le client ne connaît qu'une seule URL (port 5000). YARP
> inspecte le chemin de la requête et la route vers le bon service backend (Order sur 5001, Product sur 5002) en
> fonction
> de la configuration des routes et clusters définie dans `appsettings.json`.

---

##### **Question 10**

Dans la configuration YARP, que représentent les concepts de `Route` et de `Cluster` ?

- a) `Route` définit les règles de validation des requêtes ; `Cluster` définit les middlewares à appliquer
- b) `Route` correspond à un contrôleur ASP.NET Core ; `Cluster` correspond à une base de données
- c) `Route` associe un pattern d'URL à un cluster cible ; `Cluster` définit les adresses des instances du service de
  destination
- d) `Route` et `Cluster` sont deux noms pour la même chose dans YARP

##### Réponse 10 {collapsible="true"}

> **Réponse : c**
>
> Une `Route` capture les requêtes correspondant à un `Path` (ex: `/api/orders/{**catch-all}`) et les redirige vers un
`ClusterId`. Le `Cluster` contient une ou plusieurs `Destinations` — les adresses réelles des instances du service.
> Cette séparation permet d'ajouter facilement du load balancing en ajoutant des destinations dans un cluster.

---

##### **Question 11**

Pourquoi ajoute-t-on un middleware de logging dans le Gateway plutôt que de se fier aux logs de chaque service ?

- a) Pour avoir une vue centralisée du trafic entrant — le Gateway est le seul à voir l'ensemble des requêtes avant
  distribution, ce qui facilite la corrélation et le débogage
- b) Parce que les services backend ne peuvent pas logger eux-mêmes
- c) Parce que YARP supprime les headers de logging avant de transmettre la requête
- d) Pour des raisons réglementaires uniquement

##### Réponse 11 {collapsible="true"}

> **Réponse : a**
>
> Chaque service ne voit que les requêtes qui le concernent. Le Gateway est le point d'observation idéal pour tracer l'
> intégralité du trafic, mesurer les temps de réponse de bout en bout, détecter des anomalies globales et corréler les
> requêtes entre services via un identifiant de corrélation.

---

#### Section D — Communication Refit (HTTP typé)

##### **Question 12**

Quelle est la valeur ajoutée de Refit par rapport à un `HttpClient` classique ?

- a) Refit est plus rapide qu'`HttpClient` car il évite la sérialisation JSON
- b) Refit permet d'appeler des services gRPC depuis une interface REST
- c) Refit remplace Entity Framework Core pour l'accès aux données
- d) Refit génère automatiquement l'implémentation HTTP à partir d'une interface C# annotée, éliminant le code répétitif
  de sérialisation, construction d'URL et gestion des codes de retour

##### Réponse 12 {collapsible="true"}

> **Réponse : d**
>
> Avec Refit, on déclare `[Get("/api/products/{id}")] Task<ProductDto> GetProductAsync(string id)` et Refit génère
> l'implémentation HTTP complète. Sans Refit, il faudrait manuellement construire l'URL, appeler `GetAsync`, lire le
> contenu, désérialiser le JSON et gérer les erreurs — du code répétitif et source d'erreurs.

---

##### **Question 13**

Dans quelle couche de l'architecture l'interface `IProductServiceClient` (Refit) doit-elle être définie ?

- a) Dans le Domain, car c'est un contrat métier
- b) Dans l'Infrastructure, car c'est un détail technique de communication HTTP
- c) Dans la Presentation, car elle est utilisée par le contrôleur
- d) Dans l'Application, car les handlers l'utilisent directement

##### Réponse 13 {collapsible="true"}

> **Réponse : b**
>
> `IProductServiceClient` est un client HTTP — un détail technique d'infrastructure. Conformément à la Clean
> Architecture, l'implémentation (Refit) vit dans Infrastructure. Si on définit une interface dans Application, les
> handlers peuvent en dépendre sans connaître l'implémentation concrète, préservant l'inversion de dépendance.

---

##### **Question 14**

Que se passe-t-il si le Product Service est indisponible lors d'un appel Refit depuis le handler ?

- a) Refit retourne `null` silencieusement
- b) ASP.NET Core relance automatiquement la requête jusqu'à 3 fois
- c) Refit lève une `ApiException` que le handler attrape pour lever à son tour une `InvalidOperationException` métier
  plus explicite
- d) Le gateway absorbe l'erreur et retourne le dernier résultat connu

##### Réponse 14 {collapsible="true"}

> **Réponse : c**
>
> Dans le handler, l'appel Refit est enveloppé dans un `try/catch (ApiException)`. Si le Product Service est
> indisponible (timeout, 404, 500), Refit lève une `ApiException`. Le handler la transforme en une
`InvalidOperationException` avec un message métier clair, qui remonte ensuite via l'`ErrorHandlingMiddleware` pour
> retourner une erreur 500 structurée au client.

---

#### Section E — Communication gRPC

##### **Question 15**

Pourquoi utilise-t-on gRPC pour la communication entre Order Service et Payment Service plutôt que REST/Refit ?

- a) gRPC offre de meilleures performances (protocole binaire Protobuf, HTTP/2), un contrat fort défini dans le fichier
  `.proto`, et une génération de code cliente/serveur automatique
- b) gRPC est plus simple à configurer que REST
- c) gRPC est le seul protocole supporté par .NET 9
- d) REST ne supporte pas les transactions de paiement

##### Réponse 15 {collapsible="true"}

> **Réponse : a**
>
> gRPC utilise Protobuf (binaire) au lieu de JSON (texte) et HTTP/2 au lieu de HTTP/1.1, ce qui réduit la taille des
> messages et améliore les performances pour des appels internes fréquents. Le fichier `.proto` est un contrat partagé
> et
> versionnable qui garantit que client et serveur sont alignés — toute désynchronisation est détectée à la compilation.

---

##### **Question 16**

Quel est le rôle du fichier `payment.proto` dans le lab ?

- a) Un fichier de configuration JSON renommé en `.proto` par convention
- b) Un fichier de migration Entity Framework pour le Payment Service
- c) La configuration des routes YARP pour le Payment Service
- d) La définition du contrat de communication gRPC : services, méthodes RPC, et structures des messages — à partir
  duquel .NET génère automatiquement le code client et serveur

##### Réponse 16 {collapsible="true"}

> **Réponse : d**
>
> Le fichier `.proto` est la source de vérité du contrat gRPC. `Grpc.Tools` l'utilise pour générer automatiquement la
> classe de base serveur (`PaymentServiceBase`) et le client stub (`PaymentServiceClient`). En déclarant
`GrpcServices="Server"` dans le `.csproj` du Payment Service et `GrpcServices="Client"` dans l'Order Service, on obtient
> exactement ce dont chaque projet a besoin.

---

##### **Question 17**

Dans le `PaymentGrpcService`, pourquoi le paiement est-il refusé si le montant dépasse 10 000 ?

- a) C'est une limitation technique du protocole Protobuf
- b) C'est une règle métier de simulation simplifiée : `request.Amount < 10000` — un vrai service interrogerait un
  système de paiement externe
- c) gRPC ne supporte pas les `double` supérieurs à 10 000
- d) C'est la limite imposée par YARP sur les montants transitant par le Gateway

##### Réponse 17 {collapsible="true"}

> **Réponse : b**
>
> La condition `var success = request.Amount > 0 && request.Amount < 10000` est une règle de simulation pour le lab :
> elle permet de tester les cas de succès et d'échec sans intégrer un vrai processeur de paiement. En production, cette
> logique appellerait Stripe, Adyen ou un système bancaire, et le handler n'aurait aucune règle arbitraire de ce type.

---

##### **Question 18**

Pourquoi copie-t-on le fichier `payment.proto` dans l'Order Service au lieu de partager un projet commun ?

- a) C'est la seule façon supportée par gRPC dans .NET
- b) Chaque service doit avoir sa propre version du `.proto` pour évoluer indépendamment
- c) Pour ce lab, c'est une simplification acceptable ; en production on extrairait le `.proto` dans un package NuGet
  partagé ou un dépôt de contrats pour éviter la duplication
- d) YARP impose une copie locale du proto dans chaque service client

##### Réponse 18 {collapsible="true"}

> **Réponse : c**
>
> Copier le `.proto` est un raccourci acceptable en lab mais crée une duplication risquée en production : une
> modification côté serveur sans mise à jour côté client casse silencieusement le contrat. La bonne pratique est de
> gérer
> les `.proto` dans un dépôt dédié ou un package NuGet, garantissant que tous les consommateurs utilisent exactement la
> même version du contrat.

---

#### Section F — Architecture et cas limites

##### **Question 19**

Un étudiant ajoute la validation directement dans le contrôleur avec`if (command.Quantity <= 0) return BadRequest(...)`.
Quel problème cela pose-t-il par rapport au `ValidationBehavior` ?

- a) La validation dans le contrôleur n'est pas réutilisable : si le handler est appelé depuis un autre contexte (batch,
  test, autre contrôleur), la validation est contournée. Le `ValidationBehavior` garantit que la validation s'applique
  quel que soit le point d'entrée
- b) Aucun problème, les deux approches sont équivalentes
- c) La validation dans le contrôleur est plus performante car elle évite le pipeline MediatR
- d) Le contrôleur ne peut pas accéder aux propriétés de la Command dans ASP.NET Core

##### Réponse 19 {collapsible="true"}

> **Réponse : a**
>
> La validation dans le contrôleur est fragile et non réutilisable. Si demain on consomme la `CreateOrderCommand` depuis
> un job planifié, une console, ou un autre contrôleur, la validation du premier contrôleur est totalement absente. Le
`ValidationBehavior` dans le pipeline MediatR s'applique systématiquement à chaque appel de `Send()`, quel que soit
> l'appelant.

---

##### **Question 20**

Dans le flux complet du lab, dans quel ordre les composants s'enchaînent-ils pour une création de commande via le
Gateway ?

- a) Client → Order Service → Gateway → ValidationBehavior → Handler → Product Service
- b) Client → Gateway → ValidationBehavior → Order Service → Product Service → Payment Service
- c) Client → Order Service → ValidationBehavior → Gateway → Product Service
- d) Client → Gateway → Order Service → ValidationBehavior → CreateOrderHandler → Product Service (Refit) → Payment
  Service (gRPC)

##### Réponse 20 {collapsible="true"}

> **Réponse : d**
>
> Le flux est : (1) le Client envoie la requête au Gateway (port 5000), (2) YARP route vers l'Order Service (port
> 5001), (3) le contrôleur appelle `_mediator.Send()`, (4) le `ValidationBehavior` valide la command, (5) le
`CreateOrderHandler` vérifie le stock via Refit (vers Product Service, port 5002), (6) crée la commande, et peut ensuite
> déclencher un paiement via gRPC (vers Payment Service, port 50051).

---

### Exercices de modification (5 exercices)

> **Consigne :** Pour chaque exercice, l'étudiant indique les fichiers modifiés et justifie son choix de couche ou de
> composant.

---

#### Exercice 1 — Ajouter un `LoggingBehavior` dans le pipeline MediatR

**Énoncé**
Créer un `LoggingBehavior<TRequest, TResponse>` qui implémente `IPipelineBehavior` et qui :

- Logue le nom de la requête et son contenu avant l'exécution du handler
- Logue le temps d'exécution en millisecondes après l'exécution
- Doit s'exécuter **après** la validation (ordre dans le pipeline)

---

##### Correction 1 {collapsible="true"}

> **Fichier à créer : `Application/Behaviors/LoggingBehavior.cs`**

```c#
using MediatR;
using System.Diagnostics;

public class LoggingBehavior<TRequest, TResponse>
    : IPipelineBehavior<TRequest, TResponse>
    where TRequest : IRequest<TResponse>
{
    private readonly ILogger<LoggingBehavior<TRequest, TResponse>> _logger;

    public LoggingBehavior(ILogger<LoggingBehavior<TRequest, TResponse>> logger)
        => _logger = logger;

    public async Task<TResponse> Handle(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken)
    {
        var requestName = typeof(TRequest).Name;

        _logger.LogInformation(
            "Handling {RequestName} — Payload: {@Request}",
            requestName,
            request);

        var stopwatch = Stopwatch.StartNew();
        var response = await next();
        stopwatch.Stop();

        _logger.LogInformation(
            "Handled {RequestName} in {ElapsedMs}ms",
            requestName,
            stopwatch.ElapsedMilliseconds);

        return response;
    }
}
```

> **Enregistrement dans `Program.cs`** — le `LoggingBehavior` s'enregistre **après** le `ValidationBehavior` pour ne
> logger que les requêtes valides :

```c#
builder.Services.AddMediatR(cfg =>
{
    cfg.RegisterServicesFromAssembly(Assembly.GetExecutingAssembly());
    cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(ValidationBehavior<,>));
    cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(LoggingBehavior<,>));
});
```

> **Pourquoi dans `Application/Behaviors` ?** Les behaviors sont des préoccupations transversales applicatives (
> cross-cutting concerns). Ils n'ont pas de logique métier (donc pas dans le Domain) et ne dépendent pas d'EF Core ou d'
> un
> service externe (donc pas dans Infrastructure).

---

#### Exercice 2 — Ajouter une règle de validation sur la devise dans `CreateOrderCommand`

**Énoncé**
Modifier `CreateOrderCommandValidator` pour ajouter une validation sur un nouveau champ `Currency` :

- Obligatoire
- Doit faire exactement 3 caractères
- Doit être composé uniquement de lettres majuscules (ex : `EUR`, `USD`, `GBP`)
- Message d'erreur explicite pour chaque règle

---

##### Correction 2 {collapsible="true"}

> **Étape 1 — Ajouter `Currency` à `CreateOrderCommand`**

```c#
public class CreateOrderCommand : IRequest<CreateOrderResponse>
{
    public string ProductId { get; set; }
    public int Quantity { get; set; }
    public decimal Price { get; set; }
    public string Currency { get; set; }
}
```

> **Étape 2 — Ajouter les règles dans `CreateOrderCommandValidator.cs`**

```c#
RuleFor(x => x.Currency)
    .NotEmpty()
    .WithMessage("Currency is required")
    .Length(3)
    .WithMessage("Currency must be exactly 3 characters (ISO 4217, e.g. EUR, USD)")
    .Matches("^[A-Z]{3}$")
    .WithMessage("Currency must be uppercase letters only (e.g. EUR, USD, GBP)");
```

> **Pourquoi `.Matches("^[A-Z]{3}$")` en plus de `.Length(3)` ?** `.Length(3)` vérifie uniquement le nombre de
> caractères mais accepterait `"eu1"` ou `"123"`. L'expression régulière garantit que les 3 caractères sont des lettres
> majuscules. Les deux règles sont conservées séparément pour produire des messages d'erreur distincts et lisibles par
> le
> client.

---

#### Exercice 3 — Ajouter une nouvelle route dans le Gateway pour le Payment Service

**Énoncé**
Le Payment Service expose un endpoint HTTP de santé sur `GET /health`. Ajouter une route YARP dans le Gateway pour que
les requêtes `GET /api/payments/health` soient routées vers `http://localhost:50051/health`, en retirant le préfixe
`/api/payments` via un transform.

---

##### Correction 3 {collapsible="true"}

> **Fichier à modifier : `Gateway/appsettings.json`**

```json
{
  "ReverseProxy": {
    "Routes": {
      "orders-route": {
        "ClusterId": "order-service",
        "Match": {
          "Path": "/api/orders/{**catch-all}"
        }
      },
      "products-route": {
        "ClusterId": "product-service",
        "Match": {
          "Path": "/api/products/{**catch-all}"
        }
      },
      "payments-route": {
        "ClusterId": "payment-service",
        "Match": {
          "Path": "/api/payments/{**catch-all}"
        },
        "Transforms": [
          {
            "PathPattern": "/{**catch-all}"
          }
        ]
      }
    },
    "Clusters": {
      "order-service": {
        "Destinations": {
          "destination1": {
            "Address": "http://localhost:5001"
          }
        }
      },
      "product-service": {
        "Destinations": {
          "destination1": {
            "Address": "http://localhost:5002"
          }
        }
      },
      "payment-service": {
        "Destinations": {
          "destination1": {
            "Address": "http://localhost:50051"
          }
        }
      }
    }
  }
}
```

> **Explication du `Transform`** : la requête entrante est `/api/payments/health`. Sans transform, YARP transmettrait le
> chemin complet `/api/payments/health` au Payment Service. Le `PathPattern: "/{**catch-all}"` supprime le préfixe
`/api/payments` et transmet uniquement la partie variable, soit `/health`.

> **Remarque :** gRPC fonctionne sur HTTP/2 avec des contraintes spécifiques. Ce routage ne couvre que les endpoints
> HTTP REST éventuels du Payment Service, pas le trafic gRPC natif.

---

#### Exercice 4 — Créer un `GetProductQueryHandler` utilisant le client Refit

**Énoncé**
Créer une `GetProductQuery` avec son handler qui utilise `IProductServiceClient.GetProductAsync` pour retourner les
détails d'un produit. Ajouter l'endpoint `GET /api/orders/products/{productId}` dans le contrôleur. Gérer le cas où le
produit n'existe pas (404 du Product Service).

---

##### Correction 4 {collapsible="true"}

> **Fichier à créer : `Application/Queries/GetProductQuery.cs`**

```c#
using MediatR;

public class GetProductQuery : IRequest<ProductDto>
{
    public string ProductId { get; set; }
}
```

> **Fichier à créer : `Application/Handlers/GetProductQueryHandler.cs`**

```c#
using MediatR;
using Refit;
using System.Net;

public class GetProductQueryHandler : IRequestHandler<GetProductQuery, ProductDto>
{
    private readonly IProductServiceClient _productClient;
    private readonly ILogger<GetProductQueryHandler> _logger;

    public GetProductQueryHandler(
        IProductServiceClient productClient,
        ILogger<GetProductQueryHandler> logger)
    {
        _productClient = productClient;
        _logger = logger;
    }

    public async Task<ProductDto> Handle(
        GetProductQuery request,
        CancellationToken cancellationToken)
    {
        _logger.LogInformation("Fetching product details for {ProductId}", request.ProductId);

        try
        {
            return await _productClient.GetProductAsync(request.ProductId);
        }
        catch (ApiException ex) when (ex.StatusCode == HttpStatusCode.NotFound)
        {
            _logger.LogWarning("Product {ProductId} not found", request.ProductId);
            return null;
        }
    }
}
```

> **Ajout dans `Controllers/OrdersController.cs`**

```c#
[HttpGet("products/{productId}")]
public async Task<IActionResult> GetProduct(string productId)
{
    var query = new GetProductQuery { ProductId = productId };
    var product = await _mediator.Send(query);

    if (product == null)
        return NotFound(new { message = $"Product {productId} not found" });

    return Ok(product);
}
```

> **Pourquoi ce handler est-il une Query ?** Il lit des données sans modifier l'état du système. Conformément au CQRS,
> les opérations de lecture sont des Queries — elles retournent des données sans effets de bord. Le `catch` ciblé sur
`HttpStatusCode.NotFound` permet de distinguer proprement un produit inexistant d'une erreur technique du Product
> Service.

---

#### Exercice 5 — Ajouter une méthode `GetPaymentStatus` au contrat gRPC

**Énoncé**
Étendre le fichier `payment.proto` pour ajouter une méthode `GetPaymentStatus` qui accepte un `transaction_id` et
retourne son statut (`status`, `amount`, `currency`). Implémenter la méthode côté serveur dans `PaymentGrpcService` avec
une réponse simulée. Indiquer ce qu'il faut modifier dans l'Order Service pour pouvoir consommer ce nouvel appel.

---

##### Correction 5 {collapsible="true"}

> **Étape 1 — Modifier `Protos/payment.proto` dans les deux projets**

```protobuf
syntax = "proto3";

option csharp_namespace = "ShopFlow.Payment.Grpc";

package payment;

service PaymentService {
  rpc ProcessPayment (PaymentRequest) returns (PaymentResponse);
  rpc GetPaymentStatus (PaymentStatusRequest) returns (PaymentStatusResponse);
}

message PaymentRequest {
  string order_id = 1;
  double amount = 2;
  string currency = 3;
}

message PaymentResponse {
  bool success = 1;
  string transaction_id = 2;
  string error_message = 3;
}

message PaymentStatusRequest {
  string transaction_id = 1;
}

message PaymentStatusResponse {
  string transaction_id = 1;
  string status = 2;
  double amount = 3;
  string currency = 4;
}
```

> **Étape 2 — Implémenter dans `Payment.API/Services/PaymentGrpcService.cs`**

```c#
public override Task<PaymentStatusResponse> GetPaymentStatus(
    PaymentStatusRequest request,
    ServerCallContext context)
{
    _logger.LogInformation(
        "Getting payment status for Transaction {TransactionId}",
        request.TransactionId);

    // Simulation : en production, on interrogerait une base de données
    var isKnownTransaction = request.TransactionId.StartsWith("TXN-");

    if (!isKnownTransaction)
    {
        return Task.FromResult(new PaymentStatusResponse
        {
            TransactionId = request.TransactionId,
            Status = "NotFound",
            Amount = 0,
            Currency = string.Empty
        });
    }

    return Task.FromResult(new PaymentStatusResponse
    {
        TransactionId = request.TransactionId,
        Status = "Completed",
        Amount = 999.99,
        Currency = "USD"
    });
}
```

> **Étape 3 — Ce qu'il faut modifier dans l'Order Service**

```c#
// Dans un nouveau GetPaymentStatusHandler, après injection du client gRPC :
var grpcRequest = new PaymentStatusRequest { TransactionId = request.TransactionId };
var grpcResponse = await _paymentClient.GetPaymentStatusAsync(grpcRequest, cancellationToken: cancellationToken);
```

> **Point clé :** modifier le `.proto` oblige à le synchroniser dans les deux projets. C'est précisément l'un des
> avantages du contrat fort gRPC — toute désynchronisation entre le serveur et le client est détectée à la compilation,
> et
> non silencieusement au runtime comme avec une API REST non versionnée.

---

### Grille d'évaluation globale

| Critère                          | Insuffisant                       | Acquis                             | Maîtrisé                                                   |
|----------------------------------|-----------------------------------|------------------------------------|------------------------------------------------------------|
| Compréhension du rôle de MediatR | Confond avec le repository        | Sait que c'est un dispatcher       | Explique le pipeline et ses avantages                      |
| Placement de la validation       | Dans le contrôleur                | Dans le validator                  | Dans le behavior avec justification                        |
| Compréhension de YARP            | Ne sait pas configurer les routes | Configure les routes basiques      | Explique routes, clusters et transforms                    |
| Usage de Refit                   | Appelle le service directement    | Utilise l'interface correctement   | Place l'interface dans la bonne couche et gère les erreurs |
| Compréhension de gRPC            | Ne sait pas lire le `.proto`      | Implémente le serveur ou le client | Modifie le contrat et synchronise les deux côtés           |

---

## Concepts clés acquis

1. **Pattern Mediator** : Découplage Controller ↔ Application via MediatR
2. **Pipeline Behaviors** : Validation transversale avant l'exécution
3. **API Gateway** : Point d'entrée unique avec YARP
4. **Communication HTTP typée** : Refit pour des appels REST propres
5. **Communication gRPC** : Haute performance avec contrat fort via Protobuf
6. **Architecture hexagonale** : Infrastructure (clients) séparée de l'Application

---

## Prochaine étape : Jour 3

Le Jour 3 introduira la **communication asynchrone** avec :

- **MassTransit** pour la messagerie
- **RabbitMQ** comme message broker
- **Pattern Saga** pour orchestrer des workflows complexes
- **Domain Events** pour la cohérence éventuelle

Les communications synchrones (Refit/gRPC) restent pour les cas nécessitant une réponse immédiate, mais la majorité des
interactions entre services deviendra asynchrone.

---

## Ressources complémentaires

- [MediatR Documentation](https://github.com/jbogard/MediatR)
- [YARP Documentation](https://microsoft.github.io/reverse-proxy/)
- [Refit Documentation](https://github.com/reactiveui/refit)
- [gRPC in .NET](https://learn.microsoft.com/en-us/aspnet/core/grpc/)
- [FluentValidation](https://docs.fluentvalidation.net/)

---
