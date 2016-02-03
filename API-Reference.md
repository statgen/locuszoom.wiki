## LocusZoom (singleton)

* **locuszoom.addInstanceToDivById()**  
  Create a new locuszoom Instance inside an existing `<div>` by its ID  

* **locuszoom.createCORSPromise()**  
  Create Cross Origin Resource Sharing safe requests as promises  

* **locuszoom.positionIntToString()**  
  Convert an integer position to a string (e.g. 23423456 => "23.42" (Mb))  

* **locuszoom.positionStringToInt()**  
  Convert a string position to an integer (e.g. "5.8 Mb" => 58000000)  

* **locuszoom.parsePositionQuery()**  
  Parse a region query (e.g. chr:start-end) into an object  

* **locuszoom.populate()**  
  Create a new locuszoom Instance inside the first/only element in a given d3 selection  

* **locuszoom.populateAll()**  
  Create a new locuszoom Instance inside each element in a given d3 selection  

* **locuszoom.prettyTicks()**  
  Javascript implementation of the R pretty() function; get "pretty" ticks for a given range  

* **locuszoom.version**  
  String value for current version number (e.g. "0.2")  

## Instance

* **locuszoom.Instance**  
  An object representing a single occurrence of a locuszoom, including its current state  

* **instance._panels**  
  An id-indexed object containing all Panels belonging to the instance *(drop the underscore?)*  

* **controls**  
  An object for the control element (an html sibling to the `<svg>` element) used for displaying current SVG dimensions and establishing html form elements  

* **curtain**  
  An object for the curtain layer, an SVG layer for obscuring all content and interactive SVG elements with an overlay, optionally displaying text like an error message  

* **id**  
  A string identifier for the instance (deprecated)  

* **initialized**  
  A boolean to track whether the instance has had **instance.initialize()** called  

* **lzd**  
  A [LocusZoom.Data.Requester]() object  

* **mouse_guide**  
  An object for the mouse guide layer, an SVG layer for drawing horizontal and vertical guides that follow the mouse  

* **parent**  
  A reference to the locuszoom singleton (deprecated)  

* **remap_promises**  
  An array for containing all the promises from a call to **[instance.remap()]()**  

* **state**  
  An object containing all configurable / flexible attributes of an instance  

* **svg**
  A d3 selector to the `<svg>` DOM element that maps to the instance  

* **ui**
  An object for the UI layer, an SVG layer for drawing UI elements such as resize handles for panels and the instance  

* **view**
  An object containing all parameters that affect the appearance of the instance, including its current dimensions and bounds on those dimensions *(belongs in state?)*  
