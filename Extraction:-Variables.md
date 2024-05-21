## Introduction
This section details how SwiftGen utilizes `ts-morph` to extract variable declarations from TypeScript files. The extracted variables are then transformed and included in the generated Swift code.

## Setting Up ts-morph
First, we need to set up `ts-morph` in our project. `ts-morph` is a TypeScript library for creating, navigating, and manipulating TypeScript and JavaScript source files.

```bash
npm install ts-morph
```

Next, import `ts-morph` in your TypeScript file where you will perform the variable extraction.

```typescript
import { Project } from "ts-morph";
```

## Initializing the Project
To start using `ts-morph`, initialize a new project and add the source files you want to analyze.

```typescript
function initializeProject(filePath: string) {
  const project = new Project();
  return project.addSourceFileAtPath(filePath);
}
```

## Extracting Variables
The core function for extracting variable declarations is `extractVariables`. This function retrieves all variable statements from the source file and maps each declaration to its name.

### Code Implementation

Here is the complete implementation of the `extractVariables` function:

```typescript
function extractVariables(sourceFile: any) {
  return sourceFile.getVariableStatements()
    .flatMap((statement: any) => statement.getDeclarations().map((decl: any) => decl.getName()));
}
```

### Explanation
- **getVariableStatements**: This method retrieves all variable statement nodes in the source file.
- **flatMap**: This method flattens the array of variable statements into an array of individual declarations.
- **getDeclarations**: This method retrieves all declarations within a variable statement.
- **getName**: This method retrieves the name of each variable declaration.

## Usage Example
To use the `extractVariables` function, follow these steps:

1. Initialize the project with the source file.
2. Call `extractVariables` with the initialized source file.

```typescript
const sourceFile = initializeProject("path/to/your/file.ts");
const variables = extractVariables(sourceFile);
console.log(variables);
```

This will log an array of variable names found in the specified TypeScript file.

## Integrating with SwiftGen
In SwiftGen, after extracting variables, these are combined with other extracted elements (functions, enums, type aliases) to generate the Swift code.

```typescript
let combinedVariables: string[] = [];

inputFiles.forEach((filePath: string) => {
  try {
    const sourceFile = initializeProject(filePath);
    combinedVariables = combinedVariables.concat(extractVariables(sourceFile));
  } catch (error) {
    console.error(`Error processing file ${filePath}:`, error);
  }
});
```

The combined variable names are then used in the Swift code generation process.