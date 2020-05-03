This page will be used to flesh out the design for more flexible querying - see issue [#7](https://github.com/sergkr/rtreelib/issues/7).

The design is still in progress - just putting this out here as a template to fill out later. There are a lot of combinations to consider, and the operations have not been completely defined yet. Some of these are also rather philosophical (does a rectangle "contain" itself?), and I'm not sure what the best answer is.

It may be worth researching how other spatial database systems approached these questions (PostGIS, ArcGIS, SQL/MM Spatial standard, etc.).

The goal is to come up with a "truth table" for each of the following operations:

* Equals
* Contains
* Within
* Overlaps
* Touches
* Intersects

And for each combination of query (Q) type and entry (E) type:

* Rectangle
* Degenerate rectangle (i.e., line segment)
* Point

Note that a degenerate rectangle that collapses to a point will be treated as a point, but one that collapses to a line segment needs to be considered separately.

The "truth table" for each scenario below will look something like:

* Q equals E: False
* Q contains E: True
* Q within E: False
* Q overlaps E: True
* Q touches E: False
* Q intersects E: True

Here are the scenarios (all diagrams generated using [excalidraw](https://excalidraw.com/)).

## Section 1: Point/Point Queries

Query Type: Point
Entry Type: Point

### Scenario 1

![point_point_1](https://user-images.githubusercontent.com/766698/80925875-73a8ae00-8d61-11ea-81e3-2fcc941e8f85.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

### Scenario 2

![point_point_2](https://user-images.githubusercontent.com/766698/80925882-7905f880-8d61-11ea-9b80-aba5bc1662cb.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

## Section 2: Point/Rect Queries

### Scenario 1

![point_rect_1](https://user-images.githubusercontent.com/766698/80925911-9cc93e80-8d61-11ea-8b00-433c1e0f7202.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

### Scenario 2

