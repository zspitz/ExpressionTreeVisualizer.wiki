The treeview shows the various objects that make up the expression tree:

![Expression tree with a loop, a label, and a condition](generating-dynamic-methods-with-expression-trees-in-visual-studio-2010.png)

The emphasis is on displaying the structure of the expression tree:

* Only properties which return [specific types which are part of the expression tree's structure](https://github.com/zspitz/ExpressionToString/wiki/String-rendering-library-overview#types-rendered-by-the-string-library) are mapped to child nodes, such as `Expression` and `CaseBlock`
* There are no child nodes for properties which return collections; instead, each element gets its own child node. For example, `LambdaExpression` has a [`Parameters`](https://docs.microsoft.com/en-us/dotnet/api/system.linq.expressions.lambdaexpression.parameters?view=netframework-4.8) property, which returns a `ReadOnlyCollection<ParameterExpression>`; but the tree doesn't have a child node for `Parameters`, only for the individual elements -- `Parameter[0]`, `Parameter[1]` etc.:

  ![Elements of collection properties as child nodes](ienumerable-child-nodes.png)

## Node properties

Given the following node:

![Node details](node-details.png)

The following properties are shown for each node:

| Description | In highlighted example | Applies to |
| -- | -- | -- |
| Path from parent node | `Left -` | Every node |
| Node type | `MemberAccess` | `ConstantExpression`,<br />`DefaultExpression`,<br />closed-over variables |
| `System.Type` of expression | `(int)` | `Expression` and subtypes,<br/>`CallSiteBinder` and subtypes |
| Name | `firstVariable` | `ParameterExpression` if it has one,<br>`MemberExpression`,<br>`MethodCallExpression`<br>`LambdaExpression` if it has one,<br>`MemberBinding`  -- bound member's name |
| Rendered value of the expression, as described [here](https://github.com/zspitz/ExpressionToString/wiki/String-rendering-library-overview#the-language-parameter) | `= 5` | `ConstantExpression`,<br/>`DefaultExpression`,<br/>closed-over variables |
