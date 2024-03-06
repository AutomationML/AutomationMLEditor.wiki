# Using External Sources

This topic contains the following sections:

<ul>
<li><a href="#External-sources">External sources</a></li>
<li><a href="#Configuration-of-AutomationML-file-servers">Configuration of AutomationML file servers</a></li>
<li><a href="#Adding-references-to-external-libraries">Adding references to external libraries</a></li>
<li><a href="#Open-documents-from-external-sources">Open documents from external sources</a></li>
<li><a href="#Displaying-and-using-content-from-external-sources">Displaying and using content from external sources</a></li>
<li><a href="#Outsourcing-of-libraries">Outsourcing of libraries</a></li>
<li><a href="#Publication-of-AutomationML-files">Publication of AutomationML files</a></li>
</ul>


#### External sources

CAEX explicitly supports accessing external CAEX files by means of the CAEX element “`ExternalReference`”. Regarding ExternalReferences, the following provisions apply:
- Each `ExternalReference` shall reference to another CAEX document of the same schema version.
- Each `ExternalReference` shall provide a valid URI to the external CAEX document and an Alias which shall be unique within the CAEX document. No other information shall be stored.
- The referenced external CAEX documents shall be valid and accessible.

The AutomationML Editor supports the configuration of [network communication profiles](#Configuration-of-AutomationML-file-servers) to access an external file server, which can provide AutomationML files to be referenced by `ExternalReference` elements. A predefined communication profile is provided by AutomationML to access the AutomationML file server managed by the AutomationML association. Currently, only servers, supporting the WebDAV network protocol can be used. The use of the WebDAV protocol is mainly for technical reasons. User rights can be integrated and complete directories can be searched and transferred. WebDAV allows to lock a resource, to prevent the resource from being processed elsewhere on the server while the editor is doing so. 

The files provided by the AutomationML association via its file server are divided into the following categories.

- Library files of AML Edition 1
- Library files of AML Edition 2
- Files with application examples
- Files with preconfigured external references  

A company's own file server, providing AutomationML files, can be integrated in the same way as the AutomationML server. If a company's own web resource can be accessed via the WebDAV protocol, the editor can also display the resources directory content. 

The editor also supports the upload of AutomationML files to a configured file server for the purpose of publication. For [publication on the AutomationML file server](#Publication-of-AutomationML-files), the conventions for modeling AutomationML libraries must be observed.

[Back To Top](#Using-External-Sources)

#### Configuration of AutomationML file servers

The configuration dialog for an AutomationML file server can be called up in several ways. One option is to call it up via the options dialog. Other options can be found in the dialogs for retrieving external documents and in the publishing dialog, both by clicking a button at the top of the window. The name of the selected file server for the file download or upload is also displayed there. 

![Library Manager](Images/LibraryManagement.png)

*Server Configuration from the Options Dialog*

![WindowButton](Images/ServerDialog.png)

*Server Configuration from the Upload/Download Dialog*

The configuration of the standard AutomationML file server cannot be changed. The following image shows an example configuration of a company's own file server. 

![Configuration](Images/ServerProfile.png)

*Server Configuration Dialog*

Only read-only access rights are required in the server profile. If write access is required, for example for publication, a login dialog is displayed for entering the credentials. The profile consists of a basic profile with the server name and, if necessary, a port number. A base path and a global user ID can also be specified. Password protection is possible but not recommended, as it is then not possible to create an accessible URI for the reference to an external AutomationML file. Additional folder profiles must be configured for each document type. These can either use the global user profile or be configured with separate user IDs.  It is possible to assign a folder profile to a specific AutomationML Edition.  A server profile can be saved. All saved profiles are loaded when the Editor is started. 

[Back To Top](#Using-External-Sources)

#### Adding references to external libraries

[Back To Top](#Using-External-Sources)

#### Open documents from external sources

[Back To Top](#Using-External-Sources)

#### Displaying and using content from external sources

[Back To Top](#Using-External-Sources)

#### Outsourcing of libraries

[Back To Top](#Using-External-Sources)

#### Publication of AutomationML files

[Back To Top](#Using-External-Sources)

