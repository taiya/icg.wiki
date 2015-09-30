![teaser](http://gfx.uvic.ca/teaching/icg/ass_raytrace/teaser.png)   

~~~Due: Oct.4 (Sunday), 2015, 11:55 pm, submit on Connex.~~~
### New Due Date: Oct 6 11:55pm   

-----------
## Description
In this assignment you will write a simple ray tracer. The core requirement is to write a ray tracer that minimally ray traces a sphere from a fixed point of view. To improve your grade you can add rendering features such as mirror reflections, shadows, anti-aliasing, etc. A list of possible improvements is provided below. Other enhancements are possible and will be considered, but it is best to consult the TA/instructor first!!

## Grading
At the marking demo session please bring with you a printout with an explicit list of features that you think you have completed and handle it to the TA. The grade is saturated at 100%, but you can carry over 10% to any future assignments.

## Getting started 
See this page: https://github.com/luckysama/icg/wiki/Compile-ECS354

## Basic Functionality (70%)
The program compiles and renders (see [example](http://gfx.uvic.ca/teaching/icg/ass_raytrace/basic.png)): 

- **one sphere**,
- the **floor** of your scene (i.e. ray-plane intersection)
- with a given **surface material** (i.e. Phong shading model)
- illuminated by a single **light source** 
- and from a **fixed point of view**
- Cast the object's **shadows** in the scene



In the demo session, demonstrate how to change rendering parameters (e.g. light position, color, material parameters). 
**note:** no user-interface is required, during the demo simply modify the sources and re-compile/run.
  
## Advanced Functionality

**Modeling**


- Create a [Cornell Box](http://gfx.uvic.ca/teaching/icg/ass_raytrace/cornell_box.png) scene (i.e. ray-quad intersection) (no need to have an area light) (5%)
- Add ability to trace a **triangle mesh** (i.e. ray-triangle intersection and *.obj file format) (15%)

**Rendering**

- Develop a **reflective** material for the sphere (10%)
- Develop a **refractive** material for the sphere (5%)
- Ability to add a **texture** to your geometry (5%: 2% checkerboard +3% from image)
- Implement alternative **lights** types (e.g. area light) (10%)
- Cast more rays to **anti-alias** the image (5%)

**Acceleration**

- write a **multi-threaded** ray tracer (OpenMP) and analyze the performances w.r.t. number of threads. (1%)
- develop acceleration **data structures** to ray-trace your scene (15%)    

**Software Engineering**

- code **quality** (e.g. organization, Object Oriented programming) (1%)
- use of **git** repository (i.e. frequent commits with quality log messages) (1%)
- software **documentation** (comments) (1%)