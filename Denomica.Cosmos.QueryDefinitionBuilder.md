# QueryDefinitionBuilder Class

The `QueryDefinitionBuilder` class assists you in building `QueryDefinition` instances for Cosmos queries, for example when calling methods on [`ContainerAdapter`](./Denomica.Cosmos.ContainerAdapter).

It is designed around the [Fluent Interface](https://en.wikipedia.org/wiki/Fluent_interface) pattern to allow you to easily build your query definitions.

## When to Use

Use this builder when query text and parameters are dynamic and you want readable, composable query creation.

The code below shows a simple example of how to use this class.

``` C#
bool newestFirst = true;

var queryDef = new QueryDefinitionBuilder()
    .AppendQueryText("SELECT * FROM c")
    .AppendQueryText(" WHERE c.type = @type")
    .WithParameter("@type", nameof(SportsCar))

    .AppendQueryText(" ORDER BY c.modified")
    .AppendQueryTextIf(" DESC", newestFirst)
    .AppendQueryTextIf(" ASC", !newestFirst)
    .Build();
```

## Methods

### AppendQueryText

Appends raw text to the query buffer.

``` C#
QueryDefinitionBuilder AppendQueryText(string text)
```

### AppendQueryTextIf

Appends query text only when a synchronous condition is true.

``` C#
QueryDefinitionBuilder AppendQueryTextIf(string text, bool condition)
```

### AppendQueryTextIfAsync

Appends query text only when an asynchronous condition returns true.

``` C#
Task<QueryDefinitionBuilder> AppendQueryTextIfAsync(string text, Func<Task<bool>> condition)
```

### WithParameter

Adds a required parameter.

``` C#
QueryDefinitionBuilder WithParameter(string name, object value)
```

`WithParameter` throws if the same parameter name is added twice.

### WithParameterIf

Adds parameters conditionally.

``` C#
QueryDefinitionBuilder WithParameterIf(string name, object value, bool condition)
```

``` C#
QueryDefinitionBuilder WithParameterIf(string name, Func<object> valueProvider, bool condition)
```

The `Func<object>` overload is useful when value creation is expensive and should happen only if needed.

### WithParameterIfAsync

Asynchronous conditional parameter APIs.

``` C#
Task<QueryDefinitionBuilder> WithParameterIfAsync(string name, object value, Func<Task<bool>> condition)
```

``` C#
Task<QueryDefinitionBuilder> WithParameterIfAsync(string name, Func<Task<object>> valueProvider, Func<Task<bool>> condition)
```

### Parameters

Current parameter dictionary.

``` C#
IDictionary<string, object> Parameters { get; }
```

### Build

Builds the final `QueryDefinition` from accumulated query text and parameters.

``` C#
QueryDefinition Build()
```

## Example With Conditional Parameters

``` C#
bool includeType = true;
string? group = "cars";

var builder = new QueryDefinitionBuilder()
    .AppendQueryText("SELECT * FROM c WHERE 1 = 1")
    .AppendQueryTextIf(" AND c.type = @type", includeType)
    .WithParameterIf("@type", nameof(SportsCar), includeType)
    .AppendQueryTextIf(" AND c.group = @group", !string.IsNullOrWhiteSpace(group))
    .WithParameterIf("@group", () => group!, !string.IsNullOrWhiteSpace(group));

var query = builder.Build();
```
