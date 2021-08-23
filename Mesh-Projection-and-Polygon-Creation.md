## Introduction
The first step for this project was to take (almost) any 3D object in my scene and make it usable for real-time destruction. Now, first of all, there is a slight catch. Both 'Ear Clipping' as well as 'Weiler-Atherton Polygon Clipping' (which is not implemented currently but is planned, more on the theory in their dedicated pages) are only applicable in 2D, hence the first step in the process was to project the mesh of the object and create a useable polygon. 

## Implementation
So, I start off with shooting a ray into any object with a 'Softwall' tag. I then call 'CutPolygon' passing in the game object and the hit-point in object space.

![](https://github.com/RulesOfDelta/EarClipping/blob/main/pictures/exampleDestruction.png)