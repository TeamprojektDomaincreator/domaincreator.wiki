# Description

## What can the Domaincreator do?

It parses all line entities from a DXF file and tries to find the outer domain of the drawing. All lines contained inside the domain will be reduced into their respective largest polygons and are classified as "objects" in eFlow terms. Resulting is a `.json` file in eFlow format that can be uploaded to the flowculate program. 

## What can't it do?

- The DXF parser does not support Blocks / Inserts. Reusable drawings (like doors or windows) wont be correctly parsed. This will be an issue for DXF files that have reusable walls. Given that this was never the case in any of the test files, the current implementation should be sufficient. 

- Files that don't adhere to the eFlow standard, cannot be converted (for example two unconnected floor plans).

# Getting Started
## Prerequestits

A working installation of `npm` and a Browser is necessary.

## Set-Up

```bash
# Clone the repository
git clone https://github.com/TeamprojektDomaincreator/domaincreator.git
# Move to project folder
cd domaincreator
# Pull and install dependencies
npm install
# Compile the projekt and run a server
npm run serve
```

## TODO: Usage Instructions

To integrate the domaincreator into another project, refer to the implementation of `main.ts` on how to use it.