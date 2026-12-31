# Problems faced and how they were solved

### 1. Bindings drifted away from the engine
Hand-written bindings for each language had each fallen about 150 functions behind a C interface of nearly 300. Fix: the typed
layers are generated from the header by a tool, a test fails if the checked-in files differ from what the tool would write,
and one call-by-name entry point lets a new language start with a single declaration. Array lengths travel with the
array and output buffers come back inside the result, removing two classes of memory corruption that no binding language
reports as a compile error.

### 2. A texture-baking loop that never ended
Mip generation looped forever on block-compressed formats: each level was padded up to a whole 4x4 block, so 2x2 padded
back to 4x4. The loop now follows the logical size and only the encoder's copy is padded (2026-07-28).

### 3. Asset packs failed with "corrupt pack"
A pack header holds offsets, and the header's length depends on how many digits those offsets have, so serialising once and
adding the length came out short by exactly the extra digits. The header is now serialised to a fixed point. A separate bug
opened the payload file write-only and then read it back; both were caught by the tests.

### 4. Mesh optimisation took minutes on 2,000 triangles
The optimiser rescanned every triangle at every step (quadratic). A vertex-to-triangle adjacency table and
cache-adjacent candidates only fixed it.

### 5. Parallel tests deleting each other's files
Pack tests shared a temporary directory keyed on the process id. Also, an uncapped workspace test run saturated all 12 cores of
a shared machine and starved its remote shell. CI and the container file now cap CPU, memory and build jobs.

### 6. The browser build did not compile
The renderer mapped buffers that WebGL cannot map and carried an unused dependency that would not compile to WebAssembly; a
Lottie animation dependency was unresolvable from the public registry and was removed (2026-12-18). Ember Duel then ran
on WebGL.

### 7. An instrument that tested itself
The seam-crossing test walks every outdoor level of the demo city. Its first run found a bug in the instrument: a route
built from a level's bounding box passes through a corner inside the bounds but outside every volume, where there is
correctly no ground. That case became its own test. Across 14 levels the walker then crossed 162 chunk seams on 53,714
frames with no collision-coverage failure.

### 8. A review loop that undid a fix
In the project's AI-assisted critique harness, a blocker caps a pass's score, so passes with an open blocker tied, and the
tie-break kept the earliest. A corrected camera was discarded four times. A tie between capped passes now goes to the later
one. The same week, reports that contradicted themselves ("9 providers", "3 of four senses unavailable") were rewritten to
count the critic lenses.

### 9. Silent success on a wrong call
`assign_material` took a slot index; passing a name set no key, assigned slot 0 and reported success for four materials.
Names are now refused with the fix spelled out. A default radius of one metre for a radial array placed copies outside the
model and the booleans subtracted nothing with a clean ledger; the radius is required now.

### 10. Tests that depended on the machine
A set of tests passed only on certain hardware and a hot reload missed a file restored with an unchanged timestamp; both
were fixed on 2026-12-18 together with newly reported compiler lints.
