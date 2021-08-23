## Introduction
Now that the mesh is projected and the cut-polygon is created, I can start with the triangulation. I start by setting up the clipping, since the way to support one or even more holes, is to cut the mesh open by introducing two new edges that connect the x-most point of the cut polygon and a mutually visible point of the outer polygon.

## Implementation
First, I create two lists, one doubly-linked list containing the vertices that make up the edges later used for the triangulation, and the second one contained the sorted vertices, which are passed back for the vertices of the mesh. I add the vertices of the outer polygon first then get all inner polygons of the current outer polygon since there could be holes in the mesh already. You would then work from right to left, starting with the inner polygon with the highest value for the x-coordinate. I also cache the vertex with the highest value for the x-coordinate so I can identify it later.

![](https://github.com/RulesOfDelta/EarClipping/blob/main/pictures/earclipping_1.png)

Next, I find the mutually visible vertex. This vertex is a point of the outer polygon that can see the x-most vertex of the inner polygon and vice versa.
The first step is to send a ray to the right and find all edges of the outer polygon that intersect with this ray and where at least one point is to the right of the x-most vertex. I then take the edge that is closest to the x-most vertex of the inner polygon.

![](https://github.com/RulesOfDelta/EarClipping/blob/main/pictures/earclipping_2.png)

The next step is to compare the two vertices that make up the edge and select the one with the higher value for the x-coordinate as the mutually visible vertex. Nonetheless, this vertex is not necessarily mutually visible, since the outer polygon can still have edges made up of reflex vertices, that cut the direct line of sight. This case is shown below:

![](https://github.com/RulesOfDelta/EarClipping/blob/main/pictures/mutuallyVisible.png)
> **Orange: Overlapping edge** <br>
> **Green: Ray to the right** <br>
> **Red: Not mutually visible line** <br>                                                                                                                

To catch these cases, a triangle made up of the x-most point of the inner polygon, the intersection point with the edge, and the current mutually visible point is created and checked against all reflex vertices. If a vertex should lie within the triangle, then that point is taken as the new mutually visible vertex. If there should be multiple vertices in the triangle, the one with the smallest angle between the (x-most vertex - intersection point) and (x-most vertex - reflex vertex) is taken as the new mutually visible vertex.

![](https://github.com/RulesOfDelta/EarClipping/blob/main/pictures/earclipping_3.png)

After this, I create new Vertex class objects, a wrapper class containing the index, position, and 'isConvex', and insert them in the doubly linked list after the mutually visible vertex, starting with the x-most vertex of the inner polygon. After that, I create copies of the x-most vertex and mutually visible vertex and add them in that order after the vertices of the inner polygon and lastly remove the current polygon. Then this process starts from the beginning for every inner polygon.

![](https://github.com/RulesOfDelta/EarClipping/blob/main/pictures/earclipping_4.png)

After all inner polygons are inserted I check for convexness. I vertex is part of two edges, if the angle between these edges is <π, then it is convex other it is reflex.

![](https://github.com/RulesOfDelta/EarClipping/blob/main/pictures/earclipping_5.png)

After this, the triangulation can start. I go through all vertices that are convex and check whether they are an ear. 
**An ear is a convex vertex that forms a triangle with its neighboring vertices, if no other vertices should lie within this triangle it can be considered an ear.** If the current vertex is indeed an ear it is removed from the list and a triangle is formed with its consecutive vertices.
The next step is to reassure whether the 'isConvex' attribute is still valid. This is only checked for reflex vertices since convex vertices will remain convex. Lastly, the three vertices are added to the tris array. In the end, this array is returned and used as the triangle array for the mesh. The mesh is now triangulated.

![](https://github.com/RulesOfDelta/EarClipping/blob/main/pictures/earclipping_6.png)