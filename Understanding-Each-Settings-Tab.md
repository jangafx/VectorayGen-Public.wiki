The Settings tab houses most settings in the software from Particle Visualization to Bounding Box Sizes and Vector Field Densities. 

**If you are looking for controls or shortcuts to edit values in these tabs [follow this link.]**
(https://github.com/jangafx/VectorayGen-Public/wiki/Node-Info-Tab#useful-controls)

### Contents:
* [Bounding Box Settings](https://github.com/jangafx/VectorayGen-Public/wiki/Understanding-Each-Settings-Tab#bounding-box-settings)
* [Vector Settings](https://github.com/jangafx/VectorayGen-Public/wiki/Understanding-Each-Settings-Tab#vector-settings)
* [Particle Settings](https://github.com/jangafx/VectorayGen-Public/wiki/Understanding-Each-Settings-Tab#particle-settings)

## Bounding Box Settings
![](https://i.imgur.com/GPZalUE.png)

***

**Thickness:** Controls the thickness of the bounding box lines in the 3D Viewport.

![](https://i.imgur.com/wkNU3th.png)
![](https://thumbs.gfycat.com/ScornfulMediumBlueshark-size_restricted.gif)

***

**Color:** Controls the color of the bounding box lines in the 3D Viewport.

![](https://thumbs.gfycat.com/PleasantCourteousDassie-size_restricted.gif)
![](https://thumbs.gfycat.com/HarmlessLikelyBarnswallow-size_restricted.gif)

***

**Reference Units:** This changes the exported bounding box size. We highly recommend that you keep 256 (units) selected. In the vector fields exported file the bounding box size may be -1 -1 -1 | 1 1 1 in size which would be extremely small in UE4. Use the smaller options if your engine reads vector fields in meters. 

![](https://i.imgur.com/b7mbQSc.png) 

***

**Bounding Box:** Houses settings that control the size, position, and orientation of your bounding box.

![](https://i.imgur.com/hDT7Mgj.png)
![](https://thumbs.gfycat.com/TintedCoarseHermitcrab-size_restricted.gif)

* **Min X, Y, Z:** This is the minimum range regarding the size of your bounding box in units based on your reference units.
* **Max X, Y, Z:** This is the maximum range regarding the size of your bounding box in units based on your reference units.
* **Pos X, Y, Z:** This is the position of the bounding box in the 3D viewports space. _**This is for visualization purposes only and the field will not be exported with an offset. **_
* **Pitch, Yaw, Roll:** This is the orientation of the bounding box. _**This is for visualization purposes only and the field will not be exported with a custom orientation.**_


## Vector Settings

![](https://i.imgur.com/88AMEaQ.png)

***

**Number:** Houses settings that allow you to control the density and file size of your vector field.

![](https://i.imgur.com/C633Stb.png)

* **Max File Size (Make it so):** This gives you a target size to force your vector field to adhere to by clicking the button that says "Make it so". Enter your desired file size and click the button, once you do this the vector field will then change densities to be as close to that file size as possible.

_1000 kB Target file size and the changes it makes to the vector field after clicking "Make it so":_

![](https://thumbs.gfycat.com/ThunderousJadedBluebottle-size_restricted.gif)

* **Constant Density:** This checkbox enables or disables the ability for the vector field to hold a constant density based on a multiple of your choice. Unchecking the box will make the Vector Density Input Box Disappear.
* **Vector Density:** This input box changes the density of the vector field evenly. 

![](https://thumbs.gfycat.com/ShallowFastImperatorangel-size_restricted.gif)
![](https://thumbs.gfycat.com/FamiliarDenseAquaticleech-size_restricted.gif)

* **Estimated File Size:** This is the estimated file size of your vector field upon exporting it.

***

**Color and Size:** This holds settings that decide how the vector field arrows are displayed in the 3D Viewport. _**(These settings are for visualization only and are not exported.)**_

![](https://i.imgur.com/hs7q2rY.png)

* **Color Mode: (Dropdown)** Determines how your vectors are colored. **_Position_** colors vector fields based on a global color gradient. _**Constant**_ allows you to choose the color of all vectors by changing the _Constant Color_ Option below.

![](https://thumbs.gfycat.com/BrightBlondArabianwildcat-size_restricted.gif)

* **Constant Color**: Allows you to change the color of all vectors in the vector field.
* **Select Blend Inner Color:** Allows you to change the color of vectors selected with the [Select](https://github.com/jangafx/VectorayGen-Public/wiki/Node-Types#select) node. 
* **Select Blend Outer Color:** Allows you to change the color of vectors NOT selected with the select node (outside of the selection shape).

_You can see here that the outside blend color is set to blue and the inside is actually red (though the indicator makes it seem pink)._
![](https://i.imgur.com/7nqeew9.png)

* **Vector Relative Size:** Allows you to change the size of the vectors relative to their actual size/length. Think of this as an exponent. 

***

**Tiling Mode:** Allows you to choose how the vector field is tiled in 3D space for each axis. These options affect how particles are simulated outside of the vector fields bounding box. _**(These settings are for visualization only and are not exported.)**_

![](https://i.imgur.com/CHRMDN0.png)

* **Tile X, Y, Z: (Dropdowns)** _**Clamp**_ clamps the vectors on the edge of the bounding box into infinity. _**Mirrored Repeat**_ mirrors the vector field forever in the directions of your choice. **_Repeat_** simply repeats the vector field throughout all of space. Unreal Engine 4 is able to simulate repeat for instance.

## Particle Settings
_**(These settings are for visualization only and are not exported.)**_

![](https://i.imgur.com/JtUv5jD.png)

**Color and Size:** Allows you to change the colors and size of the particles.

![](https://i.imgur.com/RvZ8STk.png)

* **Color Mode: (Dropdown)** _**Constant*_* sets a constant color. _**Lifetime**_ sets a start color and end color, then lerps between the two. _**Position**_ colors the particles according to their position in space.
* **Constant Color:** If color mode is set to _Constant_, it uses this color.
* **Lifetime Start Color:** If color mode is set to _Lifetime_, this is the color it uses at the beginning of a particles life.
* **Lifetime End Color:** If color mode is set to _Lifetime_, this is the color it uses at the end of a particles life.
* **Shading Offset:** Determines how bright a particle is. Think of higher values being more emissive. 
* **Radius:** Determines the radius of the particle. These values are by default very small to prevent massive amounts of overdraw.

***

**Fade and Lifetime:** Allows you to change the way particles fade out and control their lifetimes. 

![](https://i.imgur.com/GBsiHTy.png)

* **Fade Mode: (Dropdown)** **_Pop_** makes particles pop in and out of existence instantly with no radius change. **_Fade_** fades particles in at the start of their life and fades particles out at the start of their life. **_Lifetime_** makes particles pop into existence instantly and lerp to a radius of zero to the end of the life of the particle. 
* **Spawn Fade Time:** If the _Fade Mode_ is set to _Fade_, this controls the amount of time it takes to fade the particle in and out.
* **Minimum Lifetime:** Controls the minimum amount of time a particle will live.
* **Maximum Lifetime:** Controls the maximum amount of time a particle will life.

***

**Simulation:** Allows you to control how fast the simulation runs.

![](https://i.imgur.com/nWnpT9x.png)

* **Timestep:** This allows you to control how fast the simulation is running. 0.0167s by default is equal to 1 second. We should probably make this setting equal 1 by default so it's easier to understand...... **TOFIX**.

***

**Spawn Type:** Allows you to change the shape and size of the _Spawn Shape_ for the particles. 

![](https://i.imgur.com/lMq0LI8.png)

* **Spawn Shape: (Dropdown)** Defines the shape of the spawning location for all particles. **_Cube, Cylinder, and Sphere_** are the current shapes implemented.
* **Spawn on Surface: (Checkbox)** Determines if the particles spawn only on the surface of the _Spawn Shape_.
* **Spawn Stick to Bounding Box: (Checkbox)** Determines if the spawning location will move with the bounding box if the bounding box position is changed.
* **Min X, Y, Z**: Determines the _Spawn Shapes_ minimum size in each axis.
* **Max X, Y, Z**: Determines the _Spawn Shapes_ maximum size in each axis.
* **Rotate X, Y, Z:** Allows you to rotate the _Spawn Shape_ in the viewport. 

***

**Spawn Method:** Allows you to control how fast the particles are spawning and in what way.

![](https://i.imgur.com/4IZwcnY.png)

* **Spawn Method: (Dropdown)** **Constant Rate** sets particles to be spawned at a constant rate each second based on the _Spawn Rate_. **Single Burst** sets particles to burst in all at one time based on the _Burst Size_. **Repeating Bursts** sets particles to burst in all at one time in a repeating fashion based on the _Burst Size_ and the time between bursts is set by _Burst Repeat Time_.
* **Spawn Rate:** Determines how many particles spawn each second if _Spawn Method_ is set to _Constant Rate_.
* **Burst Size:** Determines how many particles spawn per burst if _Spawn Method_ is set to _Single Burst or Repeating Burst_.
* **Burst Repeat Time:** Determines how many seconds pass between each burst when _Spawn Method_ is set to _Repeating Burst_.
## Misc Settings
## Keybindings

**Rebindable Keybindings:** Keybindings that you can rebind by Left-Clicking on the orange box and pressing any combination of keys you want.

**Non-Rebindable Keybindings:** Keybindings that you cannot edit.

![](https://i.imgur.com/UaGM6tm.png)