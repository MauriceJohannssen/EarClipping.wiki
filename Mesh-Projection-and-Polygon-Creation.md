## Introduction
The first step for this project was to take (almost) any 3D object in my scene and make it usable for real-time destruction. Now, first of all, there is a slight catch. Both 'Ear Clipping' as well as 'Weiler-Atherton Polygon Clipping' (which is not implemented currently but is planned, more on the theory in their dedicated pages) are only applicable in 2D, hence the first step in the process was to project the mesh of the object and create a useable polygon. 

## Implementation
So, I start off with shooting a ray into any object with a 'Softwall' tag. I then call 'CutPolygon' passing in the game object and the hit-point in object space.

![](https://github.com/RulesOfDelta/EarClipping/blob/main/pictures/exampleDestruction.png)

To keep track of what cut-polygons belong to which game object I created a small wrapper class called 'Polygon'. The sole purpose of this class is to hold
the mesh information of the outer polygon (so the actual mesh that makes up that object) and the inner polygons or cut-polygons. I then use a dictionary to bind the polygon information to the specific game object, which also allows me to look up a polygon and add information to it, should it already have been hit once.

![](https://github.com/RulesOfDelta/EarClipping/blob/main/pictures/exampleDestruction.png)

Should the dictionary already contain the game object I access the according polygon, otherwise create a new one and project the mesh.
Now, I simply project the mesh by removing the z-coordinate and only save each coordinate once, this can also be done by using a projection matrix, but I refrained to do it this way since it would add unnecessary complexity. At this point, it is also good to mention that the vertices that make up the polygon must be either clockwise or counter-clockwise oriented in order to work with the 'Ear Clipping' algorithm. Since each vertex is only saved once while projecting, depending on the mesh these vertices can be neither clockwise nor counterclockwise. I currently solve this by manually flipping two vertices on the primitive box, but a much more solid way would be to use any convex hull algorithm which would solve this in a more adjustable and general manner.

 