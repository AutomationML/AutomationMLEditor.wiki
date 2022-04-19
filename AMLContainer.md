# Handling AutomationML Container

This topic contains the following sections:

<ul>
<li><a href="#Save-to-an-AutomationML-Container">Save to an AutomationML Container</a></li>
<li><a href="#Add-content-to-an-AutomationML-Container">Add content to an AutomationML Container</a></li>
<li><a href="#Change-Package-URIs-and-exchange-references">Change Package URIs and exchange references</a></li>
</ul>

#### Save to an AutomationML Container

As described in the [Handling external data](ExternalData) section, an AutomationML document may reference additional external data. To save the document and all its referenced files an AutomationML container can be used. A container is a zipped package. It can be created in the save as dialogue. 

The editor will detect all external references in the document and displays the result in a table. The localized files can be included in the generated container if desired.

![External References](Images/ExternalDataContainer.png)

The content of the container can be viewed in the AMLFile view as shown below.

![Container content](Images/Container1.png)

Please note, that the URI references defined in attributes are updated to package URIs. The document icon in the top toolbar has changed to a container icon. This indicates that the currently edited document is part of a container. 
You can follow the example yourself by opening this [example container file](Assets/ExternalDataContainer.amlx) with the editor.

[Back To Top](#Handling-AutomationML-Container)

#### Add content to an AutomationML Container

It is possible to add additional documents to an AutomtionML container. You can also switch between different documents while editing. Watch this video to do so.

[Container Example Video](https://user-images.githubusercontent.com/6409855/163717815-6070d8e4-2633-47d9-8e32-928c02e76f20.mp4)

[Back To Top](#Handling-AutomationML-Container)

#### Change Package URIs and exchange references

Once you have created an AMLContainer you can change the properties of the parts it contains. For example, you can customize the addresses (URIs) of the package parts. If you change an address of a package that is used in an External Data Reference, the editor automatically adjusts the reference. You can create a new package when editing an External Data Reference (for example, if you want to replace a referenced image file). Please take a look at the following example video.

[Container Configuration Example Video](https://user-images.githubusercontent.com/6409855/164037593-4a91446c-c72e-42bd-891f-301abb8036d1.mp4)

[Back To Top](#Handling-AutomationML-Container)