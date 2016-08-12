Each WorldServer-entity with a specified location and graphical representation is considered a (virtual) 'Object'.
Objects are what the user sees overlayed to the real world, when he looks at the virtual space.

An Object may have a name, a description, information on location/orientation/scaling, and a 3d model.
For these models the glTF file format is used (https://www.khronos.org/gltf).
When an Object does not provide a 3d model, its name is displayed floating in the virtual space.

Objects can be created and manipulated by Agents.