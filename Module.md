## Use Module

To use modul on you application you must to add package "Pattern.Module". 

```PowerShell
Install-Package Patter.Module
```

Now you must to declare your binding in a module class.

```csharp
public class CarModule : IModule
{
    public void Load(IKernel kernel)
    {
        kernel.Bind<IMotor>().To<ElectricMotor>();
        kernel.Bind<Car>().ToSelf();
    }
}
```

In your main project you must to register all modules like :
```csharp
var kernel = new Kernel();

kernel.LoadModule<CarModule>();
kernel.LoadModule<MotoModule>();
...

kernel.StartModules();
```
