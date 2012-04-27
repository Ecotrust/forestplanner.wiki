### Murdock UI Notes:
Rather than create a ticket for every little thing we think of, let's keep a running list of UI notes here:

* Test down to 1024 width screens (map overlaps table on small screens). Or do we want to support down to Ipad/Mobile size? Separate CSS for different devices?
* We should probably remove all the property polygons from the DOM when in stand edit mode. 
* We need better error handling/reporting right now any errors just cause the app to go into a broken state 
* refreshing takes you back to initial view, hash urls? 
* Initial view should not say "no stands under mgmt" unless it actually gets a response from the server which indicates that. A better message might be some sort of "Please wait while we look up your stand information..." 
* related: Loading stands has a lag but no 'waiting' message (one might think they lost their stands).
* We need some sort of message/notification system that handles errors.
* Breadcrumbs
* signin and register div id's duplicated on initial screen
* extra closing div?
* Flot.js ?
* When in manage stands, need indication about which property is active
* Need way to "Zoom to Extent" of property within stand mgmt view
