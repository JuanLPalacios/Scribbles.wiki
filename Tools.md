# Tools

## Draw (B)
The Draw tool lets you create lines and freehand strokes. Access it quickly using the keyboard shortcut 'B'.

### Settings
- **Brush**: Choose from available brush styles
- **Brush Width**: Adjust stroke size using a normalized scale shown next to the slider
- **Color**: Select the stroke color
- **Alpha**: Controls opacity/transparency
  - Non-additive brushes: Alpha sets maximum opacity per stroke
    ![draw non additive brush alpha](./images/draw-2-1.jpg)
  - Additive brushes: Alpha determines opacity added with each pass
    ![draw brush alpha](./images/draw-2-2.jpg)

## Erase (E)
Remove parts of your artwork with precision using the Eraser tool. Access it using the keyboard shortcut 'E'.

### Settings
- **Brush**: Select eraser brush style
- **Brush Width**: Adjust eraser size using normalized scale
- **Alpha**: Controls erasing strength
  - 100% alpha results in complete erasure:
    ![100% alpha stroke](./images/erase-1-1.jpg)
  - Lower alpha values create partial transparency:
    ![40% alpha stroke](./images/erase-1-2.jpg)
  - Non-additive brushes show maximum opacity subtracted:
    ![erase non additive brush alpha](./images/erase-2-1.jpg)
  - Additive brushes show subtracted opacity per stroke pass:
    ![erase additive brush alpha](./images/erase-2-2.jpg)

## Fill (F)
Quickly fill enclosed areas with color. Simply tap inside the target area. Access using keyboard shortcut 'F'.

![closed jigsaw puzzle silhouette ](./images/fill-1.jpg)
![filled in jigsaw puzzle shape](./images/fill-3.jpg)

### Settings
- **Color**: Choose fill color
- **Alpha**: Set fill opacity
- **Tolerance**: Controls how strictly the tool matches adjacent colors
  - Low tolerance (0%) may leave unfilled edges:
    ![rim left behind caused by using 0% tolerance](./images/fill-2.jpg)
  - Higher tolerance (60%) helps prevent gaps:
    ![rim disappears by incising the tolerance to 60%](./images/fill-3.jpg)

## Smear (S)
Blend colors and create smooth transitions by dragging across the canvas. Access using keyboard shortcut 'S'.

### Settings
- **Alpha**: Controls the amount of color picked up and blended
- **Hardness**: Adjusts blend edge quality
  - 0%: Soft, diffused edges
  - 100%: Sharp, defined edges

![smear comparison for harness 0%, 50% and 100%, an alpha 25% and 100% permutations](./images/smear.gif)

## Cut (C)
Manipulate specific areas of your artwork using selection tools. Access using keyboard shortcut 'C'.

### Selection Types
1. **Rectangular Cut**
   ![rectangle cut in action](./images/rect-cut.gif)
   - Drag to create a rectangular selection
   - Use on-screen controls for transformation

2. **Lasso Cut**
   ![lasso cut in action](./images/laso-cut.gif)
   - Draw a freeform selection boundary
   - Use on-screen controls for transformation

### Transform Controls
- **Move**: Drag selection to reposition
- **Scale**: 
  ![scale controls](./images/scaling.gif)
  - Use corner handles to scale proportionally
  - Use edge handles to scale in one dimension
- **Rotate/Skew**:
  ![rotate/skew controls](./images/rotate.gif)
  - Double-tap/click to toggle rotate/skew mode
  - Use corner handles to rotate
  - Use edge handles to skew on X/Y axis
  - Double-tap/click again to return to scale mode

## Color Dropper (O)
Sample colors from your artwork using the Color Dropper tool. Access using keyboard shortcut 'O'.

![Color picker/color dropper](./images/dropper.jpg)

### Usage
1. Select from current palette or click the plus button
2. Click the dropper icon
3. Use zoom highlight for pixel-perfect sampling:
   ![Color dropper zoom highlight](./images/dropper-zoom.jpg)

## Layer Management
Access the layer panel using the Layers icon in the lower right corner.

![Layer menu](./images/layer-menu.jpg)

### Basic Operations
- Create new layers: Tap "+" button
- Reorder layers: Use up/down arrows
- Delete layers: Select layer and tap trash icon
- Merge down: Select layer and tap merge icon

### Layer Properties
- **Opacity**: Adjust transparency (0-100%)
- **Blend Modes**: Change layer interactions
  - Available modes: Normal, Multiply, Screen, Overlay, etc.