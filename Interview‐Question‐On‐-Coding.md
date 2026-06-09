Here’s your content formatted into a **Wiki-style page** for clarity and quick reference:

---

# 📘 .NET & ASP.NET Core Interview Wiki

---

## Section 1: ASP.NET Core Middleware

**Q1. What is the output of the following middleware pipeline?**

```csharp
app.Use(async (context, next) =>
{
    await context.Response.WriteAsync("Use Middleware1 Incoming Request \n");
    await next();
    await context.Response.WriteAsync("Use Middleware1 Outgoing Response \n");
});

app.Use(async (context, next) =>
{
    await context.Response.WriteAsync("Use Middleware2 Incoming Request \n");
    await next();
    await context.Response.WriteAsync("Use Middleware2 Outgoing Response \n");
});

app.Run(async context => {
    await context.Response.WriteAsync("Run Middleware3 Request Handled and Response Generated\n");
});
```

**Answer (Execution Flow):**
```
Use Middleware1 Incoming Request
Use Middleware2 Incoming Request
Run Middleware3 Request Handled and Response Generated
Use Middleware2 Outgoing Response
Use Middleware1 Outgoing Response
```

---

## Section 2: Async Programming in C#

**Q2. What is the output of the following async code?**

```csharp
class Program
{
    static async Task Main()
    {
        Console.WriteLine("1 Start");

        var t = DoWorkAsync();

        Console.WriteLine("2 After call");

        await Task.Delay(100);

        Console.WriteLine("4 After delay in Main");

        await t;

        Console.WriteLine("7 End");
    }

    static async Task DoWorkAsync()
    {
        Console.WriteLine("3 Inside DoWork");

        await Task.Delay(200);

        Console.WriteLine("5 After delay");

        Thread.Sleep(200);

        Console.WriteLine("6 After sleep");
    }
}
```

**Answer (Execution Flow):**
```
1 Start
2 After call
3 Inside DoWork
4 After delay in Main
5 After delay
6 After sleep
7 End
```

---

## Section 3: Static Constructors & Method Hiding

**Q3. What is the output of the following code?**

```csharp
class A
{
    static A() { Console.WriteLine("A Static"); }
    public A() { Console.WriteLine("A Constructor"); }
    public virtual void Show() { Console.WriteLine("A Show"); }
    public static void Print() { Console.WriteLine("A Print"); }
}

class B : A
{
    static B() { Console.WriteLine("B Static"); }
    public B() { Console.WriteLine("B Constructor"); }
    public override void Show() { Console.WriteLine("B Show"); }
    public new static void Print() { Console.WriteLine("B Print"); }
}

public class Program
{
    public static void Main()
    {
        Console.WriteLine("Start");

        A obj = new B();
        obj.Show();
        A.Print();

        Console.WriteLine("----");

        B obj2 = new B();
        obj2.Show();
        B.Print();
    }
}
```

**Answer (Execution Flow):**
```
Start
A Static
B Static
A Constructor
B Constructor
B Show
A Print
----
A Constructor
B Constructor
B Show
B Print
```

---

## Section 4: String Manipulation

**Q4. Method to return the most frequently occurring character in a string (ignore spaces & case):**

```csharp
static char GetMostFrequentChar(string input)
{
    Dictionary<char, int> frequency = new Dictionary<char, int>();

    foreach (char c in input.ToLower())
    {
        if (c == ' ') continue;

        if (frequency.ContainsKey(c))
            frequency[c]++;
        else
            frequency[c] = 1;
    }

    int maxCount = 0;
    char result = '\0';

    foreach (var kvp in frequency)
    {
        if (kvp.Value > maxCount)
        {
            maxCount = kvp.Value;
            result = kvp.Key;
        }
    }

    return result;
}
```

**Example:**  
Input: `"Hello World"` → Output: `l`

---

## Section 5: Array Filtering

**Q5. Function to return only even numbers from an array:**

```csharp
static int[] GetEvenNumbers(int[] input)
{
    List<int> result = new List<int>();

    foreach (var num in input)
    {
        if (num % 2 == 0)
        {
            result.Add(num);
        }
    }

    return result.ToArray();
}
```

**Example:**  
Input: `[1, 2, 3, 4, 5, 6]` → Output: `[2, 4, 6]`

---

## Section 6: Core Concepts

**Q6. Difference between IEnumerable and IQueryable in C#:**

- **IEnumerable** → Executes queries **in-memory (client-side)**. Best for collections like `List<T>` or arrays.  
- **IQueryable** → Builds an **expression tree** and executes queries on the **database/server side**. Efficient for large datasets with filtering, sorting, and paging.

---

## Section 7: ASP.NET Core Middleware

**Q7. Do we need to implement an interface when creating custom middleware?**

- **Answer:** No. A custom middleware only requires an `Invoke` or `InvokeAsync` method.

**Example:**
```csharp
public class CustomMiddleware
{
    private readonly RequestDelegate _next;

    public CustomMiddleware(RequestDelegate next)
    {
        _next = next;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        // Custom logic before
        await context.Response.WriteAsync("Custom Middleware Executed\n");

        await _next(context);

        // Custom logic after
    }
}
```

---

## Section 8: HttpClient vs IHttpClientFactory

**Q1. Difference between HttpClient and IHttpClientFactory in .NET Core:**

- **HttpClient**
  - Designed for sending HTTP requests and receiving responses.
  - If instantiated per request, can cause **socket exhaustion**.
  - Misuse: `new HttpClient()` repeatedly → performance issues.

- **IHttpClientFactory**
  - Introduced in .NET Core 2.1.
  - Manages HttpClient lifetimes properly.
  - Provides **pooled, reusable instances**.
  - Supports **named clients** and **typed clients**.
  - Integrates with **Polly** for resilience (retry, circuit breaker, timeout).
  - Recommended for production-grade apps.

---

## Section 9: Resiliency in .NET Core / Azure Functions

**Q2. Handling third-party service failures:**

- Use **resiliency patterns** like **Retry** and **Circuit Breaker**.  
- Prevents cascading failures and improves reliability.

### Example: Retry Policy with Polly
```csharp
var retryPolicy = HttpPolicyExtensions
    .HandleTransientHttpError()
    .WaitAndRetryAsync(
        3,
        retryAttempt => TimeSpan.FromSeconds(Math.Pow(2, retryAttempt)),
        (outcome, timespan, retryCount, context) =>
        {
            Console.WriteLine($"Retry {retryCount} after {timespan.TotalSeconds}s due to {outcome.Exception?.Message}");
        });

await retryPolicy.ExecuteAsync(async () =>
{
    var response = await httpClient.GetAsync("https://thirdpartyapi.com/data");
    response.EnsureSuccessStatusCode();
    Console.WriteLine("Request succeeded!");
});
```

### Example: Circuit Breaker Pattern with Polly
```csharp
var circuitBreakerPolicy = HttpPolicyExtensions
    .HandleTransientHttpError()
    .CircuitBreakerAsync(
        handledEventsAllowedBeforeBreaking: 2,
        durationOfBreak: TimeSpan.FromSeconds(30),
        onBreak: (outcome, timespan) =>
        {
            Console.WriteLine($"Circuit opened for {timespan.TotalSeconds}s due to {outcome.Exception?.Message}");
        },
        onReset: () => Console.WriteLine("Circuit closed, requests allowed again."),
        onHalfOpen: () => Console.WriteLine("Circuit is half-open, testing request...")
    );

await circuitBreakerPolicy.ExecuteAsync(async () =>
{
    var response = await httpClient.GetAsync("https://thirdpartyapi.com/data");
    response.EnsureSuccessStatusCode();
    Console.WriteLine("Request succeeded!");
});
```

---

## 🎯 Interview-Ready Answer (Concise)

> “HttpClient is a basic class for making HTTP requests, but if misused it can cause socket exhaustion. IHttpClientFactory solves this by managing lifetimes, pooling connections, and supporting named/typed clients. For resiliency, I use Polly with IHttpClientFactory to implement retry policies with exponential backoff and circuit breaker patterns. This ensures that transient failures in third-party APIs don’t crash the system and requests recover gracefully.”

---

Would you like me to **expand this Wiki with diagrams** (like middleware flow or retry/circuit breaker visualization) so it’s even more interview-ready?