Here’s a **Wiki-style documentation page** you can use directly in your project knowledge base or interview prep notes. I’ve structured it with clear headings, technical depth, and implementation details so it reads like something you’ve authored as a Principal Cloud Architect.

---

# 📘 Project Architecture Wiki

## 1. High-Level Architecture

### Frontend (Angular + OAuth2 PKCE)
- **Authentication**:  
  - Implemented **OAuth2 with PKCE** using **Azure AD B2C**.  
  - MSAL.js library manages PKCE challenge/response and retrieves **JWT access tokens**.  
  - Tokens stored securely in **sessionStorage** (avoiding localStorage to reduce XSS risk).  
- **Authorization**:  
  - Role-based claims embedded in JWT (`roles: ["Admin","User"]`).  
  - Angular route guards (`CanActivate`) enforce access control.  
- **API Interception**:  
  - Angular **HTTP interceptor** attaches `Authorization: Bearer <token>` to all API calls.  
  - Handles 401 responses with silent token refresh or redirect to login.  
- **Security Best Practices**:  
  - Tokens in sessionStorage.  
  - SameSite=strict cookies for session identifiers.  
  - CSP headers and Angular sanitization for XSS prevention.

---

### Backend (.NET Core Microservices + CQRS)
- **Token Validation**:  
  - JWT validated against **Azure AD B2C public keys** using **Microsoft.Identity.Web**.  
  - Middleware enforces issuer, audience, and expiration checks.  
- **Microservices with CQRS**:  
  - **Command services** handle writes (SQL Server).  
  - **Query services** optimized for reads (Cosmos DB).  
  - API Gateway routes requests to appropriate microservices.  
- **Secret Management**:  
  - Secrets stored in **Azure Key Vault**.  
  - Accessed via **Managed Identity**, eliminating hardcoded credentials.  
- **Caching (Redis)**:  
  - Frequently accessed queries cached in **Azure Cache for Redis**.  
  - Token introspection results cached for performance.  
- **Async Communication (Service Bus)**:  
  - **Pub/Sub model**: OrderService publishes → BillingService, NotificationService subscribe.  
  - Ensures loose coupling and eventual consistency.  
- **Large File Uploads (Blob Storage)**:  
  - Backend generates **SAS tokens**.  
  - Angular uploads directly to **Azure Blob Storage**.  
  - Metadata stored in SQL.

---

## 2. Low-Level Architecture

### JWT Validation (.NET Core)
```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.Authority = "https://<tenant>.b2clogin.com/<tenant>.onmicrosoft.com/<policy>/v2.0";
        options.Audience = "<client-id>";
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateLifetime = true,
            ValidateAudience = true
        };
    });
```

### Redis Caching
```csharp
services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = "<redis-connection-string>";
    options.InstanceName = "AppCache_";
});
```

### Service Bus Pub/Sub
```csharp
await sender.SendMessageAsync(new ServiceBusMessage(JsonSerializer.Serialize(orderEvent)));
```

### Blob Upload (SAS Token)
```csharp
var sasUri = blobClient.GenerateSasUri(BlobSasPermissions.Write, DateTimeOffset.UtcNow.AddMinutes(30));
return sasUri.ToString();
```

---

## 3. Unit Testing

### Mock Repository Layer
```csharp
var mockRepo = new Mock<IOrderRepository>();
mockRepo.Setup(r => r.GetOrderAsync(It.IsAny<int>()))
        .ReturnsAsync(new Order { Id = 1, Status = "Pending" });
```

### Mock IOptions
```csharp
var options = Options.Create(new MyConfig { KeyVaultUrl = "https://myvault.vault.azure.net/" });
```

### Mock Async Methods
```csharp
mockService.Setup(s => s.ProcessAsync(It.IsAny<string>()))
           .ReturnsAsync("Processed");
```

---

## 4. Deployment & CI/CD

### Hosting Plan
- **AKS (Azure Kubernetes Service)** for enterprise-grade scaling.  
- **Azure Container Apps** for lightweight microservices with autoscaling.  
- **Ingress Controller + Azure Front Door** for global routing.

### Multi-Stage YAML Pipeline
```yaml
trigger:
- main

stages:
- stage: Build
  jobs:
  - job: BuildJob
    steps:
    - task: DotNetCoreCLI@2
      inputs:
        command: 'build'
        projects: '**/*.csproj'

- stage: Test
  jobs:
  - job: TestJob
    steps:
    - task: DotNetCoreCLI@2
      inputs:
        command: 'test'
        projects: '**/*Tests.csproj'

- stage: Deploy
  jobs:
  - job: DeployJob
    steps:
    - task: Kubernetes@1
      inputs:
        connectionType: 'Azure Resource Manager'
        azureSubscription: 'MySubscription'
        azureResourceGroup: 'MyResourceGroup'
        kubernetesCluster: 'MyAKSCluster'
        namespace: 'production'
        command: 'apply'
        useConfigurationFile: true
        configuration: 'manifests/deployment.yaml'
```

---

## 5. Scenario-Based Interview Questions

### Frontend
- How do you prevent XSS attacks when storing JWT tokens in Angular?  
- What’s the difference between localStorage and sessionStorage for tokens?  

### Backend
- How do you handle token validation failures in microservices?  
- Explain how CQRS improves scalability in a read-heavy system.  
- How would you rotate secrets in Azure Key Vault without downtime?  

### Caching & Messaging
- When would you invalidate Redis cache entries?  
- How do you ensure message ordering in Azure Service Bus?  

### File Uploads
- How do you secure SAS tokens for Blob uploads?  
- What’s your strategy for handling 5GB+ file uploads?  

### Testing
- How do you mock async repository calls in unit tests?  
- How do you test configuration-bound services using IOptions?  

### Deployment
- Why would you choose AKS over Azure Container Apps?  
- How do you implement blue/green deployment in AKS?  

---

✅ This Wiki page is structured to look like **real project documentation** — with implementation details (JWT, Azure AD B2C, Redis, Service Bus, Blob Storage, AKS) so you can confidently present it in interviews.  

Would you like me to also **add a block diagram (architecture visual)** so the Wiki has both text and a diagram for completeness?