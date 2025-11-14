# TextLayerRendered Event Analysis

## 1. Event Dispatch

The `textlayerrendered` event is dispatched in `PDFPageView.#renderTextLayer()` after the text layer rendering process completes:

```javascript
async #renderTextLayer() {
  if (!this.textLayer) {
    return;
  }

  let error = null;
  try {
    await this.textLayer.render(this.viewport);
  } catch (ex) {
    if (ex instanceof AbortException) {
      return;
    }
    console.error(`#renderTextLayer: "${ex}".`);
    error = ex;
  }
  this.#dispatchLayerRendered("textlayerrendered", error);
}
```

The event is dispatched through the `#dispatchLayerRendered` method:

```javascript
#dispatchLayerRendered(name, error) {
  this.eventBus.dispatch(name, {
    source: this,
    pageNumber: this.id,
    error,
  });
}
```

## 2. Event Payload

The event payload contains:
- `source`: The `PDFPageView` instance that dispatched the event
- `pageNumber`: The page number where the text layer was rendered
- `error`: Any error that occurred during rendering (null if successful)

## 3. Impact on Different Components

### 3.1 Text Layer Components
- **TextLayerBuilder**: 
  - Enables text highlighting after rendering
  - Enables accessibility features
  - Attaches mouse event listeners for text selection

### 3.2 Search and Find Functionality
- **PDFFindController**:
  - Updates text layer matches after rendering
  - Enables text highlighting for search results
  - Coordinates scrolling to found text

### 3.3 Accessibility Features
- **TextAccessibilityManager**:
  - Enables screen reader support
  - Updates text mapping for accessibility
  - Coordinates with text selection

### 3.4 Page Rendering Flow
- **PDFPageView**:
  - Triggers struct tree layer rendering
  - Coordinates with other layer rendering events
  - Manages page rendering state

## 4. Event Sequence

```mermaid
sequenceDiagram
    participant PDFPageView
    participant TextLayer
    participant EventBus
    participant FindController
    participant AccessibilityManager
    
    PDFPageView->>TextLayer: render(viewport)
    TextLayer-->>PDFPageView: render complete
    PDFPageView->>EventBus: dispatch("textlayerrendered")
    EventBus->>FindController: update text matches
    EventBus->>AccessibilityManager: enable features
    PDFPageView->>PDFPageView: renderStructTreeLayer()
```

## 5. Key Technical Concepts

### 5.1 Event-Driven Architecture
- The event system coordinates rendering completion
- Components can react to text layer availability
- Enables asynchronous rendering coordination

### 5.2 Error Handling
- Errors during rendering are captured and reported
- Components can handle rendering failures
- AbortException is handled separately

### 5.3 Performance Considerations
- Text layer rendering is asynchronous
- Large documents are handled efficiently
- Memory management through cleanup

## 6. Usage Examples

### 6.1 Listening for Text Layer Rendering
```javascript
eventBus.on("textlayerrendered", evt => {
  const { source, pageNumber, error } = evt;
  if (error) {
    console.error(`Text layer rendering failed: ${error}`);
    return;
  }
  // Handle successful text layer rendering
});
```

### 6.2 Coordinating with Other Features
```javascript
// After text layer is rendered
if (this.textLayer) {
  this.highlighter?.enable();
  this.accessibilityManager?.enable();
  this.#bindMouse(endOfContent);
}
```

## 7. Special Notes

### 7.1 Error Handling
- The event includes error information for debugging
- AbortException is handled separately to prevent error events
- Components should check for errors before proceeding

### 7.2 Performance
- Text layer rendering is part of the larger page rendering process
- The event helps coordinate rendering completion
- Components can optimize their operations based on rendering state

### 7.3 Accessibility
- The event signals when text is available for screen readers
- Accessibility features are enabled after rendering
- Text mapping is updated for proper accessibility support 