# PolyDock

**PolyDock** is a Blender add-on for quickly capturing, aligning, and docking selected mesh geometry onto other faces or edges.

Designed for fast and efficient low-poly modeling workflows.

> **Alpha Notice**
>
> PolyDock is currently in **alpha**. Some features may be incomplete, unstable, or behave unexpectedly. Expect occasional glitches while the add-on is actively being developed.
>
> If you encounter a bug, please report it through the GitHub Issues page.

## Features

* Capture selected mesh geometry using an active face or edge
* Dock saved geometry onto another face or edge
* Reuse the same captured source across multiple placements
* Duplicate geometry onto multiple selected targets
* Adjust rotation after placement
* Uniform scale controls
* Flip and mirror controls
* Perpendicular flip support for edge placement
* Optional restoration of the original source selection
* Full Blender Undo support
* **Adjust Last Operation** support with `F9`
* Dedicated **PolyDock** panel in the 3D View sidebar
* Lightweight with no external dependencies

## Requirements

* **Blender 5.2 or newer**

PolyDock currently targets Blender 5.2+. Support for earlier Blender versions may be added after compatibility testing.

## Installation

1. Download the latest PolyDock release ZIP from the [Releases](https://github.com/majdfindakly/polydock/releases) page.
2. Open Blender.
3. Go to **Edit → Preferences → Extensions**.
4. Open the Extensions menu and select **Install from Disk**.
5. Select the downloaded PolyDock ZIP.
6. Enable **PolyDock** if Blender does not enable it automatically.

## Usage

### Capture a Source

1. Select a mesh and enter **Edit Mode**.
2. Select the geometry you want to move or duplicate.
3. Make the source face or edge active.
4. Press **Shift + F** to capture the selection.

### Dock to a Target

1. Select a different target face or edge.
2. Press **Shift + F** again.
3. PolyDock will align and dock the captured geometry to the target.
4. Press **F9** to adjust the most recent operation.

When you are finished with the current source, press **Ctrl + Shift + F** to clear it.

## Duplicate to Multiple Targets

Enable **Duplicate to Targets** from the PolyDock panel.

Select multiple target faces or edges and run the docking operation. PolyDock will preserve the original source geometry and create a copy on each selected target.

This is useful for quickly placing repeated geometry such as:

* Bolts
* Spikes
* Panels
* Decorations
* Handles
* Low-poly details
* Repeating modular pieces

## Shortcuts

| Shortcut             | Action                          |
| -------------------- | ------------------------------- |
| **Shift + F**        | Capture source / Dock to target |
| **Ctrl + Shift + F** | Clear captured source           |
| **F9**               | Adjust Last Operation           |

Shortcuts can be changed through Blender's **Keymap** preferences if they conflict with another add-on or command.

## PolyDock Panel

PolyDock can also be accessed from the 3D View sidebar:

**3D View → N Panel → PolyDock**

The panel provides access to the capture, docking, duplication, rotation, scale, flip, and selection options.

## Contributing

Contributions, bug reports, and feature suggestions are welcome.

Since PolyDock is currently in alpha, bug reports are especially helpful.

If you encounter an issue, please open an [Issue](https://github.com/majdfindakly/polydock/issues) and include:

* Your Blender version
* A description of the problem
* Steps to reproduce it
* Screenshots or videos if applicable

Pull requests are also welcome.

## Repository

**GitHub:**
https://github.com/majdfindakly/polydock

## License

PolyDock is free and open-source software licensed under the **GNU General Public License v3.0**.

You are free to use, study, modify, and redistribute PolyDock under the terms of the GPL.

If you distribute a modified version of PolyDock, it must comply with the applicable GPL requirements, including providing the corresponding source code under a compatible GPL license.

See the [`LICENSE`](LICENSE) file for the complete license terms.

## Author

**Majd Findakly**

GitHub: [@majdfindakly](https://github.com/majdfindakly)
