
---

# Configuration in .NET

## What is Configuration?

Configuration is a centralized way to store and manage application settings in order to control the behavior of the program without hardcoding values inside the code.

In other words:  
It is a mechanism used to store values that the application needs without placing them directly inside the code.

---

## Why do we use Configuration?

Because it allows us to separate settings based on environments:

- Development
    
- Production
    
- Staging
    

It also allows us to manage all settings from a single place instead of modifying the code in multiple locations.

---

## Benefits of Configuration

- Separation of Concerns
    
- Flexibility across environments
    
- Secure handling of application settings
    

---

# Types of Configuration

## 1. Host Configuration

This is the basic configuration required for the application to start.

It is responsible for bootstrapping the application.

Examples:

- Environment
    
- Host startup assemblies
    

---

## 2. Application Configuration

This runs after Host Configuration and has higher priority.

It can override Host Configuration except for some locked system-level settings.

### Not overridable:

- Host startup assemblies
    
- Environment name
    
- Application name
    

### Overridable:

- Connection strings
    
- Logging settings
    
- External service URLs
    
- API keys
    
- Secret keys
    

---

# Application Configuration Providers

- System Environment Variables
    
- User Secrets
    
- File-based Providers
    
- In-memory Configuration
    

---

# System Environment Variables

These are variables defined at the operating system level.

They are most suitable for production environments.

They are not tightly coupled with the code, which makes them more secure and ideal for sensitive data such as:

- API keys
    
- Connection strings
    
- Secrets
    

---

## How to use Environment Variables

### GUI method

Using OS Environment Variables tool:

- System variables
    
- User variables
    

### Terminal method

Temporary:

```bash
set MyKey=MyValue
```

Permanent:

```bash
setx MyKey "MyValue"
```

> Note: Visual Studio must be restarted after changes.

---

# Command-line Configuration

Configuration passed at runtime through command line instead of files or environment variables.

It exists only during execution.

---

## Key Feature

Command-line configuration has the highest priority among all providers.

It overrides:

- appsettings.json
    
- launchSettings.json
    

---

## Example

launchSettings.json:

```json
applicationUrl = https://localhost:5050
```

Run:

```bash
dotnet run --urls=https://localhost:7070
```

Result:

```
https://localhost:7070
```

---

## Another Example

```bash
dotnet run --MyKey=OmarGibreel
```

Code:

```csharp
config["MyKey"]
```

Output:

```
OmarGibreel
```

---

## Use Cases

- Testing
    
- CI/CD pipelines
    
- Temporary runtime overrides
    

---

# User Secrets Configuration Provider

Used only in Development environment (local machine).

---

## Use Cases

- API keys
    
- Database passwords
    
- Secret service information
    

---

## Why do we use it?

To avoid:

- Hardcoding secrets in code
    
- Committing secrets to GitHub via appsettings.json
    

---

## Setup

Initialize:

```bash
dotnet user-secrets init
```

Set value:

```bash
dotnet user-secrets set "MyKey" "MyValue"
```

---

## Access in code

```csharp
using Microsoft.Extensions.Configuration;

var config = new ConfigurationBuilder()
    .AddUserSecrets<Program>()
    .Build();

Console.WriteLine(config["MyKey"]);
```

Output:

```
MyValue
```

---

## Important Note

User Secrets work only in Development environment.

Not available in Production.

---

# File-based Configuration Providers

.NET supports configuration from files like:

- JSON
    
- INI
    
- XML
    

---

## Why file-based configuration?

- Readable
    
- Structured
    
- Supports nesting
    

---

## Default Behavior

```csharp
var builder = WebApplication.CreateBuilder(args);
```

This initializes:

WebApplicationBuilder with preconfigured defaults.

---

## Preconfigured Defaults

Automatically loaded files:

- appsettings.json
    
- appsettings.Development.json
    

---

## Custom Configuration File

You can create:

- custom.json
    
- omar.json
    
- hamada.json
    

But it must be registered manually.

---

## Register Custom File

```csharp
builder.Configuration.AddJsonFile(
    "FileName.json",
    optional: true,
    reloadOnChange: true
);
```

---

## Parameters

### optional: true

Prevents app crash if file does not exist.

### reloadOnChange: true

Automatically reloads configuration when file changes.

---

# In-Memory Configuration in .NET

## What is In-Memory Configuration?

In-memory configuration allows you to define configuration values directly in memory using key-value pairs, without using files, environment variables, or user secrets.

It is fully runtime-based configuration.

---

## Key Idea

Instead of storing configuration in external sources like:

- appsettings.json
    
- Environment Variables
    
- User Secrets
    

You define it directly in code as a dictionary.

---

## Features

- Very fast (in-memory access)
    
- Ideal for testing and staging
    
- Fully dynamic (values can be changed at runtime)
    
- Can override any previously defined configuration source
    

---

## How to use it

Since it is based on key-value pairs, we define it using a dictionary.

### Example

```csharp
var configData = new Dictionary<string, string?>
{
    { "MaxConnection", "10" }
};
```

Here:

- Key = MaxConnection
    
- Value = 10
    

The value is nullable because it can be null if needed.

---

## Register In-Memory Configuration

To register it in the configuration system:

```csharp
builder.Configuration.AddInMemoryCollection(configData);
```

---

## Accessing the value

```csharp
var value = config["MaxConnection"];
Console.WriteLine(value);
```

Output:

```
10
```

---

## When to use it?

- Testing scenarios
    
- Proof of concept (POC)
    
- Staging environments
    
- Temporary configuration overrides
    

---

## Important Behavior

- It has very high flexibility
    
- It can override any existing configuration source
    
- Useful when you want to change configuration dynamically without touching files or environment setup
    

---

# Default Load Order & Override Rules (Highest → Lowest)

```csharp
// #1 Initializes a web app builder with defaults
var builder = WebApplication.CreateBuilder(args);
```

---

## Host Configuration Order

1. ASPNETCORE_ prefixed environment variables
    
2. Command-line arguments
    
3. DOTNET_ prefixed environment variables
    

---

## Application Configuration Order

1. Command-line arguments
    
2. Non-prefixed environment variables
    
    - No DOTNET_ or ASPNETCORE_ prefix
        
3. User secrets (development only)
    
4. appsettings.{env}.json
    
5. appsettings.json
    
6. Host configuration fallback
    

---

## Notes

- Configuration is loaded in order from highest priority to lowest
    
- Higher priority sources override lower ones
    
- Command-line arguments have the highest priority
    
- appsettings.json has lower priority compared to most providers
    
- Host configuration acts as a fallback
    

---

# Accessing Configuration Values in .NET

## Example Configuration

```json
{
  "ServiceName": "Appointment Backend",
  "ConnectionStrings": {
    "DefaultConnection": "your_connection_string"
  }
}
```

---

## 1. Access by Key

```csharp
app.Map("/get-value-by-key", (IConfiguration config) =>
{
    return config["ServiceName"];
});
```

- Used to access a single value directly
    
- Suitable for non-hierarchical values
    

---

## 2. Access by Path (Hierarchy)

```csharp
app.Map("/get-value-by-path", (IConfiguration config) =>
{
    return config["ConnectionStrings:DefaultConnection"];
});
```

- Use `:` to navigate nested configuration values
    
- Works with hierarchical structures
    

---

## 3. Using Extension Method (Connection Strings)

```csharp
app.Map("/get-connection-string", (IConfiguration config) =>
{
    return config.GetConnectionString("DefaultConnection");
});
```

- Specialized method for `ConnectionStrings`
    
- Cleaner and recommended for database access
    

---

## 4. Using Generic Method (GetValue)

```csharp
app.Map("/get-value", (IConfiguration config) =>
{
    return config.GetValue<string>("ServiceName");
});
```

- Provides strongly typed access
    
- Returns only a single value (not hierarchical data)
    

---

## Important Note

- `GetValue<T>()` is only for single values
    
- It does not support binding hierarchical objects
    

---

## 5. Access Hierarchical Data Using Section + Get

```csharp
app.Map("/get-value", (IConfiguration config) =>
{
    return config.GetSection("ServiceName").Get<AppSettings>();
});
```

### Explanation

- `GetSection("SectionName")`  
    Retrieves a section from `appsettings.json`
    
- `Get<T>()`  
    Binds the section to a new object of type `AppSettings` and returns it
    

---

## 6. Binding to an Existing Object (Bind)

```csharp
AppSettings appSettings = new();

app.Map("/get-value", (IConfiguration config) =>
{
    config.GetSection("ServiceName").Bind(appSettings);
    return appSettings;
});
```

### Explanation

- `Bind()`  
    Maps configuration values into an already existing object
    

---

## Difference Between Get and Bind

|Method|Behavior|
|---|---|
|Get()|Creates a new object and returns it|
|Bind()|Fills an already existing object|

---

## Summary

- Use `config["Key"]` for simple values
    
- Use `:` for nested values
    
- Use `GetConnectionString()` for connection strings
    
- Use `GetValue<T>()` for strongly typed single values
    
- Use `GetSection().Get<T>()` for hierarchical data
    
- Use `Bind()` when you already have an object instance
    

---

# Options Pattern in .NET

The Options Pattern is a clean and structured way to bind configuration values to strongly typed objects.

It creates a link between configuration (e.g., `appsettings.json`) and C# classes.

---

## Example Configuration

```json
{
  "MySettings": {
    "ServiceName": "Appointment Backend",
    "MaxUsers": 100
  }
}
```

---

## Example Class

```csharp
public class MySettings
{
    public string ServiceName { get; set; }
    public int MaxUsers { get; set; }
}
```

---

## Register in DI Container

### Method 1

```csharp
builder.Services.Configure<MySettings>(
    builder.Configuration.GetSection(nameof(MySettings))
);
```

---

### Method 2

```csharp
builder.Services.AddOptions<MySettings>()
    .Bind(builder.Configuration.GetSection(nameof(MySettings)));
```

---

## Using Options Pattern

---

### 1. IOptions (Singleton)

```csharp
app.Map("/ioption", (IOptions<MySettings> options) =>
{
    return options.Value;
});
```

- Returns the object
    
- Registered as Singleton
    
- Value is loaded once at application startup
    
- Does NOT reflect changes after startup
    

---

### 2. IOptionsSnapshot (Scoped)

```csharp
app.Map("/ioption-snapshot", (IOptionsSnapshot<MySettings> options) =>
{
    return options.Value;
});
```

- Scoped (per request)
    
- Creates a new snapshot for each request
    
- Reflects updated values on every request
    

---

### 3. IOptionsMonitor (Singleton + Real-time Updates)

```csharp
app.Map("/ioption-monitor", (IOptionsMonitor<MySettings> options) =>
{
    return options.CurrentValue;
});
```

- Singleton
    
- Always returns the latest value
    
- Supports change notifications using `OnChange`
    
- Updates automatically when configuration changes
    

---

## Comparison

| Feature           | IConfiguration | IOptions  | IOptionsSnapshot | IOptionsMonitor |
| ----------------- | -------------- | --------- | ---------------- | --------------- |
| Strongly Typed    | No             | Yes       | Yes              | Yes             |
| Hot Reloadable    | No             | No        | Yes (Scoped)     | Yes             |
| Lifetime          | N/A            | Singleton | Scoped           | Singleton       |
| Updates on Change | No             | No        | Per Request      | Real-time       |

---

## Notes on Comparison

- `IConfiguration` is not strongly typed and does not support automatic updates
    
- `IOptions<T>` is strongly typed but static after application startup
    
- `IOptionsSnapshot<T>` is useful for web apps where each request gets fresh data
    
- `IOptionsMonitor<T>` is the most flexible and supports real-time updates with callbacks
    
- `IOptionsMonitor<T>` is recommended for long-running services
    

---

# Conclusion

- .NET provides a powerful and flexible configuration system with multiple providers
    
- Configuration sources are loaded in a defined priority order where higher sources override lower ones
    
- Default configuration (like `appsettings.json`) is automatically loaded
    
- Custom configuration sources can be added manually
    
- Configuration values can be accessed using keys, paths, or binding to objects
    
- The Options Pattern enables clean, strongly typed access to configuration
    
- `IOptions<T>` is suitable for static configuration
    
- `IOptionsSnapshot<T>` is ideal for request-based updates
    
- `IOptionsMonitor<T>` is best for real-time configuration changes
    
- Sensitive data should be stored securely using environment variables or user secrets
    
- In-memory and command-line configurations are useful for testing and runtime overrides
    

---