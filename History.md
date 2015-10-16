**[<<< Previous (Home)](Home) | [(Making Classes Notifiable) Next >>>](Making-Classes-Notifiable)**

***

## Explanation

Let me try to explain the history of this library. Keep in mind this will be a long read and I only recommend it if you really question why INotify is written the way it is and want to understand some of the design choices.

I was in a job that required me to rewrite a very complicated distributed application that focused heavily on emulating real world electrical and mechanical engineering processes. The original application was written in Windows Forms, albeit written some what poorly in that it wasn't going to support a new set of requirements being asked. This is when we chose to rewrite and do so in Wpf.

My background prior was solely in ASP.NET and didn't have any appreciable experience in desktop application development. As such when I started developing in Wpf I made many of the classic mistakes such as using patterns not well suited for Wpf. Eventually I discovered the MVVM pattern and went in that direction, forcing me to use Binding and the `INotifyPropertyChanged` interface and `ObservableCollection<T>` in my ViewModel classes.

Commonly in Wpf applications the ViewModels being used are usually one layer deep in terms of object inheritance. Perhaps you'll have a base class that encapsulates the `INotifyPropertyChanged` interface and exposes it to the inheriting class through some custom implementation, but I find it rare for ViewModels to go 2 or more levels deep into inheritance and polymorphic behavior. The application I was writing had extensive object inheritance in its ViewModel structure as well a 3 tier hierarchical structure. An example would be an Engineering Project which contained many Sections. A Section contained many Electrical Loads. The Electrical Loads were vast in the specific types but all shared some common components making them ideal for inheritance to express where they differed.

## First Attempt

My first ViewModels I began implementing `INotifyPropertyChanged` within them directly. This worked fine for any basic property. However there was a lot of engineering algorithms and math processes that needed to be expressed. As the project changed in anyway, all of the values within the Project were required to change in real-time. Enter computed properties; properties with only a getter computing their values by referencing other properties. This exposed the first issue when computed property values weren't automatically updating in the View despite them using Binding. So within the ViewModels I began making my first mistakes where `PropertyChanged` would occur in the setters of properties where they referenced not only themselves, but also any other property that they referenced. Within the confines of a single class this could be an effective, yet tedious approach to solving the issue. I however had computed properties that referenced properties on other ViewModels, `ObeservableCollection<T>`s, and ViewModels within `ObservableCollections<T>`. It quickly became apparent that this could never work as properties from other objects were going to need to know what they affected in other objects that they had no reference to. There was going to be no way to maintain that approach.

Turn the issue on its head and a new idea arose where every object referenced which implemented either `INotifyPropertyChanged` or `INotifyCollectionChanged` would be listened to, in other words provide a delegate for handling the `PropertyChanged` and `CollectionChanged` events. Then you could listen for certain properties to announce they've changed and respond accordingly by announcing those properties which were dependencies they have also changed. The first INotify base classes were written (although they were probably called something else).

## 3rd Parties

Because of the complex hierarchical nature of the application I was writing, my library however in its amateurish form wasn't up to the task and sought existing solutions to solve the problem. At the time there were very few established libraries that accomplished what I was looking for. I do remember two however. One of them was [Michael Perry's UpdateControls](http://updatecontrols.net). The other one was written by Emiel Jongerius and can only be found today on an [internet archive](http://web.archive.org/web/20100713025654/http://www.pochet.net/blog/category/inotifypropertychanged/).

The libraries were great in that they didn't require a lot of effort in trying to express dependencies yourself. Instead at runtime they would discover and record a map of all the dependencies. Because of some minor technical reasons I decided to implement my application using Emiel's approach where my ViewModels would inherit from his `BindableObjectBase3`. This worked great for a good deal of time.

## Issues

After awhile as my application progressed and I began implementing more and more complicated ViewModels, I ran into two scenarios that broke automatic property dependency discovery causing an infinite loop of events firing.

One of them looked something like the following code. 

```c#
class BaseClass
{
	public int A { get; set; }
	public virtual int B { get; set; }
	
	public virtual int C
	{ 
		get
		{
			return A + B;
		} 
		set {}
	}
}

class NextClass : BaseClass
{
	public override int B
	{ 
		get
		{
			return A + C;
		} 
		set {}
	}
	
	public override int C { get; set; }
}
```

You can see that in the base class only C property has dependencies on A and B. In the inherited class however, the properties are redefined to state that C has no dependencies and instead B is dependent on A and C. I wouldn't normally recommend writing code in this manner, but the engineering logic being defined drove the code to be implemented in this manner. This created havoc. When Debugging, looping events is not exactly immediately apparent.

Another scenario that could occur existed without the need for inheritance and looked like the following code. 

```c#
class BaseClass
{
	public int A { get; set; }
	public int B { get; set; }
	public int C { get; set; }
	public bool Switch { get; set; }
	
	public int D
	{ 
		get
		{
			return Switch ? 
				   A + B : 
				   C + E;
		} 
	}
	
	public int E
	{ 
		get
		{
			return Switch ? 
				   C + D :
				   A + B;
		} 
	}
}
```

Here we see D depends on A and B when Switch is True. E depends on C and D when Switch is True. So long as Switch remains True all the dependencies will work. So my application would run fine for a long time. However when Switch became False, new dependencies were mapped reversing some of the dependencies, notably E becoming dependent on D whereas before the reverse had been true. Suddenly the application would hang in a circular event calling pattern and I was once again scratching my head while debugging.

This also exposed another concern. Most of the libraries that map property dependencies do so in a static way with the idea being a Type defines dependencies and therefore we can store dependencies relationships only once in some static location. However, I was running into run-time scenarios where instance-based dependencies were being expressed.

As much as I tried to work around the issues, I couldn't sacrifice the natural algorithms defined by the requirements in sake of making hacks around the property dependencies. I was going to have to give up the convenience of automatic property dependency discovery and go with manual expressions.

* I needed to be able to wipe out dependencies already expressed from inherited classes
* I needed to be able to bind conditional expressions to dependencies in classes instances

### Notifier

This is when the abstract class `Notifier` was born. Inheriting from this class gave you all the tools to map property dependencies in a manual manner, including the ability to control the dependencies in such a way that circular references could be avoided or managed. There was still boiler plate code going on, but all of the properties were finally triggering their dependencies.

## Performance

In the application I was writing, great number of ViewModel objects could exist throughout the Project hierarchy; so many in fact that when binding to multiple levels of DataGrids on my View the application became unusable. Two key factors were the cause of this.

* Computed Properties referenced repeatedly were re-computing over and over to their values
* `ObservableCollection<T>` notified collection changes too often and inefficiently.

### Computed Properties

The issue of computed properties is one that I didn't notice at first. When the engineers using the application began to configure very large projects, the issue reared its ugly head. Lets look at a simple example of the issue where it exits within just one class.

```c#
class BaseClass
{
	// properties
	public int A { get; set; }
	public int B { get; set; }
	public int C { get; set; }
	public int D { get; set; }
	public int E { get; set; }
	public int F { get; set; }
	public int G { get; set; }
	public int H { get; set; }
	
	//computed properties
	public int AB => A + B;
	public int CD => C + D;
	public int EF => E + F;
	public int GH => G + H;
	
	// AB computed properties 
	public int ABCD => AB + CD;
	public int ABEF => AB + EF;
	public int ABGH => AB + GH;
	
	// CD computed properties
	public int CDEF => CD + EF;
	public int CDGH => CD + GH;
	
	// EF computed properties
	public int EFGH => EF + GH;
}
```

Here we see that if you were to bind all these properties to a ViewModel that some of the computed properties are going to be called multiple times. In fact, to read the bottom six properties, each of the 4 middle computed properties (AB, CD, EF, GH) would have to be called up to 3 times each. If properties A through H don't change value, then we know these first set of computed properties won't change their value and should not spend the time recalculating their values. If you can imagine this issue expanded across a much more complicated ViewModel structure laid out in a multi-level hierarchical architecture, the issue starts to degrade performance quite visibly.

### Caching

The fix for this is actually quite simple. Given the above class, assume A = 10 and B = 20. When we call for property AB, math is solved and we get AB = 10 + 20, so AB is 30. We then store the value of 30 into a cache related to AB. The next time AB is called, we don't bother to recompute and instead return from the cache the value of 30. If we do this a thousand more times we'll avoid doing the math repeatedly saving a great deal of time.

What if A or B changes? Then the value in the cache is not accurate. Fortunately for us we are already listening to every property and understand every dependency. Because we know AB to be dependent on both A and B, if either A or B changes we simply clear the cache for any of their dependencies. Then when we call for AB again, no cached value will be found and the property will be recalculated again storing its value into the cache again.

### ObservableCollection\<T>

The next performance issue was in using `ObservableCollection<T>`. `ObservableCollection<T>` is simply setup to be too talkative. If I add an object to `ObservableCollection<T>`, it announces a `CollectionChanged` for that adding of the object. If I add 1000 objects, it announces 1000 times the adding of each object. This is quite inefficient. An object would be added, and then the View would respond, then another object followed again by the View responding and so on and so on. A better way would be to add all 1000 objects and announce only once that the collection has changed. But unlike other collections such as `List\<T>`, `ObservableCollection\<T>` doesn't have a method such as `AddRange`.

Also, to make INotify work the most efficiently taking advantage of the architecture and caching features, I knew I needed a replacement for `ObservableCollection<T>`, something that did everything `ObservableCollection<T>` already did, but also did everything `List<T>` could do and for a bonus have it all inherit from Notifier.

### NotifyingCollection\<T>

Enter `NotifyingCollection<T>`; borrowed heavily from a decompilation of `ObservableCollection<T>` it wraps a `List<T>` and re-implements every single method and property of `List<T>`. It also inherits from `Notifier` and therefore carries every feature found on that object. Now it is possible to add a large number of object to the collection and trigger only one `NotifityCollectionChanged` event. Granted it may still take some time for the View to Bind a large collection of objects, but all of the back and forth between the ViewModel and View should be eliminated. If you are lucky enough to be Binding to a control that supports virtualization of collection data, adding large number of objects should be quick and only effect the View to a limited extent.

### NotifyingList\<T>

`NotifyingCollection<T>` like `Notifier` is an abstract class. To use it you would have to inherit from it. This is fine for building collections that can be customized. However most people will most likely just want to use it like `ObservableCollection<T>`. INotify exposes a concrete sealed class called `NotifyingList<T>` that can be used without needing to inherit from it (which would be impossible anyway as it's sealed).

## Delayed Grouped Notifying

The last major issue I had was a very mysterious and confusing one and happened long enough ago that I can't exactly remember the particular scenario that forced the issue. So I'm going to generalize vaguely what happened. Sometimes a property double depended on another property through a chain or property dependencies. It didn't cause any circular issues, but it did kind create a sort of race type issue where the UI wouldn't always respond correctly. Anyway, despite specifics it did expose again to us another issue and possible optimization.

If there ever was a chance that in changing one property value, it would affect another property value two or more times, it would be best not to do any notifying until that property value had a chance to finalize its value. However as it was, the Views and their Binding as well as the INotify classes were both listening to the same events, `PropertyChanged` and `CollectionChanged`. So the View would respond to changes at the same time Notifier would react and fire off the next set of notifications based on dependencies. 

To overcome this the IReactTo interfaces were devised. IReactTo worked the same as `INotifyPropertyChanged` and `ICollectionChanged`. When something would change, those events would fire off, and all the dependency events would propagate through ViewModels. However, since no View using Binding cared or even knew about IReactTo, they did not respond while all the property values changed. IReactTo however did keep track of which properties were changing and saved that information in a grouping or a batch. For any property that happens to announce changes more than once, logic determines that it doesn't need to be tracked twice (or more) allowing only one distinct acknowledgement of any one property (or collection). Then at the end of the grouping process, all of the normal `PropertyChanged` and `CollectionChanged` events fire all at once, effectively delaying the notification process.

## Silverlight

At one point I had a coworker start working on a Silverlight project and wanted the same functionality for encapsulating the `INotifyPropertyChanged` and `ICollectionChanged` pattern into his Silverlight ViewModels. Without having to change much code at all, INotify.Silverlight was implemented and worked exactly the same as INotify.Wpf.

## Thread Safe

The first time INotify was spun off onto another thread, it died miserably. It wasn't thread-=safe, not in the least. Working in multiple threads and asynchronous type programming was a new concept for me at the time and didn't have a lot of direct experience with. The major factor in what caused issue was the use of `Dictionary<T1, T2>` and a few other like object types.

I was dreading having to figure out on my own how to tackle making my objects completely thread-safe. Certainly I could start using lock in overzealous ways to insure it would be OK. Enough reading on the subject indicated to me that I would probably be compromising performance and should look to optimize my approach in making `Notifier` thread-safe.

Fortunately for me Microsoft released .NET 4.0 with the Task Parallel Library, which included thread-safe objects such as `ConcurrentDictionary<T1, T2>` and `ConcurrentQueue<T>`. If felt like cheating. I replaced any non-thread-safe Type with it's corresponding Concurrent-esque thread-safe Type. It worked. INotify didn't die when running across many multiple concurrent threads.

## Silverlight Again

.NET 4.0 might have enjoyed the Task Parallel Library, but no such thing was made available for Silverlight. I was forced to either abandon Silverlight, or figure out some alternative.

I found my solution in [ConcurrentHashtable](http://ch.codeplex.com). It had the classes I needed. Unfortunately the API to use it was much different than Microsoft's implementation and for the first time the code for the Silverlight version of INotify had to be maintained separately as it was now written slightly different and depended on different references.

## Minor Maintenance

Since then I have done nothing too major in regards to architectural changes. Most of the changes have been minor tweaks amounting mostly to refactoring names and reducing verbosity. I recently (Sept, 2015) decided to release INotify publicly, hosting the source [here](http://github.com/ristogod/inotify) on github.com as well as on [nuget](https://www.nuget.org/packages/INotify.Wpf).

With Silverlight's unclear future, I've decided not to release or maintain any Silverlight versions of INotify going forward. Because I haven't refactored it to match the Wpf version in a long time I don't feel it would be appropriate to share it as none of the documentation would apply to it.

## Enough

Sorry to put you through that long terrible read. I hope it sheds some light on some of the decisions I made in developing INotify. It's not perfect. But I've enjoyed success with it.

One thing I'd like to change is the storing of the dependencies at an object instance level and move them to a static level. Most classes will always have the same dependencies, so re-storing and re-making those dependencies for every instance is a performance and memory detractor. Technically the only thing would need to be stored at an instance level would be the run-time instanced-based conditional dependencies.

I wouldn't mind figuring out a way to automatically create the dependencies also. The manual method works, but creates boiler-plate code and is only as good as the developer defines the dependencies. So there will always be that margin of error.

***

**[<<< Previous (Home)](Home) | [(Making Classes Notifiable) Next >>>](Making-Classes-Notifiable)**