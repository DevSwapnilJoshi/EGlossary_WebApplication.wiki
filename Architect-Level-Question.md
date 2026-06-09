Here’s a **Wiki-style formatted page** for the system design interview scenario you described. It’s structured with clear sections, bullet points, and a textual diagram representation.

---

# 📘 Scalable Enterprise Application Architecture

## 1. Scenario Overview
- **Requirement**: Handle 500,000 user requests per day.  
- **Modules**:  
  - Transactional modules (payments, sales)  
  - Master data management (products, users)  
  - Reporting and audit logging  
  - Push notifications and real-time updates  
- **Technology Stack**:  
  - Backend: .NET Core  
  - Architecture: Microservices  
  - Frontend: Angular SPA  
  - Database: SQL Server  
  - Deployment: Microsoft Azure  
  - Real-time communication: SignalR  

---

## 2. High-Level Architecture

### Components
- **Frontend (Angular)**  
  - Hosted via Azure Front Door/CDN for global reach.  
  - MSAL.js for authentication with Azure AD B2C.  
  - Angular interceptors attach JWT tokens to API requests.  
  - SignalR client for real-time updates.  

- **API Gateway (Azure API Management)**  
  - Central entry point for routing, throttling, caching, authentication offloading, and logging.  
  - Enables Strangler Fig pattern during migration (legacy + modern coexist).  

- **Microservices (.NET Core)**  
  - Product Service → master data (products, users)  
  - Sales Service → transactional operations  
  - Payment Service → integrates with external gateways  
  - Reports Service → analytics and dashboards  
  - Audit Service → logging and compliance  
  - Notification Service → push updates via SignalR  

- **Database Strategy**  
  - Azure SQL for transactional workloads (sales, payments).  
  - Azure Synapse/Data Warehouse for reporting.  
  - Blob Storage for audit logs and large exports.  
  - Per-service DB to maintain loose coupling and scalability.  

- **Messaging & Events**  
  - Azure Service Bus for asynchronous communication.  
  - Azure Event Grid for event-driven triggers.  

- **Real-Time Communication**  
  - Azure SignalR Service for push notifications and live dashboards.  

- **Observability**  
  - Application Insights, Azure Monitor, Log Analytics for telemetry, logging, and diagnostics.  

---

## 3. Scalability & Reliability

- **Concurrency Handling**  
  - Redis Cache for hot data (product catalog, sessions).  
  - Cache-aside pattern to reduce DB load.  
  - Throttling at API Gateway.  

- **Resilience**  
  - Retry policies with Polly (exponential backoff).  
  - Circuit Breaker pattern to prevent cascading failures.  
  - Bulkhead pattern to isolate failures.  

- **Scaling**  
  - Horizontal scaling via Azure App Service or AKS.  
  - Auto-scaling rules based on CPU/memory/queue length.  
  - Vertical scaling for short-term boosts.  

---

## 4. Deployment & CI/CD

- **Azure DevOps Pipelines**: Build → Test → Deploy → Monitor.  
- **Infrastructure as Code**: ARM/Bicep/Terraform.  
- **Blue/Green Deployment**: Two environments, traffic gradually shifted. Rollback possible.  
- **Strangler Fig Pattern**: Legacy modules coexist with new microservices until full migration.  

---

## 5. Security

- **Authentication**: Azure AD B2C with JWT tokens.  
- **Authorization**: Claims-based policies.  
- **Secrets Management**: Azure Key Vault with Managed Identity.  
- **API Gateway Offloading**: Token validation, throttling, logging.  

---

## 6. Textual Architecture Diagram

```
                +-------------------+
                |   Angular Frontend|
                |   (Azure CDN/FD)  |
                +---------+---------+
                          |
                          v
                +-------------------+
                |   API Gateway     |
                | (Azure API Mgmt)  |
                +---------+---------+
                          |
   -------------------------------------------------
   |            |             |           |        |
   v            v             v           v        v
+------+   +---------+   +---------+  +--------+ +-------------+
|Product|  |  Sales  |   | Payment |  | Reports| | Notification|
|Service|  | Service |   | Service |  | Service| |   Service   |
+------+   +---------+   +---------+  +--------+ +-------------+
   |            |             |           |        |
   v            v             v           v        v
+-------------------------------------------------------------+
| Azure SQL (Transactions) | Synapse DW (Reporting) | Blob/Audit|
+-------------------------------------------------------------+

Messaging: Azure Service Bus / Event Grid  
Real-Time: Azure SignalR Service  
Observability: Application Insights / Azure Monitor  
```

---

## 7. Resume-Friendly Summary

**Short Line for Resume**:  
*Architected and implemented a scalable .NET Core microservices application on Azure handling 500,000+ daily requests, with Angular frontend, Azure SQL, SignalR real-time updates, Service Bus messaging, and Application Insights observability.*

---

✅ This Wiki page now gives you a **structured, copy-paste ready system design reference** with architecture overview, textual diagram, scalability practices, and deployment strategy.  

Would you like me to also create a **low-level architecture section** (covering CQRS, repository pattern, retry policies, and SignalR integration details) so your Wiki page is complete for both high-level and low-level design?