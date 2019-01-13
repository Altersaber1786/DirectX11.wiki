# The goal of 3-Dimensional graphic

3-D Graphic is all about one of our abilities: seeing, how we represent the world on a computer screen to give the eyes the most realistic feeling.\
The eyes give us sight through a beautiful interaction between the light and the retina-- a sensitive 2-D curved plane at the bottom. Such interaction can tell us information about near and far, wide and narrow, tall and short, black and white... \
So how come a 2-D plane can represent that much information about 3-D world? All thank to a protocol: projection. And it's how we will represent 3-D object on a computer screen.
## Representing the 3-D World on a 2-D plane.
In the real world, an object contains many physical properties: the shape, the volume, the location, the material, the mass, the density... . When a light ray hits the object, it reflects and brings together several information. Seeing, or representing, is about how we extract information from that light.\
In the world of information, projection is the act of mapping, to map a 3-D point onto a 2-D plane. The way how we map it, or decide where the 3-D point will go onto the plane is the method. Different methods yield different results. The method of real world is a combination of lighting, physical interactions, and the eye.\
We do not have real light, real object or real eyes inside the computer, but computers are able to simulate them.
We have many methods for graphical projection, but for gaming, there's two majorities: _Orthographic Projection_ for and _Perspective Projection_. To represent the 3-D world realistically, we use Perspective Projection.

### Perspective Projection.
For complete information, visit the web page [wikipedia.org](https://en.wikipedia.org/wiki/Perspective_(graphical)).\
In short, we can think about what can we see through a window. Then we draw a picture of what we saw onto it in a way that makes it looks exactly like when we see through it. In direct-X 11, that window is called the _near clipping plane_.
