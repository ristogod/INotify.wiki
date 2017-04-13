**[<<< Previous (Inheritance)](Inheritance)**

***

## Triggering Actions

Often times you want to have some specific action run when a certain property changes. There are multiple ways of accomplishing this in INotify.

### Property Setters

The easiest and most straightfoward way of getting a specific action to run is done in the properties setter.

```c#
public int MyValue
{
	get { return GetValue(() => MyValue); }
	set
	{
		if(SetValue(value, () => MyValue))
			MyValueChangedAction();
	}
}

public void MyValueChangedAction()
{
	//do work here
}
```

If the value changes, the action will be run. If the value remains unchanged, the action is never called.

### Property Dependency Definitions

Sometimes you won't have a setter for a property, such as the one defined here.

```c#
public int ValueXY => GetValue(() => ValueXY, () => ValueX * ValueY);
```

Provided `ValueX` & `ValueY` have setters, you could use two property setters to run an action when either changes. However this doesn't express intent very well and is redundant to have to specify the action twice and further up the dependency tree.

So resolve this, it can be expressed when property dependencies are defined using the `PropertyChangeFor()` indicator followed by the `Execute(Action)` method like so.
```c#
public MyClass()
{
	PropertyOf(() => ValueXY).DependsOnProperty(() => ValueX)
                             .DependsOnProperty(() => ValueY);
							 
	PropertyChangeFor(() => ValueXY).Execute(ValueXYChangedAction);
}

public int ValueXY => GetValue(() => ValueXY, () => ValueX * ValueY);

public void ValueXYChangedAction()
{
	//do work here
}
```

You could pass anonymous delegates using lambda expressions as well. That would be the preferred syntax when the method you need to run requires arguments. You would wrap your method call so it is passed as an `Action`.

## Triggering Commands

Often in a ViewModel you'll have commands defined. It's common to trigger commands for different behaviors based on the value of properties changing. 

INotify.Core.Commands helps by offering one concrete `ICommand` class by implementing it's own simple version of the popular 'RelayCommand' first devised by [Josh Smith](http://msdn.microsoft.com/en-us/magazine/dd419663.aspx#id0090030).

Here are the different ways to interact with commands.

```c#
public class MyClass : Notifier
{
	public MyClass()
	{
		//init cmds b4 prop deps
		ExampleCommand = new RelayCommand(MakeExample, CanMakeExample);

		// executes cmd when property changes
		PropertyChangeFor(() => ValueX).Execute(ExampleCommand);
		
		// executes cmd when property changes and cmd CanExecute condition is satisfied.
		PropertyChangeFor(() => ValueY).IfCanExecute(ExampleCommand);
		
		// informs the CommandManager to requery so anthing bound to the commend reacts accordingly
		// useful when the cmd CanExecute delegate is dependent on a property that notifies its change
		// only works with RelayCommand, not all ICommand
		PropertyChangeFor(() => ExampleCanExecute).Raise(ExampleCommand);
	}

	public ICommand ExampleCommand { get; }

	public int ValueX
	{
		get { return GetValue(() => ValueX); }
		set { SetValue(value, () => ValueX); }
	}

	public int ValueY
	{
		get { return GetValue(() => ValueY); }
		set { SetValue(value, () => ValueY); }
	}

	public bool ExampleCanExecute
	{
		get { return GetValue(() => ExampleCanExecute); }
		set { SetValue(value, () => ExampleCanExecute); }
	}

	public bool CanMakeExample() => ExampleCanExecute;
	public void MakeExample()
	{
		//do work here
	}
}
```

***

**[<<< Previous (Inheritance)](Inheritance)**