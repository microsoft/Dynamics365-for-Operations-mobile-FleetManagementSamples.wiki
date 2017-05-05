Configuring an entity allows specifying or overriding certain behaviors specific to the entity. 

#### arguments

* (string) an entity name

    The entity in the local store.

* {object} properties

    The property bag containing the properties to set on the entity

#### example

```javascript
metadataService.configureEntity("FMCustomer", { /*properties to set*/ });
```
