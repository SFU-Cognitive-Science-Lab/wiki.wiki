Given a table of fixations, this collection of scripts allows the user to define areas of interest and then assigns every fixation an area of interest.

== Configuration ==
This function is composed of two files: FixToAOI.m (the actual logic) and AOIdefns.m (the configuration file). The configuration file must be edited and configured properly before use. It stores the definitions of the areas of interest. This obviously varies across different projects and it is a good idea to keep a single version of this file somewhere for each project and keep on reusing the same one to avoid any inconsistent use of AOI definitions.

Currently, the AOIdefns.m configuration file for each project is stored in the [[Svn|SVN]] in the projects repository.

Areas of interest are defined as elements in a cell array in the AOIdefns.m file. Each area of interest is a seperate row in the AOI cell array defined in AOIdefns.m. Please see the commenting at the top of the AOIdefns.m file for instructions on how to define areas of interest.

== Usage ==
 AOIcol = FixToAOI(fixTable)
# fixTable: an n x 2 table containing two columns: X and Y coordinates of fixations, with each row defining a different fixation.

The output, AOIcol, is an n x 1 column vector of area of interest indexes for each of the n fixations sent as input into the function. That is, the first AOI defined at the top of the AOI cell array in the configuration file has index 1, the second AOI has index 2, and so on.

== Algorithm ==
A simple algorithm is employed for this function. It iterates over all fixations, and given the type of area of interest:
* Circle: uses Euclidean norm to test for distance to center of circle to hit-test.
* Polygon: iterates over the vertices of the polygon, calculating the normal to the current line segment of the polygon and then calculating the dot-product of this normal vector with the fixation coordinates, we can determine whether the fixation falls within the bounds of the polygon.

== Future Improvements ==
No ideas yet.