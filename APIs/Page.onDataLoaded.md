Allows specifying custom behavior to execute, with access to the data context that is passed to a Page when the Page is loaded.

*arguments*

* (function) a handler

    The function to execute when the Page data is loaded. The function will be passed an instance of a [pageDataWrapper](#pagedatawrapper).

*example*

[`metadataService.configurePage('Reservation-details', { onDataLoaded: pageEvaluatorFunction });`](../blob/master/business_logic/FM.js#L353)