First thing you need is a singleton object of type MappingConfiguration in your application.

You can either configurate it using your favorite ioc-container:
```csharp
public class AppModule: NinjectModule
{
    public override void Load()
    {
        Kernel.Bind<IMappingConfiguration>().To<MappingConfiguration>.InSingletonScope();
    }
}
```

Or create singleton manually:

```csharp
public class Mapper
{
    private static IMappingConfiguration instance;
    public static IMappingConfiguration Instance 
    {
        get { return instance ?? (instance = new MappingConfiguration()); }
    }
}
```

Then somewhere in initialization code you need to get your singleton mapper and configure it:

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
        mappingConfiguration.CreateMapping<Person, PersonAPI>(...);
        mappingConfiguration.CreateMapping<Order, OrderAPI>(...);
        // OR like this
        Mapper.Instance.CreateMapping<Person, PersonAPI>(...);
        Mapper.Instance.CreateMapping<Order, OrderAPI>(...);
    }
}
```

And then you can use this singleton mappingConfiguration to convert objects.

```csharp

```