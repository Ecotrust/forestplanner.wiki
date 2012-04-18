### Murdock UI Notes:
Rather than create a ticket for every little thing we think of, let's keep a running list of UI notes here:

* Test down to 1024 width screens (map overlaps table on small screens). Or do we want to support down to Ipad/Mobile size? Separate CSS for different devices?
* We should probably remove all the property polygons from the DOM when in stand edit mode. 
* We need better error handling/reporting right now any errors just cause the app to go into a broken state 
* refreshing takes you back to initial view 
* Initial view should not say "no stands under mgmt" unless it actually gets a response from the server which indicates that. A better message might be some sort of "Please wait while we look up your stand information..." 
* related: Loading stands has a lag but no 'waiting' message (one might think they lost their stands).
* We need some sort of message/notification system that handles errors.
* Round slope, aspect, etc and provide units. Can we make the rounding fault tolerant in case of nulls?
* Selection/Editing on stands similar to geo/tabular properties selection. 
* Selection of polygon should change zoom level (if necessary) as well as recenter.
* Breadcrumbs
* Bookmarkable urls?
* Wonder if there is a way to disable smooth panning and animations by default but let users turn them on.
* signin and register div id's duplicated on initial screen
* extra closing div?
* Think about minifying JS - COMPRESS_JS and COMPRESS_CSS
* Flot.js ?
* Not necessarily a UI issue but we need to validate geometries and kick back a validation error. We may want to rely on manipulators here. (**create ticket for this!**)