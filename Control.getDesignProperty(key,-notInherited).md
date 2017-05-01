Returns a specific design property.
If notInherited is true, returns the property of the control and not the parent.

#### arguments
* key: (string) [[Key of design properties|Design properties]]

#### returns
* (object) [[Design properties|Design properties]]

#### example
```javascript
    var designObject = control.getDesignProperty("label", true);
```