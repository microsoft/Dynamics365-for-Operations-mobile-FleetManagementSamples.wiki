This lets you set foo on the Page.

#### arguments

* (string) a value

    The foo value is set.

#### example

    appInit: function(appMetadata){
        metadataService.configurePage('Reservation-details', { onDataLoaded: reservationDetailsLoaded });
    }
