<h1 align="center">Ventuz - Real-Time 3D Graphics and Broadcast Presentation on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat&labelColor=24292e" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-7e57c2?style=flat&labelColor=24292e" alt="Version 2026.1"></p>

<p align="center"><i>Ventuz - real-time 3D graphics, broadcast presentation, node-based scene composition, live event visuals</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Ventuz on Windows, reference page banner" width="100%"></p>

<h2 align="center">🖱️ Install Guide for Windows 10/11</h2>

<p align="center">
  <a href="https://doganlei76.github.io/ventuz/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Ventuz

Ventuz is a real-time 3D presentation suite from Ventuz Technology for Windows. It combines node-based scene composition, timeline animation, and live data binding to build interactive broadcast graphics and live event visuals.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2 or later |
| CPU | Quad-core Intel Core i5 | 8-core Intel Core i7 or AMD Ryzen 7 |
| RAM | 16 GB | 32 GB or more |
| GPU | DirectX 11 capable, 4 GB VRAM | DirectX 12, 8 GB VRAM or higher |
| Storage | 20 GB free on SSD | 100 GB free NVMe SSD |
| Rendering | Single display output | Multi-GPU or Nvidia Quadro Sync supported |

## Recipes

### Recipe 1: Create and preview a scene hierarchy

Build a new 3D scene and confirm it renders in the viewport before adding assets.

1. Launch Ventuz Designer and choose File > New Project, then pick the default template.
2. In the Scene Tree, right-click the Root node and select Add Node > Geometry > Cube.
3. Click the Renderer tab and verify the cube appears in the viewport with default lighting.
4. Adjust the cube's Position and Scale in the Properties panel to confirm live updates.

**Gotcha:** A scene saved without a Renderer assigned opens blank in Presentation mode until you bind an output.

### Recipe 2: Wire a node graph for an interactive animation

Connect a mouse input to a rotation node so the scene reacts to pointer movement.

1. Open the Node Editor with View > Node Editor.
2. Drag a Mouse Input node from the Inputs category into the graph.
3. Add a Rotation node and connect Mouse X to Rotation Y.
4. Bind the Rotation output to your cube's Transform input and run Preview.

**Gotcha:** Unconnected input sockets fall back to their last value, so a missing link can look like a frozen animation rather than an error.

### Recipe 3: Import a 3D asset and fix its scale

Bring an FBX model into the scene and correct unit mismatches.

1. Right-click the Assets panel and select Import, then choose your .fbx file.
2. Drag the asset into the Scene Tree under Root.
3. Open the Transform panel and compare the bounding box against the cube from Recipe 1.
4. Set the Scale value to match the scene's units, then freeze the transform.

**Gotcha:** FBX files exported in centimeters import at 100x scale, so check the import units before editing transforms by hand.

### Recipe 4: Bind live data to a text element

Drive an on-screen label from an external data source.

1. Add a Text node under a 2D layer in the Scene Tree.
2. Open the Data panel and create a new Data Source of type JSON or REST.
3. Map a field from the data response to the Text node's Content input.
4. Set the refresh interval in the Data Source properties and preview the binding.

**Gotcha:** Data bindings evaluate on the render thread, so a slow endpoint can stall the whole scene unless you enable asynchronous fetch.

### Recipe 5: Export a presentation for playback

Package the scene so it runs on a show machine without Designer.

1. Open File > Export and choose Presentation as the target format.
2. Select the scenes and assets to include, then pick an output folder.
3. Confirm the runtime version matches the target machine's installed Player.
4. Copy the export folder to the show machine and launch the .vpr file.

**Gotcha:** Any asset left outside the export folder breaks the presentation silently, so keep all referenced media under the project directory.

### Recipe 6: Set up multiple display outputs for a live event

Route the scene renderer across two projectors from one machine.

1. Open the Renderer configuration under Project Settings.
2. Add a second Renderer and assign it to the second display in the Output section.
3. Create a Camera node for each renderer and aim them at different parts of the scene.
4. Enable genlock or frame sync if your GPU supports it, then preview both outputs.

**Gotcha:** Windows display scaling other than 100 percent shifts the output rect, so set both monitors to native scaling before the event.

## FAQ

### How do node graphs and scenes relate in Ventuz?
​
A scene is the container; node graphs live inside scene layers and define how geometry, data, and logic connect. You can nest graphs and reuse them across scenes via the Asset panel.

### Can Ventuz projects be version-controlled in Git?

Yes, project files are text-based XML, but binary assets like textures and video should go through Git LFS. Avoid editing the same scene file from two machines at once.

### What file format does Ventuz export for playback?

Exports produce a .vpr presentation file plus an asset folder, played back by the Ventuz Player runtime on the target machine.
​
### Does Ventuz support NDI and SDI video inputs?

Yes. Video input nodes accept NDI streams and, with the appropriate capture hardware, SDI sources for live broadcast compositing.

## Notes

Ventuz is a trademark of Ventuz Technology AG. Windows is a trademark of Microsoft Corporation. Feature names, file formats, and menu paths may differ between Ventuz major versions; consult the vendor documentation for your installed release.

<!-- m:f8f22600b1 -->
