# Welcome to the INotify wiki!

INotify is an assembly of two main abstract base classes intended to easily implement the INotifying interfaces most often used in Wpf. The two main classes are `Notifier` and `NotifyingCollection<T>`. This assembly has gone through 18 major revisions over the period of 5+ years before being released to the general public.

## INotify attempts to solve
* Ability to map property dependencies and collections dependencies
* Allows for multiple levels of ViewModel inheritance
* Control the ability to avoid circular notifications
* Caches dependent property values to improve performance
* Delays notifications into a batch where they notify at the same time

## Contents
* [History](History)
* [Making Classes Notifiable](Making-Classes-Notifiable)
* [Creating Properties](Creating-Properties)
* [Computed Properties](Computed-Properties)
* [Initializing Properties](Initializing-Properties)
* [Collection Properties](Collection-Properties)
* [Property Dependencies](Property-Dependencies)
* [Inheritance](Inheritance)

#### Warning!

One thing to note when reading through this wiki is that most of my code examples make heavy use of C# 6.0 syntax, especially the use of expression bodies. I debated on displaying code using syntax that is still very new and possibly unfamiliar to many. Ultimately I chose to do so as it saves a lot of space and is far less verbose. I recommend studying up on C# 6.0 as it is not going away and you will be doing yourself a huge favor if for nothing else teaching yourself how to better read the syntax. Ultimately nothing being done here is incapable of being converted to pre-6.0 syntax.
