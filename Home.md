Welcome to the Dynamics365-for-Operations-mobile-FleetManagementSamples wiki!
For general development guidance and architecture overview, see https://ax.help.dynamics.com/en/wiki/mobile-development-handbook/

This wiki is for API level documentation

#Reservation management example files
These files are provided for you to use as development examples.

The [Operations metadata project](#operations-metadata-project) for Reservation Management contains new forms and other assets (which are for the "Fleet Management" mobile) which are necessary to use the Reservation Management mobile workspace.

The [Reservation management mobile workspace metadata file](#mobile-workspace-metadata) must be imported into the Operations instance before any mobile app connecting to that instance can use the mobile workspace.

The [Reservation management business logic file](#business-logic-file) contains many code examples for various capabilities that the mobile app provides.

##Operations metadata project
[Download the file](https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/raw/master/FMMobile.axpp)

After downloading the file, open Visual Studio on your Operations development environment, then click Dynamics 365 > Import Project, and browse for the downloaded project file. Select to overwrite changes upon import and select to create a new solution. After the import is complete, build the solution (or build the Fleet Management model). 

You can verify the import and build was successful by logging into the web client for your development environment and seeing if the new menus for the imported forms appear under the Fleet Management area page.

##Mobile workspace metadata 
[Download the file](https://github.com/Microsoft/Dynamics365-for-Operations-mobile-FleetManagementSamples/raw/master/Reservation%20management.xml)

This is the mobile workspace metadata file. It is exportable/importable file, and a copy of this file is also kept on any AOSs where this mobile workspace has been created or imported.

This file contains many Ids for the pages, actions, controls and data entities that are used in the mobile workspace. Do not modify any of these Ids manually, as these Ids are necessary to correlate the metadata to additional metadata which is stored in the AOS.

This file contains many metadata descriptions for the pages, actions, controls and data entities that are used in the mobile workspace. You can inspect this xml file for debugging purposes to inspect the metadata, but do not manually modify any of the metadata in the file, as the metadata must correspond to the additional metadata that is stored in the AOS.

##Business logic file
[View the file]()

The business logic provides an extensibility layer to the mobile workspace to allow customizing:
* Metadata
* Business data
* Layout and style 
* Offline-first business behaviors