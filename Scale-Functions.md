> [[API Reference|Home]] ▸ **Scale Functions**

# Scale Functions

A Scale Function can be thought of as a modifier to a layout directive that adds extra logic to how a piece of data can be resolved to a value.

For a clear example, consider the classic association p-values plot:

![Traditional LocusZoom association data panel](http://statgen.github.io/locuszoom/wiki_images/locuszoom_panel_association.png)

The layout for the association data layer needs to specify shapes, colors, and sizes for all points on the scatter plot. Scale Functions are what allows LocusZoom layouts to express how to vary values like those depending on the data for each given point, as shown in this corresponding snippet of the layout behind the image above:

```javascript
{
  "type": "scatter",
  "point_shape": {
    "scale_function": "if",
    "field": "ld:isrefvar",
    "parameters": {
      "field_value": 1,
      "then": "diamond",
      "else": "circle"
    }
  },
  "point_size": {
    "scale_function": "if",
    "field": "ld:isrefvar",
    "parameters": {
      "field_value": 1,
      "then": 80,
      "else": 40
    }
  },
  "color": [
    {
      "scale_function": "if",
      "field": "ld:isrefvar",
      "parameters": {
        "field_value": 1,
        "then":
        "#9632b8"
      }
    },
    {
      "scale_function": "numerical_bin",
      "field": "ld:state",
      "parameters": {
        "breaks": [0,0.2,0.4,0.6,0.8],
        "values": ["#357ebd","#46b8da","#5cb85c","#eea236","#d43f3a"]
      }
    }
    "#B8B8B8"
  ],
  ...
```

As defined above:

* The `point_shape` directive uses the `if` scale function to evaluate the value of `ld:isrefvar` for each element in the data layer, resolving to `"diamond"` if `ld:isrefvar` is `1`, otherwise resolving to `"circle"`.  

* The `point_size` directive uses the `if` scale function to evaluate the value of `ld:isrefvar` for each element in the data layer, resolving to `80` if `ld:isrefvar` is `1`, otherwise resolving to `40`.  

* The `color` directive uses two scale functions *and* a scalar value *in order*: first evaluating `if` the value of `ld:isrefvar` is `1` and then resolving to `"#9632b8"` (purple). If not resolved it proceeds to the next scale function of `numerical_bin` to evaluate the value of `ld_state` for the element, resolving to a color mapping to breakpoints if the value is numeric. Otherwise, if none of the scale functions have resolved to a value, the scalar value of `"#B8B8B8"` (grey) is used as the color for the element.

These definitions for the shape, size, and color of elements on the plot allow for rendering the LD reference variant as a larger purple diamond and appropriately coloring all other elements (rendered as smaller circles) based on their numeric LD value (or grey if no LD value is present).

Any time the documentation for a layout directive denotes that parameter as *Scalable* that means arbitrarily many Scale Functions may be used to create logic that operates on a field value as shown here.

## Built-in Scale Functions

LocusZoom.js provides the following scale functions as a part of the core library:

### if

### numerical_bin

### categorical_bin

### interpolate

## Chaining Scale Functions

As shown in the example above for color Scale Functions may be defined as an array of objects that operate on data in a specific order. The layout interpreter will interpret a `null` value returned from a scale function as a cue to advance to the next scale function in the layout, if there is one. As such, order is important. However scale functions appearing in the same chain are all atomic and do not have to operate on the same data field(s).

A value may appear at the end of a list of scale functions as a "default" value if all the scale functions return null, as also shown in the example above for color.

## Defining custom Scale Functions

Scale Functions are kept and accessed through a singleton at `LocusZoom.ScaleFunctions`. Custom scale functions can be added as needed like so:

```javascript
LocusZoom.ScaleFunctions.add("function_name", function(parameters, input){
    /* process parameters and input to return a value */
});
```

When executing a scale function LocusZoom passes the parameters directly from the layout where the scale function is invoked and the input is passed as the value of the field defined in the layout for the given element. If a custom scale function cannot resolve a value and should defer to the next scale function or default value it should return `null`.