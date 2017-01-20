#Metadata
Mobile workspace metadata consists of the following customizable/configurable artifact, each exposes their own distinct APIs.

For brevity, we will refer to the mobile workspace metadata simply as _workspace_.

**Common business logic scenarios by artifact type**
* [Workspace landing page](#landing-page)
* [Pages](#pages)
* [Actions](#actions)
* [Controls](#controls)

***

## Landing page
The landing page's default behavior is to simply display a list of the Pages contained in the mobile workspace.

### Design the Landing page 
Designing the landing page allows customizing it's layout and style.

Call [configureWorkspace](API-reference#configureWorkspace) and pass in a [design](API-reference#design)

[_See code example_](../blob/master/business_logic/FM.js#L310)


## Pages
### Hide a Page 
Hiding a Page means that it will not appear on the default landing page. 

[hideNavigation](API-reference#hideNavigation)

### Design a Page

## Actions
## Controls

***
#Business data
***
#Offline-first business behaviors
***
#Layout and style
##design