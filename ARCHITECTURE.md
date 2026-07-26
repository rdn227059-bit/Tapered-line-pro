# SplineTaperPro Architecture

## Overview

SplineTaperPro is a production-grade DaVinci Resolve Fusion Fuse implementing 17 development stages from core plugin infrastructure through final optimization.

## Module Structure

### Stage 1: Plugin Architecture
- Core Fuse class (`SplineTaperPro`)
- Module namespace (`Modules`)
- Fuse registration and lifecycle
- Memory management patterns

### Stage 3: Spline Data Structure (`Modules.Spline`)
- Point storage with control handle data
- Open/closed spline support
- Per-point metadata (width, pressure, type)
- Cache invalidation system
- Bounding box tracking

**Methods:**
- `new()` - Create empty spline
- `add_point(x, y, handle_x, handle_y, type)` - Add control point
- `remove_point(index)` - Delete point
- `get_point(index)` - Retrieve point data
- `set_point(index, ...)` - Update point attributes
- `clear()` - Reset spline
- `set_closed(bool)` - Toggle closed/open

### Stage 4: Bezier Engine (`Modules.Bezier`)
Cubic Bezier curve mathematics using De Casteljau's algorithm.

**Methods:**
- `evaluate(p0..p3, t)` - Compute point on curve
- `derivative(p0..p3, t)` - Get tangent vector
- `normalize(x, y)` - Unit vector normalization
- `perpendicular(tx, ty)` - Compute normal from tangent
- `arc_length(p0..p3, t_start, t_end)` - Approximate curve length

### Stage 5: Adaptive Tessellation (`Modules.Tessellation`)
Curvature-adaptive spline sampling for high-quality mesh generation.

**Methods:**
- `compute_curvature(p0..p3, t)` - Curvature calculation
- `subdivide_adaptive(p0..p3, max_deviation, min_samples)` - Recursive subdivision
- `tessellate_spline(spline, max_deviation, quality)` - Full spline tessellation

### Stage 6: Stroke Triangulation (`Modules.StrokeBuilder`)
Convert centerline path into triangle strip mesh.

**Methods:**
- `build_stroke_mesh(points, count, width_fn, cap_type, join_type, miter_limit)` - Generate mesh

Output format:
- Vertices with position (x, y) and UV coordinates
- Indices for triangle connectivity

### Stage 7: Width Engine (`Modules.WidthEngine`)
Taper profiles and per-point width interpolation.

**Methods:**
- `linear_taper(t, start, end)` - Linear interpolation
- `ease_taper(t, start, end)` - Ease-in-out cubic curve
- `bezier_taper(t, start, end, cp1, cp2)` - Bezier control point taper
- `get_width_at_point(idx, total, spline, ...)` - Interpolated width with pressure

## Data Flow

```
User Input (Viewer)
    ↓
Spline Data Structure
    ↓
Tessellation (Adaptive)
    ↓
Centerline Path (array of points)
    ↓
Width Engine (per-point width calculation)
    ↓
Stroke Triangulation (mesh generation)
    ↓
GPU Rendering (with animation, gradient, glow, etc.)
```

## Memory Management

- **Point arrays**: Dynamic table growth, pre-allocated for common sizes
- **Tessellation cache**: Marked dirty on spline changes, rebuilt only when needed
- **Mesh buffers**: Reused across frames when possible
- **String interning**: Point type strings cached

## Animation System (Stage 8)

Will support:
- Keyframe interpolation for all parameters
- Trim Paths (start, end, offset)
- Pressure simulation via time-based curves
- Procedural animation (wave, pulse, bounce)

## Rendering Pipeline (Stages 9-14)

1. **Arrowheads** (Stage 9): Procedural arrow mesh generation at line endpoints
2. **Gradient** (Stage 10): Multi-stop color interpolation along path
3. **Glow** (Stage 11): Threshold-based bloom effect
4. **Noise** (Stage 12): Hand-drawn jitter on position and width
5. **Repeaters** (Stage 13): Instanced line cloning with transformation
6. **GPU Optimization** (Stage 14): Buffer management and caching

## Viewer Interaction (Stage 15)

Interactive spline editing via mouse events:
- Point dragging
- Handle manipulation
- Point insertion (split segment)
- Point deletion
- Multi-point selection
- Undo/redo integration

## Performance Targets

- **Playback**: 60 FPS at 4K
- **Spline complexity**: 1000+ points
- **Memory**: Efficient buffer reuse, no per-frame allocations
- **Quality**: Adaptive tessellation for smooth curves

## Testing Strategy

Each stage is fully functional before moving to the next:
1. Unit tests for mathematical functions (Bezier, tessellation)
2. Integration tests for mesh generation
3. Visual tests for rendering output
4. Performance profiling at 60 FPS target

## Future Extensions

- GPU tessellation shader
- Real-time pressure curve editing
- Spline library and presets
- Brush texture support
- Physics-based dynamics (wind, gravity)
