> [Wiki](Home) ▸ [API Reference](API_Reference) ▸ **Data Layers**

# Data Layers

The **`data_layers`** object, defined for a given [[Panel|Panels]], defines Data Layers for that panel by ID. A Data Layer is a representation of data from a single Data Source.

Example:

```javascript
panel_id: {
  data_layers:
    data_layer_id: {
      ...
    },
    ...
  }
}
```

## Supported Attributes - All Data Layers

* **`type`** - *String*  
  The name of a defined `DataLayer` class. LocusZoom Core comes pre-supplied with several types of Data Layers already defined and provides an API to create custom Data Layers as needed. See [Data Layer Types](#data-layer-types) for more details.  

* **`data_layer.fields`** - *Array*  
  An array of strings that map to valid fields in the [[Data Sources]].  These values will be processed during every request for data so that every data object stored in the Data Layer has each of these values as a named property.  

* **`data_layer.(x|y)_axis`** - *Object*  
  An object that attaches a data field to an axis and sets limits on the range of the data displayed.  

  For a panel with axes, both axes (**`data_layer.x_axis`** and **`data_layer.y_axis`**) should be defined as objects with at least a field defined on each for a data layer to render properly.  Not all panels and data layers have axes in the traditional sense. If a panel / data layer does not define an **`x_axis`**, for example, then the x_axis (shown or not) is assumed to be genetic position and the range of the axis shown assumed to be bounded by the **`start`** and **`end`** values defined in the [[State]].  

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

## Data Layer Types

LocusZoom has the following Data Layer types defined in the core:

* [Genes](#genes)
* [Scatter](#scatter)

### Genes

The **`genes`** Data Layer type implements a visualization of gene/transcript/exon information. It implements a custom tooltip rendering function to position tooltips (if defined) above or below genes depending on where there is available space (relative to the panel).

#### Supported Attributes

* **`label_font_size`** - *Number*  
  Defaults to `12`.  

* **`label_exon_spacing`** - *Number*  
  Defaults to `4`.  

* **`exon_height`** - *Number*  
  Defaults to `16`.  

* **`bounding_box_padding`** - *Number*  
  Defaults to `6`.  

* **`track_vertical_spacing`** - *Number*  
  Defaults to `10`.  

* **`selectable`** - *Boolean*  
  Whether genes can be selected. If true will attach onClick handlers to each rendered gene to highlight when clicked and make tooltip display permanent (until clicked again to deselect). Defaults to `true`.  

### Scatter

The **`scatter`** Data Layer type implements a standard scatter plot. It implements a custom tooltip rendering function to position tooltips (if defined) to the left or right of points depending on where there is available space (relative to the panel).

#### Supported Attributes

...

## Defining Custom Data Layers

...