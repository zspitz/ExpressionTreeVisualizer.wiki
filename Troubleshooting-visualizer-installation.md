1. In order for the visualizer to work, the files need to be unblocked. This is usually available through the Explorer UI, by right-clicking on the file and selecting **Properties**:

   ![Right-click on file](rightclick.jpg)

   and checking the **Unblock** checkbox.

   ![Unblock](unblock.jpg)

    Note that for a ZIP file, it's usually enough to unblock the ZIP file; there's no need to unblock the inner files.

2. Under VS 2019, you can use the visualizer with projects that target frameworks other than .NET Framework, by placing an additional copy of the DLLs in a subfolder of the main visualizer folder:

    - _VisualStudioInstallPath_ `\Common7\Packages\Debugger\Visualizers\` _framework_
    - `My Documents\` _VisualStudioVersion_ `\Visualizers\` _framework_

    where _framework_ is one of the following:

    * for a project targting a .NET Standard compatible framework, use `netstandard2.0`
    * for a .NET Core project, use `netcoreapp`
    * for a .NET Framework project, use `net2.0`

    ([Reference](https://docs.microsoft.com/en-us/visualstudio/debugger/how-to-install-a-visualizer?view=vs-2017))

    The ZIP file from the releases page internally follows this folder structure.