# 3D Vault

A live web app to upload, view, and analyze your 3D models — and get concrete improvement recommendations.

## Features
- **Upload** .glb / .gltf / .obj (multiple at once, stored locally in your browser via IndexedDB)
- **View** each model in a full 3D viewer (drag to rotate, scroll/pinch to zoom, plays GLTF animations)
- **Analyze**: triangles, vertices, meshes, materials, dimensions, vertex:triangle ratio
- **Get recommendations**: rule-based health checks (triangle budget, vertex density, material count, scale, thin shape, skinned meshes)
- **Download** the original model anytime

## Stack
Vanilla JS + [Three.js](https://threejs.org/) + IndexedDB. No build step, no backend — the whole app is static and runs entirely in the browser.

## Use
Open the live site, hit **+ Upload**, pick your model files. They persist locally in your browser.
