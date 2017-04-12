This function is used to get hold of the action instance from the page instance. Once action instance is retrieved, you can use APIs available for action to modify the instance properties. Action instance properties set are reflected in the UI.

#### arguments

* (function) get

    Get function to use to get hold of the action instance from the parent page instance. The function will be passed action name.

#### example

    pageInstance.getAction('Complete').hidden = false;