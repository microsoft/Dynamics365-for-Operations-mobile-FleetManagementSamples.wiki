The Workspace landing page's default design behavior is to simply display a list of the Pages contained in the mobile workspace.

Designing the landing Page allows overriding the default behavior with customizations to it's layout and style.

In the workspace initialization, use [[configureWorkspace|metadataService.configureWorkspace]] and pass in a [[design object|Design properties]].

#### example

     metadataService.configureWorkspace({design: handlers.getReservationWorkspaceDesign()});

