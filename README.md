# STL Viewer

Open binary and ASCII STL files in your browser. The entire viewer fits in one HTML file, works offline, and keeps your models on your device.

## Quick start

1. Open [stl_viewer.html](./stl_viewer.html) on GitHub and click **Download raw file**.
2. Double-click the downloaded file to open it in a modern browser with WebGL 2 support.
3. Drop an STL file into the window or click **Open** to select one.

No installation, local server, or additional packages are required.

## Controls

| Action | Control |
| --- | --- |
| Rotate | Drag with the left mouse button |
| Pan | Drag with the right mouse button |
| Zoom | Scroll the mouse wheel |
| Restore the isometric view | Click **Reset** |

Choose from seven preset views. For a top-down view without perspective distortion, select **Top** and **Orthographic**.

Use the sidebar to change the model color, switch between flat and smooth shading, or toggle the wireframe, ground grid, bounding box, and coordinate axes. On smaller screens, click **Details** to open the sidebar.

## Measurements

The viewer reports the triangle count, dimensions, surface area, and volume. STL files do not specify units, so the viewer treats coordinates as millimeters.

For open meshes, the viewer displays **Unavailable** for volume. Self-intersections and overlapping solids can produce inaccurate volumes even for closed meshes.

## License

STL Viewer is available under the [MIT License](./LICENSE). The HTML file includes [Three.js](https://threejs.org/), OrbitControls, and their MIT license notice.
