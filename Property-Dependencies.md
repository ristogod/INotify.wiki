**[<<< Previous (Collection Properties)](Collection-Properties) | [(Inheritance) Next >>>](Inheritance)**

***

## Dependencies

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
    PropertyOf(() => MyMultipliedProperty).DependsOnProperty(() => MyProperty1)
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
    public NumberList()
    {
        PropertyOf(() => Total).DependsOnThisCollection();
    }

    public int Total => GetValue(() => Total, this.Sum());
}
```

The collection above is doing an aggregate function `Sum` on it's referenced items, in this case the items are integers. If you add or remove integers from the collection, it affects the class scope `Total` property, effectively making that property dependent on the class/collection itself.

### Reference Scope

Reference Scope is when either a property refers to a class, or a collection refers to many classes, where that/those class(es) has properties which there are dependencies on.

When there are reference scopes, there usually are class scopes that go with them, but not necessarily the other way around.

Here is an example of reference scope properties as dependencies.

```c#
public class Item : Notifier
{
	public int Value
	{
		get { return GeValue(() => Value); }
		set { SetValue(value, () => Value); }
	}
}

public class MyClass : Notifier
{
	public MyClass()
	{
		PropertyOf(() => ItemValuePlusOne).DependsOnProperty(() => MyItem)
		                                  .DependsOnReferenceProperty(() => MyItem, (Item item) => item.Value);
	
		InitializeValue(new Item(), () => MyItem);
	}
	
	public Item MyItem
	{
		get { return GeValue(() => MyItem); }
		set { SetValue(value, () => MyItem); }
	}
	
	public int ItemValuePlusOne => GetValue(() => ItemValuePlusOne, () => MyItem.Value + 1);
}
```

Calling `PropertyOf` method returns a `PropertyDependencyMapper` which has the reference scope method `DependsOnReferenceProperty` used to set dependencies. 

## Collections as References

When a property depends on another that references a collection where the logic is aggregate, you'll need to use the `DependsOnCollection` method found on `PropertyDependencyMapper`.

The following example displays how this is done.

```c#
public class MyClass : Notifier
{
	public MyClass()
	{
		PropertyOf(() => Total).DependsOnProperty(() => Numbers)
		                       .DependsOnCollection(() => Numbers);
	
		InitializeValue(new NotifyingList<int>(), () => Numbers);
	}
	
	public NotifyingList<int> Numbers
	{
		get { return GeValue(() => Numbers); }
		set { SetValue(value, () => Numbers); }
	}
	
	public int Total => GetValue(() => Total, () => Numbers.Sum());
}
```

## Collection Items as References

Perhaps a property depends on a property of a reference type, where that reference type is used in collection, effectively making your property depend on multiple properties. `PropertyDependencyMapper` exposes the `DependsOnCollectionItemProperty` method for that.

This example shows how to deal with that situation.

```c#
public class Item : Notifier
{
    public int Value
    {
        get { return GeValue(() => Value); }
        set { SetValue(value, () => Value); }
    }
}

public class MyClass : Notifier
{
	public MyClass()
	{
		PropertyOf(() => Total).DependsOnProperty(() => Items)
		                       .DependsOnCollection(() => Items)
							   .DependsOnCollectionItemProperty(() => Items, (Item item) => item.Value);
	
		InitializeValue(new NotifyingList<Item>(), () => Items);
	}
	
	public NotifyingList<Item> Items
	{
		get { return GeValue(() => Items); }
		set { SetValue(value, () => Items); }
	}
	
	public int Total => GetValue(() => Total, () => Items.Sum(item => item.Value));
}
```

For a `NotifyingCollection<T>`, `PropertyDependencyMapper` exposes the `DependsOnThisCollectionItemProperty`.

It is used as such.

```c#
public class Item : Notifier
{
    public int Value
    {
        get { return GeValue(() => Value); }
        set { SetValue(value, () => Value); }
    }
}

public class ItemList : NotifyingCollection<Item>
{
    public ItemList()
    {
        PropertyOf(() => Total).DependsOnThisCollection()
		                       .DependsOnThisCollectionItemProperty((Item item) => item.Value);
    }

    public int Total => GetValue(() => Total, this.Sum(item => item.Value));
}
```

## Combined Example

Here's an example of all the possible ways to define dependencies.

```c#
public class MyViewModel : Notifier
{
	public MyViewModel()
	{
		PropertyOf(() => Total).DependsOnProperty(() => NumberPairLists)
		                       .DependsOnCollection(() => NumberPairLists)
							   .DependsOnCollectionItemProperty((NumberPairList numberPairList) => numberPairList.Total);
	
		InitializeValue(new NotifyingList<NumberPairList>(), () => NumberPairLists);
	}
	
	public NotifyingList<NumberPairList> NumberPairLists => GetValue(() => NumberPairLists);
	
	public int Total => GetValue(() => Total, () => NumberPairLists.Sum(numberPairList => numberPairList.Total));
}

public class NumberPairList : NotifyingCollection<NumberPair>
{
    public NumberPairList()
    {
		PropertyOf(() => Value1Total).DependsOnThisCollection()
		                             .DependsOnThisCollectionItemProperty((NumberPair numberPair) => numberPair.Value1);
									 
		PropertyOf(() => Value2Total).DependsOnThisCollection()
		                             .DependsOnThisCollectionItemProperty((NumberPair numberPair) => numberPair.Value2);
									 
		PropertyOf(() => SumTotal).DependsOnThisCollection()
		                          .DependsOnThisCollectionItemProperty((NumberPair numberPair) => numberPair.Sum);
									 
		PropertyOf(() => DifferenceTotal).DependsOnThisCollection()
		                                 .DependsOnThisCollectionItemProperty((NumberPair numberPair) => numberPair.Difference);
									 
		PropertyOf(() => ProductTotal).DependsOnThisCollection()
		                              .DependsOnThisCollectionItemProperty((NumberPair numberPair) => numberPair.Product);
									  
		PropertyOf(() => Total).DependsOnProperty(() => Value1Total)
		                       .DependsOnProperty(() => Value2Total)
							   .DependsOnProperty(() => SumTotal)
							   .DependsOnProperty(() => DifferenceTotal)
							   .DependsOnProperty(() => ProductTotal);
    }

    public int Value1Total => GetValue(() => Value1Total, this.Sum(numberPair => numberPair.Value1));
    public int Value2Total => GetValue(() => Value2Total, this.Sum(numberPair => numberPair.Value2));
    public int SumTotal => GetValue(() => SumTotal, this.Sum(numberPair => numberPair.Sum));
    public int DifferenceTotal => GetValue(() => DifferenceTotal, this.Sum(numberPair => numberPair.Difference));
    public int ProductTotal => GetValue(() => ProductTotal, this.Sum(numberPair => numberPair.Product));
	public int Total => GetValue(() = Total, () => Value1Total + Value2Total + SumTotal + DifferenceTotal + ProductTotal); 
}

public class NumberPair : Notifier
{
	public NumberPair()
	{
		PropertyOf(() => Sum).DependsOnProperty(() => Value1)
		                     .DependsOnProperty(() => Value2);
							 
		PropertyOf(() => Difference).DependsOnProperty(() => Value1)
		                            .DependsOnProperty(() => Value2);
							 
		PropertyOf(() => Product).DependsOnProperty(() => Value1)
		                         .DependsOnProperty(() => Value2);
	}

    public int Value1
    {
        get { return GeValue(() => Value1); }
        set { SetValue(value, () => Value1); }
    }
	
    public int Value2
    {
        get { return GeValue(() => Value2); }
        set { SetValue(value, () => Value2); }
    }
	
	public int Sum => GetValue(() => Sum, () => Value1 + Value2);
	public int Difference => GetValue(() => Difference, () => Value1 - Value2);
	public int Product => GetValue(() => Product, () => Value1 * Value2);
}
```

***

**[<<< Previous (Collection Properties)](Collection-Properties) | [(Inheritance) Next >>>](Inheritance)**