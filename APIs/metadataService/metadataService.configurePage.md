Configuring a Page allows specifying or overriding certain behaviors specific to the Page. 

For configuring work space page, $workspace should be used as page name.

#### arguments

* (string) a Page name

    The Page that contains the control.

* {object} properties

    The property bag containing the properties to set on the Page

#### example

```javascript
metadataService.configurePage('Reservation-details', { /*properties to set*/ });
```

For configuring workspace page

```javascript
metadataService.configurePage('$workspace', { /*properties to set*/ });
```