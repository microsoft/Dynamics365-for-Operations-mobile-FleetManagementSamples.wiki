Returns a specific design property.

#### arguments
* key: (string) [[Key of design properties|Design properties]]
* notInherited: (boolean) If notInherited is true, returns the property of the control and not the parent.

#### returns
* (object) [[Design properties|Design properties]]

#### example
```javascript
    var designObject = control.getDesignProperty("label", true);
```