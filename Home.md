# Denomica.Cosmos

A set of .NET libraries that facilitate working with data in Azure Cosmos DB.

## Getting Started

You only need three things to begin:

1. Install the `Denomica.Cosmos` package.
2. Register services with `AddCosmosServices()`.
3. Resolve `ContainerAdapter` from DI and start querying/upserting.

``` C#
using Denomica.Cosmos;
using Microsoft.Extensions.DependencyInjection;

var provider = new ServiceCollection()
	.AddCosmosServices()
	.WithContainerAdapter((opt, sp) =>
	{
		opt.ConnectionString = "<connection-or-endpoint>";
		opt.DatabaseId = "<database-id>";
		opt.ContainerId = "<container-id>";
	})
	.Services
	.BuildServiceProvider();

var adapter = provider.GetRequiredService<ContainerAdapter>();
```

## Authentication Options

### AccountKey Authentication

Use a full Cosmos connection string that includes `AccountKey`.

``` C#
using Denomica.Cosmos;
using Microsoft.Extensions.DependencyInjection;

var provider = new ServiceCollection()
	.AddCosmosServices()
	.WithContainerAdapter((opt, sp) =>
	{
		opt.ConnectionString = "AccountEndpoint=https://<account>.documents.azure.com:443/;AccountKey=<key>;";
		opt.DatabaseId = "<database-id>";
		opt.ContainerId = "<container-id>";
	})
	.Services
	.BuildServiceProvider();
```

### TokenCredential Authentication

Use endpoint-style input and register a token credential.

``` C#
using Denomica.Cosmos;
using Microsoft.Extensions.DependencyInjection;

var provider = new ServiceCollection()
	.AddCosmosServices()
	.AddDefaultTokenCredential()
	.WithContainerAdapter((opt, sp) =>
	{
		opt.ConnectionString = "https://<account>.documents.azure.com:443/";
		opt.DatabaseId = "<database-id>";
		opt.ContainerId = "<container-id>";
	})
	.Services
	.BuildServiceProvider();
```

## Next Steps

- Package list: [NuGet Packages](./Nuget-Packages)
- Core package overview: [Denomica.Cosmos](./Denomica.Cosmos)
- Service registration details: [CosmosServicesBuilder](./Denomica.Cosmos.Configuration.CosmosServicesBuilder)
