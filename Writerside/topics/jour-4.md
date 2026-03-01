# Jour 4 : Résilience, Sécurité et Observabilité des Microservices .NET Core 9

## 1. Résilience avec Polly

### 1.1 Les fondamentaux de la résilience

Dans un système distribué, chaque appel réseau est une source potentielle de défaillance. Les microservices communiquent
via HTTP, gRPC ou messaging, et chacun de ces canaux peut échouer de manière imprévisible.

**Analogie:** Imaginez un réseau de distribution d'eau. Si une canalisation principale se brise, sans mécanismes de
sécurité, toute la ville se retrouve sans eau. Avec des valves de régulation (circuit breakers), des réservoirs de
secours (fallback), et des systèmes de redondance (retry), le service peut continuer même en cas de panne partielle.

### 1.2 Les 8 Fallacies du réseau

Les développeurs font souvent des hypothèses incorrectes sur les réseaux :

1. Le réseau est fiable
2. La latence est nulle
3. La bande passante est infinie
4. Le réseau est sécurisé
5. La topologie ne change pas
6. Il n'y a qu'un seul administrateur
7. Le coût de transport est nul
8. Le réseau est homogène

**Conséquence :** Sans mécanismes de résilience, une simple panne temporaire d'un service peut paralyser l'ensemble du
système.

```mermaid
graph LR
    A[Order Service] -->|Appel sans résilience| B[Product Service DOWN]
    A -->|Attend indéfiniment| C[Thread bloqué]
    C -->|Accumulation| D[Thread pool épuisé]
    D --> E[Order Service paralysé]
```

### 1.3 Les patterns de résilience

#### Retry - Réessayer intelligemment

Le pattern Retry permet de réessayer automatiquement une opération qui a échoué.

**Analogie:** Quand vous appelez quelqu'un et qu'il ne répond pas, vous réessayez quelques minutes plus tard.

```mermaid
sequenceDiagram
    participant Client
    participant Service
    Note over Client, Service: Retry avec backoff exponentiel
    Client ->> Service: Requête 1
    Service -->> Client: Échec
    Note over Client: Attend 1s
    Client ->> Service: Requête 2
    Service -->> Client: Échec
    Note over Client: Attend 2s
    Client ->> Service: Requête 3
    Service -->> Client: Succès
```

**Configuration avec Polly:**

```c#
builder.Services.AddHttpClient<IProductServiceClient>("ProductClient")
    .AddResilienceHandler("product-retry", pipelineBuilder =>
    {
        pipelineBuilder.AddRetry(new HttpRetryStrategyOptions
        {
            MaxRetryAttempts = 3,
            Delay = TimeSpan.FromSeconds(1),
            BackoffType = DelayBackoffType.Exponential,
            UseJitter = true, // Évite le thundering herd
            ShouldHandle = new PredicateBuilder<HttpResponseMessage>()
                .Handle<HttpRequestException>()
                .HandleResult(response => 
                    response.StatusCode == HttpStatusCode.TooManyRequests ||
                    response.StatusCode == HttpStatusCode.ServiceUnavailable)
        });
    });
```

#### Circuit Breaker - Protéger le système

Le Circuit Breaker évite de surcharger un service en panne en "ouvrant le circuit" après un certain nombre d'échecs.

**Analogie:** Un disjoncteur électrique qui se déclenche automatiquement lors d'une surcharge.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: N échecs consécutifs
    Open --> HalfOpen: Après durée timer
    HalfOpen --> Closed: Requête test réussit
    HalfOpen --> Open: Requête test échoue
    note right of Closed
        État normal
        Les requêtes passent
    end note
    note right of Open
        Circuit ouvert
        Échec immédiat
    end note
```

**Configuration:**

```c#
builder.Services.AddHttpClient<IProductServiceClient>("ProductClient")
    .AddResilienceHandler("product-circuit-breaker", pipelineBuilder =>
    {
        pipelineBuilder.AddCircuitBreaker(new HttpCircuitBreakerStrategyOptions
        {
            FailureRatio = 0.5,  // 50% d'échecs
            SamplingDuration = TimeSpan.FromSeconds(10),
            MinimumThroughput = 5,
            BreakDuration = TimeSpan.FromSeconds(30),
            OnOpened = args =>
            {
                Console.WriteLine($"Circuit breaker ouvert à {DateTime.Now}");
                return ValueTask.CompletedTask;
            }
        });
    });
```

#### Timeout - Borner le temps d'attente

Le Timeout définit une durée maximale d'attente. Sans timeout, un thread peut rester bloqué indéfiniment.

```c#
builder.Services.AddHttpClient<IProductServiceClient>("ProductClient")
    .AddResilienceHandler("product-timeout", pipelineBuilder =>
    {
        pipelineBuilder.AddTimeout(new HttpTimeoutStrategyOptions
        {
            Timeout = TimeSpan.FromSeconds(3)
        });
    });
```

#### Fallback - Le plan B

Le Fallback définit une réponse par défaut quand toutes les tentatives ont échoué.

```c#
public class ProductServiceClientWithFallback : IProductServiceClient
{
    private readonly IProductServiceClient _client;
    private readonly IMemoryCache _cache;
    
    public async Task<ProductDto> GetProductAsync(int productId)
    {
        try
        {
            var product = await _client.GetProductAsync(productId);
            _cache.Set($"product_{productId}", product, TimeSpan.FromMinutes(10));
            return product;
        }
        catch (Exception)
        {
            if (_cache.TryGetValue($"product_{productId}", out ProductDto cachedProduct))
            {
                return cachedProduct;
            }
            
            // Fallback ultime
            return new ProductDto
            {
                Id = productId,
                Name = "Produit temporairement indisponible",
                Price = 0,
                InStock = false
            };
        }
    }
}
```

### 1.4 Composition des patterns

Les patterns se composent en pipeline. L'ordre est crucial :

```mermaid
graph LR
    A[Requête] --> B[Fallback]
    B --> C[Circuit Breaker]
    C --> D[Retry]
    D --> E[Timeout]
    E --> F[HttpClient]
```

**Explication de l'ordre:**

1. Fallback (externe) - Capture tous les échecs finaux
2. Circuit Breaker - Évite les appels vers un service en panne
3. Retry - Réessaye les échecs transitoires
4. Timeout (interne) - Borne chaque tentative

```c#
builder.Services.AddHttpClient<IProductServiceClient>("ProductClient")
    .AddResilienceHandler("complete-pipeline", pipelineBuilder =>
    {
        pipelineBuilder.AddFallback(/* config */);
        pipelineBuilder.AddCircuitBreaker(/* config */);
        pipelineBuilder.AddRetry(/* config */);
        pipelineBuilder.AddTimeout(TimeSpan.FromSeconds(3));
    });
```

### 1.5 Microsoft.Extensions.Http.Resilience (.NET 8+)

Configuration standard avec valeurs optimisées :

```c#
builder.Services.AddHttpClient<IProductServiceClient>()
    .AddStandardResilienceHandler(options =>
    {
        options.Retry.MaxRetryAttempts = 3;
        options.Retry.Delay = TimeSpan.FromSeconds(1);
        options.CircuitBreaker.FailureRatio = 0.5;
        options.CircuitBreaker.BreakDuration = TimeSpan.FromSeconds(30);
        options.AttemptTimeout.Timeout = TimeSpan.FromSeconds(10);
    });
```

## 2. Sécurité des microservices

### 2.1 Les défis de la sécurité distribuée

Dans une architecture microservices, la sécurité ne peut plus reposer sur un périmètre unique.

**Analogie:** Passer d'une maison avec une seule porte sécurisée à un campus avec de nombreux bâtiments.

```mermaid
graph TB
    D[Gateway] --> E[Service 1]
    D --> F[Service 2]
    D --> G[Service 3]
    E -.->|Appels internes| F
    F -.->|Appels internes| G
```

### 2.2 JWT - JSON Web Tokens

JWT est le standard pour transmettre des informations d'identité.

**Structure d'un JWT:**

```json
// Header
{
  "alg": "RS256",
  "typ": "JWT"
}

// Payload
{
  "sub": "user-12345",
  "email": "user@example.com",
  "roles": [
    "order:read",
    "order:write"
  ],
  "exp": 1738425600
}
```

**Flux d'authentification:**

```mermaid
sequenceDiagram
    participant U as Utilisateur
    participant F as Frontend
    participant K as Keycloak
    participant G as Gateway
    participant S as Order Service
    U ->> F: Login
    F ->> K: POST /token
    K -->> F: JWT Token
    F ->> G: POST /api/orders + Bearer Token
    G ->> G: Valide JWT
    G ->> S: Forward avec token
    S -->> G: 201 Created
    G -->> F: 201 Created
```

### 2.3 Configuration de l'authentification JWT

**Dans le Gateway:**

```c#
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.Authority = "https://keycloak.example.com/realms/shopflow";
        options.Audience = "shopflow-gateway";
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ClockSkew = TimeSpan.Zero
        };
    });

builder.Services.AddAuthorization();

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();
app.MapReverseProxy();
```

### 2.4 Autorisation basée sur les rôles

```c#
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("CanReadOrders", policy =>
        policy.RequireClaim("roles", "order:read", "admin"));
    
    options.AddPolicy("CanWriteOrders", policy =>
        policy.RequireClaim("roles", "order:write", "admin"));
});

[ApiController]
[Route("api/[controller]")]
[Authorize]
public class OrderController : ControllerBase
{
    [HttpGet("{id}")]
    [Authorize(Policy = "CanReadOrders")]
    public async Task<IActionResult> GetOrder(int id)
    {
        var order = await _orderService.GetOrderAsync(id);
        return Ok(order);
    }
    
    [HttpPost]
    [Authorize(Policy = "CanWriteOrders")]
    public async Task<IActionResult> CreateOrder(CreateOrderRequest request)
    {
        var userId = User.FindFirst("sub")?.Value;
        var order = await _orderService.CreateOrderAsync(userId, request);
        return CreatedAtAction(nameof(GetOrder), new { id = order.Id }, order);
    }
}
```

### 2.5 Communication service-to-service

Pattern Client Credentials pour l'authentification entre services :

```mermaid
sequenceDiagram
    participant O as Order Service
    participant K as Keycloak
    participant P as Product Service
    O ->> K: POST /token (client_credentials)
    K -->> O: JWT Token
    O ->> O: Cache le token
    O ->> P: GET /api/products + Bearer Token
    P ->> P: Valide JWT
    P -->> O: Product data
```

**Implémentation avec DelegatingHandler:**

```c#
public class ClientCredentialsHandler : DelegatingHandler
{
    private readonly IMemoryCache _cache;
    private readonly HttpClient _tokenClient;
    private readonly string _clientId;
    private readonly string _clientSecret;
    
    protected override async Task<HttpResponseMessage> SendAsync(
        HttpRequestMessage request, 
        CancellationToken cancellationToken)
    {
        var token = await GetAccessTokenAsync(cancellationToken);
        request.Headers.Authorization = new AuthenticationHeaderValue("Bearer", token);
        return await base.SendAsync(request, cancellationToken);
    }
    
    private async Task<string> GetAccessTokenAsync(CancellationToken ct)
    {
        const string cacheKey = "service_access_token";
        
        if (_cache.TryGetValue(cacheKey, out string cachedToken))
            return cachedToken;
        
        var requestContent = new FormUrlEncodedContent(new[]
        {
            new KeyValuePair<string, string>("grant_type", "client_credentials"),
            new KeyValuePair<string, string>("client_id", _clientId),
            new KeyValuePair<string, string>("client_secret", _clientSecret)
        });
        
        var response = await _tokenClient.PostAsync("/token", requestContent, ct);
        var tokenResponse = await response.Content.ReadFromJsonAsync<TokenResponse>(ct);
        
        var expiresIn = TimeSpan.FromSeconds(tokenResponse.ExpiresIn - 60);
        _cache.Set(cacheKey, tokenResponse.AccessToken, expiresIn);
        
        return tokenResponse.AccessToken;
    }
}

// Enregistrement
builder.Services.AddTransient<ClientCredentialsHandler>();
builder.Services.AddHttpClient<IProductServiceClient>()
    .AddHttpMessageHandler<ClientCredentialsHandler>();
```

## 3. Observabilité

### 3.1 Les trois piliers de l'observabilité

L'observabilité permet de comprendre l'état interne d'un système en analysant ses sorties externes.

```mermaid
graph TB
    O[Observabilité]
    O --> L[Logs<br/>Événements discrets]
    O --> M[Metrics<br/>Mesures agrégées]
    O --> T[Traces<br/>Requêtes distribuées]
```

### 3.2 Logs structurés

Les logs doivent être structurés pour être facilement analysables.

**Configuration de Serilog:**

```c#
Log.Logger = new LoggerConfiguration()
    .MinimumLevel.Information()
    .Enrich.FromLogContext()
    .Enrich.WithProperty("Service", "order-service")
    .WriteTo.Console(new JsonFormatter())
    .WriteTo.File(new JsonFormatter(), "logs/order-.log", rollingInterval: RollingInterval.Day)
    .CreateLogger();

builder.Host.UseSerilog();

// Utilisation
_logger.LogInformation(
    "Order created. OrderId={OrderId}, UserId={UserId}, Amount={Amount}",
    order.Id, order.UserId, order.TotalAmount);
```

### 3.3 Métriques avec OpenTelemetry

**Types de métriques:**

- Counter : Valeur qui ne fait qu'augmenter
- Gauge : Valeur variable
- Histogram : Distribution de valeurs

```c#
public class OrderMetrics
{
    private readonly Meter _meter;
    private readonly Counter<long> _orderCreatedCounter;
    private readonly Histogram<double> _orderProcessingDuration;
    
    public OrderMetrics(IMeterFactory meterFactory)
    {
        _meter = meterFactory.Create("OrderService");
        
        _orderCreatedCounter = _meter.CreateCounter<long>("orders.created");
        _orderProcessingDuration = _meter.CreateHistogram<double>("orders.processing.duration");
    }
    
    public void RecordOrderCreated(string status)
    {
        _orderCreatedCounter.Add(1, 
            new KeyValuePair<string, object>("status", status));
    }
    
    public void RecordProcessingDuration(double durationMs)
    {
        _orderProcessingDuration.Record(durationMs);
    }
}

// Configuration
builder.Services.AddOpenTelemetry()
    .WithMetrics(metrics =>
    {
        metrics
            .AddAspNetCoreInstrumentation()
            .AddHttpClientInstrumentation()
            .AddMeter("OrderService")
            .AddPrometheusExporter();
    });

app.MapPrometheusScrapingEndpoint();
```

### 3.4 Traces distribuées

Les traces permettent de suivre le parcours complet d'une requête.

```mermaid
graph LR
    subgraph "Trace: order-xyz123"
        S1[Gateway<br/>100ms] --> S2[Order Service<br/>80ms]
        S2 --> S3[Product Service<br/>30ms]
        S2 --> S4[Payment Service<br/>35ms]
    end
```

**Configuration OpenTelemetry:**

```c#
builder.Services.AddOpenTelemetry()
    .ConfigureResource(resource => resource
        .AddService(serviceName: "order-service"))
    .WithTracing(tracing =>
    {
        tracing
            .AddAspNetCoreInstrumentation()
            .AddHttpClientInstrumentation()
            .AddEntityFrameworkCoreInstrumentation()
            .AddSource("OrderService")
            .AddOtlpExporter(options =>
            {
                options.Endpoint = new Uri("http://jaeger:4317");
            });
    });
```

**Création de spans personnalisés:**

```c#
public class OrderService : IOrderService
{
    private static readonly ActivitySource ActivitySource = new("OrderService");
    
    public async Task<Order> CreateOrderAsync(CreateOrderRequest request)
    {
        using var activity = ActivitySource.StartActivity("CreateOrder");
        
        activity?.SetTag("order.product_id", request.ProductId);
        activity?.SetTag("order.quantity", request.Quantity);
        
        try
        {
            var order = await ProcessOrderAsync(request);
            activity?.SetStatus(ActivityStatusCode.Ok);
            return order;
        }
        catch (Exception ex)
        {
            activity?.SetStatus(ActivityStatusCode.Error, ex.Message);
            activity?.RecordException(ex);
            throw;
        }
    }
}
```

### 3.5 Health Checks

Les health checks vérifient l'état de santé d'un service.

```c#
builder.Services.AddHealthChecks()
    .AddCheck("self", () => HealthCheckResult.Healthy())
    .AddDbContextCheck<OrderDbContext>("database")
    .AddRabbitMQ(rabbitConnectionString, name: "rabbitmq")
    .AddUrlGroup(new Uri("http://product-service/health"), name: "product-service");

app.MapHealthChecks("/health", new HealthCheckOptions
{
    ResponseWriter = async (context, report) =>
    {
        context.Response.ContentType = "application/json";
        var result = new
        {
            status = report.Status.ToString(),
            checks = report.Entries.Select(e => new
            {
                name = e.Key,
                status = e.Value.Status.ToString(),
                duration = e.Value.Duration.TotalMilliseconds
            })
        };
        await context.Response.WriteAsJsonAsync(result);
    }
});
```

### 3.6 Stack d'observabilité complète

```mermaid
graph TB
    subgraph "Microservices"
        S1[Order Service]
        S2[Product Service]
        S3[Payment Service]
    end

    subgraph "Collecte"
        P[Prometheus]
        L[Loki]
        J[Jaeger]
    end

    subgraph "Visualisation"
        G[Grafana]
    end

    S1 -->|/metrics| P
    S2 -->|/metrics| P
    S3 -->|/metrics| P
    S1 -->|logs| L
    S2 -->|logs| L
    S3 -->|logs| L
    S1 -->|OTLP| J
    S2 -->|OTLP| J
    S3 -->|OTLP| J
    P --> G
    L --> G
    J --> G
```

**Docker Compose:**

```yaml
services:
  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml

  loki:
    image: grafana/loki:latest
    ports:
      - "3100:3100"

  jaeger:
    image: jaegertracing/all-in-one:latest
    ports:
      - "16686:16686"
      - "4317:4317"

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    depends_on:
      - prometheus
      - loki
      - jaeger
```

### 3.7 Corrélation Logs-Traces-Métriques

```c#
public async Task<Order> CreateOrderAsync(CreateOrderRequest request)
{
    using var activity = Activity.Current ?? new Activity("CreateOrder").Start();
    var traceId = activity.TraceId.ToString();
    
    using (_logger.BeginScope(new Dictionary<string, object>
    {
        ["TraceId"] = traceId
    }))
    {
        _logger.LogInformation("Starting order creation");
        var stopwatch = Stopwatch.StartNew();
        
        try
        {
            var order = await ProcessOrderAsync(request);
            
            _logger.LogInformation("Order created. OrderId={OrderId}", order.Id);
            _metrics.RecordProcessingDuration(stopwatch.Elapsed.TotalMilliseconds);
            activity.SetTag("order.id", order.Id);
            
            return order;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Order creation failed");
            _metrics.RecordOrderCreated("error");
            activity.SetStatus(ActivityStatusCode.Error);
            throw;
        }
    }
}
```

## 4. Synthèse et bonnes pratiques

### 4.1 Check-list résilience

- Tous les HttpClient utilisent IHttpClientFactory
- Pipeline de résilience configuré
- Timeout adapté à chaque service
- Circuit Breaker avec métriques
- Fallback pour les opérations critiques
- Logs des événements de résilience

### 4.2 Check-list sécurité

- Authentification JWT sur le Gateway
- Autorisation par rôles
- Validation des inputs
- Service-to-service avec Client Credentials
- Tokens mis en cache
- Principe du moindre privilège
- HTTPS en production

### 4.3 Check-list observabilité

- Logs structurés (JSON)
- Enrichissement contextuel
- Métriques OpenTelemetry exposées
- Traces distribuées
- Health checks
- Dashboards Grafana
- Alertes configurées
- Corrélation logs-traces-métriques

### 4.4 Patterns recommandés

**Saga pour les transactions distribuées:**

```c#
public class OrderSaga
{
    public async Task<OrderResult> ExecuteAsync(CreateOrderRequest request)
    {
        var compensations = new Stack<Func<Task>>();
        
        try
        {
            // Étape 1: Réserver le stock
            await _productService.ReserveStockAsync(request.ProductId, request.Quantity);
            compensations.Push(async () => 
                await _productService.ReleaseStockAsync(request.ProductId, request.Quantity));
            
            // Étape 2: Traiter le paiement
            await _paymentService.ProcessPaymentAsync(request.PaymentInfo);
            compensations.Push(async () => 
                await _paymentService.RefundAsync(request.PaymentInfo));
            
            // Étape 3: Créer la commande
            var order = await _orderRepository.CreateAsync(request);
            return OrderResult.Success(order);
        }
        catch (Exception ex)
        {
            while (compensations.Count > 0)
            {
                await compensations.Pop()();
            }
            return OrderResult.Failure(ex.Message);
        }
    }
}
```

### 4.5 Anti-patterns à éviter

**Le microservice nano:** Ne pas créer un service pour chaque entité.

**Appels synchrones en cascade:**

```mermaid
graph LR
    A[Client] -->|300ms| B[Service A]
    B -->|200ms| C[Service B]
    C -->|150ms| D[Service C]
    Note1[Latence totale: 650ms]
```

Solution: Utiliser des événements asynchrones quand possible.

**Partage de base de données:** Chaque service doit avoir sa propre base.

### 4.6 Métriques clés

**Golden Signals:**

1. Latency - Temps de réponse
2. Traffic - Nombre de requêtes
3. Errors - Taux d'erreur
4. Saturation - Utilisation des ressources

```c#
public class InstrumentedOrderService
{
    private static readonly Counter<long> RequestCounter = 
        Meter.CreateCounter<long>("orders.requests");
    
    private static readonly Histogram<double> DurationHistogram = 
        Meter.CreateHistogram<double>("orders.duration");
    
    private static readonly Counter<long> ErrorCounter = 
        Meter.CreateCounter<long>("orders.errors");
    
    public async Task<Order> CreateOrderAsync(CreateOrderRequest request)
    {
        RequestCounter.Add(1);
        var stopwatch = Stopwatch.StartNew();
        
        try
        {
            var order = await ProcessOrderAsync(request);
            DurationHistogram.Record(stopwatch.Elapsed.TotalMilliseconds);
            return order;
        }
        catch (Exception ex)
        {
            ErrorCounter.Add(1);
            throw;
        }
    }
}
```



---

<!--
## LAB 5 — Sécurité et Observabilité (2h00)

### Objectif
Sécuriser l'architecture avec Keycloak et JWT, puis instrumenter avec OpenTelemetry pour visualiser les traces dans Jaeger.

---

### Partie 1 : Sécurité avec Keycloak (1h10)

#### Étape 1 — Setup de Keycloak <br>

**Action** : Démarrer Keycloak via Docker Compose.

1. Créer/modifier `docker-compose.yml` à la racine du projet :

```yaml
version: '3.8'

services:
  keycloak:
    image: quay.io/keycloak/keycloak:latest
    environment:
      KEYCLOAK_ADMIN: admin
      KEYCLOAK_ADMIN_PASSWORD: admin
    ports:
      - "8080:8080"
    command: start-dev
```

2. Démarrer Keycloak :

```bash
docker-compose up -d keycloak
```

3. Attendre 1-2 minutes que Keycloak démarre

**Test de validation** :
- Ouvrir `http://localhost:8080`
- Cliquer sur "Administration Console"
- Se connecter avec `admin` / `admin`

---

#### Étape 2 — Configuration du realm et des clients <br>

**Action** : Créer le realm "shopflow" et configurer les clients.

1. **Créer le realm** :
    - Dans la console admin, cliquer sur le menu déroulant en haut à gauche (actuellement "Master")
    - Cliquer sur "Create Realm"
    - Nom : `shopflow`
    - Cliquer "Create"

2. **Créer les clients** :

   **a) Client Gateway (confidential)** :
    - Aller dans "Clients" → "Create client"
    - Client ID : `shopflow-gateway`
    - Client Protocol : `openid-connect`
    - "Next"
    - Client authentication : `ON`
    - Authorization : `OFF`
    - "Next" → "Save"
    - Dans l'onglet "Credentials", copier le "Client secret"

   **b) Client Order Service (confidential)** :
    - Répéter le processus avec Client ID : `order-service`
    - Copier le Client secret

   **c) Client Product Service (confidential)** :
    - Répéter le processus avec Client ID : `product-service`
    - Copier le Client secret

   **d) Client Frontend (public)** :
    - Client ID : `shopflow-frontend`
    - Client authentication : `OFF` (client public)
    - Standard Flow : `ON`
    - Direct Access Grants : `ON`
    - Valid redirect URIs : `http://localhost:5000/*`
    - "Save"

3. **Créer les rôles** :
    - Sélectionner le client `shopflow-frontend`
    - Onglet "Roles" → "Create role"
    - Créer les rôles suivants :
        - `order:read`
        - `order:write`
        - `admin`

4. **Créer un utilisateur de test** :
    - Aller dans "Users" → "Add user"
    - Username : `testuser`
    - Email : `test@shopflow.com`
    - "Create"
    - Onglet "Credentials" → "Set password"
    - Password : `testpass`
    - Temporary : `OFF`
    - "Save"
    - Onglet "Role mapping" → "Assign role"
    - Filtrer par "shopflow-frontend"
    - Sélectionner `order:read` et `order:write`
    - "Assign"

**Validation** :
- L'utilisateur `testuser` doit avoir 2 rôles assignés
- Les 4 clients doivent être visibles dans la liste

---

#### Étape 3 — Sécurisation de l'API Gateway <br>

**Action** : Configurer l'authentification JWT sur le Gateway YARP.

1. Installer les packages dans `Gateway.Api` :

```bash
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
```

2. Dans `Gateway.Api/appsettings.json`, ajouter la configuration Keycloak :

```json
{
  "Keycloak": {
    "Authority": "http://localhost:8080/realms/shopflow",
    "Audience": "shopflow-gateway",
    "RequireHttpsMetadata": false
  }
}
```

3. Dans `Gateway.Api/Program.cs`, configurer l'authentification :

```c#
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.Authority = builder.Configuration["Keycloak:Authority"];
        options.Audience = builder.Configuration["Keycloak:Audience"];
        options.RequireHttpsMetadata = false;
        
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = false, // Keycloak n'utilise pas toujours audience
            ValidateLifetime = true
        };
    });

builder.Services.AddAuthorization();

// ...

app.UseAuthentication();
app.UseAuthorization();
```

4. Redémarrer le Gateway

**Test de validation** :

**Test 1 : Sans token (doit échouer)** :
```bash
curl -X GET http://localhost:5000/api/orders
# Réponse attendue : 401 Unauthorized
```

**Test 2 : Obtenir un token** :
```bash
curl -X POST "http://localhost:8080/realms/shopflow/protocol/openid-connect/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=password" \
  -d "client_id=shopflow-frontend" \
  -d "username=testuser" \
  -d "password=testpass"
```

Copier le `access_token` de la réponse.

**Test 3 : Avec token (doit réussir)** :
```bash
curl -X GET http://localhost:5000/api/orders \
  -H "Authorization: Bearer {VOTRE_TOKEN}"
# Réponse attendue : 200 OK
```

---

#### Étape 4 — Autorisation dans les services <br>

**Action** : Ajouter des policies d'autorisation basées sur les rôles dans le Order Service.

1. Dans `Order.Api/Program.cs`, configurer les policies :

```c#
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("CanReadOrders", policy =>
        policy.RequireClaim("realm_access", "order:read"));
    
    options.AddPolicy("CanWriteOrders", policy =>
        policy.RequireClaim("realm_access", "order:write"));
});
```

2. Dans `Order.Api/Controllers/OrdersController.cs`, appliquer les policies :

```c#
[HttpGet]
[Authorize(Policy = "CanReadOrders")]
public async Task<IActionResult> GetOrders()
{
    // ...
}

[HttpPost]
[Authorize(Policy = "CanWriteOrders")]
public async Task<IActionResult> CreateOrder([FromBody] CreateOrderRequest request)
{
    // ...
}
```

3. Redémarrer le Order Service

**Test de validation** :
- Créer un nouvel utilisateur dans Keycloak avec uniquement le rôle `order:read`
- Obtenir un token pour cet utilisateur
- Tester `GET /api/orders` : 200 OK
- Tester `POST /api/orders` : 403 Forbidden

---

#### Étape 5 — Service-to-service avec Client Credentials <br>

**Action** : Configurer le Order Service pour obtenir un token avant d'appeler le Product Service.

1. Installer le package dans `Order.Api` :

```bash
dotnet add package IdentityModel
```

2. Créer une classe `TokenService.cs` dans `Order.Api/Infrastructure` :

```c#
public class TokenService
{
    private readonly IHttpClientFactory _httpClientFactory;
    private readonly IConfiguration _configuration;
    private string? _cachedToken;
    private DateTime _tokenExpiration;

    public TokenService(IHttpClientFactory httpClientFactory, IConfiguration configuration)
    {
        _httpClientFactory = httpClientFactory;
        _configuration = configuration;
    }

    public async Task<string> GetTokenAsync()
    {
        if (!string.IsNullOrEmpty(_cachedToken) && DateTime.UtcNow < _tokenExpiration)
        {
            return _cachedToken;
        }

        var client = _httpClientFactory.CreateClient();
        var tokenResponse = await client.RequestClientCredentialsTokenAsync(
            new ClientCredentialsTokenRequest
            {
                Address = $"{_configuration["Keycloak:Authority"]}/protocol/openid-connect/token",
                ClientId = "order-service",
                ClientSecret = _configuration["Keycloak:ClientSecret"],
                Scope = "openid profile"
            });

        if (tokenResponse.IsError)
        {
            throw new Exception($"Token request failed: {tokenResponse.Error}");
        }

        _cachedToken = tokenResponse.AccessToken;
        _tokenExpiration = DateTime.UtcNow.AddSeconds(tokenResponse.ExpiresIn - 60);

        return _cachedToken!;
    }
}
```

3. Enregistrer le service dans `Program.cs` :

```c#
builder.Services.AddSingleton<TokenService>();
```

4. Modifier le client HTTP pour le Product Service :

```c#
builder.Services.AddHttpClient<IProductServiceClient, ProductServiceClient>()
    .AddHttpMessageHandler(sp =>
    {
        return new DelegatingHandler
        {
            InnerHandler = new HttpClientHandler(),
            SendAsync = async (request, cancellationToken) =>
            {
                var tokenService = sp.GetRequiredService<TokenService>();
                var token = await tokenService.GetTokenAsync();
                request.Headers.Authorization = new AuthenticationHeaderValue("Bearer", token);
                
                return await base.SendAsync(request, cancellationToken);
            }
        };
    })
    .AddStandardResilienceHandler();
```

**Test de validation** :
- Faire un appel `POST /api/orders`
- Vérifier dans les logs que le token est obtenu avant l'appel au Product Service
- Vérifier que le Product Service reçoit bien le header `Authorization`

---

### Partie 2 : Observabilité avec OpenTelemetry <br>

#### Étape 6 — Setup de Jaeger <br>

**Action** : Démarrer Jaeger pour collecter les traces.

1. Ajouter Jaeger au `docker-compose.yml` :

```yaml
  jaeger:
    image: jaegertracing/all-in-one:latest
    ports:
      - "16686:16686"  # UI
      - "4317:4317"    # OTLP gRPC
      - "4318:4318"    # OTLP HTTP
    environment:
      - COLLECTOR_OTLP_ENABLED=true
```

2. Redémarrer Docker Compose :

```bash
docker-compose up -d
```

**Test de validation** :
- Ouvrir `http://localhost:16686`
- L'interface Jaeger doit s'afficher

---

#### Étape 7 — Instrumentation OpenTelemetry <br>

**Action** : Ajouter OpenTelemetry à tous les services.

1. Installer les packages dans chaque service (Order.Api, Product.Api, Payment.Api, Gateway.Api) :

```bash
dotnet add package OpenTelemetry.Exporter.OpenTelemetryProtocol
dotnet add package OpenTelemetry.Extensions.Hosting
dotnet add package OpenTelemetry.Instrumentation.AspNetCore
dotnet add package OpenTelemetry.Instrumentation.Http
dotnet add package OpenTelemetry.Instrumentation.EntityFrameworkCore
```

2. Dans `Program.cs` de chaque service, configurer OpenTelemetry :

**Order.Api/Program.cs** :
```c#
builder.Services.AddOpenTelemetry()
    .WithTracing(tracing =>
    {
        tracing
            .AddAspNetCoreInstrumentation()
            .AddHttpClientInstrumentation()
            .AddEntityFrameworkCoreInstrumentation()
            .SetResourceBuilder(ResourceBuilder.CreateDefault()
                .AddService("order-service"))
            .AddOtlpExporter(options =>
            {
                options.Endpoint = new Uri("http://localhost:4317");
                options.Protocol = OtlpExportProtocol.Grpc;
            });
    });
```

**Product.Api/Program.cs** :
```c#
builder.Services.AddOpenTelemetry()
    .WithTracing(tracing =>
    {
        tracing
            .AddAspNetCoreInstrumentation()
            .AddHttpClientInstrumentation()
            .AddEntityFrameworkCoreInstrumentation()
            .SetResourceBuilder(ResourceBuilder.CreateDefault()
                .AddService("product-service"))
            .AddOtlpExporter(options =>
            {
                options.Endpoint = new Uri("http://localhost:4317");
            });
    });
```

**Payment.Api/Program.cs** :
```c#
builder.Services.AddOpenTelemetry()
    .WithTracing(tracing =>
    {
        tracing
            .AddAspNetCoreInstrumentation()
            .AddGrpcClientInstrumentation() // Pour gRPC
            .SetResourceBuilder(ResourceBuilder.CreateDefault()
                .AddService("payment-service"))
            .AddOtlpExporter(options =>
            {
                options.Endpoint = new Uri("http://localhost:4317");
            });
    });
```

**Gateway.Api/Program.cs** :
```c#
builder.Services.AddOpenTelemetry()
    .WithTracing(tracing =>
    {
        tracing
            .AddAspNetCoreInstrumentation()
            .AddHttpClientInstrumentation()
            .SetResourceBuilder(ResourceBuilder.CreateDefault()
                .AddService("gateway-service"))
            .AddOtlpExporter(options =>
            {
                options.Endpoint = new Uri("http://localhost:4317");
            });
    });
```

3. Redémarrer tous les services

**Important** : Chaque service doit avoir un `ServiceName` unique dans `AddService()`.

---

#### Étape 8 — Vérification end-to-end <br>

**Action** : Tester le flux complet et visualiser les traces dans Jaeger.

**Scénario de test complet** :

1. **S'authentifier** :
```bash
curl -X POST "http://localhost:8080/realms/shopflow/protocol/openid-connect/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=password" \
  -d "client_id=shopflow-frontend" \
  -d "username=testuser" \
  -d "password=testpass"
```

Copier le `access_token`.

2. **Créer une commande** :
```bash
curl -X POST "http://localhost:5000/api/orders" \
  -H "Authorization: Bearer {TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "productId": 1,
    "quantity": 2
  }'
```

3. **Visualiser dans Jaeger** :
    - Ouvrir `http://localhost:16686`
    - Dans "Service", sélectionner `gateway-service`
    - Cliquer "Find Traces"
    - Cliquer sur la trace la plus récente

**Ce que vous devriez observer** :

Une trace avec plusieurs spans :
- **gateway-service** : Réception de la requête, validation du token JWT
    - **order-service** : Traitement de la commande
        - **product-service** : Vérification du stock
        - **payment-service** : Traitement du paiement
    - **order-service** : Sauvegarde en base de données

4. **Analyser les durées** :
    - Cliquer sur chaque span pour voir sa durée
    - Identifier le service le plus lent
    - Observer les tags : `http.method`, `http.status_code`, etc.

---

### ✅ Validation finale du LAB 5

**Checklist Sécurité** :
- [ ] Keycloak est démarré et accessible
- [ ] Le realm "shopflow" est créé avec 4 clients
- [ ] L'utilisateur "testuser" a les rôles `order:read` et `order:write`
- [ ] Le Gateway valide les tokens JWT
- [ ] Les requêtes sans token retournent 401
- [ ] Les requêtes avec token valide passent
- [ ] Les policies d'autorisation fonctionnent (403 pour les rôles manquants)
- [ ] Le Order Service obtient un token via Client Credentials

**Checklist Observabilité** :
- [ ] Jaeger est démarré et accessible
- [ ] Tous les services exportent les traces vers Jaeger
- [ ] Chaque service a un `ServiceName` unique
- [ ] Les traces end-to-end sont visibles dans Jaeger
- [ ] Les spans montrent les appels inter-services
- [ ] Les durées sont mesurées correctement

---
-->


## Conclusion

La résilience, la sécurité et l'observabilité sont les piliers d'une architecture microservices en production.

**Principes clés:**

1. Résilience: Assumez que chaque appel peut échouer
2. Sécurité: Zero Trust - validez chaque requête
3. Observabilité: Instrumentez tout pour pouvoir debugger

L'application de ces principes transforme une architecture fragile en un système robuste capable de résister aux pannes,
de se protéger contre les attaques, et d'être maintenu efficacement.

### 🎯 Ce que vous avez appris

1. **Résilience** :
    - Patterns Retry, Circuit Breaker, Timeout, Fallback configurés
    - Protection contre les pannes transitoires
    - Dégradation gracieuse avec les fallbacks

2. **Sécurité** :
    - Authentification centralisée avec Keycloak
    - Validation JWT au niveau du Gateway
    - Autorisation par rôles dans les services
    - Communication service-to-service sécurisée

3. **Observabilité** :
    - Traces distribuées avec OpenTelemetry
    - Visualisation dans Jaeger
    - Identification des goulots d'étranglement
    - Health Checks pour le monitoring

### 🔍 Points d'attention

#### Résilience
- **Ordre des politiques** : Timeout → Retry → Circuit Breaker → Fallback
- **Jitter** : Évite le "thundering herd" sur les retries
- **Circuit Breaker** : Ne pas confondre "Open" (bloque) et "Closed" (normal)

#### Sécurité
- **Client Credentials** : Cacher le token jusqu'à expiration
- **Realm export** : Sauvegarder la config Keycloak pour la réutiliser
- **HTTPS** : En production, toujours utiliser HTTPS

#### Observabilité
- **ServiceName unique** : Essentiel pour distinguer les services dans Jaeger
- **Sampling** : En production, ne pas tracer 100% des requêtes (performance)
- **Corrélation ID** : Automatique avec OpenTelemetry

### Pour aller plus loin

- Documentation Polly : https://github.com/App-vNext/Polly
- Keycloak Administration : https://www.keycloak.org/docs/latest/server_admin/
- OpenTelemetry .NET : https://opentelemetry.io/docs/languages/net/
