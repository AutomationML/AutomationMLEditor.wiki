# Development Insights

#### Code Base

AutomationML Editor is a C# .NET Desktop WPF Application compiled for the [.NET8 desktop runtime](https://dotnet.microsoft.com/en-us/download/dotnet/8.0).  

#### UI Design

- The AutomationML Editor uses [MahApps.Metro](https://github.com/MahApps/MahApps.Metro/). MapApps.Metro is a framework that can be used to develop a Metro or Modern user interface for WPF applications with little effort.
- Also, the product [Ultimate UI for WPF](https://www.infragistics.com/products/wpf) is used. As a main component of the interface, the WPF Dockmanager is used from this.
- The WPF-based text editor component [Avalon Edit](https://github.com/icsharpcode/AvalonEdit) used in SharpDevelop is used by the editor and the XML viewer PlugIn to visualize XML content.

#### Related Packages

- The package [Aml.Engine](https://www.nuget.org/packages/Aml.Engine) is used. Aml.Engine provides core functions for editing AutomationML documents. 
- AutomationML Standard Libraries, which are included when a new document is created, are provided by [Aml.Engine.Resources](https://www.nuget.org/packages/Aml.Engine.Resources/).
- The [Aml.Engine.Services](https://www.nuget.org/packages/Aml.Engine.Services/) package is an extension package of Aml.Engine. The services for the transformation of CAEX versions, validation of AutomationML documents, split and merge applications and undo management or unique naming of objects are used by the editor.
- The package [Aml.Enginge.Services.Signing](https://www.nuget.org/packages/Aml.Engine.Services.Signing/) is used to sign AutomationML libraries.
- The package [Aml.Engine.Services.LibraryService](https://www.nuget.org/packages/Aml.Engine.Services.LibraryService/) is used to provide server based access to external AutomationML documents.
- To support plugin embedding in the AutomationML Editor the packages [Aml.Editor.API](https://www.nuget.org/packages/Aml.Editor.API/) and [Aml.Editor.Plugin](https://www.nuget.org/packages/Aml.Editor.Plugin.Contract/) are used.
- [Aml.Editor.IPC](https://www.nuget.org/packages/Aml.Editor.IPC/) is a package, through which the editor can be used as a client of another application on a local computer. Communication with the editor takes place via an inter-process communication interface implemented with an anonymous pipe. Anonymous pipes provide interprocess communication on a local computer. They offer less functionality than named pipes, but also require less overhead. You cannot use anonymous pipes for communication over a network.
- The editor provides some of the used UI elements also for plugin developers. The [Aml.Toolkit](https://www.nuget.org/packages/Aml.Toolkit/) provides the AML Treeview WPF control. The used [Aml.Skins](https://www.nuget.org/packages/Aml.Skins/) provides icons as the CAEX Icons as well as the colors and styles for the editor's light and dark skins.

#### Other AutomationML development resources

- If you want to learn more about using the Aml.Engine in your own application the [AmlEngine2.1 GitHub project](https://github.com/AutomationML/AMLEngine2.1) offers some sample applications on different aspects of AutomationML. Sample source code a Wiki and an API documentation is provided.

- If you want to implement export or import interfaces, you can find an executable tutorial under [AMLImportExport](https://github.com/AutomationML/AMLImportExport), which introduces you to different design alternatives as well as the complete source code.

- To support the PlugIn development the project [AMLEditorPlugin](https://github.com/AutomationML/AMLEditorPlugin) offers a detailed manual and some example PlugIns. A Sandbox project allows plugin testing in a dummy editor environment.