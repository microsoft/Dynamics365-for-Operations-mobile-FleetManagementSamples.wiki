Some business logic events pass a navigationOverride to the handler. The navigationOverride allows overriding the default navigation behavior that would follow the event.

The navigationOverride is an object which exposes the following properties.

* to

    The type of UI to naviagte to. Leave this on its default value, which allows navigating to other Pages. 

* replace

    boolean Optional parameter. If set to true then after Navigation is fired it will replace last history record.

* params.appId

    The Id of the mobile workspace that contains the navigation target. This will default to the mobile workspace that the business logic is associated with.

* params.pageContext

    The data context to be passed to the navigation target. This will default to the data context of the current Page/Action (if any specific context exists).

* params.pageId

    The Id of the Page to navigate to. You can use metadataService.findPage to locate the desired Page, then access the Id property on the metadata.

#### example

		navigation.params.pageId = metadataService.findPage("Customer-details").Id;
                navigation.params.pageId = dataService.getEntityData("FMCustomer",entityId);

### Home

Navigation object can be configured to go to root of the workspace page. This can be done both for page with or without design object.
    
### Code for Home navigation with design:
             {
		type: "Navigation",
		label: "Home",
		style: "button",
		icon: "home",
		background: "negative",
		navigation: {
			to: "home", //to should be set to home
			params: {} //Params should be set to empty object
		}
	  }
     
### Code for Home navigation without design:

         1. First add link for home
                 metadataService.addLink(pageNames.CustomerDetails, undefined, controlNames.Home, 'Home', false);
         2. Then configure the navigation object
                 metadataService.configureControl(pageNames.CustomerDetails, controlNames.Home, { navigation: {to : 
                 "home"} });

### Exit

Navigation object can be configured to go to list of workspaces page (first page that appears after logging in). This can be done both for page with or without design object.
    
### Code for Exit navigation with design:

             {
		type: "Navigation",
		label: "Home",
		style: "button",
		icon: "exit",
		background: "negative",
		navigation: {
			to: "exit", //to should be set to home
			params: {} //Params should be set to empty object
		}
	  }

     
### Code for Home navigation without design:

         1. First add link for exit
                 metadataService.addLink(pageNames.CustomerDetails, undefined, controlNames.Exit, 'Exit', false);
         2. Then configure the navigation object
                 metadataService.configureControl(pageNames.CustomerDetails, controlNames.Exit, { navigation: {to : 
                 "exit"} });
### Replace
      
Navigation object can be configured so that page firing the navigation should not be part of history stack. Which means after Navigation is fired it will replace last history record.

### example

Below code shows how a navigation control is configured on onDataLoaded function of a page.

         1. Adds the navigation control

         metadataService.addLink(pageNames.CustomerDetails, pageNames.CustomerRentals, controlNames.CustomerRentals, 
            'Rentals', true);
         
         2. Wires up the onDastaLoaded of the page which has the navigation control

         let pageInitialization = function (pageMetadata, context) {
		// Reservation Details - Show actions conditionally based on rental status
		if (pageMetadata.Name === pageNames.ReservationDetails) {
			metadataService.configurePage(pageNames.ReservationDetails, { onDataLoaded: 
                        handlers.reservationDetailsLoaded });
		}
		if (pageMetadata.Name === pageNames.CustomerDetails) {
			metadataService.configurePage(pageNames.CustomerDetails, { onDataLoaded: 
                        handlers.customerDetailsLoaded });
		}
	};
        
        3. Configures navigation object to set 'replace: true'

       customerDetailsLoaded: function (pageInstance, dataWrapper) {
			var rentalsControl = pageInstance.getControl(controlNames.CustomerRentals);
			var navigationObject = rentalsControl.metadata().Navigation;
			navigationObject.replace = true; //This will remove the current page from history stack 
			metadataService.configureControl(pageNames.CustomerDetails, controlNames.CustomerRentals, { 
                          navigation: navigationObject });
		}
       
     