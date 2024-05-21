
# Function Extraction with ts-morph

## Introduction
This section provides a detailed explanation of how SwiftGen uses `ts-morph` to extract function declarations from TypeScript files. These extracted functions are then converted and included in the generated Swift code.

## Setting Up ts-morph
Ensure you have `ts-morph` installed in your project. If not, you can install it using npm:

```bash
npm install ts-morph
```

Import `ts-morph` in your TypeScript file to access its functionalities.

```typescript
import { Project } from "ts-morph";
```

## Initializing the Project
Initialize a new project with `ts-morph` and add the source files that you want to process.

```typescript
function initializeProject(filePath: string) {
  const project = new Project();
  return project.addSourceFileAtPath(filePath);
}
```

## Extracting Functions
The main function for extracting function declarations is `extractFunctions`. This function retrieves all function nodes in the source file and maps them to an object containing the function name, parameters, and type parameters.

### Code Implementation

Here is the complete implementation of the `extractFunctions` function:

```typescript
function extractFunctions(sourceFile: any) {
  return sourceFile.getFunctions().map((func: any) => ({
    name: func.getName(),
    parameters: func.getParameters().map((param: any) => ({
      name: param.getName(),
      type: convertType(param.getType().getText()),
      default: param.hasInitializer() ? param.getInitializer()?.getText() : undefined
    })),
    typeParameters: func.getTypeParameters().map((param: any) => param.getName())
  }));
}
```

### Explanation
- **getFunctions**: This method retrieves all function nodes in the source file.
- **map**: This method maps each function node to an object containing its details.
- **getName**: Retrieves the name of the function.
- **getParameters**: Retrieves all parameters of the function.
  - **getName**: Retrieves the name of the parameter.
  - **getType**: Retrieves the type of the parameter.
  - **hasInitializer**: Checks if the parameter has a default value.
  - **getInitializer**: Retrieves the default value of the parameter, if any.
- **getTypeParameters**: Retrieves all type parameters of the function.

## Usage Example
To use the `extractFunctions` function, follow these steps:

1. Initialize the project with the source file.
2. Call `extractFunctions` with the initialized source file.

```typescript
const sourceFile = initializeProject("path/to/your/file.ts");
const functions = extractFunctions(sourceFile);
console.log(functions);
```

This will log an array of objects, each representing a function found in the specified TypeScript file.

## Integrating with SwiftGen
In SwiftGen, after extracting functions, these are combined with other extracted elements (variables, enums, type aliases) to generate the Swift code.

```typescript
let combinedFunctions: any[] = [];

inputFiles.forEach((filePath: string) => {
  try {
    const sourceFile = initializeProject(filePath);
    combinedFunctions = combinedFunctions.concat(extractFunctions(sourceFile));
  } catch (error) {
    console.error(`Error processing file ${filePath}:`, error);
  }
});
```

The combined functions are then used in the Swift code generation process.

## Conclusion
Using `ts-morph` for function extraction in TypeScript provides a robust method to analyze and manipulate your source code programmatically. This functionality is crucial to SwiftGen's ability to convert TypeScript code into Swift code.

For more detailed information on `ts-morph` and its capabilities, refer to the [ts-morph documentation](https://ts-morph.com/).
