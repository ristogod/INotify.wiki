## InitializeValue

Just like SetValue, InitializeValue will set a properties value. However, it will not cause a PropertyChanged event to occur. This makes it an ideal replacement for backing field initialization and should occur within the classes constructor.
	
	public MyViewModel()
	{
		InitializeValue(10, () => MyProperty);
	}

I find this particularly useful for insuring collections are initialized potentially avoiding null checking later, especially if those properties are non-computed read-only.

	public MyViewModel()
	{
		InitializeValue(new NotifyingList<ItemViewModel>(), () => MyCollection);
	}
	
	public NotifyingList<ItemViewModel> MyCollection => GetValue(() => MyCollection);