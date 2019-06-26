> An _expression_ is a sequence of one or more operands and zero or more operators that can be evaluated to a single value, object, method, or namespace. ([C# Programming Guide](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/statements-expressions-operators/expressions))

.NET _expression trees_ are objects that represent various expressions (or statements) that can be used in code. For example, consider the following expression:

```csharp
x + y
```

This can be broken down into parts:

* addition
* of the value of parameter/variable `x`
* and the value of parameter/variable `y`

A data structure with the same information can be constructed using the types in the `System.Linq.Expressions` namespace:

* `BinaryExpression`, with a `NodeType` of `ExpressionType.Add`
* whose `Left` property points to a `ParameterExpression` , with a `Name` of `"x"`
* and whose `Right` property points to a `ParameterExpression` , with a `Name` of `"y"`

Expressions can be composed of other expressions:

```csharp
(x + y) * 5
```

resulting in a tree; hence the term **expression tree**.

Similarly, the corresponding data structure can also be composed of other such data structures:

* `BinaryExpression`, with a `NodeType` of `ExpressionType.Multiply`
  * whose `Right` property contains a `ConstantExpression` with a `Value` of `5`
  * and whose `Left` property contains a `BinaryExpression`, with a `NodeType` of `ExpressionType.Add`
    * whose `Left` property contains a `ParameterExpression` , with a `Name` of `"x"`
    * and whose `Right` property contains `ParameterExpression` , with a `Name` of `"y"`
  

## Generating expression trees with the Roslyn compiler

There are two ways to generate expression trees. The simple way is to have the compiler generate them for you, by using expression lambdas anywhere an `Expression<TDelegate>` is expected. For example:

* Assigning to a variable of type `Expression<TDelegate>`:

  ```csharp
  Expression<Func<int, string>> expr = i => i.ToString();
  ```

* passing in as an argument to a method which expects `Expression<TDelegate>`.

This method of generating expression trrees has a few limitations:

* Only `LambdaExpressions` can be created (although the `LambdaExpression` can wrap other expressions).
* Lambda expressions (which can contain expressions, statements or code blocks) have [a number of limitations](https://docs.microsoft.com/en-us/dotnet/csharp/lambda-expressions#variable-scope-in-lambda-expressions).
* Expression lambdas (lambda expressions when used for expression trees) have a number of additional limitations; for example:
  * no statements, only expressions (you can't put an `if` block inside an expression lambda)
  * no `dynamic`
  * no null-propagation operator
* The complete structure of the constructed expression tree -- e.g. types of subexpressions and overload resolution -- is determined at compile time

## Generating expression trees using factory methods

It is also possible to generate expression trees using the factory methods at [`System.Linq.Expressions.Expression`](https://docs.microsoft.com/en-us/dotnet/api/system.linq.expressions.expression):

```csharp
// using static System.Linq.Expressions.Expression

ParameterExpression prm = Parameter(typeof(int), "i");
Expression expr = Call(
    prm,
    typeof(int).GetMethods().Where(x => x.Name == "ToString" && !x.GetParameters().Any()).First()
);
// The above is the equivalent of `i.ToString()`, where `i` is of type `int`
```

Building expression trees in this manner usually involves a fair amount of reflection (see the example above), and multiple calls to the facotry methods. However, this opens the door to dynamically writing executable code at runtime, by wrapping with a call to [`Expression.Lambda`](https://docs.microsoft.com/en-us/dotnet/api/system.linq.expressions.expression.lambda) and compiling the resulting expression:

```csharp
var lambdaExpression = Lambda(
    expr,
    prm
);
string iToString = lambdaExpression.Compile().DynamicInvoke(17) as string;
// == "17"
```

## Mapping code to another API with expression trees

The original scenario for which expression trees were designed, is to map C# or VB.NET code into a different API. The classic example of this is generating an SQL statement:

```sql
SELECT * FROM Persons WHERE Persons.LastName LIKE N'D%'
```

from C# code like the following:

```csharp
IQueryable<Person> personSource = ... ;
var qry = personQuery.Where(x => x.LastName.StartsWith("D");
```

or VB.NET code:

```vb
Dim personSource As IQueryable(Of Person) = ...
Dim qry = personQuery.Where(Function(x) x.LastName.StartsWith("D))
```

How does this work? Overload resolution selects the `Queryable.Where` extension method (instead of the `Enumerable.Where` extension method), which takes an expression as the argument. The compiler converts the lambda syntax to an expression tree; something like the following:

**Lambda**  
&nbsp;&nbsp;&nbsp;&nbsp;Parameters -- **Parameter** (x, of type `Person`)  
&nbsp;&nbsp;&nbsp;&nbsp;Body -- **Call** (StartsWith)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Arguments -- **Constant** ("D")  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Object -- **MemberAccess** (LastName)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Instance -- **Parameter** (x)

A LINQ database provider (such as Entity Framework, LINQ2SQL, NHibernate) can take such an expression tree and map the different parts into the `WHERE` clause of the above SQL statement:

* **MemberAccess** of `LastName` on an instance of `Person` becomes accessing the `LastName` field for a given row in the `Persons` table
* **Call** to the `StartsWith` method with a **Constant** argument is translated into the SQL `LIKE` operator, against a pattern that matches the beginning of a constant string -- `LIKE N'D%'`.

(More information about this process in Entity Framework can be found [here](https://docs.microsoft.com/en-us/dotnet/framework/data/adonet/ef/language-reference/linq-to-entities).)

It is thus possible to control external APIs from C# or VB.NET code, for example:

* creating web requests
* configuring columns in a grid view
* extract a `MethodInfo` from actual code, instead of using reflection

with the added bonus that the compiler can enforce type safety on the parts of the expression tree, and the IDE can show available members using Intellisense.

## Generating dynamic executable code with statements at runtime

In .NET 4.0, the expression tree API was extended to allow for statements, not just expressions. This expands the possibilities of dynamic execution.

For example, consider the following C# code:
```csharp
var hour = DateTime.Now.Hour;
string msg;
if (hour >= 6 && hour <= 18) {
    msg = "Good day";
} else {
    msg = "Good night";
}
Console.WriteLine(msg);
```
We can construct the same code using the expression tree API:
```csharp
// using static System.Linq.Expressions.Expression

var hour = Variable(typeof(int), "hour");
var msg = Variable(typeof(string), "msg");
var block = Block(
    // specify the variables available within the block
    new [] { hour, msg},
    // hour =
    Assign(hour,
        // DateTime.Now.Hour
        MakeMemberAccess(
            MakeMemberAccess(
                null,
                typeof(DateTime).GetMember("Now").Single()
            ),
            typeof(DateTime).GetMember("Hour").Single()
        )
    ),
    // if ( ... ) { ... } else { ... }
    IfThenElse(
        // ... && ...
        AndAlso(
            // hour >= 6
            GreaterThanOrEqual(
                hour,
                Constant(6)
            ),
            // hour <= 18
            LessThanOrEqual(
                hour,
                Constant(18)
            )
        ),
        // msg = "Good day"
        Assign(msg, Constant("Good day")),
        // msg = Good night"
        Assign(msg, Constant("Good night"))
    ),
    // Console.WriteLine(msg);
    Call(
        typeof(Console).GetMethod("WriteLine", new [] {typeof(object)}),
        msg
    )
);
```
and create a delegate instance out of it:
```csharp
Expression<Action> expr = Lambda<Action>(block);
Action action = expr.Compile();
```
which we can then invoke, like any other delegate instance:
```csharp
action.Invoke();
```
This is admittedly a very roundabout way of doing something that could easily be done in plain C# code, but that is only because we know the types at design time. The code would look virtually the same if all we had was the runtime type of some arbitrary property; but  we could still write something that responded to the available runtime type. For example, you could write a different addition method for each numeric type.
