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

### layout

* **`layout.width`** - *Number*  
  Discrete width, in pixels, of the LocusZoom plot. Subject to being limited by **`layout.min_width`**.  

* **`layout.height`** - *Number*  
  Discrete height, in pixels, of the LocusZoom plot. Subject to being limited by **`layout.min_height`**.  

* **`layout.min_width`** - *Number*  
  Minimum discrete width, in pixels, allowable for the LocusZoom plot. Will automatically increase if the sum of **`layout.panels.{$panel}.min_width`** values for each **`$panel`** is greater.  

* **`layout.min_height`** - *Number*  
  Minimum discrete height, in pixels, allowable for the LocusZoom plot. Will automatically increase if the sum of **`layout.panels.{$panel}.min_height`** values for each **`$panel`** is greater.  


## State Object

...