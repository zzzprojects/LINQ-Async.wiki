Async Predicate extension methods allow to perform operation using an async predicate on LINQ to objects asynchronously.

**Support:**
- OrderByPredicateCompletion
- StartPredicateConcurrently
- Default value when none is specified

```chsarp
// Using Z.Linq
LinqAsyncManager.DefautValueOrderByPredicateCompletion = false;
LinqAsyncManager.StartPredicateConcurrently = false;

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