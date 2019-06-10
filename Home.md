This project consists of:

* a library for generating string representations of expression trees (and related types):

    ```csharp
    Expression<Func<Person, bool>> expr = p => 
        p.LastName.StartsWith("A");

    Console.WriteLine(expr.ToString("C#"));
    /*
        (Person p) => p.LastName.StartsWith("A")
    */

    Console.WriteLine(expr.ToString("Visual Basic"));
    /*
        Function(p As Person) p.LastName.StartsWith("A")
    */
    ```

* a Visual Studio debugging visualizer for inspecting expression trees (and related types):

  ![Screenshot](home-screenshot.png)

See the wiki pages for the [string library](https://github.com/zspitz/ExpressionToString/wiki/String-rendering-library-overview), and for the [visualizer](https://github.com/zspitz/ExpressionToString/wiki/Visualizer-overview) for more information.
