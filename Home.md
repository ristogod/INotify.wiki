**[(History) Next >>>](History)**

***

# Welcome to the INotify.Core wiki!

INotify.Core is an assembly of two main abstract base classes intended to easily implement the INotifying interfaces most often used in Wpf. The two main classes are `Notifier` and `NotifyingCollection<T>`. This assembly has gone through 19 major revisions over the period of 5+ years before being released to the general public.

## INotify.Core attempts to solve
* Ability to map property dependencies and collections dependencies
* Allows for multiple levels of ViewModel inheritance
* Control the ability to avoid circular notifications
* Cache dependent property values to improve performance
* Delays notifications into a batch where they notify at the same time

#### Take Note!

One thing to note when reading through this wiki is that most of my code examples make heavy use of C# 7.0 syntax, especially the use of expression bodies. I debated on displaying code using syntax that is still very new and possibly unfamiliar to many. Ultimately I chose to do so as it saves a lot of space and is far less verbose. I recommend studying up on C# 7.0 as it is not going away and you will be doing yourself a huge favor if for nothing else familiarizing yourself how to better read the syntax. Ultimately nothing being done here is incapable of being converted to pre-6.0/7.0 syntax.

## NuGet

INotify.Core can be installed as a NuGet package found [here](https://www.nuget.org/packages/INotify.Core/).

INotify.Core.Commands can be installed as a NuGet package found [here](https://www.nuget.org/packages/INotify.Core.Commands/).

***

**[(History) Next >>>](History)**