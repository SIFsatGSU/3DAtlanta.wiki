## Why?
In the 3D Atlanta project, we used a script to generate the street model automatically. The reason for this is that it is faster, more uniformed, and easy to expand on. We used to model the street by hand and that took a lot of tedious work. With the street generation code, we made was able to include a bigger city block than we originally planned. We also need the future SIF members to be able to maintain and add more to the script. For now the script can only create street with one specified width and it is not able to make bridges yet (will be updated in the future).
## The high level
The idea of the algorithm is very simple. It takes network model of the street (I call it the skeleton) and create a street model with curbs and side walk, then fill in all the loops (city blocks) with one flat face. <br/>
We will create a simple street plane out of an edge on the skeleton first to catch the idea. The curb and sidewalk is just doing the same thing 2 more times.<br/>
### Step 1:
We will create what I call a vertex-to-vertex map. First, we prepare all the vertices to create the plane with (a 3D model consists of a set of vertices and a set of faces), then we put into a map (table) which vertices connect which edge. We also need to keep track of which side the vertex is on (right or left). The left side of vertex A will connect to the right side of vertex B and vice versa. It will be the same if we look at it from B's perspective. The map will contain both the vertices that A uses to connect to B and the vertices that B uses to connect to A.<br/>
Example:<br/>
