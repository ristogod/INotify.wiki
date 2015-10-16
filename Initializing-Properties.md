**[<<< Previous (Computed Properties)](Computed-Properties) | [(Collection Properties) Next >>>](Collection-Properties)**

***

## InitializeValue()

Just like `SetValue()`, `InitializeValue()` will set a properties value. However, it will not cause a `PropertyChanged` event to occur. This makes it an ideal replacement for backing field initialization and should occur within the classes constructor.

```c#
public MyViewModel()
{
	InitializeValue(10, () => MyProperty);
}
```

I find this particularly useful for insuring collections are initialized potentially avoiding null checking later, especially if those properties are non-computed read-only.

```c#
public MyViewModel()
{
	InitializeValue(new NotifyingList<ItemViewModel>(), () => Items);
}

public NotifyingList<ItemViewModel> Items=> GetValue(() => Items);
```

***

**[<<< Previous (Computed Properties)](Computed-Properties) | [(Collection Properties) Next >>>](Collection-Properties)**