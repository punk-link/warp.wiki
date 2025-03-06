# JavaScript Architecture

Our JavaScript codebase follows a modular, feature-based architecture optimized for a Razor Pages application.


## Directory Structure

```
wwwroot/ 
└── js/ 
   ├── components/         # Reusable UI components 
   │   ├── textarea.js     # Textarea auto-resize 
   │   ├── modal.js        # Modal dialog functionality 
   │   └── gallery/        # Image gallery components 
   │       ├── index.js    # Gallery exports 
   │       └── upload.js   # Image upload handling 
   │   
   ├── core/               # Core application logic 
   │   ├── edit-mode.js    # Edit mode management 
   │   └── paste.js        # Paste functionality 
   │   
   ├── features/           # Page-specific features 
   │   ├── index/          # Index page features 
   │   │   └── index.js    # Main page logic 
   │   ├── preview/        # Preview functionality 
   │   │   └── index.js    # Preview logic 
   │   └── entry/          # Entry management 
   │       └── index.js    # Entry handling 
   │   
   ├── utils/              # Shared utilities 
   │   ├── dom.js          # DOM manipulation 
   │   ├── ui-core.js      # UI state management 
   │   ├── routes.js       # Route management 
   │   └── icons.js        # Icon constants 
   │   
   ├── services/           # External services 
   │   ├── http/           # HTTP functionality 
   │   │   ├── client.js 
   │   │   └── api.js      # API endpoints 
   │   └── events.js       # Custom events 
   │   └── constants/      # Shared constants 
   ├── css.js              # CSS classes 
   └── enums.js            # Enumerations
```


## Key Principles

1. **Components**
   - Self-contained, reusable UI components
   - Each component has its own directory if complex
   - Follows single responsibility principle

2. **Core Logic**
   - Business logic shared across pages
   - Feature-agnostic functionality
   - Core application state management

3. **Feature Organization**
   - Page-specific features in dedicated folders
   - Clear separation of concerns
   - Minimized cross-feature dependencies

4. **Utilities**
   - Shared helper functions
   - DOM manipulation utilities
   - Common UI operations

5. **Services**
   - External service integration
   - API communication
   - Event management

6. **Constants**
   - Centralized constant definitions
   - Shared enumerations
   - CSS class names


## Best Practices

1. Use ES modules for code organization
2. Maintain consistent naming conventions
3. Keep files focused and single-purpose
4. Use constants for shared values
5. Implement proper error handling
6. Follow functional programming principles where applicable
7. Maintain clear documentation

## Building New Features

1. Create feature folder in appropriate directory
2. Implement feature-specific logic
3. Use shared utilities and components
4. Export clear public API
5. Document usage and dependencies

This architecture promotes:
- Maintainability
- Code reuse
- Clear organization
- Scalability
- Testing capability
- Performance optimization


### Usage Examples

```js
// Importing utilities 
import { dom, uiState } from '/js/utils/ui-core.js'; 
import { ROUTES } from '/js/utils/routes.js';
// Using components 
import { adjustTextareaSize } from '/js/components/textarea.js';
// Feature initialization 
import { addIndexEvents } from '/js/features/index/index.js';
// HTTP requests 
import { http } from '/js/services/http/client.js';
```