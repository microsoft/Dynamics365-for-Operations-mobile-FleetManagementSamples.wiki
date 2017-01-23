#Custom design a workspace landing page
The Workspace landing page's default design behavior is to simply display a list of the Pages contained in the mobile workspace.

Designing the landing Page allows overriding the default behavior with customizations to it's layout and style.

**How**:

In the workspace initialization, use [[configureWorkspace|metadataService.configureWorkspace]] and pass in a [[design object|Design properties]].

#### example

See _[getReservationWorkspaceDesign]((../blob/master/business_logic/FM.js))_ in the Rersvation management business logic.

#Custom design a page
A Page's default design behavior is to layout its controls from top to bottom, each control taking the full width of the Page.

Designing a Page allows overriding the default behavior with customizations to the Page's layout and style.

**How**:

In the workspace initialization, use [[configurePage|metadataService.configurePage]] and pass in a [[design object|Design properties]].

#### example

See _[getReservationDetailsDesign]((../blob/master/business_logic/FM.js))_ in the Rersvation management business logic.