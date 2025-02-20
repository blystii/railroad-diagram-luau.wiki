# `generator.setup()`

Prepares the file at `path` for generating the diagram.

<h3>Parameters</h3>

- `path: string` The path to the file to setup (must be `.svg` file).
- `properties: { ... }` A table containing all the properties you want for your diagram:

Property name | Description
:-:|:-:
`canvas_size: { x: number, y: number }` | Sets the output's canvas size
`min_size: { x: number, y: number }` | The minimum size (width & height) a node can be
`arrows: boolean` | Whether the diagram will contain arrows or not
`title: string` | The title of the diagram
`corner_radius: number` | The radius of terminals and lines' corners (default `5`)
`thickness: number` | The thickness of the lines (default `1`)

To access these properties you can use `generator.properties` after setting up.

<h3>Returns</h3>

- The start and end nodes.

# `generator.endFile()`

Ends the current open file and removes the start and end nodes if they were not connected to anything.

# `<node>.new()`

*Where `<node>` is either Terminal or NonTerminal*

Creates a new node of type `<node>` and adds it to the diagram.

<h3>Parameters</h3>

- `text: string` The text displayed on the node.
- `min_size: { x: number, y: number }` The minimum size of the node (default `"generator.properties.min_size"`).

<h3>Returns</h3>

- An instance of the node.

# `Line.new()`

Creates a new line connecting `n1` and `n2`.

<h3>Parameters</h3>

- `n1: Terminal | NonTerminal` The node to connect from.
- `n2: Terminal | NonTerminal` The node to connect to.
- `direction: string` The direction of the line (for more information go to [directions](https://github.com/blystii/railroad-diagram-luau/wiki/C.-Directions)) (default `"s"`).
- `length: string` Repeats `direction` `length` times (default `1`).

<h3>Returns</h3>

- An instance of the line.

# `<node>:connect()`

Shortcut of `Line.new()`, passes `self` as `n1` and the rest of the arguments.

# `<node>:lock()`

Locks `<node>` in place, meaning it cannot change positions even if you tried to connect a line to it.

# `<node|line>:remove()`

*Where `<node|line>` is either Terminal, NonTerminal or Line.*

Removes `<node|line>` from the diagram.
