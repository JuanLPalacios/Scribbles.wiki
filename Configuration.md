# Configuration
![config menu](./images/config.jpg)

## Brushes
### Creating Custom Brushes
1. from the Main Menu open the config menu.
2. form the config menu press the "Edit Brushes" button.
3. Press the plus icon to create a new brush.
4. Choose the brush type and customize its properties.
5. Save your new brush to use it in your projects.
6. additionally you can export your brushes to share with others.

### Brush Types

#### Solid Brushes

Create sharp lines with solid colors non additive alpha/opacity.
![solid brush](./images/solid-brush.jpg)
- **Roundness**: is the ratio between the its thinnest angle to its thickest angle.
- **Hardness**: ratio of radial gradient applied to the stroke borders.
- **Angle**: angle of the orientation of the thickest radius of the brush tip in degrees.
- **Spacing**: the distance between points to be smoothed into curved strokes in  pixels.

#### Marker Brushes

Simulate marker like pens, with a additive alpha/opacity.
![marker brush](./images/marker-2.jpg)
- **Hardness**: ratio of radial gradient applied to the stroke borders.
- **Spacing**: the distance between points to be smoothed into curved strokes in  pixels.

#### Texture Brushes
Add natural textures to your strokes like paint brushes or stamps.
![texture brush](./images/texture-brush-1.jpg)
- **Tip**: texture image used as a brush tip, the RGB channels are ignored, only the alpha chanel is used.
- **Spacing**: the distance between points of the texture to be stamped, 0 meaning it will be used as a continues stroke.
- **Anti aliasing**: this defines if anti-aliasing will be used when scaling the brush tip.

#### Pattern Brushes
Create brush with repeating pattern texture.
![pattern brush](./images/pattern-brush.jpg)
  - **Pattern**: texture image used as tiled pattern and is not scaled with the brush width, the RGB channels are ignored, only the alpha chanel is used.
  - **Hardness**: ratio of radial gradient applied to the stroke borders.
  - **Spacing**: the distance between points to be smoothed into curved strokes in  pixels.

### Importing Custom Brushes
Add new brushes to your collection:
1. Tap the "Import" button in the brush panel.
2. Select an .sbr or .abr file you want to import.[*](#-abr-is-supported-up-to-version-6)
3. The new brush will appear in your brush list.

##### * .abr is supported up to version 6.

## Palettes
![solid brush](./images/palettes.jpg)
1. from the Main Menu open the config menu.
2. form the config menu press the "Change palette" button.

the current palette will always be placed as the first element in the list, you can manage the current palette in use or edit the palette list or the colors on a palette.