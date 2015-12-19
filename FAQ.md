**Where "ThrowIfCancellationRequested()" is invoked?**

_The method is invoked every time a task is created or a new item is enumerated (Enumerator.MoveNext() method)_


**Why not adding some IQueryable Async?**

_We believe async IQueryable method should be implemented by the LINQ provider such as Entity Framework or LINQ to SQL._