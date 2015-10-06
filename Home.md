# Welcome to the INotify wiki!

INotify is an assembly of two main abstract base classes intended to easily implement the INotifying interfaces most often used in Wpf. The two main classes are `Notifier` and `NotifyingCollection<T>`. This assembly has gone through 18 major revisions over the period of 5 or more years before being released to the general public.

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
* [Property Dependencies](Property-Dependencies)
* [Collection Properties](Collection-Properties)
* More to come!
