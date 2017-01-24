This event is fired after the user completes and Action, and before the Action is synchronized with the server. 

Note that if you use this event to make changes to the metadata the changes will not be reflected until the next time the UI for that particular metadata is loaded. In general, it is better to make metadata changes in [[workspace initialization|Business logic events#workspace-initialization]] or [[page initialization|Business logic events#page-initialization]].

#### arguments

* (function) a handler

    The function to execute when the Action data is submitted to the sync queue. The function will be passed an instance of a [[dataWrapper|dataWrapper]].

#### example

    appInit: function(appMetadata){
        metadataService.configureAction('New-customer', { onSubmit: newCustomerSubmitted });
    }

