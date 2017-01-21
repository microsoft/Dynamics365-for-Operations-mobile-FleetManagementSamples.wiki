# Index
* [Mobile workspace business logic events](#business-logic-events)
    * [Workspace initialization](#workspace-initialization)
    * [Page initialization](#page-initialization)
    * [Action initialization](#action-initialization)
    * [Other events](#other-events)
* [metadataService](#metadataservice)
    * [addLink](#addlink)
    * [configureAction](#configureaction)
        * [sourcePage](#configureaction--sourcepage)
        * [isIdempotent](#configureaction--isidempotent)
    * [configureControl](#configurecontrol)
        * [hidden](#configurecontrol--hidden)
        * [image : imageStyle](#configurecontrol--imagestyle)
        * [image upload : boundField](#configurecontrol--boundfield)
    * [configureLookup](#configurelookup)
    * [configurePage](#configurepage)
        * [design](#configurepage--design)
        * [onDataLoaded](#configurepage--ondataloaded)
    * [configureWorkspace](#configureworkspace)
        * [design](#configureworkspace--design)
    * [hideNavigation](#hidenavigation)
    * [findControl](#findcontrol)
    * [findPage](#findpage)
    * [findTask](#findtask)
* [dataService](#dataservice)
    * [getEntityData](#dataservice--getentitydata)
    * [setFieldUpdater](#dataservice--setfieldupdater)
* [design](#design)
* [cacheService](#cacheservice)
* [entitydatawrapper](#entitydatawrapper)
    * [getPropertyValue](#entitydatawrapper--getpropertyvalue)
* [pageDataWrapper](#pagedatawrapper)
    * [getControlValue](#pagedatawrapper--getcontrolvalue)

***
# Mobile workspace business logic events
    Mobile workspace business logic events provide places for developers to specify workspace configuration to enhace capability, and implement business-scenario-specific behaviors. All mobile business logic executes in the process of the mobile app, and busines logic execution flow is controlled by the Operations mobile app framework. 

    Code that exeutes in business logic can make runtime modifications to the metadata of Pages, Actions and Controls. These runtime modifications will overlayer the static metadata that is cached in the app, but the modifications do not directly change the cached static metadata, nor do they affect the static metadata that is stored on the server. These runtime modifications only persist until the app is closed. 

    Code that executes in the business logic of the app can make runtime modifications to business data that is stored in the app. These modifications (when performed according to correct practices) participate in the normal data processing framework as other business data in the app. That means adhering to the offline-first capabilities and asycnrhonous save behaviors provided by the framework.
***
## Workspace initialization
    The workspace initialization event is intended for performing static configuration of metadata in the workspace. The behavior of the initialization should not depend on business data. However, it may depend on user-specific or company-specific information, and other event handlers that are registered inside of the initialization may be passed business data when they are later executed.

    The workspace initialization event is fired by the framework only when:

        * The user navigates to the workspace's landing page for the first time after opening the app (such as if the user closes, and then re-opens the app).
        * The user performs a pull-to-refresh while they are viewing the workspace's landing page.

    The code in the event executes synchronously and will completely finish execution before the user sees the landing page. 

    *arguments* 

    * (object) the read-only workspace metadata

    *example*

    [`appInit: function (appMetadata) { /// initialization code here }`](../blob/master/business_logic/FM.js#L309)
***
## Page initialization
    The Page initialization event is intended for perfoming data-specific configuration of the Page metadata, or massaging data before it is displayed to the user. This event should not be used for static configuration of Page metadata or for configuration which is not likely to change each time the Page is loaded, such configuration is better suited for the workspace initialization event. 

    The Page initialization event is fired by the framework only when:

        * The user navigates into a Page (i.e. from the landing Page or another Page).
        * The user performs a pull-to-refresh while they are viewing a Page.

    The Page initialization event is _not_ fired by the framework when:

        * The user resumes the app.
        * The user performs a backwards navigation to get to the Page (i.e. navigates backwards from another Page or Action).

    The code in the event executes synchronously and will completely finish execution before the user sees the Page. 

***
## Action initialization
***
## Other events
    The following events must be subscribed by first writing business logic in one of the primary initialztion events to perfom the subscription.
## Page: onDataLoaded
***
## Action: onSubmit
***
## Action: onComplete
***
## Lits: onNavigate
***
# metadataService
## addLink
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

***
## configureAction
    Configuring an action allows specifying or overriding certain behaviors specific to Actions. The available behaviors are below.

    *arguments*

    * (string) an Action name

        The Action whose behavior is to be changed.

    *example*

    [`metadataService.configureAction('Edit-Reservation', <behaviors to change>)`](../blob/master/business_logic/FM.js#L326)
***
## configureAction : sourcePage
    If set, the specified Page's data is used to pre-populate fields on the Action. For an Action field to pre-populate it must share a binding with a field on the Page (i.e. same Entity, same Entity field).

    *arguments*

    * (string) a Page name

        The Page containing the data to be used for pre-population.

    *example*
    [`metadataService.configureAction('Edit-Reservation', {sourcePage: 'Reservation-details'});`](../blob/master/business_logic/FM.js#L326)
***
## configureAction : isIdempotent
    If set to true, specifies that multiple completions of this Action with the same entity context should be merged into a single transaction on that entity context (instead of multiple sequential transactions). This behavior will usually apply during offline scenarios when an Action used to edit an entity context has been completed multiple times. During connected scenarios there is no opportunity/time for the user to repeat the Action since the first completed Action is usually sent to the server immediately.

    *arguments*

    * (boolean, _default: false_) the flag

        Setting the flag to true will merge multiple completions of the same Action with the same entity context into a single transaction, when possible.

    *example*

    [`metadataService.configureAction('Edit-Reservation', {isIdempotent: true});`](../blob/master/business_logic/FM.js#L326)

***
## configureAction : visible
    Specifies whether the Action should be visible in the menu on the associated Page, when using the Page's default design.

    *arguments*

    * (boolean, _default: true_)

        Setting the flag to false will cause the Action to not appear in the menu of the associated Page (if the Page is using it's default design).

    *example*

    [`metadataService.configureAction('Delete-reservation', { visible: true });`](../blob/master/business_logic/FM.js#L355)

***
## configureControl
    Configuring a control allows specifying or overriding certain behaviors specific to the control. Note that the available behaviors vary by control type. The available behaviors are below.

    *arguments*

    * (string) a Page name

        The Page that contains the control.
    * (string) a Control name

        The control whose behavior is to be changed.

    *example*

    [`metadataService.configureControl('All-Customers', 'FMCustomer_RecId', <behaviors to change>)`](../blob/master/business_logic/FM.js#L318)
***
## configureControl : hidden
    Hides the specified control so that it does not appear.

    *controlType*
        any

    *arguments*

    * (boolean) a flag

        If set to true, the control is hidden. 

    *example*

    [`metadataService.configureControl('All-Customers', 'FMCustomer_RecId', { hidden: true });`](../blob/master/business_logic/FM.js#L318)
***
## configureControl : imageStyle
    Changes the style of image.

    *controlType*

        image

    *arguments*

    * (string) a style name

        One of the following:
        
            square, circular or wide

    *example*

    [`metadataService.configureControl('All-Customers', 'FMCustomer_Image', { imageStyle: 'circular' });`](../blob/master/business_logic/FM.js#L329)
***
## configureControl : boundField
    Binds an unbound control to the same field as another bound control.

    *controlType*

        any

    *arguments*

    * (string) a Page or Action name

        The name of the control that is boudn to the desired field.
    * (string) a control name

        The name of the unbound control to be bound.
    * (string) a control name

        The name of the control bound to the desired field.

    *example*

    [`metadataService.configureControl('Update-picture', 'FMCustomer_UploadPhoto', { boundField: 'Image' });`](../blob/master/business_logic/FM.js#L333)
***
## configureLookup
    Configures a field on an Action to behave as a lookup. Requires using an exising Page which contains a list control.

    *arguments*

    * (string) Action name.
    * (string) Control name. The control name of the field to be given lookup behavior.
    * (object) Lookup config object
        * (string) _lookupPage_ : Page name. This page will shown when the lookup is opened.
        * (string) _valueField_ : Control name. The name of a control on the Page, whose value should be used when committing the data. Usually, this value is a unique key.
        * (string) _displayField_ : Control name. The name of a control on the Page, whose value should be displayed to the user. Usually, this value is user-friendly/user-readable text.

    *example*

    [`metadataService.configureLookup('Add-Reservation', 'FMRental_Customer', { lookupPage: 'All-Customers', valueField: 'FMCustomer_RecId', displayField: 'FMCustomer_FullName'});`](../blob/master/business_logic/FM.js#L323)
***
## configurePage
## configurePage : design
    *(min-version 1.3.0)*

    *arguments*

    * ([design](#design)) Design object 

    *example*

    [`metadataService.configurePage('Reservation-details', {design: getReservationDetailsDesign()}); `](../blob/master/business_logic/FM.js#L312)
***
## configurePage : onDataLoaded
    Allows specifying custom behavior to execute, with access to the data context that is passed to a Page when the Page is loaded.

    *arguments*

    * (function) a handler

        The function to execute when the Page data is loaded. The function will be passed an instance of a [pageDataWrapper](#pagedatawrapper).

    *example*

    [`metadataService.configurePage('Reservation-details', { onDataLoaded: pageEvaluatorFunction });`](../blob/master/business_logic/FM.js#L353)
***
## configureWorkspace
    *(min-version 1.3.0)*
## configureWorkspace : design
    *(min-version 1.3.0)*

    *arguments*

    * ([design](#design)) Design object 

    *example*

    [`metadataService.configureWorkspace({design: getReservationWorkspaceDesign()});`](../blob/master/business_logic/FM.js#L310)
***
## findPage
    Gets a copy of the current metadata instance of a specified Page, for the purpose of inspecting the metadata. (not to be used for changing the metadata) 

    Note: Since metadata can be changed at any time by business logic, you must be mindful of when you use this API to get a copy as it will reflect the state of the metadata at the time the call is made.

    *arguments*

    * (string) a Page name 

    *example*

    `var reservationDetailsMetadata = metadataService.findPage("Reservation-details");`
***
## findTask
    Gets a copy of the current metadata instance of a specified Action, for the purpose of inspecting the metadata. (not to be used for changing the metadata) 

    Note: Since metadata can be changed at any time by business logic, you must be mindful of when you use this API to get a copy as it will reflect the state of the metadata at the time the call is made.

    *arguments*

    * (string) an Action name 

    *example*

    [`var newCustomerTaskMetadata = metadataService.findTask("New-customer");`](../blob/master/business_logic/FM.js#L336)
***
## findControl
    Gets a copy of the current metadata instance of a specified control, for the purpose of inspecting the metadata. (not to be used for changing the metadata) 

    Note: Since metadata can be changed at any time by business logic, you must be mindful of when you use this API to get a copy as it will reflect the state of the metadata at the time the call is made.

    *arguments*

    * (metadata) a metadata instance

        The metadata instance that contains the control to find.

    * (string) a control name 

    *example*

    [`var firstNameControl = metadataService.findControl(newCustomerTaskMetadata, 'FMCustomer_FirstName');`](../blob/master/business_logic/FM.js#L338)
***
## hideNavigation
    Hides the specified Page(s) from the default landing page.

    *arguments*

    * (string) Page name(s) 

    *example*

    [`metadataService.hideNavigation('Select-a-customer', 'Select-a-vehicle')`](../blob/master/business_logic/FM.js#L314)

***
# dataService
## dataService : getEntityData
    Gets a data wrapper for the specified entity and record context.

    *arguments*

    * (string) entity name 
        The name of the entity.

    * (string) entity record id
        The id representing the context.

    *returns*

    * (object) an [entityDataWrapper](#entitydatawrapper)

        An object wrapping for the specified entity context, providing read access.

    *example*

    `var entityDataWrapper = dataService.getEntityData("MyTable", "00001");`

***
## dataService : setFieldUpdater
    Updates an eitty's field value.

    *arguments*

    * (object) a Action metadata instance 

    * (string) a temporary control name
        The developer-specified control name.

    * (string) a control name
        The name of the control on the Action that is bound to the field to be updated.

    * (function) a handler
        The function to perform the update.

        *function arguments*

        * (object) the entity data context
        * (string) the entity id
        * (object) the entity data after the Action's data as been applied

        *function returns*

        * (any) the value to set on the field

    
***
# design 
    *(min-version 1.3.0)*
***
# cacheService
***
# entityDataWrapper
## entityDataWrapper: getPropertyValue
    Gets the value of the specified property on the entity data wrapper.

    *arguments*

    * (string) property name 
        The name of the entity.

    *returns*

    * (varies) the value

    *example*

    [`var rentalStatus = entityDataWrapper.getPropertyValue('RentalStatus');`](../blob/master/business_logic/FM.js#L371)

***
# pageDataWrapper 
## pageDataWrapper : getControlValue 
    Gets the value of the specified control on the page data wrapper.

    *arguments*

    * (string) control name 
        The name of the control.

    *returns*

    * (varies) the value

    *example*

    [`var vin = pageDataWrapper.getControlValue('FMVehicle_VIN');`](../blob/master/business_logic/FM.js#L347)
***