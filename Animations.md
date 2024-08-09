An animation defines how individual blocks appear usually using block entities. 

The animation can be set in CLI using the `--animation` or `-a` option with the name of the animation and optional parameters in `[]`. It might be necessary to use quotes around the whole argument to prevent the shell from interpreting the parameters, 
e.g. `-a 'plop[duration=8]'`. Multiple parameters can be comma separated, e.g. `-a 'float[x=7,y=8,z=9]'`

This page lists all animation presets currently available in plop, you can also write your own.

---

### `none`

No animation, block just appears.

![plop_none](https://github.com/user-attachments/assets/ab0a0d20-4561-4c5b-9967-84be886eb859)

_There are no further options._

---

### `plop`
[`PlopAnimation.php`](../blob/master/src/Animation/PlopAnimation.php)

The block spawns in the center of its target location while being tiny and grows to full size.

![plop_plop](https://github.com/user-attachments/assets/7c2be249-5c97-4e14-9590-d01be463e425)

_Available options:_

Option | Type | Description | Default | Example
---|---|---|---|---
`duration` | `int` | Duration of the animation in ticks | `4` | `'plop[duration=8]'`

---

### `grow`
[`GrowAnimation.php`](../blob/master/src/Animation/GrowAnimation.php)

The block grows flat from the bottom to the full size.

![plop_grow](https://github.com/user-attachments/assets/9830369d-2cf7-4e5b-ad39-4b8814fe6773)

_Available options:_

Option | Type | Description | Default | Example
---|---|---|---|---
`duration` | `int` | Duration of the animation in ticks | `4` | `'grow[duration=8]'`

---

### `drop`
[`DropAnimation.php`](../blob/master/src/Animation/DropAnimation.php)

The block drops from above into place while growing in size.

![plop_drop](https://github.com/user-attachments/assets/76eff713-d75b-4e71-acd6-2a8258e4629e)

_Available options:_

Option | Type | Description | Default | Example
---|---|---|---|---
`duration` | `int` | Duration of the animation in ticks | `4` | `'drop[duration=8]'`
`height` | `int` | Height in blocks to drop from | `40` | `'drop[height=10]'`

---

### `float`
[`FloatAnimation.php`](../blob/master/src/Animation/FloatAnimation.php)

The block floats into position from a specified starting position.

![plop_float](https://github.com/user-attachments/assets/7d03a72d-5b51-484f-9499-c2ddcd2cf610)

_Available options:_

Option | Type | Description | Default | Example
---|---|---|---|---
`duration` | `int` | Duration of the animation in ticks | `4` | `'float[duration=8]'`
`x` | `int` | Relative X coordinate for the starting position | `0` | `'float[x=7,y=8,z=9]'`
`y` | `int` | Relative Y coordinate for the starting position | `0` | `'float[x=7,y=8,z=9]'`
`z` | `int` | Relative Z coordinate for the starting position | `0` | `'float[x=7,y=8,z=9]'`