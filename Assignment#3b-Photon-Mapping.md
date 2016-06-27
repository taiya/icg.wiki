![HW3b/teaser.jpg](HW3b/teaser.jpg)

*Teaser images from [1]*

You will use photon mapping to render a Cornell box with effects like caustics, light bleeding, and participating media. This goal can be subdivided into three parts:
- ray tracing (implementing an efficient ray tracer)
- photon mapping (implementing efficient storage/lookup of the photon map)
- rendering (implementing new lighting effects using the photon map)

The sub-tasks in these three parts are subdivided into two categories: basic and advanced. Tasks in the Basic category will allow you to obtain a **B-**. The advanced tasks can be used to improve your grade and  **difficulty** is annotated in parenthesis beside each item. Renderings having a visual quality as shown in the teaser image above will award you an **A+**.

# Ray Tracing
![HW3/geometry.jpg](HW3/geometry.jpg)

- load and display the Cornell Box.
    - The model can be downloaded here: http://graphics.cs.williams.edu/data/meshes.xml
    - There are many Cornell Box models included, including one with water, which is useful to demo caustics.
- implement a basic ray-intersection acceleration method
    - suggestion: compute a bounding box for each object at load time, check for an intersection with bounding box before checking for an intersection with the object's triangles.
- implement basic multi-threaded acceleration
    - suggestion: `#pragma omp parallel for` on your ray tracing loop.
- implement improved supersampling by jittering your samples.
    - suggestion: Give each sample a random offset from the center of the pixel in the range [-1,+1].
- implement a tent filter (aka. bilinear filter) on your supersamples to reduce noise.

## Advanced
- **(medium)** use multi-jittered sampling with N-rooks to further improve the look of your supersampling, which improves performance by requiring fewer samples to get good results.
    - See this Pixar paper: http://graphics.pixar.com/library/MultiJitteredSampling/paper.pdf
- **(medium)** use SSE intrinsics from `<xmmintrin.h>` to speed up your intersection tests.
    - SSE intrinsics are built-in functions that allow you to perform 4 floating point or integer instructions in parallel. You can use this to, for example, compute the ray intersection of 4 triangles in parallel.
    - Be sure to compile for x64 (rather than x86/Win32) to make your life easier (wrt. data alignment).
    - See: http://stackoverflow.com/questions/1389712/getting-started-with-sse
- **(hard)** use a work-stealing scheduler to better leverage multi-core CPUs. This dynamic scheduling algorithm will allow more CPU cores to be focused on complicated regions of your rendering. Good talk on this topic: https://www.youtube.com/watch?v=iLHNF7SgVN4
    - tl;dr: split your rendering work recursively into regions on your screen. After each split, the current thread works on one half and puts the other half of the work on a task queue that other threads can pick up work from.
    - You may use a library like Intel TBB for this purpose. Bonus points for implementing your own.

- **(very easy)** use [**ImGUI**](https://github.com/ocornut/imgui) to control the parameters of your program 
- **(easy)** use other combinations of noise functions to get more interesting terrains (see these examples for [**hybrid** multifractal](HW3/hybrid_multifractal.png) and [**ridged** multifractal](HW3/ridged_multifractal.png))
 [[SUGGESTED]]
- **(easy)** implement and experiment variations like **Simplex Noise** or **Worley Noise**
- **(medium)** use noise functions to generate clouds (and integrate participating media in fshader)
- **(medium-hard)** compute the fBm **noise on the GPU** (fshader + framebuffer) and show how you can interactively change the parameters of the random generation [[SUGGESTED]]
- **(hard)** use **tessellation** shaders to render in a LOD fashion (requires OpenGL4)
- **(hard)** use L-systems to add **trees** to your terrain
- **(hard++)** make an **infinite** terrain (generate new tiles on demand, require GPU noise)
- **(extreme)** rather than using a flat domain, do everything on a [**sphere**](HW3/sphere_terrain.png) (solid noise)
- **(???)** let the instructor know if there is something different you'd like to try!

# Photon Mapping
![rendering](HW3/textures_terrain.jpg)

- add **diffuse shading** to your terrain (you have to compute per fragment normal by finite differences on the texture that displaced the terrain)
- use the tile-able textures (shown above) to **texture your terrain**. In the fshader you can use the normal of a fragment (slope of terrain) and its height to decide which textures to blend. For example, snow does not deposit on very steep slopes, and happens only at a certain height. (Download *.tga: [grass](HW3/textures/grass.tga), [rock](HW3/textures/rock.tga), [sand](HW3/textures/sand.tga), [snow](HW3/textures/snow.tga), [water](HW3/textures/water.tga))
- surround your scene with a cube, and texture this cube to **color the sky** of your scene. [Here](HW3/textures/skybox.jpg) you can download a texture map (note it's a jpg to be converted to targa, you can find others online). You will have to write UV texture coordinates in your C++ code so to map faces of the cube to the correct portion of the image/texture.

## Advanced
- **(easy)** use an OpenGL [**CubeMap**](https://www.opengl.org/wiki/Cubemap_Texture) to texture the sky and get rid of [artifacts](HW3/sky_artifacts.jpg) caused by discontinuities in the UV parameterization.
- **(easy)** use a **normal map** texture to represent waves on your water; see [this texture](HW3/textures/water.tga). You can overlap  multiple scaled copies of this texture and translated them over time to emulate a water effect (see [video](HW3/waves.mp4)). [[SUGGESTED]]
- **(medium)** add **the mirroring effect of water** (screen-space reflections) to your scene; this is achieved by mirroring the camera position with respect to the water plane, render your scene in a framebuffer, and placing the texture back in a second step. You can also simulate refraction by blending the mirrored and non-mirrored images according to the incidence angle of your camera w.r.t. water. [[SUGGESTED]] 
- **(medium)** simulate the fact that reflections are affected by water movement by *distorting* the reflected image with a noise function (see [example](HW3/noisy_water.png)); this is achieved with dudv-maps, also called uv displacement maps.

# Rendering
- implement a flymode camera (WASD control forward/back and strafe, while mouse controls direction) using keyboard and mouse

## Advanced
- **(very easy)** draw a 3D **bezier** curve in your scene
- **(easy)** use a bezier curve to **animate the camera** path (in the lookAt function, evaluate one bezier curve to know the position of your camera, and another to know what you are looking at) [[SUGGESTED]]
- **(easy)** implement an FPS camera (Z-position of camera is determined by local terrain height) [[SUGGESTED]]
- **(medium)** parametrize your camera path with **arc-length** (i.e. uniform speed) and use **ease in/out** to avoid abrupt starts/stops; concatenate multiple curves to show off your virtual world.
- **(medium)** use a **displacement map** to offset the position of vertices for the water plane (over time). The displacement can be computed numerically, as waves are nothing but a summation of periodic functions; see [this chapter](http://http.developer.nvidia.com/GPUGems2/gpugems2_chapter18.html) from GPU Gems 2.
- **(medium)** implement and **arcball** camera controller (double click to center scene about the mouse)
- **(medium)** make it **snow**! use particles and billboards to animate 3D snow
- **(hard++)** camera motion causes motion blur! implement **screen-space motion blur**

# References

[1] - http://web.cs.wpi.edu/~emmanuel/courses/cs563/write_ups/zackw/photon_mapping/PhotonMapping.html

[2] - https://graphics.stanford.edu/courses/cs348b-01/course8.pdf