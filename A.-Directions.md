Line directions have 3 main directions:
- `s` for straight.
- `u` for up.
- `d` for down.

So for example, if you wanted, you could just input `s` in `n1:connect(n2)` and it would simply draw a straight line from `n1` to `n2`.

![example1](https://github.com/blystii/railroad-diagram-luau/blob/master/Assets/straight.png)

To chain directions, you could chain them in a string like `du` (down then up).

![example2](https://github.com/blystii/railroad-diagram-luau/blob/master/Assets/downup.png)

You can also make the lines longer by adding a number after the direction, for instance, `d2s2` would draw a line downwards with length 2, then draw a straight line with length 2 from `n1` to `n2`.

![example3](https://github.com/blystii/railroad-diagram-luau/blob/master/Assets/down2straight2.png)

Writing the direction in uppercase makes it go to the opposite direction. So `D` would draw this.

![example4](https://github.com/blystii/railroad-diagram-luau/blob/master/Assets/oppositedown.png)

Directions are also relative to the last direction, so if you input `Ds` it would draw an opposite down line then continue it with a straight line.

![example5](https://github.com/blystii/railroad-diagram-luau/blob/master/Assets/oppositedownstraight.png)

And `sDsDs` would draw this snake-shaped line.

![example6](https://github.com/blystii/railroad-diagram-luau/blob/master/Assets/straightoppositedownstraightoppositedownstraight.png)
