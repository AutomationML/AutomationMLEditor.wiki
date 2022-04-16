# Related Projects

#### Code Base

AutomationML Editor is a C# .NET Desktop WPF Application compiled for the .NET5 runtime. A .NET6 version is currently not provided as WPF with .NET6 still causes some problems. 

#### UI Design

- The AutomationML Editor uses [MahApps.Metro](https://github.com/MahApps/MahApps.Metro/). MapApps.Metro is a framework that can be used to develop a Metro or Modern user interface for WPF applications with little effort.
- Also, the product [Ultimate UI for WPF](https://www.infragistics.com/products/wpf) is used. As a main component of the interface, the WPF Dockmanager is used from this.
- The WPF-based text editor component [Avalon Edit](https://github.com/icsharpcode/AvalonEdit) used in SharpDevelop is used by the editor and the XML viewer PlugIn to visualize XML content.

#### Related Packages

- The package [Aml.Engine](https://www.nuget.org/packages/Aml.Engine) is used. Aml.Engine provides core functions for editing AutomationML documents. 

- AutomationML Standard Libraries, which are included when a new document is created, are provided by [Aml.Engine.Resources](https://www.nuget.org/packages/Aml.Engine.Resources/).

- The [Aml.Engine.Services](https://www.nuget.org/packages/Aml.Engine.Services/) package is an extension package of Aml.Engine. The services for the transformation of CAEX versions, validation of AutomationML documents, split and merge applications and undo management or unique naming of objects are used by the editor.

- The package [Aml.Enginge.Services.Signing](https://www.nuget.org/packages/Aml.Engine.Services.Signing/) is used to sign AutomationML libraries.

- To support plugin embedding in the AutomationML Editor the packages [Aml.Editor.API](https://www.nuget.org/packages/Aml.Editor.API/), [Aml.Editor.IPC](https://www.nuget.org/packages/Aml.Editor.IPC/) and [Aml.Editor.Plugin](https://www.nuget.org/packages/Aml.Editor.Plugin.Contract/) are used.

- The editor provides some of the used UI elements also for plugin developers. The [Aml.Toolkit](https://www.nuget.org/packages/Aml.Toolkit/) provides the AML Treeview WPF control. The used [Aml.Skins](https://www.nuget.org/packages/Aml.Skins/) provides icons as the CAEX Icons as well as the colors and styles for the editor's light and dark skins.