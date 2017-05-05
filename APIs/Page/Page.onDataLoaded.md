This event is fired after the Page's data has been refreshed or fetched for the first time. 

Allows modification of page instance properties and page data.

#### arguments

* (function) a handler
        ```javascript
        function dataLoadedHandler(pageInstance, dataWrapper) {}
        ```
    The function to execute when the Page data is loaded. The function will be passed an instance of a [[page class|page-Class]] and an instance of a [[dataWrapper|dataWrapper]]. 

#### example: updating visibility of actions on a page based on the record
```javascript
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
```

