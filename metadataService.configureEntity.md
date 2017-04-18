
```javascript
/* When offline, reconcile customer name */
var entityEval = function (dataWrapper, reconciledState) {
    if (!dataWrapper) return;
    if (reconciledState === 2) {
        var firstName = dataWrapper.get("FirstName");
        var lastName = dataWrapper.get("LastName");
        if (firstName && lastName) {
            dataWrapper.set("fullName", firstName + " " + lastName);
            dataWrapper.set("FullName", firstName + " " + lastName);
        }
    }
}
metadataService.configureEntity("FMCustomer", { onReconcile: entityEval });
```