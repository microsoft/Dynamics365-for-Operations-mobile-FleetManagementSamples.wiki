Adds a Navigation control to the specified Page. When a user clicks on the Navigation control they are navigated directly to the target Page. If "show count" is enabled for the Navigation control, then the target Page is loaded in the background immediately after the source Page is loaded (assuming neither Page is already cached). 

#### arguments

* (string) a Page name

    The Page to display the control.
* (string) a Page name

    The Page to be navigated to when the control is pressed.
* (string) a unqiue name

    Developer-specified name for the control, which must be unique on the Page.
* (string) a label

    The text to display on the Navigation control.
* (boolean, _default: false_) a flag

    Determines whether to show a count of the items in the target page, if the target Page contains a list at the root level.

#### example

`metadataService.addLink('Customer-details', 'Customer-rentals', 'cust-rentals-nav-control', 'Rentals', true);`

#### For adding link in workspace page use $workspace as page name.

        `// Pages:
	const pageNames = {
	     WorkSpace: "$workspace"
	};

metadataService.addLink(pageNames.WorkSpace, pageNames.CustomerRentals, controlNames.CustomerRentals, 'Rentals', false);`

Rentals is a link added via addLink in workspace page

<img src="https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/blob/master/images/LinkInWorkSpace.PNG" height="600">  
