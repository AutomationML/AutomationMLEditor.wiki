# Handling AutomationML Container

#### Save to an AutomationML Container

As described in the [Handling external data](ExternalData) section, an AutomationML document may reference additional external data. To save the document and all its referenced files an AutomationML container can be used. A container is a zipped package. It can be created in the save as dialogue. 

The editor will detect all external references in the document and displays the result in a table. The localized files can be included in the generated container if desired.

![External References](Images/ExternalDataContainer.png)

The content of the container can be viewed in the AMLFile view.

![Container content](Images/Container1.png)

Please note, that the URI references defined in attributes are updated to package URIs. The document icon in the top toolbar has changed to a container icon. This indicates that the currently edited document is part of a container.