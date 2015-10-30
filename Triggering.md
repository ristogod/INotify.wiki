**[<<< Previous (Conditional Dependencies)](Conditional-Dependencies)**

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
			PerformAction();
	}
}

public void PerformAction() => //do work here;
```