# LinqE

`using Excessives.LinqE;`

LinqE serves as an extension to the Linq library adding new useful methods to improve productivity and reduce the amount of code that you as a developer have to write.

## Loops

### ForEach

`yourList.ForEach(n => /* Do something with n */);`

Serves as a shorter alternative to the following:

```csharp
foreach(var n in yourList){
    /* Do something with n */
}
```

### For

`yourList.For((n, i) => /* Do something with n and i */);`

Behaves exactly the same as `ForEach()` except that it also passes the index of the current object.

### Reverse Variants

`yourList.ForEachBack(n => /* Do something with n */);`
`yourList.ForBack((n, i) => /* Do something with n and i */);`

These simply perform the same jobs as `ForEach()` and `For()` except that they enumerate through the list in reverse.


