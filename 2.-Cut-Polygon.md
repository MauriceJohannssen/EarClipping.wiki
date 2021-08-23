## Introduction
The next step was to create polygons that could be used to create the inner polygons (or holes) in the object's mesh. There are many ways to create cutters but it essentially boils down to three different methods. The first is to create a perimeter, essentially a path that encompasses a shape, the second are shapes that create cells like Voronoi, and the last is a mixture of both.

## Implementation
I currently use a really easy method to create a cut-perimeter. I do this by using a start point, which is the hit point in this specific case, and then add a second vector to it whose x and y coordinates are cosine and sine with a fraction of 2π radians using a scaled step-value as the denominator in a loop. After that, this vector is also scaled by a random value between two constants. Furthermore, the cut-polygons must be oriented the opposite way compared to the outer polygon, meaning if the vertices of the outer polygon are in clockwise order, then the cut-polygons must be counterclockwise and vice versa.

![](https://github.com/RulesOfDelta/EarClipping/blob/main/pictures/cutpolygon_1.png)