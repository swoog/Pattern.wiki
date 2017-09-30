## Scope binding
With Pattern you can use scoped injection. This can permit to create a class in singleton.

```csharp
kernel.Bind<Car>().ToSelf().InSingletonScope();
```

Now your car are always the same.

You can create your own scope. InSingletonScope is equal to write :
```csharp
kernel.Bind<Car>().ToSelf().InScope(f => new SingletonFactor(f));
```
