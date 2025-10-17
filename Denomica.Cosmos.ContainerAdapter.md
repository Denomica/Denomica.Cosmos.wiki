# ContainerAdapter Class

The `ContainerAdapter` class wraps the [`Microsoft.Azure.Cosmos.Container`](https://learn.microsoft.com/dotnet/api/microsoft.azure.cosmos.container) instance configured in your application. It provides a set of functions that facilitate working with data stored in a Cosmos DB container. All of these functions have multiple overloaded versions to better cover various uses cases.

## Methods

The `ContainerAdapter` defines the following methods.

### FirstOrDefaultAsync

These methods return the first item that match a given query or other condition.


### EnumItemsAsync

These methods allows you to asynchronously enumerate over all items that match a given query. Each overload returns an `IAsyncEnumerable` instance that allows you to enumerate all items, as shown in the code sample below. You don't have to worry about paging or iterating. Just use a simple `foreach` loop.

``` C#
var result = adapter
    .EnumItemsAsync<Vehicle>(q => q
        .Where(x => x.Type == nameof(SportsCar))
        .OrderBy(x => x.Modified)
    );

await foreach(var item in result)
{
    // Process each item.
}
```

This code demonstrates one of the overloaded versions that allows you to easily use LINQ to define the query.

### PageItemsAsync

Allow you to get a page of items that match a given query. These methods return a `PageResult` object that contains a `ContinuationToken` (among other things). Use this continuation token to get the next set of items. If no continuation token is returned, it means that there are no more items to retrieve.

These methods provide similar overloaded versions that the `EnumItemsAsync` methods provide.

### UpsertItemAsync

Upserts an item into your Cosmos DB container. The main benefit of using this method over the [`Container.UpsertItemAsync`](https://learn.microsoft.com/dotnet/api/microsoft.azure.cosmos.container.upsertitemasync) method is that this method always returns the upserted item as the same type that was upserted.

Let's have a look at the method signature of one of the overloaded methods.

``` C#
Task<ItemResponse<TItem>> UpsertItemAsync<TItem>(TItem item, PartitionKey? partitionKey = null, ItemRequestOptions? requestOptions = null)
```

When building reusable code with generics, you often end up using type parameters that specify a common parent class. Let's say you have a `SportsCar` class that inherits from the `Vehicle` class. If you would call the [`Container.UpsertItemAsync<Vehicle>`](https://learn.microsoft.com/dotnet/api/microsoft.azure.cosmos.container.upsertitemasync) method and specify your `SportsCar` instance as the item to upsert, the method would return it as an instance of the `Vehicle` class without any additional properties defined on the `SportsCar` class.

The `UpsertItemAsync` method in `Denomica.Cosmos` returns the upserted item as the same type as the item parameter passed in to the method. In the same example above, that would be the upserted `SportsCar` instance, not a `Vehicle` instance.

### DeleteItemAsync

Allows you to delete items.

## Access a ContainerAdapter Instance

The code sample below shows you how to get a hold of the `ContainerAdapter` instance you have configured in your application.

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
