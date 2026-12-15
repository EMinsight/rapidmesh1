# Meshing benchmarks

These figures use the measurements from the RapidMesh release series,
before the switch to rspool. The two meshers use the same target size
for each geometry. Gmsh uses OpenCASCADE and its default 3D algorithm.

## Primitives and assemblies

![Minimum dihedral angle, meshing time and tetrahedron count by geometry](figures/vs_gmsh.svg)

## STEP files

The target size is one twenty-fifth of the bounding box diagonal. Gmsh
uses curvature sizing down to one eighth of that size. The time limit
is one minute per file.

![Minimum dihedral angle, meshing time and tetrahedron count by STEP file](figures/vs_gmsh_step.svg)

## Validation corpus

![Meshing time against tetrahedron count and distribution of minimum dihedral angles](figures/corpus.svg)
