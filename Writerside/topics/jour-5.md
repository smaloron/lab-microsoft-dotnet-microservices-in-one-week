# Jour 5 : Orchestration, Déploiement et Projet Intégré - Microservices .NET Core 9

## Objectif de la journée

Assembler, orchestrer et déployer l'architecture complète du projet ShopFlow avec Docker Compose et .NET Aspire. Le lab
final teste le flux complet end-to-end.

## 1. Docker Compose - Orchestration Locale

### 1.1 Fondamentaux Docker

#### Images, Containers, Volumes et Networks

**Analogie :** Une image est comme une recette de cuisine (template), un container est le plat préparé (instance en
cours d'exécution).

```docker
# Dockerfile multi-stage optimisé
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src
COPY ["OrderService.csproj", "./"]
RUN dotnet restore
COPY . .
RUN dotnet publish -c Release -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS final
WORKDIR /app
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "OrderService.dll"]
```

**Les 4 concepts clés :**

- **Image** : Template immuable (construite depuis un Dockerfile)
- **Container** : Instance isolée d'une image
- **Volume** : Persistance des données (databases)
- **Network** : Communication entre containers par nom

```mermaid
graph LR
    subgraph "shopflow-net Network"
        A[Order Service] -->|HTTP| B[Payment Service]
        A -->|HTTP| C[Product Service]
        B -->|RabbitMQ| D[Message Broker]
    end
```

### 1.2 Introduction à Docker Compose

**Analogie :** Docker Compose est un chef d'orchestre qui coordonne tous les musiciens (services) avec une seule
partition (fichier YAML).

**Avantages :**

- Déclaratif : décrivez l'état souhaité
- Reproductible : fonctionne sur toutes les machines
- Simple : une commande pour tout démarrer

```yaml
version: '3.8'

services:
  order-service:
    build: ./src/OrderService
    ports:
      - "8080:8080"
    environment:
      - ConnectionStrings__Default=Server=order-db;...
    depends_on:
      order-db:
        condition: service_healthy
    networks:
      - shopflow-net

networks:
  shopflow-net:

volumes:
  order-db-data:
```

### 1.3 Infrastructure ShopFlow

```yaml
services:
  # Message Broker
  rabbitmq:
    image: rabbitmq:3-management
    ports:
      - "5672:5672"
      - "15672:15672"
    healthcheck:
      test: [ "CMD", "rabbitmqctl", "status" ]
      interval: 10s
    networks:
      - shopflow-net

  # Identity Provider
  keycloak:
    image: quay.io/keycloak/keycloak:latest
    ports:
      - "8080:8080"
    environment:
      KEYCLOAK_ADMIN: admin
      KEYCLOAK_ADMIN_PASSWORD: admin
    command: start-dev --import-realm
    volumes:
      - ./keycloak/realm-export.json:/opt/keycloak/data/import/realm.json

  # Distributed Tracing
  jaeger:
    image: jaegertracing/all-in-one:latest
    ports:
      - "16686:16686"  # UI
      - "4317:4317"    # OTLP gRPC
```

```mermaid
graph TD
    subgraph Infrastructure
        A[RabbitMQ<br/>Messaging]
        B[Keycloak<br/>Auth]
        C[Jaeger<br/>Tracing]
    end

    subgraph Databases
        D[Order DB<br/>SQL Server]
        E[Product DB<br/>PostgreSQL]
        F[Payment DB<br/>SQL Server]
    end
```

### 1.4 Microservices Configuration

```yaml
services:
  gateway:
    build: ./src/Gateway
    ports:
      - "3000:8080"
    environment:
      - Keycloak__Authority=http://keycloak:8080/realms/shopflow
      - ReverseProxy__Clusters__order-cluster__Destinations__default__Address=http://order-service:8080
    depends_on:
      keycloak:
        condition: service_healthy

  order-service:
    build: ./src/OrderService
    environment:
      - ConnectionStrings__Default=Server=order-db;Database=Orders;User Id=sa;Password=Pass123!;TrustServerCertificate=True
      - RabbitMq__Host=rabbitmq
      - Refit__ProductServiceUrl=http://product-service:8080
    depends_on:
      rabbitmq:
        condition: service_healthy
      order-db:
        condition: service_healthy
```

```mermaid
graph TB
    Client[Client] --> Gateway[Gateway<br/>YARP]
    Gateway --> OS[Order Service]
    Gateway --> PS[Product Service]
    Gateway --> PayS[Payment Service]
    OS --> ODB[(Order DB)]
    PS --> PDB[(Product DB)]
    PayS --> PayDB[(Payment DB)]
    OS -->|Events| RMQ[RabbitMQ]
    PayS -->|Events| RMQ
```

### 1.5 Depends_on et Healthchecks

**Problème :** `depends_on` démarre les containers dans l'ordre mais ne garantit pas que le service est prêt.

**Solution :** Combiner avec `healthcheck` et `condition: service_healthy`

```yaml
services:
  order-db:
    image: mcr.microsoft.com/mssql/server:2022-latest
    healthcheck:
      test: /opt/mssql-tools/bin/sqlcmd -S localhost -U sa -P "Pass123!" -Q "SELECT 1"
      interval: 10s
      timeout: 3s
      retries: 10
      start_period: 60s

  order-service:
    depends_on:
      order-db:
        condition: service_healthy  # Attend que le healthcheck soit OK
```

```mermaid
sequenceDiagram
    participant DC as Docker Compose
    participant DB as Order DB
    participant HC as Healthcheck
    participant OS as Order Service
    DC ->> DB: Start Container
    loop Every 10s
        DC ->> HC: Execute Test
        HC ->> DB: SELECT 1
        DB -->> HC: OK
    end
    HC -->> DC: Status: Healthy
    DC ->> OS: Start Container
```

### 1.6 Commandes Essentielles

```bash
# Démarrer (build si nécessaire)
docker compose up --build

# Démarrer en arrière-plan
docker compose up -d

# Voir les logs
docker compose logs -f order-service

# Arrêter et supprimer
docker compose down

# Arrêter et supprimer les volumes
docker compose down -v

# Voir les services en cours
docker compose ps
```

## 2. .NET Aspire - Orchestration pour Développeurs

### 2.1 Pourquoi Aspire ?

**Analogie :** Docker Compose lit une partition (YAML), Aspire compose la musique en code C# avec IntelliSense.

**Avantages Aspire :**

- Configuration type-safe en C#
- Service Discovery automatique
- Dashboard intégré
- Observabilité built-in
- Expérience développeur optimale

```mermaid
graph TD
    subgraph "Docker Compose"
        A[YAML<br/>Static Config]
    end

    subgraph ".NET Aspire"
        B[C# Code<br/>Type-Safe]
        C[Auto Discovery]
        D[Dashboard UI]
        E[Built-in Observability]
    end
```

### 2.2 Architecture Aspire

```mermaid
graph TB
    AppHost[AppHost<br/>Orchestrator] --> ServiceDefaults[ServiceDefaults<br/>Config Commune]
    AppHost --> Services[Microservices]
    ServiceDefaults --> Services
    AppHost --> Infra[Infrastructure]
```

### 2.3 Configuration AppHost

```c#
var builder = DistributedApplication.CreateBuilder(args);

// Infrastructure
var rabbitmq = builder.AddRabbitMQ("rabbitmq")
    .WithManagementPlugin()
    .WithDataVolume();

var keycloak = builder.AddKeycloak("keycloak", port: 8080)
    .WithEnvironment("KEYCLOAK_ADMIN", "admin");

var jaeger = builder.AddContainer("jaeger", "jaegertracing/all-in-one", "latest")
    .WithHttpEndpoint(port: 16686, name: "ui");

// Databases
var orderDb = builder.AddSqlServer("sql", password: "Pass123!")
    .AddDatabase("order-db", "Orders");

var productDb = builder.AddPostgres("postgres")
    .AddDatabase("product-db", "products");

// Microservices avec références automatiques
var productService = builder.AddProject<Projects.ProductService>("product-service")
    .WithReference(productDb);

var orderService = builder.AddProject<Projects.OrderService>("order-service")
    .WithReference(rabbitmq)
    .WithReference(orderDb)
    .WithReference(productService);  // Service Discovery !

var gateway = builder.AddProject<Projects.Gateway>("gateway")
    .WithReference(orderService)
    .WithReference(productService)
    .WithHttpsEndpoint(port: 3000);

builder.Build().Run();
```

### 2.4 ServiceDefaults - Configuration Commune

```c#
public static class Extensions
{
    public static IHostApplicationBuilder AddServiceDefaults(this IHostApplicationBuilder builder)
    {
        builder.ConfigureOpenTelemetry();
        builder.AddDefaultHealthChecks();
        
        builder.Services.AddServiceDiscovery();
        builder.Services.ConfigureHttpClientDefaults(http =>
        {
            http.AddServiceDiscovery();
            http.AddStandardResilienceHandler();
        });

        return builder;
    }

    public static IHostApplicationBuilder ConfigureOpenTelemetry(this IHostApplicationBuilder builder)
    {
        builder.Services.AddOpenTelemetry()
            .WithMetrics(m => m.AddAspNetCoreInstrumentation().AddHttpClientInstrumentation())
            .WithTracing(t => t.AddAspNetCoreInstrumentation().AddHttpClientInstrumentation());

        return builder;
    }
}
```

### 2.5 Service Discovery Automatique

**Analogie :** Annuaire téléphonique automatique - cherchez par nom, pas par IP:Port.

```c#
// Sans Aspire - adresse codée en dur
builder.Services.AddRefitClient<IProductServiceClient>()
    .ConfigureHttpClient(c => c.BaseAddress = new Uri("http://localhost:5001"));

// Avec Aspire - résolution automatique
builder.Services.AddRefitClient<IProductServiceClient>()
    .ConfigureHttpClient(c => c.BaseAddress = new Uri("https+http://product-service"));
```

```mermaid
sequenceDiagram
    participant OS as Order Service
    participant SD as Service Discovery
    participant PS as Product Service
    OS ->> SD: Resolve "product-service"
    SD -->> OS: http://localhost:5001
    OS ->> PS: GET /api/products/123
```

### 2.6 Dashboard Aspire

Le Dashboard s'ouvre automatiquement à http://localhost:15888 avec :

- **Resources** : État de tous les services
- **Console Logs** : Logs temps réel
- **Structured Logs** : Filtrage avancé
- **Traces** : Traces distribuées
- **Metrics** : CPU, mémoire, requêtes

## 3. Best Practices et Architecture

### 3.1 Architecture Complète ShopFlow

```mermaid
graph TB
    Client[Client] -->|HTTPS| Gateway[API Gateway]
    Gateway --> OS[Order Service<br/>CQRS + DDD]
    Gateway --> PS[Product Service]
    Gateway --> PayS[Payment Service]
    OS --> ODB[(Order DB)]
    PS --> PDB[(Product DB)]
    PayS --> PayDB[(Payment DB)]
    OS -->|Events| RMQ[RabbitMQ]
    PayS -->|Events| RMQ
    NS[Notification Service] -->|Subscribe| RMQ
    Gateway -. Auth .-> KC[Keycloak]
    OS -. Traces .-> JG[Jaeger]
```

### 3.2 Patterns Clés

#### CQRS

```c#
// Command - Modifie l'état
public record CreateOrderCommand(Guid CustomerId, List<OrderItemDto> Items) : IRequest<Guid>;

// Query - Lit sans modifier
public record GetOrderQuery(Guid OrderId) : IRequest<OrderDto>;
```

#### Saga Pattern

```c#
public class OrderSaga : MassTransitStateMachine<OrderSagaState>
{
    public State PaymentPending { get; private set; }
    public State Completed { get; private set; }

    public OrderSaga()
    {
        Initially(
            When(OrderPlaced)
                .TransitionTo(PaymentPending)
                .Publish(context => new PaymentRequested(context.Saga.OrderId))
        );

        During(PaymentPending,
            When(PaymentCompleted).TransitionTo(Completed),
            When(PaymentFailed).TransitionTo(Cancelled)
        );
    }
}
```

```mermaid
stateDiagram-v2
    [*] --> PaymentPending: OrderPlaced
    PaymentPending --> Completed: PaymentCompleted
    PaymentPending --> Cancelled: PaymentFailed
```

### 3.3 Résilience avec Polly

```c#
// Circuit Breaker
builder.Services.AddHttpClient<IProductServiceClient>()
    .AddPolicyHandler(Policy
        .Handle<HttpRequestException>()
        .CircuitBreakerAsync(3, TimeSpan.FromSeconds(30)));

// Retry avec backoff exponentiel
builder.Services.AddHttpClient<IProductServiceClient>()
    .AddPolicyHandler(Policy
        .Handle<HttpRequestException>()
        .WaitAndRetryAsync(3, attempt => TimeSpan.FromSeconds(Math.Pow(2, attempt))));
```

### 3.4 Sécurité JWT

```mermaid
sequenceDiagram
    User ->> Keycloak: POST /token
    Keycloak -->> User: JWT Token
    User ->> Gateway: Request + Bearer Token
    Gateway ->> Keycloak: Validate Token
    Keycloak -->> Gateway: Valid + Claims
    Gateway ->> Service: Forward + Claims
```

```c#
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.Authority = "http://keycloak:8080/realms/shopflow";
        options.Audience = "shopflow-api";
    });
```

### 3.5 Observabilité

```c#
builder.Services.AddOpenTelemetry()
    .WithTracing(t => t
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddSqlClientInstrumentation()
        .AddOtlpExporter(o => o.Endpoint = new Uri("http://jaeger:4317")));
```


## Synthèse finale

Vous avez construit une architecture microservices complète avec :

- Gateway YARP avec auth JWT
- Services avec DDD + CQRS
- Communication sync (Refit) et async (MassTransit)
- Saga Pattern pour les transactions distribuées
- Résilience avec Polly
- Observabilité avec OpenTelemetry/Jaeger
- Orchestration Docker Compose + .NET Aspire

**Ressources pour aller plus loin :**

| Sujet              | Ressource                                       |
|--------------------|-------------------------------------------------|
| DDD                | "Domain-Driven Design" - Eric Evans             |
| Clean Architecture | "Clean Architecture" - Robert C. Martin         |
| Microservices      | "Designing Distributed Systems" - Brendan Burns |
| MassTransit        | masstransit.io                                  |
| .NET Aspire        | learn.microsoft.com/aspire                      |
| Polly              | github.com/App-vNext/Polly                      |

N'oubliez pas : les microservices sont un outil, pas une fin. Utilisez-les quand ils apportent une vraie valeur !