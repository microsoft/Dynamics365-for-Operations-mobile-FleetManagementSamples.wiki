# metadataService
## addLink
Adds a Navigation control to the specified Page

_arguments_

* (string) Source page name. The page to display the control.
* (string) Target page name. The page to be navigated to.
* (string) Developer-specified unique name for the control.
* (boolean) Show count. Determines whether to show a count of the items in the target page, if the target page contains a list at the root level.

_example_

[`metadataService.addLink('Customer-details', 'Customer-rentals', 'cust-rentals-nav-control', 'Rentals', true);`](../blob/master/business_logic/FM.js#L316)

## configureAction
## configureControl
## configurePage
## findPage
## findControl
## findTask
## hideNavigation
Hides the specified Page(s) from the default landing page.

_arguments_

* (string) Page name(s) 

_example_

[`metadataService.hideNavigation('Select-a-customer', 'Select-a-vehicle')`]((../blob/master/business_logic/FM.js#L314))

***
# dataService
## getControlValue
## getPropertyValue
***
# cacheService
***
# design (min-version 1.3.0)
***
# control-specific
***
# workspace-specific
## configureWorkspace (min-version 1.3.0)
_arguments_

* ([design](#design)) Design object 

_example_

[`metadataService.configureWorkspace({design: getReservationWorkspaceDesign()});`](../blob/master/business_logic/FM.js#L312)
***
# page-specific
***
# action-specific
