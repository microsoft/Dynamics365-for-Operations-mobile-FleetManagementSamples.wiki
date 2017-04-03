The Navigation control allows a user to navigate from one Page to another Page or Action. 

Use the workspace initialization event to add Navigation controls to your Pages, and specify where the Navgiation controls should take the user when they are pressed. 

A Navigation control for each page in the application is automatically added to the Workspace page. These controls can be referenced by name for applying custom design or configuring via business logic. ShowCount is not turned on for navigation controls on Workspace page by default. You can enable ShowCount using configureControl API as follows:
	metadataService.configureControl(pageNames.Workspace, pageNames.AllCustomers, { showCount: true });

A Navigation control is also automatically added representing each action on a page.

See the [[Navigation control properties|Navigation]] for more information and examples