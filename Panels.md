> [Wiki](Home) ▸ [API Reference](API_Reference) ▸ **Panels**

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
    Label to appear on the axis.  

  * **`axes.{x|y1|y2}.label_function`** - *String*  
    The name of a `LabelFunction` for creating a dynamic label relative to the values in `state`. See [[Label Functions]] for more details.  
