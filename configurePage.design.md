#Custom design a page
A Page's default design behavior is to layout its controls from top to bottom, each control taking the full width of the Page.

Designing a Page allows overriding the default behavior with customization to the Page's layout and style.

**How**:

In the workspace initialization, use [[configurePage|metadataService.configurePage]] and pass in a [[design object|Design properties]].

#### example

See _[getReservationDetailsDesign]((../blob/master/business_logic/FM.js))_ in the Rersvation management business logic.