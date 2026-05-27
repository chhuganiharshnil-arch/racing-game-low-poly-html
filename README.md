# Horizon Web Racing

A highly performant, low-poly 3D web-based racing game built with Three.js.

## Overview

Horizon Web Racing provides a smooth, arcade-style driving experience directly in the browser. It features a custom lightweight physics engine, dynamic AI opponents, multiple car types, and a built-in oval track for racing mode.

### Low-Poly Asset Handling

The game avoids loading external heavy 3D models (like .obj or .gltf files) to ensure instant load times and high performance. Instead, all vehicles and world elements are generated procedurally at runtime using Three.js primitives (`BoxGeometry`, `CylinderGeometry`, etc.).

The `buildDetailedCar` function creates cars by combining simple geometric shapes to form the chassis, cabin, wheels, and spoilers. Different car types (Sports, SUV, Muscle, Hyper) adjust these dimensions to create unique visual profiles, all while maintaining a consistent low-poly aesthetic that runs smoothly even on lower-end devices.

## Controls

*   **W / Up Arrow:** Accelerate
*   **S / Down Arrow:** Brake / Reverse
*   **A / Left Arrow:** Steer Left
*   **D / Right Arrow:** Steer Right
*   **Spacebar:** Handbrake / Drift
*   **Shift:** Nitro Boost
*   **C:** Change Camera View
*   **TAB:** Open Car Selection Menu
*   **ESC:** Pause Game

## Installation

As a pure HTML/JS project, there are no dependencies or complex build steps required.

1.  Clone or download this repository.
2.  Open `Untitled-144.html` in any modern web browser (Chrome, Firefox, Safari, Edge).
    *   *Note: Due to browser security restrictions regarding audio and local files, it is highly recommended to run the file through a local web server (e.g., using Python's `python -m http.server`, Node's `http-server`, or the Live Server extension in VS Code).*
