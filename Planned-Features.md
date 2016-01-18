# Overview

This page aggregates a list of planned features for the LocusZoom plugin with difficulty and estimates. Refer to [Issues](https://github.com/statgen/locuszoom/issues) for the master to-do list.

Each item is denoted with the following attributes:

* Scale (small/medium/large/HUGE) - scope of the changes involved; directly affects the amount of work
* Difficulty (low/medium/high) - technical complexity of the change; directly affects the amount of work
* Priority (low/medium/high) - how important the change is
* Estimate - a *very tentative* estimate of how long this feature *might* take to build, test, review, and merge. **Do not take literally**.

# Features

## Recursive transitional redraw methods - [#15](https://github.com/statgen/locuszoom/issues/15)

* Architectural - need a way to gracefully redraw things as sizes/layouts change or shift
* Blocker for *many* other features pertaining to manipulating the view

Scale: **Medium** | Difficulty: **Medium** | Priority: **High** | Estimate: **1-2 weeks**


## Panning Data - [#16](https://github.com/statgen/locuszoom/issues/16)

* Drag the positions/genes panels left/right to load/display new data

Scale: **Large** | Difficulty: **Medium** | Priority: **High** | Estimate: **2-3 weeks**


## Zooming Data - [#17](https://github.com/statgen/locuszoom/issues/17)

* Scroll the mousewheel over the positions/genes panels to zoom in/out of data
* **Note:** easier to implement panning first!

Scale: **Large** | Difficulty: **High** | Priority: **Medium** | Estimate: **3-4 weeks**


## Reordering Genes UI - [#18](https://github.com/statgen/locuszoom/issues/18)

* Drag genes up and down the genes panel to change the arrangement on tracks
* Making it smart/graceful is the real hurdle

Scale: **Large** | Difficulty: **High** | Priority: **Medium** | Estimate: **3-4 weeks**


## Resizable Instances - [#19](https://github.com/statgen/locuszoom/issues/19)

* Make an entire instance SVG gracefully resizable

Scale: **Medium** | Difficulty: **Low** | Priority: **Medium** | Estimate: **1-2 weeks**


## Relative Panel Sizing - [#20](https://github.com/statgen/locuszoom/issues/20)

* Grab a boundary between panels and drag it up/down to resize those panels relative to one another inside the instance

Scale: **Medium** | Difficulty: **Medium** | Priority: **Low** | Estimate: **1-2 weeks**


## Data / Info Boxes - [#21](https://github.com/statgen/locuszoom/issues/21)

* Show a customizable data/info box next to a data point when clicked
* Use initial implementation to provide additional data, external links, and UI elements for conditional analysis

Scale: **Medium** | Difficulty: **Low** | Priority: **High** | Estimate: **1-2 weeks**


## Export / PDF Generation - [#22](https://github.com/statgen/locuszoom/issues/22)

* Spin up a companion project/module for implementing a LocusZoom export server
* Out of scope of existing plugin project

Scale: **HUGE** | Difficulty: **High** | Priority: **Medium** | Estimate: **3-4 weeks**


