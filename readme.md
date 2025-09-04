I learned and did the following in this lesson:

Building with Primitives: I built a haunted house, roof, graves, door, and bushes using basic Three.js primitives like BoxGeometry, PlaneGeometry, and ConeGeometry. This reinforced the importance of understanding and mastering these fundamental shapes.

Creating Realistic Scenes: I used PBR (Physically Based Rendering) textures from Poly Haven to give the objects a realistic look. I learned how to download different texture maps (diffuse, normal, ao, roughness, displacement) and apply them to MeshStandardMaterial.

Optimizing Textures: I optimized textures by setting the correct resolution, choosing the right file format (JPG for most textures, PNG for normals), and combining multiple maps into a single file to improve performance.

Advanced Techniques: I implemented several advanced visual effects:

Using an alphaMap to create a faded edge for the floor.

Employing a displacementMap with a high-segment plane to add realistic terrain variation.

Correcting z-fighting by slightly offsetting overlapping meshes.

Using THREE.RepeatWrapping to tile textures and make them look seamless.

Procedural Generation: I used trigonometry (Math.sin() and Math.cos()) and a for loop to procedurally generate and position 30 graves in a randomized circle around the house. This taught me how to automate the placement of objects in a scene.

Code Structure: I learned to use THREE.Group to organize related objects (like the house components or the graves) to easily move or scale them as a whole. I also practiced reusing the same geometry and material across multiple meshes to save memory and improve performance.

Debugging: I used a Debug UI to fine-tune values like displacementScale and displacementBias, which is a good practice for finding the perfect visual settings without manually changing the code.

New Tools: I was introduced to a new Timer class as an alternative to the standard Clock for more reliable time tracking in the tick function.
