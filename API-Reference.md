# LocusZoom (singleton)

* locuszoom.addInstanceToDivById - create a new locuszoom Instance inside an existing `<div>` by its ID
* locuszoom.createCORSPromise - create Cross Origin Resource Sharing safe requests as promises
* locuszoom.positionIntToString - convert an integer position to a string (e.g. 23423456 => "23.42" (Mb))
* locuszoom.positionStringToInt - convert a string position to an integer (e.g. "5.8 Mb" => 58000000)
* locuszoom.parsePositionQuery - parse a region query (e.g. chr:start-end) into an object
* locuszoom.populate - create a new locuszoom Instance inside the first/only element in a given d3 selection
* locuszoom.populateAll - create a new locuszoom Instance inside each element in a given d3 selection
* locuszoom.prettyTicks - javascript implementation of the R pretty() function; get "pretty" ticks for a given range
* locuszoom.version - string value for current version number (e.g. "0.2")