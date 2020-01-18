# variable
int gameNumber;
List<Fruit> fruits;
List<Pacman> robots;
game_service game;
DGraph g;
String theRobots;(will be the kml text for the robot)
String theFruits;(will be the kml text for the fruit)
String theGraph;(will be the kml text for the graph)
createObjFromJson create;
long timeOfGame;
boolean firstRun=true;
String start;(the start of the kml txt)
 String end;(the end of the kml txt)

# functions
## save(String kml) throws IOException
save the kml file 
## theGraph()
make kml for the graph
## addRobotToTheGameAuto()
The algorithm choose for each robot the place of the source fruit with the biggest value
## initTheGame()
init with the game number
## run()
while the game is running update the place of the robot and fruit and send to the ConverseToKml function to make the kml for every change when the game end send to the save function to save the kml file with all we write.
## robotConverseToKml(Pacman p,long timeToEnd)
make kml for the robots by the time
## fruitConverseToKml(Fruit f,long timeToEnd)
make kml for the fruit by the time
## setGameNumber(int n)
## main(String[] args)
create kml for all the games.

![KML](https://user-images.githubusercontent.com/46937549/72663572-c9e52180-39fc-11ea-8e5a-a364892c3689.jpg)
