# Processing pipeline

- Parse DXF to lines in a list
- Look for intersections and split each overlapping linesegment into its smallest components.
- Group linesegments with other connecting segments
- ... TODO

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
