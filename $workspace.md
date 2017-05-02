$workspace is the page name of the workspace page for each app.

We can now access the workspace page by using $workspace as page name.

### example

        // Pages:
	const pageNames = {
	     WorkSpace: "$workspace"
	};

metadataService.addLink(pageNames.WorkSpace, pageNames.CustomerRentals, controlNames.CustomerRentals, 'Rentals', false);