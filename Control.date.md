Styles the date format in a field control.

**Note:** if browser does not support `toLocaleString` with options then it will show the entire value.

For formatting options please visit [Date.prototype](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/prototype).

Style "DateOnly" options: [Date.prototype.toLocaleDateString()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/toLocaleDateString).

No style options: [Date.prototype.toLocaleString()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/toLocaleString).

Style TimeOnly options: [Date.prototype.toLocaleTimeString()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/toLocaleTimeString).

#### arguments

* (string) style: "style"
* (list) formatting: { options }

style: _DateOnly, TimeOnly_

formatting: _see links above_

#### example

```
metadataService.configureControl(pageNames.ReservationDetails, controlNames.ReservationStartDate, { style: 'DateOnly', formatting: { month: 'long', day: 'numeric' }  });

result: March 2

metadataService.configureControl(pageNames.ReservationDetails, controlNames.ReservationEndDate, { style: 'TimeOnly' });

result: 12:00:00 AM
```

The image below shows the result of the code above.

![date screenshot](https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/blob/master/images/date.png)