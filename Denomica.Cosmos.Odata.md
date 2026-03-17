# Denomica.Cosmos.Odata

`Denomica.Cosmos.Odata` helps you convert OData query options into a Cosmos `QueryDefinition`.

## When to Use

Use this package when your API accepts OData query options (for example `$filter`, `$select`, `$orderby`) and you want to execute equivalent Cosmos SQL queries.

## Main Extension Methods

The package extends `QueryDefinitionBuilder` and `ODataUriParser` with:

- `AppendSelectAndExpand(ODataUriParser)`
- `AppendFilter(ODataUriParser)`
- `AppendOrderBy(ODataUriParser)`
- `CreateQueryDefinition()`

## Typical Flow

``` C#
using Denomica.Cosmos.Odata;
using Denomica.OData;

var uriParser = new EdmModelBuilder()
	.AddEntity<Person>(nameof(Person.Id), "persons")
	.Build()
	.CreateUriParser("https://api.company.com/persons?$filter=id eq 'jay-d'");

var query = uriParser.CreateQueryDefinition();
var persons = await adapter.EnumItemsAsync<Person>(query).ToListAsync();
```

## Building in Steps

If needed, you can build query text in phases:

``` C#
var query = new QueryDefinitionBuilder()
	.AppendSelectAndExpand(uriParser)
	.AppendFilter(uriParser)
	.AppendOrderBy(uriParser)
	.Build();
```

## Notes

- `$select` path items are supported.
- Date filter values are converted to `DateOnly` when building filter parameters.
- Unsupported OData node/operator shapes throw `NotSupportedException`.

