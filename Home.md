# Domaincreator Wiki

## Description

### What can the Domaincreator do?

Domaincreator parses all line entities from a DXF file and identifies the outer domain of the drawing. It consolidates lines within this domain into their largest polygons, classifying these as "objects" in eFlow terms. The output is a `.json` file in eFlow format, which can be uploaded to the Flowculate program for further use.

### What can't it do?

- **Blocks/Inserts**: The DXF parser does not support Blocks or Inserts. Reusable drawings, such as doors or windows, will not be parsed correctly. This can cause issues with DXF files that include reusable walls. However, the current implementation is sufficient for the provided test files.
- **Non-eFlow Standard Files**: Files that do not adhere to the eFlow standard cannot be converted. This includes files with two unconnected floor plans or similar discrepancies.

## Getting Started

### Prerequisites

- A working installation of `npm`.
- A web browser.

### Set-Up

1. **Clone the repository**:
    ```bash
    git clone https://github.com/TeamprojektDomaincreator/domaincreator.git
    ```

2. **Navigate to the project folder**:
    ```bash
    cd domaincreator
    ```

3. **Install dependencies**:
    ```bash
    npm install
    ```

4. **Compile the project and run the server**:
    ```bash
    npm run serve
    ```

## Usage Instructions

To integrate Domaincreator into another project, refer to the implementation in `main.ts`. This file demonstrates how to use Domaincreator for parsing DXF files and generating the required `.json` output.

For further details on integrating Domaincreator, you can explore the source code and understand its functionality. Contributions and improvements are welcome; please refer to the issues and pull requests sections for current development discussions.

## Little Demo
TBD

---

For more detailed information and updates, visit the [Domaincreator GitHub Repository](https://github.com/TeamprojektDomaincreator/domaincreator).
