# rsmsh

rsmsh generates tetrahedral and surface meshes for finite element and
finite volume solvers. You can build a model from solids and sheets,
combine them with boolean operations or import STEP, STL and OBJ files.

## Material interfaces

rsmsh samples each edge once and triangulates each face on its surface.
At a curved interface, both regions use the same vertices and triangles.
The tetrahedra on opposite sides meet face to face.

![The curved interface has 16 boundary nodes and 8 interior nodes. The same 30 triangles bound both volumes, shown apart on the right.](docs/figures/interface.svg)

A cylindrical surface divides this block into two regions. rsmsh generated
166 tetrahedra above the interface and 144 below it. Each green triangle
is a face of one tetrahedron in each region.

The mesh retains the material of each cell and the orientation of its
edges and faces. You can name ports and boundaries, pair periodic faces
and place the mid-edge nodes of quadratic elements on the original curves
and surfaces.

## Python

The Python package and Rust crate in this release use the name `rapidmesh`.

```sh
python -m pip install rapidmesh
```

This example cuts a through hole of radius 0.8 in a 4 x 4 x 2 block.

```python
import rapidmesh as rm

g = rm.Geometry(maxh=0.4)
g.box(4, 4, 2)
g.cylinder(radius=0.8, height=2, position=(2, 2, 0), void=True)

mesh = g.mesh()
mesh.write_msh("block.msh")
mesh.write_vtu("block.vtu")
```

The [Python API](python/README.md) exposes the points, connectivity,
material tags and named sets as arrays. You can also write an OpenFOAM
case or an input file for CalculiX or Abaqus.

## Rust

The [unit cell example](crates/rapidmesh/examples/unit_cell.rs) places a
conducting patch on a substrate, pairs the opposite sides of the cell
and names the ports. Run it from the repository root.

```sh
cargo run --release -p rapidmesh --example unit_cell
```

## Benchmarks

The [benchmark figures](docs/README.md) compare mesh size, meshing time
and the smallest dihedral angle on the same input geometries.

## License

rsmsh is available under the [GNU Affero General Public License v3.0](LICENSE)
or a commercial license. For commercial licensing and support, contact
[Milan Rother](mailto:info@milanrother.com).

Versions up to 0.6.0 were published under the MIT license. Contributions
require a contributor license agreement so that the project can remain
available under both licenses.
