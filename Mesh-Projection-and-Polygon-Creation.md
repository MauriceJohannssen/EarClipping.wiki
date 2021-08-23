## Introduction
The first step for this project was to take (almost) any 3D object in my scene and make it usable for real-time destruction. Now, first of all, there is a slight catch. Both 'Ear Clipping' as well as 'Weiler-Atherton Polygon Clipping' (which is not implemented currently but is planned, more on the theory in their dedicated pages) are only applicable in 2D, hence the first step in the process was to project the mesh of the object and create a useable polygon. 

### Small note aside
I will go through the individual points that make up this algorithm showing it in code but bear in mind that I will cut a little shorter on the theory, since there many great sources that explain all of this in a much greater detail way beyond what I am capable of here. You can also just go to the sources
page and use the same sources I used, they are all great!