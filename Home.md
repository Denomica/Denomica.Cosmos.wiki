# Denomica.Cosmos

A set of .NET libraries that facilitate working with data in Azure Cosmos DB.

## List of Libraries

- [`Denomica.Cosmos`](./Denomica.Cosmos) - Provides the basic functionalities that most of the other libraries depend on. This is the library that you will also be using in most of your applications.
- [`Denomica.Cosmos.Model`](./Denomica.Cosmos.Model) - Provides a set of model classes that are designed to work as base classes for your own model classes. These model classes provide much of the boilerplate code that you otherwise would put in your own model classes.
- [`Denomica.Cosmos.Odata`](./Denomica.Cosmos.Odata) - Provides functionality to turn OData query string parameters into instances of the [`QueryDefinition`](https://learn.microsoft.com/dotnet/api/microsoft.azure.cosmos.querydefinition) class defined in [`Microsoft.Azure.Cosmos`](https://www.nuget.org/packages/Microsoft.Azure.Cosmos).
- [`Denomica.Cosmos.SchemaOrg`](./Denomica.Cosmos.SchemaOrg) - Provides model classes and functionality that facilitates storing JSON documents conforming to the [Schema.org](https://schema.org) specification in Azure Cosmos DB.

## Available on Nuget

These libraries are all available on Nuget.

- [`Denomica.Cosmos`](https://www.nuget.org/packages/Denomica.Cosmos)
- [`Denomica.Cosmos.Model`](https://www.nuget.org/packages/Denomica.Cosmos.Model)
- [`Denomica.Cosmos.Odata`](https://www.nuget.org/packages/Denomica.Cosmos.Odata)
- `Denomica.Cosmos.SchemaOrg` (Available soon)
