## Create your own factory

Exemple of factory who return car with started motor.

```csharp

public class CarFactory : IFactory
{
    private IKernel kernel;

    public CarFactory(IKernel kernel)
    {
        this.kernel = kernel;
    }

    public virtual object Create(CallContext callContext, object[] parameters1)
    {
        var motor = this.kernel.Get<IMotor>();

        motor.Start();

        return new Car(motor);
    }
}
```

Now you must to bind your factory.
```csharp
kernel.Bind<Car>().ToFactory<CarFactory>();
```