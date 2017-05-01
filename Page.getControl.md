Gets control instance for the specified control name, from the page instance.

#### arguments

* (string) control name 
    
   The name of the control.

#### returns

* (object) a [[Control Class|Control-Class]]

    An instance of control in UI.

#### example

    var chargeTypeControl = pageInstance.getAction('FMRentalCharge_ChargeType');

For getting control which is launced inside a Part control, first the Part control has to be found. Part should have a page instance hosted inside it. So we should get the page instance and then do get control on that page instance.

If the Part control is added from design, then while adding we have to provide a unique name for the Part control. This name will be used for finding the part control.

Example:

Adding Part control from design:
                                type: 'Part',
                                name: '$PartTeamMemberGrid',
                                // Filter the workspace to the team reporting to the current worker reference.
                                target: pageNames.DirectReports.PageName,
                                filterLocalOnly: false,
                                filterContext: metadataService.getFilterExpression(
                                    pageNames.DirectReports.PageName,
                                    pageNames.DirectReports.ControlNames.TeamMemberGrid.GridName,
                                    pageNames.DirectReports.ControlNames.TeamMemberGrid.GridControls.ManagerRecId, 'Is', currentWorkerDataContract.currentWorkerReferenceValue),
                               
Then below code finds control inside a Part:

        onDataLoadedMyTeamWorkspace: function (pageInstance, dataWrapper) {
            let part = pageInstance.getControl('$PartTeamMemberGrid');
            let teamMemberGrid;
            if (part.metadata().Type === 'Part') {
                let page = part.getChildren();
                if (page) {
                    teamMemberGrid = page.getControl(pageNames.DirectReports.ControlNames.TeamMemberGrid.GridName);
               }
            }
        },

