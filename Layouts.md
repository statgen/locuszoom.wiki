> [[API Reference|Home]] ▸ **Layouts**

# Layout

A Layout is a JSON object that is used to describe the composition and behavior of an entire LocusZoom plot *or* a component therein.

Layouts are LocusZoom's "structure", and any subdivision of a LocusZoom plot is therefore described with a layout. For example, a data layer may be described with a layout and that data layer may be included in the layout of its containing panel, which in turn may be included in the layout of its containing plot. Any time a JSON object is used to describe the composition of a piece of a LocusZoom plot, that object is referred to as a layout.

In this documentation the individual elements in a layout are called **directives**. Depending on what the layout will be consumed to create there may be different directives that do different things. For example, supported directives for a data layer may differ from those used for a legend, or from a panel.

Refer to the following pages for specific documentation of supported directives by layout type:

* [[Dashboard layouts|Dashboard#dashboard-layout]]
* [[Data Layer layouts|Data-Layer#data-layer-layout]]
* [[Legend layouts|Legend#legend-layout]]
* [[Plot layouts|Plot#plot-layout]]
* [[Panel layouts|Panel#panel-layout]]

## User-Defined Layouts

Since any layout is just a JSON object it is always possible to build a new layout from scratch. For example, defining a layout for populating a new plot:

```javascript
var layout = {
  width: 100,
  height: 100,
  panels: [
    {
      id: "panel_1",
      /* more panel layout directives here... */
    }
  ]
}
var plot = LocusZoom.populate("#element", datasources, layout);
```

## Built-in Layouts

The LocusZoom library comes with a variety of pre-defined layouts that can serve as completed plug-and-play layouts or as partial layouts to be modified as a jumping-off point.

These are accessed via the `*Layouts*` object.

