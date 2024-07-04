# Processing pipeline

- Parse DXF to lines in a list
- Look for intersections and split each overlapping linesegment into its smallest components.
- Group linesegments with other connecting segments
- Detected Cycles in connected graphs
- Find outline of each cycle
- merge outlines with convex hull
- convert into eFlowFormat

# DxfHandler

## Overview

The `DxfHandler` class is designed to handle DXF files, specifically focusing on decoding lines from the files and storing them on a per-layer basis. It provides convenient methods for navigating through the layers and extracting polylines.

## `loadDxf`

**Description:**
- Reads the provided DXF file using a FileReader.
- Skips the header of the file.
- Filters entities to only include lines (`AcDbLine` entities).
- Extracts and stores information such as layer name, start and end coordinates for each line.
- Calculates the minimum and maximum points for each layer.

**Example:**
```js
const handler = new DxfHandler();
await handler.loadDxf(file);
```


## TODO: `extractObjects`

**Description:**


**Example:**
```js

```

# LineTools

## Overview

`line-tools.ts` contains all functions that are required for the preprocessing of the lines. The raw input are just lines, that may or may not intersect or connect to each other. To clear this up, there is as SweepLine algorithm that looks for all intersecting lines and splits them up into their smallest respective parts, resulting in a set op lines that maybe connect, but never overlap. Continuing from here is the `SpaceEfficientAdjacencyMatrix`. It allows for easily finding connections between lines. It has a method `convertToConnectedGraph()` that finds all lines that connect, and returns a collection of line segments, grouped together if they share a connection.

## `sweepLine`

**Description:**
The sweepLine function takes an array of numbers representing the coordinates of line segments, creates unique line segments from these coordinates, and processes them using the sweep line algorithm to split the segments at their intersections. It returns an array of the smallest line segments after all intersections have been processed.

**Example:**
```js
// Example line segments coordinates
const lines = [
    0, 0, 10, 10,  // Line segment 1
    5, 5, 15, 15   // Line segment 2
];

// Call sweepLine function
const result = sweepLine(lines);
```

## `SpaceEfficientAdjacencyMatrix`

**Description:**
The SpaceEfficientAdjacencyMatrix class efficiently represents an adjacency matrix for a graph using unique points and a compact representation for cells. It provides methods for setting and unsetting cells, retrieving cell values, and converting the matrix to a list of connected graphs. This implementation is designed to optimize memory usage compared to a traditional adjacency matrix.

# Cycles

**Description:**
`cycles.ts`: This file contains the findCycles() function and helper functions. Their purpose is to identify all cycles within a single Connected Component. This allows verification whether the component can be displayed as a Polygon. Finding cycles is achieved using Depth-First Search (DFS). After all cycles in a component are detected, groups are formed based on cycles that share a common line.

# Outlines

**Description:**
`outline.ts`: This file contains the findOutlineOfConnectedCyclesLines() function. It takes a group of cycles as input and determines the outline (outermost boundary) of that group. This is achieved using an Adjacency Matrix that represents connections between lines in the cycles. The algorithm starts at the leftmost point and searches for the connection with the largest clockwise angle from the current point. This process repeats until it returns to the starting point, defining the outermost boundary.

# Convexhull

**Description:**
`convexhull.ts`: Function to either: 
 1. calculate a convex hull around all passed closed outlines (cycles, for more information see previous sections) or
 2. to create the convex hull and then merge all touching outlines into it. This results in the removal of all "Thick" walls and only leaves a surrounded center area. All none touching outlines are returned as a separate list. 

## Differences to a regular convex hull algorithm
Key Differences between our and a regular convex hull algorithm
 - Start point is biggest Y coordinate
 - Moving by the biggest counterclockwise angle
 - Keeping colinear points

## Convex hull
The convex hull is created by using all unique points from all passed outlines. Then a start point is defined in our case the top left most point. Here the convex hull algorithm works as usually, using the point with the biggest counterclockwise angle, to create a line. Here we  keep colinear points in the end result, since they are needed for both the merge with inner outlines, as well as flowculate to better allow user adjustments. After all points have been checked and the polygon is a complete cycle, the algorithm stops and the lines are created in the order of elements in the list.

## Merging with touching cycles
We now separate all touching outlines into an extra list. Then we follow the convex hull polygon and check if any (at least one) of the touching outlines contains the currently checked line. If that is the case, we spread / flatten all the lines that are NOT in any of both outline or convex hull into an unordered convex hull (will be clarified later). This results in only the lines of the convex hull not being touched by any outlines and only the none touching elements of the outline. 

## Sorting the unsorted convex hull
Since we have flattened / spread all the touching outlines lines without checking the order of the points in either polygon, we have to sort them. This is again done by an AdjacencyMatrix (for more information check the previous segments). This results in an ordered List of lines which can then be used as a meaningful polygon. 

## Issues
There are a lot of edge cases which can not all be handled. The two biggest are: 
 1. If the eg the "inner" part is not one big connected room but separated in sections. This will result in a unusable merged convex hull. Here you should consider to not merge and use the raw convex hull. 
 2. If any of the touching outlines has two points on the convex hull which are NOT connected by a line from the touching outline. This results in a cycle inside the merged convex hull and result in an unusable result. Again here you should consider to not merge and use the raw convex hull. (This can probably be fixed by checking for exactly that scenario and remove the line in question from the convex hull.)


