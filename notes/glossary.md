# PDF.js Glossary

## Text Layer Components

### TextLayerBuilder
- **Purpose**: Main interface for creating and managing text layer overlays
- **Role**: Coordinates text layer creation, rendering, and interaction
- **Key Features**: Text selection, highlighting, accessibility support

### TextLayer
- **Purpose**: Core implementation of text rendering from PDF content
- **Role**: Converts PDF text to interactive HTML elements
- **Key Features**: Text div creation, positioning, styling

### TextDiv
- **Purpose**: HTML element representing a piece of text from the PDF
- **Role**: Enables text selection and interaction
- **Key Features**: Positioning, styling, text content

## Text Processing

### TextContentStream
- **Purpose**: Stream-based processing of PDF text content
- **Role**: Efficient handling of text content
- **Key Features**: ReadableStream implementation, chunked processing

### TextMapping
- **Purpose**: Maps text divs to their corresponding text content
- **Role**: Enables search and highlighting functionality
- **Key Features**: Bidirectional mapping, text content storage

## Customization

### TextLayerMode
- **Purpose**: Controls text layer behavior and features
- **Role**: Configures text layer functionality
- **Key Features**: ENABLE, DISABLE, ENABLE_PERMISSIONS modes

### TextLayerCustomization
- **Purpose**: Extension points for custom text layer behavior
- **Role**: Allows modification of text rendering and interaction
- **Key Features**: Class extension, event handling, stream processing

## Page View Components

### PDFPageView
- **Purpose**: Manages the rendering and display of PDF pages
- **Role**: Coordinates the rendering of all page layers
- **Key Features**:
  - Page rendering and scaling
  - Layer management
  - Event coordination
  - Resource cleanup

### Layer Rendering Events
- **Purpose**: Coordinate rendering between components
- **Role**: Signal completion of layer rendering
- **Key Events**:
  - `textlayerrendered`: Text layer rendering complete
  - `annotationlayerrendered`: Annotation layer rendering complete
  - `pagerendered`: Complete page rendering finished
  - `pagerender`: Page rendering started

### Viewport
- **Purpose**: Define the visible area and scale of a PDF page
- **Role**: Coordinate positioning and scaling of page elements
- **Properties**:
  - Scale factor
  - Rotation
  - Dimensions
  - Transformation matrix

## Event System

### TextLayerRendered Event
- **Purpose**: Signal completion of text layer rendering
- **Role**: Coordinate component interactions
- **Payload**:
  - `source`: PDFPageView instance
  - `pageNumber`: Page number
  - `error`: Rendering error (if any)
- **Impact**:
  - Enables text highlighting
  - Updates search functionality
  - Enables accessibility features
  - Triggers struct tree rendering

### Event Bus
- **Purpose**: Central event communication system
- **Role**: Coordinate component interactions
- **Features**:
  - Event dispatch and subscription
  - Error propagation
  - Component coordination
  - Asynchronous event handling

## PDF.js Layers

### Canvas Layer
- **Definition**: The base layer that renders PDF content using HTML5 Canvas
- **Purpose**: Provides the visual foundation for PDF rendering
- **Key Features**:
  - High DPI support
  - Hardware acceleration
  - Page scaling and rotation
  - Background color handling

### Text Layer
- **Definition**: HTML overlay layer for text content
- **Purpose**: Enables text selection and accessibility
- **Key Features**:
  - Text selection
  - Search functionality
  - Screen reader support
  - Text highlighting

### Annotation Layer
- **Definition**: Layer for PDF annotations and form fields
- **Purpose**: Renders interactive elements
- **Key Features**:
  - Form fields
  - Links
  - Buttons
  - JavaScript actions

### Annotation Editor Layer
- **Definition**: Layer for editing annotations
- **Purpose**: Provides annotation editing tools
- **Key Features**:
  - Drawing tools
  - Text markup
  - Annotation creation
  - State management

### XFA Layer
- **Definition**: Layer for XML Forms Architecture
- **Purpose**: Renders dynamic forms
- **Key Features**:
  - Form elements
  - Validation
  - Data handling
  - Form submission

### Layer Order
- **Definition**: The sequence in which layers are rendered
- **Purpose**: Ensures proper visual hierarchy
- **Order**:
  1. Canvas Layer
  2. Text Layer
  3. Annotation Layer
  4. Annotation Editor Layer
  5. XFA Layer

### Layer Builder
- **Definition**: Class responsible for creating and managing a layer
- **Purpose**: Handles layer initialization and rendering
- **Key Features**:
  - Layer creation
  - Event handling
  - Resource management
  - State control

### Layer Integration
- **Definition**: The interaction between different layers
- **Purpose**: Coordinates layer behavior
- **Key Features**:
  - Event coordination
  - State management
  - Resource sharing
  - Error handling 