# Denomica.Cosmos.Model

This library defines a set of model classes that you can use as base for your own model classes. They are designed to work as model classes for data stored in Azure Cosmos DB.

## When to Use

Use this package when you want reusable base classes for Cosmos documents, including optional timestamp fields and synthetic partition key composition.

The classes are described in the chapters below.

## DocumentBase Class

The base class for all other model classes. The `DocumentBase` class defines the following properties.

- `Id: string` - Represents the `id` attribute on documents stored in Cosmos DB. This is the only attribute that is required by Cosmos DB that all documents must have. It is used to uniquely identify the document within a single logical partition.
- `Type: string` - Corresponds to the `type` attribute on JSON documents stored in Cosmos DB. Defaults to the name of the class that inherits from the `DocumentBase` class. Allows you to stored different kinds of JSON documents in your Cosmos DB container, and effectively filter on the `type` attribute.

In addition to these properties, the DocumentBase class also defines the following methods.

- `GetProperty<T>()` (several overloads) - Returns the value of a named property, or a default value that you can specify in the overloaded versions.
- `SetProperty<T>()` - Sets the value of a named property and returns `true` when the property value changed.
- `OnPropertyValueChanged` - Called when the value of a named property has changed.

It is highly recommended to use the `GetProperty` and `SetProperty` methods in the getters and setters on your custom model classes. Especially if you use the `SyntheticPartitionKeyDocumentBase` class it is imperative to use these methods in order for that base class to work properly.

## TimestampedDocumentBase Class

Inherits from the DocumentBase class and adds the following properties.

- `Created: DateTimeOffset` - A timestamp that you can use to store when the document originally was created.
- `Modified: DateTimeOffset` - A timestamp that you can use to store when the document was last modified.

> Note! Your application is responsible for managing these timestamps. `Denomica.Cosmos` or `Denomica.Cosmos.Model` does not currently take care of managing these for you.

## SyntheticPartitionKeyDocumentBase Class

Even though the only truly required attribute on JSON documents stored in Cosmos DB is the `id` attribute, it is also highly recommended to also specify an attribute that is configured as your document's partition key attribute. The path to the partition key attribute is defined on a container level, so all documents that you store in the same container must have the same attribute that represents the path to the partition key.

This is where the `SyntheticPartitionKeyDocumentBase` comes in. It supports the [synthetic partition key](https://learn.microsoft.com/azure/cosmos-db/nosql/synthetic-partition-keys) pattern by defining the `Partition` property. This property corresponds to the `partition` attribute on the JSON documents that are stored in Cosmos DB. When you configure your Cosmos DB container, specify `/partition` as the path to your partition key.

There are many ways you can use to control what value is stored in the `Partition` property. The easiest way is to override the Partition property and construct the value it returns from the getter using other properties of your model class.

Another way is to use the `PartitionKeyPropertyAttribute` attribute on the properties in your model classes that you want to be included in the value of the `Partition` property.

The sample code below shows you how to use the `PartitionKeyPropertyAttribute` attribute.

``` C#
using Denomica.Cosmos.Model

public class Employee : SyntheticPartitionKeyDocumentBase
{

    [PartitionKeyProperty(1, formatString: "{0:yyyy-MM}")]
    public DateTime HireDate
    {
        get { return this.GetProperty<DateTime>(nameof(HireDate)); }
        set { this.SetProperty(nameof(HireDate), value); }
    }

    [PartitionKeyProperty(0)]
    public override string Type {
        get => base.Type; 
        set => base.Type = value; 
    }

}
```

If you would have an employee that you hired on September 16th 2025, you would get a JSON document in Cosmos DB that looks something like this.

``` JSON
{
    "id": "007",
    "partition": "Employee/2025-09",
    "type": "Employee",
    "hireDate": "2025-09-16",
    "created": "2025-09-16T09:30:00",
    "modified": "2025-09-16T09:30:00"
}
```

It is important also to recognize that the properties you choose to be included in the partition key should not be properties that typically change, because that would produce a different partition key. Cosmos DB, the `id` attribute is only unique within the same logical partition, so if the logical partition changes, you will end up with another JSON document with the same `id` attribute, which is probably not what you want.

## Supporting Classes

The classes described below are not used as model classes. Instead, they support the model classes.

### PartitionKeyPropertyAttribute Class

An attribute class that you use on properties you want to be included in the value of a property key in model classes that inherit from the `SyntheticPartitionKeyDocumentBase` model class.

### PropertyValueChangedEventArgs Class

The event arguments class for the `OnPropertyValueChanged` method in the `DocumentBase` model class.

### VectorEmbedding Class

A class that you can use to store vector embeddings for your model classes. This is useful if you want to leverage the [Vector Search feature in Cosmos DB](https://learn.microsoft.com/azure/cosmos-db/nosql/vector-search). You can read more about Cosmos DB Vector Search in this blog article: [Cosmos DB Vector Search – An Introduction](https://mikaberglund.com/cosmos-db-vector-search-an-introduction/)

## Related Pages

- [`Denomica.Cosmos`](./Denomica.Cosmos)
- [`Denomica.Cosmos.ContainerAdapter`](./Denomica.Cosmos.ContainerAdapter)
