## Why?
In the 3D Atlanta project, we used a script to generate the street model automatically. The reason for this is that it is faster, more uniformed, and easy to expand on. We used to model the street by hand and that took a lot of tedious work. With the street generation code, we made was able to include a bigger city block than we originally planned. We also need the future SIF members to be able to maintain and add more to the script. For now the script can only create street with one specified width and it is not able to make bridges yet (will be updated in the future).
## The high level
The idea of the algorithm is very simple. It takes network model of the street (I call it the skeleton) and create a street model with curbs and side walk, then fill in all the loops (city blocks) with one flat face. <br/>
We will create a simple street plane out of an edge on the skeleton first to catch the idea. The curb and sidewalk is just doing the same thing 2 more times.<br/>
### Step 1:
We will create what I call a node-to-node map. First, we prepare all the vertices to create the plane with (a 3D model consists of a set of vertices and a set of faces), then we put into a map (table) of which vertices connect which edge. We also need to keep track of which side the vertex is on (right or left). The left side of vertex A will connect to the right side of vertex B and vice versa. It will be the same if we look at it from B's perspective. The map will contain both the vertices that A uses to connect to B and the vertices that B uses to connect to A.<br/>
Example: We want to create the mapping from A to B (not B to A yet)<br/>
![](street-ex-1.png)<br/>
We want to create vertex 0 and 1.<br/>
![](street-ex-2.png)<br/>
With nodes that have one connect, this is quite easy. We find the 2D vector from A to B by subtracting their x and y coordinate. Note that even though we are creating a 3D street, we only deal with their 2 dimensional aspect. The third dimension is mere the elevation of the street. We then find the perpendicular vector to vector AB by swapping the x and y of the vector AB and change the sign of x for the left pointing vector, y for the right pointing vector. We will have to normalize the vectors by dividing each of their component by their length. We will then multiply each component to the specified width of the street. The left point (point 0) will be the offset of A by the left vector. The right point (point 1) will be the offset of A by the left vector.<br/>
![](street-ex-3.png)<br/>
![](street-ex-4.png)<br/>
Like I mentioned above, the left and right vectors have to be normalized then multiplied with the street width in order to achieve the desired length.<br/>
I'd like you remind you that we will don't have to worry about B for now because B may have different characteristic than A so we will take care if B when we loop to it. We will now put in the map {(A, B): (0, 1)}. If you didn't understand that notation, it technically meant I put a tuple of A and B as the key and tuple of 0 and 1 (the newly created vertices' indices) as the value. We will interpret that row as "A bridges to B with vertex 0 as the left hand side and vertex 1 as the right hand side."<br/>
For nodes with more than one connection, things get a bit more complicated. The solution I came up with is to sort all the nodes connecting with the current node counter-clockwise (or the other way around, they just have to be in order) then find the intersection between the right hand side of one edge with the left hand side of the previous edge. Say node A has 5 connections around it to B, C, D, E, F<br/>
![](street-ex-5.png)<br/>
After we sort them counter-clockwise, the order should be F->E->D->C->B (assuming we starts with F). Since this order is a rotation, the previous node of F is B. We will find the intersection between the right hand side of F and the left hand side of B.<br/>
![](street-ex-6.png)<br/>
In order to do this, we will use the same method above to find the right pointing vector of vector AF. We will then find the left point vector for AB. Then we will construct a line of the each vector we created. As you know, a vector doesn't have its own location in space. By constructing a line using that vector, we have the exact location of the vector in space. In order to create a line, we first need a point belonging to that line. That point can be quite easy to find. We only have to translate A by the right pointing vector of AF. The line can be presented in form y = mx + b. Since the point we found belongs to the line, we can plug its position in and find the relation between b and m --> b = y - mx. Now m is is the slope of the line, which is also the ratio between y and x of the vector. Therefore we have m = y_vector / x_vector. We have m, x, y we can find b. We do the same to find the line for the left hand side of AB. Then we find the intersection between them. To do that, we simply equate their y coordinate.<br/>
That is m_1 * x + b_1 = m_2 * x + b_2<br/>
=> x * (m_1 - m_2) = b_2 - b_1<br/>
=> x = (b_2 - b_1) / (m_1 - m_2)<br/>
Then to find out the y coordinate, we simply plug x into one of the line equation. Note that the result will be the same for both equation.<br/>
We will then procede to find the intersection between right hand side of AE and the left hand side of AF and so on until we hit AB (the last edge). We should get something like this.<br/>
![](street-ex-7.png)<br/>
Then to put in the map, we simply loop through the sorted edge and put the edge with its corresponding left and right vertex. You can easily figure out the pattern for putting them. Say we loop into AF first, we need to keep a counter. When we are at AF, the counter i is 0. We will put {(A, F): (i + 1, i)}. Note that when the edge is AB, i + 1 is 5 which is out of the range of the vertices that we have. So make sure you mod it with the number of vertices that you added in. The row becomes {(A, F): ((i + 1) % num_of_vertices, i)} (% is the symbol for modulo).<br/>
### Step 2:
After we have the map. It's time to bridge the street. To do this, we will loop through each key that we have in the map, and find the corresponding key. I will call the current key this_key and the corresponding key other_key. Pseudo code:<br/>
for this_key in node_to_node:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;other_key = (this_key[1], this_key[0])<br/>
&nbsp;&nbsp;&nbsp;&nbsp;vertex1 = node_to_node[this_key][0] #Left of this node<br/>
&nbsp;&nbsp;&nbsp;&nbsp;vertex2 = node_to_node[other_key][1] #Right of the other node<br/>
&nbsp;&nbsp;&nbsp;&nbsp;vertex3 = node_to_node[this_key][1] #Right of this node<br/>
&nbsp;&nbsp;&nbsp;&nbsp;vertex4 = node_to_node[other_key][0] #Left of the other node<br/>
&nbsp;&nbsp;&nbsp;&nbsp;create_face(vertex1, vertex2, vertex3, vertex4)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;node_to_node.remove(this_key)
&nbsp;&nbsp;&nbsp;&nbsp;node_to_node.remove(other_key)
At this point, we are done. But this is because we don't have sidewalks yet. In order to do the sidewalk, it's quite simple. For each vertex we add in, we will have to add another vertex that is elevated by the curb's height. Then we need to construct another pair of left and right vectors that have the length of the sum of the street's width and the sidewalk's width. There, we will add one more vertex. Then in the step 2, we will also have to bridge up the side walk. The algorithm I used also remembers the vertical edges (the ones from the street up to the elevated curb) and apply the bevel modification in later (A built-in tool in blender).<br/>
The python script for blender can be found at: https://github.com/jackle1127/Blender-Python-Scripts/blob/master/Street%20generate.py