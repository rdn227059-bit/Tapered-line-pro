# SplineTaperPro

**Professional Animatable Spline Tapered Line Generator for DaVinci Resolve Studio 21**

A production-grade Fusion Fuse plugin enabling infinitely editable vector tapered lines with full animation support, advanced stroke styling, and GPU-optimized rendering.

## Features

- **Editable Spline**: Interactive viewer-based spline with unlimited points, Bezier handles, and real-time editing
- **Fully Animatable**: Every parameter keyframeable (width, position, length, growth, color, gradient, glow, etc.)
- **Professional Width System**: Linear/ease/Bezier taper with pressure simulation and per-point width control
- **Line Growth Animation**: Industry-standard Trim Paths with motion blur support
- **Advanced Stroke Styling**: Multiple cap/join types, dashed lines, arrowheads (triangle, diamond, circle, technical)
- **Gradient Stroke**: Solid, 2-4 color, rainbow with HSV/RGB interpolation
- **Integrated Glow**: Threshold-based glow with customizable intensity and color
- **Organic Hand-Drawn Mode**: Position and width jitter with animated noise
- **Repeaters**: Clone line with offset, rotation, scale, radial/linear modes
- **Advanced Animation**: Write-on, erase, draw loops, elastic reveal, wave width, traveling highlight
- **UV Along Path**: Normalized path coordinates for gradient/texture mapping
- **Anti-Aliasing**: Subpixel rendering with MSAA and edge feathering
- **GPU Optimization**: Efficient mesh generation with intelligent caching

## System Requirements

- DaVinci Resolve Studio 21.0.3+
- Windows, macOS, or Linux
- Fusion Page

## Installation

1. Place the Fuse file in your DaVinci Resolve Fusion plugins directory:
   - Windows: `%APPDATA%\Blackmagic Design\DaVinci Resolve\Fusion\Plugins`
   - macOS: `~/Library/Application Support/Blackmagic Design/DaVinci Resolve/Fusion/Plugins`
   - Linux: `~/.local/share/DaVinci Resolve/Fusion/Plugins`

2. Restart DaVinci Resolve

## Usage

1. In Fusion, go to the Tools menu and add **SplineTaperPro**
2. Use the interactive viewer to draw or edit your spline
3. Configure stroke properties in the Inspector
4. Animate any parameter by setting keyframes
5. Render to your desired output

## Architecture

The plugin is structured in 17 development stages:

1. **Plugin Architecture**: Core Fuse structure and initialization
2. **Inspector Controls**: UI layout and parameter definitions
3. **Spline Data Structure**: Point storage and management
4. **Bezier Engine**: Curve evaluation and interpolation
5. **Adaptive Tessellation**: Curvature-adaptive spline sampling
6. **Stroke Triangulation**: Mesh generation from stroke path
7. **Width Engine**: Taper and pressure simulation
8. **Trim Animation**: Start/end/offset animation system
9. **Arrowheads**: Arrow generation and placement
10. **Gradient**: Multi-color gradient along/across path
11. **Glow**: Integrated glow rendering
12. **Noise**: Hand-drawn jitter effects
13. **Repeaters**: Line cloning and transformation
14. **GPU Optimization**: Caching and buffer reuse
15. **Viewer Interaction**: Mouse-based spline editing
16. **Final Optimization**: Performance tuning
17. **Documentation**: Complete API reference

## Development Status

Currently in development. Stages are being implemented progressively with full functionality verification at each stage.

## Technical Notes

- Pure Lua Fuse using official Resolve SDK only
- No external dependencies or Python
- Production-ready code with no placeholders
- Full 8/16/32-bit and HDR support
- Target: 60 FPS at 4K with 1000+ spline points

## License

See LICENSE file for details.
