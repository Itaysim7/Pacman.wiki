### variables:
game_service game;
DGraph g;
Graph_Algo ga;
List<Fruit> fruits;
List<Pacman> robots;
int destNode=-1;
int destByMouse;
Pacman move;

# functions
constructor that get game_service,List of Fruit and List of Pacman.
## update(game_service game1,List<Fruit> f,List<Pacman> p)
The user need to Update the game, fruit and pacman before each new request from the class.

## moveRobots()
The function move the robots by algorithm.The algorithm find for each robot his next move by using the function best node.
## bestNode(int src) 
Finds for a robot that located at node src, the fruit that is the closest to him.The functions return the next direction that the robot need to continue, if there is a robot that is already goes to this direction, this robot can't select this fruit.
For evey fruit that is in the list of the fruits the function Calculating the shortest path from src to the fruit and choose the fruit with the best result.If the fruit is apple so the calculation of the shortestpath is from src to the src edge that the fruit is located,otherwise from src to the dest edge that the fruit is located(the edge is always from small vertex(src) to bigger vertex(dest).

