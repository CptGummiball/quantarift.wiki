# Coordinate Computation Array

Runs the projects of the research tree, one at a time. See [Exploration and Research](Exploration-and-Research).

* **Size:** 11 wide × 9 high × 7 deep. The plant stands behind its controller (Coordinate Computation Controller).
* **Ports:** exactly 1 × Quantum Data Port. Ports go on the cells with a cyan corner in the maps; every other cell there is Quantum Casing.
* **Air:** cells drawn with a cross must stay empty. Cells left blank in the maps may hold anything.
* **Linking:** use the Rift Linker on the controller (or on the Quantum Data Port), then on the Rift Gate Controller. See [Plant Layouts](Plant-Layouts) for how to arrange the plants.

## Messages

| Message | What to do |
|---|---|
| (plant): wrong block at x y z - expected (part), found (block). | Put the expected part at that position (or air). |
| (plant): (n) ports of type (port), allowed (min) to (max). | Use the given number of ports of that type. |
| (plant): part of the structure is not loaded (x y z). Waiting. | Load that area (go closer); the check continues on its own. |
| (plant) is formed but not linked to a Rift Gate. | Link it with the Rift Linker. |

## Step by step

The pictures were taken in the game while the plant was built layer by layer (from the bottom up); the plant formed as shown. The maps show each layer from above: the back at the top, the controller at the bottom. The letters match the parts list.

**All parts:**

| | Key | Block | Count |
|---|---|---|---|
| <img src="images/items/quantum_casing.png" width="32" alt=""> | A | Quantum Casing | 209 |
| <img src="images/items/quantum_glass.png" width="32" alt=""> | B | Quantum Glass | 167 |
| <img src="images/items/logic_matrix.png" width="32" alt=""> | C | Logic Matrix | 72 |
| <img src="images/items/coordinate_array_controller.png" width="32" alt=""> | D | Coordinate Computation Controller | 1 |
| <img src="images/items/data_port.png" width="32" alt=""> | E | Quantum Data Port | 1 |

### Step 1: layer 1

![Step 1](images/guides/coordinate_array/01.jpg)

![Map of layer 1](images/guides/coordinate_array/grid-01.png)

Parts in this step: Quantum Casing (A) ×76, Quantum Data Port (E) ×1

### Step 2: layer 2

![Step 2](images/guides/coordinate_array/02.jpg)

![Map of layer 2](images/guides/coordinate_array/grid-02.png)

Parts in this step: Quantum Casing (A) ×4, Quantum Glass (B) ×27, Logic Matrix (C) ×12, Coordinate Computation Controller (D) ×1

### Step 3: layer 3

![Step 3](images/guides/coordinate_array/03.jpg)

![Map of layer 3](images/guides/coordinate_array/grid-03.png)

Parts in this step: Quantum Casing (A) ×4, Quantum Glass (B) ×28, Logic Matrix (C) ×12

### Step 4: layer 4

![Step 4](images/guides/coordinate_array/04.jpg)

![Map of layer 4](images/guides/coordinate_array/grid-04.png)

Parts in this step: Quantum Casing (A) ×4, Quantum Glass (B) ×28, Logic Matrix (C) ×12

### Step 5: layer 5

![Step 5](images/guides/coordinate_array/05.jpg)

![Map of layer 5](images/guides/coordinate_array/grid-05.png)

Parts in this step: Quantum Casing (A) ×32, Logic Matrix (C) ×12

### Step 6: layer 6

![Step 6](images/guides/coordinate_array/06.jpg)

![Map of layer 6](images/guides/coordinate_array/grid-06.png)

Parts in this step: Quantum Casing (A) ×4, Quantum Glass (B) ×28, Logic Matrix (C) ×12

### Step 7: layer 7

![Step 7](images/guides/coordinate_array/07.jpg)

![Map of layer 7](images/guides/coordinate_array/grid-07.png)

Parts in this step: Quantum Casing (A) ×4, Quantum Glass (B) ×28, Logic Matrix (C) ×12

### Step 8: layer 8

![Step 8](images/guides/coordinate_array/08.jpg)

![Map of layer 8](images/guides/coordinate_array/grid-08.png)

Parts in this step: Quantum Casing (A) ×4, Quantum Glass (B) ×28

### Step 9: layer 9

![Step 9](images/guides/coordinate_array/09.jpg)

![Map of layer 9](images/guides/coordinate_array/grid-09.png)

Parts in this step: Quantum Casing (A) ×77
