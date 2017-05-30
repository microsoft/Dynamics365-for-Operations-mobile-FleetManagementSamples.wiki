Updates an entity's field value.

#### arguments

* (object) a Action metadata instance 

* (string) a temporary control name
    The developer-specified control name.

* (string) a control name
    The name of the control on the Action that is bound to the field to be updated.

* (function) a handler
    The function to perform the update.

    *function arguments*

    * (object) the entity data context
    * (string) the entity id
    * (object) the entity data after the Action's data as been applied

    *function returns*

    * (any) the value to set on the field