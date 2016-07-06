This is the type you want for Custom Coaster Cars on an existing Coaster (No modded coasters).

#### Important
You need to make an (Empty) GameObject called 'backAxis' and this object should line up where the back wheel contacts the rail and center of the train (it has to be on the negative Z axis). the origin should be center of the train and also at the point where the wheels contact the rail, but also lead the cart. The origin of the current car and back axis of the next is where the joint will be when the cart is created. 

![](http://i.imgur.com/zuJW3pp.png). 
![](http://i.imgur.com/uycTPqM.png). 

### Options


**In Game name** **(required)**

The name that will display in the game.


**Coaster Name** **(required)**

This is the name of the coaster where the car type should be added to. (Steel Coaster, Inverted Coaster, Wooden Coaster etc)

**Front Car** (optional)

This should be the car that is always on the front. The type of that game object has to be None.

**Closed Restraints Angle** _(optional)_

This is the angle that all the GameObjects with the name that starts with `Restraint` have to rotate to close.