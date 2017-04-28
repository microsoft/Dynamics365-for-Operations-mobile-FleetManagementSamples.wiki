Returns a value for a given property of the entity.

#### arguments

* (string) entity property

* (boolean) includeChanges (default = false)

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


