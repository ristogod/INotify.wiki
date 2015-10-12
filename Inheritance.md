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