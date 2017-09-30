## Use pattern Core to make simple IOC

We have this code for example :

```csharp
public class ElectricMoto : IMotor
{
    public void Start()
    {
        Console.WriteLine("Motor started !!");
    }
}

public interface IMotor
{
    void Start();
}

public class Car 
{
    private IMotor motor;

    public Car(IMotor motor)
    {
        this.motor = motor;
    }

    public void Start()
    {
        this.motor.Start();
    }
}

```

Add **Pattern.Core** and **Pattern.Config** nuget packages to the project.

```PowerShell
Install-Package Pattern.Core
Install-Package Pattern.Config
```

To make injection works you must to declare a context like this :

```csharp
var kernel = new Kernel();
```

For use electric motor you must to bind interface to the concrete class. 

```csharp
kernel.Bind<IMotor>().To<ElectricMotor>();
```

The car has no interface, so you can bind to self

```csharp
kernel.Bind<Car>().ToSelf();
```


Now you can start the car like this :
```csharp

var car = kernel.Get<Car>();

car.Start();
```

Only constructor injection works with pattern.