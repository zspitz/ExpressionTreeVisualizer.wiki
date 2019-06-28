> An _expression_ is a sequence of one or more operands and zero or more operators that can be evaluated to a single value, object, method, or namespace. ([C# Programming Guide](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/statements-expressions-operators/expressions))

.NET _expression trees_ are objects that represent various expressions (or statements), and that you can use in code. For example, consider the following expression:

```csharp
x + 17
```

This can be broken down into parts:

* addition
  * of the value of parameter/variable `x`
  * and the value of parameter/variable `y`

You can construct a data structure with the same information using the types in the [**System.Linq.Expressions**](https://docs.microsoft.com/dotnet/api/system.linq.expressions) namespace:

* [**BinaryExpression**](https://docs.microsoft.com/dotnet/api/system.linq.expressions.binaryexpression) instance, with a [**NodeType**](https://docs.microsoft.com/dotnet/api/system.linq.expressions.expression.nodetype) of [**ExpressionType.Add**](https://docs.microsoft.com/dotnet/api/system.linq.expressions.expressiontype#System_Linq_Expressions_ExpressionType_Add)
  * whose [**Left**](https://docs.microsoft.com/dotnet/api/System.Linq.Expressions.BinaryExpression.Left) property points to a [**ParameterExpression**](https://docs.microsoft.com/dotnet/api/system.linq.expressions.parameterexpression) instance, with a [**Name**](https://docs.microsoft.com/dotnet/api/system.linq.expressions.parameterexpression.name) of `"x"`
  * and whose [**Right**](https://docs.microsoft.com/dotnet/api/system.linq.expressions.binaryexpression.right) property points to a [**ConstantExpression**](https://docs.microsoft.com/dotnet/api/system.linq.expressions.constantexpression)  instance, with a [**Value**](https://docs.microsoft.com/dotnet/api/system.linq.expressions.constantexpression.value) of `17`

Expressions in code can be made up of other expressions:

```csharp
 (x + 17) * 5
 |------|  |-|       inner expressions
|------------|       outer expression
```

resulting in a tree of expressions, or an **expression tree**.

Similarly, the data structure we're describing can also be composed of other such data structures:

* [**BinaryExpression**](https://docs.microsoft.com/dotnet/api/system.linq.expressions.binaryexpression) instance, with a [**NodeType**](https://docs.microsoft.com/dotnet/api/system.linq.expressions.expression.nodetype) of [**ExpressionType.Multiply**](https://docs.microsoft.com/dotnet/api/system.linq.expressions.expressiontype#System_Linq_Expressions_ExpressionType_Multiply)
  * whose [**Right**](https://docs.microsoft.com/dotnet/api/system.linq.expressions.binaryexpression.right) property points to a [**ConstantExpression**](https://docs.microsoft.com/dotnet/api/system.linq.expressions.constantexpression) instance with a [**Value**](https://docs.microsoft.com/dotnet/api/system.linq.expressions.constantexpression.value) of `5`
  * and whose [**Left**](https://docs.microsoft.com/dotnet/api/System.Linq.Expressions.BinaryExpression.Left) property contains a [**BinaryExpression**](https://docs.microsoft.com/dotnet/api/system.linq.expressions.binaryexpression) instance with a [**NodeType**](https://docs.microsoft.com/dotnet/api/system.linq.expressions.expression.nodetype) of [**ExpressionType.Add**](https://docs.microsoft.com/dotnet/api/system.linq.expressions.expressiontype#System_Linq_Expressions_ExpressionType_Add)
    * whose [**Left**](https://docs.microsoft.com/dotnet/api/System.Linq.Expressions.BinaryExpression.Left) property points to a [**ParameterExpression**](https://docs.microsoft.com/dotnet/api/system.linq.expressions.parameterexpression) instance, with a [**Name**](https://docs.microsoft.com/dotnet/api/system.linq.expressions.parameterexpression.name) of `"x"`
    * and whose [**Right**](https://docs.microsoft.com/dotnet/api/system.linq.expressions.binaryexpression.right) property points to a [**ConstantExpression**](https://docs.microsoft.com/dotnet/api/system.linq.expressions.constantexpression)  instance, with a [**Value**](https://docs.microsoft.com/dotnet/api/system.linq.expressions.constantexpression.value) of `17`

## Generating expression trees with the Roslyn compiler

You can generate expression trees in two ways. The simple way is to have the compiler generate them for you, by using expression lambdas anywhere an [`Expression<TDelegate>`](https://docs.microsoft.com/dotnet/api/system.linq.expressions.expression-1) is expected. For example:

* Assigning to a variable of type `Expression<TDelegate>`:

  ```csharp
  Expression<Func<int, string>> expr = i => i.ToString();
  ```

* passing in as an argument to a method which expects `Expression<TDelegate>`.

This method of generating expression trees has a few limitations:

* Only instances of `LambdaExpressions` can be created (although the `LambdaExpression` can wrap other expressions).
* The [Lambda expression](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/statements-expressions-operators/lambda-expressions) syntax (both [expression lambdas](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/statements-expressions-operators/lambda-expressions#expression-lambdas) and [statement lambdas](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/statements-expressions-operators/lambda-expressions#statement-lambdas)) have [a number of limitations](https://docs.microsoft.com/en-us/dotnet/csharp/lambda-expressions#variable-scope-in-lambda-expressions).
* [Expression lambdas](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/statements-expressions-operators/lambda-expressions#expression-lambdas) -- lambda expressions which only contain an expression, not a block or a statement -- have a number of additional limitations:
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

Expression trees were originally designed to enable mapping C# or VB.NET code into a different API. The classic example of this is generating an SQL statement:

```sql
SELECT * FROM Persons WHERE Persons.LastName LIKE N'D%'
```

from C# code:

```csharp
IQueryable<Person> personSource = ... ;
var qry = personQuery.Where(x => x.LastName.StartsWith("D");
```

or VB.NET code:

```vb
Dim personSource As IQueryable(Of Person) = ...
Dim qry = personQuery.Where(Function(x) x.LastName.StartsWith("D))
```

How does this work? Overload resolution prefers the `Queryable.Where` extension method, which takes an expression as the argument; over `Enumerable.Where` which only takes a delegate. The compiler converts the lambda syntax to an expression tree; something like the following:

**Lambda**  
&nbsp;&nbsp;&nbsp;&nbsp;Parameters -- **Parameter** (x, of type `Person`)  
&nbsp;&nbsp;&nbsp;&nbsp;Body -- **Call** (StartsWith)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Arguments -- **Constant** ("D")  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Object -- **MemberAccess** (LastName)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Instance -- **Parameter** (x)

A LINQ database provider (such as Entity Framework, LINQ2SQL, NHibernate) can take such an expression tree and map the different parts into the `WHERE` clause of the above SQL statement:

* **MemberAccess** of `LastName` on an instance of `Person` becomes accessing the `LastName` field for a given row in the `Persons` table
* **Call** to the `StartsWith` method with a **Constant** argument is translated into the SQL `LIKE` operator, against a pattern that matches the beginning of a constant string -- `LIKE N'D%'`.

(More information about this process in Entity Framework can be found [here](https://docs.microsoft.com/en-us/dotnet/framework/data/adonet/ef/language-reference/linq-to-entities).)

It is thus possible to control external APIs from C# or VB.NET code, for example:

* creating web requests
* configuring columns in a grid view
* extract a `MethodInfo` or `MemberInfo` from actual code, instead of using reflection:

  ```csharp
  public static MethodInfo GetMethod(Expression<Action> expr) =>
      (expr as MethodCallExpression).Method;

  // ...

  // returns the specific overload of WriteLine that takes a double
  MethodInfo writeLineDouble = GetMethod(() => Console.WriteLine(5.0));
  ```

with the added bonus that the compiler can enforce type safety on the parts of the expression tree, and the IDE can show available members using Intellisense.

## Generating executable code with statements at runtime

In .NET 4.0, the expression tree API was extended to allow for statements, not just expressions; allowing a wider range of code structures to be described by expression trees.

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

We can construct similar same using the expression tree API:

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
