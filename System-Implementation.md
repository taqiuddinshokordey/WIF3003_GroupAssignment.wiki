### **Trivia Quiz Game**
***

**About**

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

**Flowchart of the system** 

![image](https://user-images.githubusercontent.com/36468185/85696886-e738bd00-b70b-11ea-8c87-d978b20410f8.png)

***

**Things that still in progress**

:pushpin: Checking the score

:pushpin: Checking answer

:pushpin: Getting to the next question 

***

### Github Repo For Full Code of the System Implementation
`https://github.com/taqiuddinshokordey/WIF3003_GroupAssignment`