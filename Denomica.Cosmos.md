# Denomica.Cosmos

Provides the basic functionalities that most of the other libraries depend on. This is the library that you will also be using in most of your applications.

## Getting Started

Follow the simple steps below to get started with `Denomica.Cosmos` in your application.

### Install the Nuget Package

The library is available on Nuget at https://www.nuget.org/packages/Denomica.Cosmos

### Configuration

`Denomica.Cosmos` supports dependency injection, so it is pretty easy to add the necessary services to your application's service collection. The following code shows the most minimal setup that is required.

``` C#
using Microsoft.Extensions.DependencyInjection;

var provider = new ServiceCollection()
    .AddCosmosServices()
    .WithContainerAdapter((opt, sp) =>
    {
        opt.ConnectionString = [Your Cosmos DB connection string];
        opt.DatabaseId = [Your database ID];
        opt.ContainerId = [Your Container ID];
    })
    .Services

    .BuildServiceProvider();
```

The `AddCosmosServices()` method returns an instance of a [`CosmosServicesBuilder`](./Denomica.Cosmos.Configuration.CosmosServicesBuilder) class. You can use this instance to further customize how you want the Cosmos DB SDK to behave.

The example below shows you how you can customize the `CosmosClientOptions` used by the Cosmos DB SDK in your application.

``` C#
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Azure.Cosmos;

var provider = new ServiceCollection()
    .AddCosmosServices()
    .WithCosmosClientOptions((options, sp) =>
    {
        options.SerializerOptions = new CosmosSerializationOptions
        {
            PropertyNamingPolicy = CosmosPropertyNamingPolicy.CamelCase,
            IgnoreNullValues = true
        };
    }).Services

    .BuildServiceProvider();
```

## Main Classes

The `Denomica.Cosmos` library defines the following classes that facilitate reading and writing data in a Cosmos DB container.

- [`ContainerAdapter`](./Denomica.Cosmos.ContainerAdapter) - The most important class that you use in your application to read and write data. Wraps the [`Microsoft.Azure.Cosmos.Container`](https://learn.microsoft.com/dotnet/api/microsoft.azure.cosmos.container) class and provides additional functionality to make it easier to work with your data.
- [`QueryDefinitionBuilder`](./Denomica.Cosmos.QueryDefinitionBuilder) - A builder class for building instances of the [`Microsoft.Azure.Cosmos.QueryDefinition`](https://learn.microsoft.com/dotnet/api/microsoft.azure.cosmos.querydefinition) class.
- [`CosmosServicesBuilder`](./Denomica.Cosmos.Configuration.CosmosServicesBuilder) - Configuration builder that assists you in configuring `Denomica.Cosmos` to fit your application's needs.
