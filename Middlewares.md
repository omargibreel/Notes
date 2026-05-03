![[Pasted image 20260503033612.png]]

---

# Module #07 — ASP.NET Core Middlewares

## 01. Middleware Overview

Middleware is software assembled into a pipeline to handle HTTP requests and responses. Each component in the pipeline can:

- Perform work **before** the next component
- Invoke the next component in the pipeline
- Perform work **after** the next component returns

Think of it as a series of gates that every request must pass through — and every response must pass back through in reverse.

---

## 02. Pipeline & Middleware

The **request pipeline** is built in `Program.cs` using the `WebApplication` builder. Middleware is added in order, and that order matters enormously.

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

// Middleware added in order
app.UseHttpsRedirection();   // MW 1
app.UseAuthentication();     // MW 2
app.UseAuthorization();      // MW 3
app.MapControllers();        // MW 4 (terminal)

app.Run();
```

The pipeline is a chain of `RequestDelegate` objects. Each delegate receives an `HttpContext` and calls the next one via `next(context)`.

---

## 03. Writing Middleware with `Use`

`app.Use()` is the standard way to write middleware. It gives you full control — you can run code **before and after** calling the next delegate.

```csharp
app.Use(async (context, next) =>
{
    // ➡️ Before — runs on the way IN (request phase)
    Console.WriteLine($"[Before] {context.Request.Method} {context.Request.Path}");

    await next(context); // Pass control to the next middleware

    // ⬅️ After — runs on the way OUT (response phase)
    Console.WriteLine($"[After] Status: {context.Response.StatusCode}");
});
```

> **Key point:** `next` is a `RequestDelegate`. Calling `await next(context)` continues the pipeline.

---

## 04. Writing Middleware with `Run`

`app.Run()` registers a **terminal middleware** — it never calls the next delegate. It short-circuits the pipeline and sends a response directly.

```csharp
app.Use(async (context, next) =>
{
    Console.WriteLine("Middleware 1 — will continue");
    await next(context);
});

// ⛔ Terminal — nothing after this runs
app.Run(async (context) =>
{
    await context.Response.WriteAsync("Hello from terminal middleware!");
});

// ❌ This middleware is NEVER reached
app.Use(async (context, next) =>
{
    Console.WriteLine("This will NEVER execute!");
    await next(context);
});
```

|Feature|`Use`|`Run`|
|---|---|---|
|Calls next?|✅ Yes|❌ No|
|Terminal?|No|Yes|
|Response phase runs?|✅ Yes|❌ No|

---

## 05. Never Call `next()` After Response Has Started

Once you begin writing to the response (headers sent, body started), calling `next()` will throw a `InvalidOperationException`. The response is a **forward-only stream**.

```csharp
// ❌ WRONG — dangerous pattern
app.Use(async (context, next) =>
{
    await context.Response.WriteAsync("Response started...");

    // 💥 Headers already sent! This will throw or corrupt the response.
    await next(context);
});

// ✅ CORRECT — check before calling next
app.Use(async (context, next) =>
{
    if (!context.Response.HasStarted)
    {
        await next(context);
    }

    // OR: write response AFTER next() returns
    await next(context);
    await context.Response.WriteAsync("Appended after endpoint ran");
});
```

> **Rule:** Never call `next()` after writing to the response body. Write to the response only after all middleware decisions are made.

---

## 06. Before & After Middleware

The real power of `app.Use()` is the ability to execute logic both on the request journey **in** and the response journey **out**:

```csharp
app.Use(async (context, next) =>
{
    // ➡️ BEFORE PHASE (request going in)
    var stopwatch = Stopwatch.StartNew();
    Console.WriteLine($"→ Request started: {context.Request.Path}");

    await next(context); // ← pipeline runs here

    // ⬅️ AFTER PHASE (response coming back)
    stopwatch.Stop();
    Console.WriteLine($"← Request finished in {stopwatch.ElapsedMilliseconds}ms");
    Console.WriteLine($"← Status: {context.Response.StatusCode}");
});
```

**Timeline of execution:**

```
→ [MW1 Before]
   → [MW2 Before]
      → [Endpoint executes]
   ← [MW2 After]
← [MW1 After]
```

Use cases for the **after phase**: logging response times, modifying response headers, error transformation, auditing.

---

## 07. Middleware Ordering

Order is **critical**. Middleware runs in the exact order it is registered in `Program.cs`. The recommended ASP.NET Core ordering is:

```csharp
app.UseExceptionHandler();       // 1. Catch all exceptions first
app.UseHsts();                   // 2. Security headers
app.UseHttpsRedirection();       // 3. Redirect to HTTPS
app.UseStaticFiles();            // 4. Serve static files (short-circuit early)
app.UseRouting();                // 5. Match routes
app.UseCors();                   // 6. Apply CORS policy
app.UseAuthentication();         // 7. Who are you?
app.UseAuthorization();          // 8. What are you allowed to do?
app.UseSession();                // 9. Session state
app.MapControllers();            // 10. Execute the endpoint
```

**Why order matters — a concrete example:**

```csharp
// ❌ WRONG order — Authorization runs before Authentication!
app.UseAuthorization();   // Can't authorize an unauthenticated user
app.UseAuthentication();

// ✅ CORRECT order
app.UseAuthentication();  // First: identify the user
app.UseAuthorization();   // Then: check their permissions
```

---

## 08. Middleware Branching

Branching lets you create **sub-pipelines** that only activate for specific request paths. Two main methods:

### `Map` — branch by path prefix

```csharp
// Requests to /api go through this branch
app.Map("/api", apiApp =>
{
    apiApp.Use(async (context, next) =>
    {
        Console.WriteLine("API-specific middleware");
        await next(context);
    });

    apiApp.Run(async context =>
    {
        await context.Response.WriteAsync("API Response");
    });
});

// All other requests go through the main pipeline
app.Run(async context =>
{
    await context.Response.WriteAsync("Main app response");
});
```

### `MapWhen` — branch by any condition

```csharp
// Branch only when a specific header is present
app.MapWhen(
    context => context.Request.Headers.ContainsKey("X-Special-Header"),
    specialApp =>
    {
        specialApp.Run(async context =>
        {
            await context.Response.WriteAsync("Special pipeline executed!");
        });
    }
);
```

### `UseWhen` — conditional middleware that rejoins main pipeline

```csharp
// UseWhen runs the branch but REJOINS the main pipeline after
app.UseWhen(
    context => context.Request.Path.StartsWithSegments("/secure"),
    secureApp =>
    {
        secureApp.Use(async (context, next) =>
        {
            Console.WriteLine("Extra security check for /secure routes");
            await next(context); // Rejoins main pipeline
        });
    }
);

// This still runs for ALL requests (including /secure ones after the branch)
app.Run(async context =>
{
    await context.Response.WriteAsync("Main terminal handler");
});
```

|Method|Branches?|Rejoins main pipeline?|Condition type|
|---|---|---|---|
|`Map`|✅ Yes|❌ No|Path prefix|
|`MapWhen`|✅ Yes|❌ No|Any predicate|
|`UseWhen`|✅ Yes|✅ Yes|Any predicate|

---

## Quick Reference Summary

|Concept|Key Rule|
|---|---|
|`app.Use()`|Has before & after phase; always call `next()`|
|`app.Run()`|Terminal — never calls next|
|Response started|Never call `next()` after writing the response|
|Ordering|Authentication → Authorization, Exception handler first|
|`Map`|Branches by path, pipeline does not rejoin|
|`UseWhen`|Branches conditionally, pipeline rejoins|
