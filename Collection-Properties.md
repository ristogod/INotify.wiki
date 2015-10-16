**[<<< Previous (Initializing Properties)](Initializing-Properties) | [(Property Dependencies) Next >>>](Property-Dependencies)**

***

## Collections

Collections are unique in that we are often more interested in the items referred to by the collection than the collection object itself. Microsoft recognized this and gave us `ObservableCollection<T>`. However, `ObservableCollection<T>` falls short of being ideal in many cases. INotify has taken everything `ObservableCollection<T>` does, combined it with everything `List<T>` does and made it inherit from `Notifier`.

## NotifyingList\<T>

If you simply need a direct replacement for `ObservableCollection<T>` that fits into the INotify model, use `NotifyingList<T>`.

```c#
public NotifyingList<ItemViewModel> Items
{
	get { return GetValue(() => Items); }
	set { SetValue(value, () => Items); }
}
```

If you want to avoid having to replace the entire list (which I found commonly happening when using `ObservableCollection<T>`), just make the property read-only.

```c#
public NotifyingList<ItemViewModel> Items => GetValue(() => Items);
```

Whether read-only or not, I recommend initializing your collections in the constructor. It could possibly allow for less null checks in dependencies.

```c#
public ViewModel()
{
	InitializeValue(new NotifyingList<ItemViewModel>(), () => Items);
}
```

Even read-only properties can have their backing values replaced by using `SetValue`, much like setting a properties backing field value within the private scope of a class.

```c#
SetValue(items, () => Items);
```

## NotifyingCollection\<T>

`NotifyingList<T>` is a sealed type and can't be inherited from. `NotifyingCollection<T>` however is an abstract class that allows you to create your own collection types and retain the INotify functionality. Here is an example of creating your own collection type where the collection is exposing a few useful properties.

```c#
public class SwitchList : NotifyingCollection<SwitchViewModel>
{
	public SwitchList()
	{
		PropertyOf(() => IsOnCount).DependsOnThisCollection()
		                           .DependsOnThisCollectionItemProperty((SwitchViewModel switch) => switch.IsOn);
		
		PropertyOf(() => IsOffCount).DependsOnThisCollection()
		                            .DependsOnThisCollectionItemProperty((SwitchViewModel switch) => switch.IsOff);
	}
	
	public int IsOnCount => GetValue(() => IsOnCount, this.All(switch => switch.IsOn).Count());
	public int IsOffCount => GetValue(() => IsOffCount, this.All(switch => switch.IsOff).Count());
}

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

***

**[<<< Previous (Initializing Properties)](Initializing-Properties) | [(Property Dependencies) Next >>>](Property-Dependencies)**