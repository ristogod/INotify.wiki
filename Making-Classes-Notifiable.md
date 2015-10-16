**[<<< Previous (History)](History) | [(Creating Properties) Next >>>](Creating-Properties)**

***

# Notifier

If you want to make a ViewModel (or any class really) Notifiable, simply inherit from `Notifier`.

```c#
using INotify;

public class MyViewModel : Notifier
{
}
```

# NotifyingCollection\<T>

If you want a custom collection you can inherit from `NotifyingCollection<T>`. `NotifyingCollection<T>` directly inherits from `Notifier`.

```c#
using INotify;

public class MyNotifyingList : NotifyingCollection<T>
{
}
```

***

**[<<< Previous (History)](History) | [(Creating Properties) Next >>>](Creating-Properties)**