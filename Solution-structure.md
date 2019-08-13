Some general rules:

* Projects whose name starts with `Visualizer` are visualizer-related projects
* Projects whose name starts with `Tests` are test- and test-related projects
* Projects whose name starts with `_` are scratchpad projects, tests of various expression trees using the visualizer development host

Code itself (not tests) lives in these two projects:

| Project | Description | Type | Contains | Depends on |
| -- | -- | -- | -- | -- |
| Shared | Rendering library code | Shared code | `ToString` extension methods<br/>Formatters<br/>Literal rendering<br/>Format string parsing |
| Visualizer.Shared | Visualizer code | Shared code | `VisualizerData`<br/>`VisualizerWindow`<br/>`VisualizerDataControl`<br/>`WpfAutoGrid` | Shared

Projects which describe various deployments:

| Project | Description | Type | Depends on |
| -- | -- | -- | -- |
| ExpressionToString | Builds the NuGet package | .NET Standard 2.0 | Shared |
| Visualizer.2017 | Builds the visualizer against VS 2017 | .NET Framework class library | Visualizer.Shared<br/>Shared
| Visualizer.2019 | Builds the visualizer against VS 2019 | .NET Framework class library | Visualizer.Shared<br/>Shared

Test (and test-related) projects:

| Project | Description | Type | Contains | Depends on |
| -- | -- | -- | -- | -- |
| Tests.Common | Base class supplying test expressions | .NET Core xUnit test project | `CompilerGeneratedBase`<br/>`ConstructedBase` | Shared
| Tests.Common.VB | VB.NET compiler-generated test expressions | .NET Core xUnit test project | `VBCompilerGeneratedBase` |
| Tests.DotNetCore | Rendering library tests<br/>Format string parsing tests<br/>Literal rendering tests | .NET Core xUnit test project | | Tests.Common<br/>Tests.Common.VB |
| Tests.Visualizer | `VisualizerData` tests | .NET Framework | | Visualizer.Shared<br/>Tests.Common<br/>Tests.Common.VB |
| Tests.DataGenerator | Generates initial test data for a given formatter | .NET Core | | Tests.Common<br/>Tests.Common.VB |

Namespaces across the solution:

| Namespace | Description |
| --- | --- |
| `ExpressionToString` | Exposes the extension methods |
| `ExpressionToString.Util` | Utility functions, including utility extension methods |
| `ExpressionToString.Tests` | Tests of the string rendering library |
| `ExpressionToString.Tests.Objects` | Expression (and related) objects used in tests |
| `ExpressionToString.Tests.Visualizer` | Tests of the `VisualizerData` class |
| `ExpressionToString.Visualizer`<br>`ExpressionToString.Visualizer.Util` | Visualizer code and utility functions |