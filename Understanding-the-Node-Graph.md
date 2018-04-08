# Node Graph
The Node Graph is an editor which allows you to use [Nodes](https://github.com/jangafx/VectorayGen-Public/wiki/Node-Types) that are linked together to create [Vector Fields](https://github.com/jangafx/VectorayGen-Public/wiki/What-is-a-Vector-Field%3F).

For instance, if you wanted to make a vector field that pulls particles towards a point, you could use a fade node with its fade type set to be a point. You then change its strength to be Min: -1 and Max: -.5 to orient all of the vectors towards this point. This could be considered 'Point Attraction' due to the particles being pulled towards a singular point in space. 

![Point Attraction Settings](https://i.imgur.com/xAG5bF9.png)

**The result of the above settings: Point Attraction**

![Point Attraction.](https://thumbs.gfycat.com/CourteousUntidyGazelle-size_restricted.gif)

## Using The Node Graph 
All commands below are performed in the Node Graph Tab. For instance, to show the Node Menu you need to **Right-Click** inside of the Node Graphs blank space (not on a node) for the menu to appear.

Here is an example vector field graph in the Node Graph.

![Node Graph Image](https://i.imgur.com/9ZGjdXv.png)

| Action              | Command   | |
| ---------------------- | :---: | :---: |
| Open Node Menu | **Right-Click** | ![Node Menu](https://thumbs.gfycat.com/ClosedTotalBlueshark-size_restricted.gif) |
| Spawn Node From Node Menu | **Highlight + Left-Click** | ![Spawn Node From Menu](https://thumbs.gfycat.com/IcyTotalBlackbird-size_restricted.gif) |
| Connect Two Nodes | **Left-Click any Output Pin and drag the Connection to the Input Pin you wish to connect to. You can also connect Nodes by going from an Output Pin to an Input Pin (Backwards)** | ![](https://thumbs.gfycat.com/DefiantHeartyDwarfrabbit-size_restricted.gif) |
| Overwrite A Node Connection | **Left-Click any Pin and drag the Connection to the Pin you want to connect to.** | ![](https://thumbs.gfycat.com/WarmSpiritedDodobird-size_restricted.gif) |
| Delete A Node Connection | **Left-Click Connection then press the DELETE Key or Right-Click the Connection and select 'Delete' from the Menu** | ![](https://thumbs.gfycat.com/HollowUnsteadyHerculesbeetle-size_restricted.gif)|
| Delete A Node Connection (Short-Hand) | **Left-Click the Input Pin of a node where you want to delete the Connection to it.** | ![](https://thumbs.gfycat.com/DirtyIdleAustralianfurseal-size_restricted.gif) |
| Delete A Node | **Select Nodes Then Press DELETE Key or Right-Click the Node and select 'Delete' from the Menu** | ![](https://thumbs.gfycat.com/ScentedAptIvorybilledwoodpecker-size_restricted.gif) |
| Select A Node | **Left-Click** | ![](https://thumbs.gfycat.com/SlimBlondAngelfish-size_restricted.gif) |
| Add A Node To Your Selection | **Ctrl + Left-Click** | ![](https://thumbs.gfycat.com/AcclaimedFewIndianabat-size_restricted.gif) |
| Box Selection | **Left-Click in blank space and drag the selection box over the nodes you want to select** | ![](https://thumbs.gfycat.com/NearUnhealthyChinesecrocodilelizard-size_restricted.gif) |
| Add To Box Selection | **Ctrl + Left-Click in blank space and drag the selection box over the nodes you want to select** | ![](https://thumbs.gfycat.com/VillainousComplexBlackmamba-size_restricted.gif) |
| Pan Node Graph Camera | **Middle Mouse Button and drag -OR- Shift + Left-Click and drag** | ![](https://thumbs.gfycat.com/FilthyDisfiguredIchthyostega-size_restricted.gif) |
| Zoom In/Out Node Graph Camera | **Scroll Wheel Up/Down** | ![](https://thumbs.gfycat.com/ComplexWeeAxolotl-size_restricted.gif) |
| Move A Node | **Left-Click on Node and drag. All selected nodes will move.** | ![](https://thumbs.gfycat.com/FickleTenderBergerpicard-size_restricted.gif) |
| Preview A Node/Graph In 3d Preview Window | **Double Left-Click The Node. You will then see that the previewed node has a light blue outline around it, signifying that it is the node being shown in the viewport. This previewed node is also what will be exported when you choose to export nodes.** | ![](https://thumbs.gfycat.com/CostlyPotableGoral-size_restricted.gif) |
| Edit A Nodes Properties | **When Using Left-Click to select a node you can see the editable properties of the node in the 'Node Info' Tab.** | ![](https://thumbs.gfycat.com/RemoteAlarmedIsopod-size_restricted.gif) |

## Spawning Nodes

Nodes can be spawned from the Node Menu as well as from the shortcuts listed below.

All Key Bindings listed below are Rebindable.

![Rebindable Keys Image](https://i.imgur.com/T13EInm.png)

| Generator Nodes | Command       |
| ---------- | :---------:        |
| [Coil](https://github.com/jangafx/VectorayGen-Public/wiki/Node-Types#coil)       | **3 + Left-Click** |
| [Constant](https://github.com/jangafx/VectorayGen-Public/wiki/Node-Types#constant)   | **1 + Left-Click** |
| [Fade](https://github.com/jangafx/VectorayGen-Public/wiki/Node-Types#fade)       | **2 + Left-Click** |
| [Random](https://github.com/jangafx/VectorayGen-Public/wiki/Node-Types#random)     | **4 + Left-Click** |  

| Transformation Nodes | Command  |
| ---------- | :---------------:  |
| [Negate](https://github.com/jangafx/VectorayGen-Public/wiki/Node-Types#negate)     | **N + Left-Click** |
| [Normalize](https://github.com/jangafx/VectorayGen-Public/wiki/Node-Types#normalize)  | **B + Left-Click** |
| [Power](https://github.com/jangafx/VectorayGen-Public/wiki/Node-Types#power)      | **E + Left-Click** |
| [Rotate](https://github.com/jangafx/VectorayGen-Public/wiki/Node-Types#rotate)     | **R + Left-Click** |
| [Scale](https://github.com/jangafx/VectorayGen-Public/wiki/Node-Types#scale)      | **Q + Left-Click** |
| [Swizzle](https://github.com/jangafx/VectorayGen-Public/wiki/Node-Types#swizzle)    | **W + Left-Click** |
| [Translate](https://github.com/jangafx/VectorayGen-Public/wiki/Node-Types#translate)  | **T + Left-Click** |  

| Composition Nodes | Command |
| ------------ | :----------: |
| [Add](https://github.com/jangafx/VectorayGen-Public/wiki/Node-Types#add)          | **A + Left-Click** |
| [Cross](https://github.com/jangafx/VectorayGen-Public/wiki/Node-Types#cross)       | **G + Left-Click** |
| [Divide](https://github.com/jangafx/VectorayGen-Public/wiki/Node-Types#divide)      | **D + Left-Click** |
| [Multiply](https://github.com/jangafx/VectorayGen-Public/wiki/Node-Types#multiply)     | **M + Left-Click** |
| [Select](https://github.com/jangafx/VectorayGen-Public/wiki/Node-Types#select)      | **S + Left-Click** |
| [Subtract](https://github.com/jangafx/VectorayGen-Public/wiki/Node-Types#subtract)     | **F + Left-Click** |

