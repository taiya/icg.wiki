![teaser](http://gfx.uvic.ca/teaching/icg/ass_raytrace/teaser.png)   

###Due: Oct.4 (Sunday), 2015, 11:55 pm, submit on Connex.   

-----------
## Description
In this assignment you will write a simple ray tracer. The core requirement is to write a ray tracer that minimally ray traces a sphere from a fixed point of view. To improve your grade you can add rendering features such as mirror reflections, shadows, anti-aliasing, etc. A list of possible improvements is provided below. Other enhancements are possible and will be considered, but it is best to consult the TA/instructor first!!

## Grading
At the marking demo session please bring with you a printout with an explicit list of features that you think you have completed and handle it to the TA.

## Getting started 
See this page: https://github.com/luckysama/icg/wiki/Compile-ECS354

## Basic Functionality
The program compiles and renders (see [example](http://gfx.uvic.ca/teaching/icg/ass_raytrace/basic.png)): 

- **one sphere**, 
- with a given **surface material**,
- illuminated by a single **light source** 
- and from a **fixed point of view**.

In the demo session, demonstrate how to change rendering parameters (e.g. light position, color, material parameters). 
**note:** no user-interface is required, during the demo simply modify the sources and re-compile/run.
  
## Advanced Functionality

**Modeling**

- Add a **floor** to your scene (i.e. ray-plane intersection)
- Create a [Cornell Box](http://gfx.uvic.ca/teaching/icg/ass_raytrace/cornell_box.png) scene (i.e. ray-quad intersection) (no need to have an area light)
- Add ability to trace a **triangle mesh** (i.e. ray-triangle intersection and *.obj file format)

**Rendering**

- Cast the object's **shadows** in the scene
- Develop a **reflective** material for the sphere
- Develop a **refractive** material for the sphere
- Ability to add a **texture** to your geometry
- Implement alternative **lights** types (e.g. directional or area light)
- Cast more rays to **anti-alias** the image

**Acceleration**

- write a **multi-threaded** ray tracer (OpenMP) and analyze the performances w.r.t. number of threads.
- develop acceleration **data structures** to ray-trace your scene    

**Software Engineering**

- code **quality** (e.g. organization, Object Oriented programming)
- use of **git** repository (i.e. frequent commits with quality log messages)
- software **documentation** (comments)
