Configuring an entity allows specifying or overriding certain behaviors specific to the entity.

**Note:** when using `reconciledState` as in the example below, the following values apply:

**1** : fetched, the data has been fetched from the source

**2** : uncommitted, the data has been changed but not been committed to the source.

**3** : committed, the data has been changed and committed to the source

**4** : discarded, the uncommitted changes are being discarded

#### arguments

* (string) an entity name

    The entity (e.g. FMCustomer)

* {object} properties

    The property bag containing the properties to set on the Entity (e.g. onReconcile)

#### example

```javascript
/* The following code could be inserted into the appInit in the business logic */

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