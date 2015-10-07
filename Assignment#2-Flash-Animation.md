![teaser](hw_flash/halloween.png)

## Description
In this assignment you will create a simple 2D application in OpenGL. A simple flash animation is shown in [this video](hw_flash/halloween.mp4). The core requirement is to write a system that allows you to edit a Bezier polygon and draw a simple shape. To improve your grade you can add more features as mentioned in the list below. For operations involving convolutions you can either perform them on the CPU or the GPU (but CPU implementation will be worth less points!).

## Getting started
Simply pull the new code from the course git repository. Note that your **laptop might not be compatible with OpenGL>=3.2**. The computers in the lab have already been tested, so **if** you want to use your own machine it is your responsibility to invest in getting the code framework up and running! Post related questions on the GitHub issue tracker... and help each other!!

## Basic functionality (70%)
- editing system for bezier polygons (position + tangents)
- one bezier animation path (translates objects around scene)
- one level of transformation hierarchy (e.g. flapping wings)

## Advanced Functionality

### Modeling 
- generate the sun with a Gaussian convolution (see teaser)
- anti-alias your animation

### Animation
- easy in/out for the animation path
- build a system for key-framing your animation
- use a little bit of physics (collision, gravity, etc..)