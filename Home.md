# API Reference

## Creating a Plot - Overview

Creating a LocusZoom plot requires two pieces of information:

* [[Data Sources]]
* [[Layout]]

Once defined these values can be passed to the `populate()` method along with a selector to identify a div, like so:

```javascript
var plot = LocusZoom.populate(selector, data_sources, layout); 
```

Note that the return value from the `populate()` method, the **plot**, is saved out to a variable. It is advisable to do this wherever LocusZoom.js is deployed as the plot variable can be used after being populated to do all kinds of things.

