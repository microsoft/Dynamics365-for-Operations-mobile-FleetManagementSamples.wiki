[[Home|Home]]

# metadataService

* [[findControl|metadataService.findControl]]
* [[findPage|metadataService.findPage]]
* [[findTask|metadataService.findTask]]

### [[configureWorkspace|metadataService.configureWorkspace]]
* [[Workspace page name|$workspace]]
* [[the design property|Design properties]]

### [[configureControl|metadataService.configureControl]]
* [[Mandatory|configureControl.mandatory]]
* [[boundField|Control.boundField]]    
* [[hidden|configureControl.hidden]]
* [[extType|Control.extType]]
* [[date|Control.date]]
* [[Barcode scanner|Barcode-scanner]]

### [[configurePage|metadataService.configurePage]]
* [[design|configurePage.design]]
* [[the design property|Design properties]]
* [[onDataLoaded|Page.onDataLoaded]]

### [[configureAction|metadataService.configureAction]]   
* [[sourcePage|Action.sourcePage]]
* [[isIdempotent|Action.isIdempotent]]
* [[visible|Action.visible]]
* [[onComplete|Action.onComplete]]
* [[onSubmit|Action.onSubmit]]   

### [[configureEntity|metadataService.configureEntity]]
* [[onReconcile|Entity.onReconcile]]

### [[configureLookup|metadataService.configureLookup]]

### navigation
* [[hideNavigation|metadataService.hideNavigation]]  
* [[addLink|metadataService.addLink]]
***

# dataService
* [[getEntityData|dataService.getEntityData]]
* [[setFieldUpdater|dataService.setFieldUpdater]]

### [[Entity Data wrapper|entityDataWrapper]]
* [[getPropertyValue|entityDataWrapper.getPropertyValue]]

### [[Data wrapper|dataWrapper]]
* [[getControlValue|dataWrapper.getControlValue]]
* [[setControlValue|dataWrapper.setControlValue]]

### [[Reconciliation data wrapper|reconciliationDataWrapper]]
* [[get|reconciliationDataWrapper.get]]
* [[set|reconciliationDataWrapper.set]]
* [[expand|reconciliationDataWrapper.expand]]
* [[getState|reconciliationDataWrapper.getState]]

***

# Page

#### [[Base|page-Class]] 
* [[getAction|page.getAction]]
* [[getControl|page.getControl]]

# Control  

#### metadata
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

#### [[List|list-class]]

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
