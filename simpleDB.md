# Variables
final String jdbcUrl="jdbc:mysql://db-mysql-ams3-67328-do-user-4468260-0.db.ondigitalocean.com:25060/oop?useUnicode=yes&characterEncoding=UTF-8&useSSL=false";
 final String jdbcUser="student";
 final String jdbcUserPassword="OOP2020student";
(strings for the connection with the sql)
int count (count how many games the user play)
int maxlevel (save the max level the user play)
SavingScore data []=new SavingScore[24];(the data of the criterions to pass the level for each level)

# Functions
## initData()
init the data array (the data of the criterions to pass the level for each level).

## printLog()
simply prints all the games as played by the users (in the database).

## String getKML(int id, int level)
this function returns the KML string as stored in the database (userID, level);

## allUsers()
print all users id and return how many ids there are.

## ourLog(int id,SavingScore userBestResult[])
count how many games we play and save which game are we, and all our the best score on the level we past.

## printResult(SavingScore [] userBestResult)
print the user max level, how many games he play,the best score on the level he past, and his place in class in each level, given the global data(data, maxlevel, count) and the user best result data. 

## placeInClass(int id,SavingScore userBestResult[]) 
print our place in class in each level given the id and the user best score.

## PlaceInClassInLevel(int level,int id,SavingScore userBestResult) 
return string of the place in class given the level, the id and the user best score.

## StringForGUI(int level,int id1)
created for the GUI, print the user max level,how many games he play,the best score on the level he past, and his place in class in each level. 
