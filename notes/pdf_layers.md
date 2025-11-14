# PDF.js Layers Overview

## Layer Architecture

PDF.js uses a layered approach to render PDF content, with each layer serving a specific purpose. The layers are rendered in a specific order to ensure proper visual hierarchy and functionality.

## Layer Order

From bottom to top, the layers are rendered in this order:

```mermaid
graph TD
    A[Canvas Layer] --> B[Text Layer]
    B --> C[Annotation Layer]
    C --> D[Annotation Editor Layer]
    D --> E[XFA Layer]
```

## Layer Components

### 1. Canvas Layer
- **Purpose**: Renders the base PDF content as a canvas
- **File**: `web/pdf_page_view.js`
- **Key Features**:
  - High DPI support
  - Hardware acceleration
  - Page scaling and rotation
  - Background color handling
- **Technical Details**:
  - Uses HTML5 Canvas for rendering
  - Supports CSS transforms for scaling
  - Handles device pixel ratio

### 2. Text Layer
- **Purpose**: Provides text selection and accessibility
- **File**: `web/text_layer_builder.js`
- **Key Features**:
  - Text selection
  - Search functionality
  - Accessibility support
  - Text highlighting
- **Technical Details**:
  - HTML overlays matching PDF text
  - CSS transforms for positioning
  - Stream-based text processing
  - Performance optimization limits

### 3. Annotation Layer
- **Purpose**: Renders PDF annotations and form fields
- **File**: `web/annotation_layer_builder.js`
- **Key Features**:
  - Interactive form fields
  - Links and buttons
  - PDF annotations
  - JavaScript actions
- **Technical Details**:
  - HTML elements for annotations
  - Event handling for interaction
  - Form field validation
  - Annotation storage

### 4. Annotation Editor Layer
- **Purpose**: Enables editing of annotations
- **File**: `web/annotation_editor_layer_builder.js`
- **Key Features**:
  - Annotation creation
  - Annotation editing
  - Drawing tools
  - Text markup
- **Technical Details**:
  - Interactive editing tools
  - Drawing layer integration
  - Event handling
  - State management

### 5. XFA Layer
- **Purpose**: Renders XFA (XML Forms Architecture) forms
- **File**: `web/xfa_layer_builder.js`
- **Key Features**:
  - Dynamic form rendering
  - Form validation
  - Custom form elements
  - Form submission
- **Technical Details**:
  - XFA form processing
  - Custom form elements
  - Form data handling
  - Validation rules

## Layer Integration

### Layer Management
```javascript
// Layer order definition in PDFPageView
const LAYERS_ORDER = new Map([
  ["canvasWrapper", 0],
  ["textLayer", 1],
  ["annotationLayer", 2],
  ["annotationEditorLayer", 3],
  ["xfaLayer", 3],
]);
```

### Layer Rendering
```javascript
// Layer rendering sequence
async draw() {
  // 1. Render canvas layer
  await this.#renderCanvas();
  
  // 2. Render text layer
  await this.#renderTextLayer();
  
  // 3. Render annotation layer
  await this.#renderAnnotationLayer();
  
  // 4. Render annotation editor layer
  await this.#renderAnnotationEditorLayer();
  
  // 5. Render XFA layer if needed
  if (this.pdfPage.isPureXfa) {
    await this.#renderXfaLayer();
  }
}
```

## Special Notes

### Layer Dependencies
- Text layer requires canvas layer for positioning
- Annotation layer may depend on text layer for text selection
- XFA layer is only used for XFA forms
- Annotation editor layer requires annotation layer

### Performance Considerations
- Each layer adds to the page's memory footprint
- Layers can be enabled/disabled based on needs
- Text layer has a maximum element limit
- Canvas layer supports hardware acceleration

### Accessibility
- Text layer provides screen reader support
- Annotation layer handles form field accessibility
- XFA layer includes ARIA attributes
- Layer order affects tab order

## Usage Examples

### Basic Layer Setup
```javascript
const pdfPageView = new PDFPageView({
  textLayerMode: TextLayerMode.ENABLE,
  annotationMode: AnnotationMode.ENABLE_FORMS,
  // Other options...
});
```

### Layer Control
```javascript
// Enable/disable specific layers
pdfPageView.textLayer?.hide();
pdfPageView.annotationLayer?.show();

// Check layer state
const hasTextLayer = !!pdfPageView.textLayer;
const hasAnnotations = pdfPageView.hasEditableAnnotations();
```

### Layer Events
```javascript
eventBus.on("textlayerrendered", (evt) => {
  // Text layer rendering complete
});

eventBus.on("annotationlayerrendered", (evt) => {
  // Annotation layer rendering complete
});
```

## Next Steps

1. Review layer implementation details:
   - [Canvas Layer](../web/pdf_page_view.js)
   - [Text Layer](../web/text_layer_builder.js)
   - [Annotation Layer](../web/annotation_layer_builder.js)
   - [Annotation Editor Layer](../web/annotation_editor_layer_builder.js)
   - [XFA Layer](../web/xfa_layer_builder.js)

2. Explore layer customization:
   - Layer styling
   - Event handling
   - Performance optimization
   - Accessibility features

3. Study layer interaction:
   - Event coordination
   - State management
   - Resource cleanup
   - Error handling 