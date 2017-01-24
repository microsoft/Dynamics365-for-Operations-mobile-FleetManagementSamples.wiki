Gets a data wrapper for the specified entity and record context.

#### arguments

* (string) entity name 
    The name of the entity.

* (string) entity record id
    The id representing the context.

#### returns

* (object) an [[entityDataWrapper|entityDataWrapper]]

    An object wrapping for the specified entity context, providing read access.

#### example

`var entityDataWrapper = dataService.getEntityData("MyTable", "00001");`