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
Update the game, fruit and pacman
## moveRobots()
The function move the robots by algorithms.each robot to the closest fruit.
## bestNode(int src) 
find the fruits that is the closest to the robot in node src and return the id of the next node 
## moveRobotsbyMouse()
The function move the robots by mouse.moves the closest robots to the node that pressed until the robots arrives to the node.
## findNode(double x,double y) 
return the node that is closest to the press (x,y)
