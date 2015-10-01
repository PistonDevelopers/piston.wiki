Here is an overview of the Piston architecture:

### The Piston core

These libraries models the input, window and event loop. The reason is to write generic libraries that work across projects.

- [pistoncore-input](https://github.com/PistonDevelopers/piston/tree/master/src/input)
- [pistoncore-window](https://github.com/PistonDevelopers/piston/tree/master/src/window)
- [pistoncore-event_loop](https://github.com/PistonDevelopers/piston/tree/master/src/event_loop)
- [piston](https://github.com/PistonDevelopers/piston) - reexports core libraries

### Utility libraries

These libraries supports the functionality and integration between other libraries. They are small and simple. The reason is to give the user free choice of higher level libraries that overlaps in functionality, but keep the integration internally in Piston.

- [vecmath](https://github.com/PistonDevelopers/vecmath)
- [quaternion](https://github.com/pistondevelopers/quaternion)
- [dual_quaternion](https://github.com/pistondevelopers/dual_quaternion)
- [piston3d-cam](https://github.com/PistonDevelopers/cam)
- [interpolation](https://github.com/pistondevelopers/interpolation)
- [shader_version](https://github.com/pistondevelopers/shader_version)
- [piston-viewport](https://github.com/PistonDevelopers/viewport)
- [piston-float](https://github.com/PistonDevelopers/float)
- [piston-texture](https://github.com/PistonDevelopers/texture)
- [current](https://github.com/PistonDevelopers/current/) - "Globals" for prototyping and diagnostics
- [table](https://github.com/PistonDevelopers/table) - Dynamical typed Lua-like table structure
- [texture_packer](https://github.com/PistonDevelopers/texture_packer) - Pack small images together into larger ones

### Standalone libraries

These libraries can be used separately or together with the Piston ecosystem. The reason is to decouple dependencies such that the functionality in these libraries can be reused as much as possible.

- [image](https://github.com/PistonDevelopers/image) - Image encoding and decoding
- [piston_collada](https://github.com/PistonDevelopers/piston_collada) - Advanced standard format for 3D
- [wavefront_obj](https://github.com/PistonDevelopers/wavefront_obj) - Simple 3D format
- [hematite_nbt](https://github.com/PistonDevelopers/hematite_nbt) - Minecraft's Named Binary Tag (NBT) format
- [piston_meta](https://github.com/PistonDevelopers/meta) - Meta parsing for domain specific text formats

### Community projects

- [redox](https://github.com/PistonDevelopers/redox) - Game competition website, using Rust server stack
- [hematite](https://github.com/PistonDevelopers/hematite) - A Minecraft client
- [hematite_server](https://github.com/PistonDevelopers/hematite_server) - A Minecraft server

### Productivity tools

- [VisualRust](https://github.com/pistondevelopers/visualrust) - A Rust plugin for Visual Studio
- [Eco](https://github.com/pistondevelopers/eco) - Rust ecosystem breaking change analysis
