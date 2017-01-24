You can use the control value modification APIs to change the way business data is shown to the user (without changing the business data itself). An example scenario for chaning the way the business data is displayed is performing concatenation of values from multiple into a single text control for display.

You can use the [[dataWrapper.setControlValue|dataWrapper.setControlValue]] API to access the data, after first subscribing to a Page event like [[Page.onDataLoaded|Page.onDataLoaded]] or an Action event like [[Action.onSubmit|Action.onSubmit]].

You can also use the control value modification APIs to read control values, in order to perform conditional business logic behavior. For example, you can decide to show or hide a particular Action on a Page based on the value in a ComboBox control.

You can use the [[dataWrapper.getControlValue|dataWrapper.getControlValue]] API to access the data, after first subscribing to a Page event like [[Page.onDataLoaded|Page.onDataLoaded]] or an Action event like [[Action.onSubmit|Action.onSubmit]].

Below we share code showing how to achive these two examples using the Reservation Management workspace.

#### example

    var reservationDetailsLoaded = function (dataWrapper) {
		var vin = dataWrapper.getControlValue('FMVehicle_VIN');
		var vehicleDes = dataWrapper.getControlValue('FMVehicle_FullDescription');
		if (vin) {
			dataWrapper.setControlValue('FMVehicle_FullDescription', vehicleDes + "--" + vin);
		}
	};

    var newCustomerSubmitted = function (dataWrapper) {
		var firstName = dataWrapper.getControlValue('FMCustomer_FirstName');
		var lastName = dataWrapper.getControlValue('FMCustomer_LastName');

		if (firstName && lastName) {
			dataWrapper.setControlValue('FullName', firstName + " " + lastName);
		}
	};

    appInit: function(appMetadata){
        metadataService.configurePage('Reservation-details', { onDataLoaded: reservationDetailsLoaded });
        metadataService.configureAction('New-customer', { onSubmit: newCustomerSubmitted });
    }


