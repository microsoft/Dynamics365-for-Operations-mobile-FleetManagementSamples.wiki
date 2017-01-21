#Common business logic scenarios by artifact type#
* [Workspace](#workspace)
* [Pages](#pages)
* [Actions](#actions)
* [Controls](#controls)

_For brevity, we frequently refer to **mobile workspace** simply as **workspace** throughout this wiki._
***

## Workspace
### Design the landing page 
    The Workspace landing page's default behavior is to simply display a list of the Pages contained in the mobile workspace.

    Designing the landing page allows overriding the default behavior with customizations to it's layout and style.

    **How**:

    In the workspace initialization, use [configureWorkspace](API-reference#configureWorkspace) and pass in a [design](API-reference#design)

    [_See code example_](../blob/master/business_logic/FM.js#L310)


## Pages
### Add a Navigation control (link) to another Page or Action

    The Navigation control allows a user to navigate from a Page to another Page or Action. The data context of the source Page is also available to the target Page or Action.

    **How**:

    In the workspace initialization, use [addLink](API-reference#addlink).

### Hide a Page 
    Hiding a Page means that it will not appear on the default landing page. 

    **How**:

    In the workspace initialization, use [hideNavigation](API-reference#hideNavigation).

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