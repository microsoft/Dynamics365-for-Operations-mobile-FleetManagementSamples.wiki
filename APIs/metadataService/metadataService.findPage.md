Gets a copy of the current metadata instance of a specified Page, for the purpose of inspecting the metadata. (not to be used for changing the metadata) 

Note: Since metadata can be changed at any time by business logic, you must be mindful of when you use this API to get a copy as it will reflect the state of the metadata at the time the call is made.

#### arguments

* (string) a Page name 

#### example

`var reservationDetailsMetadata = metadataService.findPage("Reservation-details");`