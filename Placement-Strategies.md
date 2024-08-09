A placement strategy defines in which order and at which speed blocks of the structure are added to the world.

The placement strategy can be used in CLI using the `--placement` or `-p` option with the name of the placement strategy and optional parameters in `[]`. It might be necessary to use quotes around the whole argument to prevent the shell from interpreting the parameters, 
e.g. `-p 'random[perTick=3]'`.

This page lists all placement strategies currently available in plop, you can also write your own.

### `full`
[`FullPlacementStrategy.php`](../blob/master/src/Placement/FullPlacementStrategy.php)

The default and simplest placement strategy `full` just places all blocks at the same time.

_There are no further options._
