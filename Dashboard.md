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
* [Region Scale](#region-scale)
* [Download](#download)
* [Remove Panel](#remove_panel)
* [Move Panel Up](#move-panel-up)
* [Move Panel Down](#move-panel-down)
* [Menu](#menu)
* [Covariates Model](#covariates-model)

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

#### Region Scale

Renders text to display the current scale of the genome region displayed as defined by the difference between `state.start` and `state.end`. Example:

```javascript
{
  type: "region_scale",
  position: "left"
}
```

#### Download

Renders a button to allow for downloading the current plot as an SVG image. Example:

```javascript
{
  type: "download",
  color: "green",
  position: "left"
}
```

#### Remove Panel

Renders a button that will remove the parent panel from the plot. **Will only work on panel dashboards.** Example:

```javascript
{
  type: "remove_panel",
  color: "red",
  position: "right"
}
```

#### Move Panel Up

Renders a button to allow for moving the panel up relative to other panels in terms of y-index. **Will only work on panel dashboards.** Example:

```javascript
{
  type: "move_panel_up",
  color: "blue",
  position: "right"
}
```

#### Move Panel Down

Renders a button to allow for moving the panel down relative to other panels in terms of y-index. **Will only work on panel dashboards.** Example:

```javascript
{
  type: "move_panel_down",
  color: "blue",
  position: "right"
}
```

#### Menu

Renders button with arbitrary text that, when clicked, toggles the appearance of a menu with arbitrary HTML. Example:

```javascript
{
  type: "menu",
  button_html: "Click Me",
  button_title: "Description to show on mouse over",
  menu_html: "Lorem ipsum dolor sit amet",
  position: "left"
}
```

##### Menu - Additional Layout Directives

* **`button_html`** - *String*  
  HTML to render inside the button.  

* **`button_title`** - *String*  
  Value of the title attribute for the button (shown by browsers automatically on hover, i.e. help text).

* **`menu_html`** - *String*  
  HTML to render inside the menu object which can be toggled to appear below the button (sized to its content) as the button is clicked.  

#### Covariates Model

Special version of the generic [Menu](#menu) component used for managing a list of covariate objects stored in the state. Example:

```javascript
{
  type: "covariates_model",
  button_html: "Model",
  button_title: "Description to show on mouse over",
  position: "left"
}
```

##### Covariates Model - Additional Layout Directives

* **`button_html`** - *String*  
  HTML to render inside the button.  

* **`button_title`** - *String*  
  Value of the title attribute for the button (shown by browsers automatically on hover, i.e. help text).

##### Covariates Model - Behavior and Methods

Adding this dashboard component to a plot will automatically create a `model` object in the [[State]] that contains an empty array called `covariates`, like so:

```javascript
state: {
  model: {
    covariates: []
  },
  ...
}
```

The instantiation of this component will also create a `CovariatesModel` object on the parent plot object. This object provides several reference objects and methods for programmatically interfacing with the component menu and state representations of the model:

* **`plot.CovariatesModel.add(element)`**  
  Add an element to the model and show a representation of it in the dashboard component menu. The argument `element` can be any value that can be put through `JSON.stringify()` to create a serialized representation of itself. Will compare any passed `element` to the contents of `state.model.covariates` prior to adding to prevent duplicates. Will also automatically trigger requests for new data through the alteration of the state.

* **`plot.CovariatesModel.removeByIdx(idx)`**  
  Remove an element from `state.model.covariates` (and from the dashboard component menu's representation of the state model) by its index in the `state.model.covariates` array. Will also automatically trigger requests for new data through the alteration of the state.

* **`plot.CovariatesModel.removeAll()`**  
  Empty the `state.model.covariates` array and dashboard component menu representation thereof of all elements. Will also automatically trigger requests for new data through the alteration of the state.

* **`plot.CovariatesModel.updateComponent()`**  
  Manually trigger the update methods on the dashboard component's button and menu elements to force display of most up-to-date content. Useful when modifying `state.model.covariates` by some means outside of the methods provided in `plot.CovariatesModel` to force the dashboard component to reflect the changes.

* **`plot.CovariatesModel.button`**  
  Reference to the button object contained within the dashboard component. The button object contains the menu.  