# Precision mini vise · real-time mesh

![Three-quarter view of the navy vise, showing its two jaws, steel rails and adjustment handle](game-prop.jpg)

I adapted my [studio-rendering model](../README.md) to a 7,860-triangle prop in Blender. The two jaws keep their toothed inserts and the rails and screw remain visible between them. The first image shows the exported GLB after reimport into Blender. The wireframe below shows the triangle edges on the same prop.

![Wireframe from the same camera](wireframe.jpg)

## Surface and UVs

The prop uses seven regions of a 2048 × 2048 base-color sheet. The two rows shown below include an etched scale and leave one spare region for a striped insert. The lower half of the sheet is reserved. I kept the materials in an eight-layer, editable PSD and exported base color and a separate roughness/metallic texture. I assembled the PSD with scripts for this study. The navy powder-coat layer uses an original generated swatch.

![Material samples, including navy paint, brushed steel, copper, graphite and an etched scale](material-swatches.jpg)

![UV triangles decoded from the exported mesh, showing the seven occupied regions and one spare region](uv-layout.png)

Three vertex-color masks distinguish the paint that can change color (red), small indicator accents (green) and recessed graphite surfaces (blue). This is an independent Blender portfolio study. I rendered the materials in Blender and reimported both the FBX and GLB there. I haven’t tested the prop in Unity or shipped it in a game.
