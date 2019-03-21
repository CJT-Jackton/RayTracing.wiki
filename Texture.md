![Texture](https://raw.githubusercontent.com/CJT-Jackton/RayTracing/master/Screenshots/Texture_Bilinear.png "Texture mapping")

## Procedural Texture

A procedural texture compute the color while sampling instead of using stored data. 

### Checkerboard 2D

The checkerboard 2D procedural texture is pretty straightforward. If the sample point fall within the bottom-left or upper-right region it return the main color, otherwise it return the secondary color.

![Checkerboard 2D](https://raw.githubusercontent.com/CJT-Jackton/RayTracing/master/Screenshots/Procedural_Texture_Checkerboard2D.png "Procedural Texture Checkerboard2D")
    *Checkerboard 2D texture on the plane*

### Perlin noise

Perlin noise is a type of gradient noise developed by Ken Perlin in 1983[[1](https://dl.acm.org/citation.cfm?doid=325165.325247)]. This program use a improved version of Perlin noise[[2](https://mrl.nyu.edu/~perlin/paper445.pdf)] written by Ken Perlin himself. The Java implementation can be found [here](https://cs.nyu.edu/~perlin/noise/).

![Perlin noise](https://raw.githubusercontent.com/CJT-Jackton/RayTracing/master/Screenshots/Procedural_Texture_Perlin_Noise.png "Procedural Texture Perlin Noise")
    *Perlin noise on the plane*