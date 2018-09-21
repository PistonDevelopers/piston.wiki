Here is an overview of the Piston architecture. Everything is developed under the MIT license, unless specified otherwise.

### Examples/tutorials/getting started

These are places to get started with Piston.

- [piston-examples](https://github.com/PistonDevelopers/piston-examples) - Small examples
- [piston-tutorials](https://github.com/pistondevelopers/piston-tutorials) - Getting started
- [piston wiki](https://github.com/PistonDevelopers/piston/wiki) - Information for people working on the Piston project
- [piston_window](https://github.com/pistondevelopers/piston_window) - A window wrapper for convenience

### Demonstrations

These projects demonstrate the functionality of Piston.

- [skeletal_animation_demo](https://github.com/PistonDevelopers/skeletal_animation_demo) - Demonstrates 3D skeletal animation using Gfx
- [piston-music](https://github.com/PistonDevelopers/music) - Simple music library using SDL2 and [current](https://github.com/pistondevelopers/current) library
- [hematite](https://github.com/pistondevelopers/hematite) - Demonstrates 3D voxel rendering (Minecraft)

### The Piston core

These libraries model the input, window and event loop. The core does not depend on any platform specific API. It uses a modular design to reduce effects of breaking changes. The reason is to write generic libraries that work across projects, and to make 90% of the ecosystem reusable and platform/API independent.

- [pistoncore-input](https://github.com/PistonDevelopers/piston/tree/master/src/input)
- [pistoncore-window](https://github.com/PistonDevelopers/piston/tree/master/src/window)
- [pistoncore-event_loop](https://github.com/PistonDevelopers/piston/tree/master/src/event_loop)
- [piston](https://github.com/PistonDevelopers/piston) - reexports core libraries

### Utility libraries

These libraries supports the functionality and integration between other libraries. They are small and simple. The reason is to give the user free choice of higher level libraries that overlap in functionality, but keep the integration internally in Piston.

- [vecmath](https://github.com/PistonDevelopers/vecmath)
- [quaternion](https://github.com/pistondevelopers/quaternion)
- [dual_quaternion](https://github.com/pistondevelopers/dual_quaternion)
- [piston3d-cam](https://github.com/PistonDevelopers/cam)
- [interpolation](https://github.com/pistondevelopers/interpolation)
- [shader_version](https://github.com/pistondevelopers/shader_version)
- [piston-viewport](https://github.com/PistonDevelopers/viewport)
- [piston-float](https://github.com/PistonDevelopers/float)
- [piston-rect](https://github.com/PistonDevelopers/rect) - Simple rectangle layout
- [piston-texture](https://github.com/PistonDevelopers/texture)
- [current](https://github.com/PistonDevelopers/current/) - "Globals" for prototyping, high level libraries, diagnostics
- [table](https://github.com/PistonDevelopers/table) - Dynamical typed Lua-like table structure
- [texture_packer](https://github.com/PistonDevelopers/texture_packer) - Pack small images together into larger ones
- [select_color](https://github.com/PistonDevelopers/select_color) - Color selection
- [read_color](https://github.com/PistonDevelopers/read_color) - Read hex colors
- [read_token](https://github.com/PistonDevelopers/read_token) - Read tokens using look-ahead
- [range](https://github.com/PistonDevelopers/range) - Range addressing
- [fps_counter](https://github.com/PistonDevelopers/fps_counter) - FPS counter
- [find_folder](https://github.com/PistonDevelopers/find_folder) - Find a folder from current directory
- [array](https://github.com/PistonDevelopers/array) - Convenience methods for working with arrays
- [piston-shaders](https://github.com/pistondevelopers/shaders) - Repository for GPU shaders
- [piston-history_tree](https://github.com/PistonDevelopers/history_tree) - A persistent history tree for undo/redo

### Bindings

These are bindings to C libraries.

- [glfw-rs](https://github.com/pistondevelopers/glfw-rs) - GLFW3 bindings and idiomatic wrapper for Rust.
- [freetype-rs](https://github.com/PistonDevelopers/freetype-rs) - Safe wrappers for FreeType fonts
- [freetype-sys](https://github.com/PistonDevelopers/freetype-sys) - Low level wrappers for FreeType fonts
- [physfs-rs](https://github.com/PistonDevelopers/physfs-rs) - PhysFS bindings

### Standalone libraries

These libraries can be used separately or together with the Piston ecosystem. The reason is to decouple dependencies such that the functionality in these libraries can be reused as much as possible.

- [image](https://github.com/PistonDevelopers/image) - Image encoding and decoding
- [imageproc](https://github.com/pistondevelopers/imageproc) - Image processing operations
- [piston_collada](https://github.com/PistonDevelopers/piston_collada) - Advanced standard format for 3D
- [wavefront_obj](https://github.com/PistonDevelopers/wavefront_obj) - Simple 3D format
- [hematite_nbt](https://github.com/PistonDevelopers/hematite_nbt) - Minecraft's Named Binary Tag (NBT) format
- [piston_meta](https://github.com/PistonDevelopers/meta) - Meta parsing for domain specific text formats
- [dyon](https://github.com/pistondevelopers/dyon) - A rusty dynamically typed scripting language

### Image formats & processing

- [image](https://github.com/PistonDevelopers/image) - Collects encoders and decoders
- [gif](https://github.com/PistonDevelopers/image-gif) - GIF encoder and decoder
- [png](https://github.com/PistonDevelopers/image-png) - PNG decoder
- [tiff](https://github.com/pistondevelopers/image-tiff) - TIFF encoder and decoder
- [color_quant](https://github.com/PistonDevelopers/color_quant) - Color quantization

### Backends

These integrates Piston with various external APIs. The window and graphics backends are decoupled. The reason is greater flexibility when shipping a product, easier to compare API design and performance, and works both for cross and native platforms.

Window (uses the [piston](https://github.com/PistonDevelopers/piston) core):

- [pistoncore-glfw_window](https://github.com/pistondevelopers/glfw_window)
- [pistoncore-glutin_window](https://github.com/pistondevelopers/glutin_window)
- [pistoncore-sdl2_window](https://github.com/PistonDevelopers/sdl2_window)

2D graphics (uses [piston2d-graphics](https://github.com/PistonDevelopers/graphics/):

- [piston2d-opengl_graphics](https://github.com/pistondevelopers/opengl_graphics)
- [piston2d-gfx_graphics](https://github.com/pistondevelopers/gfx_graphics)
- [piston2d-glium_graphics](https://github.com/pistondevelopers/glium_graphics)

### Libraries that extends Piston

These libraries leverages the generic functionality of Piston into higher level features.

Under PistonDevelopers:

- [conrod](https://github.com/PistonDevelopers/conrod/) - Immediate UI
- [camera_controllers](https://github.com/PistonDevelopers/camera_controllers) - 3D camera navigation
- [piston-ai_behavior](https://github.com/pistondevelopers/ai_behavior) - AI behavior trees
- [piston-button_tracker](https://github.com/PistonDevelopers/button_tracker) - Tracking mouse/button events
- [piston-button_controller](https://github.com/PistonDevelopers/button_controller) - Handles events and state for buttons
- [piston-split_controller](https://github.com/PistonDevelopers/split_controller) - Split layout
- [piston2d-scroll_controller](https://github.com/pistondevelopers/scroll_controller) - Handling scroll area
- [piston2d-sprite](https://github.com/PistonDevelopers/sprite) - Sprite animation
- [piston2d-shapes](https://github.com/PistonDevelopers/shapes) - Convenience structs for 2D shapes
- [piston2d-drag_controller](https://github.com/PistonDevelopers/drag_controller) - Drag & drop for 2D
- [timer_controller](https://github.com/pistondevelopers/timer_controller) - Timer events

External:

- [carboxyl_window](https://github.com/aepsil0n/carboxyl) - Functional reactive programming for window events, GNU license
- [elmesque](https://github.com/mitchmindtree/elmesque) - 2D graphics inspired by the Elm graphics modules

### Gfx libraries

These libraries uses the [Gfx](https://github.com/gfx-rs/gfx) backend agnostic graphics API.

- [dev_menu](https://github.com/PistonDevelopers/dev_menu) - Uses pistoncore-input
- [gfx_text](https://github.com/PistonDevelopers/gfx_text) - Uses FreeType
- [gfx_debug_draw](https://github.com/PistonDevelopers/gfx-debug-draw) - Rendering lines and text in 3D space
- [piston3d-gfx_voxel](https://github.com/PistonDevelopers/gfx_voxel) - Voxel rendering
- [piston-gfx_texture](https://github.com/PistonDevelopers/gfx_texture) - Integrates Gfx textures with Piston
- [skeletal_animation](https://github.com/PistonDevelopers/skeletal_animation)

### Community projects

- [pluto](https://github.com/PistonDevelopers/pluto) - Game competition website, using Rust server stack
- [hematite](https://github.com/PistonDevelopers/hematite) - A Minecraft client
- [hematite_server](https://github.com/PistonDevelopers/hematite_server) - A Minecraft server

### Under planning/inactive/not-usable-yet

Sorted by activity.

- [mix_economy](https://github.com/PistonDevelopers/mix_economy) - Mix regulate economies in MMO worlds
- [opengex](https://github.com/PistonDevelopers/opengex) - Rust library for OpenGEX format
- [turbine](https://github.com/PistonDevelopers/turbine) - 3D game engine with built-in editor
- [editor](https://github.com/PistonDevelopers/editor) - Editor interface
- [inventory](https://github.com/PistonDevelopers/inventory) - Plugin management in Rust programs
- [mush](https://github.com/PistonDevelopers/mush) - GUI for graphs
- [gfx_window_shared](https://github.com/PistonDevelopers/gfx_window_shared) - An alternative window backend using Gfx
- [graphics-lab](https://github.com/PistonDevelopers/graphics-lab) - Visualize and test 2D graphics
- [axis_helper](https://github.com/PistonDevelopers/axis_helper) - A 3D axis helper
- [control_point](https://github.com/PistonDevelopers/control_point) - Manipulating control points
- [vec](https://github.com/PistonDevelopers/vec) - SIMD instructions for generic vectors

### Productivity tools

- [VisualRust](https://github.com/pistondevelopers/visualrust) - A Rust plugin for Visual Studio
- [Eco](https://github.com/pistondevelopers/eco) - Rust ecosystem breaking change analysis

### Infrastructure

- [Piston docs](https://github.com/PistonDevelopers/docs) - Documentation for Piston's projects
- [Piston blog](https://github.com/PistonDevelopers/blog.piston.rs) - The Piston project's blog
- [Piston website](https://github.com/pistondevelopers/pistondevelopers.github.io) - The Piston project's website
- [Hematite website](https://github.com/PistonDevelopers/hematite.piston.rs) - The Hematite project's website