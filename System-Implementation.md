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

**Raandom double number as the coordinate**

:beetle: Generate a double number as the coordinate and store it in coordinate class.

:beetle: Check the random double number in a while loop to not have any duplication with previously made coordinate.

:beetle: Generate new random double number if its a duplicate of the previous coordinate. 

:beetle: Generating coordinate will end if number of random coordinate have reaches n times. 
<br/><br/>

**Edges**

:beetle: Lock the thread until the currently running thread has finished pairing.

:beetle: Take the coordinates from the coordinate class and store in to coordinate object as coordinate one and two.

:beetle: Do a while loop checking to not have a duplicated coordinate between coordinate one and two.

:beetle: Proceed to store the 2 random coordinates to the edge class a long with the current thread that is executing to a temp variable.

:beetle: Check the temp variable whether the two coordinates in it is a duplicate of the previously made edges.

:beetle: Proceed to store the edges in the arraylist of edge object and the current thread has successfully paired to an edge.

:beetle: Repeats the whole process until t number of threads have finishes.

:beetle: Loop the whole process of pairing to an edge if the thread fails to pair for 20 attempts and if the time limit have not pass


***

### Github Repo For Full Code of the System Implementation
`https://github.com/taqiuddinshokordey/WIF3003_GroupAssignment`