This page will be used to flesh out the design for more flexible querying - see issue [#7](https://github.com/sergkr/rtreelib/issues/7).

The design is still in progress - just putting this out here as a template to fill out later. There are a lot of combinations to consider, and the operations have not been completely defined yet. Some of these are also rather philosophical (does a rectangle "contain" itself?), and I'm not sure what the best answer is.

It may be worth researching how other spatial database systems approached these questions (PostGIS, ArcGIS, SQL/MM Spatial standard, etc.).

## Table of Contents

* [Operations](#operations)
  * [Equals](#equals)
  * [Contains](#contains)
  * [Within](#within)
  * [Overlaps](#overlaps)
  * [Touches](#touches)
  * [Intersects](#intersects)
* [Scenarios](#scenarios)
  * [Section 1: Point/Point Queries](#section-1-pointpoint-queries)
  * [Section 2: Point/Rect Queries](#section-2-pointrect-queries)
  * [Section 3: Point/Line Queries](#section-3-pointline-queries)
  * [Section 4: Rect/Point Queries](#section-4-rectpoint-queries)
  * [Section 5: Rect/Rect Queries](#section-5-rectrect-queries)
  * [Section 6: Rect/Line Queries](#section-6-rectline-queries)
  * [Section 7: Line/Point Queries](#section-7-linepoint-queries)
  * [Section 8: Line/Rect Queries](#section-8-linerect-queries)
  * [Section 9: Line/Line Queries](#section-9-lineline-queries)

## Operations

The goal of this section is to come up with a more precise definition for each supported operation type when executing a query. For example, what is the precise definition of "intersects"? Do adjacent rectangles whose borders touch, but whose interiors do not overlap count as "intersecting"? Should a point that lies in the interior of a rectangle count as "overlapping"? And so on.

For now, these sections are all placeholders.

### Equals

TBD

### Contains

TBD

### Within

TBD

### Overlaps

TBD

### Touches

TBD

### Intersects

TBD

## Scenarios

This section considers possible scenarios for each combination of query and entry type (rectangle, point, or line segment). The goal is to come up with a "truth table" for each of the operations listed above.

For example:

* Q equals E: False
* Q contains E: True
* Q within E: False
* Q overlaps E: True
* Q touches E: False
* Q intersects E: True

Note that a degenerate rectangle that collapses to a point will be treated as a point, but one that collapses to a line segment needs to be considered separately.

Below are the scenarios (all diagrams generated using [excalidraw](https://excalidraw.com/)).

### Section 1: Point/Point Queries

**Query Type**: Point  
**Entry Type**: Point

#### Scenario 1

![point_point_1](https://user-images.githubusercontent.com/766698/80925875-73a8ae00-8d61-11ea-81e3-2fcc941e8f85.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 2

![point_point_2](https://user-images.githubusercontent.com/766698/80925882-7905f880-8d61-11ea-9b80-aba5bc1662cb.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

### Section 2: Point/Rect Queries

**Query Type**: Point  
**Entry Type**: Rectangle

#### Scenario 1

![point_rect_1](https://user-images.githubusercontent.com/766698/80925911-9cc93e80-8d61-11ea-8b00-433c1e0f7202.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 2

![point_rect_2](https://user-images.githubusercontent.com/766698/80926518-d734da80-8d65-11ea-8bc9-6fd2acfba3fb.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 3

![point_rect_3](https://user-images.githubusercontent.com/766698/80926519-d7cd7100-8d65-11ea-91fa-4a2152a1eb71.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

### Section 3: Point/Line Queries

**Query Type**: Point  
**Entry Type**: Degenerate Rectangle (i.e., Line Segment)

#### Scenario 1

![point_drect_1](https://user-images.githubusercontent.com/766698/80926549-09ded300-8d66-11ea-8938-825044879dda.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 2

![point_drect_2](https://user-images.githubusercontent.com/766698/80926550-09ded300-8d66-11ea-9147-8e67d7320b1a.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 3

![point_drect_3](https://user-images.githubusercontent.com/766698/80926551-09ded300-8d66-11ea-8882-52f6b79adaee.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

### Section 4: Rect/Point Queries

**Query Type**: Rectangle  
**Entry Type**: Point

#### Scenario 1

![rect_point_1](https://user-images.githubusercontent.com/766698/80926609-44e10680-8d66-11ea-8dfd-0e1c8fcc0625.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 2

![rect_point_2](https://user-images.githubusercontent.com/766698/80926610-44e10680-8d66-11ea-81fc-53e6f375b58e.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 3

![rect_point_3](https://user-images.githubusercontent.com/766698/80926611-44e10680-8d66-11ea-8771-1da37db17a5d.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

### Section 5: Rect/Rect Queries

**Query Type**: Rectangle  
**Entry Type**: Rectangle

#### Scenario 1

![rect_rect_1](https://user-images.githubusercontent.com/766698/80926635-6fcb5a80-8d66-11ea-95fd-96c82587363c.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 2

![rect_rect_2](https://user-images.githubusercontent.com/766698/80926636-6fcb5a80-8d66-11ea-96ee-be176875b63a.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 3

![rect_rect_3](https://user-images.githubusercontent.com/766698/80926637-6fcb5a80-8d66-11ea-8662-084c6f4e71e6.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 4

![rect_rect_4](https://user-images.githubusercontent.com/766698/80926639-6fcb5a80-8d66-11ea-9e09-5fb643241d6b.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 5

![rect_rect_5](https://user-images.githubusercontent.com/766698/80926640-6fcb5a80-8d66-11ea-9329-4acc00a9ad0f.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 6

![rect_rect_6](https://user-images.githubusercontent.com/766698/80926641-7063f100-8d66-11ea-8771-bc39774ef9e9.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 7

![rect_rect_7](https://user-images.githubusercontent.com/766698/80926643-7063f100-8d66-11ea-8263-dfdd7877cf88.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

### Section 6: Rect/Line Queries

**Query Type**: Rectangle  
**Entry Type**: Degenerate Rectangle (i.e., Line Segment)

#### Scenario 1

![rect_drect_1](https://user-images.githubusercontent.com/766698/80926684-c3d63f00-8d66-11ea-8fae-1b3fec90cbda.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 2

![rect_drect_2](https://user-images.githubusercontent.com/766698/80926685-c46ed580-8d66-11ea-9257-f5a7f14d0707.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 3

![rect_drect_3](https://user-images.githubusercontent.com/766698/80926686-c46ed580-8d66-11ea-801a-4414c1784867.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 4

![rect_drect_4](https://user-images.githubusercontent.com/766698/80926687-c46ed580-8d66-11ea-8d4a-9b407ce60da2.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 5

![rect_drect_5](https://user-images.githubusercontent.com/766698/80926688-c46ed580-8d66-11ea-91e7-c1ccc211e765.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 6

![rect_drect_6](https://user-images.githubusercontent.com/766698/80926689-c46ed580-8d66-11ea-9f1f-d9b99ab51647.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

### Section 7: Line/Point Queries

**Query Type**: Degenerate Rectangle (i.e., Line Segment)  
**Entry Type**: Point

#### Scenario 1

![drect_point_1](https://user-images.githubusercontent.com/766698/80926734-0c8df800-8d67-11ea-9dd0-4f39b7112ead.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 2

![drect_point_2](https://user-images.githubusercontent.com/766698/80926735-0d268e80-8d67-11ea-9283-524e77be9230.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 3

![drect_point_3](https://user-images.githubusercontent.com/766698/80926736-0d268e80-8d67-11ea-9f36-0ec6f80b7f98.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

### Section 8: Line/Rect Queries

**Query Type**: Degenerate Rectangle (i.e., Line Segment)  
**Entry Type**: Rectangle

#### Scenario 1

![drect_rect_1](https://user-images.githubusercontent.com/766698/80926759-3e9f5a00-8d67-11ea-92fe-650ed888b670.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 2

![drect_rect_2](https://user-images.githubusercontent.com/766698/80926760-3f37f080-8d67-11ea-915a-793759fb1667.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 3

![drect_rect_3](https://user-images.githubusercontent.com/766698/80926761-3f37f080-8d67-11ea-9450-42ca62cc5039.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 4

![drect_rect_4](https://user-images.githubusercontent.com/766698/80926762-3f37f080-8d67-11ea-9f64-1cfc722c21df.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 5

![drect_rect_5](https://user-images.githubusercontent.com/766698/80926763-3f37f080-8d67-11ea-9f57-49d087a3d981.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

### Section 9: Line/Line Queries

**Query Type**: Degenerate Rectangle (i.e., Line Segment)  
**Entry Type**: Degenerate Rectangle (i.e., Line Segment)

#### Scenario 1

![drect_drect_1](https://user-images.githubusercontent.com/766698/80926807-6d1d3500-8d67-11ea-8875-1ff063efb55c.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 2

![drect_drect_2](https://user-images.githubusercontent.com/766698/80926808-6d1d3500-8d67-11ea-8b77-53fedbf2baf4.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 3

![drect_drect_3](https://user-images.githubusercontent.com/766698/80926809-6d1d3500-8d67-11ea-9d06-f861be50d1ad.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 4

![drect_drect_4](https://user-images.githubusercontent.com/766698/80926810-6d1d3500-8d67-11ea-94a3-8960aaf29ff9.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 5

![drect_drect_5](https://user-images.githubusercontent.com/766698/80926811-6d1d3500-8d67-11ea-88fb-9c7844cedb2d.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 6

![drect_drect_6](https://user-images.githubusercontent.com/766698/80926812-6d1d3500-8d67-11ea-8c5c-75f63464f659.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 7

![drect_drect_7](https://user-images.githubusercontent.com/766698/80926813-6db5cb80-8d67-11ea-8b27-73fd85cb6181.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 

#### Scenario 8

![drect_drect_8](https://user-images.githubusercontent.com/766698/80926814-6db5cb80-8d67-11ea-8b67-d029ef8dc2f8.png)

* Q equals E: 
* Q contains E: 
* Q within E: 
* Q overlaps E: 
* Q touches E: 
* Q intersects E: 
