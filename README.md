# Boids Quadtree Simulation

A C-based flocking simulation comparing brute-force neighbor search with quadtree spatial partitioning and incremental tree updates. Raylib provides visualization; a separate benchmark measures search methods without a window.

## How it works

A quadtree recursively divides the area into four regions so queries skip irrelevant regions. The update method adjusts the tree between frames instead of rebuilding it. Nearest search prunes boxes that cannot improve the best candidate.

## Build and run

You need GCC and make. Raylib 5.5 is bundled and built by the Makefile. On Windows, use w64devkit; Linux needs X11 development libraries. See `STARTER_README.md` for platform setup.

In the project directory run `make`, then `./boids` (Windows: `./boids.exe`). Run `make test` for checks, `make bench` for the benchmark and `make clean` to remove build products.

In the simulation, M switches between brute, quadtree and update; T toggles quadtree boxes; R restarts the flock.

## Benchmark and tests

Example: `./bench --method quadtree --n 10000 --nearest 5000`. Replace `quadtree` with `brute` or `update` to compare methods. Use `./bench.exe` on Windows. See the starter instructions for options.

The project discussion reported 55/55 successful tests, a 20.1x nearest-search speedup over brute force and a 64.4% reduction in tree upkeep at 10,000 boids. These results were not rerun for this README and depend on the machine and workload. In the reported 10,000-boid run, tree upkeep fell from 4.639 ms to 1.650 ms, but frame time rose from 158.964 ms to 178.370 ms (about 12.2%). For 5,000 nearest searches, the reported times were 251.40 ms for brute force and 12.50 ms for quadtree.

## Layout and attribution

`src/` contains the simulation, quadtree and benchmark; `tests/` contains checks; `raylib/` contains the bundled library and license. The Makefile builds the project. `.gitignore` excludes generated products and local IDE settings.

This university project uses provided starter code. The starter instructions identify quadtree operations in `src/quadtree.c` and `buildTree`, `findNeighborsQuadtree` and `updateTree` in `src/boids.c` as student work. Helpers, the simulation framework, tests and original instructions were provided; the instructions are preserved in `STARTER_README.md`.