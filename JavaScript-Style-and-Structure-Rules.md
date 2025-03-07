# JavaScript Style and Structure Rules

### 1. File Organization

See [JavaScript Architecture](https://github.com/punk-link/warp/wiki/JavaScript-Architecture) for details.

#### 1.1. Directory Structure

+ **/js/components/** - UI components (textarea, gallery, etc.)
+ **/js/constants/** - Shared constants and enumerations
+ **/js/core/** - Core application logic
+ **/js/features/** - Page-specific features
+ **/js/utils/** - Shared utility functions
+ **/js/services/** - External services and API integration

#### 1.2. File Naming

+ Use kebab-case for filenames: `image-positioner.js`, `ui-core.js`
+ Group related components in subdirectories: `gallery/upload.js`
+ Index files export primary functionality: `index.js`


### 2. Code Style

#### 2.1. Spacing and Formatting

+ Double blank lines between major sections
+ Single blank line between related items
+ Consistent indentation with 4 spaces
+ Opening braces on the same line for functions and blocks

#### 2.2. Naming Conventions

+ **camelCase** for variables, functions, and methods
+ **PascalCase** for class names
+ **UPPER_SNAKE_CASE** for constants
+ Descriptive, intention-revealing names


### 3. Module Structure

#### 3.1. Imports

+ Absolute paths for imports from utility/shared modules
+ Relative paths only for imports within the same feature
+ Group imports logically (core, components, utilities)
+ Leave two blank lines after imports

#### 3.2. Constants

+ Define constants at the top of the file
+ Use Object.freeze() for constant objects
+ Group related constants in objects
+ Export constants only when they're used outside the file
+ Keep file-specific constants private

#### 3.3. Elements Object

+ Use for DOM-related functions and selectors
+ Return elements or collections using functions
+ Group related elements in nested objects
+ Use descriptive names for element getter functions

#### 3.4. Handlers Pattern

+ Organize functionality in a handlers object
+ Use IIFEs for privacy with closures
+ Return only the public interface
+ Group related functions within handlers
+ Keep handler methods focused and single-purpose

#### 3.5. Exports

+ Export minimal public API
+ Use named exports for all functions
+ Wrap handler methods for better API naming
+ Destructure and rename as needed in consuming files


### 4. JavaScript Features

#### 4.1. Modern JavaScript Usage

+ Use **const** and **let** (no **var**)
+ Arrow functions for anonymous functions
+ Template literals for string interpolation
+ Destructuring for clean assignment
+ Optional chaining and nullish coalescing
+ Spread/rest operators where appropriate

#### 4.2. Control Flow

+ Early returns for guard clauses
+ Avoid deeply nested conditionals
+ Use ternary operators for simple conditions
+ Prefer functional array methods over loops

#### 4.3. Function Style

+ Small, focused functions with single responsibility
+ Pure functions where possible
+ Default parameters over conditionals
+ Meaningful return values that can be chained


### 5. Documentation and Comments

#### 5.1. Comments

+ Prefer meaningful names over comments when possible
+ Comment complex logic or non-obvious behavior
+ Use JSDoc-style comments for public APIs
+ Avoid redundant comments that just repeat the code
+ Comment workarounds or browser-specific code

#### 5.2. Code Organization

+ Group related functionality
+ Keep functions small and focused
+ Maintain consistent ordering of methods
+ Use meaningful section separation with blank lines


### 6. Error Handling

#### 6.1. Validation
+ Validate inputs at function boundaries
+ Use early returns for invalid inputs
+ Provide meaningful error messages

#### 6.2. Error Propagation
+ Use try/catch for error-prone operations
+ Log errors with appropriate context
+ Return consistent error responses


### 7. Performance

#### 7.1. DOM Operations
+ Minimize direct DOM manipulation
+ Batch DOM updates where possible
+ Use document fragments for multiple insertions

#### 7.2. Event Handling
+ Use event delegation for dynamic elements
+ Debounce/throttle high-frequency events
+ Clean up event listeners when no longer needed