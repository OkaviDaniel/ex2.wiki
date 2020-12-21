# Info

The second part of the project contains a game, a Pokemon game.

There are Agents that try to catch pokemons, each agent have a score, if he catch a pokemon the score is increase and also the speed of the agent.

The game itself is presented to you visually, to let you see how the game is work.

There are no interfaces, so let's go right to the classes!

# **Classes**

### Agent - 
This class represent an agent on the game.

There are some important data for each agent that helps him to achive a big score:
* **int id** - _The id of the agent_
* **geo_location pos** - _The position of the agent on the graph_
* **double speed** - _The agent's speed_
* **edge_data curr_edge** - _The current edge of the agent_
* **node_data curr_node** - _The current node of the agent_
* **directed_weighted_graph gg** - _The current graph_
* **Pokemon curr_fruit** - _The current fruit_ 
* **long sg_dt** - _The time in milliseconds to get to the other side of the edge_
* **double value** - _The value(score) of the agent_

Also some of the functions:

`update(String json)` - updates an agent from a String in Json format.

`toJSON()` - returns the agent as a String in Json format.

`setNextNode(int dest)` - set the next Vertex that the agent is going to move to.

`isMoving()` - if the agent is moving at the moment then returns true.

`getNextNode()` - returns the next node that the agent is moving to.

`set_SDT(long ddtt)` - set the time to get to the other side of the edge and if there is a pokemon on the edge then the time is changing to be the time it takes to go to the pokemon.

`get_sg_dt()` - get the time that written above ^

------

### Pokemon - 
This class represent a pokemon on the game.

The pokemons are not moving at all, they are just standing (and waiting) on the graph for the agents to catch them.

Each pokemon have:
* **edge_data edge** - _The edge that the pokemon is standing there_.
* **double value** - _The value of the pokemon_.
*  **int type** - _The type of the pokemon_.
* **Point3D pos** - _The location of the pokemon_.
* **double min_dist** - _The min distance of the pokemon_.
* **int id** - _The id of the pokemon_.

Some of the funtions of the pokemon:

`init_from_json(String json)` - init a pokemon from a String in Json format.

`getLocation()` - returns the geographic location of the pokemon.

`getType()` - returns the type of the pokemon.

`getValue()` - returns the value of the pokemon.

------

### Arena - 
This class represent a multi Agents Arena which move on a graph and pokemons that wating for the agents to catch them.

The arena contains the next fields:
* **directed_weighted_graph gg** - _A graph to work on_.
* **List<Agent> agents** - _A list of agents_.
* **List<Pokemon> pokemons** - _A list of pokemons_.
* **List<String> info** - _A list of info_.

Some important functions of the Arena class:

`setPokemons(List<Pokemon> f)` - set the list of pokemons on the arena.

`setAgents(List<Agent> f)` - set the list of agents on the arena.

`setGraph(directed_weighted_graph g)` - set the graph on the arena.

`init()` - init the arena right after setting the graph.

`getAgents(String aa, directed_weighted_graph gg)` - this function is getting a String in Json format and a graph, and returns a list of updated agents.

`json2Pokemons(String fs)` - this function is getting a String in Json format, and returns an Array list of pokemons.

`updateEdge(Pokemon fr, directed_weighted_graph g)` - updates the edge of the pokemon to be synchronized with the graph.

`isOnEdge(geo_location p, geo_location src, geo_location dest )` - check if the current pokemon is between the two points (geographic location).

`GraphRange(directed_weighted_graph g)` - Turns the graph range into Range2D object.

------
### SimpleGui -
This class is represent a simple login window for the game.

![](https://github.com/OkaviDaniel/learningGit/blob/main/Pictures/Login%20window.png)

------
### MyFrame -
This class is represent the whole game visually.

The frame must contains the next fields:
* **Arena ar** - _The arena we want to present._
* **gameClient.util.Range2Range w2f** - _To have the ability to convert from the dimensions._
* **long seconds** - _The remaining time for the current game._

Important functions:

`update(Arena ar)` - updates the frame with the given arena.

`drawTimer(Graphics g)` - draw the timer on the frame.

`drawGraph(Graphics g)` - draw the graph on the frame.

`drawPokemons(Graphics g)` - draw the pokemons on the frame.

`drawAgants(Graphics g)` - draw the agents on the frame.

`drawNode(node_data n, int r, Graphics g)` - draw the given node on the frame.

`drawEdge(edge_data e, Graphics g)` - draw the given edge on the frame.

Example:

![](https://github.com/OkaviDaniel/learningGit/blob/main/Pictures/MyFrame.png)

------
### Ex2 -
This class is the main game, the place where we told the agents where to go and where not to go.

Also two agents cannot aim for the same pokemon so the agents will search separately for their fruit.

The class Ex2 fields are:
* **MyFrame _win** - _A frame for the game._
* **Arena _ar** - _Arena that the game is going to work on._
* **int numOfAgents** - _The number of agents on the choosen scenario._
* **long dt=100** - _Time in milliseconds._
* **SimpleGui _gui** - _A simple login window._
* **long id** - _The id of the student._
* **int scenario** - _The choosen scenario._
* **boolean cmdT** - _Check if the user logged in from the command line._
* **boolean Sfull** - _Check if the user logged in from simple gui login._
* **HashMap<Integer, Pokemon> currFruit** - _An HashMap to store agent's fruit._
* **HashMap<Integer, List<node_data>> currPath** - _An HashMap to store agent's most efficient path to his fruit._
* **HashMap<Integer, Integer> currPredator** - _An HashMap that stores for each source node of a pokemon on the graph, the id of the agent that is after that pokemon._
* **HashMap<Integer, Integer> currPokIsTaken** - _An HashMap that checks if the pokemon is taken or not by checking if the source node of that pokemon is taken or not._

The class implements the runnable interface, thus thre is a function run that we implemented.

Now the most important part - THE FUNCTIONS:

`run()` - After the thread is start running we entered this function. 

The purpose of this function is to build the game and keep it running.

At start it takes from the user his/her Id number and the scenario they want to play.

After that we init the reference game (From the server). (More information about this in the init() function).

And then the game starts.

Every 1/10 seconds (More or less) we call for two main functions that keep the flowing of the game - update() and moveAgents().

`init(game_service game)` - This function called once, when the thread started.

The main purpose of this function is to init almost everything in the game: Frame,arena, Agents,Pokemons,Graph and more.

To make a good start we initialized the agents to be near the most valuable pokemons and thus the agents starts with a good score.

`update(game_service game, directed_weighted_graph gg)` - before each move we check if there is an agent on the graph that don't have a current fruit.

If the agent does not have a fruit, we will itterate through all the pokemons on the graph and find the most valuable pokemon (that don't have an agent that is after him) and the most efficient route from the agent to him.

The searching for the most efficient rout is implemented by Dijkstra algorithm that initialized from the source node of the agent.
But it's usless to use the Dijkstra algorithm for each pokemon. 

thus we use the Dijkstra algorithm before the iteration on the pokemons and then just checking the efficient rout from the agent to the pokemons with the function `shortCurrPath(int src, int dest)` that do not use the Dijkstra algorithm every time.

`moveAgants(game_service game, directed_weighted_graph gg)` - The function that moves the agents on the graph.

For each agent we set his next destination by calling to the function `nextNode(directed_weighted_graph g, Agent src)`, every agent that have a current fruit must have a "path" to the src node of the pokemon.

If the returned value of the above function is equals to the src node of the pokemon, then we are going to a vertex with a pokemon on one of it's edges, thus the agent will eat the pokemon the next move.

`nextNode(directed_weighted_graph g, Agent src)` - This function decide for a specified agent where to head.

For example if the agent current path is equals to one then the agane is standing in the src node of the pokemon, so the destination will be the pokemon destination node.
 

------
### Constants -

This calss contains a set of constants numbers.

------
### Range -

This class represent a 1D range of shape.

Eech range must have:
* **double _min** - _The min value of the range_
* **double _max** - _The max value of the range_

Functions:

`isIn(double d)` - checks if the given number is in the range.

`isEmpty()` - check if the range is empty or not.

------
### Range2D -
This class represents a 2D Range, composed from two 1D Ranges.

There are only two fields:
* **Range y_range** - _The range on y axis_
* **Range x_range** - _The range on x axis_

Functions:

`getPortion(geo_location p)` - Getting the portion of the given location.

------
### Range2Range -
 This class represents a simple world 2 frame conversion (both ways)

Contains two Range2D objects:
* **Range2D _world** - _World range_
* **Range2D _frame** - _Frame range_

Functions:

`world2frame(geo_location p)` - Convert from world to frame.

`frame2world(geo_location p)` - Convert from frame to world.

------
### Point3D -
This class represents a point in a 3d space.

Fields:
* **double x** - _x_
* **double y** - _y_
* **double z** - _z_

Functions:

`equalsXY (Point3D p)` - check if the x and y of two points are equals.

`close2equals(geo_location p2)` - Check if two point are very close to each other or not.