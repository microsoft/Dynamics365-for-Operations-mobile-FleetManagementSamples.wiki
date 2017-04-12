This function is used to get hold of the control instance from the page instance. Once control instance is available, you can use control instance APIs to modify the instance properties. control instance properties set are reflected in the UI.

#### arguments

* (function) get

    Get function to use to get hold of the contron instance from the parent page instance. The function will be passed action name.

#### example

    pageInstance.getControl('Complete').hidden = false;