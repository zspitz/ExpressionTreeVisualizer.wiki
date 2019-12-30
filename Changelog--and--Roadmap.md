## vNext

* [Add `LabelExpression` and `GotoExpression` end node types](https://github.com/zspitz/ExpressionTreeVisualizer/issues/74)
* Better integration with Visual Studio:
  * [detect the code language at the debugger breakpoint](https://github.com/zspitz/ExpressionTreeVisualizer/issues/2)
  * [use VS controls and theming for the UI](https://github.com/zspitz/ExpressionTreeVisualizer/issues/31)
  * [enable controlling options via a VS extension](https://github.com/zspitz/ExpressionTreeVisualizer/issues/29)
  * [add watch expression directly from context menu](https://github.com/zspitz/ExpressionTreeVisualizer/issues/75), instead of pasting the [copied watch expression](https://github.com/zspitz/ExpressionTreeVisualizer/wiki/Context-menu#copy-watch-expression) from the clipboard
* Settings persistence (like [ANTLR4ParseTreeVisualizer](https://github.com/zspitz/ANTLR4ParseTreeVisualizer)); this would obviate the need for [#29](https://github.com/zspitz/ExpressionTreeVisualizer/issues/29)

## 1.6

[#99](https://github.com/zspitz/ExpressionTreeVisualizer/issues/99):

* String rendering library is now [in a separate repo](https://github.com/zspitz/ExpressionTreeToString)
* Split debugger and debuggee DLLs, for the [new visualizer architecture in VS 2019](https://docs.microsoft.com/en-us/visualstudio/debugger/how-to-install-a-visualizer?view=vs-2019), supporting .NET Core and .NET Standard debugging
* SDK project format; nullable reference types; C# 8

## 1.4

* [Context menu](https://github.com/zspitz/ExpressionTreeVisualizer/wiki/Context-menu)

## 1.2

* VS 2019 support

## 1.1

* Initial release
