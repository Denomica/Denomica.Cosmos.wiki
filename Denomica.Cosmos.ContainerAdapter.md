# ContainerAdapter Class

The `ContainerAdapter` class wraps the [`Microsoft.Azure.Cosmos.Container`](https://learn.microsoft.com/dotnet/api/microsoft.azure.cosmos.container) instance configured in your application. It provides a set of functions that facilitate working with data stored in a Cosmos DB container. All of these functions have multiple overloaded versions to better cover various uses cases.

## When to Use

Use `ContainerAdapter` when you want:

- A simpler API over `Container` for common query, paging, upsert, and delete operations
- Typed and untyped query support
- A reusable pagination object (`PageResult<T>`) with continuation token support

## Methods

The `ContainerAdapter` defines the following methods.

### CreatePartitionKey

Creates a `PartitionKey` from an object value.

``` C#
PartitionKey CreatePartitionKey(object? value)
```

Supported input shapes include `string`, `Guid`, numeric values, boolean values, and `JsonElement` scalar values.

### FirstOrDefaultAsync

Returns the first matching item (or `null`/default when no result exists).

Key overloads:

``` C#
Task<JsonDictionary?> FirstOrDefaultAsync(QueryDefinition query)
Task<TItem> FirstOrDefaultAsync<TItem>(QueryDefinition query, Type? returnAs = null)
Task<TItem> FirstOrDefaultAsync<TItem>(IQueryable<TItem> query, Type? returnAs = null)
Task<TItem> FirstOrDefaultAsync<TItem>(Func<IQueryable<TItem>, IQueryable<TItem>> queryShaper, Type? returnAs = null)
Task<JsonDictionary?> FirstOrDefaultAsync(string id, PartitionKey partitionKey)
```

The `returnAs` parameter (when used) must be compatible with `TItem`.


### EnumItemsAsync

These methods allow asynchronous streaming over all matching items. Each overload returns `IAsyncEnumerable<T>`.

Key overloads:

``` C#
IAsyncEnumerable<TItem> EnumItemsAsync<TItem>(IQueryable<TItem> query, Type? returnAs = null, QueryRequestOptions? requestOptions = null)
IAsyncEnumerable<TItem> EnumItemsAsync<TItem>(Func<IQueryable<TItem>, IQueryable<TItem>> queryShaper, Type? returnAs = null, QueryRequestOptions? requestOptions = null)
IAsyncEnumerable<TItem> EnumItemsAsync<TItem>(QueryDefinition query, Type? returnAs = null, QueryRequestOptions? requestOptions = null)
IAsyncEnumerable<JsonDictionary> EnumItemsAsync(QueryDefinition query, QueryRequestOptions? requestOptions = null)
```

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

Allows you to retrieve a single page at a time. These methods return `PageResult<T>` that includes:

- `Items`
- `ContinuationToken`
- `RequestCharge`
- `StatusCode`

Key overloads:

``` C#
Task<PageResult<TItem>> PageItemsAsync<TItem>(IQueryable<TItem> query, string? continuationToken = null, Type? returnAs = null, QueryRequestOptions? requestOptions = null)
Task<PageResult<TItem>> PageItemsAsync<TItem>(Func<IQueryable<TItem>, IQueryable<TItem>> queryShaper, string? continuationToken = null, Type? returnAs = null, QueryRequestOptions? requestOptions = null)
Task<PageResult<TItem>> PageItemsAsync<TItem>(QueryDefinition query, string? continuationToken = null, Type? returnAs = null, QueryRequestOptions? requestOptions = null)
Task<PageResult<JsonDictionary>> PageItemsAsync(QueryDefinition query, string? continuationToken = null, QueryRequestOptions? requestOptions = null)
```

Continuation pattern example:

``` C#
var firstPage = await adapter.PageItemsAsync<Vehicle>(queryDef);

if (!string.IsNullOrWhiteSpace(firstPage.ContinuationToken))
{
    var secondPage = await firstPage.GetNextPageAsync();
}
```

### UpsertItemAsync

Upserts an item into your Cosmos DB container. The main benefit of using this method over the [`Container.UpsertItemAsync`](https://learn.microsoft.com/dotnet/api/microsoft.azure.cosmos.container.upsertitemasync) method is that this method always returns the upserted item as the same type that was upserted.

Let's have a look at the method signature of one of the overloaded methods.

``` C#
Task<ItemResponse<TItem>> UpsertItemAsync<TItem>(TItem item, PartitionKey? partitionKey = null, ItemRequestOptions? requestOptions = null)
```

There is also an object overload:

``` C#
Task<ItemResponse<object>> UpsertItemAsync(object item, PartitionKey? partitionKey = null)
```

When building reusable code with generics, you often end up using type parameters that specify a common parent class. Let's say you have a `SportsCar` class that inherits from the `Vehicle` class. If you would call the [`Container.UpsertItemAsync<Vehicle>`](https://learn.microsoft.com/dotnet/api/microsoft.azure.cosmos.container.upsertitemasync) method and specify your `SportsCar` instance as the item to upsert, the method would return it as an instance of the `Vehicle` class without any additional properties defined on the `SportsCar` class.

The `UpsertItemAsync` method in `Denomica.Cosmos` returns the upserted item as the same type as the item parameter passed in to the method. In the same example above, that would be the upserted `SportsCar` instance, not a `Vehicle` instance.

### DeleteItemAsync

Allows you to delete items.

``` C#
Task DeleteItemAsync(string id, PartitionKey partition, bool throwIfNotfound = true)
Task DeleteItemAsync(string id, string? partition, bool throwIfNotfound = true)
```

If `throwIfNotfound` is true, the adapter first checks existence and throws when the item is not found.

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
