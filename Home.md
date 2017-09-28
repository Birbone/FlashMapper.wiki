## Introduction

**FlashMapper** is a .net-library that provides you with declarative way to convert one or more objects into another. 
FlashMapper has very simple and intuitive configuration syntax. There is also an extension library that allows you to create simple standalone mapper services which follows IoC pattern.

## Usage
Let's assume you have two classes. First is your database model:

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

The second is the model of your API response:

```csharp
public class PersonAPIModel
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

To get an object of type `PersonAPIModel` from `Person` object using FlashMapper, first you need to configure mapping somewhere in the initialization code:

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
        mappingConfiguration.CreateMapping<Person, PersonAPIModel>(
            p => new PersonAPIModel
            {
                Name = p.FirstName + " " + p.LastName,
                PersonId = p.Id
            });
    }
}
```
Where `mappingConfiguration` is a singleton object that contains all mapping configurations.

At first glance this code may seem like a simple imperative code you could write without any libraries. But in fact the first parameter of the `CreateMapping` method is a `LambdaExpression`. FlashMapper completes this expression by mapping properties `PhoneNumber` and `Email` automatically.

Now you can use this configuration to convert objects.

```csharp
public PersonAPIModel GetPerson(int personId)
{
    var person = personsRepository.Find(personId);
    var apiModel = mappingConfiguration.Convert(person).To<PersonAPIModel>();
    return apiModel;
}
```
In this code `mappingConfiguration` is the same singleton object that you used for configuration earlier.

Here is the benefits of this approach:

First is the obvious one. You dont need to manually map every property from source and destination class.

The second is an additional consistency check. Imagine you add some property in destination class. If FlashMapper finds the same property in source class, it will just automatically map these two properties, otherwise it throws an exception during application initialization.

## What else you can do with FlashMapper?

1. Not only convert objects but also transfer data from one object to other existing object:
```csharp
...
public void InitMappings()
{
    mappingConfiguration.CreateMapping<PersonViewModel, Person>(
        vm => new Person
        {
            Id = MappingOptions.Ignore(),
            Timestamp = MappingOptions.Ignore<byte[]>()
        })
}
...

...
public ActionResult Edit(PersonViewModel model)
{
    var existingPerson = personsRepository.Find(model.Id);
    if (existingPerson == null)
    {
        var newPerson = mappingConfiguration.Convert(model).To<Person>();
        personsRepository.Add(newPerson);
    }
    else
    {
        mappingConfiguration.MapData(model, existingPerson);
        personsRepository.Update(existingPerson);
    }
}
...
```

2. Convert from multiple sources:

```csharp
//...
public void InitMappings()
{
    mappingConfiguration.CreateMapping<Source1, Source2, Source3, Destination>(
        (s1, s2, s3) => new Destination
        {
            Data1 = s1.Data1.ToString(),
            Data4 = s3.Data4_1 + s3.Data4_2
        })
}
//...

//...
    var destination = mappingConfiguration.Convert(source1, source2, source3).To<Destination>();
//...
```
3. Create standalone builders and then use them:
```csharp
public interface IPersonDTOBuilder: IBuilder<Person, PersonDTO>
{
}

public class PersonDTOBuilder: FlashMapperBuilder<Person, PersonDTO, PersonDTOBuilder>, IPersonDTOBuilder
{
    private readonly IAgeCalculator ageCalculator;

    public PersonDTOBuilder(IMappingConfiguration mappingConfiguration, IAgeCalculator ageCalculator) : base(mappingConfiguration)
    {
        this.ageCalculator = ageCalculator;
    }
    
    protected override void ConfigureMapping(IFlashMapperBuilderConfigurator<Person, PersonDTO> configurator)
    {
        configurator.CreateMapping(p => new PersonDTO
        {
            Age = ageCalculator.GetPersonAge(p.BirthDate)
        })
    }
}

//...
public PersonDTO GetPerson(int personId)
{
    var person = personRepository.Find(personId);
    var personDTO = personDTOBuilder.Build(person);
    return personDTO;
}
//...
```