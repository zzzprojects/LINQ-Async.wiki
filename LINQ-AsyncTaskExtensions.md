**Async Task Extension methods to perform operation on LINQ to objects asynchronously (Task&lt;&lt;IEnumerable&lt;T&gt;&gt;&gt;).**

```chsarp
// Using Z.Linq

public async Task<List<Customer>> MyAsyncTaskMethod(CancellationToken cancellationToken)
{
    Task<IEnumerable<Customer>> task = MyAsyncMethod(cancellationToken);

    // WITH LINQ Task Extensions
    Task<IEnumerable<Customer>> taskFilter = task.WhereAsync(x => x.HasPhone, cancellationToken);
    Task<List<Customer>> taskList = taskFilter.ToListAsync(cancellationToken);

    ... code ...
    
    return await taskList;
    
    // Use AsEnumerableAsync to convert Task<List<T>>, Task<IList<T>>, etc.. to Task<IEnumerable<T>>
    // Task<IEnumerable<int>> task = MyAsyncMethod(cancellationToken).AsEnumerableAsync(cancellationToken);
}
```