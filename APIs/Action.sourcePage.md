If set, the specified Page's data is used to pre-populate fields on the Action. For an Action field to pre-populate it must share a binding with a field on the Page (i.e. same Entity, same Entity field).

*arguments*

* (string) a Page name

    The Page containing the data to be used for pre-population.

*example*
[`metadataService.configureAction('Edit-Reservation', {sourcePage: 'Reservation-details'});`](../blob/master/business_logic/FM.js#L326)