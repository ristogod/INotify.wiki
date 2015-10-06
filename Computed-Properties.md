## GetValue

Sometimes you have a property that is read-only comprised of a getter and no setter, where the getter logic references other properties. You need to use an overload to the GetValue method.
	
traditional C#

	public int MyMultipliedProperty
	{
		get { GetValue(() => MyMultipliedProperty, () => MyProperty1 * MyProperty2); }
	}
	
C# 6.0

    public int MyMultipliedProperty => GetValue(() => MyMultipliedProperty, () => MyProperty1 * MyProperty2);
