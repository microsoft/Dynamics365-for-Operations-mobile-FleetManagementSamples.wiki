Returns a value for a given property of the entity.

#### arguments

* (string) entity property

#### example: reconcile customer name

```javascript
var FMCustomerReconciliationHandler = function (dataWrapper, reconciledState) {
    var dataState = dataWrapper.getState();
    (if dataState === 3) {
        // code to run when an entity is being reconciled
        // and the data state of the entity is "committed"
    }
}
```