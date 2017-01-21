Binds an unbound control to the same field as another bound control.

*controlType*

any

*arguments*

* (string) a Page or Action name

    The name of the control that is boudn to the desired field.
* (string) a control name

    The name of the unbound control to be bound.
* (string) a control name

    The name of the control bound to the desired field.

*example*

[`metadataService.configureControl('Update-picture', 'FMCustomer_UploadPhoto', { boundField: 'Image' });`](../blob/master/business_logic/FM.js#L333)