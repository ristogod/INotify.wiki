**[<<< Previous (Making Classes Notifiable)](Making-Classes-Notifiable) | [(Computed Properties) Next >>>](Computed-Properties)**

***

## GetValue() & SetValue()

To create your basic property with a getter and a setter, you'll need to utilize two methods, `GetValue()` & `SetValue()`. There are various overloads to these methods which will be demonstrated throughout the documentation. Both `GetValue()` & `SetValue()` take expressions to reference properties and maintain typing.

## Expressions

Given a property `MyProperty`, in traditional INotifyPropertyChanged syntax you would refer to this property by string such as "MyProperty". Of course if you change your property name later, the string becomes out of sync with the property and you are forced to hunt for string references to change.

In C# 6.0 the `nameof` statement allows us to get the string name so when we refactor correctly the name will update accordingly. It would look like this `nameof(MyProperty)`.

`GetValue()` & `SetValue()` utilize generics through inference into the expressions passed to them. This allows them to maintain typing as well get the string name. As values are boxed and unboxed, the typing inference is used for explicit casting. This is why INotify has kept expressions as its means to reference properties as opposed to using the `nameof` statement.

Expressions are done with lambda statements and look like so.

```c#
() => MyProperty
```

## Simple Property

Here is what a simple property with a getter and a setter looks like. Notice the use of `GetValue()` & `SetValue()`. Also, we won't want to use backing fields. Instead the expression serves as the replacement to any backing field.

```c#
public int MyProperty
{
	get { return GetValue(() => MyProperty); }
	set { SetValue(value, () => MyProperty); }
}
```

If you simply wanted to make ViewModels with this most basic and rudimentary structure consisting of only simple properties, this would be enough to have a working class that functionally implements `INotifyPropertyChanged`.

***

**[<<< Previous (Making Classes Notifiable)](Making-Classes-Notifiable) | [(Computed Properties) Next >>>](Computed-Properties)**