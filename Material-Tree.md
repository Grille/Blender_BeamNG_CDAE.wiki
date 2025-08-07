This addon offers what-you-see-is-what-you-get material editing by parsing your Blender materials to BeamNG materials.
There are some nodes included to help with that, but to be correctly parsed your material must follow a certain structure, if you deviate your material may look different in-game or doesn’t export at all.

Here is an example material tree:
<img alt="Cap_tree" src="https://github.com/user-attachments/assets/0e4e2392-0142-403b-aab8-8dcc242eb9f7" />

The tree is parsed backwards from the `MaterialOutput` node.

## Nodes
Most of these nodes are optional or can be represented by built-in nodes.
Though it can be difficult to impossible to access certain BeamNG features without them.\
Some nodes have pairs of shader/alpha sockets, these must always stay together when linked to another node.

### `BNG Material`
Adds some advanced shader settings and finishes the material to look correct in blender.
This node can usually be omitted if you don’t use transparency.

### `BNG Stage Mix`
Mixes 2 shaders together, you can mix up to 4 shaders by chaining this node.

### `BNG BSDF 1.5`
Represents a BeamNG PBR Shader

### `BNG Factor` & `BNG Factor (Color)`
Used to add the factor/scaling component when using a texture.

### `BNG Detail Color`
Enables the color detail layer.
Must feed directly into a shader nodes `Base Color` socket

### `BNG Detail Normal`
Enables the normal detail layer.
Must feed directly into a shader nodes `Normal` socket

### `BNG Detail UV Scale`
Used to add the UV scaling of the BeamNG detail layers, both layers for color and normal must use the same scaling.
<img alt="CaptureScaleTree" src="https://github.com/user-attachments/assets/654221d0-bc87-4276-80b4-d7182dab96ab" />

<img alt="Cap0" src="https://github.com/user-attachments/assets/20a92260-5f6d-4c90-8a55-e4e379b33eec" />
<img alt="Cap2" src="https://github.com/user-attachments/assets/58e2d0bf-a766-4799-bbb6-7f8340d31c46" />


