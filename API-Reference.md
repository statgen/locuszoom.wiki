> [Wiki](Home) ▸ **API Reference**

## LocusZoom (singleton)

* **`locuszoom`**  
  A singleton object created by including the locuszoom plugin that defines the locuszoom namespace

#### Properties

* **`locuszoom.version`**  
  String value for current version number (e.g. "0.2")  

#### Methods

* **`locuszoom.addInstanceToDivById(id, datasource, layout, state)`**  
  Create a new locuszoom Instance inside an existing `<div>` by its ID  

* **`locuszoom.createCORSPromise(method, url, body, timeout)`**  
  Create Cross Origin Resource Sharing safe requests as promises  

* **`locuszoom.positionIntToString(pos)`**  
  Convert an integer position to a string (e.g. 23423456 => "23.42" (Mb))  

* **`locuszoom.positionStringToInt(pos)`**  
  Convert a string position to an integer (e.g. "5.8 Mb" => 58000000)  

* **`locuszoom.parsePositionQuery(query)`**  
  Parse a region query (e.g. string of the form "chr:start-end") into an object  

* **`locuszoom.populate(selector, datasource, layout, state)`**  
  Create a new locuszoom Instance inside the first/only element in a given d3 selection  

* **`locuszoom.populateAll(selector, datasource, layout, state)`**  
  Create a new locuszoom Instance inside each element in a given d3 selection  

* **`locuszoom.prettyTicks(range, n, internal_only)`**  
  Javascript implementation of the [R pretty()](https://stat.ethz.ch/R-manual/R-devel/library/base/html/pretty.html) function; get "pretty" ticks for a given range  

***

## [Instance](Instances)

* **`locuszoom.Instance`**  
  An object representing a single occurrence of a locuszoom, including its current state  

#### Properties

* **`instance._panels`**  
  An id-indexed object containing all Panels belonging to the instance *(drop the underscore?)*  

* **`instance.controls`**  
  An object for the control element (an html sibling to the `<svg>` element) used for displaying current SVG dimensions and establishing html form elements  

* **`instance.curtain`**  
  An object for the curtain layer, an SVG layer for obscuring all content and interactive SVG elements with an overlay, optionally displaying text like an error message  

* **`instance.id`**  
  A string identifier for the instance (deprecated)  

* **`instance.initialized`**  
  A boolean to track whether the instance has had **`instance.initialize()`** called  

* **`instance.lzd`**  
  A [LocusZoom.Data.Requester](Data#Requester) object  

* **`instance.mouse_guide`**  
  An object for the mouse guide layer, an SVG layer for drawing horizontal and vertical guides that follow the mouse  

* **`instance.parent`**  
  A reference to the locuszoom singleton (deprecated)  

* **`instance.remap_promises`**  
  An array for containing all the promises from a call to **`[instance.remap()](Instance#remap)`**  

* **`instance.state`**  
  An object containing all configurable / flexible attributes of an instance  

* **`instance.svg`**  
  A d3 selector to the `<svg>` DOM element that maps to the instance  

* **`instance.ui`**  
  An object for the UI layer, an SVG layer for drawing UI elements such as resize handles for panels and the instance  

* **`instance.view`**  
  An object containing all parameters that affect the appearance of the instance, including its current dimensions and bounds on those dimensions *(belongs in state?)*  

#### Methods

* **`instance.addPanel(PanelClass)`**  
  Add a [Panel](Panels) of class `PanelClass` to the instance  

* **`instance.initialize()`**  
  Create all instance properties and insert/create all SVG/DOM elements, including initializing all [Panels](Panels) (but do not "render" any elements by setting positions or dimensions on anything)  

* **`instance.mapTo(chr, start, end)`**  
  Map the entire instance (and all child Panels) to a new region  

* **`instance.setDimensions(width, height)`**  
  Update the dimensions of the instance and recursively redraw everything  

* **`instance.stackPanels()`**  
  Automatically position panels based on panel positioning rules and values (default behavior: position panels vertically with equally proportioned heights)  

***

## [Panel](Panels)

* **`locuszoom.Panel`**  
  An object representing a division of a locuszoom [Instance](Instances) for representing one or more data sets with one set of axes/labels

#### Properties
#### Methods

***

## [Data](Data)

* **`locuszoom.Data`**  
  An object representing the data and requests for that data associated with all [Panels](Panels) in a locuszoom [Instance](Instances)

#### Properties
#### Methods

***

## [Data Layer](Data_Layers)

* **`locuszoom.DataLayer`**  
  An object representing a distinct layer of data within a given [Panel](Panels)

#### Properties
#### Methods