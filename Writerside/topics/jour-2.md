# Jour 2 : Mediator, API Gateway et Communication

> **Objectif du jour :** Découpler les couches avec MediatR, configurer l'API Gateway YARP, et établir la communication
> inter-services via HTTP (Refit) et gRPC.

---


## 1. Pattern Mediator avec MediatR {id="pattern-mediator"}

### Le problème du couplage direct

#### Analogie : Le chef d'orchestre

**Sans chef d'orchestre** : Chaque musicien doit connaître tous les autres et coordonner directement avec eux.  
**Avec chef d'orchestre** : Chaque musicien ne connaît que le chef qui orchestre tout.

**En code** : Sans MediatR, votre Controller connaît tous vos Handlers. Avec MediatR, il ne connaît que `IMediator`.

### Architecture

```mermaid
graph TB
    subgraph "Sans MediatR"
        C1[Controller]
        C1 -->|new| H1[Handler1]
        C1 -->|new| H2[Handler2]
        C1 -->|new| V1[Validator]
    end

    subgraph "Avec MediatR"
        C2[Controller]
        C2 -->|Send| M[IMediator]
        M --> P[Pipeline]
        P --> H3[Handler]
    end
```

### Les concepts clés

#### IRequest et IRequestHandler

```c#
// Command/Query - une requête, une réponse
public class CreateOrderCommand : IRequest<OrderDto>
{
    public string ProductId { get; set; }
    public int Quantity { get; set; }
    public decimal Price { get; set; }
}

// Handler - un seul par requête
public class CreateOrderHandler : IRequestHandler<CreateOrderCommand, OrderDto>
{
    private readonly IOrderRepository _repository;
    
    public async Task<OrderDto> Handle(CreateOrderCommand request, CancellationToken ct)
    {
        var order = Order.Create(request.ProductId, request.Quantity, request.Price);
        await _repository.AddAsync(order, ct);
        await _repository.SaveChangesAsync(ct);
        
        return new OrderDto { Id = order.Id, Status = order.Status.ToString() };
    }
}
```

#### INotification et INotificationHandler

**Analogie** : Une annonce publique - plusieurs personnes peuvent l'écouter.

```c#
// Événement
public class OrderCreatedEvent : INotification
{
    public string OrderId { get; set; }
    public decimal TotalAmount { get; set; }
}

// Handler 1 : Email
public class SendEmailHandler : INotificationHandler<OrderCreatedEvent>
{
    public async Task Handle(OrderCreatedEvent notification, CancellationToken ct)
    {
        // Envoyer l'email
    }
}

// Handler 2 : Log
public class LogEventHandler : INotificationHandler<OrderCreatedEvent>
{
    public async Task Handle(OrderCreatedEvent notification, CancellationToken ct)
    {
        // Logger l'événement
    }
}
```

### Configuration

```c#
// Installation : dotnet add package MediatR

builder.Services.AddMediatR(cfg => 
{
    cfg.RegisterServicesFromAssembly(typeof(Program).Assembly);
});
```

### Pipeline Behaviors

```mermaid
sequenceDiagram
    Controller ->> Mediator: Send(Command)
    Mediator ->> LoggingBehavior: ✓
    LoggingBehavior ->> ValidationBehavior: ✓
    ValidationBehavior ->> Handler: ✓
    Handler -->> Mediator: Response
```

#### Logging Behavior

```c#
public class LoggingBehavior<TRequest, TResponse> : IPipelineBehavior<TRequest, TResponse>
{
    private readonly ILogger _logger;
    
    public async Task<TResponse> Handle(TRequest request, 
        RequestHandlerDelegate<TResponse> next, CancellationToken ct)
    {
        _logger.LogInformation("Handling {RequestName}", typeof(TRequest).Name);
        var sw = Stopwatch.StartNew();
        
        var response = await next();
        
        _logger.LogInformation("Handled in {ElapsedMs}ms", sw.ElapsedMilliseconds);
        return response;
    }
}
```

#### Validation Behavior avec FluentValidation

```c#
// dotnet add package FluentValidation.DependencyInjectionExtensions

// Validateur
public class CreateOrderValidator : AbstractValidator<CreateOrderCommand>
{
    public CreateOrderValidator()
    {
        RuleFor(x => x.ProductId).NotEmpty();
        RuleFor(x => x.Quantity).GreaterThan(0);
        RuleFor(x => x.Price).GreaterThan(0);
    }
}

// Behavior
public class ValidationBehavior<TRequest, TResponse> : IPipelineBehavior<TRequest, TResponse>
{
    private readonly IEnumerable<IValidator<TRequest>> _validators;
    
    public async Task<TResponse> Handle(TRequest request, 
        RequestHandlerDelegate<TResponse> next, CancellationToken ct)
    {
        if (_validators.Any())
        {
            var context = new ValidationContext<TRequest>(request);
            var results = await Task.WhenAll(_validators.Select(v => v.ValidateAsync(context, ct)));
            var failures = results.SelectMany(r => r.Errors).Where(f => f != null).ToList();
            
            if (failures.Any())
                throw new ValidationException(failures);
        }
        
        return await next();
    }
}

// Configuration
builder.Services.AddValidatorsFromAssembly(typeof(Program).Assembly);
builder.Services.AddMediatR(cfg => 
{
    cfg.RegisterServicesFromAssembly(typeof(Program).Assembly);
    cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(ValidationBehavior<,>));
    cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(LoggingBehavior<,>));
});
```

### Refactoring Controller

```c#
// AVANT
public class OrderController : ControllerBase
{
    private readonly CreateOrderHandler _handler;
    private readonly GetOrderHandler _getHandler;
    // ... 10 autres handlers
}

// APRÈS
public class OrderController : ControllerBase
{
    private readonly IMediator _mediator; // Une seule dépendance !
    
    [HttpPost]
    public async Task<IActionResult> Create(CreateOrderCommand command)
        => Ok(await _mediator.Send(command));
    
    [HttpGet("{id}")]
    public async Task<IActionResult> Get(string id)
        => Ok(await _mediator.Send(new GetOrderQuery { Id = id }));
}
```

---

## 2. API Gateway avec YARP {id="api-gateway"}

### Le problème

#### Analogie : L'immeuble sans réceptionniste

**Sans Gateway** : Chaque visiteur doit connaître tous les bureaux et leurs numéros d'étage.  
**Avec Gateway** : La réception dirige tout le monde au bon endroit.

### Architecture

```mermaid
graph TB
    Client[Client] -->|Une seule URL| GW[API Gateway :80]
    GW -->|Route /orders| O[Order Service :3001]
    GW -->|Route /products| P[Product Service :3002]
    GW -->|Route /payments| Pay[Payment Service :3003]
    style GW fill: #9f6, stroke: #333, stroke-width: 4px
```

### YARP - Yet Another Reverse Proxy

**Pourquoi YARP ?**

- .NET natif, performance maximale
- Middleware ASP.NET Core complet
- Recommandé par Microsoft
- Configuration dynamique

### Configuration

```bash
dotnet new web -n ShopFlow.Gateway
dotnet add package Yarp.ReverseProxy
```

```c#
// Program.cs
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddReverseProxy()
    .LoadFromMemory(GetRoutes(), GetClusters());

var app = builder.Build();

// Middleware de logging
app.Use(async (context, next) =>
{
    var requestId = Guid.NewGuid().ToString("N")[..8];
    app.Logger.LogInformation("[{RequestId}] {Method} {Path}", 
        requestId, context.Request.Method, context.Request.Path);
    await next();
});

app.MapReverseProxy();
app.Run();

// Routes
static RouteConfig[] GetRoutes() => new[]
{
    new RouteConfig
    {
        RouteId = "orders",
        ClusterId = "order-cluster",
        Match = new RouteMatch { Path = "/api/orders/{**catch-all}" }
    },
    new RouteConfig
    {
        RouteId = "products",
        ClusterId = "product-cluster",
        Match = new RouteMatch { Path = "/api/products/{**catch-all}" }
    }
};

// Clusters
static ClusterConfig[] GetClusters() => new[]
{
    new ClusterConfig
    {
        ClusterId = "order-cluster",
        LoadBalancingPolicy = LoadBalancingPolicies.RoundRobin,
        HealthCheck = new HealthCheckConfig
        {
            Active = new ActiveHealthCheckConfig
            {
                Enabled = true,
                Interval = TimeSpan.FromSeconds(30),
                Path = "/health"
            }
        },
        Destinations = new Dictionary<string, DestinationConfig>
        {
            ["destination1"] = new() { Address = "http://localhost:3001" },
            ["destination2"] = new() { Address = "http://localhost:3002" } // Load balancing
        }
    }
};
```

### Health Checking

```mermaid
sequenceDiagram
    loop Chaque 30s
        YARP ->> Service1: GET /health
        Service1 -->> YARP: 200 OK
        YARP ->> Service2: GET /health
        Service2 -->> YARP: 503 Unhealthy
        Note over YARP: Retire Service2 du pool
    end
```

**Dans le service :**

```c#
builder.Services.AddHealthChecks()
    .AddDbContextCheck<OrderDbContext>();

app.MapHealthChecks("/health");
```

### Authentification au Gateway

```c#
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.Authority = "https://auth.shopflow.com";
        options.Audience = "shopflow-api";
    });

app.UseAuthentication();
app.UseAuthorization();
app.MapReverseProxy();
```

### Rate Limiting

```c#
builder.Services.AddRateLimiter(options =>
{
    options.AddFixedWindowLimiter("api-limit", opt =>
    {
        opt.Window = TimeSpan.FromMinutes(1);
        opt.PermitLimit = 100;
    });
});

app.UseRateLimiter();
```

---

## 3. Communication HTTP avec Refit {id="communication-refit"}

### Le problème : HttpClient verbeux

#### Analogie : Passer un appel téléphonique

**Sans Refit** : Décrocher, composer chaque chiffre, attendre, parler, noter, raccrocher.  
**Avec Refit** : "Appelle Product Service et demande le stock" → Automatique !

### Comparaison

```c#
// HttpClient manuel (15 lignes)
var client = _factory.CreateClient();
var url = $"http://localhost:3002/api/products/{id}/stock";
var request = new HttpRequestMessage(HttpMethod.Get, url);
var response = await client.SendAsync(request);
response.EnsureSuccessStatusCode();
var json = await response.Content.ReadAsStringAsync();
var stock = JsonSerializer.Deserialize<ProductStockDto>(json);

// Refit (1 ligne)
var stock = await _productClient.GetStockAsync(id);
```

### Configuration

```bash
dotnet add package Refit.HttpClientFactory
```

```c#
// Interface
public interface IProductServiceClient
{
    [Get("/api/products/{id}/stock")]
    Task<ProductStockDto> GetStockAsync(string id, CancellationToken ct = default);
    
    [Post("/api/products")]
    Task<ProductDto> CreateProductAsync([Body] CreateProductRequest request);
    
    [Put("/api/products/{id}/stock")]
    Task UpdateStockAsync(string id, [Body] UpdateStockRequest request);
}

// DTOs (copier localement, NE PAS partager de projet !)
public record ProductStockDto(string ProductId, int Available, int Reserved);
public record CreateProductRequest(string Name, decimal Price);
public record UpdateStockRequest(int Quantity);

// Enregistrement
builder.Services
    .AddRefitClient<IProductServiceClient>()
    .ConfigureHttpClient(c => c.BaseAddress = new Uri("http://localhost:3002"));
```

### Utilisation dans un Handler

```c#
public class CreateOrderHandler : IRequestHandler<CreateOrderCommand, OrderDto>
{
    private readonly IProductServiceClient _productClient;
    
    public async Task<OrderDto> Handle(CreateOrderCommand request, CancellationToken ct)
    {
        // Vérifier le stock
        try
        {
            var stock = await _productClient.GetStockAsync(request.ProductId, ct);
            
            if (stock.Available < request.Quantity)
                throw new DomainException($"Stock insuffisant. Disponible: {stock.Available}");
        }
        catch (ApiException ex) when (ex.StatusCode == HttpStatusCode.NotFound)
        {
            throw new DomainException($"Produit {request.ProductId} introuvable");
        }
        
        // Créer la commande
        var order = Order.Create(request.ProductId, request.Quantity, request.Price);
        // ...
    }
}
```

### Fonctionnalités avancées

```c#
// Headers dynamiques
[Get("/api/products/{id}")]
Task<ProductDto> GetProductAsync(string id, [Header("Authorization")] string auth);

// Multipart/Form-Data
[Multipart]
[Post("/api/products/{id}/image")]
Task UploadImageAsync(string id, [AliasAs("file")] StreamPart file);

// Headers statiques
[Get("/api/products")]
[Headers("User-Agent: OrderService/1.0")]
Task<List<ProductDto>> GetAllAsync();
```

### Antipattern à éviter

```
❌ BAD : Partager un projet ShopFlow.Contracts
→ Changer ProductDto force à recompiler tous les services !

✅ GOOD : Copier les DTOs localement dans chaque service
→ Chaque service évolue indépendamment
```

---

## 4. Communication gRPC {id="communication-grpc"}

### HTTP/REST vs gRPC

#### Analogie : Envoyer un colis

**HTTP/REST (JSON)** : Écrire une lettre détaillée en texte.  
**gRPC (Protobuf)** : Remplir un formulaire pré-imprimé, scanner en binaire → ultra-rapide.

### Comparaison

| Critère     | HTTP/REST    | gRPC               |
|-------------|--------------|--------------------|
| Format      | JSON (texte) | Protobuf (binaire) |
| Taille      | 100%         | ~30%               |
| Performance | ⭐⭐⭐          | ⭐⭐⭐⭐⭐              |
| Browser     | ✅            | 🟡 gRPC-Web        |
| Streaming   | 🟡 SSE       | ✅ Bidirectionnel   |

### Quand utiliser gRPC ?

```mermaid
graph TD
    Start{Type}
    Start -->|Client externe| REST[REST]
    Start -->|Service interne| Need{Besoin}
    Need -->|Performance/Streaming| gRPC[gRPC]
    Need -->|CRUD simple| REST
```

**Cas d'usage ShopFlow :**

- ✅ Payment Service : validation temps réel
- ✅ Inventory : streaming de stock
- ❌ API publique : REST

### Protocol Buffers

```protobuf
// payment.proto
syntax = "proto3";
option csharp_namespace = "ShopFlow.Payment.Grpc";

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

enum PaymentStatus {
  UNSPECIFIED = 0;
  PENDING = 1;
  COMPLETED = 2;
  FAILED = 3;
}
```

### Serveur gRPC

```bash
dotnet new grpc -n ShopFlow.Payment.Grpc
```

```xml
<!-- Payment.Grpc.csproj -->
<ItemGroup>
    <Protobuf Include="Protos\payment.proto" GrpcServices="Server"/>
</ItemGroup>
```

```c#
// Services/PaymentServiceImpl.cs
public class PaymentServiceImpl : PaymentService.PaymentServiceBase
{
    private readonly ILogger _logger;
    
    public override async Task<PaymentResponse> ProcessPayment(
        PaymentRequest request, ServerCallContext context)
    {
        _logger.LogInformation("Processing payment for {OrderId}", request.OrderId);
        
        if (request.Amount <= 0)
        {
            throw new RpcException(new Status(
                StatusCode.InvalidArgument, 
                "Amount must be positive"
            ));
        }
        
        await Task.Delay(500); // Simuler traitement
        
        return new PaymentResponse
        {
            Success = true,
            TransactionId = Guid.NewGuid().ToString("N")
        };
    }
}

// Program.cs
builder.Services.AddGrpc();
app.MapGrpcService<PaymentServiceImpl>();
app.Run("http://localhost:5001");
```

### Client gRPC

```xml
<!-- Order.API.csproj -->
<ItemGroup>
    <Protobuf Include="..\Payment.Grpc\Protos\payment.proto" GrpcServices="Client"/>
    <PackageReference Include="Grpc.Net.Client" Version="2.60.0"/>
</ItemGroup>
```

```c#
// Enregistrement
builder.Services.AddGrpcClient<PaymentService.PaymentServiceClient>(o =>
{
    o.Address = new Uri("http://localhost:5001");
});

// Utilisation
public class ProcessPaymentHandler : IRequestHandler<ProcessPaymentCommand, PaymentResult>
{
    private readonly PaymentService.PaymentServiceClient _paymentClient;
    
    public async Task<PaymentResult> Handle(ProcessPaymentCommand request, CancellationToken ct)
    {
        try
        {
            var grpcRequest = new PaymentRequest
            {
                OrderId = request.OrderId,
                Amount = (double)request.Amount,
                Currency = "EUR"
            };
            
            var response = await _paymentClient.ProcessPaymentAsync(grpcRequest, cancellationToken: ct);
            
            return new PaymentResult
            {
                Success = response.Success,
                TransactionId = response.TransactionId
            };
        }
        catch (RpcException ex) when (ex.StatusCode == StatusCode.Unavailable)
        {
            throw new ServiceUnavailableException("Payment service is down");
        }
    }
}
```

### Les 4 modes de communication

```mermaid
graph TB
    subgraph "1. Unary"
        C1[Client] -->|Request| S1[Server]
        S1 -->|Response| C1
    end

    subgraph "2. Server Streaming"
        C2[Client] -->|Request| S2[Server]
        S2 -->|Stream . . .| C2
    end

    subgraph "3. Client Streaming"
        C3[Client] -->|Stream . . .| S3[Server]
        S3 -->|Response| C3
    end

    subgraph "4. Bidirectionnel"
        C4[Client] <-->|Stream| S4[Server]
    end
```

**Exemples :**

```protobuf
// Unary (99% des cas)
    rpc ProcessPayment (PaymentRequest) returns (PaymentResponse);

// Server Streaming - Updates en temps réel
    rpc WatchStock (WatchStockRequest) returns (stream StockUpdate);

// Client Streaming - Upload de fichier
    rpc UploadDocument (stream DocumentChunk) returns (UploadResult);

// Bidirectionnel - Chat
    rpc Chat (stream ChatMessage) returns (stream ChatMessage);
```

### Interceptors

```c#
public class LoggingInterceptor : Interceptor
{
    private readonly ILogger _logger;
    
    public override AsyncUnaryCall<TResponse> AsyncUnaryCall<TRequest, TResponse>(
        TRequest request, ClientInterceptorContext<TRequest, TResponse> context,
        AsyncUnaryCallContinuation<TRequest, TResponse> continuation)
    {
        _logger.LogInformation("gRPC: {Method}", context.Method.FullName);
        
        var call = continuation(request, context);
        return new AsyncUnaryCall<TResponse>(
            LogResponse(call.ResponseAsync),
            call.ResponseHeadersAsync,
            call.GetStatus,
            call.GetTrailers,
            call.Dispose
        );
    }
    
    private async Task<TResponse> LogResponse<TResponse>(Task<TResponse> task)
    {
        var response = await task;
        _logger.LogInformation("gRPC Response received");
        return response;
    }
}

// Enregistrement
builder.Services.AddGrpcClient<PaymentService.PaymentServiceClient>(o => ...)
    .AddInterceptor<LoggingInterceptor>();
```

---



## Synthèse du Jour 2

### Architecture finale

```mermaid
graph TB
    C[Clients] --> GW[YARP Gateway]
    GW --> O[Order<br/>MediatR+Refit+gRPC]
    GW --> P[Product<br/>MediatR]
    GW --> Pay[Payment<br/>MediatR+gRPC]
    O -->|Refit| P
    O -->|gRPC| Pay
    style GW fill: #9f6
    style O fill: #69f
    style P fill: #69f
    style Pay fill: #69f
```

### Concepts clés

```mermaid
mindmap
  root((Jour 2))
    MediatR
      Découplage
      Pipeline Behaviors
      Validation
    Gateway
      Point d'entrée unique
      Routing
      Auth/Rate Limit
    Communication
      Refit HTTP
      gRPC Performance
      Service-to-Service
```

### Demain : Jour 3

- Communication **asynchrone** avec RabbitMQ
- **MassTransit** pour les événements
- **Saga Pattern** pour workflows complexes
- **Cohérence éventuelle**

**Réflexion** : "Comment gérer une commande si le paiement prend 30 secondes ?"

