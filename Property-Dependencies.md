## Simple Dependencies

Using computed properties causes us to have to define dependencies. Unlike some of the fancier libraries that automatically discover and map dependencies, INotify requires you to define them manually. While this may seem inconvenient, it does provide you with total control over the process and gives you the tools to break circular dependency notification patterns that can occur in very complex code.

Defining dependencies is done in the class constructor. Later I will explain other processes that can happen in the constructor in addition to defining dependencies. I will explain the best order of implementation also.

```c#
public int MyMultipliedProperty => GetValue(() => MyMultipliedProperty, 
											() => MyProperty1 * MyProperty2);
```

Given this property, here is how you would express this in the constructor.

```c#
public MyViewModel()
{
	PropertyOf(() => MyMultipliedProperty)
			  .DependsOnProperty(() => MyProperty1)
			  .DependsOnProperty(() => MyProperty2);
}
```

## Dependency Scopes

There are two dependency scopes that we must concern ourselves with when identifying dependencies. One is class scope and the other is reference scope.

### Class Scope

Class Scope simply means that a property depends on another property that exists within the same class as itself.

Here is an example class scope dependency within a Notifier:

```c#
public class SwitchViewModel : Notifier
{
    public SwitchViewModel()
    {
        PropertyOf(() => IsOff).DependsOnProperty(() => IsOn);
    }

    public bool IsOn
    {
        get { return GetValue(() => IsOn); }
        set { SetValue(value, () => IsOn); }
    }

    public bool IsOff
    {
        get { return GetValue(() => IsOff, () => !IsOn); }
        set { IsOn = !value; }
    }
}
```

Calling `PropertyOf` method returns a `PropertyDependencyMapper` which has the class scope method `DependsOnProperty` used to set dependencies. 

When using `NotifyingCollection<T>`, `PropertyDependencyMapper` adds another class scope method `DependsOnThisCollection`.

```c#
public class NumberList : NotifyingCollection<int>
{
    public SwitchList()
    {
        PropertyOf(() => Total).DependsOnThisCollection();
    }

    public int Total => GetValue(() => Total, this.Sum());
}
```

The collection above is doing an aggregate function `Sum` on it's referenced items, in this case the items are integers. If you add or remove integers from the collection, it affects the class scope `Total` property, effectively making that property dependent on the class/collection itself.