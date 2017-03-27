Styles the date format in a field control.

Note: if browser does not support `toLocaleString` with options then it will show the entire value. This means that in the case of a birth date, the year could be shown which would be a privacy issue.

For formatting options please visit [Date.prototype](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/prototype).

For Style "DateOnly" visit [Date.prototype.toLocaleDateString()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/toLocaleDateString).

For No style but options visit [Date.prototype.toLocaleString()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/toLocaleString).

For style TimeOnly Options visit [Date.prototype.toLocaleTimeString()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/toLocaleTimeString).

#### arguments

* (string) the extended type

style: _DateOnly, TimeOnly, MonthDate, DateMonth, MonthNameDate_

#### example

```
metadataService.configureControl(pageNames.ReservationDetails, controlNames.ReservationStartDate, { style: 'DateOnly', formatting: { month: 'long', day: 'numeric' }  });
metadataService.configureControl(pageNames.ReservationDetails, controlNames.ReservationEndDate, { style: 'TimeOnly' });
```