Here are some examples I made:

<details>
<summary><code>value</code></summary>

Reference: https://www.json.org/img/value.png

Output:

![example1](https://github.com/blystii/railroad-diagram-luau/blob/master/Assets/example1.png)

Source code:
```lua
local _s, _e = generator.setup(out, { arrows = false, title = "value", corner_radius = 10, thickness = 2, min_size = { x = 60, y = 20 } })
local a = NonTerminal.new("whitespace")
local b = NonTerminal.new("string")
local c = NonTerminal.new("number")
local d = NonTerminal.new("object")
local e = NonTerminal.new("array")
local f = Terminal.new("true")
local g = Terminal.new("false")
local h = Terminal.new("null")
local i = NonTerminal.new("whitespace")

_s:connect(a, "s2")

a:connect(b)
a:connect(c, "d")
a:connect(d, "d2")
a:connect(e, "d3")
a:connect(f, "d4")
a:connect(g, "d5")
a:connect(h, "d6")

b:connect(i)
c:connect(i, "u")
d:connect(i, "u2")
e:connect(i, "u3")
f:connect(i, "u4")
g:connect(i, "u5")
h:connect(i, "u6")

i:connect(_e)
```

</details>

<details>
<summary><code>number</code></summary>

Reference: https://www.json.org/img/number.png

Output:

![example2](https://github.com/blystii/railroad-diagram-luau/blob/master/Assets/example2.png)

Source code:
```lua
local _s, _e = generator.setup(out, { arrows = false, title = "number", corner_radius = 10, thickness = 2 })
local a = Terminal.new("-")
local b = Terminal.new("0")
local c = NonTerminal.new("digit 1-9")
local d = NonTerminal.new("digit")
local e = Terminal.new(".")
local f = NonTerminal.new("digit")
local g = Terminal.new("E")
local h = Terminal.new("e")
local i = Terminal.new("-")
local j = Terminal.new("+")
local k = NonTerminal.new("digit")

_s:connect(a, "d")
_s:connect(b, "s3.5")
a:connect(b, "us")
a:connect(c, "uD1.5s1.5D")
c:connect(d, "Ds2D")
d:connect(d, "s1.5Us3D")
d:connect(e, "s1.5u4.5D5.5s4D1.5")
e:connect(f, "s2")
f:connect(f, "sUs2.5D")
f:connect(g, "su7D8s6D1.5u")
g:connect(i, "du")
f:connect(h, "su7D8s6D1.5s")
h:connect(j, "sd")
h:connect(k, "s4")
i:connect(k, "ds0.5")
j:connect(k, "us0.5")
k:connect(k, "Us1.5D")
k:connect(_e, "u9.5")
b:connect(_e, "s5")
c:connect(_e, "su2.5s4")
```

</details>
