> [[API Reference|Home]] ▸ **Dashboard**

# Dashboard

A Dashboard is an HTML element used for presenting arbitrary user interface components. Dashboards are anchored to either the entire [[Plot]] or to individual [[Panels|Panel]].

## Dashboard Methods

Once a dashboard is created on a plot or panel it can be accessed by the attribute named `dashboard` and has the following methods:

* **`dashboard.show()`**  
  Make the dashboard appear. If it doesn't exist yet create it, including creating/positioning all components within, and make sure it is set to be visible.  

*other methods to be documented*

## Dashboard Layout

A dashboard's **layout** is a serializable object that describes general settings and individual components for the dashboard. For example:

```javascript
dashboard: {
  components: [
    {
      type: "title",
      title: "LocusZoom",
      position: "left"
    }
  ]
}
```

### Supported Layout Directives

* **`components`** - *Array*  
  Array of [[Component layout objects|Dashboard#dashboard-component-types]].

### Default Dashboard Component Layout Directives

All components are defined with their own layout objects (examples below). Many components support different layout directives to do different things. However, there are some component layout directives that may apply broadly to many components:

* **`position`** - *String*  
  Whether to float the component left or right. Can be `"left"` or `"right"`. Defaults to `"left"`.

* **`color`** - *String*  
  Color scheme for the component. Applies to buttons and menus. Possible values are `"gray"`, `"red"`, `"orange"`, `"yellow"`, `"green"`, `"blue"`, and `"purple"`. Defaults to `"gray"`.

### Dashboard Component Types

LocusZoom has the following Dashboard Components pre-defined:

* [Title](#title)
* [Dimensions](#dimensions)
* [Region Scale](#region_scale)
* [Download](#download)
* [Menu](#menu)
* [Covariates Model](#covariates_model)

#### Title

Renders arbitrary text with title formatting. Example:

```javascript
{
  type: "title",
  title: "LocusZoom",
  position: "left"
}
```

##### Title - Additional Layout Directives

* **`title`** - *String*  
  Text to render.  

#### Dimensions

Renders text to display the current dimensions of the plot that automatically updates as plot dimensions change. Example:

```javascript
{
  type: "dimensions",
  position: "left"
}
```

##### Dimensions - Additional Layout Directives

*none*

#### Region Scale

Renders text to display the current scale of the genome region displayed as defined by the difference between `state.start` and `state.end`. Example:

```javascript
{
  type: "region_scale",
  position: "left"
}
```

##### Region Scale - Additional Layout Directives

*none*

#### Download

Renders a button to allow for downloading the current plot as an SVG image. Example:

```javascript
{
  type: "download",
  color: "green",
  position: "left"
}
```

##### Download - Additional Layout Directives Layout Directives

*none*