There are three categories of nodes available: 
 - generators, 
 - transformations,
 - compositions. 

A generator node takes no input and produces some output, a transformation takes one input and produces one output, and a composition takes two inputs and produces one output. 

The node graph contains a set of nodes connected by links and describes how vectors are generated and manipulated. A node graph have to contain at least one generator node as a starting point to be valid. Each node holds a set of vectors used for calculations, which are used as inputs for connected output nodes. 

The following section will explain how each node functions in detail.

# Generator Nodes

## Coil

This node simulates the magnetic field induced by a current going through a wire loop, as described by the [Biot-Savart law](https://en.wikipedia.org/wiki/Biot%E2%80%93Savart_law#Electric_currents_(along_a_closed_curve/wire)). In practice this calculates a vector field curling around a closed ring of some size and orientation. The vectors are strong near the ring and fades in strength further away from it.

### Parameters

 - **Origin**: The position of the center of the ring.
 - **Orientation**: Pitch (X) and roll (Y) rotation angles (in degrees).
 - **Radius**: The size of the ring, half the diameter. 
 - **Strength**: A scaling factor effecting the relative size of the vectors. 

***NOTE***: Due to the physical nature of the calculations for this node, the arrows themselves might look *very* large when they overlap with the ring of the coil. This is not a bug. This might be avoided by moving the origin of the ring slightly. 

## Constant
## Fade
## Random


# Transformation Nodes

## Negate
## Normalize
## Power
## Rotate
## Scale
## Swizzle
## Translate


# Composition Nodes

## Add
## Cross
## Divide
## Multiply
## Select
## Subtract