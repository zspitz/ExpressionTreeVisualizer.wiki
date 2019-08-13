## 1.5

* [Object notation formatter](https://github.com/zspitz/ExpressionToString/issues/38) -- uses the syntax for object initialization and collection initialization to describe objects
* [Rework testing framework](https://github.com/zspitz/ExpressionToString/issues/71) -- Splitting test methods into two parts:
  1. expression objects that can be reused in other contexts (pending [#89](https://github.com/zspitz/ExpressionToString/issues/89)), and
  2. results now are stored in text files instead of embedded into the assembly; making it easier to add tests against new formatters, and to allow [extending formatters](https://github.com/zspitz/ExpressionToString/issues/54).

## 1.4

* [Rendering library] Improved [block rendering](https://github.com/zspitz/ExpressionToString/wiki/%60BlockExpression%60-rendering-in-C%23-and-Visual-Basic-formatters), for blocks and lambdas
* [Rendering library] Improved [literal rendering](https://github.com/zspitz/ExpressionToString/wiki/String-rendering-library-overview#the-language-parameter)
* [Rendering library] VB.NET `Like` operator implementation
* [Visualizer] [Context menu](https://github.com/zspitz/ExpressionToString/wiki/Context-menu)

## 1.3

* [Rendering library] Factory methods formatter
* Use of paths to identify expression tree nodes, instead of the object's identity
* Separate [`language`](https://github.com/zspitz/ExpressionToString/wiki/String-rendering-library-overview#the-language-parameter) and [`formatter`](https://github.com/zspitz/ExpressionToString/wiki/String-rendering-library-overview#tostring-extension-methods)

## 1.2

* [Rendering library] .NET 4 expressions, including `DynamicExpression`
* [Visualizer] VS 2019 support

## 1.1

* Initial release
