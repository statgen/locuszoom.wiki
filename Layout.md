> [[Home]] ▸ [[API Reference]] ▸ **Layout**

# Layout

A **layout** is a serializable object that describes every customizable feature of a LocusZoom plot with nested values. It should only ever contain scalar values, arrays, and objects - no functions!

Example:

```javascript
var layout = {
  width: 500,
  height: 500,
  panels: {
    positions: {
      origin: { x: 0, y: 0 },
      width: 500,
      height: 250,
      data_layers: {
         positions:
           type: "scatter",
           ...
         }
      }
    },
    ...
  }
};
```

## Supported Attributes

* **`state`** - *Object*  
  The state contains information describing the current parameters used to query/filter data and current selections and/or customizations by the end user. For more information see [[State]].

* **`width`** - *Number*  
  Discrete width, in pixels, of the LocusZoom plot. Must be non-zero. Subject to being limited by **`min_width`**.  

* **`height`** - *Number*  
  Discrete height, in pixels, of the LocusZoom plot. Must be non-zero. Subject to being limited by **`min_height`**. 

* **`aspect_ratio`** - *Number*  
  Aspect ratio for the LocusZoom plot expressed as the evaluation of the plot's width divided by it's height (e.g. an aspect ratio of 8:5 would be `1.6`). Must be non-zero.  

* **`min_width`** - *Number*  
  Minimum discrete width, in pixels, allowable for the LocusZoom plot. May automatically increase to the greatest **`panels.{$panel_id}.min_width`** for each **`$panel_id`**.  

* **`min_height`** - *Number*  
  Minimum discrete height, in pixels, allowable for the LocusZoom plot. May automatically increase based on **`panels.{$panel_id}.min_height`** and **`panels.{$panel_id}.proportional_height`** for each **`$panel_id`**.  

* **`panel_boundaries`** - *Boolean*  
  Whether or not to show draggable boundary elements between panels when the mouse is over the plot that allow for a user to adjust the heights of panels on an individual basis. Defaults to `true`.  

* **`resizable`** - *String: "manual", "responsive", or null/false*  
  Whether and how a LocusZoom plot can be automatically resized.  
  * `"manual"` - Provide a resize handle in the lower right corner of the plot that can be dragged by the user to resize the plot arbitrarily  
  * `"responsive"` - Attempt to expand the plot to fill 100% of the available width of the containing element at all times. Attach a namespaced `window.resize` event listener to automatically resize the plot as resizing the browser window changes the available width in the containing element. **Note:** apply the class `lz-container-responsive` to the containing element for best results.  
  * `false` / `null` - Do not allow resizing of the plot.  

### Panels

* **`panels`** - *Object*  
  An object describing all Panels in the plot. For more information see [[Panels]].