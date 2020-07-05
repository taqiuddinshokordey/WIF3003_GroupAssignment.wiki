### **About**

You are required to build a simple game using multithreading. The game (your program) accepts three arguments, n, t and m, where n >> t. After receiving the arguments, the program will sequentially create n random points. The points are floating point (floats or doubles) coordinates in a 1000 x 1000 region. NO two points should overlap. Each point is represented as an object containing the coordinates.<br/><br/>

After that, your program will launch t threads. Each thread will randomly pick a pair of points to add an edge between them. Use an appropriate data structure to store the pair of connected points. However, NO point should be connected with more than one other point, i.e. each point could be used to form at most one edge (locking needed when forming an edge).<br/><br/>

The program will run for m seconds, or when any one thread has failed to form a single edge after 20 attempts. Display the number of edges each thread was successfully created.
***
 
**Flow of the game**

:beetle: Game starts

:beetle: Press start game the GUI asks for 3 input: n number of coordinate, t number of thread, m number of second the thread will run

:beetle: Press proceed to continue to the process of pairing all the edges to a coordinate

:beetle: the thread will keep on looping if fail to pair until it manages to pair and until all threads have been paired

:beetle: GUI will show the results
***

**Flowchart**

![image](https://user-images.githubusercontent.com/36468185/86525660-a59ed380-bebc-11ea-8542-7509eb44f25c.png) 


***
**Algorithm** 

**Two random number as the coordinate**

:beetle: Generate point and two floating number as the coordinate.

:beetle: Check the two random floating number as it's match with the point object.

:beetle: Generate new point if the point match with the coordinates. 

:beetle: Program will end if number of points have reaches to the n. 
<br/><br/>

**Edges**

:beetle:

:beetle:

:beetle:


***

### Github Repo For Full Code of the System Implementation
`https://github.com/taqiuddinshokordey/WIF3003_GroupAssignment`