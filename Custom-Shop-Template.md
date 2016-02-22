Intorduction
-------

The template can be found [here](https://github.com/pollend/Parkitect_CustomShops_Template).


Options
-------

##Shop

**model** (string) **(required)**

the name of the model/gameobject in the asset bundle

**price** (float) **(required)**

denotes the price of the shop

**products** (Object) **(required)**

this is a key value array of the products that will be sold from the given shop

Products
--------

**model** (string) **(required)**

the name of the model/gameobject in the asset bundle

**price** (float) **(required)**

the price of the associated product

**type** (wearable/consumable/ongoing) **(required)**

there are three types of products sold from the game and they include wearable/consumable/ongoing. only consumable and ongoing product have an affect on the stats of the associated npc. consumable products apply the affect when they are consumed while ongoing products will apply the affect overtime.

**hand** (left/right)

denotes where which hand the product will appear in.

Wearable
--------

**bodylocation** (head/face/back) **(required)**

The location where the wearable product will appear.

**hideonrides** (bool) **(defaults to false)**

Denotes if the product will disappear on the ride.

**hidehair** (bool) **(defaults to false)**

Denotes if the npc's hair will disappear when wearing the product.

Consumable
----------

**temprature** (none/cold/hot) **(defaults to none)**

The preferred temperate that the NPC will buy this product.

**consumeanimation** (generic/drink_straw/lick/with_hands) **(defaults to generic)**

the consume animation used to consume the product.

**portions** (int) **(required)**

The number of portions the product provides.


Ongoing
--------

**duration** (int) **(required)**

the time it takes for the product to be consumed.


Ingredients
-----------

The ingredients that are associated with the given produce.

**price** (float) **required**

the price of the associated ingredients. The final cost of the produce is calculated by added up the prices of each ingredients. 

**amount** (float) **required**

the amount of product that the shop can hold. this is calculated by the amount * 100.

**tweakable** (boolean) **required**

denotes if the amount applied to each produce can be modified by the player.


**effects** (array of objects) **required only for consumable and ongoing products**

Effects
-------

**affectStat** (hunger/thirst/happiness/tiredness/sugarboost) **(required)**

the state that this affect is applied to

**amount** (float) **(required and bounded between -1 and 0)**

The amount that this effect lowers the associated stat.