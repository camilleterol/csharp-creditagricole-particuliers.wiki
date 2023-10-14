This C# SDK has been developed to be a drop-in library to your project.

# Dependency injection

Before being able to use the SDK, you need to register it into your services collection.

```csharp
using CreditAgricoleSdk;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

using IHost host = Host.CreateDefaultBuilder(args)
    .ConfigureServices(services =>
    {
        services
            .AddCreditAgricoleSdk()
            .AddScoped<Client>()
        ;
    })
    .Build();

await host.RunAsync();
```

Then you can retrieve the client in the class you need to use it.


```csharp
var client = host.Services.GetService<Client>();

if (client is null)
    throw new Exception("An error happened when setting up the app!");
```

# Authentication

The first step is to authenticate. You need to provide the administrative department of your bank, and the credentials (username and password) provided by the bank.


```csharp
await client.Login(33, "96700000000", "000000");
```

After you have fetched the information you need through the SDK, do not forget to logout.

```csharp
await client.Logout();
```