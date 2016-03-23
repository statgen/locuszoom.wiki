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
  Discrete width, in pixels, of the LocusZoom plot. Subject to being limited by **`min_width`**.  

* **`height`** - *Number*  
  Discrete height, in pixels, of the LocusZoom plot. Subject to being limited by **`min_height`**.  

* **`min_width`** - *Number*  
  Minimum discrete width, in pixels, allowable for the LocusZoom plot. Will automatically increase if the sum of **`panels.{$panel_id}.min_width`** for each **`$panel_id`** is greater.  

* **`min_height`** - *Number*  
  Minimum discrete height, in pixels, allowable for the LocusZoom plot. Will automatically increase if the sum of **`panels.{$panel_id}.min_height`** for each **`$panel_id`** is greater.  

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
  An object that defines where the panel will be positioned in the plot (by the panel's top left corner)  

  * **`panel.origin.x`** - *Number*  
    X-offset, in pixels, for the top-left corner of the panel (relative to the LocusZoom plot).  

  * **`panel.origin.y`** - *Number*  
    Y-offset, in pixels, for the top-left corner of the panel (relative to the LocusZoom plot).  
    **NOTE:** SVG y values go from the top down, so the SVG origin of (0,0) is in the top left corner.  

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
  ...  

## State Object

...