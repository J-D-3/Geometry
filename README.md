# Geometry

A small convenience header-only library for linear algebra and 2D computational geometry (C++11).

> **Status:** not maintained since 2017 (last change: 2017-07-10). The code is kept for reference.
> The projects that once used it (`density-clustering`, `MinimalHomotopy`) have since dropped it.

## Purpose

The library grew out of personal need: several of my projects required basic vector maths and a few
2D geometry algorithms, and I did not want them to depend on something as heavy as Boost. It is a
single header with no dependencies beyond the standard library.

## Contents

Everything lives in `include/geometry/geometry.hpp`.

**Namespace `geom`** - n-dimensional basics
- Constants: `pi`, `e`, `golden_ratio`, `sqrt2`, `sqrt3`
- Helpers: `sign()`, `in_range()` (floating-point comparison with tolerance)
- `Angle` (`rad()`, `deg()`, `arc_length()`), `rad_to_deg()`, `deg_to_rad()`, `arc_to_angle()`
- `Vec<T, N>`: fixed-size vector backed by `std::array`, integer or floating-point coordinates;
  `x()/y()/z()` accessors, `Get<I>()`, `operator[]`, `print()`, `as_doubles()`
- Operators: `+`, `-`, `+=`, `-=`, scalar `*` and `/`, dot product `v1 * v2`, `==`, `!=`, `<<`
- Functions: `norm()`, `normalize()`, `dist()`, `square_dist()`, `dist_manhattan()`, `product()`, `print()`
- `point_cloud<T, N>` (= `std::vector<Vec<T, N>>`) and n-dimensional `bounding_box()`
  (axis-aligned hyper-cuboid)

**Namespace `geom2d`** - 2D geometry
- `Vec2D<T>`, `polygon<T>`, `point_cloud<T>`, `LineSegment<T>`, `Rectangle`
- Vector ops: `cross()`, `perpendicular()`, `normal()`
- Angles: `angle()` (signed), `enclosed_angle()` (0..180 deg), `positive_angle()` (0..360 deg)
- Point tests: `point_in_triangle()`, `point_in_polygon()`
- Algorithms: `convex_hull()`, `min_enclosing_parallelogram()`, `bounding_box()`,
  `segment_intersection()` (with `OverlapStrategy`), `area()`, `centroid()`

## Usage

Add `include/` to your include path and include the header:

```cpp
#include "geometry/geometry.hpp"
#include <iostream>

int main() {
	geom::Vec<double, 3> a( 1.0, -1.0, -2.2 );
	geom::Vec<double, 3> b( 3.0,  1.0, -0.2 );
	std::cout << geom::normalize( a - b ).print() << std::endl;   // (-0.577, -0.577, -0.577)

	geom2d::polygon<int> triangle( { { 0, 0 }, { 2, 0 }, { 1, 1 } } );
	std::cout << geom2d::area( triangle ) << std::endl;            // 1

	std::vector<geom2d::Vec2D<int>> points( { { 1, 1 }, { -1, -3 }, { 10, 10 }, { -3, -5 }, { 0, 5 } } );
	auto hull = geom2d::convex_hull( points );                       // polygon<int>
	std::cout << geom::print( hull ) << std::endl;
}
```

More examples are in `test/examples/` (`ex1.hpp`: vectors and norms, `ex2.hpp`: polygon area,
`ex3.hpp`: point in polygon and convex hull).

## Build and test

There is no build system; the library is header-only. The tests are a single assert-based program,
`test/geom_test_main.cpp`, covering vectors, angles, convex hull, point in polygon, polygon area,
rectangles, minimal enclosing parallelogram, segment intersections and the examples.

```sh
cd test
g++ -std=c++11 -g -I../include geom_test_main.cpp -o run
./run
```

Note: `test/compile_and_run.sh` omits `-I../include` and only works if the include path is set
elsewhere. The tests rely on `assert`, so do not build them with `-DNDEBUG`.
There is no CI; the tests were last run in 2017.

## License

Distributed under the MIT Software License (X11 license). See `LICENSE`.
