Here’s your content structured into a **Wiki-style page** for clarity and interview readiness:

---

# 🌐 Core Cloud & Architecture Interview Wiki

---

## Section 1: Docker Compose vs Kubernetes (AKS)

**Q1. Difference between Docker Compose and Kubernetes (AKS):**

- **Docker Compose**
  - Defines and runs multi-container apps locally.
  - Lightweight, ideal for **development** or **small-scale deployments**.

- **Kubernetes (AKS)**
  - Full-fledged orchestration platform for **production workloads**.
  - Features: **auto-scaling, load balancing, rolling updates, self-healing**.

---

## Section 2: Azure Service Bus – Queue vs Topic

**Q2. Difference between a Topic and a Queue:**

- **Queue** → Point-to-point communication. One producer, one consumer.  
- **Topic** → Publish/subscribe model. One producer, multiple subscribers. Each subscriber gets its own copy.

---

## Section 3: Topic with Multiple Subscribers

**Q3. How to prevent first 2 subscribers from consuming a message?**

- Use **subscription filters/rules** (SQL or correlation filters).  
- Exclude subscribers based on message properties.

---

## Section 4: Application Insights Logging Levels

**Q4. Logging levels:**

- **Information** → General flow messages.  
- **Debug** → Detailed diagnostic info.  
- **Exception/Error** → Captures failures and exceptions.  

👉 Helps control verbosity and telemetry cost.

---

## Section 5: Monitoring Azure Function Scaling

**Q5. How to monitor scaling?**

- Use **Azure Monitor** + **Application Insights**.  
- Track execution count, instance count, performance metrics.

**Scaling Types:**
- **Vertical scaling** → Increase CPU/RAM per instance.  
- **Horizontal scaling** → Add more instances (best for event-driven workloads).

---

## Section 6: HttpClient vs IHttpClientFactory

**Q6. Difference:**

- **HttpClient**
  - Can cause **socket exhaustion** if misused.
  - Developers often instantiate per request → performance issues.

- **IHttpClientFactory**
  - Manages lifetimes, supports pooling.
  - Provides **named/typed clients**.
  - Integrates with **Polly** for resilience.

---

## Section 7: Handling Third-Party Failures in Azure Functions

**Q7. Strategies:**

- Retry policies with **exponential backoff**.  
- Circuit breaker patterns to avoid cascading failures.  
- Log failures in **Application Insights**.  
- Queue requests for later processing.

---

## Section 8: Topic-Subscription Mapping

**Q8. How are Topics mapped to subscriptions?**

- Each subscription = **virtual queue** attached to a Topic.  
- Messages are copied into each subscription, optionally filtered.

---

## Section 9: Timer Trigger in Azure Functions

**Q9. How it works:**

- Uses **CRON expressions** defined in `function.json`.  
- **Best practice:** Store schedule in **app settings** for environment flexibility.

---

## Section 10: Viewing Function Instances

**Q10. Where to view scale-out instances?**

- Azure Portal → Function App → **Metrics → Instance count**.  
- Application Insights → **Live metrics**.

---

## Section 11: Cold Start in Azure Functions

**Q11. What is cold start?**

- Delay when function runs after being idle (container initialization).  
- **Premium Plan** → Keeps instances warm, eliminates cold starts, supports VNET integration.

---

# 🔹 Advanced Interview Questions

---

## Azure Functions

- **Dependency Injection** → Register services in `Startup.cs` or `Program.cs`.  
- **Plans:**
  - Consumption → Pay-per-execution, auto-scale.  
  - Premium → No cold starts, VNET support.  
  - Dedicated → Fixed VM resources.  
- **Idempotency** → Use blob metadata/checkpoints.  
- **Managed Identity** → Secure access to Key Vault/resources.

---

## Azure Service Bus

- **PeekLock vs ReceiveAndDelete**
  - PeekLock → Two-step, safe processing.  
  - ReceiveAndDelete → Immediate delete, risk of data loss.  

- **Dead-letter queues** → Capture undeliverable/failed messages.  
- **Message ordering** → Use **Sessions**.  
- **Retry policies** → SDK configuration or Polly.

---

## Application Insights

- **Sampling** → Reduce telemetry volume.  
- **Distributed tracing** → Use correlation IDs.  
- **Integration** → Azure Monitor + Log Analytics.

---

## Security & Key Vault

- **Access Policies vs RBAC**
  - Access Policies → Legacy, object-level.  
  - RBAC → Role-based, Azure AD integrated.  

- **Secret rotation** → Automate with Event Grid + Functions.  
- **DevOps integration** → Fetch secrets securely in pipelines.

---

## General Cloud & Architecture

- **Multi-tenant SaaS** → Per-tenant DB or shared DB with tenant ID.  
- **High availability & DR** → Geo-replication, availability zones, traffic manager.  
- **Circuit breaker** → Implement with Polly.  
- **Scaling** → Vertical vs Horizontal.  
- **Configuration management** → Azure App Configuration or Key Vault.

---

# 🌌 Cosmos DB Interview Wiki

---

## Q1. What is Cosmos DB?

- Globally distributed, multi-model NoSQL DB.  
- Features: **<10 ms latency**, multi-region replication, multiple APIs, strong SLAs.

---

## Q2. Consistency Levels

1. Strong → Always latest write.  
2. Bounded Staleness → Lag defined by time/ops.  
3. Session → Consistency within session (default).  
4. Consistent Prefix → No out-of-order reads.  
5. Eventual → Lowest latency, no ordering guarantees.

---

## Q3. Partitioning

- Data distributed via **partition key**.  
- Logical partitions → Physical partitions.  
- Choose **high-cardinality, evenly distributed** keys.

---

## Q4. Request Units (RUs)

- Performance currency in Cosmos DB.  
- Every operation consumes RUs.  
- Example: 1 KB read ≈ 1 RU.

---

## Q5. Retry Policies

- SDK has built-in retry logic.  
- Use **exponential backoff** for throttling (HTTP 429).  
- Monitor retries via Application Insights.

---

## Q6. Multi-Region Writes

- Enable **multi-master**.  
- Conflict resolution: **last-write-wins** or custom.  
- Ideal for global apps.

---

## Q7. Indexing Options

- Automatic indexing (default).  
- Custom policies (include/exclude paths, composite).  
- No indexing for write-heavy workloads.

---

## Q8. Security

- Use **Azure AD RBAC**.  
- Store keys in **Key Vault**.  
- Enable firewall rules + private endpoints.  
- Use **Managed Identity** for secure access.

---

## Q9. Monitoring

- Azure Monitor + Application Insights.  
- Track: RU consumption, latency, throttling, availability.  
- Enable diagnostic logs.

---

## Q10. Best Practices

- Choose partition key wisely.  
- Use bulk executor for inserts.  
- Optimize queries with indexing.  
- Session consistency for balance.  
- Monitor RU usage and scale.

---

Would you like me to **merge this Wiki with the earlier Middleware/Async/HttpClient sections** into a **single consolidated “.NET + Azure Interview Wiki”** so you have one master document?