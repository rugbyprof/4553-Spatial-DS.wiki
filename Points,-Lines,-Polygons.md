## Point

**Definition**:
A point specifies only location; it has no length, width, or depth. We usually represent a point with a dot on paper, but the dot we make has some dimension, while a true point has dimension 0.

The Point type typically represents a single location in 2D space specified by a coordinate: (X,Y). In the example below we see a point at location (2,3)

![](http://f.cl.ly/items/253Z3p1p1P2I2O0v133V/point_example_300.png)

---

## Line

**Definition**:
A line has only one dimension: length. It continues forever in two directions (so it has infinite length), but it has no width at all. A line connects two points via the shortest path, and then continues on in both directions.

The Line type that we typically use represents 2 point locations specified by a coordinate pair [(X<sub>1</sub>,Y<sub>1</sub>),(X<sub>2</sub>,Y<sub>2</sub>)]. In the example below we see a line: [(2,3),(-2,-2)]

![](http://f.cl.ly/items/2m1A202N0n2r0C3r3a2a/line_example_400.png)

----

## Polygon

A polygon is a two-dimensional geometric figure with these characteristics:

- It is made of straight line segments.
- Each segment touches exactly two other segments, one at each of its endpoints.
- It is closed -- it divides the plane into two distinct regions, one inside and the other outside the polygon.

The Polygon type that we typically see represents N lines: 
>
[ [(X<sub>0</sub>,Y<sub>0</sub>),(X<sub>1</sub>,Y<sub>1</sub>)],<br>
  [(X<sub>1</sub>,Y<sub>1</sub>),(X<sub>2</sub>,Y<sub>2</sub>)],<br>
  [(X<sub>2</sub>,Y<sub>2</sub>),(X<sub>3</sub>,Y<sub>3</sub>)],<br>
  ... ,<br>  
  [(X<sub>n</sub>,Y<sub>n</sub>),(X<sub>0</sub>,Y<sub>0</sub>)] ]<br>

where the ending point (X<sub>n</sub>,Y<sub>n</sub>) closes the shape by connecting with the point (X<sub>0</sub>,Y<sub>0</sub>) .
In the example below we see a polygon consisting of the following points: <br>
> [(-2,4),(2,3),(3,1),(1,-1),(-2,1)]

![](http://f.cl.ly/items/2Q2q1m3M1V1w0M2N203F/polygon_example_400.png)
