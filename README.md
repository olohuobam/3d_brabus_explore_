# BRABUS G63 — Interactive 3D Parts Explorer
# OLOHU OBAM - Software Developer
A browser-based interactive 3D vehicle parts explorer built with Three.js. Users can rotate a photorealistic 3D Brabus G63 AMG model, hover over labelled hotspot dots to inspect part descriptions and specs, and switch between Exterior, Interior, and Mechanical sections.

---

## Project Files

| File | Description |
|------|-------------|
| `brabus-g63.html` | The complete application — single self-contained HTML file |
| `README.md` | This file |

> The entire app lives in one HTML file. No build step, no npm, no server required.

---

## How to Run

### Option 1 — Open directly in browser
Double-click `brabus-g63.html` or drag it into any modern browser window.

> **Requires an internet connection** on first load to fetch Three.js from the CDN and Google Fonts.

### Option 2 — Serve locally (recommended for production testing)
```bash
# Python 3
python3 -m http.server 8080

# Node.js (npx)
npx serve .
```
Then open `http://localhost:8080/brabus-g63.html`.

### Option 3 — Deploy to any static host
Upload `brabus-g63.html` to:
- **Netlify** — drag and drop the file into netlify.com/drop
- **Vercel** — `vercel --prod`
- **GitHub Pages** — push to a repo and enable Pages
- **Any web server** — Apache, Nginx, S3, Cloudflare Pages, etc.

---

## Controls

| Action | Input |
|--------|-------|
| Rotate car | Left-click and drag |
| Zoom in/out | Scroll wheel |
| Pan camera | Right-click and drag |
| Explore a part | Hover a red dot |
| Lock tooltip open | Click a red dot |
| Dismiss locked tooltip | Click the same dot again |
| Switch sections | Exterior / Interior / Mechanical tabs |

The car auto-rotates slowly on load. Any drag interaction stops auto-rotation.

---

## Features

- **Photorealistic PBR materials** — Obsidian Black paint with 0.95 metalness and near-zero roughness produces mirror-like reflections on every body panel
- **Procedural HDRI environment** — Custom GLSL shader sky feeds reflections into all surfaces via `PMREMGenerator`, no external HDR file needed
- **Physical glass** — Side windows use `MeshPhysicalMaterial` with transmission, giving genuine glazed appearance
- **Emissive lighting** — DRL rings, tail light LED strips, and step lights emit light
- **Brabus Monoblock Z wheels** — 10-spoke forged alloy with drilled brake rotors and red Brembo calipers
- **SVG callout lines** — Labels track the 3D dots in real time as the car rotates
- **Hover tooltips** — Show part ID, name, description, and 4 key specs. Click to lock open
- **3 content sections** — 5 Exterior parts, 5 Interior parts, 4 Mechanical parts (14 total)
- **Soft shadow** — `ShadowMaterial` ground plane catches the car shadow realistically
- **Reflective studio floor** — Low-roughness floor with environment map creates a subtle reflection beneath the car
- **Single file** — Zero dependencies to install; Three.js loaded via CDN importmap

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| 3D Engine | Three.js r160 (ES module via jsDelivr CDN) |
| Camera Controls | `OrbitControls` (Three.js addons) |
| Rendering | WebGL2, ACESFilmic tone mapping, PCFSoft shadows |
| Materials | `MeshStandardMaterial`, `MeshPhysicalMaterial` (PBR) |
| Environment | `PMREMGenerator` + procedural GLSL shader sky |
| Hotspot Overlay | Vanilla HTML/CSS dots + SVG callout lines |
| Fonts | Google Fonts — Orbitron (display) + Inter (body) |
| Framework | None — pure HTML, CSS, JavaScript (ES Modules) |

---

## Upgrading to a Real GLB Model

The current geometry is hand-built in Three.js code to match the Brabus G63 silhouette. To replace it with a purchased high-fidelity GLB model:

**1. Get the model**
Purchase a Brabus / Mercedes G63 GLB file from:
- CGTrader: https://www.cgtrader.com/3d-models/g63 (filter by GLTF/GLB, ~$15–50)
- TurboSquid: https://www.turbosquid.com/3d-model/g-class
- Sketchfab Store: https://sketchfab.com/tags/g63

**2. Add the GLTFLoader**
At the top of the `<script type="module">` block, this import is already present but commented — uncomment it:
```js
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
```

**3. Load the model**
Replace the hand-built `car` group and `scene.add(car)` block with:
```js
const loader = new GLTFLoader();
loader.load('./brabus-g63.glb', (gltf) => {
  const model = gltf.scene;

  // Apply PBR environment to all loaded materials
  model.traverse(child => {
    if (child.isMesh) {
      child.castShadow = true;
      child.receiveShadow = true;
      if (child.material) {
        child.material.envMap = envMap;
        child.material.envMapIntensity = 1.5;
        child.material.needsUpdate = true;
      }
    }
  });

  // Scale and position to match scene
  model.scale.setScalar(1.0); // adjust as needed
  model.position.y = 0;
  scene.add(model);
});
```

**4. Re-map hotspot coordinates**
Open browser DevTools → Console, then run:
```js
// Helper: click anywhere on the canvas and print the 3D position
// Use these values to update the p: [...] arrays in PARTS data
```
Alternatively, adjust the `p: [x, y, z]` values in the `PARTS` object by trial and error — each value is a world-space position in metres.

---

## Customising Content

All part data is in the `PARTS` object near the top of the script:

```js
const PARTS = {
  exterior: [
    {
      id: 'EXT-001',           // Displayed in tooltip header
      name: 'Roof Rack',       // Part label and tooltip title
      p: [0, 2.55, 0.1],       // 3D world position [x, y, z]
      desc: 'Description...',  // Paragraph shown in tooltip
      specs: [
        ['Material', 'Stainless Steel'],  // Key-value pairs
        ['Load', '100 kg dynamic'],
        ['LED Mount', 'Integrated'],
        ['Finish', 'Powder Black'],
      ]
    },
    // ... more parts
  ],
  interior: [ /* ... */ ],
  mechanical: [ /* ... */ ],
};
```

To add a part, copy any object in the array and update its values. To add a new section (e.g. `"safety"`), add a key to `PARTS` and a new `<button class="tab" data-s="safety">Safety</button>` in the HTML tabs.

---

## Browser Compatibility

| Browser | Status |
|---------|--------|
| Chrome 90+ | Fully supported |
| Edge 90+ | Fully supported |
| Firefox 89+ | Fully supported |
| Safari 15+ | Fully supported |
| Mobile Chrome | Supported (touch controls work) |
| Mobile Safari | Supported |

Requires WebGL2 support. All modern browsers on devices made after 2018 support this.

---

## Known Limitations

- **Geometry is procedural** — The 3D model is built from primitive shapes (boxes, cylinders, tori) matching the G63 silhouette. It is not a scan or photogrammetry mesh. Replace with a GLB for full realism (see above).
- **No offline mode** — Three.js loads from CDN. Bundle locally for fully offline use.
- **Interior hotspots** — Interior part positions approximate the cabin area. With a real GLB, these should be re-mapped to exact positions.

---

## Credits & Licences

| Component | Licence |
|-----------|---------|
| Three.js | MIT |
| Orbitron font | Open Font Licence |
| Inter font | Open Font Licence |
| Application code | Proprietary — client project |

---

## Contact / Next Steps

To upgrade this prototype to a production-ready product, the recommended next steps are:

1. **Purchase a high-quality Brabus G63 GLB** and integrate it using the guide above
2. **Finalise part content** — confirm all descriptions, specs, and part IDs with the client
3. **Brand customisation** — update colours (`--red` CSS variable), logo, and fonts to match the client's brand guidelines
4. **Embed in client website** — drop the single HTML file into any web project, or use an `<iframe>` to embed in an existing page

---

*Built with Three.js · Single-file deployment · No build tools required*