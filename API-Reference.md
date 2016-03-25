> [[Home]] ▸ **API Reference**

# API Reference

## Overview

Creating a LocusZoom plot requires at most three pieces of information:

* [Data Sources](#data-sources-object)
* [Layout](#layout-object)
* [State](#state-object)

Once defined these values can be passed to the `populate()` method along with a selector to identify a div, like so:

```javascript
var plot = LocusZoom.populate(selector, data_sources, layout, state); 
```

## Data Sources Object

...

## Layout Object

A **layout** is a serializable object that describes every customizable feature of a LocusZoom plot with nested values.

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
    genes: {
      ...
    }
  }
};
```

### `layout`

* **`width`** - *Number*  
  Discrete width, in pixels, of the LocusZoom plot. Must be non-zero. Subject to being limited by **`min_width`**.  

* **`height`** - *Number*  
  Discrete height, in pixels, of the LocusZoom plot. Must be non-zero. Subject to being limited by **`min_height`**. 

* **`aspect_ratio`** - *Number*  
  Aspect ratio for the LocusZoom plot expressed as the evaluation of the plot's width divided by it's height (e.g. an aspect ratio of 8:5 would be `1.6`). Must be non-zero.  

* **`min_width`** - *Number*  
  Minimum discrete width, in pixels, allowable for the LocusZoom plot. Will automatically increase if the sum of **`panels.{$panel_id}.min_width`** for each **`$panel_id`** is greater.  

* **`min_height`** - *Number*  
  Minimum discrete height, in pixels, allowable for the LocusZoom plot. Will automatically increase if the sum of **`panels.{$panel_id}.min_height`** for each **`$panel_id`** is greater.  

* **`resizable`** - *String: "manual", "responsive", or null/false*  
  Whether and how a LocusZoom plot can be automatically resized.  
  * `"manual"` - Provide a resize handle in the lower right corner of the plot that can be dragged by the user to resize the plot arbitrarily  
  * `"responsive"` - Attempt to expand the plot to fill 100% of the available width of the containing element at all times. Attach a namespaced `window.resize` event listener to automatically resize the plot as resizing the browser window changes the available width in the containing element. **Note:** apply the class `lz-container-responsive` to the containing element for best results.  
  * `false` / `null` - Do not allow resizing of the plot.  

### `layout.panels`

The **`panels`** object defines panels, by ID, for the LocusZoom plot. A Panel is a division of the overall plot with its own geometry. Panels can have arbitrarily many Data Layers, and Panels are responsible for rendering axes.

Example:

```javascript
var layout = {
  panels:
    panel_1: { ... },
    panel_2: { ... },
    ...
  }
}
```

### `layout.panels :: panel`

* **`panel.width`** - *Number*  
  Discrete width, in pixels, of the panel. Subject to being limited by **`panel.min_width`**.  

* **`panel.height`** - *Number*  
  Discrete height, in pixels, of the panel. Subject to being limited by **`panel.min_height`**.  

* **`panel.min_width`** - *Number*  
  Minimum discrete width, in pixels, allowable for the panel. Able influence the **`min_width`** value on the parent layout.  

* **`panel.min_height`** - *Number*  
  Minimum discrete height, in pixels, allowable for the panel. Able influence the **`min_height`** value on the parent layout.  

* **`panel.proportional_width`** - *Number*  
  Width of the panel expressed as a proportion of the available width of the LocusZoom plot. Value should be a number in the range of `0.0` to `1.0`, with `1.0` meaning 100%.  

* **`panel.proportional_height`** - *Number*  
  Height of the panel expressed as a proportion of the available height of the LocusZoom plot. Value should be a number in the range of `0.0` to `1.0`, with `1.0` meaning 100%.  

* **`panel.origin`** - *Object*  
  An object that defines where the panel will be positioned in the plot (by the panel's top left corner) expressed as discrete pixel coordinates.  

  * **`panel.origin.x`** - *Number*  
    X-offset, in pixels, for the top-left corner of the panel (relative to the LocusZoom plot).  

  * **`panel.origin.y`** - *Number*  
    Y-offset, in pixels, for the top-left corner of the panel (relative to the LocusZoom plot).  
    **NOTE:** SVG y values go from the top down, so the SVG origin of (0,0) is in the top left corner.  

* **`panel.proportional_origin`** - *Object*  
  An object that defines where the panel will be positioned in the plot (by the panel's top left corner) expressed as proportions of the plot's dimensions.  

  * **`panel.proportional_origin.x`** - *Number*  
    X-offset, as a proportion of the plot's width, for the top-left corner of the panel (for example, 50% would be expressed as `0.5`).  

  * **`panel.proportional_origin.y`** - *Number*  
    Y-offset, as a proportion of the plot's height, for the top-left corner of the panel (for example, 25% would be expressed as `0.25`).  

* **`panel.margin`** - *Object*  
  An object that defines the margins between a panel's boundaries and its content.  

  * **`panel.margin.top`** - *Number*  
    Margin, in pixels, from the top edge of a panel to its content  

  * **`panel.margin.right`** - *Number*  
    Margin, in pixels, from the right edge of a panel to its content  

  * **`panel.margin.bottom`** - *Number*  
    Margin, in pixels, of the bottom edge of a panel to its content  

  * **`panel.margin.left`** - *Number*  
    Margin, in pixels, of the left edge of a panel to its content  

### `layout.panels :: panel.axes`

The **`axes`** object defines axes for a panel, by ID. **Valid IDs are *only* `x`, `y1`, and `y2`**.

Example:

```javascript
panel {
  axes:
    x: { ... },
    y1: { ... },
    y2: { ... }
  }
}
```

### `layout.panels :: panel.axes :: axis`

* **`axis.label`** - *String*  
  Label to appear on the axis.  

* **`axis.label_function`** - *String*  
  The name of a `LabelFunction` for creating a dynamic label relative to the values in `state`. See [[Label Functions]] for more details.  

### `layout.panels :: panel.data_layers`

The **`data_layers`** object defines Data Layers a panel, by ID. A Data Layer is a representation of data from a single Data Source.

Example:

```javascript
panel {
  data_layers:
    positions: { ... },
    genes: { ... },
    ...
  }
}
```

### `layout.panels :: panel.data_layers :: data_layer`

* **`data_layer.type`** - *String*  
  The name of a defined `DataLayer` class. See [[Data Layers]] for more details.  

* **`data_layer.fields`** - *Array*  
  An array of strings that map to valid fields in the [Data Sources Object](#data-sources-object).  These values will be processed during every request for data so that every data object stored in the Data Layer has each of these values as a named property.  

* **`data_layer.(x|y)_axis`** - *Object*  
  An object that attaches a data field to an axis and sets limits on the range of the data displayed.  

  For a panel with axes, both axes (**`data_layer.x_axis`** and **`data_layer.y_axis`**) should be defined as objects with at least a field defined on each for a data layer to render properly.  Not all panels and data layers have axes in the traditional sense. If a panel / data layer does not define an **`x_axis`**, for example, then the x_axis (shown or not) is assumed to be genetic position and the range of the axis shown assumed to be bounded by the **`start`** and **`end`** values defined in the [State Object](#state-object).  

  * **`data_layer.(x|y)_axis.field`** - *String*  
    Name of the field to map to the axis. The field name used here should also be present in **`data_layer.fields`**.  

  * **`data_layer.(x|y)_axis.floor`** - *Number*  
    Discrete minimum value for data points on the axis. By default the lower limit on the axis will be the lower limit of the extent of the data set mapped to the axis. This value can override that automatic limit by forcing a specific minimum value.  

  * **`data_layer.(x|y)_axis.ceiling`** - *Number*  
    Discrete maximum value for data points on the axis. By default the upper limit on the axis will be the upper limit of the extent of the data set mapped to the axis. This value can override that automatic limit by forcing a specific maximum value.  

  * **`data_layer.(x|y)_axis.lower_buffer`** - *Number*  
    Discrete maximum value for data points on the axis. By default the upper limit on the axis will be the upper limit of the extent of the data set mapped to the axis. This value can override that automatic limit by forcing a specific maximum value.  

  * **`data_layer.y_axis.axis`** - *Number: 1 or 2*  
    Number signifying which of the two available y axes to bind this data layer. **Only values `1` (left y-axis) and `2` (right y-axis) are valid.** If not set, or set to any value other than `1` or `2`, this value will default to `1`.  


## State Object

...