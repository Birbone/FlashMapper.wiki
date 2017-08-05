## FlashMapper Home Page

**FlashMapper** is a .net-library that provides you declarative way to convert one or more objects into another. 
FlashMapper has very simple and intuitive configuration syntax. There is also an extension library that allows you to create simple mapper services that follows IoC pattern.

Let's say you have to classes. First is your database model:

```csharp
public class Person
{
    [Key]
    public int Id { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string PhoneNumber { get; set; }
    public string Email { get; set; }
    [Timestamp]
    public byte[] Timestamp { get; set; }
}
```

Second is the model of your API response:

```csharp
public class PersonAPI
{
    [JsonProperty("personId")]
    public int PersonId { get; set; }
    [JsonProperty("name")]
    public string Name { get; set; }
    [JsonProperty("phoneNumber")]
    public string PhoneNumber { get; set; }
    [JsonProperty("email")]
    public string Email { get; set; }
}
```

Now to get an object of type PersonAPI from Person object using FlashMapper, first you need to configure mapping somewhere in the initialization code:

```csharp
public class FlashMapperInitializer: IInitializer
{
    private readonly IMappingConfiguration mappingConfiguration;
    public FlashMapperInitializer(IMappingConfiguration mappingConfiguration)
    {
        this.mappingConfiguration = mappingConfiguration;
    }
    
    public void Init()
    {
        mappingConfiguration.CreateMapping<Person, PersonAPI>(
            p => new PersonAPI
            {
                Name = p.FirstName + " " + p.LastName,
                PersonId = p.Id
            });
    }
}
```
In this code `mappingConfiguration` is a singleton object that contains all configurations.

At first glance this code may seem like a simple imperative code you could write without any libraries. But actually first parameter of the `CreateMapping` method is a .net `LambdaExpression`. FlashMapper completes this expression by 
