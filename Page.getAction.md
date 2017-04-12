This function is used to get hold of the corresponding control instance of an action, from the parent page instance. Control instance APIs can be used to change properties of the action, which are reflected immediately in the UI.
#### arguments

* (function) get

    Get function to use to get hold of the corresponding control instance of an action, from the parent page. The function will be passed action name.

#### example

    var actionControl = pageInstance.getAction('Complete');
    actionControl.setHidden(true);