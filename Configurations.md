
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

## Conclusion

- .NET supports multiple file-based configuration providers
    
- Default configuration files are loaded automatically
    
- Custom files must be manually registered
    
- Behavior can be controlled via options like optional and reloadOnChange
    

---
