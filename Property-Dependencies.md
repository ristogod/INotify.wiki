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

Before we get into Advanced Property Dependencies we should probably address some other notable features.