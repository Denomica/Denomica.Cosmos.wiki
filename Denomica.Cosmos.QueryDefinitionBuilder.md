# QueryDefinitionBuilder Class

The `QueryDefinitionBuilder` class assist you in building a QueryDefinition class to use to execute queries, using for instance methods defined on the [`ContainerAdapter`](./Denomica.Cosmos.ContainerAdapter) class.

It is designed around the [Fluent Interface](https://en.wikipedia.org/wiki/Fluent_interface) pattern to allow you to easily build your query definitions.

The code below shows a simple example of how to use this class.

``` C#
bool newestFirst = true;

var queryDef = new QueryDefinitionBuilder()
    .AppendQueryText("SELECT * FROM c")
    .AppendQueryText(" WHERE")
    .AppendQueryText(" c.type = @type")
    .WithParameter("@type", nameof(SportsCar))

    .AppendQueryText("ORDER BY c.modified")
    .AppendQueryTextIf(" DESC", newestFirst)
    .AppendQueryTextIf(" ASC", !newestFirst)
    .Build();
```
