# Smooth walls and fitted surfaces

## Choose the construction

- A spherical lid (半圆锅盖、球冠) has continuous inner and outer faces.
  Subtract concentric spheres and trim at the opening. A separate knob or
  gasket can be a real part; construction sections are not parts.
- For a general turned wall, revolve one closed, curved meridian when the
  installed frontend supports it. Do not replace a curve with short chords
  or fuse rings to satisfy a solid-count check. Preserve intentional steps.
- Use a smooth loft for varying sections, a sweep for a profile following a
  path, `model.bezier_surface(net)` for a control net, or `model.fit_surface`
  for an ordered rectangular grid of samples. A patch is an open BREP face.
  Do not invent wall thickness or require positive volume for a sheet.

## Hemispherical wall

```python
import math
import cadflow as cad

def hemisphere(model, radius, wall):
    if not (math.isfinite(radius) and 0 < wall < radius):
        raise ValueError("Expected a finite radius and 0 < wall < radius")
    inner = radius - wall
    shell = model.cut(model.sphere(radius), model.sphere(inner))
    margin = radius * 1.1
    upper = model.translate(model.box(2*margin, 2*margin, margin), -margin, -margin, 0)
    lid = model.intersect(shell, upper)
    expected = 2 * math.pi * (radius**3 - inner**3) / 3
    if not (lid.validate().ok and lid.topology["solids"] == 1
            and math.isclose(lid.volume, expected, rel_tol=1e-6)):
        raise ValueError("Check shell thickness and opening plane")
    return lid
```

For a shallow spherical cap with outer opening radius `a` and rise `h`
(`0 < h <= a`), use `R = (a*a + h*h)/(2*h)`, shift the concentric shell by
`h-R` in Z, then intersect it with the upper box. Keep `wall < h` for a
hollow cap. The hemisphere volume check above is specific to `h == a`.
On STEP readback, expect two spherical faces and a planar rim for the plain
hemisphere. Inspect the wall before adding holes or hardware.

## Point-grid fit

```python
patch = model.fit_surface(points, tolerance=tol, degree_min=3, degree_max=8)
```

Use finite XYZ triples in one unit, at least two rows and columns, with
consistent traversal. Check for reversed rows, repeated strips and collapsed
directions. Keep the supplied points, tolerance and degree range when
diagnosing a rejection. A lower degree is a diagnostic option only within
the permitted range; do not silently change the specification.

1. Before `mesh()`, preview, STL or rendering, check the face count, finite
   bounds, positive finite area and expected scale. Even a topologically
   valid spline may oscillate badly. Older builds can report conservative
   control-net bounds; investigate surprising extents before proceeding.
2. If the build exposes `face.curvature_samples`, inspect a bounded UV grid
   including positions between the data sites. Look for spikes, folds and
   unintended extra peaks. Small extrema between samples are normal.
3. For verified uniform UV correspondence, compare the positions returned
   by `face.curvature_samples(rows, columns)` in row-major order to the
   supplied XYZ points. Each 3D distance bounds the shortest distance to
   the surface from above. Do not assume this correspondence on chord-length
   or other nonuniform fits. Use known site parameters or a verified distance
   query; if neither is available, report the residual as unverified.
4. Stop on runaway dimensions or a failed accuracy check. Do not try finer
   tessellation as a repair. After a successful export, [reopen the STEP](inspect-export.md)
   and compare the face types, boundaries, extents and area. Check volume
   and solid count only for closed bodies.
