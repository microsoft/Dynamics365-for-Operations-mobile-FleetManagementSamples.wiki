This event is fired after the Page's data has been refreshed or fetched for the first time.

#### v1.3.0 

Allows modification of page instance properties and page data.

#### arguments

* (function) a handler

    The function to execute when the Page data is loaded. The function will be passed an instance of a [[page class|pageClass]] and an instance of a [[dataWrapper|dataWrapper]].

#### v1.2.2 

#### arguments

* (function) a handler

    The function to execute when the Page data is loaded. The function will be passed an instance of a [[dataWrapper|dataWrapper]].

#### example

    appInit: function(appMetadata){
        metadataService.configurePage('Reservation-details', { onDataLoaded: reservationDetailsLoaded });
    }

Note that if you use this event to make changes to the Page metadata the changes will not be reflected until the next time the Page is UI loaded. In general, it is better to make Page metadata changes in [[workspace initialization|Business logic events#workspace-initialization]] or [[page initialization|Business logic events#page-initialization]].
