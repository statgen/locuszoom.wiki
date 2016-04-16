> [[Home]] ▸ **API Reference**

# API Reference

## Overview

Creating a LocusZoom plot requires two pieces of information:

* [[Data Sources]]
* [[Layout]]

Once defined these values can be passed to the `populate()` method along with a selector to identify a div, like so:

```javascript
var plot = LocusZoom.populate(selector, data_sources, layout); 
```

If so desired the current `state` of a plot can be defined at initialization. The preferred method for doing this is by defining `state` inside the `layout` that is passed to `populate()` or `populateAll()`.

**DEPRECATED: `state` as a fourth argument**

For backward compatibility LocusZoom's `populate()` and `populateAll()` methods support accepting a `state` object as a fourth argument, like so:

```javascript
var plot = LocusZoom.populate(selector, data_sources, layout, state); 
```

When passed like this, the `state` argument will be merged with any `state` defined in the `layout` and ultimately stored in there. As this behavior is deprecated it **will be removed from LocusZoom at some point in the future**.
