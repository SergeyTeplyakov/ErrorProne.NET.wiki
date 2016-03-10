WORK IN PROGRESS!
# ERP052: Suspicious precondition in a iterator block

C# is high level language that could perform various complex transformation during code generation. In most cases such transformation are very reasonable and invisible to the user. But in some case high level syntax constructs could affect how program behave in terms, for instance, exception handling. Two good examples are related to argument validation for async methods and iterator blocks.

Consider following example:

```csharp
public IEnumerable<string> ReadFile(string fileName)
{
	if (fileName == null) throw new ArgumentNullException(nameof(fileName));

	using (var textReader = File.OpenText(fileName))
	{
		string line;
		while ((line = textReader.ReadLine()) != null)
		{
			yield return line;
		}
	}
}
```

Maybe this code is looking suspicious from the beginning, but this not the poing here. The main question for this code right now is related to the exception handling and about the time when this exception would be observed by the client of the code. So the question is when this code will blow up?

```csharp
// Here?
var content = ReadFile(null);
// Or here?
var projection = content.Select(s => s.Length);
// Or maybe here?
var result = projection.Count();
```

Because iterator block implemented as a state machine under the hood, the body of the method `ReadFile` will not be executed until the very first call to `MoveNext` method of the iterator. It means, that `ArgumentNullException` will occur only on the third line in the previous example.

Such a behaviour could be a big suprise for many people and it contradicts from a common understand of method preconditions that should happen immediately during a method invocation (that's why if you'll switch to `Contract.Requires` instead of `if-throw` the behavior would be "correct" immediately: contract violation would be "synchronous" and will happen during the call to `ReadFile` method).

The solution of this problem is fairly simple: we need to split method and leave argument validation in one method and leave the rest of the method in another one:

```csharp
```

# ERP041: Suspicious precondition in async method

Asynchronous methods (methods marked with `async` keyword) shares some implementation aspects. Both of them are implemented using similar state machines to emulate continuation passing style behavior.  Similar implementation details lead to similar conserns in terms of exception handling.

Every method has formal or informal contract: method requires something from it's clients (i.e. method preconditions) and if those requirements are met, it will guarantee some results, if possible (i.e. method postconditions). In terms of exception handling, preconditions are usually encoded via exception derived from `System.ArgumentExcpetion` and failed postcondition could be in any other form.

Task-based async pattern introduces additional way of handling exceptions: some exceptions could happen synchronously from client point of view and some exceptions could happen inside the deep guts of the method and would be notified to the client via failed task.