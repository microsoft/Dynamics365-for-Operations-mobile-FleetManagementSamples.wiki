Specifies whether the Action should be visible in the menu on the associated Page, when using the Page's default design.

*arguments*

* (boolean, _default: true_)

    Setting the flag to false will cause the Action to not appear in the menu of the associated Page (if the Page is using it's default design).

*example*

[`metadataService.configureAction('Delete-reservation', { visible: true });`](../blob/master/business_logic/FM.js#L355)
