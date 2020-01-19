 ###  This class get JSON from the server and make list of the Robots

### public Fruits(game_service game, graph g)
* init Fruits
     * param game - game after start
     * param g - graph after init

### public Collection<Fruit> getMyFrit()
 * return collection of the fruit in the game
     * return collection

### public edge_data getEdge(int id)
* return the edge of the the fruit
     * param id - of the Fruit
     * return the Edge the the fruit is on edge_data(type)

### public Fruit getFruit(int id)
* return object fruit
     * param id - of the fruit
     * return Fruit by id

### public Fruit getMaxValue()
* This is one of the methods that help so spare the Fruit between the Robots
     * return the maximum value between all the fruits

### public Fruit geMinValue()
* This is one of the methods that help so spare the Fruit between the Robots
     * return the minimum value between all the fruits

### public Fruit getCloseF(int src,boolean spd)
* This is one of the methods that help so spare the Fruit between the Robots
     * param src - int of the id that the Robot is on
     * param spd - boolean flag to select between "distance" to "time walk"
     * return Fruit that close to you