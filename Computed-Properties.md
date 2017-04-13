**[<<< Previous (Creating Properties)](Creating-Properties) | [(Initializing Properties) Next >>>](Initializing-Properties)**

***

## GetValue()

Sometimes you have a property that is read-only comprised of a getter and no setter, where the getter logic references other properties. You need to use an overload to the `GetValue()` method.
	
traditional C#

```c#
public int MyMultipliedProperty
{
	get 
	{ 
		return GetValue(() => MyMultipliedProperty, 
	                    () => MyProperty1 * MyProperty2); 
	}
}
```
	
C# 6.0/7.0

```c#
public int MyMultipliedProperty => GetValue(() => MyMultipliedProperty, 
                                            () => MyProperty1 * MyProperty2);
```

## Caching

The computed value of this property will become cached so that any subsequent calls to this property will not rerun the computation. In a architecture comprised of many layers of computed properties or number of Notifying objects with computed properties, this is welcomed performance enhancement.

Of course this has a side-effect that as it stands now the example given above implemented as such would only return a value once based on what `MyProperty1` & `MyProperty2` multiplied to. If I changed either backing property's value, `MyMultipliedProperty` would continue to return the original cached value. This is because we haven't yet expressed any property dependency definitions.

***

**[<<< Previous (Creating Properties)](Creating-Properties) | [(Initializing Properties) Next >>>](Initializing-Properties)**