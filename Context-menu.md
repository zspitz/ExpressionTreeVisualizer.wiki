Each node on the treeview has a context menu:

![Context menu](context-menu.png)

The following commands are available:

## Copy watch expression

If you want to add a particular node as a watch expression to the Visual Studio **Watch** window, it's not enough to write the path:

    expr.Body.Left

because the return type of `Body` is an `Expression`, but the `Left` property exists only on `BinaryExpression`. You therefore have to cast `Body` to `BinaryExpression` like this:

    ((BinaryExpression)expr.Body).Left

It can become rather complex to write, particularly the deeper the node; so this command copies the expression + casting to the clipboard.

This command respects the value of the **Language** setting -- if **Visual Basic** is selected, then `CType` will be used for the casts.

(Ideally, the command would actually add the watch, instead of just copying the necessary expression to the clipboard; tracked under [#75](https://github.com/zspitz/ExpressionTreeVisualizer/issues/75).)

**Note** -- the visualizer API doesn't expose the expression currently being debugged by the visualizer (issue filed [here](https://developercommunity.visualstudio.com/idea/503782/api-for-visualized-expression-in-custom-visualizer.html)), so you'll be prompted to enter it the first time this command is used:

![Prompt for debugged expression](expression-prompt.png)

This value can be changed from the **Expression** field on the visualizer.

## Help links

Each node can have a number of links to [docs.microsoft.com](https://docs.microsoft.com).

| Name | Description | Example |
| -- | -- | -- |
| **Property**| The property of the parent node which gets to this node | [**BinaryExpression.Left**](https://docs.microsoft.com/dotnet/api/System.Linq.Expressions.BinaryExpression.Left?) |
| **Node type** | `Expression.NodeType` for `Expression`<br/>`MemberBinding.BindingType` for `MemberBinding`<br />`GotoExpression.Kind` for `GotoExpression` ([#77](https://github.com/zspitz/ExpressionTreeVisualizer/issues/77)) | [**ExpressionType.MemberAccess**](https://docs.microsoft.com/dotnet/api/System.Linq.Expressions.ExpressionType#System_Linq_Expressions_ExpressionType_MemberAccess) |
| **Base type** | Public types in the inheritance/implementation tree of the node object's type | [**MemberExpression**](https://docs.microsoft.com/dotnet/api/System.Linq.Expressions.MemberExpression) |
| **Factory method** | For `BinaryExpression` and `UnaryExpression`, the specific factory method which creates this node's object<br>Otherwise, the factory methods which return the same type as the node object | [**Field**](https://docs.microsoft.com/dotnet/api/system.linq.expressions.expression.Field) |

## Open value in new window

For expressions with a value -- `ConstantExpression`, or `MemberAccessExpression` that represent closed-over variables -- you can open a new instance of the visualizer for the value.

For example, in the following screenshot, the lambda expression returns the closed-over variable `expr1`; the second window shows the value at `expr1` in a new visualizer instance. 

![Open value in new window](open-value-new-window.png)
