**[<<< Previous (Property Dependencies)](Property-Dependencies) | [(Conditional Dependencies) Next >>>](Conditional-Dependencies)**

***

## Inheritance

Inheritance allows for a new problem that has to be solved, namely the use of the `override` statement. Whatever dependencies that might have been true in a base class may suddenly be false in a class that inherits from it.

Take these classes for example

```c#
public class MyBaseClass
{
	public int Value1
	{
		get;
		set;
	}
	
	public int Value2
	{
		get;
		set;
	}
	
	public virtual int Solution
	{
		get { return Value1 + Value2; }
	}
}

public class MyClass : MyBaseClass
{
	public int Value3
	{
		get;
		set;
	}
	
	public overrride int Solution
	{
		get { return Value1 + Value3; }
	}
}
```

The property `Solution` is dependent on `Value1` and `Value2` in `MyBaseClass` class. In `MyClass` which inherits from `MyBaseClass` the dependency on `Value2` no longer exists. Now let's convert those classes to Notifier classes and see what happens.

```c#
public class MyBaseClass : Notifier
{
	public MyBaseClass()
	{
		PropertyOf(() => Solution).DependsOnProperty(() => Value1)
		                          .DependsOnProperty(() => Value2);
	}
	
	public int Value1
	{
		get { return GetValue(() => Value1); }
		set { SetValue(value, () => Value1); }
	}
	
	public int Value2
	{
		get { return GetValue(() => Value2); }
		set { SetValue(value, () => Value2); }
	}
	
	public virtual int Solution
	{
		get { return GetValue(() => Solution, () => Value1 + Value2); }
	}
}

public class MyClass : MyBaseClass
{
	public MyBaseClass()
	{
		PropertyOf(() => Solution).DependsOnProperty(() => Value1)
		                          .DependsOnProperty(() => Value3);
	}
	
	public int Value3
	{
		get { return GetValue(() => Value3); }
		set { SetValue(value, () => Value3); }
	}
	
	public overrride int Solution
	{
		get { return GetValue(() => Solution, () => Value1 + Value3); }
	}
}
```

Both constructors will run, first for `MyBaseClass`, then for `MyClass`. The dependencies for both will be recorded. So `Solution` will have recognized it having 3 dependencies, `Value1`, `Value2` and `Value3`. This means when using `MyClass`, anytime we change `Value2`, `Solution` will announce that it's value has changed. However when binding occurs and retrieves the value, nothing will have changed as the logic in it's overriden property is `Value1 + Value3`, having nothing to do with `Value2`.

So how do we fix this?

## Overrides

When overriding two basic scenarios can occurr. 

* Redefined
    * We completely reinvent the property and everything from the inherited property is lost.
* Extended
    * The property is extended beyond it's original implementation by referring to the `base` property. Below is an example of extending as opposed to the prior examples which only showed the property being completly redefined.

### Redefined

In this situation we need a way to insure that any dependencies created in the base class for our redefined property are discarded. We do this using the `OverridesWithoutBaseReference()` method. Using the above example here is how that would look for the `MyClass` class.

```c#
public class MyClass : MyBaseClass
{
	public MyBaseClass()
	{
		PropertyOf(() => Solution).OverridesWithoutBaseReference()
		                          .DependsOnProperty(() => Value1)
		                          .DependsOnProperty(() => Value3);
	}
	
	public int Value3
	{
		get { return GetValue(() => Value3); }
		set { SetValue(value, () => Value3); }
	}
	
	public overrride int Solution
	{
		get { return GetValue(() => Solution, () => Value1 + Value3); }
	}
}
```

Just remember that the order in which you call your methods from the `PropertyDependencyMapper` matters. So make sure to call `OverridesWithoutBaseReference()` before an additional dependency declarations. Below is an example of it being done wrong. 

```c#
// this is done in the wrong order
PropertyOf(() => Solution).DependsOnProperty(() => Value1)
						  .DependsOnProperty(() => Value3)
						  .OverridesWithoutBaseReference();

```

This would first create dependencies on `Value1` & `Value3` and then when `OverridesWithoutBaseReference()` occurs, it would simply wipe out those dependencies, which is not what we want in the scope of this class.

### Extended

Here we have an example of a solution extending it's base property as opposed to redefining it.

```c#
public class MyBaseClass
{
	public int Value1
	{
		get;
		set;
	}
	
	public int Value2
	{
		get;
		set;
	}
	
	public virtual int Solution
	{
		get { return Value1 + Value2; }
	}
}

public class MyClass : MyBaseClass
{	
	public int Value3
	{
		get;
		set;
	}
	
	public overrride int Solution
	{
		get { return base.Solution + Value3; }
	}
}
```

In this scenario because the override does refer to the base property, all of the base property dependencies are still valid. Therefore we not need to call `OverridesWithoutBaseReference()`. 

Here is how it would look the Notifier pattern is applied.

```c#
public class MyBaseClass : Notifier
{
	public MyBaseClass()
	{
		PropertyOf(() => Solution).DependsOnProperty(() => Value1)
		                          .DependsOnProperty(() => Value2);
	}
	
	public int Value1
	{
		get { return GetValue(() => Value1); }
		set { SetValue(value, () => Value1); }
	}
	
	public int Value2
	{
		get { return GetValue(() => Value2); }
		set { SetValue(value, () => Value2); }
	}
	
	public virtual int Solution
	{
		get { return GetValue(() => Solution, () => Value1 + Value2); }
	}
}

public class MyClass : MyBaseClass
{
	public MyBaseClass()
	{
		PropertyOf(() => Solution).DependsOnProperty(() => Value3);
	}
	
	public int Value3
	{
		get { return GetValue(() => Value3); }
		set { SetValue(value, () => Value3); }
	}
	
	public overrride int Solution
	{
		get { return GetValue(() => Solution, () => base.Solution + Value3); }
	}
}
```

***

**[<<< Previous (Property Dependencies)](Property-Dependencies) | [(Conditional Dependencies) Next >>>](Conditional-Dependencies)**