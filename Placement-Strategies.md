A placement strategy defines in which order and at which speed blocks of the structure are added to the world.

The placement strategy can be set in CLI using the `--placement` or `-p` option with the name of the placement strategy and optional parameters in `[]`. It might be necessary to use quotes around the whole argument to prevent the shell from interpreting the parameters, 
e.g. `-p 'random[perTick=3]'`. Multiple parameters can be comma separated, e.g. `-p 'propagation[x=7,y=8,z=9]'`.

This page lists all placement strategy presets currently available in plop, you can also write your own.

---

### `full`
[`FullPlacementStrategy.php`](../blob/master/src/Placement/FullPlacementStrategy.php)

The default and simplest placement strategy `full` just places all blocks at the same time.

![plop_full](https://github.com/user-attachments/assets/cf5243aa-ed9b-433d-bb73-45d36675c163)


_There are no further options._

---

### `random`
[`RandomPlacementStrategy.php`](../blob/master/src/Placement/RandomPlacementStrategy.php)

Place blocks randomly.

![plop_random](https://github.com/user-attachments/assets/06c30c27-4c04-488a-925a-b425b37efa80)

_Available options:_

Option | Type | Description | Default | Example
---|---|---|---|---
`perTick` | `int` | Number of blocks that should be placed at the same time each tick | `1` | `'random[perTick=5]'`

---

### `random-y`
[`AxisPlacementStrategy.php`](../blob/master/src/Placement/AxisPlacementStrategy.php)

Place blocks randomly in each Y layer, from the lowest Y layer to the highest Y layer.

![plop_random-y](https://github.com/user-attachments/assets/91d1eee5-df52-4f1a-ae53-5785093d8152)

Available options:

Option | Type | Description | Default | Example
---|---|---|---|---
`perTick` | `int` | Number of blocks that should be placed at the same time each tick | `1` | `'random-y[perTick=5]'`

---

### `xzy`
[`AxisPlacementStrategy.php`](../blob/master/src/Placement/AxisPlacementStrategy.php)

Place blocks on the X axis first, then on the Z axis, and finally on the Y axis.

![plop_xzy](https://github.com/user-attachments/assets/fae29042-c95c-46d0-8f51-3c968719229d)

_Available options:_

Option | Type | Description | Default | Example
---|---|---|---|---
`perTick` | `int` | Number of blocks that should be placed at the same time each tick | `1` | `'xzy[perTick=5]'`

---

### `propagation`
[`PropagationPlacementStrategy.php`](../blob/master/src/Placement/PropagationPlacementStrategy.php)

Place blocks starting from one point, propagating in all directions.

![plop_propagation](https://github.com/user-attachments/assets/656056e1-6e18-4d9e-8470-24a72bf3b415)

_Available options:_

Option | Type | Description | Default | Example
---|---|---|---|---
`perTick` | `int` | Number of blocks that should be placed at the same time each tick | `1` | `'propagation[perTick=5]'`
`x` | `int` | Relative X coordinate for the starting position | `0` | `'propagation[x=7,y=8,z=9]'`
`y` | `int` | Relative Y coordinate for the starting position | `0` | `'propagation[x=7,y=8,z=9]'`
`z` | `int` | Relative Z coordinate for the starting position | `0` | `'propagation[x=7,y=8,z=9]'`
`threshold` | `float` | Distance threshold for finding neighbouring blocks | `0.5` | `'propagation[threshold=2.7]'`

---

### `same-material`
[`SameMaterialPlacementStrategy.php`](../blob/master/src/Placement/SameMaterialPlacementStrategy.php)

Places blocks grouped by block type.

![plop_same-material](https://github.com/user-attachments/assets/415796d1-b239-4836-8afb-891f28f20353)

_Available options:_

Option | Type | Description | Default | Example
---|---|---|---|---
`perTick` | `int` | Number of blocks that should be placed at the same time each tick | `1` | `'xzy[perTick=5]'`




