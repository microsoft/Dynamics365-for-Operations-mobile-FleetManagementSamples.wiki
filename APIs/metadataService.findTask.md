Gets a copy of the current metadata instance of a specified Action, for the purpose of inspecting the metadata. (not to be used for changing the metadata) 

Note: Since metadata can be changed at any time by business logic, you must be mindful of when you use this API to get a copy as it will reflect the state of the metadata at the time the call is made.

*arguments*

* (string) an Action name 

*example*

[`var newCustomerTaskMetadata = metadataService.findTask("New-customer");`](../blob/master/business_logic/FM.js#L336)