**Async Extension methods to perform operation on LINQ to objects asynchronously.**

```chsarp
// Using Z.Linq

public async Task<IEnumerable<Customer>> MyAsyncMethod(CancellationToken cancellationToken)
{
    List<Customer> customers = DB.GetCustomers();
    var taskFilter = list.WhereAsync(c => c.IsActive, cancellationToken);

    ... code ...
    
    return await taskFilter;
}
```

> If a cancellationToken is used, "ThrowIfCancellationRequested()" is invoked in the Enumerator.MoveNext() method.
