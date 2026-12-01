# Tee Studio

A browser-based 3D T-shirt design studio that lets you customise a shirt, position artwork across multiple print areas, preview the result on a 3D model, and export production-ready artwork and presentation assets.

Tee Studio runs as a standalone HTML application. The 3D shirt model is embedded in the HTML file, while Three.js and its GLTF loader are loaded from public CDNs.

## Features

### 3D T-shirt preview
- Interactive 3D T-shirt rendered with Three.js.
- Rotate the shirt by dragging the model.
- Zoom in and out using the mouse wheel or trackpad.
- Switch between front, right, back, and left views.
- Enable automatic rotation for a turntable-style preview.
- Save the current 3D view as a PNG image.
- Embedded GLB model data, so a separate model file is not required.

### Shirt customisation
- Choose from preset shirt colours or use the custom colour picker.
- Design four separate print areas:
  - Front
  - Back
  - Right sleeve
  - Left sleeve
- Upload multiple image files to a print area.
- Drag and position artwork inside the print-area preview.
- Resize and rotate selected artwork using on-canvas handles.
- Fine-tune size, rotation, and horizontal/vertical position with sliders.
- Flip artwork horizontally.
- Change the stacking order by bringing a design forward or sending it back.
- Select individual designs from the layer thumbnails.
- Delete a selected design or restore its original image.

### Background removal
- Select a colour directly from an uploaded image to make similar pixels transparent.
- Adjust the removal strength with the tolerance control.
- Optionally restrict removal to the connected area around the selected point.
- Restore the original uploaded image at any time.

### Export options
- Export the current 3D view as PNG, WebP, or JPG.
- Choose output height (1080, 1440, or 2160 px).
- Choose square (1:1), portrait (4:5), or landscape (16:9) output.
- Choose a transparent, white, studio-grey, or black backdrop.
- Export front, back, and side views together in a ZIP archive.
- Export print-area PNG files and the texture atlas in a ZIP archive.
- Record a rotating product preview as MP4 or WebM when supported by the browser.
- Generate a 360-degree image sequence (36 or 72 frames) in a ZIP archive.
- Export a standalone interactive 3D viewer as an HTML file for embedding on a website.

## Getting started

### Requirements
- A modern desktop or mobile browser with WebGL support.
- An internet connection to load Three.js, the GLTF loader, and the Google Font.
- JavaScript enabled.
- For video recording, a browser that supports the requested `MediaRecorder` format. Chrome generally provides the broadest support.

### Run locally
1. Download or clone this project.
2. Keep the HTML file intact; the 3D shirt model is embedded inside it.
3. Open `Tee Studio – design your T-shirt in 3D.html` in a modern browser.
4. Wait for the 3D shirt to finish loading.
5. Start designing.

No build step, package installation, local server, or backend is required for the basic application.

> If your browser restricts local-file behaviour or an export does not work as expected, serve the HTML file through a local development server or static web host.

## How to use

### 1. Customise the shirt
Choose a preset colour in the **Shirt colour** section, or use the colour picker to select a custom colour. The 3D preview updates to show the selected colour.

### 2. Choose a print area
Select **Front**, **Back**, **Right sleeve**, or **Left sleeve** under **Print area**. Each area has its own independent set of artwork layers.

### 3. Add artwork
Click **Upload image** and select one or more image files. You can also drag image files onto the print-area preview.

### 4. Position and edit artwork
Select a design from the layer thumbnails or click it in the print-area preview.

- Drag the design to reposition it.
- Drag a corner handle to resize it.
- Use the round handle above the design to rotate it.
- Hold **Shift** while rotating to snap the angle in 15-degree increments.
- Use the mouse wheel over the print preview to resize the selected design.
- Use the sliders for precise size, rotation, and position adjustments.

Use **Flip**, **Bring forward**, and **Send back** to adjust the selected layer. Use **Delete design** to remove it.

### 5. Remove an image background
With a design selected:
1. Click the background colour in the image preview under **Remove background**.
2. Adjust **Strength** to control how much of a similar colour is removed.
3. Enable **Only the connected area** if you want removal limited to the connected region around the selected pixel.
4. Select **Restore original** to undo the background removal for that design.

Background removal is colour-based; it is not an AI subject-selection tool. Results depend on the image and the selected colour.

### 6. Preview the shirt
Drag on the 3D model to rotate it. Use the view buttons to jump to a particular side, or enable **Auto-spin** to rotate continuously.

### 7. Export your work
Choose the desired output settings in the **Export** section, then select the export type you need:

| Export | Result |
|---|---|
| Current view | One rendered image of the current 3D view |
| Front / back / sides | A ZIP containing four rendered views |
| Print files + texture | A ZIP containing print-area PNGs for areas with designs, plus the texture atlas |
| Record turntable | A rotating MP4 or WebM video, depending on browser support |
| Interactive 3D viewer | A self-contained HTML viewer with the shirt model and current texture embedded |
| 360° image sequence | A ZIP of 36 or 72 sequential images and an `info.json` file |

The **Download print file** button in the print-area section exports the currently selected print area's PNG.

## Embedding the interactive viewer

After exporting the interactive viewer, upload `tee-viewer.html` to your website. You can embed it with an iframe:

```html
<iframe
  src="tee-viewer.html"
  title="Interactive 3D T-shirt preview"
  style="width: 100%; height: 600px; border: 0;"
  allowtransparency="true">
</iframe>
```

Change the `src` value to the path where you host the exported viewer.

## Technology

- **HTML5** — application structure.
- **CSS** — responsive layout, controls, and light/dark colour schemes.
- **JavaScript** — design editing, image processing, and export workflows.
- **Three.js r128** — real-time 3D rendering.
- **GLTFLoader** — loading the embedded GLB shirt model.
- **Canvas API** — print-area composition, texture generation, image processing, and image exports.
- **MediaRecorder API** — turntable video recording.
- **WebGL** — hardware-accelerated 3D rendering.

## Project structure

The application is delivered as a single HTML file:

```text
Tee Studio/
└── Tee Studio – design your T-shirt in 3D.html
```

The HTML file contains the page markup, styles, JavaScript logic, and embedded 3D model data. Third-party libraries and the font are loaded externally at runtime.

## Browser and performance notes

- WebGL must be available for the 3D preview.
- Rendering quality and texture resolution are adjusted according to the browser's reported WebGL capabilities.
- Large or high-resolution artwork can use substantial memory; for smoother editing, use appropriately sized image files.
- Video export depends on browser and codec support. If MP4 is unavailable, try WebM.
- Transparent backgrounds are supported for still-image exports. Video recording uses a solid background.
- The exported interactive viewer loads Three.js and the GLTF loader from CDNs, so it also requires an internet connection.

## Privacy

The application is client-side and does not include an application backend or account system. Uploaded artwork is processed in the browser for editing and export. The HTML references external CDNs for its rendering libraries and Google Fonts; those services may receive normal network request information when the application loads.

## Credits

Created by **Shivanshu Agarwal**.
