# Tools

## Draw
Use this tool to create lines and freehand strokes, keyboard shortcut (B).
 - **brush**: selected brush.
 - **brush width**: regardless of brush the brush width is a normalized measure and displayed as reference guide next to the slider.
 - **color**: color used for the stroke.
 - **alpha**: in broad terms is the opacity/transparency 100% means total opacity but if the brush is non additive means the maximum opacity:
![draw non additive brush alpha](./images/draw-2-1.jpg)
while in additive brushes it means the added value per stoke pass.
![draw brush alpha](./images/draw-2-2.jpg)

## Erase
Remove unwanted parts of your drawing. Adjust the eraser size for precise control, keyboard shortcut (E).
 - **brush**: selected brush.
 - **brush width**: regardless of brush the brush width is a normalized measure and displayed as reference guide next to the slider.
 - **alpha**: in broad terms is the subtracted opacity/transparency 100% means total erasure:
![100% alpha stroke](./images/erase-1-1.jpg)
while
![40% alpha stroke](./images/erase-1-2.jpg)
but if the brush is non additive means the maximum opacity subtracted:
![erase non additive brush alpha](./images/erase-2-1.jpg)
while in additive brushes it means the subtracted opacity per stoke pass.
![erase additive brush alpha](./images/erase-2-2.jpg)

## Fill
Quickly fill enclosed areas with color. Tap inside the area you want to fill, keyboard shortcut (F).
![closed jigsaw puzzle silhouette ](./images/fill-1.jpg)
![filled in jigsaw puzzle shape](./images/fill-3.jpg)
 - **color**: color used for the filled in patch.
 - **alpha**: is the opacity of the filled in patch.
 - **tolerance**: refers to the degree of difference tolerated from the initial color as part of the color patch.
![rim left behind caused by using 0% tolerance](./images/fill-2.jpg)
![rim disappears by incising the tolerance to 60%](./images/fill-3.jpg)

## Smear
Blend colors and create smooth transitions. Drag your finger across the areas you want to smear, keyboard shortcut (S).
 - **alpha**: is the opacity of carried over by the smear tool.
 - **hardness**: refers to the degree of the sharpness/smudging the smear will show.

![smear comparison for harness 0%, 50% and 100%, an alpha 25% and 100% permutations](./images/smear.gif)

## Cut
Manipulate specific parts of your artwork, keyboard shortcut (C):

### Rectangular Cut
![rectangle cut in action](./images/rect-cut.gif)
1. select the rectangle cut fom thl lower options.
2. Tap and drag to create a rectangular selection.
3. Use the on-screen controls to move, scale, or rotate the selected area.

### Lasso Cut
![lasso cut in action](./images/laso-cut.gif)
1. select the lasso cut fom thl lower options.
2. Draw a freeform shape around the area you want to select.
3. Use the on-screen controls to move, scale, or rotate the selected area.

### Move
drag the selection box to move it around and by taping or clicking outside the selection the changes are applied.

### Scale
![scale controls](./images/scaling.gif)
using the on-screen controls to scale with height or both by using th corner controls.

### Rotate/Skew
![rotate/skew controls](./images/rotate.gif)
 by double taping on mobile or clicking on desktop on the selection you can switch to rotate and skewing controls using the on-screen controls to skew on the x or y axis or the corner controls to rotate, by double taping again you return to the scale controls.
 
## Color Dropper
![Color picker/color dropper](./images/dropper.jpg)
pick a color from the sketch, it can be selected from the current palette click on the plus button an then on the dropper icon, keyboard shortcut (O).
![Color dropper zoom highlight](./images/dropper-zoom.jpg)
zoom highlight will show the pixel for better precision.

## Layer Management
"Layers" icon to open the layer panel is in the lower right corner of the screen.

### Creating and Managing Layers
![Layer menu](./images/layer-menu.jpg)
- Tap the "Layers" icon to open the layer panel.
- Add new layers by tapping the "+" button.
- Reorder layers by using the up or down buttons in the list.
- Remove the current selected layer using the trash can button.
- Merge down layers by selecting the layer to be merged and taping the push down icon.

### Layer Opacity
Adjust the opacity of each layer:
1. Select the layer in the layer panel.
2. Use the opacity slider to set the desired transparency level (0-100%).

### Compositing Operations
Change how layers interact with each other:
1. Select a layer in the layer panel.
2. Tap the "Blend Mode" option.
3. Choose from various modes like Normal, Multiply, Screen, Overlay, etc.