Allows an entity property to be expanded.

#### arguments

* (string) entity property to be set during reconciliation

* (string) type of entity to be expanded

* (boolean) includeChanges (default = false)

#### example: reconcile total amount

```javascript
			var totalEval = function (dataWrapper, reconciledState) {
				// only perform calculation if we have a data wrapper and the state is uncommitted
				if (!dataWrapper || reconciledState !== 2) return;

				// get existing total for the report
				var total = dataWrapper.get("total");

				// get transaction lines for the report
				var transactionsForReport = dataWrapper.get("TrvExpTrans");
				if (transactionsForReport) {
					var records = dataWrapper.expand("TrvExpTrans", "TrvExpTrans");
					if (records) {
						var newTotal = 0;
						// for each line, get the transaction amount and sum them up
						for (var i = 0; i < records.length; i++) {
							var transAmount = records[i].get("AmountCurr");
							newTotal = newTotal + parseInt(transAmount);
						}
					}
					// set the report's new total
					if (newTotal && newTotal !== parseInt(total)) {
						dataWrapper.set("total", newTotal);
					}
				}
			}
			metadataService.configureEntity("TrvExpTable", { onReconcile: totalEval });
```


