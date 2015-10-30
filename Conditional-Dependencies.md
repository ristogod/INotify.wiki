**[<<< Previous (Inheritance)](Inheritance) | [(Triggering) Next >>>](Triggering)**

***

## Conditional Dependencies

Sometimes you run into a real world scenario that forces you to write code in such a manner that otherwise by design you most likely would not attempt to implement it in such a way.

Here is an example of conditional dependencies occurring that create circular notifications when all the dependencies are defined.

```c#
public class MyBaseClass
{
	public int ValueA { get; set; }
	public int ValueB { get; set; }
	public int ValueC { get; set; }
	
	public virtual int ValueX => ValueA + ValueB;
	public virtual int ValueY => ValueX + ValueC; 
}

public class MyClass : MyBaseClass
{	
	public bool Invert { get; set; }
	
	public override int ValueX => Invert ? ValueY + ValueC : base.ValueX;
	public override int ValueY => Invert ? base.ValueX : base.ValueY;
}
```

Notice that in `MyClass` when the property `Invert` is set to true that `ValueX` & `ValueY` values will swap. This all seems simple enough. For now try to disregard how you could reformat the code such that it wouldn't create any issues. This is a simple forced example for demonstration purposes designed to illustrate a potential issue that could occur.

Now lets make these classes Notifying with dependencies defined.

```c#
public class MyBaseClass : Notifier
{
	public MyBaseClass()
	{
		PropertyOf(() => ValueX).DependsOnProperty(() => ValueA)
		                        .DependsOnProperty(() => ValueB);
								
		PropertyOf(() => ValueY).DependsOnProperty(() => ValueX)
		                        .DependsOnProperty(() => ValueC);
	}
	
	public int ValueA 
	{
		get { return GetValue(() => ValueA); }
		set { SetValue(value, () => ValueA); }
	}
	
	public int ValueB
	{
		get { return GetValue(() => ValueB); }
		set { SetValue(value, () => ValueB); }
	}
	
	public int ValueC
	{
		get { return GetValue(() => ValueC); }
		set { SetValue(value, () => ValueC); }
	}
	
	public virtual int ValueX => GetValue(() => ValueX, ValueA + ValueB);
	public virtual int ValueY => GetValue(() => ValueY, ValueX + ValueC); 
}

public class MyClass : MyBaseClass
{	
	public MyBaseClass()
	{
		PropertyOf(() => ValueX).DependsOnProperty(() => Invert)
		                        .DependsOnProperty(() => ValueY)
		                        .DependsOnProperty(() => ValueC);
								
		PropertyOf(() => ValueY).DependsOnProperty(() => Invert);
	}
	
	public bool Invert { get; set; }
	
	public override int ValueX => Invert ? ValueY + ValueC : base.ValueX;
	public override int ValueY => Invert ? base.ValueX : base.ValueY;
}
```

The two properties that are overridden both refer to their base property. This means you shouldn't use the method `OverridesWithoutBaseReference()` and therefore all of the base class dependencies remain. The key thing to pay attention to here is the sum of the dependency definitions. If I isolate the two violators you can see the issue.

#### Rule ValueY depends on ValueX

```c#
		PropertyOf(() => ValueY).DependsOnProperty(() => ValueX)
		                        .DependsOnProperty(() => ValueC);
```

#### Rule ValueX depends on ValueY

```c#
		PropertyOf(() => ValueX).DependsOnProperty(() => Invert)
		                        .DependsOnProperty(() => ValueY)
		                        .DependsOnProperty(() => ValueC);
```

With those two rules in place, when `ValueX` changes, it will alert `ValueY` to announce it's change, which will subsequently alert `ValueX` to announce it's change again, and so on and so on, creating an infinite loop of event invoking. Debugging infinite loops of that type are quite difficult. Often in real world scenarios the two offending properties won't be so closely chained together. It might be a string of many dependencies that result in the loop occurring.

So how do we fix this? `OverridesWithoutBaseReference()` can't be used because the properties do refer their base implementations. We need another mechanism.

## The `condition` Parameter

Up until now every example with method calls from `PropertyDependencyMapper` has blissfully ignored the optional `Func<bool> condition` parameter. Not to be used for anything except these types of complex scenarios, the condition parameter will allow us to short circuit notifications by checking the condition at event time. This is why you don't want to use these unless you absolutely have to as they will degrade performance by performing these additional checks.

Here is what `MyClass` would look like with the condition applied.

```c#
public class MyClass : MyBaseClass
{	
	public MyBaseClass()
	{
		PropertyOf(() => ValueX).DependsOnProperty(() => Invert)
		                        .DependsOnProperty(() => ValueY, () => Invert)
		                        .DependsOnProperty(() => ValueC, () => Invert);
								
		PropertyOf(() => ValueY).DependsOnProperty(() => Invert);
	}
	
	public bool Invert { get; set; }
	
	public override int ValueX => Invert ? ValueY + ValueC : base.ValueX;
	public override int ValueY => Invert ? base.ValueX : base.ValueY;
}
```

You can even re-factor so that instead of using a multiple identical anonymous delegates expressed as lambda expressions, you could use a common function both within the dependency definitions as well as the property itself.

```c#
public class MyClass : MyBaseClass
{	
	public MyBaseClass()
	{
		PropertyOf(() => ValueX).DependsOnProperty(() => Invert)
		                        .DependsOnProperty(() => ValueY, IsInverted)
		                        .DependsOnProperty(() => ValueC, IsInverted);
								
		PropertyOf(() => ValueY).DependsOnProperty(() => Invert);
	}
	
	public bool Invert { get; set; }
	
	public override int ValueX => IsInverted() ? ValueY + ValueC : base.ValueX;
	public override int ValueY => IsInverted() ? base.ValueX : base.ValueY;
	
	private bool IsInverted() => Invert;
}
```

***

**[<<< Previous (Inheritance)](Inheritance) | [(Triggering) Next >>>](Triggering)**