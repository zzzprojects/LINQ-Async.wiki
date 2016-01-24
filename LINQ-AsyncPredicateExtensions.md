Async Predicate extension methods allow to perform operation using an async predicate on LINQ to objects asynchronously.

**Support:**
- OrderByPredicateCompletion
- StartPredicateConcurrently

```chsarp
// Using Z.Linq

public Task<IEnumerable<Customer>> MyAsyncTaskMethod(CancellationToken cancellationToken)
{
    List<Customer> customers = DB.GetCustomers();
    
    // GET all customers by predicate completion
    var task = list.WhereAsync(c => MyAsyncPredicate(DB.IsCustomerActiveAsync(c)))
                   .OrderByPredicateCompletion();

    // ... synchronous code ...
    
    return task;
}
```

### LinqAsyncManager
Default value are assigned in the LinqAsyncManager and are used if no value are provided

``` csharp
LinqAsyncManager.DefautlValue.OrderByPredicateCompletion = true; // default false;
LinqAsyncManager.DefaultValue.StartPredicateConcurrently = false; // default false;
```