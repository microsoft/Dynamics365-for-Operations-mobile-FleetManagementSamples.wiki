Some business logic events pass a navigationOverride to the handler. The navigationOverride allows overriding the default navigation behavior that would follow the event.

The navigationOverride is an object which exposes the following properties.

* to

    The type of UI to naviagte to. Leave this on its default value, which allows navigating to other Pages. 

* params
    * appId:
        The Id of the mobile workspace that contains the navigation target. This will default to the mobile workspace that the business logic is associated with.
    * pageContext:
        The data context to be passed to the navigation target. This will default to the data context of the current Page/Action (if any specific context exists).
    * pageId:
        The Id of the Page to navigate to. You can use metadataService.findPage to locate the desired Page, then access the Id property on the metadata.


#### example

		navigation.params.pageId = metadataService.findPage("Customer-details").Id;
        navigation.params.pageId = dataService.getEntityData("FMCustomer",entityId);