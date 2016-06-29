# LocusZoom API Reference

## Overview

Creating a LocusZoom plot requires two pieces of information:

* [[Data Sources]]
* [[Layout]]

Once defined these values can be passed to the `populate()` method along with a selector to identify a div, like so:

```javascript
var plot = LocusZoom.populate(selector, data_sources, layout); 
```
