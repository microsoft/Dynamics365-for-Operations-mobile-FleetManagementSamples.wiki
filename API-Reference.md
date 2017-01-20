# Index
* [metadataService](#metadataService)
    * [addLink](#addLink)
    * [configureAction](#configureaction)
        * [sourcePage](#configureaction--sourcepage)
        * [isIdempotent](#configureaction--isidempotent)
    * [configureControl](#configurecontrol)
        * [hidden](#configurecontrol--hidden)
        * [image : imageStyle](#configurecontrol--imageStyle)
        * [image upload : boundField](#configurecontrol---boundField)
    * [hideNavigation](#hideNavigation)
    * [configureWorkspace](#configureWorkspace)

# metadataService
## addLink
Adds a Navigation control to the specified Page. When a user clicks on the Navigation control they are navigated directly to the target page. If "show count" is enabled for the Navigation control, then the target page is loaded in the background immediately after the source page is loaded (assuming neither page is already cached). 

_arguments_

* (string) Source page name. The page to display the control.
* (string) Target page name. The page to be navigated to.
* (string) Developer-specified unique name for the control.
* (string) The text to display on the Navigation control.
* (boolean) Show count. Determines whether to show a count of the items in the target page, if the target page contains a list at the root level.

_example_

[`metadataService.addLink('Customer-details', 'Customer-rentals', 'cust-rentals-nav-control', 'Rentals', true);`](../blob/master/business_logic/FM.js#L316)

***
## configureAction
Configuring an action allows specifying or overriding certain behaviors specific to Actions. The available behaviors are below.

_arguments_

* (string) Action name. The Action whose behavior is to be changed.

_example_

[`metadataService.configureAction('Edit-Reservation', <behaviors to change>)`](../blob/master/business_logic/FM.js#L326)
***
## configureAction : sourcePage
If set, the specified Page's data is used to pre-populate fields on the Action. For an Action field to pre-populate it must share a binding with a field on the Page (i.e. same Entity, same Entity field).

_arguments_

* (string) Page name. The Page containing the data to be used for pre-population.

_example_
[`metadataService.configureAction('Edit-Reservation', {sourcePage: 'Reservation-details'});`](../blob/master/business_logic/FM.js#L326)
***
## configureAction : isIdempotent
If set to true, specifies that multiple completions of this Action with the same entity context should be merged into a single transaction on that entity context (instead of multiple sequential transactions). This behavior will usually apply during offline scenarios when an Action used to edit an entity context has been completed multiple times. During connected scenarios there is no opportunity/time for the user to repeat the Action since the first completed Action is usually sent to the server immediately.

_arguments_

* (boolean) The flag. Setting the flag to true will merge multiple completions of the same Action with the same entity context into a single transaction, when possible.

_example_

[`metadataService.configureAction('Edit-Reservation', {isIdempotent: true});`](../blob/master/business_logic/FM.js#L326)

***
## configureControl
Configuring a control allows specifying or overriding certain behaviors specific to the control. Note that the available behaviors vary by control type. The available behaviors are below.

_arguments_

* (string) Page name. The Page that contains the control.
* (string) Control name. The control whose behavior is to be changed.

_example_

[`metadataService.configureControl('All-Customers', 'FMCustomer_RecId', <behaviors to change>)`](../blob/master/business_logic/FM.js#L318)
***
## configureControl : hidden
Hides the specified control so that it does not appear.

_controlType_

any

_arguments_

* (boolean) A flag. If set to true, the control is hidden. 

_example_

[`metadataService.configureControl('All-Customers', 'FMCustomer_RecId', { hidden: true });`](../blob/master/business_logic/FM.js#L318)
***
## configureControl : imageStyle
Changes the style of image.

_controlType_

image

_arguments_

* (string) Style name. One of the following:
    
    square, circular or wide

_example_

[`metadataService.configureControl('All-Customers', 'FMCustomer_Image', { imageStyle: 'circular' });`](../blob/master/business_logic/FM.js#L329)
***
## configureControl : boundField
Specifies the entity's field to bind the upload image to. The entity's field must be of type image.

This behavior is specifically for offline scenarios. The image upload control does not have any binding information in metadata, so it must be set explicitly. This behavior specifies that the entity's (image) field should show data from the image to be uploaded.  

For online scenarios, usually the image upload is processed immediately with the server, so the entity field will get the image data directly from the server rather than the offline cache.

_controlType_

fileUpload

_arguments_

* (string) Style name. One of the following:
    
    square, circular or wide

_example_

[`metadataService.configureControl('All-Customers', 'FMCustomer_Image', { imageStyle: 'circular' });`](../blob/master/business_logic/FM.js#L329)
***
## configurePage
## configureWorkspace (min-version 1.3.0)
_arguments_

* ([design](#design)) Design object 

_example_

[`metadataService.configureWorkspace({design: getReservationWorkspaceDesign()});`](../blob/master/business_logic/FM.js#L312)
***
## findPage
## findControl
## findTask
## hideNavigation
Hides the specified Page(s) from the default landing page.

_arguments_

* (string) Page name(s) 

_example_

[`metadataService.hideNavigation('Select-a-customer', 'Select-a-vehicle')`](../blob/master/business_logic/FM.js#L314)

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
***
# page-specific
***
# action-specific
