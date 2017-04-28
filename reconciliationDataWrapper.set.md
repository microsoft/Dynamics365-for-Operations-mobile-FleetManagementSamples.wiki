Allows a property of an entity to be set to a given value during reconciliation.

#### arguments

* (string) entity property

        property on the entity to be set during reconciliation

* (any) value for entity property

        value to set on the property given

#### example: reconcile customer name

```javascript
var FMCustomerReconciliationHandler = function (dataWrapper, reconciledState) {
    if (!dataWrapper) return;
    if (reconciledState === 2) {
        var firstName = dataWrapper.get("FirstName");
        var lastName = dataWrapper.get("LastName");
        if (firstName && lastName) {
            dataWrapper.set("fullName", firstName + " " + lastName);
        }
    }
}
```


