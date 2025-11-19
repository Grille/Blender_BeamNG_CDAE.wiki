# BeamNG CDAE Blender Exporter
<img alt="BlenderEx" src="https://github.com/user-attachments/assets/bdc73d9d-f0dd-45d6-a0a2-8f8da0712f91" />
<img alt="BlenderExBeam" src="https://github.com/user-attachments/assets/e85df472-034e-4e64-827b-5690078edae3" />


---



## Overview

The **BeamNG CDAE Blender Exporter** is an alternative to Blender’s legacy Collada exporter, designed to streamline exporting assets for BeamNG.drive.
It introduces concepts like **Roles** and different export **modes** to simplify node tree construction and LOD management.

Important differences to Blender’s built-in exporter:

* Only **selected objects** are exported.
* The **Blender object hierarchy is ignored** (Use Roles instead).

---

## Installation

1. Download the latest released [`grille_beamng_cdae.zip`](https://github.com/Grille/Blender_BeamNG_CDAE/releases).
2. Install in Blender:

   * `Edit → Preferences → Add-ons → Install`
   * Select the `.zip` file.
3. Enable the addon: `BeamNG CDAE`.

---

## Build Modes

### Flat Dump

* Exports all **selected objects** into a flat node hierarchy.
* Ignores **Roles** such as LODs and collision meshes.
* Produces a basic DAE that should be visible ingame as long as the objects have mesh data.

### Blender Hierarchy
* Uses Blender object hierarchy like in the legacy Collada addon.

### Collada Node Tree *(Roles)*

* Builds a full BeamNG-style node hierarchy based on object **Roles**.
* Requires that **every selected object** has its Role properly set.

---

## Roles

Roles define how an object is treated during export.\
A `Build Mode` that uses Roles must be selected for these to take effect.

* **Generic** – manual placement in the node hierarchy.
* **Mesh** – visible geometry.
* **Collison** – collision geometry.
* **Billboard** – visible geometry, displayed as billboard.
* **AutoBillboard** – automatically generated billboard.
* **NullDetail** – size in pixels at which the game will stop rendering the object.

### Args
* **LOD Size (PX)** - Size in pixels at which the object will swap to the next level of detail, the bigger the number the sooner it will drop to the next LOD

---

## Feedback

If you encounter issues:

1. Share your `.blend` file and the exported file if possible.
2. Report on GitHub with:

   * Export mode used
   * Roles assigned
   * Blender version
