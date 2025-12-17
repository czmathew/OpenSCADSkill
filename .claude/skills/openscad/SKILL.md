---
name: openscad
description: OpenSCAD is a 3D CAD modeling language for creating parametric models through code. Use this skill when writing .scad files, creating 3D printable objects, debugging OpenSCAD models, working with CSG operations (union, difference, intersection), or designing parametric mechanical parts.
---

# OpenSCAD Skill

OpenSCAD is a functional programming language for creating 2D/3D solid models. Models are defined through code and rendered into 3D meshes that can be exported to formats like STL for 3D printing.

## Core Concepts

### Script Structure
```openscad
variable = value;
object();
operator() object();
operator() { object(); object(); }
```

### Comments
```openscad
// Single line comment
/* Multi-line
   comment */
```

## Data Types

### Numbers
- 64-bit IEEE floating point
- Special constant: `PI`
- Infinity: `inf = 1e200 * 1e200;`
- Not a number: `nan = 0 / 0;`

### Booleans
- Values: `true`, `false`
- False values: `false`, `0`, `-0`, `""`, `[]`, `undef`
- Everything else is true (including `[0]`, `"false"`, `[false]`)

### Strings
```openscad
"string with \"escapes\" and \n newlines"
// Escape sequences: \\, \t, \n, \r, \x21 (hex), \u03a9 (unicode)
```

### Vectors (Arrays)
```openscad
v = [1, 2, 3];
v[0]        // First element (0-indexed)
v.x, v.y, v.z  // First three elements
len(v)      // Length
```

### Ranges
```openscad
[start : end]           // Default increment of 1
[start : increment : end]
[0:10]      // 0,1,2,3,4,5,6,7,8,9,10
[0:2:10]    // 0,2,4,6,8,10
```

## Variables

Variables are assigned once per scope (like constants). The last assignment in a scope wins.

```openscad
x = 10;
// x = x + 1;  // NOT valid - no iteration

// Special variables start with $
$fn = 100;  // Resolution
```

### Special Variables for Circle Resolution
- `$fa` - Minimum angle per fragment (default: 12)
- `$fs` - Minimum fragment size (default: 2)
- `$fn` - Fixed number of fragments (0 = use $fa/$fs, >0 overrides)

```openscad
sphere(10, $fn=100);  // High resolution sphere
```

### Other Special Variables
- `$t` - Animation time (0 to 1)
- `$preview` - true in preview (F5), false in render (F6)
- `$vpr`, `$vpt`, `$vpd`, `$vpf` - Viewport rotation, translation, distance, FOV

## 3D Primitives

### cube
```openscad
cube(size);                    // Cube with all sides = size
cube([x, y, z]);               // Rectangular prism
cube([x, y, z], center=true);  // Centered at origin
```

### sphere
```openscad
sphere(r=radius);
sphere(d=diameter);
sphere(r=10, $fn=100);  // High resolution
```

### cylinder
```openscad
cylinder(h=height, r=radius);
cylinder(h=height, r1=bottom_r, r2=top_r);  // Cone
cylinder(h=height, d=diameter);
cylinder(h=height, d1=bottom_d, d2=top_d);
cylinder(h=10, r=5, center=true);
```

### polyhedron
```openscad
polyhedron(
    points = [[x0,y0,z0], [x1,y1,z1], ...],
    faces = [[p0,p1,p2,...], ...]  // Clockwise from outside
);
```
Faces must be ordered clockwise when viewed from outside (left-hand rule).

## 2D Primitives

### square
```openscad
square(size);
square([width, height]);
square([width, height], center=true);
```

### circle
```openscad
circle(r=radius);
circle(d=diameter);
circle(r=10, $fn=6);  // Hexagon
```

### polygon
```openscad
polygon(points=[[x0,y0], [x1,y1], ...]);
polygon(points=[[...]], paths=[[0,1,2], [3,4,5]]);  // With holes
```

### text
```openscad
text("Hello", size=10, font="Liberation Sans");
text("Text", size=10, halign="center", valign="center");
// halign: "left", "center", "right"
// valign: "top", "center", "baseline", "bottom"
```

## Transformations

### translate
```openscad
translate([x, y, z]) object();
translate([10, 0, 0]) cube(5);
```

### rotate
```openscad
rotate([x_deg, y_deg, z_deg]) object();
rotate(a=45, v=[0, 0, 1]) object();  // 45 deg around Z
rotate(45) square(10);  // 2D rotation around Z
```
Rotation order: X, then Y, then Z. Right-hand rule for direction.

### scale
```openscad
scale([x, y, z]) object();
scale([2, 1, 0.5]) cube(10);
```

### resize
```openscad
resize([x, y, z]) object();  // Absolute size
resize([30, 0, 0], auto=true) object();  // Proportional
```

### mirror
```openscad
mirror([1, 0, 0]) object();  // Mirror across YZ plane
mirror([1, 1, 0]) object();  // Mirror across diagonal
```

### multmatrix
```openscad
multmatrix(m = [[...], [...], [...], [...]]) object();
// 4x4 transformation matrix
```

### color
```openscad
color("red") object();
color([r, g, b]) object();      // 0.0 to 1.0
color([r, g, b, a]) object();   // With alpha
color("#FF0000") object();      // Hex
```
Only affects preview (F5), not render (F6).

## Boolean Operations

### union
```openscad
union() {
    cube(10);
    sphere(8);
}
// Implicit union when objects are grouped
```

### difference
```openscad
difference() {
    cube(10);           // Base object
    sphere(8);          // Subtracted
    cylinder(h=20, r=2); // Also subtracted
}
```

### intersection
```openscad
intersection() {
    cube(10);
    sphere(8);
}
```

## Extrusions

### linear_extrude
```openscad
linear_extrude(height=10) circle(5);
linear_extrude(height=10, twist=90) square(5);
linear_extrude(height=10, scale=2) circle(5);
linear_extrude(height=10, slices=20, twist=360) circle(5);
```

### rotate_extrude
```openscad
rotate_extrude() translate([10, 0]) circle(5);  // Torus
rotate_extrude(angle=180) translate([10, 0]) square(5);
```
2D shape must be on X>=0 side of Y-axis.

## Control Flow

### for loop
```openscad
for (i = [0:10]) translate([i*5, 0, 0]) cube(2);
for (i = [0:2:10]) echo(i);  // 0, 2, 4, 6, 8, 10
for (p = [[0,0], [10,0], [5,10]]) translate(p) sphere(1);

// Multiple variables
for (x = [0:2], y = [0:2]) translate([x*10, y*10, 0]) cube(5);
```

### if statement
```openscad
if (condition) {
    object1();
} else {
    object2();
}

if (x > 0) cube(x);
else if (x < 0) sphere(-x);
else cylinder(h=1, r=1);
```

### Conditional expression
```openscad
result = condition ? value_if_true : value_if_false;
size = (large) ? 100 : 10;
```

### let statement
```openscad
let (a = 10, b = a * 2) {
    cube([a, b, a]);
}
```

## Modules

```openscad
module myBox(width, height, depth=10) {
    cube([width, height, depth]);
}

myBox(20, 30);
myBox(width=20, height=30, depth=15);
```

### children()
```openscad
module twice() {
    children();
    translate([20, 0, 0]) children();
}

twice() cube(10);

// Specific children
module distribute() {
    for (i = [0:$children-1])
        translate([i*20, 0, 0]) children(i);
}
```

## Functions

```openscad
function add(a, b) = a + b;
function factorial(n) = n <= 1 ? 1 : n * factorial(n-1);

x = add(3, 4);  // 7

// With let
function distance(p1, p2) =
    let(dx = p2[0]-p1[0], dy = p2[1]-p1[1])
    sqrt(dx*dx + dy*dy);
```

## List Comprehensions

```openscad
list = [for (i = [0:10]) i*i];  // [0,1,4,9,16,25,36,49,64,81,100]
list = [for (i = [0:10]) if (i%2==0) i];  // [0,2,4,6,8,10]
list = [for (x=[0:2], y=[0:2]) [x,y]];  // All combinations
```

## Mathematical Functions

### Trigonometry (degrees)
`sin()`, `cos()`, `tan()`, `asin()`, `acos()`, `atan()`, `atan2(y,x)`

### Other Math
- `abs()`, `sign()`, `floor()`, `ceil()`, `round()`
- `min()`, `max()`, `sqrt()`, `pow(base, exp)`, `exp()`, `ln()`, `log()`
- `norm(vector)` - Euclidean length
- `cross(v1, v2)` - Cross product

### String Functions
- `str(...)` - Concatenate to string
- `chr(code)` - Character from code
- `ord(char)` - Code from character
- `len(string)` - Length

### Vector Functions
- `concat(v1, v2, ...)` - Concatenate vectors
- `len(vector)` - Number of elements

## Other Operations

### hull
```openscad
hull() {
    translate([0, 0, 0]) sphere(5);
    translate([20, 0, 0]) sphere(5);
}
```

### minkowski
```openscad
minkowski() {
    cube(10);
    sphere(2);  // Rounds edges
}
```

### offset (2D)
```openscad
offset(r=5) square(10);   // Rounded expansion
offset(delta=5) square(10);  // Sharp expansion
offset(r=-2) square(10);  // Shrink
```

### projection
```openscad
projection() sphere(10);  // Shadow on XY plane
projection(cut=true) sphere(10);  // Slice at Z=0
```

## Import/Include

```openscad
include <filename.scad>  // Include everything
use <filename.scad>      // Import only modules/functions

import("model.stl");
import("drawing.dxf", layer="outline");
import("image.svg");
```

## Debugging

### echo
```openscad
echo("Value is ", x);
echo(x=x, y=y);  // Labels automatically
```

### Modifier Characters
- `%` - Transparent/background (ignore in render)
- `#` - Debug highlight (show in pink)
- `!` - Root (show only this)
- `*` - Disable (comment out)

```openscad
difference() {
    cube(10);
    #translate([5,5,0]) cylinder(h=15, r=3);  // Show hole
}
```

### render
```openscad
render() { ... }  // Force CGAL render in preview
render(convexity=10) { ... }
```

## Best Practices

1. **Use meaningful variable names** and comment complex sections
2. **Create reusable modules** for repeated geometry
3. **Use $fn sparingly** - high values slow rendering significantly
4. **Test with $preview**: `$fn = $preview ? 32 : 100;`
5. **Ensure manifold geometry** for 3D printing - no holes, self-intersections
6. **Use difference() carefully** - objects must overlap slightly (epsilon)
7. **Order matters in difference()** - first child is base, rest are subtracted
8. **Transformations are right-to-left** - closest to object applies first

## Common Patterns

### Hollow Box
```openscad
module hollowBox(outer, wall) {
    difference() {
        cube(outer);
        translate([wall, wall, wall])
            cube([outer[0]-2*wall, outer[1]-2*wall, outer[2]]);
    }
}
```

### Rounded Cube
```openscad
module roundedCube(size, r) {
    hull() {
        for (x = [r, size[0]-r])
            for (y = [r, size[1]-r])
                translate([x, y, 0])
                    cylinder(h=size[2], r=r);
    }
}
```

### Cylinder with Hole
```openscad
module tube(h, outer_r, inner_r) {
    difference() {
        cylinder(h=h, r=outer_r);
        translate([0, 0, -1])
            cylinder(h=h+2, r=inner_r);
    }
}
```

### Array of Objects
```openscad
module array(nx, ny, spacing) {
    for (x = [0:nx-1], y = [0:ny-1])
        translate([x*spacing, y*spacing, 0])
            children();
}

array(3, 4, 15) cube(10);
```

## Undersized Holes Fix

Circles/cylinders are inscribed polygons, so holes are undersized. To compensate:

```openscad
module trueHole(r, h) {
    cylinder(h=h, r=r/cos(180/$fn), $fn=$fn);
}
```

## File Extensions
- `.scad` - OpenSCAD source files
- `.stl` - Export for 3D printing
- `.dxf` - 2D export
- `.svg` - 2D export
- `.png` - Image export
