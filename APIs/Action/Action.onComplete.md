This event is fired after the action completes synchronizing with the server. 

By default all Actions navigate backwards after they complete. This default behavior may be suitable for "edit" Actions, where the user opens an Action from a details Page for the entity to be edited. However in other cases, such as when creating new data, the user does not open the Action from the details Page of the data (since the data doesn't exist yet).

This API provies a way of auto-navigating a user away from the Action to to the Page which contains their newly edited/created data. Note that this auto-navigation will only occur if the user has not already navigated away from the Action before their Action completes synchronizing.

#### arguments

* (function) a handler

    The function to execute when the Action has finished synchronizing. The function will be passed an instance of a [[navigationOverride|navigationOverride]].

#### example

    var newCustomerCompleted = function(navigationOverride) {
		navigation.params.pageId = metadataService.findPage("Customer-details").Id;
	}

    appInit: function(appMetadata){
        metadataService.configureAction('New-customer', { onComplete: newCustomerCompleted });
    }

