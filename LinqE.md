# LinqE

`using Excessives.LinqE;`

LinqE serves as an extension to the Linq library adding new useful methods to improve productivity and reduce the amount of code that you as a developer have to write.

NOTE: This next section assumes that the reader is comfortable with Linq and lambda syntax.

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

## Sub Arrays

### SubArray

`yourList.SubArray(startIndex, length);`

Simply, given an array, will return a child array from some index, and given a length.
Note that this does NOT support index wrapping.

### SubArraySmart

`yourList.SubArraySmart(startIndex, cycles, stepSize);`

This will return a subarray from a start index, where `cycles` are the number of objects to add(similar to length for `SubArray()`), and `stepSize` is the size of the step to perform.

This allows you to get every second element in an array by setting `stepSize = 2`

`SubArraySmart()` also supports negative indices and index wrapping.

```csharp
int[] values = { 1, 2, 3, 4, 5 };

values.SubArraySmart(-1, 10, -2).WriteLineArrayElements();
```

> 5, 3, 1, 4, 2, 5, 3, 1, 4, 2

In the above snippet, the starting index is '-1', which is to say that it begins at the last element. We then want to get 10 elements, with a stepsize of -2, which will iterate over ever second element in an array backwards, 10 times.

The `WriteLineArrayElements()` simply prints out every element in an array (enumerable) to standard output (the command line).

## Minimum/Maximum

`yourList.Minimum(n => /* Find element with smallest value */);`

`yourList.Maximum(n => /* Find element with largest value */);`

In the C# standard library there are methods called `Min()` and `Max()`. Given an array of comparable elements they will return the largest or smallest element in the array. This however is too simple for when you're working with larger objects than can be sorted in many different ways.

`Minimum()` and `Maximum()` instead allow you to submit your own comparator and will return the object that turned out to be the largest/smallest in those comparisons.

For example:
```csharp
struct Person {
	public int age;
	public string name;
	public Decimal balance;
	public double weight;
	public float height;
}

static Person[] people =  {
	new Person {age = 25, name = "Albert Einstein", balance = 200.4M, weight = 60, height = 1.2f},
	new Person {age = 30, name = "Sir Isaac Newton", balance = 205.3M, weight = 70, height = 1.0f},
	new Person {age = 50, name = "Theodore Roosevelt", balance = 120.0M, weight = 80, height = 0.95f}
};

static void Foo() {
	people.Minimum(n => n.balance).name.WriteLine();
}
```

> Theodore Roosevelt

Here we create a Person struct with several fields, and initialize a list with three people in it.

`people.Minimum(n => n.balance).name.WriteLine();` will take all the people, and return their balances for comparison. Then the name of the individual with the lowest balance will be printed out to the console.

## Miscellaneous

### FindIndex

`yourList.FindIndex(instance);`

`FindIndex()` takes in an objects, and compares it with every element of some array until it finds a match. When it does it returns the index of the matched object.

### Swap

`newList = yourList.Swap(index1, index2);`

Given an array, and two indices, `Swap()` will return a new array with the elements at those two indices swapped.

## Random

### Pick

`yourList.Pick();`

Returns a random element from an array.