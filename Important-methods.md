![](https://koenig-media.raywenderlich.com/uploads/2013/12/awesomesmile.jpg)

> you are using a MagicalRecord method to interact with Core Data. findAllSortedBy:ascending is just one of the many ways to perform a fetch of Core Data entities using MagicalRecord. Some others include (pay attention – you’ll need to use one of these later):

**findAllInContext**: – will find all entities of a type in context provided

**findAll** – will find all entities on the current thread’s context

**findAllSortedBy**:ascending:inContext: – similar to the one used earlier, but limited to the provided context

**findAllWithPredicate**: – allows you to pass in an NSPredicate to search for objects.

**findAllSortedBy**:ascending:withPredicate:inContext: – allows a sort to be done, with an ascending flag, in a particular context. It also allows you to pass in an NSPredicate for filtering.
There are many, many others you can take advantage of – just check out **NSManagedObject+MagicalFinders.m**.