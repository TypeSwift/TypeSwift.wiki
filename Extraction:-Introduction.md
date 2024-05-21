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