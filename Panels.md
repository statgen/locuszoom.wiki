> [Wiki](Home) ▸ [API Reference](API-Reference) ▸ **Panels**

# Panels

The **`panels`** object in a `layout` defines panels, by ID, for the LocusZoom plot. A Panel is a division of the overall plot with its own geometry. Panels can have arbitrarily many [[Data Layers]], and Panels are responsible for rendering axes and any UI elements that apply to all Data Layers contained within.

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

## Supported Attributes

* **`width`** - *Number*  
  Discrete width, in pixels, of the panel. Subject to being limited by **`panel.min_width`**.  

* **`height`** - *Number*  
  Discrete height, in pixels, of the panel. Subject to being limited by **`panel.min_height`**.  

* **`min_width`** - *Number*  
  Minimum discrete width, in pixels, allowable for the panel. Able influence the **`min_width`** value on the parent layout.  

* **`min_height`** - *Number*  
  Minimum discrete height, in pixels, allowable for the panel. Able influence the **`min_height`** value on the parent layout.  

* **`origin`** - *Object*  
  An object that defines where the panel will be positioned in the plot (by the panel's top left corner) expressed as discrete pixel coordinates.  

  * **`origin.x`** - *Number*  
    X-offset, in pixels, for the top-left corner of the panel (relative to the LocusZoom plot).  

  * **`origin.y`** - *Number*  
    Y-offset, in pixels, for the top-left corner of the panel (relative to the LocusZoom plot).  
    **NOTE:** SVG y values go from the top down, so the SVG origin of (0,0) is in the top left corner.  

* **`proportional_width`** - *Number*  
  Width of the panel expressed as a proportion of the available width of the LocusZoom plot. Value should be a number in the range of `0.0` to `1.0`, with `1.0` meaning 100%.  

* **`proportional_height`** - *Number*  
  Height of the panel expressed as a proportion of the available height of the LocusZoom plot. Value should be a number in the range of `0.0` to `1.0`, with `1.0` meaning 100%.  

* **`proportional_origin`** - *Object*  
  An object that defines where the panel will be positioned in the plot (by the panel's top left corner) expressed as proportions of the plot's dimensions.  

  * **`proportional_origin.x`** - *Number*  
    X-offset, as a proportion of the plot's width, for the top-left corner of the panel (for example, 50% would be expressed as `0.5`).  

  * **`proportional_origin.y`** - *Number*  
    Y-offset, as a proportion of the plot's height, for the top-left corner of the panel (for example, 25% would be expressed as `0.25`).  

* **`margin`** - *Object*  
  An object that defines the margins between a panel's boundaries and its content.  

  * **`margin.top`** - *Number*  
    Margin, in pixels, from the top edge of a panel to its content  

  * **`margin.right`** - *Number*  
    Margin, in pixels, from the right edge of a panel to its content  

  * **`margin.bottom`** - *Number*  
    Margin, in pixels, of the bottom edge of a panel to its content  

  * **`margin.left`** - *Number*  
    Margin, in pixels, of the left edge of a panel to its content  

* **`inner_border`** - *String*
  A string denoting the color (hex value, rgb, rgba, hsl, etc.) for a border to be rendered showing the clip area of the data layers for the panel. Any axes that are rendered will effectively represent this border, but for the edges where an axis may not be rendered it may still be preferable to bound the data region with a line. If not defined then the inner border will not be rendered.  

* **`title`** - *String*
  A string denoting the title of the panel. If defined this will appear in large font in the upper left corner of the panel, independent of the panel's margins. Panel titles are rendered as text elements inside the SVG of the plot, so HTML will not be rendered.  

* **`description`** - *String*
  A string denoting a description of the panel. If defined, and if the panel's `controls` parameter is defined and is set to enable `description`, then this value can be visible by way of a button in the controls element for the panel. Panel descriptions are HTML elements positioned over the plot, so arbitrary HTML in a description definition will be rendered. Not defined by default.  

* **`y_index`** - *Number*  
  An integer ranging from `0` to `n-1` denoting the panel's position relative to other `n` panels in a vertical orientation in the plot. If not defined this value will be automatically assigned in the order the panel is added to the plot.  

* **`axes`** - *Object*  
  An object that defines axes for a panel, by axis ID. **Supported axis IDs are *only* `x`, `y1`, and `y2`**.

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

  * **`axes.{x|y1|y2}.label`** - *String*  
    Static label to appear on the axis.  

  * **`axes.{x|y1|y2}.label_function`** - *String*  
    The name of a `LabelFunction` for creating a dynamic label relative to the values in `state`. See [[Label Functions]] for more details. If set this will override any `label` value.  

  * **`axes.{x|y1|y2}.label_offset`** - *Number*  
    Distance, in pixels, to shift the axis label away from its axis. This value is interpreted differently for each axis ID (e.g. for the `x` axis this value shift the label downward, for `y1` it shifts the label to the left, and for `y2` it shifts the label to the right).  

  * **`axes.{x|y1|y2}.tick_format`** - *String*  
    If defined and set to "region" then the values on the axis will be interpreted as region/position values and formatted accordingly.  

  * **`axes.{x|y1|y2}.ticks`** - *Array*  
    An array of discrete ticks to apply to the axis. If not provided then ticks will be automatically generated. The `ticks` array can be a simple list of discrete numbers, like so:  

```javascript
x: { 
  ticks: [ 0, 10, 20, 30, 40 ]
}
```

  Or the `ticks` array can be an array of objects for finer control over how each tick is rendered. For example:  

```javascript
x: { 
  ticks: [ 
    {
      x: 10,
      text: "infectious diseases",
      style: { color: "#FF0000", "text-anchor": "start" },
      transform: "rotate(45)"
    },
    {
      x: 200,
      text: "mental disorders",
      style: { color: "#00DD00", "text-anchor": "start" },
      transform: "rotate(45)"
    },
    ...
  ]
}
```

  Supported values for tick objects:

  * **`axes.{x|y1|y2}.ticks[t].x`** - *Number*  
    X value (in terms of the data set, *not* pixels on the plot) for which the tick should be rendered.  

  * **`axes.{x|y1|y2}.ticks[t].text`** - *String*  
    Text to use the visible label for the tick.  

  * **`axes.{x|y1|y2}.ticks[t].style`** - *Object*  
    Object describing styles for the tick label. Conforms to the [d3 standard style object specification](https://github.com/mbostock/d3/wiki/Selections#style).  

  * **`axes.{x|y1|y2}.ticks[t].transform`** - *String*  
    Transformation string to apply to the tick label. See [SVG transform documentation](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/transform) for supported syntax.  

### Controls

* **`controls`** - *Object*  
  The controls element provides panel-wide information and UI elements in an HTML element that appears at the top right corner of the panel, partially transparent, when the mouse is over the plot. As the mouse hovers over elements within the controls panel they become opaque. The following parameters for the panel controls element are supported:

  * **`controls.description`** - *Boolean*  
    Whether to show a button denoted `?` which, when clicked, will toggle the appearance of an overlay element containing the panel's `description` parameter (rendered as HTML). Defaults to `true`.  

  * **`controls.reposition`** - *Boolean*  
    Whether to show a buttons denoted `▴` and `▾` which, when clicked, will move the panel up or down in terms of its `y_index`. A "move up" button will still be visible but will be automatically disabled if the panel is at the top of the stack, and the same behavior applies to the "move down" button when the panel is at the bottom of the stack. Defaults to `true`.  

  * **`controls.remove`** - *Boolean*  
    Whether to show a button denoted `×` which, when clicked, will remove the panel from the plot. Defaults to `true`.  

### Data Layers

* **`data_layers`** - *Object*  
  An object describing all Data Layers in the Panel. For more information see [[Data Layers]].