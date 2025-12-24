# Brush Format Technical Documentation (v0.3.0)

## Overview

Scribbles uses a zip-based brush file format (`.sbr` extension) to store and exchange custom brush definitions. This document describes the technical structure of the format, including the serialization of brush properties and image data.

## File Structure

### `.sbr` File Format

A `.sbr` file is a ZIP archive containing:

```
brushes.sbr
├── version.json          # Version information
├── content.json          # Brush definitions (compressed)
└── img/                  # Image data directory
    ├── img_0.png         # Texture/pattern images (optional)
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

## Brush Definitions

### content.json Structure

The `content.json` file contains an array of compressed brush objects:

```json
[
  {
    "scribbleBrushType": 0,
    "name": "My Solid Brush",
    "spacing": 30,
    "hardness": 0.8,
    "roundness": 1.0,
    "angle": 45
  },
  ...
]
```

## Brush Types

Each brush must include a `scribbleBrushType` field that determines which brush implementation to use. The available types are:

| Type ID | Name       | Description | Introduced |
|---------|-----------|-------------|-----------|
| 0       | Solid     | Simple circular brush with hardness control | v0.1.0 |
| 1       | Texture   | Brush with a custom tip image texture | v0.3.0 |
| 2       | Marker    | Soft-edged marker-style brush | v0.2.0 |
| 3       | Pattern   | Brush that tiles a pattern image along the stroke | v0.3.0 |
| 4       | WaterColor | Organic watercolor effect with multi-layer blending | v0.3.1 |
| -1      | Stiff     | Simulated brush with fiber characteristics (internal use) | v0.2.0 |

### Required Properties (All Brushes)

```typescript
{
  scribbleBrushType: number;    // Brush type ID
  name: string;                  // Display name
  spacing: number;               // Spacing between brush stamps (0-30)
}
```

## Brush Type Details

### Type 0: Solid Brush

A basic brush with circular shape and hardness control.

```typescript
{
  scribbleBrushType: 0,
  name: string;
  spacing: number;              // 0-30
  hardness: number;             // 0-1 (1 = hard, 0 = soft)
  roundness: number;            // 0-1 (1 = circular, 0 = flat)
  angle: number;                // 0-359 degrees
}
```

**Properties:**
- **hardness**: Controls edge hardness. 1.0 = sharp edges, 0.0 = very soft feathered edges
- **roundness**: Controls brush shape. 1.0 = perfect circle, 0.0 = horizontal line
- **angle**: Rotates the brush shape (useful with low roundness for calligraphic effects)

### Type 1: Texture Brush

**NEW in v0.3.0** - Uses a custom image as the brush tip.

```typescript
{
  scribbleBrushType: 1,
  name: string;
  spacing: number;              // 0-30
  antiAliasing: boolean;        // Anti-aliasing enabled
  brushTipImage: SerializedImageData;
}
```

**Properties:**
- **antiAliasing**: Enables smooth interpolation when scaling the brush tip
- **brushTipImage**: Grayscale or RGBA image used as the brush shape

### Type 2: Marker Brush

A soft marker-style brush with opacity control.

```typescript
{
  scribbleBrushType: 2,
  name: string;
  spacing: number;              // 0-30
  hardness: number;             // 0-1 (opacity blending)
}
```

**Properties:**
- **hardness**: Controls marker transparency and edge characteristics

### Type 3: Pattern Brush

Tiles a pattern image along the stroke path.

```typescript
{
  scribbleBrushType: 3,
  name: string;
  spacing: number;              // 0-30
  brushPatternImage: SerializedImageData;
  diameter: number;             // Pattern size in pixels (0-5)
}
```

**Properties:**
- **brushPatternImage**: Pattern image to tile along the stroke
- **diameter**: Size multiplier for the pattern

### Type 4: WaterColor Brush

**NEW in v0.3.1** - Organic watercolor effect using recursive polygon deformation and multi-layer rendering.

```typescript
{
  scribbleBrushType: 4,
  name: string;
  spacing: number;              // 0-30
  layers: number;               // 1-200 (default: 50)
  bleedRadius: number;          // 0-50 (default: 3)
  variance: number;             // 0-10 (default: 2)
}
```

**Properties:**
- **layers**: Number of rendering layers. More layers = more realistic blending but slower
- **bleedRadius**: Controls how far pigment spreads (unused in current implementation)
- **variance**: Controls irregularity of brush edges. Higher = more organic, wispy edges

**Algorithm Details:**
- Uses Gaussian random distribution (Box-Muller transform) for natural variation
- Applies recursive polygon deformation (midpoint displacement) to create organic edges
- Renders 3 layers per stroke point with inherited variance
- Each layer adds 0.08 opacity with 0.3× variance scaling per layer

## Serialized Image Data

Image data in brush definitions uses the `SerializedImageData` format:

```typescript
interface SerializedImageData {
  colorSpace: string;        // "srgb" or "display-p3"
  width: number;             // Image width in pixels
  height: number;            // Image height in pixels
  data: number[];            // Flat RGBA array [R, G, B, A, R, G, B, A, ...]
}
```

**Notes:**
- The `data` array contains RGBA values in sequence
- Alpha channel (A) represents the brush shape: 0 = transparent, 255 = opaque
- For texture brushes, the format is inverted: red channel (R) represents opacity
- Image size should be a power of 2 or square for optimal rendering (e.g., 64×64, 128×128)

## Compressed Format

When saved in a `.sbr` file, large properties are compressed:

### Image Compression

```json
{
  "type": "img",
  "value": "img_0.png"
}
```

The image is extracted to the `img/` directory and referenced by filename.

### JSON Compression

```json
{
  "type": "json",
  "value": "{...serialized JSON...}"
}
```

Complex nested structures are compressed as JSON strings.

## Format Conversion

### Importing Adobe Photoshop Brushes (.abr)

Scribbles can convert Photoshop brush files to the native format:

- **Computed brushes** (ABR type 1) → Solid brushes
- **Sampled brushes** (ABR type 2) → Texture brushes
- **Other types** → Solid brush (default fallback)

The conversion process:
1. Extracts brush metadata (name, hardness, roundness, spacing, angle)
2. Converts sampled brush tip images to grayscale via alpha channel
3. Creates equivalent Scribbles brush definitions

## Version Compatibility

- **v0.3.1**: Supports all brush types including WaterColor
- **v0.3.0**: Supports types 0-3 (no WaterColor support)
- **v0.2.x**: Supports types 0-2 only (no Pattern or WaterColor)
- **v0.1.x**: Supports types 0 only

Brushes created in newer versions should specify backward-compatible properties when targeting older versions.

**Note**: Texture (v0.3.0) and Pattern (v0.3.0) brushes require v0.3.0+. WaterColor (v0.3.1) requires v0.3.1+.

## Example: Complete Brush Definition

```json
{
  "scribbleBrushType": 4,
  "name": "Watercolor - Wet",
  "spacing": 5,
  "layers": 75,
  "bleedRadius": 5,
  "variance": 3.5
}
```

## See Also

- [Saving, Loading, and Exporting](Saving-Loading-and-Exporting.md)
- [Configuration](Configuration.md)
- [Community Resources](Community-Resources.md)
