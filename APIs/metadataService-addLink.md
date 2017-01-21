Adds a Navigation control to the specified Page. When a user clicks on the Navigation control they are navigated directly to the target page. If "show count" is enabled for the Navigation control, then the target page is loaded in the background immediately after the source page is loaded (assuming neither page is already cached). 

*arguments*

* (string) a Page name

    The page to display the control.
* (string) a Page name

    The page to be navigated to when the control is pressed.
* (string) a unqiue name

    Developer-specified name for the control, which must be unique on the Page.
* (string) a label

    The text to display on the Navigation control.
* (boolean, _default: false_) a flag

    Determines whether to show a count of the items in the target page, if the target page contains a list at the root level.

*example*

[`metadataService.addLink('Customer-details', 'Customer-rentals', 'cust-rentals-nav-control', 'Rentals', true);`](../blob/master/business_logic/FM.js#L316)
