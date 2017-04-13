This event is fired after the Page's data has been refreshed or fetched for the first time. 

#### v1.3.0 

Allows modification of page instance properties and page data.

#### arguments

* (function) a handler

        function dataLoadedHandler(pageInstance, dataWrapper) {}

    The function to execute when the Page data is loaded. The function will be passed an instance of a [[page class|page-Class]] and an instance of a [[dataWrapper|dataWrapper]]. 

#### example: updating visibility of actions on a page based on the record

    metadataService.configurePage(pageNames.ReservationDetails, { onDataLoaded: handlers.configureReservationDetails_RentalStatusBehavior });

    // Update the visibility of Actions on the Reservation details Page based on the state of the Reservation
	configureReservationDetails_RentalStatusBehavior: function (pageInstance, dataWrapper) {
	        var rentalState = dataWrapper.getControlValue(controlNames.ReservationState);
		if (rentalState === "1" || rentalState == "0" /*Ready for pickup or New*/) {
			pageInstance.getAction(actionNames.ReservationDelete).hidden = false;
			pageInstance.getAction(actionNames.ReservationEdit).hidden = false;
			pageInstance.getAction(actionNames.ReservationChargeAdd).hidden = false;
			pageInstance.getAction(actionNames.ReservationStart).hidden = false;
		}
		else if (rentalState === "2" /*In progress*/) {
			pageInstance.getAction(actionNames.ReservationComplete).hidden = false;
		}
		else if (rentalState === "3" /*Complete*/) {
			pageInstance.getAction(actionNames.ReservationDelete).hidden = false;
		}
	},

#### v1.2.2 

#### arguments

* (function) a handler

    The function to execute when the Page data is loaded. The function will be passed an instance of a [[dataWrapper|dataWrapper]].

#### example

    appInit: function(appMetadata){
        metadataService.configurePage('Reservation-details', { onDataLoaded: reservationDetailsLoaded });
    }

Note that if you use this event to make changes to the Page metadata the changes will not be reflected until the next time the Page is UI loaded. In general, it is better to make Page metadata changes in [[workspace initialization|Business logic events#workspace-initialization]] or [[page initialization|Business logic events#page-initialization]].
