Configures a field on an Action to behave as a lookup. Requires using an exising Page which contains a list control.

#### arguments

* (string) Action name.
* (string) Control name. The control name of the field to be given lookup behavior.
* (object) Lookup config object
    * (string) _lookupPage_ : Page name. This Page will shown when the lookup is opened.
    * (string) _valueField_ : Control name. The name of a control on the Page, whose value should be used when committing the data. Usually, this value is a unique key.
    * (string) _displayField_ : Control name. The name of a control on the Page, whose value should be displayed to the user. Usually, this value is user-friendly/user-readable text.

#### example
```javascript
`metadataService.configureLookup('Add-Reservation', 'FMRental_Customer', { lookupPage: 'All-Customers', valueField: 'FMCustomer_RecId', displayField: 'FMCustomer_FullName'});`
```