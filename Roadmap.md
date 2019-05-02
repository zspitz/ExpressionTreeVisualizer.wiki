### Expression To String rendering library

* [Expand supported expressions to include all expression types](https://github.com/zspitz/ExpressionToString/issues/32)
* [Overloads of `ToString` extension method for all types in `System.Linq.Expressions`](https://github.com/zspitz/ExpressionToString/issues/41)
* [Additional formatters](https://github.com/zspitz/ExpressionToString/issues/38)

### Visualizer

* Treeview: Copy path to node, with appropriate casts, so the node can be viewed in the Watch window
* Treeview nodes context menu:
    * [Open a new window for the evaluated result of the node](https://github.com/zspitz/ExpressionToString/issues/49#issuecomment-473118804) , for nodes whose type is an `Expression`, or any type in `System.Linq.Expressions`
    * Copy path to clipboard ([#13](https://github.com/zspitz/ExpressionToString/issues/13))
    * Help
      * Property
      * Node type
      * Object type
* Better integration with Visual Studio: [use VS controls and theming for the UI](https://github.com/zspitz/ExpressionToString/issues/31), and [enable controlling options via a VS extension](https://github.com/zspitz/ExpressionToString/issues/29)