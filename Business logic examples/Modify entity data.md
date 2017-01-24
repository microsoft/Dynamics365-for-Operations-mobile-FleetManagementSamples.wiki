## Accessing entity data

The dataService provides access to entity data via the [[dataService.getEntityData|dataService.getEntityData]] API. The [[entityDataWrapper|entityDataWrapper]] that is returned from this API can be used to read and write entity data.

## Data read

You can use the [[entityDataWrapper.getPropertyValue|entityDataWrapper.getPropertyValue]] API to access entity data from just about anywhere in your business logic (as long as the requested entity data has been previously loaded and cached). Usually you can use a simple dataWrapper for a Page or Action to read entity data indirectly through the controls values that are bound to the entity properties. However, in cases where the desired entity data is not on the immmediately available Page or Action, using the dataService to read the needed data is suitable. 

## Data write
You can use the entity data modification APIs to read and write business data. All writes to business data via these APIs must occur duing the processing of an Action (i.e. during the [[Action.onSubmit|Action.onSubmit]] event). Any data writes performed by business logic which are not in the processing of an Action will not result in the data being saved properly.

*As a general rule, only use the [[entity property setter|entityDataWrapper.setPropertyValue]] during an Action event like [[Action.onSubmit|Action.onSubmit]].*
