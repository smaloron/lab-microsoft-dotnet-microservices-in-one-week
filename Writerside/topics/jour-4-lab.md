# LAB 4 - Résilience avec Polly

## Guide Détaillé et Commenté

## Introduction : Pourquoi la Résilience ?

### Le Défi des Architectures Distribuées

Dans une architecture de microservices distribuée comme ShopFlow, les défaillances ne sont pas des exceptions rares,
mais des événements normaux et prévisibles. Un service peut être temporairement indisponible pour de nombreuses
raisons :

- **Surcharge temporaire du service** : Trop de requêtes simultanées peuvent saturer les ressources (CPU, mémoire,
  connexions base de données)
- **Problèmes réseau transitoires** : Latence élevée, paquets perdus, connexions interrompues
- **Déploiement ou redémarrage** : Lors de mises à jour, un service peut être brièvement indisponible
- **Défaillance matérielle** : Pannes de serveurs, disques, switches réseau
- **Erreurs logicielles** : Bugs non anticipés, fuites mémoire, deadlocks

### Qu'est-ce que la Résilience ?

La résilience consiste à concevoir un système capable de survivre à ces défaillances sans impacter l'expérience
utilisateur. Au lieu de propager l'erreur à travers toute l'architecture (effet domino), nous implémentons des
stratégies qui permettent au système de :

- **Se rétablir automatiquement** : Retenter les opérations qui ont échoué de manière transitoire
- **Se dégrader gracieusement** : Continuer à fonctionner avec des fonctionnalités réduites
- **Protéger les services affaiblis** : Éviter de surcharger un service déjà en difficulté
- **Fournir des alternatives** : Utiliser des données en cache ou des valeurs par défaut

### Analogie du Monde Réel

Imaginez un système de distribution d'eau :

- **Sans résilience** : Si une canalisation principale est bouchée, toute la ville n'a plus d'eau
- **Avec résilience** : Des canalisations alternatives existent (Retry), des vannes automatiques isolent les sections
  défectueuses (Circuit Breaker), des châteaux d'eau fournissent une réserve temporaire (Fallback)

---

## Les Patterns de Résilience

Polly et les extensions de résilience de .NET 8+ nous offrent plusieurs patterns complémentaires. Chacun répond à un
type spécifique de défaillance.

### Vue d'Ensemble des Patterns

| Pattern             | Problème Résolu                                              | Quand l'Utiliser                                           |
|---------------------|--------------------------------------------------------------|------------------------------------------------------------|
| **Timeout**         | Opérations qui prennent trop de temps                        | Requêtes qui ne répondent plus, services lents             |
| **Retry**           | Échecs transitoires qui peuvent réussir en réessayant        | Erreurs réseau temporaires, surcharge momentanée           |
| **Circuit Breaker** | Cascades d'échecs qui surchargent un service déjà défaillant | Service complètement indisponible pendant une période      |
| **Fallback**        | Absence de données suite à un échec                          | Besoin de continuer avec des données dégradées ou en cache |

### L'Ordre est Crucial

Ces patterns doivent être combinés dans le bon ordre pour être efficaces. L'ordre recommandé (du plus interne au plus
externe) est :

1. **Timeout** (plus interne) - Délimite chaque tentative individuelle
2. **Retry** - Effectue plusieurs tentatives en cas d'échec
3. **Circuit Breaker** - Évite de surcharger un service déjà défaillant
4. **Fallback** (plus externe) - Fournit une alternative si tout le reste échoue

**Pourquoi cet ordre ?**

Pensez à des poupées russes imbriquées :

- Le **Timeout** est la poupée la plus petite : il surveille chaque appel HTTP individuel
- Le **Retry** entoure le Timeout : si un appel timeout, il peut en lancer un nouveau
- Le **Circuit Breaker** entoure le Retry : il observe toutes les tentatives et décide de bloquer si trop d'échecs
- Le **Fallback** est la poupée la plus grande : si tout échoue (même avec le Circuit Breaker), il fournit une
  alternative

---

## Étape 1 : Installation des Packages NuGet



### Objectif

Installer les packages Microsoft nécessaires pour implémenter la résilience dans les services OrderService et ProductService.
Ces packages font partie des extensions de résilience de .NET 8+ qui intègrent Polly de manière native.

### Contexte Théorique

**Microsoft.Extensions.Http.Resilience**

Ce package est une extension qui intègre Polly directement avec HttpClient. Il permet de configurer des pipelines de
résilience de manière déclarative via l'injection de dépendances. Au lieu de wrapper manuellement chaque appel HTTP avec
du code Polly, vous configurez les policies une fois au démarrage de l'application.

**Microsoft.Extensions.Resilience**

Ce package fournit les abstractions et les stratégies de base utilisées par l'extension HTTP. Il contient les classes
comme `RetryStrategyOptions`, `CircuitBreakerStrategyOptions`, etc.

**Pourquoi ces packages ?**

Avant .NET 8, il fallait utiliser directement la bibliothèque Polly et écrire beaucoup de code répétitif. Avec ces
extensions, Microsoft a standardisé l'intégration de la résilience dans les applications .NET modernes.

### Instructions Détaillées

#### 1. Ouvrir un terminal et naviguer vers le dossier OrderService

```bash
cd /chemin/vers/votre/projet/OrderService
```

Remplacez `/chemin/vers/votre/projet/` par le chemin réel de votre projet ShopFlow.

#### 2. Installer les deux packages NuGet

```bash
dotnet add package Microsoft.Extensions.Http.Resilience
```

Cette commande :

- Télécharge le package depuis NuGet.org
- Ajoute une référence dans le fichier OrderService.csproj
- Restaure les dépendances transitives nécessaires

Puis :

```bash
dotnet add package Microsoft.Extensions.Resilience
```

**Note** : L'ordre d'installation n'a pas d'importance, car les deux packages peuvent être installés indépendamment.

#### 3. Répéter exactement les mêmes étapes pour ProductService

```bash
cd ../ProductService
dotnet add package Microsoft.Extensions.Http.Resilience
dotnet add package Microsoft.Extensions.Resilience
```

**Pourquoi installer sur plusieurs projets ?**

Chaque projet qui fait des appels HTTP sortants et souhaite bénéficier de la résilience doit avoir ces packages. Dans
notre architecture :

- **OrderService** appelle ProductService et PaymentService (a besoin de résilience)
- **ProductService** pourrait appeler d'autres services externes (a besoin de résilience)
- **PaymentService** n'appelle pas d'autres services (n'a pas besoin de ces packages pour l'instant)

### Vérification

#### Ouvrir les fichiers .csproj

Ouvrez `OrderService/OrderService.csproj` et `ProductService/ProductService.csproj` dans votre éditeur de code.

Vous devriez voir les nouvelles références dans une balise `<ItemGroup>` :

```xml

<ItemGroup>
    <PackageReference Include="Microsoft.Extensions.Http.Resilience" Version="8.x.x"/>
    <PackageReference Include="Microsoft.Extensions.Resilience" Version="8.x.x"/>
    <!-- Autres packages existants -->
</ItemGroup>
```

**Note sur les versions** : Les numéros de version exacts peuvent varier selon la version de .NET que vous utilisez.
L'important est que les packages soient présents. Si vous utilisez .NET 8, vous devriez avoir des versions 8.x.x. Si
vous utilisez .NET 9, des versions 9.x.x.

#### Vérifier la restauration des packages

```bash
dotnet restore
```

Cette commande force la restauration de tous les packages. Si tout est correctement installé, vous verrez :

```
Restore completed in XX ms for /chemin/vers/OrderService/OrderService.csproj.
```

Sans erreurs.

### Dépannage

**Erreur "Package not found"**

Si vous obtenez une erreur indiquant que le package n'est pas trouvé :

1. Vérifiez votre connexion Internet
2. Vérifiez que vous avez accès à NuGet.org
3. Essayez `dotnet nuget locals all --clear` pour effacer le cache NuGet

**Erreur de version incompatible**

Si vous obtenez une erreur de compatibilité :

1. Vérifiez la version de .NET dans votre fichier .csproj (`<TargetFramework>net8.0</TargetFramework>`)
2. Ces packages nécessitent .NET 8.0 minimum

---

## Étape 2 : Configuration du Pipeline Standard



### Objectif

Configurer un pipeline de résilience standard pour les appels HTTP vers le Product Service. Ce pipeline utilisera les
valeurs par défaut de Microsoft, qui conviennent pour la plupart des scénarios.

### Contexte Théorique

#### Qu'est-ce qu'un Pipeline de Résilience ?

Un pipeline de résilience est une chaîne de patterns appliqués séquentiellement à chaque requête HTTP. Imaginez une
série de filtres que la requête traverse :

```
Requête HTTP → Fallback → Circuit Breaker → Retry → Timeout → Service distant
                  ↓            ↓              ↓        ↓            ↓
Réponse HTTP ← Fallback ← Circuit Breaker ← Retry ← Timeout ← Service distant
```

#### Le Pipeline Standard

Le pipeline standard (`AddStandardResilienceHandler`) est une configuration pré-définie par Microsoft qui inclut :

1. **Timeout de 30 secondes** par requête individuelle
    - Si le service ne répond pas dans les 30 secondes, la requête est annulée

2. **3 tentatives de retry** avec backoff exponentiel
    - Première tentative : immédiate
    - Retry 1 : attend ~1 seconde puis réessaie
    - Retry 2 : attend ~2 secondes puis réessaie
    - Retry 3 : attend ~4 secondes puis réessaie

3. **Circuit Breaker** avec seuil de 50%
    - S'ouvre si 50% des requêtes échouent sur une fenêtre de 10 secondes
    - Reste ouvert pendant 30 secondes avant de retenter

4. **Rate Limiting** (limitation du débit)
    - Évite de surcharger le service distant avec trop de requêtes simultanées

#### Quand Utiliser le Pipeline Standard ?

Le pipeline standard est adapté pour :

- Services REST standards avec une disponibilité raisonnable (99% uptime)
- Services internes de votre organisation
- Services sans contraintes de latence strictes
- Prototypage et développement initial

**Ne pas utiliser le pipeline standard pour** :

- Services de paiement (besoin de fail-fast)
- Services externes avec SLA stricts
- Services critiques nécessitant des paramètres très spécifiques

### Instructions Détaillées

#### 1. Ouvrir le fichier OrderService/Program.cs

Ce fichier contient la configuration de démarrage de votre application. C'est ici que nous enregistrons les services
avec l'injection de dépendances.

#### 2. Localiser l'enregistrement du client HTTP pour Product Service

Cherchez une section qui ressemble à ceci :

```c#
// Configuration actuelle (sans résilience)
builder.Services.AddHttpClient<IProductServiceClient, ProductServiceClient>(
    client => {
        client.BaseAddress = new Uri("http://localhost:5002");
    });
```

**Explication de ce code** :

- `AddHttpClient<TInterface, TImplementation>()` : Enregistre un client HTTP typé
    - `TInterface` : L'interface du service (permet l'abstraction)
    - `TImplementation` : La classe concrète qui implémente l'interface

- `client.BaseAddress` : Définit l'URL de base du service distant
    - Toutes les requêtes seront préfixées par cette URL
    - Exemple : Si BaseAddress = "http://localhost:5002" et que vous appelez client.GetAsync("/api/products/1"), l'URL
      complète sera "http://localhost:5002/api/products/1"

#### 3. Ajouter l'appel à AddStandardResilienceHandler()

Modifiez le code pour ajouter le handler de résilience à la fin de la chaîne :

```c#
// Configuration avec résilience standard
builder.Services.AddHttpClient<IProductServiceClient, ProductServiceClient>(
    client => {
        // Configuration de base du client HTTP
        client.BaseAddress = new Uri("http://localhost:5002");
        
        // Timeout global pour l'ensemble de la requête (optionnel)
        // Note : le pipeline de résilience a son propre timeout
        client.Timeout = TimeSpan.FromMinutes(2);
    })
    .AddStandardResilienceHandler();  // <-- AJOUT DE LA RÉSILIENCE STANDARD
```

**Ce que fait AddStandardResilienceHandler() en interne** :

```c#
// Approximation de ce que fait la méthode en interne
// (vous n'avez pas besoin d'écrire ce code, c'est juste pour comprendre)
.AddResilienceHandler("standard-pipeline", pipeline => 
{
    pipeline.AddTimeout(TimeSpan.FromSeconds(30));
    
    pipeline.AddRetry(new RetryStrategyOptions 
    {
        MaxRetryAttempts = 3,
        Delay = TimeSpan.FromSeconds(1),
        BackoffType = DelayBackoffType.Exponential,
        UseJitter = true
    });
    
    pipeline.AddCircuitBreaker(new CircuitBreakerStrategyOptions 
    {
        FailureRatio = 0.5,
        SamplingDuration = TimeSpan.FromSeconds(10),
        MinimumThroughput = 10,
        BreakDuration = TimeSpan.FromSeconds(30)
    });
    
    // + Rate Limiting
});
```

#### 4. Sauvegarder le fichier Program.cs

Assurez-vous de sauvegarder toutes les modifications.

#### 5. Reconstruire et redémarrer le Order Service

```bash
# Dans le dossier OrderService
dotnet build
```

Vérifiez qu'il n'y a pas d'erreurs de compilation. Puis :

```bash
dotnet run
```

Le service devrait démarrer normalement. Vous devriez voir dans les logs :

```
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: http://localhost:5001
info: Microsoft.Hosting.Lifetime[0]
      Application started. Press Ctrl+C to shut down.
```

### Test de Validation

Nous allons maintenant tester que le pipeline fonctionne correctement en simulant une panne du Product Service.

#### Test 1 : Arrêter le Product Service

**Étape par étape** :

1. **Si le Product Service est en cours d'exécution, l'arrêter**
    - Trouvez le terminal où ProductService est en cours d'exécution
    - Appuyez sur `Ctrl+C` pour arrêter le service
    - Vous devriez voir : "Application is shutting down..."

2. **Ouvrir Swagger UI du Order Service**
    - Dans votre navigateur, naviguez vers : `http://localhost:5001/swagger`
    - Vous devriez voir l'interface Swagger avec tous les endpoints disponibles

3. **Exécuter une requête POST /api/orders**
    - Cliquez sur l'endpoint `POST /api/orders`
    - Cliquez sur "Try it out"
    - Entrez un payload valide, par exemple :

```json
{
  "productId": 1,
  "quantity": 2,
  "customerEmail": "test@example.com"
}
```

- Cliquez sur "Execute"

4. **Observer le comportement**

**Comportement Attendu** :

Dans l'interface Swagger :

- La requête prend environ **30 secondes** avant de retourner une réponse
- Vous verrez une barre de chargement ou un spinner pendant ce temps
- Après 30 secondes, vous recevrez une erreur (probablement 500 Internal Server Error ou 503 Service Unavailable)

Dans les logs du Order Service (dans le terminal) :

```
warn: System.Net.Http.HttpClient.ProductServiceClient[100]
      HTTP GET http://localhost:5002/api/products/1 request failed after 30000ms
      
info: Polly[0]
      Retry attempt 1 after TimeoutRejectedException
      
warn: System.Net.Http.HttpClient.ProductServiceClient[100]
      HTTP GET http://localhost:5002/api/products/1 request failed after 30000ms
      
info: Polly[0]
      Retry attempt 2 after TimeoutRejectedException
      
warn: System.Net.Http.HttpClient.ProductServiceClient[100]
      HTTP GET http://localhost:5002/api/products/1 request failed after 30000ms
      
info: Polly[0]
      Retry attempt 3 after TimeoutRejectedException
      
error: OrderService.Controllers.OrdersController[0]
      Failed to create order: Unable to connect to Product Service after 3 retries
```

**Ce qui se passe en détail** :

1. **Première tentative** (0-30s)
    - Le Order Service tente d'appeler le Product Service
    - Aucune réponse n'est reçue
    - Après 30 secondes, le Timeout intervient et annule la requête
    - Le Retry observe l'échec

2. **Retry 1** (30-31s puis 31-61s)
    - Le Retry attend ~1 seconde (avec jitter)
    - Il lance une deuxième tentative
    - Nouveau timeout après 30 secondes

3. **Retry 2** (61-63s puis 63-93s)
    - Le Retry attend ~2 secondes (backoff exponentiel)
    - Il lance une troisième tentative
    - Nouveau timeout après 30 secondes

4. **Retry 3** (93-97s puis 97-127s)
    - Le Retry attend ~4 secondes
    - Il lance une quatrième tentative (la dernière)
    - Nouveau timeout après 30 secondes

5. **Échec final** (après ~127 secondes)
    - Toutes les tentatives ont échoué
    - L'erreur est propagée au contrôleur
    - Le contrôleur retourne une erreur 500 au client

**Durée totale** : Environ 127 secondes (4 timeouts de 30s + délais entre retries)

#### Test 2 : Redémarrer le Product Service Pendant les Retries

Ce test démontre la capacité du système à se rétablir automatiquement.

**Étape par étape** :

1. **Lancer une nouvelle requête POST /api/orders**
    - Même procédure que le Test 1

2. **Pendant que la requête est en cours**
    - Observez les logs du Order Service
    - Vous verrez les retries commencer

3. **Redémarrer rapidement le Product Service**
    - Dans un nouveau terminal, naviguez vers ProductService
    - Exécutez : `dotnet run`
    - Attendez que le service démarre (quelques secondes)

4. **Observer le résultat**

**Comportement Attendu** :

Si le Product Service redémarre assez rapidement (pendant l'une des 4 tentatives), vous verrez :

Dans les logs du Order Service :

```
warn: System.Net.Http.HttpClient.ProductServiceClient[100]
      HTTP GET http://localhost:5002/api/products/1 request failed after 30000ms
      
info: Polly[0]
      Retry attempt 1 after TimeoutRejectedException
      
info: System.Net.Http.HttpClient.ProductServiceClient[100]
      HTTP GET http://localhost:5002/api/products/1 succeeded in 234ms
      
info: OrderService.Controllers.OrdersController[0]
      Order created successfully with ID: 12345
```

Dans Swagger :

- La requête finit par retourner un succès (200 OK)
- La commande est créée avec succès

**Ce que cela démontre** :

Le système est capable de se rétablir automatiquement sans intervention humaine. L'utilisateur n'a pas besoin de
relancer manuellement sa commande - le Retry s'en est chargé.

### Points Importants à Retenir

1. **Durée des requêtes** : Pendant ce test, chaque requête prend beaucoup de temps (jusqu'à 127 secondes avec 4
   timeouts de 30 secondes). C'est normal pour cette étape, mais ce n'est pas optimal.

2. **Impact sur l'expérience utilisateur** : Un utilisateur ne devrait pas attendre 2 minutes pour une erreur. Nous
   verrons comment optimiser cela avec des pipelines personnalisés dans l'étape suivante.

3. **Consommation de ressources** : Chaque retry consomme des ressources (threads, connexions). Le pipeline standard
   limite cela, mais pour des services critiques, nous voulons plus de contrôle.

4. **Le Circuit Breaker n'est pas encore activé** : Il faut plusieurs échecs consécutifs pour que le Circuit Breaker
   s'ouvre. Nous verrons cela dans l'étape 3.

---

## Étape 3 : Pipeline Personnalisé pour Payment Service



### Objectif

Créer un pipeline de résilience personnalisé avec des valeurs adaptées spécifiquement au Payment Service. Les services
de paiement ont des caractéristiques particulières qui nécessitent un tuning fin.

### Contexte Théorique

#### Pourquoi un Pipeline Personnalisé ?

Le pipeline standard est un bon point de départ, mais il n'est pas adapté à tous les services. Les services de paiement
ont des exigences spécifiques :

**Caractéristiques des Services de Paiement** :

1. **Latence faible requise**
    - L'utilisateur attend une confirmation rapide de son paiement
    - Chaque seconde d'attente augmente le taux d'abandon du panier
    - Objectif : réponse en moins de 5 secondes dans 95% des cas

2. **Échecs fréquents, mais normaux**
    - Validations bancaires qui échouent (carte expirée, fonds insuffisants)
    - Limites de débit imposées par les processeurs de paiement
    - Ce sont des échecs "métier", pas des échecs techniques

3. **Besoin de fail-fast**
    - Si le service de paiement est complètement mort, il vaut mieux échouer rapidement
    - Mieux vaut dire "Paiement indisponible, réessayez dans 5 minutes" qu'attendre 2 minutes pour une erreur
    - Permet à l'utilisateur de choisir un autre moyen de paiement

4. **Risque élevé en cas de surcharge**
    - Transactions perdues = argent perdu
    - Transactions dupliquées = remboursements coûteux et insatisfaction client
    - Le Circuit Breaker est crucial pour protéger ce service

#### Configuration Optimale pour Payment Service

Pour ces raisons, nous allons configurer :

- **Timeout court (5 secondes)** au lieu de 30
    - Si un paiement prend plus de 5 secondes, c'est probablement un problème
    - Fail-fast pour donner rapidement un feedback à l'utilisateur

- **Retry rapide avec jitter**
    - 3 tentatives maximum
    - Backoff exponentiel : 1s, 2s, 4s
    - Jitter pour éviter les thundering herds (expliqué plus bas)

- **Circuit Breaker plus sensible**
    - S'ouvre après seulement 5 requêtes (au lieu de 10)
    - Protège rapidement le service en difficulté
    - BreakDuration de 30 secondes pour laisser le service se rétablir

#### Comprendre le Jitter

Le **jitter** (gigue en français) ajoute une variation aléatoire aux délais entre les retries.

**Sans jitter** :

Imaginez 1000 clients qui tentent tous de passer une commande en même temps. Le Product Service tombe en panne. Tous les
clients échouent exactement en même temps (disons à 10:00:00).

Le Retry de tous les clients va attendre exactement 1 seconde, puis tous réessayer en même temps à 10:00:01.

Résultat : Un pic de 1000 requêtes simultanées qui surcharge à nouveau le service qui vient de redémarrer. C'est ce qu'
on appelle un "thundering herd" (troupeau qui charge).

```
Temps:   10:00:00    10:00:01    10:00:02    10:00:04
Charge:  [1000]      [1000]      [1000]      [1000]
         ↑ Panne     ↑ Retry 1   ↑ Retry 2   ↑ Retry 3
         Surcharge   Surcharge   Surcharge   Surcharge
```

**Avec jitter** :

Le délai de chaque client est légèrement différent :

- Client A : 0.8s, 2.3s, 3.7s
- Client B : 1.2s, 1.9s, 4.1s
- Client C : 0.9s, 2.1s, 4.3s
- etc.

Résultat : Les retries sont étalés dans le temps, évitant les pics de charge.

```
Temps:   10:00:00    10:00:01         10:00:02         10:00:04
Charge:  [1000]      [300|250|250|200] [200|250|300|250] [250|250|250|250]
         ↑ Panne     ↑ Retries étalés  ↑ Retries étalés  ↑ Retries étalés
         Surcharge   Charge raisonnable Charge raisonnable Charge raisonnable
```

### Instructions Détaillées

#### 1. Ouvrir OrderService/Program.cs

Nous allons ajouter une nouvelle configuration pour le Payment Service client.

#### 2. Localiser ou Ajouter l'enregistrement du Payment Service Client

Si le Payment Service client n'est pas encore enregistré, ajoutez cette section après l'enregistrement du Product
Service :

```c#
// Configuration complète du Payment Service avec pipeline personnalisé
builder.Services.AddHttpClient<IPaymentServiceClient, PaymentServiceClient>(
    client => {
        // URL du service de paiement
        client.BaseAddress = new Uri("http://localhost:5003");
        
        // Headers communs pour toutes les requêtes
        client.DefaultRequestHeaders.Add("Accept", "application/json");
        
        // Timeout global (en secours si le pipeline timeout ne fonctionne pas)
        client.Timeout = TimeSpan.FromMinutes(1);
    })
    .AddResilienceHandler("payment-pipeline", pipeline =>
    {
        // ============================================================
        // PATTERN 1 : TIMEOUT (le plus interne)
        // ============================================================
        // Limite chaque tentative individuelle à 5 secondes
        // Si le service ne répond pas dans ce délai, on considère que
        // la requête a échoué et on passe au retry
        //
        // Pourquoi 5 secondes ?
        // - Les paiements doivent être rapides (expérience utilisateur)
        // - Si ça prend plus de 5s, c'est probablement un problème
        // - Mieux vaut fail-fast et donner un feedback rapide
        pipeline.AddTimeout(TimeSpan.FromSeconds(5));
        
        // ============================================================
        // PATTERN 2 : RETRY (intermédiaire)
        // ============================================================
        // Configure les tentatives automatiques en cas d'échec
        pipeline.AddRetry(new RetryStrategyOptions
        {
            // Nombre maximum de tentatives (en plus de la tentative initiale)
            // Total = 1 tentative initiale + 3 retries = 4 tentatives maximum
            MaxRetryAttempts = 3,
            
            // Délai de base entre les tentatives
            // Le délai réel sera calculé selon le BackoffType
            Delay = TimeSpan.FromSeconds(1),
            
            // Type de backoff : Exponential signifie que le délai double
            // à chaque tentative
            // Tentative 1 : immédiate
            // Retry 1 : ~1 seconde (Delay)
            // Retry 2 : ~2 secondes (Delay * 2)
            // Retry 3 : ~4 secondes (Delay * 4)
            BackoffType = DelayBackoffType.Exponential,
            
            // Jitter : ajoute une variation aléatoire (+/- 25%) pour éviter
            // que tous les clients réessaient simultanément (thundering herd)
            // Exemple : au lieu d'attendre exactement 1s, chaque client attend
            // entre 0.75s et 1.25s
            UseJitter = true,
            
            // Handler personnalisé appelé à chaque retry (optionnel)
            // Utile pour le logging et le monitoring
            OnRetry = args =>
            {
                // Extraire des informations sur l'échec
                var exception = args.Outcome.Exception;
                var attemptNumber = args.AttemptNumber;
                var retryDelay = args.RetryDelay;
                
                // Logger avec contexte
                Console.WriteLine(
                    $"[PAYMENT RETRY] Tentative #{attemptNumber} après {retryDelay.TotalSeconds:F1}s. " +
                    $"Raison : {exception?.GetType().Name ?? "Unknown"} - {exception?.Message ?? "N/A"}");
                
                // Dans un système réel, vous logueriez aussi :
                // - L'identifiant de la transaction
                // - L'identifiant de l'utilisateur
                // - Des métriques pour votre système de monitoring (Datadog, Application Insights, etc.)
                
                return ValueTask.CompletedTask;
            }
        });
        
        // ============================================================
        // PATTERN 3 : CIRCUIT BREAKER (externe)
        // ============================================================
        // Protège le service distant en "ouvrant le circuit" si trop d'échecs
        // Concept : comme un disjoncteur électrique qui coupe le courant
        // en cas de surcharge pour protéger l'installation
        pipeline.AddCircuitBreaker(new CircuitBreakerStrategyOptions
        {
            // Ratio d'échec pour ouvrir le circuit (0.5 = 50%)
            // Si 50% des requêtes échouent, le circuit s'ouvre
            // Exemple : sur 10 requêtes, si 5 échouent → circuit ouvert
            FailureRatio = 0.5,
            
            // Fenêtre de temps pour calculer le ratio d'échecs
            // On regarde les requêtes des 10 dernières secondes
            // Les requêtes plus anciennes ne sont pas comptées
            SamplingDuration = TimeSpan.FromSeconds(10),
            
            // Nombre minimum de requêtes avant d'évaluer le ratio
            // Évite d'ouvrir le circuit sur seulement 1 ou 2 erreurs
            // Exemple : si seulement 3 requêtes ont été faites et 2 ont échoué,
            // le circuit ne s'ouvre pas car 3 < 5 (MinimumThroughput)
            MinimumThroughput = 5,
            
            // Durée pendant laquelle le circuit reste ouvert avant de
            // tenter de se refermer (half-open state)
            // Pendant cette période, toutes les requêtes sont rejetées
            // immédiatement sans même essayer d'appeler le service
            BreakDuration = TimeSpan.FromSeconds(30),
            
            // ========== Handlers pour suivre les changements d'état ==========
            
            // Appelé quand le circuit s'ouvre (trop d'échecs détectés)
            OnOpened = args =>
            {
                Console.WriteLine(
                    "[PAYMENT CIRCUIT BREAKER] *** CIRCUIT OUVERT *** " +
                    "Le service Payment est considéré comme indisponible. " +
                    "Toutes les requêtes seront rejetées pendant 30 secondes.");
                
                // Dans un système réel :
                // - Envoyer une alerte aux ops/dev (PagerDuty, Slack, etc.)
                // - Incrémenter une métrique de monitoring
                // - Logger dans un système centralisé
                
                return ValueTask.CompletedTask;
            },
            
            // Appelé quand le circuit se referme (service rétabli)
            OnClosed = args =>
            {
                Console.WriteLine(
                    "[PAYMENT CIRCUIT BREAKER] --- Circuit fermé --- " +
                    "Le service Payment est de nouveau disponible. " +
                    "Les requêtes normales reprennent.");
                
                // Dans un système réel :
                // - Envoyer une notification de rétablissement
                // - Logger le temps d'indisponibilité total
                // - Mettre à jour les dashboards de monitoring
                
                return ValueTask.CompletedTask;
            },
            
            // Appelé quand le circuit passe en mode semi-ouvert (test de rétablissement)
            OnHalfOpened = args =>
            {
                Console.WriteLine(
                    "[PAYMENT CIRCUIT BREAKER] ... Circuit semi-ouvert ... " +
                    "Test de rétablissement : la prochaine requête sera tentée. " +
                    "Si elle réussit, le circuit se fermera.");
                
                // Mode half-open : le circuit laisse passer UNE requête de test
                // - Si cette requête réussit → circuit fermé (tout revient à la normale)
                // - Si cette requête échoue → circuit réouvert (attend 30s de plus)
                
                return ValueTask.CompletedTask;
            }
        });
    });
```

#### 3. Sauvegarder et Reconstruire

```bash
dotnet build
```

Vérifiez qu'il n'y a pas d'erreurs de compilation.

#### 4. Redémarrer le Order Service

```bash
dotnet run
```

### Comprendre le Pipeline en Profondeur

#### Ordre d'Exécution

Visualisons comment une requête traverse le pipeline :

```
┌─────────────────────────────────────────────────────────────┐
│                                                               │
│  REQUÊTE                                                      │
│                                                               │
└───────────────────────────┬───────────────────────────────────┘
                            │
                            ▼
            ┌───────────────────────────────┐
            │   Circuit Breaker (CHECK)      │
            │   Est-ce que le circuit est    │
            │   ouvert ?                     │
            └───────────┬───────────────────┘
                        │
         ┌──────────────┴──────────────┐
         │                             │
      OUI │                             │ NON
         │                             │
         ▼                             ▼
    ┌────────┐              ┌──────────────────┐
    │ REJET  │              │  Retry (START)   │
    │ IMMÉDIAT│              │  Tentative 1     │
    └────────┘              └────────┬─────────┘
                                     │
                                     ▼
                           ┌──────────────────┐
                           │  Timeout (START) │
                           │  Chrono : 5s     │
                           └────────┬─────────┘
                                    │
                                    ▼
                          ┌─────────────────────┐
                          │  APPEL HTTP         │
                          │  → Payment Service  │
                          └──────┬──────────────┘
                                 │
                 ┌───────────────┴───────────────┐
                 │                               │
            SUCCÈS │                               │ ÉCHEC (timeout/erreur)
                 │                               │
                 ▼                               ▼
        ┌─────────────────┐         ┌────────────────────────┐
        │  RETOUR         │         │  Timeout (TIMEOUT !)  │
        │  Réponse OK     │         │  Retry décide...       │
        └─────────────────┘         └──────────┬─────────────┘
                                               │
                                               ▼
                                    ┌───────────────────────┐
                                    │ Retry < 3 ?           │
                                    └────┬──────────────────┘
                                         │
                           ┌─────────────┴─────────────┐
                           │                           │
                        OUI │                           │ NON
                           │                           │
                           ▼                           ▼
                ┌──────────────────┐          ┌────────────────┐
                │ Attendre          │          │  ÉCHEC FINAL  │
                │ (1s/2s/4s)        │          │  Propager     │
                └────────┬──────────┘          │  l'erreur     │
                         │                     └────────────────┘
                         │
                    (Retour au Timeout)
```

#### Calcul Détaillé des Délais

Comprendre comment les délais s'accumulent est crucial pour prédire le comportement du système.

**Scénario : Le Payment Service est complètement mort**

| Tentative   | Étape       | Délai avant retry              | Timeout | Temps écoulé | Temps cumulé |
|-------------|-------------|--------------------------------|---------|--------------|--------------|
| 1 (initial) | Appel HTTP  | -                              | 5s      | 5s           | 5s           |
| 2 (retry 1) | Attente     | ~1s (avec jitter : 0.75-1.25s) | -       | ~1s          | ~6s          |
| 2 (retry 1) | Appel HTTP  | -                              | 5s      | 5s           | ~11s         |
| 3 (retry 2) | Attente     | ~2s (avec jitter : 1.5-2.5s)   | -       | ~2s          | ~13s         |
| 3 (retry 2) | Appel HTTP  | -                              | 5s      | 5s           | ~18s         |
| 4 (retry 3) | Attente     | ~4s (avec jitter : 3-5s)       | -       | ~4s          | ~22s         |
| 4 (retry 3) | Appel HTTP  | -                              | 5s      | 5s           | ~27s         |
| Fin         | Échec final | -                              | -       | -            | ~27s         |

**Durée totale dans le pire cas** : Environ 27 secondes

C'est beaucoup mieux que les 127 secondes du pipeline standard !

#### États du Circuit Breaker

Le Circuit Breaker peut être dans 3 états :

1. **CLOSED (Fermé)** - État normal
    - Toutes les requêtes passent normalement
    - Le Circuit Breaker observe les succès et échecs
    - Calcule le ratio d'échec sur la fenêtre de temps (SamplingDuration)

2. **OPEN (Ouvert)** - État de protection
    - Toutes les requêtes sont rejetées IMMÉDIATEMENT
    - Aucun appel HTTP n'est fait au service distant
    - Économise des ressources et protège le service défaillant
    - Reste dans cet état pendant BreakDuration (30 secondes)

3. **HALF-OPEN (Semi-ouvert)** - État de test
    - Après BreakDuration, le circuit passe en half-open
    - La prochaine requête est autorisée (test de rétablissement)
    - Si cette requête réussit → Circuit CLOSED (tout revient à la normale)
    - Si cette requête échoue → Circuit OPEN (attend 30s de plus)

**Transition d'états** :

```
    ┌──────────────┐
    │   CLOSED     │ <──────────────────┐
    │  (Normal)    │                    │
    └──────┬───────┘                    │
           │                            │
           │ (Trop d'échecs)            │ (Test réussi)
           │ (FailureRatio > 50%)       │
           │                            │
           ▼                            │
    ┌──────────────┐           ┌───────┴──────┐
    │    OPEN      │  (30s)    │  HALF-OPEN   │
    │  (Protégé)   │ ─────────>│   (Test)     │
    └──────────────┘           └───────┬──────┘
           ▲                           │
           │                           │
           └───────────────────────────┘
              (Test échoué)
```

### Test de Validation Approfondi

#### Test 1 : Comportement Normal (Service Disponible)

**Objectif** : Vérifier que le pipeline ne ralentit pas les requêtes normales.

**Procédure** :

1. S'assurer que le Payment Service est en cours d'exécution
   ```bash
   cd PaymentService
   dotnet run
   ```

2. Faire un appel POST /api/orders via Swagger

3. **Observation attendue** :
    - La requête devrait réussir en **moins d'1 seconde**
    - Aucun retry dans les logs
    - Aucun timeout
    - Le paiement est traité normalement

4. **Logs attendus** :
   ```
   info: System.Net.Http.HttpClient.PaymentServiceClient[100]
         HTTP POST http://localhost:5003/api/payments succeeded in 234ms
   info: OrderService.Controllers.OrdersController[0]
         Order created successfully with ID: 12345
   ```

**Ce que cela prouve** : Le pipeline de résilience n'ajoute pas de latence significative quand tout fonctionne
normalement.

#### Test 2 : Échec Transitoire (Service Arrêté puis Redémarré)

**Objectif** : Vérifier que le Retry permet de récupérer automatiquement d'une panne courte.

**Procédure** :

1. Arrêter le Payment Service (Ctrl+C)

2. Lancer un appel POST /api/orders

3. **Observer dans les logs** (pendant les premières secondes) :
   ```
   warn: System.Net.Http.HttpClient.PaymentServiceClient[100]
         HTTP POST http://localhost:5003/api/payments request failed after 5000ms
   [PAYMENT RETRY] Tentative #1 après 1.1s. Raison : HttpRequestException - Connection refused
   ```

4. **Pendant que les retries sont en cours** (vous avez quelques secondes), redémarrer rapidement le Payment Service :
   ```bash
   cd PaymentService
   dotnet run
   ```

5. **Observation attendue** :
    - Une des tentatives de retry réussit
    - L'ordre est créé avec succès
    - L'utilisateur ne voit pas d'erreur

6. **Logs de succès** :
   ```
   warn: System.Net.Http.HttpClient.PaymentServiceClient[100]
         HTTP POST http://localhost:5003/api/payments request failed after 5000ms
   [PAYMENT RETRY] Tentative #1 après 1.1s. Raison : HttpRequestException
   
   warn: System.Net.Http.HttpClient.PaymentServiceClient[100]
         HTTP POST http://localhost:5003/api/payments request failed after 5000ms
   [PAYMENT RETRY] Tentative #2 après 2.3s. Raison : HttpRequestException
   
   info: System.Net.Http.HttpClient.PaymentServiceClient[100]
         HTTP POST http://localhost:5003/api/payments succeeded in 189ms
   info: OrderService.Controllers.OrdersController[0]
         Order created successfully with ID: 12346
   ```

**Ce que cela prouve** : Le système peut se rétablir automatiquement d'une panne transitoire sans intervention humaine.

#### Test 3 : Ouverture du Circuit Breaker

**Objectif** : Observer comment le Circuit Breaker protège le système contre une cascade d'échecs.

**Note importante** : Ce test est crucial pour comprendre le Circuit Breaker. Prenez le temps de bien l'exécuter et d'
observer les comportements.

**Procédure détaillée** :

1. **Arrêter le Payment Service** (et ne pas le redémarrer cette fois)
   ```bash
   # Dans le terminal du Payment Service
   Ctrl+C
   ```

2. **Faire le premier appel POST /api/orders**

   **Observation** :
    - Durée : environ 27 secondes
    - Dans les logs, vous verrez les 4 tentatives (1 initiale + 3 retries)

   ```
   warn: System.Net.Http.HttpClient.PaymentServiceClient[100]
         HTTP POST http://localhost:5003/api/payments request failed after 5000ms
   [PAYMENT RETRY] Tentative #1 après 1.0s. Raison : HttpRequestException
   
   warn: System.Net.Http.HttpClient.PaymentServiceClient[100]
         HTTP POST http://localhost:5003/api/payments request failed after 5000ms
   [PAYMENT RETRY] Tentative #2 après 2.1s. Raison : HttpRequestException
   
   warn: System.Net.Http.HttpClient.PaymentServiceClient[100]
         HTTP POST http://localhost:5003/api/payments request failed after 5000ms
   [PAYMENT RETRY] Tentative #3 après 3.9s. Raison : HttpRequestException
   
   warn: System.Net.Http.HttpClient.PaymentServiceClient[100]
         HTTP POST http://localhost:5003/api/payments request failed after 5000ms
   
   error: OrderService.Controllers.OrdersController[0]
          Failed to create order: Payment service unavailable
   ```

3. **Faire un deuxième appel immédiatement**
    - Même comportement : 27 secondes, 4 tentatives
    - Le Circuit Breaker observe mais n'agit pas encore

4. **Faire un troisième appel**
    - Même comportement
    - Le Circuit Breaker observe toujours

5. **Faire un quatrième appel**
    - Même comportement
    - Le Circuit Breaker accumule les échecs

6. **Faire un cinquième appel**
    - Même comportement
    - **Important** : Nous avons maintenant atteint MinimumThroughput = 5
    - Le Circuit Breaker a assez de données pour évaluer le ratio d'échec
    - Ratio actuel : 5 échecs sur 5 requêtes = 100% > 50% (FailureRatio)
    - Le circuit est prêt à s'ouvrir, mais pas encore

7. **Faire un sixième appel**

   **CHANGEMENT MAJEUR** :

    - La requête échoue **IMMÉDIATEMENT** (en moins d'1 seconde)
    - Dans les logs :

   ```
   [PAYMENT CIRCUIT BREAKER] *** CIRCUIT OUVERT ***
   Le service Payment est considéré comme indisponible.
   Toutes les requêtes seront rejetées pendant 30 secondes.
   
   error: OrderService.Controllers.OrdersController[0]
          Failed to create order: The circuit breaker is now open and is not allowing calls
   ```

    - Aucune tentative HTTP n'est faite vers le Payment Service
    - Le Circuit Breaker a bloqué la requête avant même de l'essayer

8. **Faire des appels supplémentaires** (7ème, 8ème, 9ème...)
    - Tous échouent **immédiatement** (< 1 seconde)
    - Même message : "circuit breaker is now open"
    - Aucun appel HTTP n'est fait

**Comprendre : Pourquoi 6 Appels pour Ouvrir le Circuit ?**

Le Circuit Breaker a besoin de données statistiquement significatives avant de prendre une décision :

- **MinimumThroughput = 5** : Au moins 5 requêtes doivent être observées
- **SamplingDuration = 10 secondes** : Dans une fenêtre de 10 secondes
- **FailureRatio = 0.5** : Si 50% ou plus échouent, le circuit s'ouvre

Avec les 5 premiers appels :

- Appel 1 : Échec (1/1 = 100%)
- Appel 2 : Échec (2/2 = 100%)
- Appel 3 : Échec (3/3 = 100%)
- Appel 4 : Échec (4/4 = 100%)
- Appel 5 : Échec (5/5 = 100%)
  → MinimumThroughput atteint, mais le circuit ne s'ouvre qu'à la PROCHAINE requête
- Appel 6 : Le circuit détecte que 5/5 = 100% > 50%, il s'ouvre et rejette cette requête

**Bénéfice du Circuit Breaker** :

Sans Circuit Breaker :

- Appel 6 : 27 secondes d'attente pour un échec
- Appel 7 : 27 secondes d'attente pour un échec
- Appel 8 : 27 secondes d'attente pour un échec
- ...
- **Total pour 3 appels** : 81 secondes de ressources gaspillées

Avec Circuit Breaker :

- Appel 6 : < 1 seconde (rejet immédiat)
- Appel 7 : < 1 seconde (rejet immédiat)
- Appel 8 : < 1 seconde (rejet immédiat)
- ...
- **Total pour 3 appels** : ~3 secondes

**Économie** : 78 secondes de ressources (threads, connexions, CPU) + protection du Payment Service qui ne reçoit plus
de requêtes inutiles.

#### Test 4 : Fermeture Automatique du Circuit (Half-Open State)

**Objectif** : Observer le processus de rétablissement automatique.

**Procédure** :

1. **Après le Test 3, attendre 30 secondes** (BreakDuration)
    - Vous pouvez continuer à faire des appels pendant l'attente
    - Ils seront tous rejetés immédiatement

2. **Observer dans les logs** (après 30 secondes) :
   ```
   [PAYMENT CIRCUIT BREAKER] ... Circuit semi-ouvert ...
   Test de rétablissement : la prochaine requête sera tentée.
   Si elle réussit, le circuit se fermera.
   ```

3. **Faire un nouvel appel POST /api/orders** (SANS redémarrer le Payment Service)

   **Observation** :
    - Le circuit permet UNE tentative de test
    - Cette tentative échoue (le service est toujours mort)
    - Le circuit se réouvre immédiatement

   ```
   [PAYMENT CIRCUIT BREAKER] ... Circuit semi-ouvert ...
   warn: System.Net.Http.HttpClient.PaymentServiceClient[100]
         HTTP POST http://localhost:5003/api/payments request failed after 5000ms
   [PAYMENT CIRCUIT BREAKER] *** CIRCUIT RÉOUVERT ***
   Le test a échoué. Nouvelle attente de 30 secondes.
   ```

4. **Attendre 30 secondes de plus**

5. **Redémarrer le Payment Service**
   ```bash
   cd PaymentService
   dotnet run
   ```

6. **Faire un autre appel POST /api/orders**

   **Observation** :
    - Le circuit permet une tentative de test
    - Cette fois, la requête RÉUSSIT
    - Le circuit se ferme définitivement

   ```
   [PAYMENT CIRCUIT BREAKER] ... Circuit semi-ouvert ...
   info: System.Net.Http.HttpClient.PaymentServiceClient[100]
         HTTP POST http://localhost:5003/api/payments succeeded in 198ms
   [PAYMENT CIRCUIT BREAKER] --- Circuit fermé ---
   Le service Payment est de nouveau disponible.
   Les requêtes normales reprennent.
   info: OrderService.Controllers.OrdersController[0]
         Order created successfully with ID: 12347
   ```

7. **Faire des appels supplémentaires**
    - Tous réussissent normalement
    - Le système est complètement rétabli

**Diagramme de la séquence complète** :

```
Temps   État du Circuit    Action                  Résultat
0s      CLOSED            Appel 1                 Échec (27s)
27s     CLOSED            Appel 2                 Échec (27s)
54s     CLOSED            Appel 3                 Échec (27s)
81s     CLOSED            Appel 4                 Échec (27s)
108s    CLOSED            Appel 5                 Échec (27s)
135s    CLOSED→OPEN       Appel 6                 Rejet immédiat
136s    OPEN              Appel 7                 Rejet immédiat
137s    OPEN              Appel 8                 Rejet immédiat
...     OPEN              (attente 30s)
165s    OPEN→HALF-OPEN    Appel 9 (test)          Échec (27s)
192s    HALF-OPEN→OPEN    (attente 30s)
222s    OPEN→HALF-OPEN    [Redémarrage service]
222s    HALF-OPEN         Appel 10 (test)         SUCCÈS !
223s    HALF-OPEN→CLOSED  Circuit fermé
224s    CLOSED            Appel 11                Succès normal
225s    CLOSED            Appel 12                Succès normal
```

### Points Clés à Retenir

1. **Le Pipeline Personnalisé est Plus Rapide**
    - 27 secondes max au lieu de 127 secondes
    - Meilleure expérience utilisateur

2. **Le Circuit Breaker Protège Activement**
    - Économise des ressources
    - Protège le service défaillant
    - Fail-fast pour feedback rapide

3. **Le Rétablissement est Automatique**
    - Aucune intervention humaine nécessaire
    - Le système "guérit" tout seul

4. **Le Jitter Évite les Problèmes de Synchronisation**
    - Pas de thundering herd
    - Charge étalée dans le temps

5. **Le Logging est Crucial**
    - Permet de diagnostiquer les problèmes
    - Donne de la visibilité sur l'état du système

---

## Étape 4 : Ajout du Pattern Fallback pour Product Service



### Objectif

Implémenter une stratégie de fallback qui permet au système de continuer à fonctionner même quand le Product Service est
complètement indisponible, en retournant des données en cache ou dégradées.

### Contexte Théorique

#### Qu'est-ce que le Pattern Fallback ?

Le pattern Fallback est la **dernière ligne de défense**. C'est le filet de sécurité ultime qui empêche votre
application de s'effondrer complètement.

**Analogie** : Imaginez un pilote d'avion :

- **Moteurs principaux** : Service Product normal
- **Retry** : Redémarrage automatique des moteurs
- **Circuit Breaker** : Système qui coupe les moteurs défaillants
- **Fallback** : Moteurs de secours et procédures d'atterrissage d'urgence

Même si tout le reste échoue, le fallback permet de "se poser en douceur" au lieu de s'écraser.

#### Après Quoi le Fallback Intervient-il ?

Le Fallback est le pattern le plus externe du pipeline. Il intervient après que TOUS les autres patterns ont échoué :

1. **Timeout** a échoué (la requête a pris trop de temps)
2. **Retry** a échoué (toutes les tentatives ont échoué)
3. **Circuit Breaker** a échoué (le circuit est ouvert OU toutes les tentatives après un circuit fermé ont échoué)
4. → **Fallback** intervient

#### Stratégies de Fallback

Il existe plusieurs stratégies de fallback selon le contexte :

1. **Données en cache**
    - Retourner la dernière version connue des données
    - Utile pour les données qui changent peu fréquemment (catalogues produits)
    - Exemple : Si le Product Service est mort, on retourne les produits en cache même s'ils sont un peu obsolètes

2. **Données par défaut**
    - Retourner des valeurs raisonnables par défaut
    - Exemple : Si le service de recommandations est mort, afficher les "meilleures ventes"

3. **Données dégradées**
    - Retourner des données simplifiées
    - Exemple : Si le service d'images est mort, afficher seulement les textes

4. **Source alternative**
    - Utiliser une base de données de secours
    - Exemple : Si l'API principale est morte, interroger une réplique en lecture seule

5. **Mode dégradé**
    - Désactiver certaines fonctionnalités non essentielles
    - Exemple : Si le service de commentaires est mort, ne pas afficher la section commentaires

#### Pourquoi le Fallback pour le Product Service ?

Les informations produit sont essentielles pour une commande :

- Sans le prix, impossible de calculer le total
- Sans le stock, risque de vendre un produit indisponible
- Sans le nom, impossible d'afficher la commande à l'utilisateur

**Mais** : Ces informations changent lentement. Un produit garde généralement le même nom et le même prix pendant des
jours/semaines. Le stock change plus souvent, mais même des données légèrement obsolètes sont meilleures que rien.

**Décision** : Utiliser un cache en mémoire avec les produits les plus communs. Si le Product Service est mort, on
retourne ces données en cache avec un indicateur `IsFromCache: true` pour que le client sache que les données peuvent
être obsolètes.

### Instructions Détaillées

#### Étape 4.1 : Créer une Source de Données de Fallback

##### 1. Créer le dossier Infrastructure

Si le dossier n'existe pas déjà :

```bash
mkdir OrderService/Infrastructure
```

##### 2. Créer le fichier ProductFallbackData.cs

Créez le fichier `OrderService/Infrastructure/ProductFallbackData.cs` avec le contenu suivant :

```c#
using OrderService.Models;  // Ajustez selon votre namespace

namespace OrderService.Infrastructure;

/// <summary>
/// Fournit des données de fallback pour le Product Service
/// Ces données sont utilisées quand le service distant est indisponible
/// </summary>
/// <remarks>
/// Dans un système réel, ce cache pourrait être :
/// - Une base Redis pour un cache distribué
/// - Une base de données locale en lecture seule
/// - Un fichier JSON embarqué
/// - Une CDN avec les données statiques
/// 
/// Pour simplifier, nous utilisons un Dictionary en mémoire
/// </remarks>
public static class ProductFallbackData
{
    // Cache statique en mémoire
    // ATTENTION : Ce cache est partagé entre toutes les instances de l'application
    // et n'est pas synchronisé entre les serveurs dans un environnement distribué
    private static readonly Dictionary<int, Product> Cache = new()
    {
        { 
            1, 
            new Product 
            { 
                Id = 1, 
                Name = "Produit A (Cache)", 
                Price = 10.0m, 
                Stock = 5,
                Description = "Donnees en cache - peuvent etre obsoletes",
                Category = "Electronics",
                LastUpdated = DateTime.UtcNow.AddHours(-2)  // Indique quand les données ont été mises en cache
            } 
        },
        { 
            2, 
            new Product 
            { 
                Id = 2, 
                Name = "Produit B (Cache)", 
                Price = 20.0m, 
                Stock = 3,
                Description = "Donnees en cache - peuvent etre obsoletes",
                Category = "Books",
                LastUpdated = DateTime.UtcNow.AddHours(-1)
            } 
        },
        { 
            3, 
            new Product 
            { 
                Id = 3, 
                Name = "Produit C (Cache)", 
                Price = 15.5m, 
                Stock = 10,
                Description = "Donnees en cache - peuvent etre obsoletes",
                Category = "Clothing",
                LastUpdated = DateTime.UtcNow.AddMinutes(-30)
            } 
        },
        { 
            4, 
            new Product 
            { 
                Id = 4, 
                Name = "Produit D (Cache)", 
                Price = 8.75m, 
                Stock = 20,
                Description = "Donnees en cache - peuvent etre obsoletes",
                Category = "Food",
                LastUpdated = DateTime.UtcNow.AddHours(-4)
            } 
        }
    };
    
    /// <summary>
    /// Récupère un produit depuis le cache
    /// </summary>
    /// <param name="productId">ID du produit recherché</param>
    /// <returns>
    /// Le produit en cache si trouvé, null sinon
    /// </returns>
    /// <example>
    /// var product = ProductFallbackData.GetCachedProduct(1);
    /// if (product != null)
    /// {
    ///     Console.WriteLine($"Produit trouve : {product.Name}");
    /// }
    /// </example>
    public static Product? GetCachedProduct(int productId)
    {
        // TryGetValue est plus performant que ContainsKey + accès au dictionnaire
        // car il ne fait qu'une seule recherche dans le dictionnaire
        return Cache.TryGetValue(productId, out var product) 
            ? product 
            : null;
    }
    
    /// <summary>
    /// Ajoute ou met à jour un produit dans le cache
    /// Cette méthode devrait être appelée quand une requête au Product Service réussit
    /// pour garder le cache à jour
    /// </summary>
    /// <param name="product">Le produit à mettre en cache</param>
    /// <remarks>
    /// Dans un système réel, vous appelleriez cette méthode dans le client HTTP
    /// pour mettre à jour automatiquement le cache à chaque succès
    /// </remarks>
    public static void UpdateCache(Product product)
    {
        product.LastUpdated = DateTime.UtcNow;
        Cache[product.Id] = product;
        
        Console.WriteLine($"[CACHE] Produit {product.Id} mis à jour dans le cache");
    }
    
    /// <summary>
    /// Vérifie si un produit existe dans le cache
    /// </summary>
    /// <param name="productId">ID du produit</param>
    /// <returns>true si le produit est en cache, false sinon</returns>
    public static bool HasCachedProduct(int productId)
    {
        return Cache.ContainsKey(productId);
    }
    
    /// <summary>
    /// Récupère tous les produits en cache
    /// Utile pour afficher une liste de produits disponibles quand le service est mort
    /// </summary>
    /// <returns>Une liste de tous les produits en cache</returns>
    public static IReadOnlyList<Product> GetAllCachedProducts()
    {
        return Cache.Values.ToList().AsReadOnly();
    }
    
    /// <summary>
    /// Vide le cache (utile pour les tests)
    /// </summary>
    public static void ClearCache()
    {
        Console.WriteLine("[CACHE] Cache vidé");
        Cache.Clear();
    }
    
    /// <summary>
    /// Obtient l'âge des données en cache pour un produit
    /// </summary>
    /// <param name="productId">ID du produit</param>
    /// <returns>L'âge des données ou null si le produit n'est pas en cache</returns>
    public static TimeSpan? GetCacheAge(int productId)
    {
        if (Cache.TryGetValue(productId, out var product))
        {
            return DateTime.UtcNow - product.LastUpdated;
        }
        return null;
    }
}
```

**Explications importantes** :

1. **Classe statique** : Tous les membres sont statiques, donc partagés dans toute l'application
    - Avantage : Simple, rapide d'accès
    - Inconvénient : Ne fonctionne pas bien avec plusieurs serveurs (chaque serveur a son propre cache)

2. **Dictionary vs List** : Nous utilisons un Dictionary pour un accès O(1) par ID
    - Recherche par ID : O(1) avec Dictionary vs O(n) avec List
    - Pour 1000 produits, cela fait une énorme différence de performance

3. **TryGetValue vs ContainsKey + accès** :
   ```c#
   // ❌ Moins efficace (2 recherches)
   if (Cache.ContainsKey(id)) {
       return Cache[id];
   }
   
   // ✅ Plus efficace (1 recherche)
   if (Cache.TryGetValue(id, out var product)) {
       return product;
   }
   ```

4. **nullable Product?** : Permet de retourner null si le produit n'est pas trouvé
    - Le `?` active les nullable reference types de C# 8+

#### Étape 4.2 : Intégrer le Fallback dans le Pipeline

Maintenant que nous avons une source de données de secours, intégrons-la dans le pipeline de résilience.

##### 1. Retourner dans OrderService/Program.cs

##### 2. Modifier la configuration du Product Service client

Remplacez la configuration actuelle par :

```c#
// Configuration complète du Product Service avec Fallback
builder.Services.AddHttpClient<IProductServiceClient, ProductServiceClient>(
    client => {
        client.BaseAddress = new Uri("http://localhost:5002");
    })
    .AddResilienceHandler("product-pipeline", pipeline =>
    {
        // ============================================================
        // PATTERN 1 : TIMEOUT
        // ============================================================
        // Plus court que pour Payment (3s vs 5s) car on a un fallback
        // Si le service ne répond pas rapidement, autant utiliser le cache
        pipeline.AddTimeout(TimeSpan.FromSeconds(3));
        
        // ============================================================
        // PATTERN 2 : RETRY
        // ============================================================
        // Seulement 2 retries (vs 3 pour Payment) car on a un fallback
        // Pas besoin d'insister trop longtemps
        pipeline.AddRetry(new RetryStrategyOptions
        {
            MaxRetryAttempts = 2,  // 1 initial + 2 retries = 3 tentatives max
            Delay = TimeSpan.FromSeconds(1),
            BackoffType = DelayBackoffType.Exponential,
            UseJitter = true,
            OnRetry = args =>
            {
                Console.WriteLine(
                    $"[PRODUCT RETRY] Tentative #{args.AttemptNumber} " +
                    $"après {args.RetryDelay.TotalSeconds:F1}s");
                return ValueTask.CompletedTask;
            }
        });
        
        // ============================================================
        // PATTERN 3 : CIRCUIT BREAKER
        // ============================================================
        // Plus sensible que pour Payment (MinimumThroughput = 3 vs 5)
        // et BreakDuration plus court (20s vs 30s)
        // Car on a un fallback, on peut se permettre de refermer plus vite
        pipeline.AddCircuitBreaker(new CircuitBreakerStrategyOptions
        {
            FailureRatio = 0.5,
            SamplingDuration = TimeSpan.FromSeconds(10),
            MinimumThroughput = 3,  // S'ouvre plus rapidement
            BreakDuration = TimeSpan.FromSeconds(20),  // Se rétablit plus vite
            OnOpened = args =>
            {
                Console.WriteLine(
                    "[PRODUCT CIRCUIT BREAKER] *** CIRCUIT OUVERT *** " +
                    "Fallback activé automatiquement pour les prochaines requêtes");
                return ValueTask.CompletedTask;
            },
            OnClosed = args =>
            {
                Console.WriteLine("[PRODUCT CIRCUIT BREAKER] --- Circuit fermé ---");
                return ValueTask.CompletedTask;
            }
        });
        
        // ============================================================
        // PATTERN 4 : FALLBACK (le plus externe)
        // ============================================================
        // C'est la dernière ligne de défense
        // Intervient quand TOUS les autres patterns ont échoué
        pipeline.AddFallback(new FallbackStrategyOptions<HttpResponseMessage>
        {
            // ----------------------------------------------------
            // Prédicat : Quand appliquer le fallback ?
            // ----------------------------------------------------
            // Ce prédicat est appelé à chaque échec pour déterminer
            // si le fallback doit être appliqué
            ShouldHandle = args =>
            {
                // Pour simplifier, on applique toujours le fallback en cas d'échec
                // Dans un système réel, vous pourriez vouloir :
                // - Ne pas appliquer le fallback pour les erreurs 4xx (erreur client)
                // - Vérifier si des données en cache existent avant d'appliquer
                // - Appliquer seulement après un certain nombre d'échecs
                
                // Exemples de prédicats plus sophistiqués :
                
                // Option 1 : Seulement pour les erreurs serveur (5xx) et timeouts
                // var result = args.Outcome.Result;
                // return ValueTask.FromResult(
                //     result == null ||  // Timeout/Exception
                //     (int)result.StatusCode >= 500  // Erreur serveur
                // );
                
                // Option 2 : Vérifier si des données en cache existent
                // var requestUri = args.Outcome.Result?.RequestMessage?.RequestUri;
                // if (requestUri != null)
                // {
                //     // Parser l'URL pour extraire l'ID du produit
                //     // Vérifier si le produit existe en cache
                //     // Retourner true seulement si on a des données de fallback
                // }
                
                // Pour ce lab, on applique toujours le fallback
                return ValueTask.FromResult(true);
            },
            
            // ----------------------------------------------------
            // Action : Que faire en cas de fallback ?
            // ----------------------------------------------------
            // Cette fonction construit une réponse HTTP alternative
            FallbackAction = args =>
            {
                // Tentative d'extraction de l'ID du produit depuis la requête originale
                // Note : Dans un système réel, vous auriez accès au contexte de la requête
                // de manière plus directe (via un paramètre de méthode, par exemple)
                var requestUri = args.Outcome.Result?.RequestMessage?.RequestUri;
                
                int productId = 1;  // Valeur par défaut
                
                // Tentative de parsing de l'URL pour extraire l'ID
                // URL typique : http://localhost:5002/api/products/123
                if (requestUri != null)
                {
                    var segments = requestUri.Segments;
                    if (segments.Length > 0)
                    {
                        var lastSegment = segments[segments.Length - 1].TrimEnd('/');
                        int.TryParse(lastSegment, out productId);
                    }
                }
                
                // Récupérer le produit depuis le cache
                var cachedProduct = ProductFallbackData.GetCachedProduct(productId);
                
                // Logger l'utilisation du fallback pour la traçabilité
                Console.WriteLine(
                    $"[PRODUCT FALLBACK] *** FALLBACK ACTIVÉ *** " +
                    $"Retour de données en cache pour le produit {productId}. " +
                    $"Erreur originale : {args.Outcome.Exception?.Message ?? "Unknown"}");
                
                // Déterminer l'âge du cache
                var cacheAge = ProductFallbackData.GetCacheAge(productId);
                
                // Construire l'objet de réponse
                object responseData;
                
                if (cachedProduct != null)
                {
                    // On a trouvé le produit en cache
                    responseData = new
                    {
                        Id = cachedProduct.Id,
                        Name = cachedProduct.Name,
                        Price = cachedProduct.Price,
                        Stock = cachedProduct.Stock,
                        Description = cachedProduct.Description,
                        Category = cachedProduct.Category,
                        IsFromCache = true,  // ⚠️ INDICATEUR IMPORTANT
                        CacheTimestamp = cachedProduct.LastUpdated.ToString("o"),
                        CacheAgeMinutes = cacheAge?.TotalMinutes ?? 0,
                        Warning = "Ces données proviennent du cache et peuvent être obsolètes"
                    };
                    
                    Console.WriteLine(
                        $"[PRODUCT FALLBACK] Produit {productId} trouvé en cache. " +
                        $"Âge : {cacheAge?.TotalMinutes:F1} minutes");
                }
                else
                {
                    // Produit pas en cache : retourner un produit générique
                    responseData = new
                    {
                        Id = productId,
                        Name = $"Produit #{productId} (Indisponible)",
                        Price = 0.0m,
                        Stock = 0,
                        Description = "Produit temporairement indisponible",
                        Category = "Unknown",
                        IsFromCache = true,
                        CacheTimestamp = DateTime.UtcNow.ToString("o"),
                        CacheAgeMinutes = 0,
                        Warning = "Le Product Service est indisponible et ce produit n'est pas en cache",
                        Error = "PRODUCT_NOT_IN_CACHE"
                    };
                    
                    Console.WriteLine(
                        $"[PRODUCT FALLBACK] ATTENTION : Produit {productId} introuvable en cache. " +
                        $"Retour de données par défaut.");
                }
                
                // Créer une réponse HTTP factice avec le produit en cache
                var response = new HttpResponseMessage(System.Net.HttpStatusCode.OK)
                {
                    Content = JsonContent.Create(responseData)
                };
                
                // Important : Ajouter des headers pour identifier que c'est un fallback
                response.Headers.Add("X-Fallback-Source", "Cache");
                response.Headers.Add("X-Fallback-Reason", 
                    args.Outcome.Exception?.GetType().Name ?? "Unknown");
                
                return ValueTask.FromResult(response);
            }
        });
    });
```

**Points importants du code** :

1. **HttpResponseMessage** : Le fallback retourne une vraie réponse HTTP
    - StatusCode OK (200) pour que le reste de l'application traite la réponse normalement
    - Content en JSON pour correspondre au format attendu
    - Headers personnalisés pour la traçabilité

2. **IsFromCache = true** : Cet indicateur est CRUCIAL
    - Permet au client de savoir que les données sont dégradées
    - Le client peut afficher un avertissement à l'utilisateur
    - Le client peut décider de limiter certaines actions (ex: pas de modification du panier)

3. **Gestion des produits non cachés** :
    - Si le produit n'est pas en cache, on retourne quand même quelque chose
    - Mieux vaut des données incomplètes qu'une erreur totale
    - Le champ Error permet au client de savoir qu'il y a un problème

4. **Logging extensif** : Essentiel pour :
    - Diagnostiquer quand le fallback est utilisé
    - Mesurer la qualité du cache (combien de fois on l'utilise ?)
    - Identifier les produits manquants dans le cache

#### 3. Sauvegarder et Reconstruire

```bash
dotnet build
```

#### 4. Redémarrer le Order Service

```bash
dotnet run
```

### Comprendre le Fallback en Profondeur

#### Ordre d'Exécution Complet

Visualisons comment une requête traverse TOUT le pipeline, incluant le Fallback :

```
┌──────────────────────────────────────────┐
│ REQUÊTE : GET /api/products/1            │
└─────────────────┬────────────────────────┘
                  │
                  ▼
      ┌───────────────────────┐
      │   Fallback (OBSERVE)  │
      │   Laisse passer        │
      └───────────┬───────────┘
                  │
                  ▼
      ┌───────────────────────┐
      │   Circuit Breaker     │
      │   Circuit fermé OK    │
      └───────────┬───────────┘
                  │
                  ▼
      ┌───────────────────────┐
      │   Retry (Tentative 1) │
      └───────────┬───────────┘
                  │
                  ▼
      ┌───────────────────────┐
      │   Timeout (Chrono)    │
      │   Limite : 3 secondes │
      └───────────┬───────────┘
                  │
                  ▼
      ┌───────────────────────┐
      │   Appel HTTP          │
      │   → Product Service   │
      └───────────┬───────────┘
                  │
      ┌───────────┴───────────┐
      │                       │
   SUCCÈS                  ÉCHEC (Timeout après 3s)
      │                       │
      │                       ▼
      │           ┌───────────────────────┐
      │           │   Retry décide        │
      │           │   Tentative < 2 ?     │
      │           └────────┬──────────────┘
      │                    │
      │        ┌───────────┴──────────┐
      │     OUI │                      │ NON
      │        │                      │
      │        ▼                      ▼
      │   ┌────────────┐     ┌────────────────┐
      │   │ Retry 1    │     │ Tous les       │
      │   │ (attend 1s)│     │ retries échoués│
      │   └─────┬──────┘     └────────┬───────┘
      │         │                     │
      │    (Retour au                 │
      │     Timeout)                  │
      │                               ▼
      │                   ┌───────────────────────┐
      │                   │   Circuit Breaker     │
      │                   │   Compte l'échec      │
      │                   └───────────┬───────────┘
      │                               │
      │                               ▼
      │                   ┌───────────────────────┐
      │                   │   FALLBACK ACTIVÉ !   │
      │                   │   Retourne données    │
      │                   │   en cache            │
      │                   └───────────┬───────────┘
      │                               │
      ▼                               ▼
 ┌────────────────────────────────────────┐
 │ RÉPONSE : 200 OK avec produit          │
 │ (soit réel soit en cache)              │
 └────────────────────────────────────────┘
```

#### Calcul des Délais avec Fallback

**Scénario : Product Service complètement mort**

| Étape                 | Durée | Temps cumulé | Description                     |
|-----------------------|-------|--------------|---------------------------------|
| Tentative 1 - Timeout | 3s    | 3s           | Premier appel échoue            |
| Attente Retry 1       | ~1s   | 4s           | Backoff exponentiel avec jitter |
| Tentative 2 - Timeout | 3s    | 7s           | Deuxième tentative échoue       |
| Attente Retry 2       | ~2s   | 9s           | Backoff augmente                |
| Tentative 3 - Timeout | 3s    | 12s          | Troisième tentative échoue      |
| Fallback exécuté      | <0.1s | ~12s         | Données en cache retournées     |

**Durée totale** : Environ 12 secondes au lieu de 27 secondes (Payment) ou 127 secondes (pipeline standard)

**Avec Circuit Ouvert** (après plusieurs échecs) :

| Étape                  | Durée  | Description                               |
|------------------------|--------|-------------------------------------------|
| Circuit Breaker bloque | <0.01s | Aucun appel HTTP fait                     |
| Fallback exécuté       | <0.1s  | Données en cache retournées immédiatement |

**Durée totale** : Moins d'1 seconde !

### Test de Validation

#### Test 1 : Fallback avec Service Arrêté

**Objectif** : Vérifier que le fallback fournit des données en cache quand le service est mort.

**Procédure** :

1. **Arrêter le Product Service**
   ```bash
   # Dans le terminal du Product Service
   Ctrl+C
   ```

2. **Faire un appel GET /api/products/1**
    - Via Swagger du Order Service : `http://localhost:5001/swagger`
    - Ou via curl : `curl http://localhost:5001/api/products/1`

3. **Observer dans les logs du Order Service** :

```
warn: System.Net.Http.HttpClient.ProductServiceClient[100]
      HTTP GET http://localhost:5002/api/products/1 request failed after 3000ms
      
[PRODUCT RETRY] Tentative #1 après 1.0s

warn: System.Net.Http.HttpClient.ProductServiceClient[100]
      HTTP GET http://localhost:5002/api/products/1 request failed after 3000ms
      
[PRODUCT RETRY] Tentative #2 après 2.1s

warn: System.Net.Http.HttpClient.ProductServiceClient[100]
      HTTP GET http://localhost:5002/api/products/1 request failed after 3000ms

[PRODUCT FALLBACK] *** FALLBACK ACTIVÉ ***
Retour de données en cache pour le produit 1.
Erreur originale : The operation was canceled.

[PRODUCT FALLBACK] Produit 1 trouvé en cache. Âge : 120.3 minutes

info: OrderService.Controllers.OrdersController[0]
      Product retrieved successfully (from cache)
```

4. **Vérifier la réponse JSON** :

```json
{
  "id": 1,
  "name": "Produit A (Cache)",
  "price": 10.0,
  "stock": 5,
  "description": "Donnees en cache - peuvent etre obsoletes",
  "category": "Electronics",
  "isFromCache": true,
  "cacheTimestamp": "2026-02-03T10:15:23.1234567Z",
  "cacheAgeMinutes": 120.3,
  "warning": "Ces données proviennent du cache et peuvent être obsolètes"
}
```

5. **Vérifier les headers HTTP** (avec curl -v ou inspecteur réseau) :

```
HTTP/1.1 200 OK
Content-Type: application/json
X-Fallback-Source: Cache
X-Fallback-Reason: TaskCanceledException
...
```

**Observations importantes** :

- Code HTTP 200 : L'application traite la réponse normalement
- `isFromCache: true` : Le client sait que les données sont dégradées
- `cacheAgeMinutes` : Le client sait depuis combien de temps les données sont obsolètes
- Headers `X-Fallback-*` : Utile pour le monitoring et le debugging
- Durée totale : ~12 secondes (acceptable pour une situation dégradée)

#### Test 2 : Fallback avec Circuit Ouvert (Super Rapide)

**Objectif** : Démontrer que le fallback est extrêmement rapide quand le circuit est ouvert.

**Procédure** :

1. **Toujours avec le Product Service arrêté, faire 4 requêtes GET /api/products/1**
    - Chaque requête prend ~12 secondes
    - Les 4 échecs ouvrent le circuit (MinimumThroughput = 3)

2. **Observer dans les logs** :

```
[PRODUCT CIRCUIT BREAKER] *** CIRCUIT OUVERT ***
Fallback activé automatiquement pour les prochaines requêtes
```

3. **Faire une 5ème requête GET /api/products/1**

4. **Observer** :
    - La requête retourne **immédiatement** (< 1 seconde)
    - Aucun appel HTTP n'est fait au Product Service
    - Le fallback est exécuté directement

5. **Logs attendus** :

```
[PRODUCT CIRCUIT BREAKER] Circuit ouvert - Requête bloquée
[PRODUCT FALLBACK] *** FALLBACK ACTIVÉ ***
Retour de données en cache pour le produit 1.
Erreur originale : BrokenCircuitException - The circuit is now open and is not allowing calls

[PRODUCT FALLBACK] Produit 1 trouvé en cache. Âge : 120.5 minutes
```

6. **Même résultat JSON qu'avant**, mais en moins d'1 seconde au lieu de 12

**Ce que cela démontre** :

Le système s'améliore avec l'expérience :

- Premiers échecs : ~12 secondes (on essaie encore de contacter le service)
- Échecs suivants : <1 seconde (on sait que le service est mort, on utilise directement le cache)

#### Test 3 : Produit Non Caché

**Objectif** : Voir comment le système réagit quand le produit demandé n'est pas en cache.

**Procédure** :

1. **Toujours avec le Product Service arrêté**

2. **Faire un appel GET /api/products/999** (un ID qui n'est pas en cache)

3. **Observer la réponse** :

```json
{
  "id": 999,
  "name": "Produit #999 (Indisponible)",
  "price": 0.0,
  "stock": 0,
  "description": "Produit temporairement indisponible",
  "category": "Unknown",
  "isFromCache": true,
  "cacheTimestamp": "2026-02-03T12:30:45.7654321Z",
  "cacheAgeMinutes": 0,
  "warning": "Le Product Service est indisponible et ce produit n'est pas en cache",
  "error": "PRODUCT_NOT_IN_CACHE"
}
```

4. **Observer les logs** :

```
[PRODUCT FALLBACK] *** FALLBACK ACTIVÉ ***
ATTENTION : Produit 999 introuvable en cache.
Retour de données par défaut.
```

**Ce que cela démontre** :

Même dans le pire cas (service mort + produit pas en cache), le système ne s'effondre pas :

- On retourne quand même une réponse 200 (pas d'erreur 500)
- On fournit des informations minimales (ID, message d'indisponibilité)
- Le champ `error: "PRODUCT_NOT_IN_CACHE"` permet au client de gérer ce cas spécifiquement
- L'utilisateur voit un message clair plutôt qu'une page d'erreur

#### Test 4 : Retour à la Normale

**Objectif** : Vérifier que le système revient automatiquement au comportement normal quand le service se rétablit.

**Procédure** :

1. **Attendre 20 secondes** (BreakDuration pour Product) après l'ouverture du circuit

2. **Redémarrer le Product Service**
   ```bash
   cd ProductService
   dotnet run
   ```

3. **Faire un appel GET /api/products/1**

4. **Observer** :
    - Le circuit passe en half-open
    - Une tentative de test est faite
    - La requête réussit
    - Le circuit se referme

5. **Logs attendus** :

```
[PRODUCT CIRCUIT BREAKER] ... Circuit semi-ouvert ...

info: System.Net.Http.HttpClient.ProductServiceClient[100]
      HTTP GET http://localhost:5002/api/products/1 succeeded in 145ms

[PRODUCT CIRCUIT BREAKER] --- Circuit fermé ---

info: OrderService.Controllers.OrdersController[0]
      Product retrieved successfully (from real service)
```

6. **Vérifier la réponse JSON** :

```json
{
  "id": 1,
  "name": "Produit A",
  "price": 10.0,
  "stock": 5,
  "description": "Description réelle du produit",
  "category": "Electronics"
  // Notez : pas de champ "isFromCache"
}
```

**Ce que cela démontre** :

- Le système "guérit" tout seul
- Dès que le service est rétabli, on utilise les vraies données
- Aucune intervention manuelle nécessaire
- Transition transparente pour l'utilisateur

### Bénéfices du Fallback

#### 1. Disponibilité Améliorée

**Sans Fallback** :

- Product Service down = toute l'application est inutilisable
- Uptime de l'application = Uptime du Product Service
- Exemple : Si Product Service a 99% uptime, l'application a au mieux 99% uptime

**Avec Fallback** :

- Product Service down = mode dégradé mais fonctionnel
- Uptime de l'application > Uptime du Product Service
- Exemple : Product Service à 99%, mais l'application peut atteindre 99.9% avec le fallback

#### 2. Expérience Utilisateur

**Sans Fallback** :

```
Utilisateur : "Je veux voir le produit X"
Système : "ERREUR 500 - Service indisponible. Réessayez plus tard."
Utilisateur : "Pfff..." *quitte le site*
```

**Avec Fallback** :

```
Utilisateur : "Je veux voir le produit X"
Système : "Voici le produit X (infos possiblement un peu anciennes)"
Utilisateur : "Parfait !" *passe commande*
```

#### 3. Protection en Cascade

Sans fallback, une panne du Product Service pourrait :

1. Bloquer l'Order Service
2. Bloquer le Gateway
3. Bloquer le Frontend
4. → Toute l'application est morte

Avec fallback :

1. Product Service tombe
2. Order Service utilise le cache
3. Gateway continue de fonctionner
4. Frontend fonctionne normalement (avec un petit avertissement)
5. → Seule une petite dégradation est visible

### Amélioration Possible : Auto-Refresh du Cache

Dans un système réel, vous voudriez rafraîchir le cache automatiquement quand les requêtes réussissent :

```c#
// Dans ProductServiceClient.cs (ou dans un middleware HTTP)
public async Task<Product?> GetProductAsync(int id)
{
    try
    {
        var product = await _httpClient.GetFromJsonAsync<Product>($"/api/products/{id}");
        
        // Si succès, mettre à jour le cache
        if (product != null)
        {
            ProductFallbackData.UpdateCache(product);
        }
        
        return product;
    }
    catch (Exception ex)
    {
        // Le fallback gérera l'erreur
        throw;
    }
}
```

Ainsi, le cache reste toujours relativement à jour !

---

## Étape 5 : Simulation de Latence et Observation des Patterns



### Objectif {id="objectif_2"}

Ajouter une latence artificielle dans le Product Service pour observer de manière contrôlée comment les patterns de
résilience se comportent face à un service lent (mais pas complètement mort).

### Contexte Théorique {id="contexte-th-orique_2"}

#### Pourquoi Simuler de la Latence ?

En production, vous ne pouvez pas simplement arrêter des services pour tester la résilience. De plus, les pannes ne sont
pas toujours binaires (service up/down). Souvent, les services sont :

- **Lents mais fonctionnels** : Le service répond, mais met 10 secondes au lieu de 100ms
- **Intermittents** : Le service répond parfois rapidement, parfois lentement
- **Dégradés** : Le service fonctionne mais avec des performances réduites

La simulation de latence permet de :

1. **Tester le comportement du système de manière reproductible**
    - Vous contrôlez exactement la latence
    - Vous pouvez répéter le test autant de fois que nécessaire
    - Pas besoin d'attendre une vraie panne

2. **Observer les timeouts sans casser le service**
    - Voir comment les timeouts se déclenchent
    - Vérifier que les valeurs de timeout sont bien configurées
    - Mesurer l'impact sur l'expérience utilisateur

3. **Valider la configuration des retries**
    - Combien de temps prend un retry complet avec backoff ?
    - Est-ce que les retries aident ou empirent la situation ?
    - Le jitter fonctionne-t-il correctement ?

4. **Tester le fallback dans un scénario réaliste**
    - Un service lent finira par timeout
    - Le fallback devrait s'activer
    - On peut mesurer combien de temps ça prend

5. **Préparer les tests de charge**
    - Simuler un service surchargé
    - Voir comment le système réagit sous stress
    - Identifier les goulots d'étranglement

#### Types de Latence en Production

**Latence réseau** :

- Paquets perdus qui doivent être retransmis
- Routes réseau sous-optimales
- Congestion du réseau
- Distance géographique (appels intercontinents)

**Latence applicative** :

- Garbage Collection qui bloque les threads
- Base de données lente (requêtes mal optimisées, locks)
- CPU surchargé (trop de requêtes simultanées)
- I/O disque lent (logs, fichiers temporaires)

**Latence externe** :

- API tierces lentes (services de paiement, géolocalisation, etc.)
- Limitations de débit (rate limiting) qui forcent l'attente
- Services qui "throttle" les requêtes

Notre simulation va imiter ces scenarios pour tester la résilience.

### Instructions Détaillées {id="instructions-d-taill-es_1"}

#### Étape 5.1 : Ajouter la Configuration de Latence

##### 1. Ouvrir le fichier ProductService/appsettings.Development.json

Ce fichier contient les paramètres de configuration spécifiques à l'environnement de développement.

##### 2. Ajouter les paramètres de simulation

Modifiez le fichier pour ajouter une section de simulation :

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "ConnectionStrings": {
    "ProductDatabase": "Server=localhost;Database=ShopFlow_Products;User=sa;Password=YourPassword123;"
  },
  "LatencySimulation": {
    "Enabled": true,
    "MinDelaySeconds": 4,
    "MaxDelaySeconds": 6,
    "FailureRate": 0.0,
    "IntermittentMode": false,
    "IntermittentFailureRate": 0.3
  }
}
```

**Explication des paramètres** :

- `Enabled` : Active/désactive la simulation (pratique pour activer/désactiver sans changer le code)
- `MinDelaySeconds` : Délai minimum en secondes
- `MaxDelaySeconds` : Délai maximum en secondes
    - La latence réelle sera aléatoire entre min et max pour simuler la variabilité
- `FailureRate` : Probabilité d'échec complet (0.0 à 1.0)
    - 0.0 = jamais d'échec, 0.5 = 50% d'échecs, 1.0 = toujours échouer
- `IntermittentMode` : Mode intermittent (parfois rapide, parfois lent)
- `IntermittentFailureRate` : En mode intermittent, probabilité d'être lent

##### 3. Créer une classe de configuration

Créez un fichier `ProductService/Configuration/LatencySimulationConfig.cs` :

```c#
namespace ProductService.Configuration;

/// <summary>
/// Configuration pour la simulation de latence
/// Permet de tester le comportement du système avec un service lent
/// </summary>
public class LatencySimulationConfig
{
    /// <summary>
    /// Active ou désactive la simulation
    /// </summary>
    public bool Enabled { get; set; }
    
    /// <summary>
    /// Délai minimum en secondes
    /// </summary>
    public double MinDelaySeconds { get; set; } = 1.0;
    
    /// <summary>
    /// Délai maximum en secondes
    /// La latence réelle sera aléatoire entre Min et Max
    /// </summary>
    public double MaxDelaySeconds { get; set; } = 3.0;
    
    /// <summary>
    /// Taux d'échec (0.0 à 1.0)
    /// 0.0 = jamais d'échec, 0.5 = 50% d'échecs, 1.0 = toujours échouer
    /// </summary>
    public double FailureRate { get; set; } = 0.0;
    
    /// <summary>
    /// Mode intermittent : parfois rapide, parfois lent
    /// Simule un service qui a des pics de charge
    /// </summary>
    public bool IntermittentMode { get; set; }
    
    /// <summary>
    /// En mode intermittent, probabilité d'être lent
    /// </summary>
    public double IntermittentFailureRate { get; set; } = 0.3;
    
    /// <summary>
    /// Calcule un délai aléatoire entre Min et Max
    /// </summary>
    public TimeSpan GetRandomDelay()
    {
        var random = Random.Shared;
        var delaySeconds = random.NextDouble() * (MaxDelaySeconds - MinDelaySeconds) + MinDelaySeconds;
        return TimeSpan.FromSeconds(delaySeconds);
    }
    
    /// <summary>
    /// Détermine si cette requête doit échouer (selon FailureRate)
    /// </summary>
    public bool ShouldFail()
    {
        return Random.Shared.NextDouble() < FailureRate;
    }
    
    /// <summary>
    /// En mode intermittent, détermine si cette requête doit être lente
    /// </summary>
    public bool ShouldBeSlow()
    {
        if (!IntermittentMode) return true;  // Toujours lent si pas en mode intermittent
        return Random.Shared.NextDouble() < IntermittentFailureRate;
    }
}
```

#### Étape 5.2 : Implémenter la Simulation dans le Contrôleur

##### 1. Ouvrir ProductService/Controllers/ProductsController.cs

##### 2. Injecter la configuration

Modifiez le constructeur pour injecter la configuration :

```c#
using Microsoft.Extensions.Options;
using ProductService.Configuration;

[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IProductService _productService;
    private readonly LatencySimulationConfig _latencyConfig;
    private readonly ILogger<ProductsController> _logger;
    
    public ProductsController(
        IProductService productService,
        IOptions<LatencySimulationConfig> latencyConfig,
        ILogger<ProductsController> logger)
    {
        _productService = productService;
        _latencyConfig = latencyConfig.Value;
        _logger = logger;
    }
    
    // ... méthodes du contrôleur
}
```

##### 3. Ajouter la logique de simulation dans la méthode GetProduct

```c#
[HttpGet("{id}")]
public async Task<IActionResult> GetProduct(int id)
{
    // ============================================================
    // SIMULATION DE LATENCE
    // ============================================================
    // Cette section simule un service lent pour tester la résilience
    // En production, cette section n'existerait évidemment pas
    
    if (_latencyConfig.Enabled)
    {
        // Déterminer si cette requête doit être lente (en mode intermittent)
        var shouldBeSlow = _latencyConfig.ShouldBeSlow();
        
        if (shouldBeSlow)
        {
            // Calculer un délai aléatoire
            var delay = _latencyConfig.GetRandomDelay();
            
            _logger.LogWarning(
                "[SIMULATION] Ajout d'une latence de {DelayMs}ms pour le produit {ProductId}",
                delay.TotalMilliseconds,
                id);
            
            // Simuler la latence
            await Task.Delay(delay);
            
            // Optionnel : simuler un échec complet
            if (_latencyConfig.ShouldFail())
            {
                _logger.LogError(
                    "[SIMULATION] Échec simulé pour le produit {ProductId}",
                    id);
                    
                // Retourner une erreur 503 (Service Unavailable)
                return StatusCode(503, new { 
                    error = "Service temporairement indisponible (simulation)",
                    productId = id,
                    timestamp = DateTime.UtcNow
                });
            }
        }
        else
        {
            _logger.LogInformation(
                "[SIMULATION] Mode intermittent : requête rapide pour le produit {ProductId}",
                id);
        }
    }
    
    // ============================================================
    // LOGIQUE MÉTIER NORMALE
    // ============================================================
    // Après la simulation, le code continue normalement
    
    try
    {
        var product = await _productService.GetByIdAsync(id);
        
        if (product == null)
        {
            _logger.LogWarning(
                "Produit {ProductId} introuvable",
                id);
            return NotFound(new {
                error = "Produit introuvable",
                productId = id
            });
        }
        
        _logger.LogInformation(
            "Produit {ProductId} récupéré avec succès : {ProductName}",
            id,
            product.Name);
            
        return Ok(product);
    }
    catch (Exception ex)
    {
        _logger.LogError(
            ex,
            "Erreur lors de la récupération du produit {ProductId}",
            id);
            
        return StatusCode(500, new {
            error = "Erreur interne du serveur",
            productId = id,
            details = ex.Message
        });
    }
}
```

##### 4. Enregistrer la configuration dans Program.cs

Ouvrez `ProductService/Program.cs` et ajoutez :

```c#
// Enregistrer la configuration de simulation
builder.Services.Configure<LatencySimulationConfig>(
    builder.Configuration.GetSection("LatencySimulation"));
```

##### 5. Reconstruire et redémarrer le Product Service

```bash
cd ProductService
dotnet build
dotnet run
```

### Test de Validation {id="test-de-validation_1"}

#### Test 1 : Latence Fixe (Service Lent)

**Objectif** : Observer comment le Timeout détecte un service lent.

**Configuration** (dans appsettings.Development.json) :

```json
"LatencySimulation": {
"Enabled": true,
"MinDelaySeconds": 5,
"MaxDelaySeconds": 6,
"FailureRate": 0.0,
"IntermittentMode": false
}
```

**Procédure** :

1. **Redémarrer le Product Service** avec cette configuration

2. **Faire un appel GET /api/products/1** depuis le Order Service

3. **Observer dans les logs du Product Service** :

```
warn: ProductService.Controllers.ProductsController[0]
      [SIMULATION] Ajout d'une latence de 5234ms pour le produit 1
      
info: ProductService.Controllers.ProductsController[0]
      Produit 1 récupéré avec succès : Produit A
```

4. **Observer dans les logs du Order Service** :

```
warn: System.Net.Http.HttpClient.ProductServiceClient[100]
      HTTP GET http://localhost:5002/api/products/1 request failed after 3000ms
      TimeoutException: The request timed out
      
[PRODUCT RETRY] Tentative #1 après 1.1s

warn: System.Net.Http.HttpClient.ProductServiceClient[100]
      HTTP GET http://localhost:5002/api/products/1 request failed after 3000ms
      TimeoutException: The request timed out
      
[PRODUCT RETRY] Tentative #2 après 2.0s

warn: System.Net.Http.HttpClient.ProductServiceClient[100]
      HTTP GET http://localhost:5002/api/products/1 request failed after 3000ms
      TimeoutException: The request timed out

[PRODUCT FALLBACK] *** FALLBACK ACTIVÉ ***
Retour de données en cache pour le produit 1.
Erreur originale: The request timed out

[PRODUCT FALLBACK] Produit 1 trouvé en cache. Âge : 15.2 minutes
```

**Analyse** :

- Le Product Service répond en ~5-6 secondes
- Mais le Timeout du Order Service est de 3 secondes
- Donc chaque tentative timeout avant que la réponse n'arrive
- Après 3 timeouts (1 initial + 2 retries), le Fallback intervient
- **Durée totale** : ~12 secondes (3 timeouts de 3s + délais de retry)

**Ce que cela démontre** :

1. **Le Timeout protège contre les services lents**
    - Même si le service répond éventuellement, on ne veut pas attendre trop longtemps

2. **Le Retry ne peut pas aider ici**
    - Retrier un service qui est lent ne le rend pas plus rapide
    - Chaque retry timeout aussi

3. **Le Fallback sauve la mise**
    - Sans fallback, l'utilisateur attendrait 12 secondes pour une erreur
    - Avec fallback, il attend 12 secondes mais reçoit des données (dégradées)

#### Test 2 : Latence Variable (Simulation Réaliste)

**Objectif** : Simuler un service avec latence variable (comme en production).

**Configuration** :

```json
"LatencySimulation": {
"Enabled": true,
"MinDelaySeconds": 1,
"MaxDelaySeconds": 7,
"FailureRate": 0.0,
"IntermittentMode": false
}
```

**Procédure** :

1. **Redémarrer le Product Service**

2. **Faire 10 appels GET /api/products/1** successifs

3. **Observer la variété des comportements** :

```
Appel 1 : Latence 1.2s → SUCCÈS (< 3s timeout)
Appel 2 : Latence 5.8s → TIMEOUT → Retry → FALLBACK
Appel 3 : Latence 2.1s → SUCCÈS
Appel 4 : Latence 6.3s → TIMEOUT → Retry → FALLBACK
Appel 5 : Latence 1.8s → SUCCÈS
Appel 6 : Latence 4.5s → TIMEOUT → Retry → FALLBACK
...
```

**Analyse** :

- Certaines requêtes réussissent (latence < 3s)
- D'autres timeout et déclenchent le fallback (latence > 3s)
- C'est exactement ce qui se passe en production !

**Ce que cela démontre** :

Le système est capable de gérer un service avec performance variable :

- Les requêtes rapides passent normalement
- Les requêtes lentes sont timeout et fallback est utilisé
- L'utilisateur a toujours une réponse, même si parfois dégradée

#### Test 3 : Mode Intermittent (Pics de Charge)

**Objectif** : Simuler un service qui a des pics de charge (parfois rapide, parfois lent).

**Configuration** :

```json
"LatencySimulation": {
"Enabled": true,
"MinDelaySeconds": 5,
"MaxDelaySeconds": 7,
"FailureRate": 0.0,
"IntermittentMode": true,
"IntermittentFailureRate": 0.3
}
```

**Explication** :

- `IntermittentMode: true` : Le service alterne entre rapide et lent
- `IntermittentFailureRate: 0.3` : 30% des requêtes seront lentes (5-7s)
- Les 70% restantes seront très rapides (< 100ms)

**Procédure** :

1. **Redémarrer le Product Service**

2. **Faire 20 appels GET /api/products/1**

3. **Observer** :

```
[SIMULATION] Mode intermittent : requête rapide pour le produit 1
info: HTTP GET succeeded in 23ms

[SIMULATION] Ajout d'une latence de 5892ms pour le produit 1
warn: HTTP GET request failed after 3000ms (timeout)

[SIMULATION] Mode intermittent : requête rapide pour le produit 1
info: HTTP GET succeeded in 18ms

[SIMULATION] Mode intermittent : requête rapide pour le produit 1
info: HTTP GET succeeded in 31ms

[SIMULATION] Ajout d'une latence de 6234ms pour le produit 1
warn: HTTP GET request failed after 3000ms (timeout)
```

**Statistiques attendues sur 20 requêtes** :

- ~14 requêtes rapides (70%) : succès en < 100ms
- ~6 requêtes lentes (30%) : timeout après 3s, puis retry, puis fallback

**Analyse** :

Cela simule un service qui est parfois surchargé (comme une base de données qui fait un vacuum, ou un service qui fait
un garbage collection).

**Ce que cela démontre** :

1. **Le système s'adapte dynamiquement**
    - Les requêtes rapides passent normalement
    - Les requêtes lentes déclenchent les mécanismes de résilience

2. **Le Circuit Breaker observe le pattern**
    - Avec 30% d'échecs, on atteint pas les 50% nécessaires pour ouvrir le circuit
    - Le système continue de fonctionner en mode dégradé partiel

3. **Mix de données réelles et cachées**
    - 70% des réponses viennent du vrai service (données fraîches)
    - 30% viennent du cache (données un peu anciennes)
    - C'est mieux que 100% de cache (service complètement mort)

#### Test 4 : Échecs Complets Aléatoires

**Objectif** : Simuler un service très instable qui échoue souvent.

**Configuration** :

```json
"LatencySimulation": {
"Enabled": true,
"MinDelaySeconds": 2,
"MaxDelaySeconds": 4,
"FailureRate": 0.6,
"IntermittentMode": false
}
```

**Explication** :

- `FailureRate: 0.6` : 60% des requêtes échoueront complètement (HTTP 503)
- Les 40% restantes auront une latence de 2-4s

**Procédure** :

1. **Redémarrer le Product Service**

2. **Faire 10 appels GET /api/products/1**

3. **Observer** :

```
[SIMULATION] Échec simulé pour le produit 1
warn: HTTP GET failed with 503 Service Unavailable
[PRODUCT RETRY] Tentative #1...

[SIMULATION] Ajout d'une latence de 3124ms pour le produit 1
info: HTTP GET succeeded in 3124ms

[SIMULATION] Échec simulé pour le produit 1
warn: HTTP GET failed with 503 Service Unavailable

[SIMULATION] Échec simulé pour le produit 1
warn: HTTP GET failed with 503 Service Unavailable

[SIMULATION] Échec simulé pour le produit 1
warn: HTTP GET failed with 503 Service Unavailable
[PRODUCT CIRCUIT BREAKER] *** CIRCUIT OUVERT ***
```

**Observations attendues** :

- Environ 60% d'échecs (HTTP 503)
- Environ 40% de succès (mais lent, 2-4s)
- **Après quelques appels, le Circuit Breaker s'ouvre** (> 50% d'échecs)
- Une fois le circuit ouvert, toutes les requêtes suivantes utilisent le fallback immédiatement

**Ce que cela démontre** :

1. **Le Circuit Breaker protège contre un service très instable**
    - Dès que 50% d'échecs sont détectés, le circuit s'ouvre
    - Évite de continuer à bombarder un service défaillant

2. **Le Retry peut parfois sauver la situation**
    - Sur les 60% d'échecs, certains peuvent réussir au retry
    - Mais après 3 tentatives, si ça échoue toujours, on abandonne

3. **Le Fallback est essentiel**
    - Sans fallback, 60% des requêtes échoueraient
    - Avec fallback, 100% des requêtes retournent des données (réelles ou cachées)

#### Test 5 : Retour à la Normale

**Objectif** : Observer le rétablissement automatique quand le service redevient normal.

**Procédure** :

1. **Après le Test 4** (circuit ouvert avec FailureRate: 0.6)

2. **Modifier la configuration** pour simuler un retour à la normale :

```json
"LatencySimulation": {
"Enabled": true,
"MinDelaySeconds": 0.1,
"MaxDelaySeconds": 0.5,
"FailureRate": 0.0,
"IntermittentMode": false
}
```

3. **Redémarrer le Product Service** (sans redémarrer Order Service)

4. **Attendre 20 secondes** (BreakDuration du circuit)

5. **Faire un appel GET /api/products/1**

**Observation attendue** :

```
[PRODUCT CIRCUIT BREAKER] ... Circuit semi-ouvert ...
[SIMULATION] Ajout d'une latence de 234ms pour le produit 1
info: HTTP GET succeeded in 234ms
[PRODUCT CIRCUIT BREAKER] --- Circuit fermé ---
```

6. **Faire plusieurs appels successifs**

**Observation** :

- Tous réussissent rapidement (< 500ms)
- Pas de timeout, pas de retry, pas de fallback
- Le système est complètement rétabli

**Ce que cela démontre** :

Le système détecte automatiquement quand un service se rétablit et revient au comportement normal sans intervention
humaine.

### Désactiver la Simulation

Une fois vos tests terminés, n'oubliez pas de désactiver la simulation :

```json
"LatencySimulation": {
"Enabled": false
}
```

Ou supprimez complètement le code de simulation du contrôleur.

### Points Clés à Retenir {id="points-cl-s-retenir_1"}

1. **La simulation permet des tests reproductibles**
    - Vous contrôlez exactement le comportement
    - Pas besoin d'attendre de vraies pannes

2. **Les patterns travaillent ensemble**
    - Timeout détecte les services lents
    - Retry tente de récupérer
    - Circuit Breaker arrête les tentatives inutiles
    - Fallback fournit une alternative

3. **La configuration doit être adaptée au contexte**
    - Service critique → timeout court, fallback obligatoire
    - Service non-critique → timeout plus long, peut échouer

4. **Le monitoring est crucial**
    - Logger toutes les activations de patterns
    - Mesurer les temps de réponse
    - Suivre les taux d'utilisation du fallback

---

## Étape 6 : Health Checks {id="tape-6-health-checks_1"}



### Objectif {id="objectif_1"}

Ajouter des Health Checks pour surveiller l'état de chaque service et de ses dépendances (base de données, message
broker, etc.).

### Contexte Théorique {id="contexte-th-orique_1"}

#### Qu'est-ce qu'un Health Check ?

Un Health Check est un endpoint HTTP (généralement `/health`) qui retourne l'état de santé d'un service. C'est comme
un "check-up médical" automatisé pour votre application.

**Réponse typique** :

```json
{
  "status": "Healthy",
  // ou "Unhealthy" ou "Degraded"
  "totalDuration": "00:00:00.0123456",
  "entries": {
    "database": {
      "status": "Healthy",
      "description": "Database connection OK",
      "duration": "00:00:00.0080000"
    },
    "rabbitmq": {
      "status": "Healthy",
      "description": "RabbitMQ connection OK",
      "duration": "00:00:00.0043210"
    }
  }
}
```

#### Pourquoi les Health Checks ?

**1. Pour les orchestrateurs (Kubernetes, Docker Swarm)**

Les orchestrateurs utilisent les health checks pour :

- Détecter quand un conteneur est prêt à recevoir du trafic (readiness probe)
- Détecter quand un conteneur est mort et doit être redémarré (liveness probe)
- Décider où router le trafic (load balancing)

```yaml
# Exemple Kubernetes
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10
```

**2. Pour les load balancers**

- Ne router le trafic que vers les instances saines
- Retirer automatiquement les instances malades
- Réintégrer automatiquement les instances rétablies

**3. Pour le monitoring**

- Alerter les ops quand un service est "Unhealthy"
- Créer des dashboards montrant l'état de tous les services
- Suivre l'historique de santé (combien de temps down ? quelle fréquence ?)

**4. Pour le debugging**

- Identifier rapidement quel composant est défaillant
- Voir les dépendances d'un service (database, cache, APIs externes)
- Diagnostiquer les problèmes de configuration

#### Types de Health Checks

**1. Self Health Check (Santé Propre)**

- Le service vérifie sa propre santé
- Peut-il démarrer ? Ses routes sont-elles configurées ?
- Ses workers sont-ils vivants ?

**2. Dependency Health Check (Dépendances)**

- Base de données accessible ?
- Message broker connecté ?
- APIs externes répondent ?

**3. Functional Health Check (Fonctionnel)**

- Peut-on exécuter une opération basique ?
- Exemple : lire/écrire dans la base de données
- Peut-on publier/consommer un message ?

### Instructions Détaillées

#### Étape 6.1 : Installer les Packages

##### 1. Installer les packages dans tous les services

Dans **OrderService** :

```bash
cd OrderService
dotnet add package Microsoft.Extensions.Diagnostics.HealthChecks
dotnet add package Microsoft.Extensions.Diagnostics.HealthChecks.EntityFrameworkCore
dotnet add package AspNetCore.HealthChecks.Rabbitmq
```

Dans **ProductService** :

```bash
cd ProductService
dotnet add package Microsoft.Extensions.Diagnostics.HealthChecks
dotnet add package Microsoft.Extensions.Diagnostics.HealthChecks.EntityFrameworkCore
```

Dans **PaymentService** :

```bash
cd PaymentService
dotnet add package Microsoft.Extensions.Diagnostics.HealthChecks
```

**Explication des packages** :

- `Microsoft.Extensions.Diagnostics.HealthChecks` : Package de base
- `Microsoft.Extensions.Diagnostics.HealthChecks.EntityFrameworkCore` : Health checks pour EF Core
- `AspNetCore.HealthChecks.Rabbitmq` : Health checks pour RabbitMQ

Il existe des packages pour presque toutes les dépendances :

- Redis : `AspNetCore.HealthChecks.Redis`
- SQL Server : `AspNetCore.HealthChecks.SqlServer`
- MongoDB : `AspNetCore.HealthChecks.MongoDB`
- Elasticsearch : `AspNetCore.HealthChecks.Elasticsearch`
- etc.

#### Étape 6.2 : Configurer OrderService

##### 1. Ouvrir OrderService/Program.cs

##### 2. Configurer les Health Checks

```c#
// ============================================================
// HEALTH CHECKS
// ============================================================
// Les health checks permettent de surveiller l'état du service
// et de ses dépendances

builder.Services.AddHealthChecks()
    // Check de la base de données
    // Vérifie qu'on peut se connecter et exécuter une requête simple
    .AddDbContextCheck<OrderDbContext>(
        name: "database",
        failureStatus: HealthStatus.Unhealthy,
        tags: new[] { "db", "sql" })
    
    // Check de RabbitMQ
    // Vérifie qu'on peut se connecter au broker
    .AddRabbitMQ(
        rabbitConnectionString: builder.Configuration.GetConnectionString("RabbitMQ") 
            ?? "amqp://guest:guest@localhost:5672",
        name: "rabbitmq",
        failureStatus: HealthStatus.Unhealthy,
        tags: new[] { "messaging", "rabbitmq" })
    
    // Check personnalisé pour le Product Service
    // Vérifie qu'on peut appeler le Product Service
    .AddCheck("product-service", () =>
    {
        try
        {
            // Tentative d'appel au health check du Product Service
            // Note : En production, utilisez un HttpClient injecté
            using var client = new HttpClient { Timeout = TimeSpan.FromSeconds(5) };
            var response = client.GetAsync("http://localhost:5002/health").Result;
            
            if (response.IsSuccessStatusCode)
            {
                return HealthCheckResult.Healthy("Product Service is reachable");
            }
            else
            {
                return HealthCheckResult.Degraded(
                    $"Product Service returned {response.StatusCode}");
            }
        }
        catch (Exception ex)
        {
            return HealthCheckResult.Unhealthy(
                "Product Service is unreachable",
                ex);
        }
    }, tags: new[] { "dependencies", "product" })
    
    // Check personnalisé pour le Payment Service
    .AddCheck("payment-service", () =>
    {
        try
        {
            using var client = new HttpClient { Timeout = TimeSpan.FromSeconds(5) };
            var response = client.GetAsync("http://localhost:5003/health").Result;
            
            if (response.IsSuccessStatusCode)
            {
                return HealthCheckResult.Healthy("Payment Service is reachable");
            }
            else
            {
                return HealthCheckResult.Degraded(
                    $"Payment Service returned {response.StatusCode}");
            }
        }
        catch (Exception ex)
        {
            return HealthCheckResult.Unhealthy(
                "Payment Service is unreachable",
                ex);
        }
    }, tags: new[] { "dependencies", "payment" });

// ... (plus bas dans le fichier, après app.Build())

// ============================================================
// ENDPOINTS HEALTH CHECKS
// ============================================================

// Endpoint principal : check de tout
app.MapHealthChecks("/health", new HealthCheckOptions
{
    // Réponse détaillée en JSON
    ResponseWriter = async (context, report) =>
    {
        context.Response.ContentType = "application/json";
        
        var result = new
        {
            status = report.Status.ToString(),
            totalDuration = report.TotalDuration.ToString(),
            timestamp = DateTime.UtcNow,
            entries = report.Entries.Select(e => new
            {
                name = e.Key,
                status = e.Value.Status.ToString(),
                description = e.Value.Description,
                duration = e.Value.Duration.ToString(),
                exception = e.Value.Exception?.Message,
                data = e.Value.Data
            })
        };
        
        await context.Response.WriteAsJsonAsync(result);
    }
});

// Endpoint léger : check rapide (sans dépendances)
// Utile pour les load balancers qui font des checks fréquents
app.MapHealthChecks("/health/ready", new HealthCheckOptions
{
    // Ne vérifie que les checks avec le tag "ready"
    Predicate = check => check.Tags.Contains("ready")
});

// Endpoint pour les checks de bases de données uniquement
app.MapHealthChecks("/health/db", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("db")
});
```

#### Étape 6.3 : Configurer ProductService

##### 1. Ouvrir ProductService/Program.cs

##### 2. Ajouter les Health Checks

```c#
// Health Checks pour Product Service
builder.Services.AddHealthChecks()
    .AddDbContextCheck<ProductDbContext>(
        name: "database",
        failureStatus: HealthStatus.Unhealthy,
        tags: new[] { "db", "sql", "ready" });

// ... (après app.Build())

// Endpoint health check
app.MapHealthChecks("/health", new HealthCheckOptions
{
    ResponseWriter = async (context, report) =>
    {
        context.Response.ContentType = "application/json";
        
        var result = new
        {
            status = report.Status.ToString(),
            totalDuration = report.TotalDuration.ToString(),
            timestamp = DateTime.UtcNow,
            service = "ProductService",
            entries = report.Entries.Select(e => new
            {
                name = e.Key,
                status = e.Value.Status.ToString(),
                description = e.Value.Description,
                duration = e.Value.Duration.ToString()
            })
        };
        
        await context.Response.WriteAsJsonAsync(result);
    }
});

app.MapHealthChecks("/health/ready", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("ready")
});
```

#### Étape 6.4 : Configurer PaymentService

##### 1. Ouvrir PaymentService/Program.cs

##### 2. Ajouter les Health Checks

```c#
// Health Checks pour Payment Service
// Le Payment Service n'a pas de base de données dans notre exemple
// On ajoute juste un check basique
builder.Services.AddHealthChecks()
    .AddCheck("self", () =>
    {
        // Check basique : le service est-il vivant ?
        return HealthCheckResult.Healthy("Payment Service is running");
    }, tags: new[] { "ready" });

// ... (après app.Build())

// Endpoint health check
app.MapHealthChecks("/health", new HealthCheckOptions
{
    ResponseWriter = async (context, report) =>
    {
        context.Response.ContentType = "application/json";
        
        var result = new
        {
            status = report.Status.ToString(),
            totalDuration = report.TotalDuration.ToString(),
            timestamp = DateTime.UtcNow,
            service = "PaymentService",
            entries = report.Entries.Select(e => new
            {
                name = e.Key,
                status = e.Value.Status.ToString(),
                description = e.Value.Description,
                duration = e.Value.Duration.ToString()
            })
        };
        
        await context.Response.WriteAsJsonAsync(result);
    }
});
```

#### Étape 6.5 : Reconstruire et Redémarrer Tous les Services

```bash
# Dans chaque dossier de service
dotnet build
dotnet run
```

### Test de Validation

#### Test 1 : Tous les Services Sains

**Procédure** :

1. **S'assurer que tous les services sont démarrés** :
    - OrderService (port 5001)
    - ProductService (port 5002)
    - PaymentService (port 5003)
    - Base de données SQL Server
    - RabbitMQ

2. **Ouvrir dans le navigateur** :
    - `http://localhost:5001/health` (Order Service)
    - `http://localhost:5002/health` (Product Service)
    - `http://localhost:5003/health` (Payment Service)

3. **Observer les réponses** :

**Order Service** (`http://localhost:5001/health`) :

```json
{
  "status": "Healthy",
  "totalDuration": "00:00:00.0234567",
  "timestamp": "2026-02-03T12:45:30Z",
  "entries": [
    {
      "name": "database",
      "status": "Healthy",
      "description": "Database connection OK",
      "duration": "00:00:00.0120000"
    },
    {
      "name": "rabbitmq",
      "status": "Healthy",
      "description": "RabbitMQ connection OK",
      "duration": "00:00:00.0080000"
    },
    {
      "name": "product-service",
      "status": "Healthy",
      "description": "Product Service is reachable",
      "duration": "00:00:00.0200000"
    },
    {
      "name": "payment-service",
      "status": "Healthy",
      "description": "Payment Service is reachable",
      "duration": "00:00:00.0180000"
    }
  ]
}
```

**Product Service** (`http://localhost:5002/health`) :

```json
{
  "status": "Healthy",
  "totalDuration": "00:00:00.0123456",
  "timestamp": "2026-02-03T12:45:31Z",
  "service": "ProductService",
  "entries": [
    {
      "name": "database",
      "status": "Healthy",
      "description": "Database connection OK",
      "duration": "00:00:00.0110000"
    }
  ]
}
```

**Payment Service** (`http://localhost:5003/health`) :

```json
{
  "status": "Healthy",
  "totalDuration": "00:00:00.0001234",
  "timestamp": "2026-02-03T12:45:32Z",
  "service": "PaymentService",
  "entries": [
    {
      "name": "self",
      "status": "Healthy",
      "description": "Payment Service is running",
      "duration": "00:00:00.0000100"
    }
  ]
}
```

#### Test 2 : Base de Données Indisponible

**Procédure** :

1. **Arrêter SQL Server** (ou modifier la connection string pour la rendre invalide)

2. **Recharger** `http://localhost:5001/health`

3. **Observer la réponse** :

```json
{
  "status": "Unhealthy",
  // ← Statut global change
  "totalDuration": "00:00:05.0123456",
  // ← Plus long (timeout)
  "timestamp": "2026-02-03T12:50:00Z",
  "entries": [
    {
      "name": "database",
      "status": "Unhealthy",
      // ← Check spécifique échoué
      "description": "Failed to connect to database",
      "duration": "00:00:05.0000000",
      "exception": "Unable to connect to any of the specified MySQL hosts."
    },
    {
      "name": "rabbitmq",
      "status": "Healthy",
      // ← Autres checks toujours OK
      "description": "RabbitMQ connection OK",
      "duration": "00:00:00.0080000"
    },
    {
      "name": "product-service",
      "status": "Healthy",
      "description": "Product Service is reachable",
      "duration": "00:00:00.0200000"
    },
    {
      "name": "payment-service",
      "status": "Healthy",
      "description": "Payment Service is reachable",
      "duration": "00:00:00.0180000"
    }
  ]
}
```

**Code HTTP** : 503 Service Unavailable (au lieu de 200 OK)

**Ce que cela démontre** :

- Le health check détecte précisément quel composant est défaillant
- Le statut global devient "Unhealthy"
- Un orchestrateur Kubernetes pourrait redémarrer le pod
- Un load balancer pourrait retirer cette instance du pool

#### Test 3 : RabbitMQ Indisponible

**Procédure** :

1. **Arrêter RabbitMQ** :
   ```bash
   # Avec Docker
   docker stop rabbitmq
   
   # Ou avec le service
   sudo systemctl stop rabbitmq-server
   ```

2. **Recharger** `http://localhost:5001/health`

3. **Observer** :

```json
{
  "status": "Unhealthy",
  "totalDuration": "00:00:05.0456789",
  "timestamp": "2026-02-03T12:55:00Z",
  "entries": [
    {
      "name": "database",
      "status": "Healthy",
      "description": "Database connection OK",
      "duration": "00:00:00.0120000"
    },
    {
      "name": "rabbitmq",
      "status": "Unhealthy",
      // ← RabbitMQ check échoué
      "description": "Failed to connect to RabbitMQ",
      "duration": "00:00:05.0000000",
      "exception": "None of the specified endpoints were reachable"
    },
    {
      "name": "product-service",
      "status": "Healthy",
      "description": "Product Service is reachable",
      "duration": "00:00:00.0200000"
    },
    {
      "name": "payment-service",
      "status": "Healthy",
      "description": "Payment Service is reachable",
      "duration": "00:00:00.0180000"
    }
  ]
}
```

#### Test 4 : Service Dépendant Indisponible

**Procédure** :

1. **Arrêter le Product Service** (Ctrl+C dans son terminal)

2. **Recharger** `http://localhost:5001/health`

3. **Observer** :

```json
{
  "status": "Unhealthy",
  "totalDuration": "00:00:05.0678901",
  "timestamp": "2026-02-03T13:00:00Z",
  "entries": [
    {
      "name": "database",
      "status": "Healthy",
      "description": "Database connection OK",
      "duration": "00:00:00.0120000"
    },
    {
      "name": "rabbitmq",
      "status": "Healthy",
      "description": "RabbitMQ connection OK",
      "duration": "00:00:00.0080000"
    },
    {
      "name": "product-service",
      "status": "Unhealthy",
      // ← Product Service check échoué
      "description": "Product Service is unreachable",
      "duration": "00:00:05.0000000",
      "exception": "Connection refused"
    },
    {
      "name": "payment-service",
      "status": "Healthy",
      "description": "Payment Service is reachable",
      "duration": "00:00:00.0180000"
    }
  ]
}
```

**Ce que cela démontre** :

Même si Order Service fonctionne (base de données OK, RabbitMQ OK), il est considéré "Unhealthy" parce qu'une de ses
dépendances (Product Service) est morte.

**Question** : Est-ce le bon comportement ?

Cela dépend :

- Si Product Service est ESSENTIEL → Oui, Order Service devrait être "Unhealthy"
- Si on a un Fallback → Peut-être que "Degraded" serait plus approprié

#### Test 5 : Endpoint /health/ready (Readiness Probe)

**Procédure** :

1. **Arrêter le Product Service**

2. **Comparer** :
    - `http://localhost:5001/health` → "Unhealthy" (Product Service manquant)
    - `http://localhost:5001/health/ready` → "Healthy" (checks avec tag "ready" OK)

**Utilité** :

- `/health` : Pour détecter les problèmes (liveness)
- `/health/ready` : Pour savoir si le service peut recevoir du trafic (readiness)

Dans Kubernetes :

```yaml
livenessProbe: # Redémarre le pod si échoue
  httpGet:
    path: /health/ready

readinessProbe: # Retire du load balancer si échoue
  httpGet:
    path: /health
```

### Health Checks dans un Dashboard

En production, vous intégreriez les health checks avec un système de monitoring :

**Avec Prometheus + Grafana** :

1. Installer le package `AspNetCore.HealthChecks.Publisher.Prometheus`
2. Configurer :

```c#
builder.Services.AddHealthChecksUI()
    .AddInMemoryStorage();

app.MapHealthChecksUI();
```

3. Accéder au UI : `http://localhost:5001/healthchecks-ui`

**Avec Azure Application Insights** :

Les health checks peuvent être automatiquement remontés comme métriques.

**Avec Datadog** :

Datadog peut scraper les endpoints /health et créer des alertes.

### Points Clés à Retenir

1. **Health Checks = Visibilité**
    - Savoir instantanément l'état de tous les services
    - Identifier rapidement les problèmes

2. **Checks Différenciés**
    - `/health` : Check complet (toutes dépendances)
    - `/health/ready` : Check léger (service prêt)
    - `/health/live` : Check minimal (service vivant)

3. **Tags pour Organisation**
    - Grouper les checks par catégorie
    - Filtrer selon le contexte

4. **Intégration Orchestrateur**
    - Kubernetes utilise les health checks pour gérer les pods
    - Load balancers pour router le trafic

---

## Validation Finale du LAB 4

### Checklist Complète

Vérifiez que vous avez bien complété toutes les étapes :

#### Étape 1 : Installation des Packages

- [ ] Package Microsoft.Extensions.Http.Resilience installé sur OrderService
- [ ] Package Microsoft.Extensions.Resilience installé sur OrderService
- [ ] Package Microsoft.Extensions.Http.Resilience installé sur ProductService
- [ ] Package Microsoft.Extensions.Resilience installé sur ProductService
- [ ] Les packages apparaissent dans les fichiers .csproj
- [ ] `dotnet restore` fonctionne sans erreur

#### Étape 2 : Pipeline Standard

- [ ] Le pipeline standard est configuré sur le client Product Service
- [ ] Le Order Service se compile et démarre sans erreur
- [ ] Test avec Product Service arrêté : 3 retries observés dans les logs
- [ ] Test avec Product Service arrêté : timeouts de 30s observés
- [ ] Test avec redémarrage pendant retry : récupération automatique fonctionne

#### Étape 3 : Pipeline Personnalisé Payment

- [ ] Le pipeline personnalisé est configuré sur le client Payment Service
- [ ] Timeout de 5 secondes configuré
- [ ] 3 retries avec backoff exponentiel et jitter configurés
- [ ] Circuit Breaker configuré (FailureRatio: 0.5, MinimumThroughput: 5, BreakDuration: 30s)
- [ ] Logs des retries affichés correctement
- [ ] Logs des changements d'état du Circuit Breaker affichés
- [ ] Test : 6 appels avec Payment Service arrêté → circuit s'ouvre au 6ème
- [ ] Test : Appels suivants avec circuit ouvert → rejet immédiat (<1s)
- [ ] Test : Après 30s, circuit passe en half-open
- [ ] Test : Avec service rétabli, circuit se ferme

#### Étape 4 : Fallback

- [ ] Classe ProductFallbackData créée avec cache en mémoire
- [ ] Au moins 3 produits dans le cache
- [ ] Fallback configuré dans le pipeline Product Service
- [ ] Fallback positionné en dernier (plus externe)
- [ ] Test avec Product Service arrêté : fallback activé
- [ ] Test : Réponse contient `isFromCache: true`
- [ ] Test : Réponse contient `cacheAgeMinutes`
- [ ] Test : Headers `X-Fallback-*` présents
- [ ] Test avec circuit ouvert : fallback immédiat (<1s)
- [ ] Test avec produit non caché : réponse dégradée mais pas d'erreur 500

#### Étape 5 : Simulation de Latence

- [ ] Classe LatencySimulationConfig créée
- [ ] Configuration dans appsettings.Development.json
- [ ] Code de simulation ajouté dans ProductsController
- [ ] Test latence fixe 5-6s : timeouts observés (timeout 3s < latence 5s)
- [ ] Test latence variable 1-7s : mix de succès et timeouts
- [ ] Test mode intermittent : 70% rapide, 30% lent
- [ ] Test avec FailureRate 0.6 : circuit s'ouvre après plusieurs échecs
- [ ] Simulation peut être activée/désactivée via configuration

#### Étape 6 : Health Checks

- [ ] Packages HealthChecks installés sur tous les services
- [ ] Health Checks configurés sur OrderService (database, rabbitmq, services)
- [ ] Health Checks configurés sur ProductService (database)
- [ ] Health Checks configurés sur PaymentService (self)
- [ ] Endpoint /health configuré sur tous les services
- [ ] Endpoint /health/ready configuré
- [ ] Test avec tous les services up : statut "Healthy"
- [ ] Test avec base de données arrêtée : statut "Unhealthy"
- [ ] Test avec RabbitMQ arrêté : statut "Unhealthy"
- [ ] Test avec Product Service arrêté : Order Service "Unhealthy"
- [ ] Réponses JSON détaillées avec durée de chaque check

### Tests de Bout en Bout

Pour valider que tout fonctionne ensemble, effectuez ce scénario complet :

**Scénario : Panne Complète puis Rétablissement**

1. **État Initial** : Tous les services fonctionnent
    - Faire un appel POST /api/orders
    - Vérifier : succès en <1 seconde
    - Vérifier /health : tous "Healthy"

2. **Panne Product Service**
    - Arrêter Product Service
    - Faire un appel POST /api/orders
    - Vérifier : succès après ~12s (avec fallback)
    - Vérifier : réponse contient des produits en cache
    - Faire 4 appels de plus
    - Vérifier : circuit s'ouvre, appels suivants en <1s

3. **Panne Payment Service**
    - Arrêter Payment Service (Product toujours arrêté)
    - Faire un appel POST /api/orders
    - Vérifier : échec après ~27s (pas de fallback pour Payment)
    - Faire 5 appels de plus
    - Vérifier : circuit Payment s'ouvre

4. **Vérifier Health Checks**
    - Vérifier /health de Order Service
    - Vérifier : "Unhealthy" avec détails des services manquants

5. **Rétablissement Progressif**
    - Redémarrer Product Service
    - Attendre 20s (BreakDuration Product)
    - Faire un appel → devrait réussir (circuit Product se referme)
    - Redémarrer Payment Service
    - Attendre 30s (BreakDuration Payment)
    - Faire un appel → devrait réussir complètement

6. **Vérification Finale**
    - Vérifier /health : tous "Healthy"
    - Faire plusieurs appels POST /api/orders
    - Vérifier : tous réussissent en <1s
    - Vérifier : pas de fallback, pas de retry dans les logs

**Si ce scénario fonctionne, félicitations ! Votre système est résilient.**

### Métriques de Succès

Votre implémentation est réussie si :

1. **Disponibilité** : Le système continue de fonctionner (même en mode dégradé) quand un service tombe
2. **Performance** : Les échecs sont détectés rapidement (timeout courts)
3. **Protection** : Les circuits ouverts protègent les services défaillants
4. **Récupération** : Le système se rétablit automatiquement sans intervention
5. **Visibilité** : Les logs et health checks permettent de diagnostiquer les problèmes
6. **Expérience Utilisateur** : L'utilisateur reçoit toujours une réponse (même si dégradée)

### Prochaines Étapes

Maintenant que vous avez un système résilient de base, vous pouvez :

1. **Ajouter des Métriques**
    - Prometheus pour collecter les métriques
    - Grafana pour visualiser les dashboards
    - Mesurer : taux d'utilisation du fallback, durée des circuits ouverts, etc.

2. **Ajouter des Alertes**
    - PagerDuty/Opsgenie pour alerter les ops
    - Alertes sur : circuit ouvert pendant >5min, >50% de fallback, etc.

3. **Tests de Charge**
    - JMeter/Gatling pour simuler des milliers d'utilisateurs
    - Observer le comportement sous stress
    - Ajuster les paramètres (timeouts, throughput, etc.)

4. **Chaos Engineering**
    - Chaos Monkey pour tuer aléatoirement des services
    - Vérifier que le système survit aux pannes aléatoires
    - Améliorer continuellement la résilience

5. **Rate Limiting**
    - Ajouter une limitation du débit pour protéger les services
    - Éviter les dénis de service accidentels

6. **Bulkhead Pattern**
    - Isoler les ressources par fonctionnalité
    - Empêcher qu'une fonctionnalité sature toutes les ressources

---

## Validation de votre compréhension

---

### Quiz (20 questions)

---

#### Section A — Patterns de résilience et ordre d'imbrication

##### **Question 1**

Quel est l'ordre correct des patterns dans le pipeline Polly, du plus interne au plus externe ?

- a) Timeout → Retry → Circuit Breaker → Fallback
- b) Retry → Timeout → Fallback → Circuit Breaker
- c) Fallback → Timeout → Retry → Circuit Breaker
- d) Circuit Breaker → Retry → Timeout → Fallback

##### Réponse 1 {collapsible="true"}

> **Réponse : a**
>
> L'ordre reflète la logique des poupées russes : le **Timeout** surveille chaque appel individuel ; le **Retry**
> l'entoure pour pouvoir relancer une nouvelle tentative bornée dans le temps après chaque échec ; le **Circuit Breaker**
> entoure le Retry pour observer toutes les tentatives et décider de couper si trop d'échecs s'accumulent ; le **Fallback
** est la poupée la plus grande et ne s'active que si tout le reste a échoué. Inverser cet ordre brise la logique : un
> Fallback interne s'activerait avant même que le Retry n'ait tenté quoi que ce soit.

---

##### **Question 2**

Pourquoi le Timeout est-il le pattern le plus interne du pipeline ?

- a) Parce qu'il est moins coûteux computationnellement que le Circuit Breaker
- b) Pour délimiter chaque tentative individuelle — le Retry l'entoure pour pouvoir lancer plusieurs tentatives, chacune
  bornée par ce timeout
- c) Parce que .NET impose que les timeouts soient enregistrés avant les autres patterns dans `AddResilienceHandler`
- d) Car les timeouts s'appliquent à la couche TCP et doivent être configurés avant les couches applicatives

##### Réponse 2 {collapsible="true"}

> **Réponse : b**
>
> Si le Timeout était à l'extérieur du Retry, il bornerait l'ensemble de la chaîne (toutes les tentatives comprises)
> plutôt que chaque appel individuel. Placé à l'intérieur, il garantit que chaque appel HTTP ne peut pas dépasser 5
> secondes (pour Payment) ou 3 secondes (pour Product). Le Retry décide ensuite si une nouvelle tentative bornée doit être
> lancée. Sans ce positionnement, un service très lent pourrait consommer le délai total sans même déclencher de retry.

---

##### **Question 3**

Quelle est la différence entre `AddStandardResilienceHandler()` et `AddResilienceHandler("nom", pipeline => ...)`?

- a) `AddStandardResilienceHandler` ne supporte pas le Circuit Breaker contrairement à la version nommée
- b) `AddResilienceHandler` est une version dépréciée de l'API, il faut préférer `AddStandardResilienceHandler`
- c) `AddStandardResilienceHandler` applique une configuration pré-définie par Microsoft (timeout 30s, 3 retries,
  circuit breaker 50%) adaptée à la majorité des cas ; `AddResilienceHandler` permet de personnaliser chaque paramètre
  pour les services avec des contraintes spécifiques
- d) Les deux méthodes sont identiques, seul le nom du pipeline diffère dans les logs

##### Réponse 3 {collapsible="true"}

> **Réponse : c**
>
> `AddStandardResilienceHandler()` est une "batterie incluse" : une seule ligne de code applique un pipeline complet
> avec des valeurs raisonnables pour des services REST standards. `AddResilienceHandler` donne le contrôle total : timeout
> de 5s au lieu de 30s pour le Payment, seulement 3 requêtes minimum avant ouverture du circuit, `OnRetry` personnalisé
> pour les logs, etc. Le pipeline standard est parfait pour le prototypage ou les services internes génériques ; le
> pipeline personnalisé est indispensable pour les services critiques.

---

##### **Question 4**

Dans quel scénario doit-on absolument éviter le pipeline standard et configurer un pipeline personnalisé ?

- a) Quand le service distant est hébergé en interne dans la même organisation
- b) Quand on est encore en phase de prototypage et que les SLAs ne sont pas définis
- c) Pour tous les services REST avec plus de 99% d'uptime mesuré
- d) Pour les services de paiement ou tout service critique avec des contraintes de latence strictes — le timeout de 30s
  du pipeline standard est inacceptable pour une transaction financière où chaque seconde compte

##### Réponse 4 {collapsible="true"}

> **Réponse : d**
>
> Le lab illustre exactement ce point : le pipeline Payment a un timeout de 5s (vs 30s standard) et un Circuit Breaker
> qui s'ouvre après seulement 5 requêtes minimum (vs 10). Pour un service de paiement, laisser un utilisateur attendre 30
> secondes avant de lui dire que le paiement a échoué est une expérience catastrophique. De plus, retenter 3 fois une
> transaction financière sans idempotence garantie peut créer des doubles débits. Le pipeline personnalisé permet
> d'adapter chaque paramètre aux exigences métier réelles.

---

#### Section B — Retry, Backoff exponentiel et Jitter

##### **Question 5**

Avec le pipeline Payment (timeout 5s, 3 retries, délais 1s/2s/4s), quelle est la durée maximale totale si le service ne
répond jamais ?

- a) Environ 27 secondes : 4 appels × 5s timeout + 3 délais de retry cumulés (~1s + ~2s + ~4s)
- b) Environ 5 secondes : seul le premier timeout s'applique, les retries sont abandonnés
- c) Environ 15 secondes : 3 retries × 5s de timeout chacun
- d) Environ 20 secondes : 4 appels × 5s timeout uniquement, sans compter les délais inter-retry

##### Réponse 5 {collapsible="true"}

> **Réponse : a**
>
> Le calcul détaillé du lab : tentative initiale (5s) + attente 1s + retry 1 (5s) + attente 2s + retry 2 (5s) + attente
> 4s + retry 3 (5s) = **27 secondes**. C'est précisément pour cette raison que le lab fait la distinction avec le pipeline
> standard qui totaliserait ~127 secondes dans le même scénario. Connaître cette durée maximale est critique pour
> dimensionner les timeouts HTTP globaux des clients et les SLAs exposés aux utilisateurs.

---

##### **Question 6**

À quoi sert `UseJitter = true` dans la configuration du Retry ?

- a) Pour augmenter progressivement la durée totale des retries à chaque appel successif
- b) Pour ajouter une variation aléatoire aux délais de retry, évitant que tous les clients simultanés retentent
  exactement au même moment et créent un pic de charge synchronisé sur le service qui se rétablit (phénomène "thundering
  herd")
- c) Pour réduire le premier délai de retry à zéro seconde et réessayer immédiatement
- d) Pour désactiver le backoff exponentiel et revenir à des délais de retry constants

##### Réponse 6 {collapsible="true"}

> **Réponse : b**
>
> Sans jitter, si 1000 requêtes échouent simultanément, tous les clients attendraient exactement 1 seconde puis
> réessaieraient en même temps, créant un spike qui risque de tuer le service en cours de rétablissement. Avec
`UseJitter = true`, les délais varient aléatoirement autour de la valeur nominale (ex: 0.75s à 1.25s pour le premier
> retry), distribuant naturellement la charge. C'est une pratique standard chez les grands opérateurs (Netflix, AWS) pour
> éviter les cascades d'échecs auto-amplifiantes.

---

##### **Question 7**

Que se passe-t-il si le Payment Service redémarre alors que le pipeline est en cours de retry sur la 2ème tentative ?

- a) La requête échoue définitivement car le timeout de la 1ère tentative était déjà atteint
- b) MassTransit intervient et republie automatiquement l'événement de paiement depuis la queue
- c) La 2ème ou 3ème tentative de retry trouve le service de nouveau disponible, la requête réussit et l'ordre est créé
  normalement — l'utilisateur ne voit jamais d'erreur
- d) Le pipeline lève une `RetryLimitExceededException` après que le premier retry ait échoué

##### Réponse 7 {collapsible="true"}

> **Réponse : c**
>
> C'est exactement le "Test 2 : Échec Transitoire" du lab. Le Retry est conçu précisément pour ce scénario : une panne
> courte (redémarrage, pic de charge momentané) pendant laquelle le premier appel échoue, mais un ou deux retries
> suffisent pour tomber sur le service rétabli. La fenêtre de 7 à 27 secondes couverte par les retries permet d'absorber
> la plupart des redémarrages applicatifs modernes (.NET démarre en quelques secondes). Sans Retry, 100% de ces requêtes
> échoueraient.

---

##### **Question 8**

Pourquoi le pipeline Product Service est-il configuré avec seulement 2 retries alors que le pipeline Payment en a 3 ?

- a) Parce que le Product Service est considéré moins critique que le Payment Service dans ShopFlow
- b) Parce que Polly limite les pipelines avec fallback à 2 retries maximum
- c) Pour réduire la consommation mémoire du pool de connexions HTTP dans `IHttpClientFactory`
- d) Parce que le Product Service dispose d'un fallback en cache — inutile d'attendre 27 secondes en insistant avec 3
  retries si on peut fournir des données dégradées proprement et rapidement en cas d'échec

##### Réponse 8 {collapsible="true"}

> **Réponse : d**
>
> La présence d'un fallback change radicalement la stratégie de retry. Sans fallback (Payment), on insiste le plus
> longtemps possible car un échec signifie une erreur visible pour l'utilisateur. Avec fallback (Product), on peut
> accepter d'échouer plus vite : 2 retries + timeout 3s = ~12 secondes max, puis le fallback prend le relais avec des
> données en cache. Prolonger inutilement les retries ne ferait que retarder l'activation du fallback qui aurait déjà pu
> fournir une réponse acceptable.

---

#### Section C — Circuit Breaker et ses états

##### **Question 9**

Avec `MinimumThroughput = 5` et `FailureRatio = 0.5`, combien d'appels sont nécessaires au minimum pour que le circuit
s'ouvre ?

- a) 6 appels — les 5 premiers établissent le seuil minimum de données statistiques, et c'est lors du 6ème (qui dépasse
  maintenant MinimumThroughput avec 100% d'échecs > 50%) que le circuit bascule en OPEN
- b) 3 appels — dès que le ratio de 50% est atteint, peu importe le nombre de requêtes
- c) 10 appels — la fenêtre SamplingDuration de 10 secondes doit être entièrement écoulée
- d) 5 appels — exactement le MinimumThroughput, ni plus ni moins

##### Réponse 9 {collapsible="true"}

> **Réponse : a**
>
> Le lab détaille ce comportement dans le "Test 3 : Ouverture du Circuit Breaker" : appels 1 à 5 génèrent des échecs
> mais le Circuit Breaker "observe et accumule" sans agir car il n'a pas encore assez de données (`< MinimumThroughput`).
> Au 6ème appel, le seuil de 5 est dépassé, le ratio est de 100% (bien au-delà de 50%), et le circuit s'ouvre. Ce
> mécanisme évite les faux positifs sur une poignée de requêtes : 2 erreurs sur 2 ≠ 2 erreurs sur 1000.

---

##### **Question 10**

Quelle est la différence de comportement entre un circuit en état OPEN et un circuit en état HALF-OPEN ?

- a) Un circuit OPEN ne rejette que 50% des requêtes aléatoirement ; un HALF-OPEN les rejette toutes sans exception
- b) Un circuit OPEN rejette immédiatement toutes les requêtes sans faire aucun appel HTTP ; un HALF-OPEN laisse passer
  exactement une requête de test — si elle réussit, le circuit se ferme, sinon il repasse OPEN pour 30 secondes
  supplémentaires
- c) Les états OPEN et HALF-OPEN sont deux noms pour le même comportement, la distinction est purement documentaire
- d) Un circuit HALF-OPEN applique les retries normalement comme en état CLOSED ; un OPEN court-circuite les retries

##### Réponse 10 {collapsible="true"}

> **Réponse : b**
>
> OPEN est l'état de protection totale : aucun appel HTTP n'est fait, les requêtes sont rejetées en quelques
> microsecondes via `BrokenCircuitException`. Après `BreakDuration` (30s), le circuit passe automatiquement en HALF-OPEN
> pour tester si le service s'est rétabli : il laisse passer une seule requête "sonde". Cette mécanique est élégante —
> elle protège le service défaillant tout en testant périodiquement son rétablissement sans intervention humaine, ce que
> le lab appelle "rétablissement automatique".

---

##### **Question 11**

Pourquoi le Product Service a-t-il un `BreakDuration` de 20 secondes alors que le Payment Service a 30 secondes ?

- a) Car les régulations financières imposent un minimum de 30 secondes d'isolation pour les services de paiement
- b) C'est une incohérence dans le lab, les deux devraient avoir la même valeur pour être comparables
- c) Parce que le Product Service dispose d'un fallback — si le circuit se referme trop tôt et que le service est encore
  instable, le fallback prend le relais sans erreur visible ; on peut donc tester le rétablissement plus fréquemment
- d) Parce que le timeout du Product Service est plus court (3s), ce qui compense mécaniquement avec un BreakDuration
  plus long

##### Réponse 11 {collapsible="true"}

> **Réponse : c**
>
> La présence d'un fallback réduit le risque d'un BreakDuration court. Pour le Payment Service sans fallback, un circuit
> qui se referme trop tôt expose directement l'utilisateur à une erreur si le service n'est pas encore stable. Pour le
> Product Service avec fallback, si le premier appel de test en état HALF-OPEN échoue, le fallback délivre des données en
> cache — le BreakDuration peut donc être plus agressif (20s) sans impacter l'expérience utilisateur.

---

##### **Question 12**

Comment configurer le Circuit Breaker pour déclencher une alerte quand il s'ouvre ?

- a) En implémentant `ICircuitBreakerEventHandler` et en l'enregistrant dans la DI
- b) En activant `AlertOnOpen = true` dans `CircuitBreakerStrategyOptions`
- c) En ajoutant un middleware ASP.NET Core qui intercepte les `BrokenCircuitException`
- d) Via le delegate `OnOpened` dans `CircuitBreakerStrategyOptions` — ce delegate `ValueTask`-retournant est appelé à
  chaque transition vers l'état OPEN, permettant d'envoyer une alerte (Slack, PagerDuty, métrique Prometheus, log
  structuré, etc.)

##### Réponse 12 {collapsible="true"}

> **Réponse : d**
>
> Le lab montre les trois delegates disponibles : `OnOpened` (circuit → OPEN), `OnClosed` (circuit → CLOSED),
`OnHalfOpened` (circuit → HALF-OPEN). Chacun reçoit un `args` avec des métadonnées sur l'événement et retourne un
`ValueTask` pour supporter les opérations asynchrones (envoi d'alerte réseau, écriture en base de monitoring). Dans un
> système de production, `OnOpened` est typiquement branché sur PagerDuty pour alerter les équipes ops et incrémenter des
> métriques Prometheus/Datadog.

---

#### Section D — Fallback et Cache de données dégradées

##### **Question 13**

Pourquoi `ProductFallbackData` utilise un `Dictionary<int, Product>` plutôt qu'une `List<Product>` pour stocker les
données en cache ?

- a) Pour une recherche en O(1) par ID — `TryGetValue(id)` exécute une seule opération de hachage en temps constant,
  contre O(n) pour une `List` qui doit comparer chaque élément jusqu'à trouver le bon
- b) Parce que `List` ne supporte pas les types nullables (`Product?`) en C# 8+
- c) Car Polly impose l'utilisation d'un `IDictionary` pour les sources de données de fallback
- d) Pour garantir l'ordre d'insertion et retrouver les produits dans l'ordre où ils ont été ajoutés au cache

##### Réponse 13 {collapsible="true"}

> **Réponse : a**
>
> Le lab mentionne explicitement ce choix de performance : `TryGetValue` fait une seule recherche dans la table de
> hachage (O(1)), contre deux opérations avec le pattern `ContainsKey` + accès indexé. Pour 4 produits la différence est
> négligeable, mais la classe a été conçue pour une montée en charge — avec 10 000 produits en cache, une recherche O(1)
> prend le même temps qu'avec 4, tandis qu'une `List` devrait potentiellement comparer 10 000 éléments. Le code commente
> même cette décision : "TryGetValue est plus performant que ContainsKey + accès au dictionnaire".

---

##### **Question 14**

Quelle est la conséquence concrète pour l'utilisateur si `IsFromCache = true` apparaît dans la réponse ?

- a) Le navigateur refuse d'afficher la réponse et force un rechargement de la page
- b) Le client applicatif peut détecter ce champ et adapter l'expérience — afficher un bandeau d'avertissement ("données
  potentiellement obsolètes"), désactiver le bouton "Ajouter au panier" si le stock affiché est inconnu, ou empêcher une
  validation de commande basée sur un prix en cache
- c) La réponse est automatiquement mise en cache par le navigateur et ne sera plus rechargée du serveur
- d) Le pipeline de résilience relance un retry immédiatement pour tenter d'obtenir les données fraîches en arrière-plan

##### Réponse 14 {collapsible="true"}

> **Réponse : b**
>
> `IsFromCache = true` est un contrat explicite de qualité de données. Le lab précise que ce champ est "CRUCIAL" car il
> permet au client de prendre des décisions informées : ne pas valider une commande sur un prix vieux de 4 heures,
> afficher "service momentanément indisponible" plutôt que laisser l'utilisateur penser que les données sont fraîches, ou
> désactiver des fonctionnalités nécessitant des données en temps réel. Sans ce champ, les données dégradées seraient
> indiscernables des données fraîches.

---

##### **Question 15**

Que retourne le Fallback si le produit demandé est absent du cache `ProductFallbackData` ?

- a) Une `KeyNotFoundException` qui remonte au client comme erreur HTTP 500
- b) `null`, que le contrôleur doit gérer explicitement pour retourner un 404
- c) Un objet structuré avec `Name = "Produit #X (Indisponible)"`, `Stock = 0`, `IsFromCache = true` et
  `Error = "PRODUCT_NOT_IN_CACHE"` — le principe étant que des données partielles sont préférables à une absence totale
  de réponse
- d) Le Circuit Breaker reprend la main et lève une `BrokenCircuitException` pour signaler l'impossibilité de servir la
  requête

##### Réponse 15 {collapsible="true"}

> **Réponse : c**
>
> Le lab applique le principe "dégradation gracieuse plutôt qu'échec total". Même sans données en cache, le Fallback
> retourne une réponse 200 structurée avec suffisamment d'informations pour que le client comprenne la situation et décide
> de son comportement. Le champ `Error = "PRODUCT_NOT_IN_CACHE"` est lisible par le client applicatif pour une gestion
> fine. Cette approche évite les erreurs 500 qui, en production, génèrent des alertes et dégradent les métriques de
> disponibilité.

---

##### **Question 16**

Pourquoi le Fallback doit-il être positionné en dernier dans le pipeline (le plus externe) ?

- a) Parce que `AddFallback` doit obligatoirement être le dernier appel de la chaîne fluente dans Polly
- b) Pour des raisons de performance : étant le moins coûteux, il joue le rôle de filtre initial avant les autres
  patterns
- c) Car il doit s'exécuter avant le Circuit Breaker pour avoir un résultat à retourner en cas d'échec
- d) Parce qu'il est la dernière ligne de défense : positionné à l'extérieur, il observe la sortie de toute la chaîne (
  Timeout + Retry + Circuit Breaker) et ne s'active que si aucun de ces patterns n'a réussi à obtenir une réponse réelle
  du service

##### Réponse 16 {collapsible="true"}

> **Réponse : d**
>
> L'ordre d'imbrication détermine l'ordre d'activation. Si le Fallback était à l'intérieur, il s'activerait avant même
> que le Retry ait tenté ses 2 tentatives supplémentaires — le cache serait utilisé dès le premier timeout sans essayer de
> récupérer. En étant à l'extérieur, le Fallback laisse le pipeline interne (Timeout → Retry → Circuit Breaker) faire son
> travail complet. Il n'intervient que si le pipeline interne, après toutes ses tentatives, n'a pas pu produire de réponse
> valide.

---

#### Section E — Simulation de latence et Health Checks

##### **Question 17**

Quel avantage la simulation de latence via `LatencySimulationConfig` offre-t-elle par rapport au simple fait d'arrêter
un service ?

- a) Elle permet de tester des pannes partielles et intermittentes impossibles à reproduire en arrêtant un service — un
  service "lent mais vivant" (latence 5s avec timeout 3s) est un scénario très différent d'un service mort, et c'est
  précisément ce que Timeout et Retry doivent gérer
- b) Elle consomme moins de ressources serveur qu'un service complètement arrêté
- c) Elle est techniquement obligatoire pour valider les pipelines Polly en environnement de développement
- d) Elle évite d'avoir à modifier la configuration du pipeline entre chaque test de scénario

##### Réponse 17 {collapsible="true"}

> **Réponse : a**
>
> Le lab identifie plusieurs types de pannes en production : service mort (arrêt total), service lent (latence >
> timeout), service intermittent (parfois rapide, parfois lent), service instable (60% d'échecs aléatoires). Arrêter un
> service ne couvre que le premier cas. `LatencySimulationConfig` avec `IntermittentMode`, `FailureRate` et
`MinDelaySeconds`/`MaxDelaySeconds` permet de tester les autres scénarios de manière reproductible et contrôlée — sans
> attendre que de vraies pannes surviennent en production.

---

##### **Question 18**

Avec `IntermittentMode = true` et `IntermittentFailureRate = 0.3`, comment le Circuit Breaker réagit-il après une série
de requêtes ?

- a) Il s'ouvre immédiatement car 30% d'échecs dépasse le seuil de FailureRatio de 0.5
- b) Il reste probablement fermé car 30% d'échecs ne dépasse pas le seuil de 50% — le système fonctionne en mode dégradé
  partiel avec 70% de données fraîches et 30% de données en cache, sans que le circuit ne coupe complètement
- c) Il passe directement en HALF-OPEN sans transiter par l'état OPEN
- d) Il s'ouvre après exactement 3 échecs consécutifs, indépendamment du taux global

##### Réponse 18 {collapsible="true"}

> **Réponse : b**
>
> Le lab commente ce comportement : "avec 30% d'échecs, on n'atteint pas les 50% nécessaires pour ouvrir le circuit — le
> système continue de fonctionner en mode dégradé partiel". C'est un scénario très réaliste de production : un service
> sous charge élevée répond parfois lentement mais pas toujours. Le mix résultant est 70% de données fraîches (rapides) +
> 30% de données en cache (via fallback après timeout), ce qui est préférable à un circuit ouvert qui forcerait 100% de
> cache.

---

##### **Question 19**

Quelle est la différence entre les endpoints `/health`, `/health/ready` et `/health/db` sur Order Service ?

- a) Les trois endpoints retournent exactement les mêmes données, c'est uniquement une convention de nommage pour les
  équipes ops
- b) `/health/ready` vérifie uniquement si l'application a démarré ; `/health` et `/health/db` vérifient les dépendances
- c) `/health` exécute tous les checks (DB, RabbitMQ, Product Service, Payment Service) ; `/health/ready` n'exécute que
  les checks portant le tag `"ready"` pour les load balancers qui font des checks fréquents ; `/health/db` ne filtre que
  les checks tagués `"db"` pour un diagnostic ciblé
- d) `/health/ready` est un endpoint réservé exclusivement aux sondes Kubernetes et retourne une erreur 403 si appelé
  manuellement

##### Réponse 19 {collapsible="true"}

> **Réponse : c**
>
> La granularité des endpoints répond à des usages différents : `/health` est utilisé pour le monitoring global et le
> debugging (réponse JSON détaillée avec durée de chaque check) ; `/health/ready` est optimisé pour les load balancers qui
> appellent l'endpoint toutes les secondes — il ne vérifie que les checks essentiels tagués "ready" pour éviter de
> surcharger les dépendances avec des tests trop fréquents ; `/health/db` permet à un développeur de diagnostiquer
> isolément un problème de connectivité base de données sans déclencher les autres checks.

---

##### **Question 20**

Comment Kubernetes exploite-t-il les health checks d'une application .NET pour gérer ses pods ?

- a) Il parse les logs du pod et cherche des mots-clés comme "error", "exception" ou "fatal"
- b) Il surveille l'utilisation CPU et mémoire du pod et déduit son état de santé à partir de ces métriques
- c) Il tente une connexion TCP sur le port du pod toutes les 10 secondes sans appeler d'endpoint HTTP
- d) Via les `livenessProbe` et `readinessProbe` configurés dans le manifest YAML : si `/health` retourne Unhealthy sur
  la liveness, Kubernetes redémarre le pod ; si la readiness échoue, il l'exclut du load balancer sans le redémarrer —
  tout cela sans intervention humaine

##### Réponse 20 {collapsible="true"}

> **Réponse : d**
>
> Le lab montre l'exemple Kubernetes YAML avec
`httpGet: path: /health, port: 8080, initialDelaySeconds: 30, periodSeconds: 10`. La distinction liveness/readiness est
> fondamentale : la **liveness** détecte si le processus est bloqué (deadlock, fuite mémoire) et décide d'un redémarrage ;
> la **readiness** détecte si le service est temporairement indisponible (connexion DB en cours de rétablissement) et
> l'exclut du trafic entrant sans le tuer. C'est l'orchestration automatique de la résilience au niveau infrastructure,
> complémentaire aux patterns Polly au niveau applicatif.

---

### Exercices de modification (5 exercices)

> **Consigne :** Pour chaque exercice, l'étudiant indique les fichiers modifiés, justifie ses choix de configuration et
> commente les paramètres clés.

---

#### Exercice 1 — Configurer un pipeline de résilience pour un nouveau Inventory Service

**Énoncé**
Un `InventoryService` vient d'être ajouté à l'architecture ShopFlow. Il expose un endpoint
`GET /api/inventory/{productId}` pour vérifier la disponibilité du stock. Il n'existe pas de données de cache
disponibles pour ce service. Configurer un pipeline de résilience adapté dans `OrderService/Program.cs` avec les
contraintes suivantes : timeout de 4 secondes, 2 retries avec backoff exponentiel et jitter, circuit breaker qui s'ouvre
à 60% d'échecs après 8 requêtes minimum, break duration de 45 secondes. Justifier chaque valeur.

---

##### Correction 1 {collapsible="true"}

> **Fichier à modifier : `OrderService/Program.cs`**

```c#
builder.Services.AddHttpClient<IInventoryServiceClient, InventoryServiceClient>(
    client =>
    {
        client.BaseAddress = new Uri("http://localhost:5004");
    })
    .AddResilienceHandler("inventory-pipeline", pipeline =>
    {
        // Timeout : 4s — plus court que le standard (30s) car ce service
        // est interne et doit répondre rapidement ; sans fallback disponible,
        // on préfère échouer vite et clairement plutôt que bloquer longtemps
        pipeline.AddTimeout(TimeSpan.FromSeconds(4));

        // Retry : 2 tentatives avec backoff exponentiel + jitter
        // Seulement 2 retries (pas 3) car sans fallback, accumuler
        // 3 × 4s = 12s de latence visible par l'utilisateur est trop long
        pipeline.AddRetry(new RetryStrategyOptions
        {
            MaxRetryAttempts = 2,
            Delay = TimeSpan.FromSeconds(1),
            BackoffType = DelayBackoffType.Exponential,
            UseJitter = true, // Évite le thundering herd
            OnRetry = args =>
            {
                Console.WriteLine(
                    $"[INVENTORY RETRY] Tentative #{args.AttemptNumber} " +
                    $"après {args.RetryDelay.TotalSeconds:F1}s. " +
                    $"Raison : {args.Outcome.Exception?.Message}");
                return ValueTask.CompletedTask;
            }
        });

        // Circuit Breaker : seuil plus élevé (60% vs 50%) car les vérifications
        // de stock tolèrent plus d'incertitude qu'un paiement.
        // MinimumThroughput = 8 pour éviter les faux positifs sur peu de requêtes.
        // BreakDuration = 45s car sans fallback, un circuit trop impatient
        // bombarderait un service encore instable.
        pipeline.AddCircuitBreaker(new CircuitBreakerStrategyOptions
        {
            FailureRatio = 0.6,
            SamplingDuration = TimeSpan.FromSeconds(10),
            MinimumThroughput = 8,
            BreakDuration = TimeSpan.FromSeconds(45),
            OnOpened = args =>
            {
                Console.WriteLine(
                    "[INVENTORY CIRCUIT BREAKER] *** CIRCUIT OUVERT *** " +
                    "Le service Inventory est indisponible. " +
                    "Requêtes rejetées pendant 45 secondes.");
                return ValueTask.CompletedTask;
            },
            OnClosed = args =>
            {
                Console.WriteLine(
                    "[INVENTORY CIRCUIT BREAKER] --- Circuit fermé --- " +
                    "Le service Inventory est de nouveau disponible.");
                return ValueTask.CompletedTask;
            },
            OnHalfOpened = args =>
            {
                Console.WriteLine(
                    "[INVENTORY CIRCUIT BREAKER] ... Circuit semi-ouvert ... " +
                    "Test de rétablissement en cours.");
                return ValueTask.CompletedTask;
            }
        });

        // Pas de Fallback ici : sans données de cache disponibles,
        // un fallback retournerait des informations de stock incorrectes,
        // ce qui risquerait de valider des commandes pour des produits
        // épuisés — plus dangereux qu'une erreur explicite.
    });
```

> **Durée maximale dans le pire cas :** 4s + 1s + 4s + 2s + 4s = **15 secondes** (1 initial + 2 retries). C'est le
> compromis entre résilience et expérience utilisateur sans filet de sécurité cache.

---

#### Exercice 2 — Remplacer le cache statique par `IMemoryCache`

**Énoncé**
La classe `ProductFallbackData` utilise un `Dictionary` statique initialisé en dur au démarrage. Ce cache ne se met
jamais à jour automatiquement. Refactoriser le fallback pour utiliser `IMemoryCache` (injection de dépendances) : le
cache doit être alimenté à chaque appel réussi au Product Service, et chaque entrée doit expirer après 30 minutes.
Modifier la configuration du pipeline Product dans `Program.cs` en conséquence.

---

##### Correction 2 {collapsible="true"}

> **Étape 1 — Enregistrer `IMemoryCache` dans `Program.cs`**

```c#
// Ajouter avant la configuration des clients HTTP
builder.Services.AddMemoryCache();
```

> **Étape 2 — Créer le service de cache `ProductCacheService.cs`**

```c#
using Microsoft.Extensions.Caching.Memory;

public class ProductCacheService
{
    private readonly IMemoryCache _cache;
    private static readonly TimeSpan CacheExpiry = TimeSpan.FromMinutes(30);

    public ProductCacheService(IMemoryCache cache)
        => _cache = cache;

    public void Set(int productId, Product product)
    {
        var options = new MemoryCacheEntryOptions()
            .SetAbsoluteExpiration(CacheExpiry)
            .SetSlidingExpiration(TimeSpan.FromMinutes(10));

        _cache.Set($"product:{productId}", product, options);
        Console.WriteLine($"[CACHE] Produit {productId} mis en cache pour 30min");
    }

    public Product? Get(int productId)
        => _cache.TryGetValue($"product:{productId}", out Product? product)
            ? product
            : null;

    public TimeSpan? GetAge(int productId)
    {
        // IMemoryCache ne expose pas l'âge directement ;
        // stocker un timestamp séparé si nécessaire
        return _cache.TryGetValue($"product:{productId}:timestamp",
            out DateTime timestamp)
            ? DateTime.UtcNow - timestamp
            : null;
    }
}
```

```c#
// Enregistrer comme singleton (le cache est partagé dans toute l'application)
builder.Services.AddSingleton<ProductCacheService>();
```

> **Étape 3 — Mettre à jour le cache dans `ProductServiceClient.cs` après chaque succès**

```c#
public async Task<Product?> GetProductAsync(int productId)
{
    var response = await _httpClient.GetAsync($"/api/products/{productId}");
    response.EnsureSuccessStatusCode();
    var product = await response.Content.ReadFromJsonAsync<Product>();

    // Mettre à jour le cache à chaque succès
    if (product != null)
        _cacheService.Set(productId, product);

    return product;
}
```

> **Étape 4 — Modifier le `FallbackAction` dans `Program.cs`**

```c#
// Résoudre ProductCacheService depuis le container dans le pipeline
// (le pipeline est configuré au démarrage, on utilise une factory)
.AddResilienceHandler("product-pipeline", (pipeline, context) =>
{
    var cacheService = context.ServiceProvider
        .GetRequiredService<ProductCacheService>();

    // ... Timeout, Retry, Circuit Breaker inchangés ...

    pipeline.AddFallback(new FallbackStrategyOptions<HttpResponseMessage>
    {
        ShouldHandle = args => ValueTask.FromResult(true),
        FallbackAction = args =>
        {
            // Extraire l'ID depuis l'URL
            var uri = args.Outcome.Result?.RequestMessage?.RequestUri;
            int productId = 1;
            if (uri != null)
            {
                var last = uri.Segments.Last().TrimEnd('/');
                int.TryParse(last, out productId);
            }

            var cached = cacheService.Get(productId);
            var age = cacheService.GetAge(productId);

            Console.WriteLine(
                $"[PRODUCT FALLBACK] Cache IMemoryCache pour produit {productId}. " +
                $"Âge : {age?.TotalMinutes:F1}min");

            object data = cached != null
                ? new { cached.Id, cached.Name, cached.Price, cached.Stock,
                        IsFromCache = true, CacheAgeMinutes = age?.TotalMinutes ?? 0,
                        Warning = "Données potentiellement obsolètes" }
                : new { Id = productId, Name = $"Produit #{productId} (indisponible)",
                        Price = 0m, Stock = 0, IsFromCache = true,
                        Error = "PRODUCT_NOT_IN_CACHE" };

            var response = new HttpResponseMessage(System.Net.HttpStatusCode.OK)
            {
                Content = JsonContent.Create(data)
            };
            response.Headers.Add("X-Fallback-Source", "IMemoryCache");
            return ValueTask.FromResult(response);
        }
    });
});
```

> **Avantage par rapport au `Dictionary` statique :** le cache `IMemoryCache` expie automatiquement après 30 minutes (
> plus de données vieilles de plusieurs heures), se met à jour à chaque requête réussie, est géré par l'injection de
> dépendances (testable par mock), et peut être remplacé par `IDistributedCache` (Redis) pour les architectures
> multi-instances sans changer les interfaces.

---

#### Exercice 3 — Ajouter un Health Check personnalisé sur le nombre de commandes en attente

**Énoncé**
Ajouter un Health Check dans `OrderService` qui vérifie que le nombre de commandes en statut `"Pending"` depuis plus de 10
minutes ne dépasse pas 50. Si ce seuil est dépassé, le check doit retourner `Degraded` (et non `Unhealthy`) avec un
message indiquant le nombre exact. Ce check doit être taggué `"business"` pour être accessible via un endpoint
`/health/business`.

---

##### Correction 3 {collapsible="true"}

> **Fichier à créer : `OrderService/HealthChecks/PendingOrdersHealthCheck.cs`**

```c#
using Microsoft.Extensions.Diagnostics.HealthChecks;
using Microsoft.EntityFrameworkCore;

public class PendingOrdersHealthCheck : IHealthCheck
{
    private readonly OrderDbContext _dbContext;
    private const int MaxPendingOrders = 50;

    public PendingOrdersHealthCheck(OrderDbContext dbContext)
        => _dbContext = dbContext;

    public async Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context,
        CancellationToken cancellationToken = default)
    {
        try
        {
            var threshold = DateTime.UtcNow.AddMinutes(-10);

            var pendingCount = await _dbContext.Orders
                .CountAsync(o => o.Status == "Pending"
                              && o.CreatedAt < threshold,
                            cancellationToken);

            var data = new Dictionary<string, object>
            {
                ["pendingOrdersCount"] = pendingCount,
                ["threshold"] = MaxPendingOrders,
                ["checkTimestamp"] = DateTime.UtcNow
            };

            if (pendingCount > MaxPendingOrders)
            {
                return HealthCheckResult.Degraded(
                    description: $"{pendingCount} commandes en attente depuis >10min " +
                                 $"(seuil : {MaxPendingOrders}). " +
                                 "Possible blocage du pipeline de traitement.",
                    data: data);
            }

            return HealthCheckResult.Healthy(
                description: $"{pendingCount} commandes en attente (seuil : {MaxPendingOrders})",
                data: data);
        }
        catch (Exception ex)
        {
            return HealthCheckResult.Unhealthy(
                description: "Impossible d'interroger la base de données des commandes",
                exception: ex);
        }
    }
}
```

> **Modification dans `OrderService/Program.cs`**

```c#
builder.Services.AddHealthChecks()
    .AddDbContextCheck<OrderDbContext>(
        name: "database",
        failureStatus: HealthStatus.Unhealthy,
        tags: new[] { "db", "sql" })
    // ... autres checks existants ...
    .AddCheck<PendingOrdersHealthCheck>(
        name: "pending-orders",
        failureStatus: HealthStatus.Degraded, // Jamais Unhealthy, juste Degraded
        tags: new[] { "business" });           // Tag spécifique

// Endpoint dédié aux checks métier
app.MapHealthChecks("/health/business", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("business"),
    ResponseWriter = async (context, report) =>
    {
        context.Response.ContentType = "application/json";
        await context.Response.WriteAsJsonAsync(new
        {
            status = report.Status.ToString(),
            timestamp = DateTime.UtcNow,
            entries = report.Entries.Select(e => new
            {
                name = e.Key,
                status = e.Value.Status.ToString(),
                description = e.Value.Description,
                data = e.Value.Data
            })
        });
    }
});
```

> **Pourquoi `Degraded` et non `Unhealthy` ?** Un grand nombre de commandes bloquées est une anomalie métier qui
> nécessite une investigation, mais ce n'est pas une panne technique. `Unhealthy` déclencherait un redémarrage du pod par
> Kubernetes, ce qui n'aurait aucun effet sur les commandes bloquées. `Degraded` déclenche une alerte de monitoring sans
> impacter le load balancing ni provoquer des redémarrages inutiles.

---

#### Exercice 4 — Ajouter des métriques de retry dans une classe dédiée `ResilienceMetrics`

**Énoncé**
Actuellement, les événements de retry sont loggués via `Console.WriteLine`. Créer une classe `ResilienceMetrics`
singleton qui comptabilise : le nombre total de retries par service (Product / Payment), le nombre d'activations du
fallback, le nombre de fois où le circuit s'est ouvert. Exposer ces compteurs via un endpoint
`GET /api/metrics/resilience`. Brancher cette classe sur les delegates `OnRetry`, `OnOpened` et `FallbackAction` des
pipelines existants.

---

##### Correction 4 {collapsible="true"}

> **Fichier à créer : `OrderService/Resilience/ResilienceMetrics.cs`**

```c#
using System.Collections.Concurrent;

public class ResilienceMetrics
{
    // ConcurrentDictionary pour la thread-safety (plusieurs threads peuvent
    // incrémenter simultanément)
    private readonly ConcurrentDictionary<string, int> _retryCounters = new();
    private readonly ConcurrentDictionary<string, int> _circuitOpenCounters = new();
    private int _fallbackActivations = 0;

    public void IncrementRetry(string serviceName)
        => _retryCounters.AddOrUpdate(serviceName, 1, (_, count) => count + 1);

    public void IncrementCircuitOpen(string serviceName)
        => _circuitOpenCounters.AddOrUpdate(serviceName, 1, (_, count) => count + 1);

    public void IncrementFallback()
        => Interlocked.Increment(ref _fallbackActivations);

    public object GetSnapshot() => new
    {
        timestamp = DateTime.UtcNow,
        retries = _retryCounters,
        circuitBreakersOpened = _circuitOpenCounters,
        fallbackActivations = _fallbackActivations
    };
}
```

```c#
// Enregistrer comme singleton dans Program.cs
builder.Services.AddSingleton<ResilienceMetrics>();
```

> **Brancher dans `Program.cs` sur le pipeline Payment**

```c#
// Dans la configuration du pipeline Payment, récupérer ResilienceMetrics
.AddResilienceHandler("payment-pipeline", (pipeline, context) =>
{
    var metrics = context.ServiceProvider.GetRequiredService<ResilienceMetrics>();

    pipeline.AddTimeout(TimeSpan.FromSeconds(5));

    pipeline.AddRetry(new RetryStrategyOptions
    {
        // ...
        OnRetry = args =>
        {
            metrics.IncrementRetry("payment");
            Console.WriteLine($"[PAYMENT RETRY] Tentative #{args.AttemptNumber}");
            return ValueTask.CompletedTask;
        }
    });

    pipeline.AddCircuitBreaker(new CircuitBreakerStrategyOptions
    {
        // ...
        OnOpened = args =>
        {
            metrics.IncrementCircuitOpen("payment");
            Console.WriteLine("[PAYMENT CIRCUIT BREAKER] *** CIRCUIT OUVERT ***");
            return ValueTask.CompletedTask;
        }
    });
});
```

> **Exposer les métriques via un contrôleur `MetricsController.cs`**

```c#
[ApiController]
[Route("api/metrics")]
public class MetricsController : ControllerBase
{
    private readonly ResilienceMetrics _metrics;

    public MetricsController(ResilienceMetrics metrics)
        => _metrics = metrics;

    [HttpGet("resilience")]
    public IActionResult GetResilienceMetrics()
        => Ok(_metrics.GetSnapshot());
}
```

> **Résultat d'un appel à `GET /api/metrics/resilience` après une panne simulée :**

```json
{
  "timestamp": "2026-02-23T14:30:00Z",
  "retries": {
    "payment": 9,
    "product": 4
  },
  "circuitBreakersOpened": {
    "payment": 2,
    "product": 1
  },
  "fallbackActivations": 7
}
```

> **Pourquoi utiliser `ConcurrentDictionary` et `Interlocked.Increment` ?** Les pipelines de résilience s'exécutent sur
> des threads du pool de threads ASP.NET Core. Sans synchronisation, deux incréments simultanés pourraient se perdre (race
> condition). `ConcurrentDictionary.AddOrUpdate` et `Interlocked.Increment` garantissent des opérations atomiques sans
> verrou explicite.

---

#### Exercice 5 — Créer un Health Check agrégé avec seuil de dégradation partielle

**Énoncé**
Actuellement, si un seul service dépendant (Product ou Payment) est indisponible, le Health Check d'Order Service
retourne globalement `Unhealthy`. Implémenter une logique de dégradation partielle : si seulement le Product Service est
indisponible mais que le fallback cache est disponible (`ProductFallbackData` contient des entrées), retourner`Degraded`
plutôt qu'`Unhealthy`. Si le Payment Service est indisponible, retourner `Unhealthy`. Implémenter ce Health Check
personnalisé en remplaçant les checks inline existants.

---

##### Correction 5 {collapsible="true"}

> **Fichier à créer : `OrderService/HealthChecks/DependenciesHealthCheck.cs`**

```c#
using Microsoft.Extensions.Diagnostics.HealthChecks;

public class DependenciesHealthCheck : IHealthCheck
{
    private readonly ILogger<DependenciesHealthCheck> _logger;

    public DependenciesHealthCheck(ILogger<DependenciesHealthCheck> logger)
        => _logger = logger;

    public async Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context,
        CancellationToken cancellationToken = default)
    {
        bool productAvailable = await CheckServiceAsync(
            "http://localhost:5002/health", cancellationToken);
        bool paymentAvailable = await CheckServiceAsync(
            "http://localhost:5003/health", cancellationToken);

        // Cas 1 : tout fonctionne
        if (productAvailable && paymentAvailable)
        {
            return HealthCheckResult.Healthy(
                "Tous les services dépendants sont disponibles.",
                data: BuildData(productAvailable, paymentAvailable));
        }

        // Cas 2 : Payment indisponible → Unhealthy (pas de fallback)
        if (!paymentAvailable)
        {
            _logger.LogError("Health check: Payment Service indisponible — " +
                             "aucun fallback disponible.");
            return HealthCheckResult.Unhealthy(
                "Payment Service indisponible. Les commandes ne peuvent pas être traitées.",
                data: BuildData(productAvailable, paymentAvailable));
        }

        // Cas 3 : Product indisponible mais cache disponible → Degraded
        bool cacheAvailable = ProductFallbackData.GetAllCachedProducts().Count > 0;

        if (!productAvailable && cacheAvailable)
        {
            _logger.LogWarning("Health check: Product Service indisponible — " +
                               "fallback cache actif avec " +
                               $"{ProductFallbackData.GetAllCachedProducts().Count} produits.");
            return HealthCheckResult.Degraded(
                $"Product Service indisponible mais {ProductFallbackData.GetAllCachedProducts().Count} " +
                "produits disponibles en cache. Fonctionnement en mode dégradé.",
                data: BuildData(productAvailable, paymentAvailable,
                    cacheCount: ProductFallbackData.GetAllCachedProducts().Count));
        }

        // Cas 4 : Product indisponible et cache vide → Unhealthy
        return HealthCheckResult.Unhealthy(
            "Product Service indisponible et cache vide. " +
            "Impossible de répondre aux requêtes produits.",
            data: BuildData(productAvailable, paymentAvailable, cacheCount: 0));
    }

    private static async Task<bool> CheckServiceAsync(
        string url,
        CancellationToken cancellationToken)
    {
        try
        {
            using var client = new HttpClient { Timeout = TimeSpan.FromSeconds(3) };
            var response = await client.GetAsync(url, cancellationToken);
            return response.IsSuccessStatusCode;
        }
        catch
        {
            return false;
        }
    }

    private static Dictionary<string, object> BuildData(
        bool productOk,
        bool paymentOk,
        int cacheCount = -1)
    {
        var data = new Dictionary<string, object>
        {
            ["productServiceAvailable"] = productOk,
            ["paymentServiceAvailable"] = paymentOk,
            ["checkedAt"] = DateTime.UtcNow
        };
        if (cacheCount >= 0) data["cachedProductsCount"] = cacheCount;
        return data;
    }
}
```

> **Enregistrement dans `Program.cs`**

```c#
builder.Services.AddHealthChecks()
    .AddDbContextCheck<OrderDbContext>(
        name: "database",
        failureStatus: HealthStatus.Unhealthy,
        tags: new[] { "db", "sql" })
    .AddCheck<DependenciesHealthCheck>(
        name: "external-dependencies",
        // failureStatus ici est le statut par défaut si CheckHealthAsync lève une exception,
        // pas le statut retourné explicitement dans la méthode
        failureStatus: HealthStatus.Unhealthy,
        tags: new[] { "dependencies" });
```

> **Comportement attendu selon les pannes :**
>
> | Scénario | Statut retourné | Impact Kubernetes |
> |---|---|---|
> | Tout disponible | `Healthy` | Trafic normal |
> | Product indisponible, cache OK | `Degraded` | Trafic maintenu (load balancer non impacté) |
> | Product indisponible, cache vide | `Unhealthy` | Pod exclu du load balancer |
> | Payment indisponible | `Unhealthy` | Pod exclu du load balancer |
>
> Cette logique nuancée évite d'exclure du trafic un service qui fonctionne en mode dégradé acceptable, tout en
> signalant correctement les pannes qui rendent le service réellement inutilisable.

---


## Conclusion

Vous avez maintenant une architecture ShopFlow résiliente qui peut :

- **Survivre aux pannes** des services dépendants
- **Se rétablir automatiquement** quand les services reviennent
- **Fournir des données dégradées** plutôt que d'échouer complètement
- **Protéger les services faibles** contre la surcharge
- **Offrir une visibilité** sur l'état du système

La résilience n'est pas un luxe, c'est une nécessité dans les architectures distribuées modernes. Les patterns que vous
avez implémentés dans ce lab sont utilisés en production par les plus grandes entreprises du monde (Netflix, Amazon,
Google, etc.).

**Principe fondamental à retenir** :

> "Dans un système distribué, les pannes ne sont pas des exceptions, ce sont la norme. Un système résilient n'évite pas
> les pannes, il survit malgré elles."

Continuez à pratiquer, à mesurer, et à améliorer. La résilience est un processus continu, pas une destination !