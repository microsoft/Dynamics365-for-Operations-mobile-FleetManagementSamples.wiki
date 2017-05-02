[[Home|Home]]

# metadataService
* [[addLink|metadataService.addLink]]
* [[configureAction|metadataService.configureAction]]        
* [[configureControl|metadataService.configureControl]]
* [[configureEntity|metadataService.configureEntity]]
* [[configureLookup|metadataService.configureLookup]]
* [[configurePage|metadataService.configurePage]]
* [[configureWorkspace|metadataService.configureWorkspace]]
* [[findControl|metadataService.findControl]]
* [[findPage|metadataService.findPage]]
* [[findTask|metadataService.findTask]]
* [[hideNavigation|metadataService.hideNavigation]]  

***

# dataService
* [[getEntityData|dataService.getEntityData]]
* [[setFieldUpdater|dataService.setFieldUpdater]]

# [[Entity Data wrapper|entityDataWrapper]]
* [[getPropertyValue|entityDataWrapper.getPropertyValue]]

# [[Data wrapper|dataWrapper]]
* [[getControlValue|dataWrapper.getControlValue]]
* [[setControlValue|dataWrapper.setControlValue]]

# [[Reconciliation data wrapper|reconciliationDataWrapper]]
* [[get|reconciliationDataWrapper.get]]
* [[set|reconciliationDataWrapper.set]]
* [[expand|reconciliationDataWrapper.expand]]
* [[getState|reconciliationDataWrapper.getState]]

***

# Workspace
* [[Workspace page name|$workspace]]
#### metadata
* [[the design property|Design properties]]

# Action
#### metadata
* [[sourcePage|Action.sourcePage]]
* [[isIdempotent|Action.isIdempotent]]
* [[visible|Action.visible]]
* [[onComplete|Action.onComplete]]

# Task Validation
* [[Mandatory|Task Validation Mandatory]]

# Page 
#### metadata
* [[the design property|Design properties]]
* [[onDataLoaded|Page.onDataLoaded]]

#### [[Base|page-Class]] 
* [[getAction|page.getAction]]
* [[getControl|page.getControl]]

# Control  

#### metadata
* Any
    * [[boundField|Control.boundField]]    
    * [[hidden|Control.hidden]]
    * [[extType|Control.extType]]
    * [[date|Control.date]]
* Image
    * [[height|Image.height]]
    * [[width|Image.width]]
    * [[imageStyle|Image.imageStyle]]
* [[Navigation|Navigation]]
    * [[label|Navigation.label]]
    * [[style|Navigation.style]]
    * [[showCount|Navigation.showCount]]
    * [[icon|Navigation.icon]]
    * [[background|Navigation.background]]
    * [[target|Navigation.target]]
    * [[iconSize|Navigtion.iconSize]]
* [[Part|Part]]


#### [[Base|control-class]]
* Properties
    * [[hidden|control.hidden]]
* Methods
    * [[isEditable|control.isEditable]]
    * [[applyDesign|control.applyDesign]]
    * [[getDesign|control.getDesign]]

#### [[Field|field-class]]
* Properties
    * [[unWrapText|Field metadata.unWrapText]]
* Methods
    * [[getEditableValue|field.getEditableValue]]

#### [[Generic Value|genericValue-class]]

#### [[List|list-class]]

#### [[PageLink|pageLink-class]]
***

# [[Design properties|Design properties]]
* generic
    * [[padding|generic.padding]]
    * [[color|generic.color]]
    * [[fontSize|generic.fontSize]]
    * [[fontWeight|generic.fontWeight]]
    * [[labelPosition|generic.labelPosition]]
    * [[border|generic.border]]
* generic container
    * [[allowScroll|container.allowScroll]]
    * [[background|container.background]]
    * [[itemBorder|container.itemBorder]]
    * [[items|container.items]]
* list container
    * [[hideArrow|list-container.hideArrow]]
* Navigation
    * [[hideArrow|Navigation hideArrow]]
* flex container
    * [[flexFlow|flex-container.flexFlow]]
    * [[alignItems|flex-container.alignItems]]
    * [[justifyItems|flex-container.justifyItems]]
* items
    * [[flexSize|item.flexSize]]
* reference control
    * [[name|control-reference.name]]
* new control
    * [[type|new-control.type]]

* Misc
    *[[navigationOverride|navigationOverride]]
