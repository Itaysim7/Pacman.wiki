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
Finds for a robot that located at src node the fruit that is the closest to him. If Fruits was selected earlier then the robot will not be able to select it eithe.Once fruit was selected, he is deleted from the list.
For evey fruit that is in the list of the fruits the function Calculating the shortest path from src to the fruit and choose the fruit with the best result.If the fruit is apple so the calculation of the shortestpath is from src to the src edge that the fruit is located,otherwise from src to the dest edge that the fruit is located(the edge is always from small vertex(src) to bigger vertex(dest).
## moveRobotsbyMouse()
The function move the robots by mouse.moves the closest robots to the node that pressed until the robots arrives to the node.
## findNode(double x,double y) 
return the node that is closest to the press (x,y)
