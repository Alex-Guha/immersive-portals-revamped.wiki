Sable's air pressure varies from 1.5 to 0 across a dimension. In the last 40 blocks before the top of a dimension, the pressure rapidly falls from what it was, to 0.

| Dimension | Drop to 0 start | Pressure prior to drop |
| :--- | :---: | :---: |
| Nether (top 128) | y=88 | 0.88 |
| Overworld (top 320) | y=280 | 0.42 |
| End (top 256) | y=216 | 0.42 |

Naturally, this causes issues for dimension stacks. Ships are largely unable to fly up through, at least without significant momentum.

### The solution is to make a datapack.
For example, `data/<your datapack name>/dimension_physics/nether.json`:
```
{
  "dimension": "minecraft:the_nether",
  "priority": 1001,
  "base_pressure": 1.0,
  "pressure_function": [
    {"altitude": 0,   "value": 1.14, "slope": -0.0046},
    {"altitude": 32,  "value": 1.0,  "slope": -0.004},
    {"altitude": 128, "value": 0.68, "slope": -0.0027}
  ]
}
```

Generally, for a dimension with sea level `s` and top `t`:
1. Make a point for the bottom, the sea level `s`, every 200 blocks or less above it, and the top `t`. Start the bottom no lower than `s - 101`.
2. For each point, `value = exp(-0.004 * (altitude − s))` and `slope = −0.004 * value`
3. Leave out the drop to 0. Whatever the top point's value is, everything above it will hold the same.

This results in:
- `Overworld (sea level 63, top 320): (-38, 1.498, -0.00599), (63, 1.0, -0.004), (263, 0.449, -0.0018), (320, 0.358, -0.00143)`
- `End (sea level 0, top 256): (0, 1.0, -0.004), (200, 0.449, -0.0018), (256, 0.359, -0.00144)`

#### Tips:
- Always fix the lower dimension of any given transition.
- One file per dimension.
- `priority` > 1000 so it wins over other files

It is also possible to circumvent this by changing the dimension's topY - you can move the topY of the lower dimension under the other's cutoff, around 40-50 blocks down. This is not recommended, as it can interfere with terrain.