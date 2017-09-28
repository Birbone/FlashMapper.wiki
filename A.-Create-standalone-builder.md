You can create standalone builders which will follow IoC-pattern. That will allow you to pass some business logic into mapping through builder's constructor.

Check [[this|3.-Configuration-to-use-standalone-builders]] page to see how to configure you app to use standalone builders.

Lets say you have a webform on which your consumer types his full name in a single input, you get the value of this input in `PersonVM` class, and then want to get your database `Person` object which have name parts separatly.

```c#
public interface IPersonBuilder: IBuilder<PersonVM, Person> { }

public class PersonBuilder: FlashMapperBuilder<PersonInput, Person, PersonBuilder>, IPersonBuilder
{
    private readonly IPersonNameParser personNameParser;
    public PersonBuilder(IMappingConfiguration mappingConfiguration, IPersonNameParser personNameParser): base(mappingConfiguration)
    {
        this.personNameParser = personNameParser;
    }

    protected override void ConfigureMapping(IFlashMapperBuilderConfigurator<PersonInput, Person> configurator)
    {
        configurator.CreateMapping(pi => new Person
        {
            Id = MappingOptions.Ignore(),
            FirstName = personNameParser.GetFirstName(pi.FullName),
            LastName = personNameParser.GetLastName(pi.FullName)
        });
    }
}
```

**Notice that the last generic argument of base `FlashMapperBuilder` class must be your builder itself.**

## Mapping settings

Configurator's `CreateMapping` method returns `IFlashMapperSettingsBuilder` which allows you to configure your mapping settings.

```c#
configurator.CreateMapping(pi => new Person
{
    FirstName = personNameParser.GetFirstName(pi.FullName),
    LastName = personNameParser.GetLastName(pi.FullName)
})
.UnresolvedBehavior(UnresolvedPropertyBehavior.Ignore);
```

## Resolve extra parameters

Configurator also has `ResolveExtraParameter` method which lets you resolve some virtual mapping parameters. For example if need to load some more data from database to build result model.

```c#
public interface IOrderAPIBuilder: IBuilder<Order, OrderAPI> { }

public class OrderAPIBuilder: FlashMapperBuilder<Order, OrderAPI, OrderAPIBuilder>, IOrderAPIBuilder
{
    private readonly IRepository<Person> personsRepository;
    private readonly IRepository<Address> addressesRepository;
    private readonly IFullAddressBuilder fullAddressBuilder;

    public OrderAPIBuilder(IMappingConfiguration mappingConfiguration, 
        IRepository<Person> personsRepository,
        IRepository<Address> addressesRepository,
        IFullAddressBuilder fullAddressBuilder): base(mappingConfiguration)
    {
        this.personsRepository = personsRepository;
        this.addressesRepository = addressesRepository;
        this.fullAddressBuilder = fullAddressBuilder;
    }

    protected override void ConfigureMapping(IFlashMapperBuilderConfigurator<Order, OrderAPI> configurator)
    {
        configurator.ResolveExtraParameter(order => personsRepository.Find(order.PersonId))
            .ResolveExtraParameter((order, person) => addressesRepository.Find(order.AddressId))
            .CreateMapping((order, person, address) => new OrderAPI
                {
                    Recipient = $"{person.FirstName} {person.LastName}",
                    DeliveryAddress = fullAddressBuilder.GetFullAddress(address),
                })
            .CollisionBehavior(SelectSourceCollisionBehavior.ChooseAny);
    }
}
```

## Multiple sources

Standalone builders support up to 14 sources.

```c#
public interface IMyBuilder: IBuilder<Source1, Source2, Source3, Destination> { }

public class MyBuilder: FlashMapperBuilder<Source1, Source2, Source3, Destination, MyBuilder>, IMyBuilder { /*...*/ }
```