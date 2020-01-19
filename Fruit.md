### public Fruit(double value,Point3D point3D,int type,int id)
* init fruit
     * param value - value of the fruit
     * param point3D - location
     * param type - from high to low (node id) --> type = -1, or from low to high type = 1.
     * param id - id of the fruit

### public double getValue()
* the value of the fruit
     * return value in double

### public int getType()
* -1 the high --> low
* 1 the low --> high
     * return return the type of the fruit (-1/1)

### public Point3D getPosition()
     * return location in Point3D

### public int getId()
     * return id of the fruit

### public boolean isTaken()
* false if Not Taken and true if Taken
     * return boolean
### public void take()
* if you take the fruit
