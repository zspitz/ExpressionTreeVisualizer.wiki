## Built-in .NET expression tree representations -- `.ToString()` and `DebugView`

Given an expression tree:

```csharp
Expression<Func<Person, bool>> expr = p =>
    p.DOB.DayOfWeek == DayOfWeek.Tuesday;
```

.NET provides a mechanism for representing an expression tree as a string, using the built-in `.ToString`:

```csharp
Console.WriteLine(expr);
/*
    p => (Convert(p.DOB.DayOfWeek) == 2)
*/
```

However, the generated string has a number of limitations:

* conversions (`Convert(...)` vs `(int)...`), 
* type names use the `Type.Name` property (``List`1`` vs `List<string>`), 
* closed-over variables are rendered as members of a hidden class: (`value(sampleCode.Program+<>c__DisplayClass0_0).i` vs `i`).
* only C#-style

There is also the [`DebugView`  property](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/expression-trees/debugging-expression-trees-in-visual-studio), available only while debugging, which uses a special syntax to represent more of the expression tree's information:

  ```text
  .Lambda #Lambda1<System.Func`2[sampleCode.Person,System.Boolean]>(sampleCode.Person $p) {
    (System.Int32)($p.DOB).DayOfWeek == 2
  }
  ```

but the additional information is not always necessary, and can make it even harder to read.

## `.ToString` extension methods

The string rendering library is implemented as a set of `.ToString` extension methods on the various types used in expression trees -- `Expression`, `CatchBlock` etc.. You pass in the formatter name to use when rendering the string (and optionally the language for rendering literals and type names; see below).

There are currently five available formatters:

* `C#` -- C#-style pseudocode

  ```csharp
  Console.WriteLine(expr.ToString("C#"));
  /*
    (Person p) => (int)p.DOB.DayOfWeek == 2
  */
  ```

* `Visual Basic` -- Visual Basic -style pseudocode

  ```csharp
  Console.WriteLine(expr.ToString("Visual Basic"));
  /*
    Function(p As Person) CInt(p.DOB.DayOfWeek) = 2
  */
  ```

* `Factory methods` -- factory method calls used to generate the expression:

  ```csharp
  Console.WriteLine(expr.ToString("Factory methods"));
  /*
    // using static System.Linq.Expressions.Expression

    Lambda(
        Equal(
            Convert(
                MakeMemberAccess(
                    MakeMemberAccess(p,
                        typeof(Person).GetProperty("DOB")
                    ),
                    typeof(DateTime).GetProperty("DayOfWeek")
                ),
                typeof(int)
            ),
            Constant(2)
        ),
        var p = Parameter(
            typeof(Person),
            "p"
        )
    )
  */
  ```

* `Object notation` -- describes objects and collections using initializer syntax:

  ```csharp
  Console.WriteLine(expr.ToString("Object notation"));
  /*
    new Expression<Func<Person, bool>> {
        NodeType = ExpressionType.Lambda,
        Type = typeof(Func<Person, bool>),
        Parameters = new ReadOnlyCollection<ParameterExpression> {
            new ParameterExpression {
                Type = typeof(Person),
                IsByRef = false,
                Name = "p"
            }
        },
        Body = new BinaryExpression {
            NodeType = ExpressionType.Equal,
            Type = typeof(bool),
            Left = new UnaryExpression {
                NodeType = ExpressionType.Convert,
                Type = typeof(int),
                Operand = new MemberExpression {
                    Type = typeof(DayOfWeek),
                    Expression = new MemberExpression {
                        Type = typeof(DateTime),
                        Expression = new ParameterExpression {
                            Type = typeof(Person),
                            IsByRef = false,
                            Name = "p"
                        },
                        Member = typeof(Person).GetProperty("DOB")
                    },
                    Member = typeof(DateTime).GetProperty("DayOfWeek")
                }
            },
            Right = new ConstantExpression {
                Type = typeof(int),
                Value = 2
            }
        },
        ReturnType = typeof(bool)
    }
  */
  ```

* `Textual tree` -- describes the structure of the expression tree: node type, reflection type, name and value, as appropriate

  ```csharp
  Console.WriteLine(expr.ToString("Textual tree"));
  /*
    Lambda (Func<Person, bool>)
        Parameters[0] - Parameter (Person) p
        Body - Equal (bool)
            Left - Convert (int)
                Operand - MemberAccess (DayOfWeek) DayOfWeek
                    Expression - MemberAccess (DateTime) DOB
                        Expression - Parameter (Person) p
            Right - Constant (int) = 2
  */
  ```

## Individual nodes represented in the final string

The `.ToString` extension methods also have an overload that takes an `out Dictionary<string, (int start, int length)>`. Each key is the property path to an expression tree node from the root of the expression tree; the value is a tuple of the start and length of the corresponding substring.

For example, you could write the following:

```csharp
string s = expr.ToString("C#", out Dictionary<string, (int start, int length)> pathSpans);
var firstColumnAlignment = -25;
Console.WriteLine($"{"Path", firstColumnAlignment}");
Console.WriteLine(new string('-', 60));
foreach (var kvp in pathSpans) {
    var path = kvp.Key;
    var (start, length) = kvp.Value;
    Console.WriteLine(
        $"{path,firstColumnAlignment}{new string(' ', start)}{s.Substring(start, length)}"
    );
}
```

which would print:

```text
Path                     Substring
-----------------------------------------------------------------
Parameters[0]             Person p
Body.Object.Expression                 p
Body.Object                            p.LastName
Body.Arguments[0]                                            "A"
Body                                   p.LastName.StartsWith("A")
                         (Person p) => p.LastName.StartsWith("A")

```

## The `language` parameter

  When using the factory methods formatter, you can also specify the language for rendering literals, type names and other code constructs as `C#` (the default) or `Visual Basic`:

  ```csharp
  Console.WriteLine(expr.ToString("Factory methods", "Visual Basic"));
  /*
      ' Imports System.Linq.Expressions.Expression

      Lambda(
          Call(
              MakeMemberAccess(p,
                  GetType(Person).GetProperty("LastName")
              ),
              GetType(String).GetMethod("StartsWith"),
              Constant("A")
          ),
          Dim p = Parameter(
              GetType(Person),
              "p"
          )
      )
  */
  ```

Literals are rendered as follows, depending on the value passed into the `language` parameter:

| Type / value | `"C#"` | `"Visual Basic"` | Anything else |
|--|--|--|--|
| `null` | `null` | `Nothing` | &#9216; |
| numeric types | ToString | ToString | ToString |
| System.Boolean | `true` / `false` | `True` / `False` | ToString |
| System.Char | `'a'` | `"a"C` | |
| System.DateTime |  | `#1-1-1980#` (using ToString) |  |
| System.TimeSpan |  | `#1:1:1#` (using ToString) | |
| System.String (no control characters) | `"abcd"` | `"abcd"` | `"abcd"` |
| System.String (with control characters) | `"ab\ncd"` | `"ab`<br/>`cd"` | |
| Enum values | `DayOfWeek.Tuesday` | `DayOfWeek.Tuesday` | `DayOfWeek.Tuesday` |
| 1-dimensional array | `new[] { 1, "2" }` | `{ 1, "2" }` |  |
| System.Tuple, System.ValueTuple | `(1, "2")` | `(1, "2")` |  `(1, "2")` |

If the object/value doesn't have a matching rendering it will display as `#<TypeName>` -- e.g. `#ArrayList` or `#Random`.

Some types in the `System.Reflection` namespace are also rendered as follows:

| Type / value |`"C#"` | `"Visual Basic"` |
| -- | -- | --
| Type | `typeof(string)` | `GetType(String)`
| ByRef type | `typeof(string).MakeByRef()` | `GetType(String).MakeByRef()`
| ConstructorInfo | `typeof(Timer).GetConstructor()` | `GetType(Timer).GetConstructor()`
| EventInfo | `typeof(Timer).GetEvent("Elapsed")` | `GetType(String).GetEvent("Elapsed")` |
| FieldInfo | `typeof(string).GetField("m_stringLength")` | `GetType(String).GetField("m_stringLength")` |
| MethodInfo | `typeof(string).GetMethod("Clone")` | `GetType(String).GetMethod("Clone")` |
| PropertyInfo | `typeof(string).GetProperty("Length")` | `GetType(String).GetProperty("Length")` |

(Note that there is no attempt to find the appropriate overload for methods or constructors.)

Finally, type names are rendered using language-specific keywords: e.g. `int` instead of `Int32` with `C#` passed as the language, or `Date` instead of `DateTime` when `Visual Basic` is passed in. In addition, type names of generic types use the language-specific syntax -- `List<string>` or `List(Of Date)` instead of ``List`1``.

## Types rendered by the string library

* [`Expression`](https://docs.microsoft.com/dotnet/api/system.linq.expressions.expression)
* [`MemberBinding`](https://docs.microsoft.com/dotnet/api/system.linq.expressions.memberbinding)
* [`ElementInit`](https://docs.microsoft.com/dotnet/api/system.linq.expressions.elementinit)
* [`SwitchCase`](https://docs.microsoft.com/dotnet/api/system.linq.expressions.switchcase)
* [`CatchBlock`](https://docs.microsoft.com/dotnet/api/system.linq.expressions.catchblock)
* [`LabelTarget`](https://docs.microsoft.com/dotnet/api/system.linq.expressions.labeltarget) (may be removed in a future version -- [#66](https://github.com/zspitz/ExpressionToString/issues/66))
