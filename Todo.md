To get a list of all `TODO` tags in the codebase:

```
 git grep -n "TODO" \
 | grep -v "initial_data.json" | grep -v "OpenLayers.js" \
 | grep -v jqplot | grep -v support | grep -v qunit.js
```