Configuring an Action allows specifying or overriding certain behaviors specific to Actions. 

#### arguments

* (string) an Action name

    The Action whose behavior is to be changed.

* {object} properties

    The property bag containing the properties to set on the Action

#### example

```javascript
`metadataService.configureAction('Edit-Reservation', {/// properties to set});`
```