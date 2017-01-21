If set to true, specifies that multiple completions of this Action with the same entity context should be merged into a single transaction on that entity context (instead of multiple sequential transactions). This behavior will usually apply during offline scenarios when an Action used to edit an entity context has been completed multiple times. During connected scenarios there is no opportunity/time for the user to repeat the Action since the first completed Action is usually sent to the server immediately.

*arguments*

* (boolean, _default: false_) the flag

    Setting the flag to true will merge multiple completions of the same Action with the same entity context into a single transaction, when possible.

*example*

[`metadataService.configureAction('Edit-Reservation', {isIdempotent: true});`](../blob/master/business_logic/FM.js#L326)
