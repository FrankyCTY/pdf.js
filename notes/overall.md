# PDF.js Architecture Overview

## 1. Repository Purpose & Scope

PDF.js is a web-based PDF viewer and parser built with HTML5, developed and maintained by Mozilla. The project aims to create a general-purpose, web standards-based platform for parsing and rendering PDFs in modern browsers.

### Major Features
- PDF parsing and rendering in web browsers
- Text selection and search functionality
- Form filling and annotation support
- Zoom and page navigation controls
- Support for various PDF features (bookmarks, thumbnails, etc.)
- Cross-browser compatibility
- Browser extension support (Firefox, Chrome)

## 2. High-Level Architecture

```mermaid
graph TD
    A[Web Application] --> B[PDF.js Core]
    B --> C[PDF Parser]
    B --> D[PDF Renderer]
    B --> E[PDF Viewer UI]
    
    C --> F[PDF Worker]
    D --> F
    
    E --> G[Event Bus]
    E --> H[Annotation System]
    E --> I[Text Layer]
    
    F --> J[PDF Document Model]
    F --> K[Stream Processing]
```

The architecture follows a modular design with clear separation of concerns:
- **Core Layer**: Handles PDF parsing and rendering
- **Worker Layer**: Processes PDF data in a separate thread
- **UI Layer**: Manages viewer interface and user interactions
- **Event System**: Coordinates communication between components

## 3. Core Technical Concepts & Patterns

### Key Patterns & Technologies

1. **Web Workers**
   - Used for PDF parsing and rendering to prevent UI blocking
   - Implemented in `src/worker/` directory
   - Enables parallel processing of PDF data

2. **Event-Driven Architecture**
   - Central event bus for component communication
   - Implemented in `web/event_utils.js`
   - Enables loose coupling between components

3. **Canvas-Based Rendering**
   - Uses HTML5 Canvas for PDF rendering
   - Implemented in `src/display/`
   - Provides efficient graphics rendering

4. **Modular Design**
   - Clear separation of concerns between parsing, rendering, and UI
   - Each module has specific responsibilities
   - Enables easier maintenance and testing

## 4. Common Modules & Shared Libraries

### Core Libraries
- `pdfjs-lib`: Core PDF parsing and rendering library
- `web/pdf_viewer.js`: Main viewer component
- `web/pdf_find_controller.js`: Text search functionality
- `web/pdf_rendering_queue.js`: Manages rendering priorities

### Utility Modules
- `src/shared/`: Shared utilities and constants
- `src/core/`: Core PDF processing functionality
- `web/ui_utils.js`: Common UI utilities

## 5. Coding Conventions & Standards

### Style Guidelines
- ESLint for JavaScript linting
- Prettier for code formatting
- StyleLint for CSS/SCSS
- TypeScript for type safety

### Build System
- Gulp for build automation
- Webpack for module bundling
- Babel for JavaScript transpilation

### Testing
- Jasmine for unit testing
- Puppeteer for browser testing
- Continuous Integration via GitHub Actions

## 6. Strategic Design Goals

### Performance
- Efficient PDF parsing and rendering
- Lazy loading of pages
- Worker-based processing
- Caching strategies for rendered pages

### Maintainability
- Clear module boundaries
- Comprehensive test coverage
- Well-documented code
- Type safety with TypeScript

### Accessibility
- Screen reader support
- Keyboard navigation
- High contrast mode
- ARIA attributes

## 7. Key Implementation Areas

### PDF Processing
- `src/core/`: Core PDF parsing and processing
- `src/display/`: PDF rendering and display
- `web/pdf_viewer.js`: Main viewer implementation

### UI Components
- `web/viewer.html`: Main viewer interface
- `web/ui_utils.js`: UI utilities and helpers
- `web/pdf_find_controller.js`: Search functionality

### Testing
- `test/`: Unit and integration tests
- `examples/`: Example implementations
- `docs/`: Documentation and guides

## 8. Next Steps for Architects & Engineers

### Areas for Investigation
- Review worker implementation in `src/worker/`
- Examine rendering queue in `web/pdf_rendering_queue.js`
- Study event system in `web/event_utils.js`

### Potential Improvements
- Enhance type safety with TypeScript
- Optimize rendering performance
- Improve test coverage
- Update documentation

### Documentation Needs
- API documentation updates
- Performance optimization guides
- Browser compatibility matrix
- Contributing guidelines 