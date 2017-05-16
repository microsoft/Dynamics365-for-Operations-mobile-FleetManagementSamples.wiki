Allows an entity property to be expanded.

#### arguments

* (string) entity property to be set during reconciliation

* (string) type of entity to be expanded

* (boolean) includeChanges (default = false)

#### example: reconcile total amount

```javascript
var entityEval1 = function (dataWrapper) {
    if (!dataWrapper) return;
    var a = dataWrapper.get("TrvExpTrans");
    if (a) {
        var state = dataWrapper.getState();
        var records = dataWrapper.expand("TrvExpTrans", "TrvExpTrans");
        var total = dataWrapper.get("total");

        if (records) {
            var newTotal = 0;
            for (var i = 0; i < records.length; i++) {
                var transAmount = records[i].get("AmountCurr");
                var transCurrency = records[i].get("ExchangeCode");
                newTotal = newTotal + parseInt(transAmount);
                var lineState = records[i].get("$entityState");
            }
        }
        if (newTotal && newTotal !== parseInt(total)) {
            dataWrapper.set("amountCurrWithCurrencyCode", newTotal + " USD");
        }
    }
}
metadataService.configureEntity("TrvExpTable", { onReconcile: entityEval1 }); 
```


