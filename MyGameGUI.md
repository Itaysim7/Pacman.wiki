##variables:
game_service game;
DGraph g;
Graph_Algo ga;
double maxX;
double maxY;
double minX;
double minY;
String typegame;
int scenario;
static int count;
List<Fruit> fruits;
List<Pacman> robots;
createObjFromJson create;

##functions:
## MyGameGUI()
constructor
## init()
The function gets from the user the level and type of game that he choose 
init the graph and the Proportions of the gui
## draw()
The function update the GUI by the data of the current game
## porpor()
The function set the proportions of the GUI window
## paint()
The function paint the graph of the game in GUI window
## drawFruits()
The function paint the fruits of the game in a GUI window from list of fruits
## drawRobot()
The function paint the fruits of the game in a GUI window from list of robots
## addRobotToTheGameByMouse()
The function paint the robots by the choose of the user in a GUI window (just in the beginning of the game)
## addRobotToTheGameAuto()
The function paint the robots by the algorithm in a GUI window (just in the beginning of the game) The algorithm choose for each robot the place of the source fruit with the biggest value
## run()

![gui](https://user-images.githubusercontent.com/46937549/72663568-c18ce680-39fc-11ea-83e7-0c072d11bff4.jpg)