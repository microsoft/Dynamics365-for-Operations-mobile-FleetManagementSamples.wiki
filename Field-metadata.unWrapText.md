By default text of the page will be wrapped.

For example, E-mail field value is wrapped in below picture

![Wrap Text](https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/blob/master/images/FieldsWrapText.png)

Now you can configure any field values for not having this wrapping behavior by configuring control.
```javascript
metadataService.configureControl(pageNames.CustomerDetails, controlNames.CustomerEmail, { unWrapText: true });
```
![Wrap Text](https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/blob/master/images/FieldsUnWrapText.png)