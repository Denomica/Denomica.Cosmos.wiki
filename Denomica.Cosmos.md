# Denomica.Cosmos

Provides the basic functionalities that most of the other libraries depend on. This is the library that you will also be using in most of your applications.

## Getting Started

Follow the simple steps below to get started with Denomica.Cosmos in your application.

### Install the Nuget Package

The library is available on Nuget at https://www.nuget.org/packages/Denomica.Cosmos

### Configuration

Denomica.Cosmos supports dependency injection, so it is pretty easy to add the necessary services to your application's service collection. The following code shows the most minimal setup that is required.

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

The example below shows you how you can customize the CosmosClientOptions used by the Cosmos DB SDK in your application.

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

## Working With Data

One of the main classes in Denomica.Cosmos is the `Denomica.Cosmos.ContainerAdapter` class. This class wraps around the Microsoft.Azure.Cosmos.Container class and provides several utilities that make working with data stored in Cosmos DB much easier.

The ContainerAdapter provides you with the following methods. Each of these methods have several overloads to cover different needs.

- [`UpsertItemAsync`](./Denomica.Cosmos.ContainerAdapter.UpsertItemAsync) - Insert new or update existing item.
- [`DeleteItemAsync`](./Denomica.Cosmos.ContainerAdapter.DeleteItemAsync) - Delete an item.
- [`FirstOrDefaultAsync`](./Denomica.Cosmos.ContainerAdapter.FirstOrDefaultAsync) - Returns the first item that matches a query, or the default for the requested type if no item matched the query.
- [`PageItemsAsync`](./Denomica.Cosmos.ContainerAdapter.PageItemsAsync) - Returns a set of items that match a query. Allows you to return the next set of items using the continuation token from the previous method call.
- [`EnumItemsAsync`](./Denomica.Cosmos.ContainerAdapter.EnumItemsAsync) - Returns an IAsyncEnumerable instance that allows you to asynchronously enumerate over all of the items matching the given query.

Check the links for details on each of these methods.

The code sample below shows you how to get a hold of the ContainerAdapter instance you have configured in your application.

``` C#
using Microsoft.Extensions.DependencyInjection;
using Denomica.Cosmos;

var provider = new ServiceCollection()
    // Skipping configuration for simplicity.
    // See above for details.
    .BuildServiceProvider();

var adapter = provider.GetRequiredService<ContainerAdapter>();
```

You can of course inject the ContainerAdapter into your own service classes too, as shown below, and then register your service class in your service collection like you normally do.

``` C#
using Denomica.Cosmos;

public class MyServiceClass
{
    public MyServiceClass(ContainerAdapter adapter)
    {
        this.Adapter = adapter 
            ?? throw new ArgumentNullException(nameof(adapter));
    }

    private readonly ContainerAdapter Adapter;
}
```

