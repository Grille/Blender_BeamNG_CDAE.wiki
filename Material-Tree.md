This addon offers what-you-see-is-what-you-get material editing by parsing your Blender materials to BeamNG materials.
There are some nodes included to help with that, also to be correctly parsed your material must follow a certain structure, if you deviate your material may look different in-game or doesn’t export at all.

Here is an example material tree:
<img alt="Cap_tree" src="https://github.com/user-attachments/assets/0e4e2392-0142-403b-aab8-8dcc242eb9f7" />

The tree is parsed backwards from the `MaterialOutput` node.
## Nodes
### `BNG Material`
Adds some advanced shader settings and finishes the material to look correct in blender.
This node can usually be omitted if you don’t use transparency.
### 'BNG Stage Mix'
Mixes 2 shaders together, you can mix up to 4 shaders by chaining this node.
Base expects either a shader (like `BNG BDSF 1.5`) or the output of another `BNG Stage Mix` node.
Overlay only accepts shaders.





<img alt="Cap0" src="https://github.com/user-attachments/assets/20a92260-5f6d-4c90-8a55-e4e379b33eec" />
<img alt="Cap2" src="https://github.com/user-attachments/assets/58e2d0bf-a766-4799-bbb6-7f8340d31c46" />


