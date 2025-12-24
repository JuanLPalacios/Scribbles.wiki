# Drawing Format Technical Documentation (v0.3.0)

## Overview

Scribbles uses a zip-based drawing file format (`.scribble` extension) to store multi-layer artwork. This document describes the technical structure of the format, including layer data serialization, compression, and storage mechanisms.

## File Structure

### `.scribble` File Format

A `.scribble` file is a ZIP archive containing:

```
drawing.scribble
├── version.json          # Version information
├── content.json          # Drawing structure and layers (compressed)
└── img/                  # Image data directory
    ├── img_0.png         # Layer image data
    ├── img_1.png
    └── ...
```

## Version Information

### version.json Structure

```json
{
  "version": 1,
  "subVersion": 1
}
```

- **version**: Major version number (currently 1)
- **subVersion**: Minor version number (currently 1)

## Drawing Structure

### content.json (Decompressed)

The `content.json` file contains the complete drawing definition:

```typescript
{
  "name": string;           // Drawing file name (without extension)
  "width": number;          // Canvas width in pixels
  "height": number;         // Canvas height in pixels
  "layers": Layer[];        // Array of layer objects
}
```

## Layer Structure

Each layer in the drawing contains:

```typescript
{
  "name": string;           // Layer display name
  "visible": boolean;       // Layer visibility flag
  "opacity": number;        // Layer opacity (0-1)
  "mixBlendMode": string;   // Blending mode
  "imageData": SerializedImageData;  // Pixel data
}
```

### Layer Properties

#### name
- Display name shown in the layer panel
- Used for saving/loading identification
- Can contain special characters

#### visible
- `true`: Layer is rendered in the output
- `false`: Layer is hidden but data is preserved

#### opacity
- Range: 0.0 (fully transparent) to 1.0 (fully opaque)
- Applied during compositing
- Persisted independently of pixel alpha values

#### mixBlendMode

The compositing mode used when rendering layers. Supported modes:

```typescript
type BlendMode = 
  | "normal"           // Standard alpha blending
  | "multiply"         // Darkens based on color
  | "screen"           // Lightens based on color
  | "overlay"          // Combination of multiply and screen
  | "darken"           // Keeps darker pixels
  | "lighten"          // Keeps lighter pixels
  | "color-dodge"      // Brightens by decreasing contrast
  | "color-burn"       // Darkens by increasing contrast
  | "hard-light"       // Like overlay with reversed layers
  | "soft-light"       // More subtle version of overlay
  | "difference"       // Subtracts colors
  | "exclusion"        // Similar to difference, lower contrast
  | "hue"              // Combines hue with color
  | "saturation"       // Combines saturation with color
  | "color"            // Applies color while preserving luminance
  | "luminosity";      // Applies luminance while preserving color
```

These correspond directly to CSS `mix-blend-mode` values.

#### imageData

```typescript
interface SerializedImageData {
  colorSpace: string;        // "srgb" or "display-p3"
  width: number;             // Image width in pixels
  height: number;            // Image height in pixels
  data: number[];            // Flat RGBA array [R, G, B, A, R, G, B, A, ...]
}
```

## Data Serialization

### Image Data Format

Each layer's pixel data is stored as a flat array of RGBA values:

```
data = [R₀, G₀, B₀, A₀, R₁, G₁, B₁, A₁, ..., Rₙ, Gₙ, Bₙ, Aₙ]
```

Where:
- **R, G, B**: Color channel values (0-255)
- **A**: Alpha channel (opacity, 0-255)
- **Total array length**: width × height × 4

### Example: 2×2 Red Pixel Layer

```json
{
  "colorSpace": "srgb",
  "width": 2,
  "height": 2,
  "data": [
    255, 0, 0, 255,    // Top-left: Red, opaque
    255, 0, 0, 255,    // Top-right: Red, opaque
    255, 0, 0, 255,    // Bottom-left: Red, opaque
    255, 0, 0, 255     // Bottom-right: Red, opaque
  ]
}
```

## Compression in ZIP

### Image Compression

Large image data arrays are extracted to the `img/` directory:

1. **In-memory format:**
   ```json
   { "imageData": { "colorSpace": "srgb", "width": 1024, "height": 1024, "data": [...] } }
   ```

2. **Compressed format:**
   ```json
   { "imageData": { "type": "img", "value": "img_0.png" } }
   ```

3. **Storage:** The image is converted to PNG and stored as `img/img_0.png`

### JSON Compression

Complex nested data is stored as compressed JSON strings:

1. **In-memory format:**
   ```json
   { "fibers": [...complex structure...] }
   ```

2. **Compressed format:**
   ```json
   { "fibers": { "type": "json", "value": "{...serialized...}" } }
   ```

## Complete Example

### Minimal Drawing (1024×1024, 1 Layer)

```json
{
  "name": "My Artwork",
  "width": 1024,
  "height": 1024,
  "layers": [
    {
      "name": "Background",
      "visible": true,
      "opacity": 1.0,
      "mixBlendMode": "normal",
      "imageData": {
        "type": "img",
        "value": "img_0.png"
      }
    }
  ]
}
```

### Complex Drawing (Multiple Layers with Effects)

```json
{
  "name": "Complex Illustration",
  "width": 2048,
  "height": 2048,
  "layers": [
    {
      "name": "Base Color",
      "visible": true,
      "opacity": 1.0,
      "mixBlendMode": "normal",
      "imageData": { "type": "img", "value": "img_0.png" }
    },
    {
      "name": "Shadows",
      "visible": true,
      "opacity": 0.7,
      "mixBlendMode": "multiply",
      "imageData": { "type": "img", "value": "img_1.png" }
    },
    {
      "name": "Highlights",
      "visible": true,
      "opacity": 0.5,
      "mixBlendMode": "screen",
      "imageData": { "type": "img", "value": "img_2.png" }
    },
    {
      "name": "Details",
      "visible": false,
      "opacity": 1.0,
      "mixBlendMode": "normal",
      "imageData": { "type": "img", "value": "img_3.png" }
    }
  ]
}
```

## Storage Mechanisms

### File Storage

Drawings are exported as `.scribble` files using `SDRW.binary()`:

```typescript
const blob = await SDRW.binary(drawingState);
saveAs(blob, "drawing.scribble");  // Downloads the file
```

### Local Storage

Drawings are also saved to browser localStorage in chunks:

1. **Session storage** (`session-*` keys):
   - Automatically saved after each action
   - Single most recent drawing
   - Lost when browser data is cleared

2. **File storage** (`file-{key}-*` keys):
   - Explicitly saved by user
   - Multiple saved drawings
   - Persists across sessions

**Storage Details:**
- Data is converted to base64 data URI format
- Split into 10KB chunks to fit localStorage limits (5-10MB total)
- Each chunk stored with prefix: `file-{uniqueID}-{chunkNumber}` or `session-{chunkNumber}`

### Loading from Storage

```typescript
// Reconstruct base64 data URI from chunks
let dataURI = '';
for (let i = 0; i < chunks; i++) {
  dataURI += localStorage.getItem(`file-${key}-${i}`);
}

// Load drawing
const drawingState = await SDRW.jsonObj(dataURI.split(',')[1]);
```

## Compatibility

### Version History

- **v0.3.0**: Current format with full blend mode support
- **v0.2.x**: Same format structure, may lack newer blend modes
- **v0.1.x**: Basic format, limited blend mode support

### Layer Limitations

| Property | Min | Max | Default |
|----------|-----|-----|---------|
| Canvas width | 1 | 8192 | 512 |
| Canvas height | 1 | 8192 | 512 |
| Layers per drawing | 1 | ∞* | 1 |
| Layer opacity | 0.0 | 1.0 | 1.0 |
| Layer name length | 1 char | 256 chars | "Layer" |

*Practical limit depends on available memory and localStorage quota

## Format Validation

When loading a `.scribble` file, the following validations occur:

```typescript
// All required properties must match expected types
if (typeof name !== 'string') throw Error('Invalid name');
if (typeof width !== 'number') throw Error('Invalid width');
if (typeof height !== 'number') throw Error('Invalid height');
if (!Array.isArray(layers)) throw Error('Invalid layers');

// Each layer must be valid
layers.forEach(layer => {
  if (typeof layer.name !== 'string') throw Error('Invalid layer name');
  if (typeof layer.visible !== 'boolean') throw Error('Invalid visibility');
  if (typeof layer.opacity !== 'number') throw Error('Invalid opacity');
  if (!isBlendMode(layer.mixBlendMode)) throw Error('Invalid blend mode');
  if (!isSerializedImageData(layer.imageData)) throw Error('Invalid image data');
});
```

## Performance Considerations

### File Size

Typical file sizes (2048×2048 canvas):
- Single layer: 4-12 MB (PNG compression)
- 5 layers: 20-60 MB
- 10 layers: 40-120 MB

### Memory Usage

When loading:
- Drawing state: ~64MB for 4× layer count (raw pixel data)
- Working buffers: Additional 32-64MB for rendering

### Optimization Tips

1. **Merge layers** when not needed for further editing
2. **Reduce canvas size** for smaller artworks
3. **Export to PNG** for final output (smaller file size)
4. **Clear undo history** before saving if space is critical

## See Also

- [Saving, Loading, and Exporting](Saving-Loading-and-Exporting.md)
- [Brush Format Documentation](Brush-Format-v0.3.0.md)
- [Tools Reference](Tools.md)
