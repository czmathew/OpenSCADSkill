# OpenSCAD Language Reference

This is a comprehensive reference for all OpenSCAD language features.

## Table of Contents
1. [3D Primitives](#3d-primitives)
2. [2D Primitives](#2d-primitives)
3. [Transformations](#transformations)
4. [Boolean Operations](#boolean-operations)
5. [Extrusions](#extrusions)
6. [Mathematical Functions](#mathematical-functions)
7. [String Functions](#string-functions)
8. [Type Functions](#type-functions)
9. [List/Vector Functions](#listvector-functions)
10. [Control Flow](#control-flow)
11. [Modules and Functions](#modules-and-functions)
12. [Special Variables](#special-variables)
13. [Operators](#operators)
14. [Import/Export](#importexport)
15. [Debugging](#debugging)

---

## 3D Primitives

### cube

Creates a cube or rectangular prism in the first octant.

```openscad
cube(size = [x, y, z], center = true/false);
cube(size = x, center = true/false);
```

**Parameters:**
- `size` - Single value for cube, or [x,y,z] vector for rectangular prism
- `center` - false (default): corner at origin; true: centered at origin

**Examples:**
```openscad
cube(10);                    // 10x10x10 cube at origin
cube([20, 10, 5]);           // 20x10x5 box
cube([20, 10, 5], center=true);  // Centered
```

---

### sphere

Creates a sphere centered at the origin.

```openscad
sphere(r = radius);
sphere(d = diameter);
```

**Parameters:**
- `r` - Radius of sphere
- `d` - Diameter of sphere (alternative to r)
- Resolution controlled by `$fa`, `$fs`, `$fn`

**Examples:**
```openscad
sphere(r=10);
sphere(d=20);
sphere(r=10, $fn=100);  // High resolution
```

---

### cylinder

Creates a cylinder or cone centered on the Z axis.

```openscad
cylinder(h = height, r = radius, center = true/false);
cylinder(h = height, r1 = bottom_radius, r2 = top_radius, center = true/false);
cylinder(h = height, d = diameter, center = true/false);
cylinder(h = height, d1 = bottom_diameter, d2 = top_diameter, center = true/false);
```

**Parameters:**
- `h` - Height
- `r` - Radius (r1 = r2 = r)
- `r1`, `r2` - Bottom and top radii (cone if different)
- `d`, `d1`, `d2` - Diameter alternatives
- `center` - false (default): z from 0 to h; true: z from -h/2 to h/2

**Examples:**
```openscad
cylinder(h=20, r=10);                   // Cylinder
cylinder(h=20, r1=15, r2=5);            // Cone
cylinder(h=20, r1=10, r2=0, center=true);  // Centered cone
cylinder(h=10, r=5, $fn=6);             // Hexagonal prism
```

---

### polyhedron

Creates a polyhedron from vertices and faces.

```openscad
polyhedron(
    points = [[x0,y0,z0], [x1,y1,z1], ...],
    faces = [[p0,p1,p2,...], ...],
    convexity = N
);
```

**Parameters:**
- `points` - Vector of 3D points [x,y,z]
- `faces` - Vector of faces, each face is indices into points
- `convexity` - For preview rendering (default: 1)

**Face Ordering:**
- Points must be listed **clockwise** when viewed from **outside**
- Use the **left-hand rule**: thumb points outward, fingers curl in point order

**Example:**
```openscad
// Tetrahedron
polyhedron(
    points=[[0,0,0], [10,0,0], [5,10,0], [5,5,10]],
    faces=[[0,1,2], [0,3,1], [1,3,2], [2,3,0]]
);
```

---

## 2D Primitives

### square

Creates a square or rectangle in the first quadrant.

```openscad
square(size = [x, y], center = true/false);
square(size = x, center = true/false);
```

**Parameters:**
- `size` - Single value for square, or [x,y] for rectangle
- `center` - false (default): corner at origin; true: centered

**Examples:**
```openscad
square(10);
square([20, 10]);
square([20, 10], center=true);
```

---

### circle

Creates a circle at the origin.

```openscad
circle(r = radius);
circle(d = diameter);
```

**Parameters:**
- `r` - Radius
- `d` - Diameter
- Resolution controlled by `$fa`, `$fs`, `$fn`

**Examples:**
```openscad
circle(r=10);
circle(d=20);
circle(r=10, $fn=6);  // Hexagon
circle(r=10, $fn=3);  // Triangle
```

---

### polygon

Creates a polygon from points.

```openscad
polygon(points = [[x0,y0], [x1,y1], ...], paths = [[p0,p1,...], ...], convexity = N);
```

**Parameters:**
- `points` - Vector of 2D points
- `paths` - Optional. Order to connect points. First path is outer, subsequent are holes
- `convexity` - For preview rendering

**Examples:**
```openscad
// Simple triangle
polygon([[0,0], [10,0], [5,10]]);

// Square with triangular hole
polygon(
    points=[[0,0],[20,0],[20,20],[0,20], [5,5],[15,5],[10,15]],
    paths=[[0,1,2,3], [4,5,6]]
);
```

---

### text

Creates 2D text geometry.

```openscad
text(text, size, font, halign, valign, spacing, direction, language, script, $fn);
```

**Parameters:**
- `text` - String to render
- `size` - Approximate height (default: 10)
- `font` - Font name and style (e.g., "Liberation Sans:style=Bold")
- `halign` - Horizontal: "left" (default), "center", "right"
- `valign` - Vertical: "baseline" (default), "top", "center", "bottom"
- `spacing` - Character spacing factor (default: 1)
- `direction` - "ltr", "rtl", "ttb", "btt"
- `language` - Language code (e.g., "en")
- `script` - Script type (e.g., "latin")

**Examples:**
```openscad
text("Hello");
text("Centered", halign="center", valign="center");
text("Bold", font="Liberation Sans:style=Bold", size=20);

// 3D text
linear_extrude(5) text("3D Text", size=10);
```

**Unicode:**
```openscad
text("\u03C0");  // Greek pi
text("\u2665");  // Heart symbol
```

---

## Transformations

### translate

Moves objects by a vector.

```openscad
translate(v = [x, y, z]) { ... }
translate([x, y, z]) { ... }
```

**Example:**
```openscad
translate([10, 20, 30]) cube(5);
```

---

### rotate

Rotates objects around axes or arbitrary vector.

```openscad
rotate(a = [x_deg, y_deg, z_deg]) { ... }
rotate(a = angle, v = [x, y, z]) { ... }
rotate(angle) { ... }  // 2D: around Z axis
```

**Parameters:**
- `a` - Angle(s) in degrees
- `v` - Axis vector for single-angle rotation

**Rotation Order:** When using [x,y,z], rotation is applied X, then Y, then Z.

**Examples:**
```openscad
rotate([45, 0, 0]) cube(10);       // Rotate around X
rotate([0, 45, 0]) cube(10);       // Rotate around Y
rotate([0, 0, 45]) cube(10);       // Rotate around Z
rotate(a=45, v=[1, 1, 0]) cube(10); // Around diagonal axis
rotate(45) square(10);             // 2D rotation
```

---

### scale

Scales objects by factors.

```openscad
scale(v = [x, y, z]) { ... }
```

**Example:**
```openscad
scale([2, 1, 0.5]) cube(10);  // Stretch X, shrink Z
```

**Warning:** Negative scale values mirror but may invert normals.

---

### resize

Resizes objects to absolute dimensions.

```openscad
resize(newsize = [x, y, z], auto = true/false/[bools]) { ... }
```

**Parameters:**
- `newsize` - Target dimensions (0 = unchanged)
- `auto` - Auto-scale dimensions with 0

**Examples:**
```openscad
resize([30, 0, 0]) sphere(10);        // 30 wide, height unchanged
resize([30, 0, 0], auto=true) sphere(10);  // 30 wide, proportional
resize([0, 0, 10], auto=[true, true, false]) cube([5, 10, 4]);
```

---

### mirror

Mirrors objects across a plane through the origin.

```openscad
mirror(v = [x, y, z]) { ... }
```

**Parameters:**
- `v` - Normal vector of mirror plane

**Examples:**
```openscad
mirror([1, 0, 0]) cube(10);  // Mirror across YZ plane
mirror([1, 1, 0]) cube(10);  // Mirror across diagonal plane
```

---

### multmatrix

Applies a 4x4 transformation matrix.

```openscad
multmatrix(m = [[a,b,c,d], [e,f,g,h], [i,j,k,l], [0,0,0,1]]) { ... }
```

**Matrix Layout:**
```
[ScaleX,  ShearXY, ShearXZ, TranslateX]
[ShearYX, ScaleY,  ShearYZ, TranslateY]
[ShearZX, ShearZY, ScaleZ,  TranslateZ]
[0,       0,       0,       1         ]
```

**Example (rotation + translation):**
```openscad
angle = 45;
multmatrix([
    [cos(angle), -sin(angle), 0, 10],
    [sin(angle),  cos(angle), 0, 20],
    [0,           0,          1, 30],
    [0,           0,          0,  1]
]) cube(5);
```

---

### color

Sets the color for preview.

```openscad
color(c = [r, g, b, a]) { ... }
color(c = [r, g, b], alpha = a) { ... }
color("colorname", alpha) { ... }
color("#rrggbb") { ... }
```

**Parameters:**
- RGB values: 0.0 to 1.0
- Alpha: 0.0 (transparent) to 1.0 (opaque)
- Named colors: CSS color names (e.g., "red", "LightBlue", "DarkGreen")

**Note:** Color only affects preview (F5), not rendered output (F6).

**Examples:**
```openscad
color("red") cube(10);
color([1, 0.5, 0]) cube(10);  // Orange
color([1, 0, 0, 0.5]) cube(10);  // Semi-transparent red
color("#FF5500") cube(10);
```

---

### offset (2D only)

Expands or contracts 2D shapes.

```openscad
offset(r = radius) { ... }
offset(delta = distance, chamfer = true/false) { ... }
```

**Parameters:**
- `r` - Radial offset (rounded corners)
- `delta` - Linear offset (sharp corners)
- `chamfer` - Chamfer corners when using delta

**Examples:**
```openscad
offset(r=5) square(10);      // Rounded expansion
offset(r=-2) square(10);     // Rounded contraction
offset(delta=5) square(10);  // Sharp expansion
offset(delta=5, chamfer=true) square(10);  // Chamfered
```

**Common Patterns:**
```openscad
// Fillet inside corners
offset(r=-3) offset(delta=3) polygon(...);

// Round outside corners
offset(r=3) offset(delta=-3) polygon(...);
```

---

## Boolean Operations

### union

Combines objects (logical OR).

```openscad
union() {
    object1();
    object2();
}
```

**Note:** Union is implicit when objects are grouped without an operation.

**Example:**
```openscad
union() {
    cube(10);
    translate([5, 5, 5]) sphere(8);
}
```

---

### difference

Subtracts objects from first child (logical AND NOT).

```openscad
difference() {
    base_object();
    subtracted1();
    subtracted2();
}
```

**Important:**
- First child is the base
- All subsequent children are subtracted
- Subtracted objects must overlap (use epsilon for coincident surfaces)

**Example:**
```openscad
difference() {
    cube(20);
    translate([10, 10, -1]) cylinder(h=22, r=5);
}
```

---

### intersection

Keeps only overlapping volume (logical AND).

```openscad
intersection() {
    object1();
    object2();
}
```

**Example:**
```openscad
intersection() {
    cube(15, center=true);
    sphere(10);
}
```

---

## Extrusions

### linear_extrude

Extrudes 2D shape along Z axis.

```openscad
linear_extrude(height, center, convexity, twist, slices, scale, $fn) { 2D_shape }
```

**Parameters:**
- `height` - Extrusion height
- `center` - Center vertically (default: false)
- `twist` - Rotation in degrees over height
- `scale` - Scale factor at top (number or [x,y])
- `slices` - Number of intermediate layers
- `convexity` - For preview rendering

**Examples:**
```openscad
linear_extrude(10) circle(5);
linear_extrude(height=10, twist=90) square(5);
linear_extrude(height=20, scale=0) circle(10);  // Cone
linear_extrude(height=10, scale=[2, 0.5]) square(5);
```

---

### rotate_extrude

Rotates 2D shape around Z axis (lathe).

```openscad
rotate_extrude(angle, convexity, $fn) { 2D_shape }
```

**Parameters:**
- `angle` - Degrees to rotate (default: 360)
- `convexity` - For preview rendering

**Requirements:**
- 2D shape must be entirely on one side of Y axis (X >= 0 recommended)
- Shape must not touch Y axis at a single point

**Examples:**
```openscad
// Torus
rotate_extrude() translate([10, 0]) circle(3);

// Partial rotation (hook)
rotate_extrude(angle=270) translate([10, 0]) circle(3);

// Vase profile
rotate_extrude($fn=100)
    polygon([[5,0], [10,0], [8,20], [6,30], [7,35], [5,35]]);
```

---

## Mathematical Functions

### Trigonometric (all use degrees)

| Function | Description |
|----------|-------------|
| `sin(deg)` | Sine |
| `cos(deg)` | Cosine |
| `tan(deg)` | Tangent |
| `asin(x)` | Arc sine (-90 to 90) |
| `acos(x)` | Arc cosine (0 to 180) |
| `atan(x)` | Arc tangent (-90 to 90) |
| `atan2(y, x)` | Two-argument arc tangent (-180 to 180) |

### General Math

| Function | Description |
|----------|-------------|
| `abs(x)` | Absolute value |
| `sign(x)` | Sign (-1, 0, or 1) |
| `floor(x)` | Round down |
| `ceil(x)` | Round up |
| `round(x)` | Round to nearest |
| `min(a, b, ...)` | Minimum value |
| `max(a, b, ...)` | Maximum value |
| `sqrt(x)` | Square root |
| `pow(base, exp)` | Power (also `^` operator) |
| `exp(x)` | e^x |
| `ln(x)` | Natural logarithm |
| `log(x)` | Base-10 logarithm |

### Vector Math

| Function | Description |
|----------|-------------|
| `norm(v)` | Euclidean length of vector |
| `cross(v1, v2)` | Cross product (3D or 2D) |

### Random

```openscad
rands(min, max, count, seed)
```
Returns vector of `count` random numbers in [min, max).

---

## String Functions

| Function | Description |
|----------|-------------|
| `str(...)` | Concatenate arguments to string |
| `chr(n)` | Character from Unicode code point |
| `ord(s)` | Unicode code point of first character |
| `len(s)` | Length of string |
| `search(...)` | Search for values |

**Examples:**
```openscad
s = str("Value: ", 42);  // "Value: 42"
c = chr(65);             // "A"
n = ord("A");            // 65
```

---

## Type Functions

| Function | Description |
|----------|-------------|
| `is_undef(x)` | True if undefined |
| `is_bool(x)` | True if boolean |
| `is_num(x)` | True if number |
| `is_string(x)` | True if string |
| `is_list(x)` | True if list/vector |
| `is_function(x)` | True if function |

---

## List/Vector Functions

| Function | Description |
|----------|-------------|
| `len(v)` | Number of elements |
| `concat(v1, v2, ...)` | Concatenate vectors |
| `lookup(key, table)` | Interpolate in key-value table |

**List Comprehensions:**
```openscad
[for (i = [0:10]) i*i]                    // Squares
[for (i = list) if (condition) expr]      // Filtered
[for (x = [0:2], y = [0:2]) [x, y]]       // Nested
[for (i = [0:10]) let(s = i*i) [i, s]]    // With let
```

---

## Control Flow

### for

```openscad
for (var = range_or_list) { ... }
for (var1 = list1, var2 = list2) { ... }
```

**Examples:**
```openscad
for (i = [0:5]) translate([i*10, 0, 0]) cube(5);
for (angle = [0:45:359]) rotate([0, 0, angle]) translate([20, 0, 0]) sphere(3);
for (p = [[0,0], [10,0], [5,10]]) translate(p) sphere(2);
```

---

### intersection_for

Like for, but intersects results instead of union.

```openscad
intersection_for (var = list) { ... }
```

---

### if / else

```openscad
if (condition) {
    // when true
} else if (other_condition) {
    // when other is true
} else {
    // otherwise
}
```

---

### let

Assigns local variables.

```openscad
let (var1 = expr1, var2 = expr2) { ... }
```

---

### Conditional Expression

```openscad
result = condition ? value_if_true : value_if_false;
```

---

## Modules and Functions

### Module Definition

```openscad
module name(param1, param2 = default, ...) {
    // body
}
```

### children()

Access objects passed to module.

```openscad
children()           // All children
children(i)          // Child at index i
children([start:end])  // Range of children
$children            // Number of children
```

### Function Definition

```openscad
function name(param1, param2 = default) = expression;

// With let
function name(params) =
    let (temp = calculation)
    result_expression;
```

### Function Literals (Lambdas)

```openscad
f = function(x) x * x;
echo(f(5));  // 25
```

---

## Special Variables

### Resolution
- `$fa` - Minimum angle per fragment (default: 12)
- `$fs` - Minimum size per fragment (default: 2)
- `$fn` - Fixed fragment count (0 = use $fa/$fs)

### Animation
- `$t` - Time variable (0 to 1)

### Preview
- `$preview` - true in F5 preview, false in F6 render

### Viewport
- `$vpr` - Viewport rotation [x, y, z]
- `$vpt` - Viewport translation [x, y, z]
- `$vpd` - Viewport camera distance
- `$vpf` - Viewport field of view

### Module Context
- `$children` - Number of child objects
- `$parent_modules` - Count of modules in call stack
- `parent_module(i)` - Name of module i levels up

---

## Operators

### Arithmetic
`+`, `-`, `*`, `/`, `%` (modulo), `^` (power)

### Comparison
`<`, `<=`, `==`, `!=`, `>=`, `>`

### Logical
`&&` (and), `||` (or), `!` (not)

### Vector
- `v[i]` - Index access
- `v.x`, `v.y`, `v.z` - Named access (first 3 elements)
- Vector +/- Vector (element-wise)
- Vector * Number (scale)
- Vector * Vector (dot product)
- Matrix * Vector (transform)

---

## Import/Export

### import

```openscad
import("file.stl", convexity=N);
import("file.dxf", layer="name");
import("file.svg", layer="name", id="element_id");
```

**Supported formats:** STL, OFF, OBJ, AMF, 3MF, DXF, SVG

### include

```openscad
include <file.scad>
```
Includes file as if pasted at that location.

### use

```openscad
use <file.scad>
```
Imports modules and functions only (no top-level execution).

### surface

```openscad
surface(file="heightmap.dat", center=true, convexity=N);
surface(file="image.png", center=true, invert=false);
```

---

## Debugging

### echo

```openscad
echo("message");
echo(var=var);  // Auto-labeled
echo("x=", x, " y=", y);
```

### assert

```openscad
assert(condition);
assert(condition, "error message");
```

### render

```openscad
render(convexity=N) { ... }
```
Forces CGAL rendering in preview.

### Modifier Characters

| Char | Name | Effect |
|------|------|--------|
| `%` | Background | Transparent, ignored in render |
| `#` | Debug | Highlighted in pink |
| `!` | Root | Only show this subtree |
| `*` | Disable | Comment out subtree |

**Examples:**
```openscad
difference() {
    cube(10);
    #cylinder(h=15, r=3);  // Show in pink
}

%cube(20);  // Transparent reference
*sphere(5);  // Disabled
!cube(5);   // Only this shows
```

---

## Hull and Minkowski

### hull

Convex hull of children.

```openscad
hull() {
    translate([0, 0, 0]) sphere(5);
    translate([20, 0, 0]) sphere(5);
}
```

### minkowski

Minkowski sum of children.

```openscad
minkowski() {
    cube(10);
    sphere(2);  // Rounds all edges
}
```

**Warning:** Minkowski is computationally expensive, especially with high $fn.

---

## projection

Projects 3D to 2D on XY plane.

```openscad
projection(cut=false) { 3D_shape }  // Shadow
projection(cut=true) { 3D_shape }   // Slice at Z=0
```

---

## fill (2D)

Removes holes from 2D shapes.

```openscad
fill() { 2D_shape_with_holes }
```
