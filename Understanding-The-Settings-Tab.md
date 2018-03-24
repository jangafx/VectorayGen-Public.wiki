The Settings tab houses most settings in the software from Particle Visualization to Bounding Box Sizes and Vector Field Densities. 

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
* **Pos X, Y, Z:** This is the position of the bounding box in the 3D viewports space. This is for visualization purposes only and the field will not be exported with an offset. 
* **Pitch, Yaw, Roll:** This is the orientation of the bounding box. This is for visualization purposes only and the field will not be exported with a custom orientation.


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


## Particle Settings
## Misc Settings
## Keybindings