The scenery.json needs to have a json array with all the scenery you want to include ingame. The key of every entry is the name of the model ingame. **It must be unique**.

# Options
These are the settings that you can give to your scenery.

**model** (string) **(required)**
The name of the model/gameobject in your asset bundle

**price** (decimal) **(required)**
The price of your item, **must be a decimal**, 100.0 works, 100 does not.

**grid** (boolean) (optional)
If this item snaps to a grid, only usable for deco's

**heightDelta** (decimal) (optional)
The unit step in which this item can be risen with the shift key. Disabled if not provided.

**type** (string) **(required)**
The type of your model, can be: 
- deco
- trashbin
- seating
- seating_auto
- lamp
- fence

## Difference seating and seating_auto
For most seatings, seating_auto will be enough. This type will create 1 or 2 seats on default positions. If you have a special seat, like a round bench. You need to use the type seating. Make sure that this game object has child game objects of where the seats are. They need to be named Seat1, Seat2 etc.

# Suboptions
With some scenery types, you need to specify another set of options. Currently only for seatings and fences. See the example on how to specify these options.

## Seating options

**seat_count** (decimal) (only required for type seating_auto)
Can be 1 or 2, this will create 1/2 seats on default positions.

**has_back_rest** (boolean) (required)
If true, enables the animation of guests that lay their arm on the back rest.

## Fence options
**hasPost** (boolean) (required)
If true, you need to specify the post model as well.

**flat** (string) **(required)**
The name of the model of your flat surface.

**post** (string) **(required if hasPost is true)**
The name of the model of your post surface.

# Example with all options
	{
		"Bone Bench": {
			"model": "SM_BoneBench",
			"type": "seating_auto",
			"seating_options": {
				"seat_count": 2.,
				"has_back_rest": false
			},
			"price": 100.5
		},
		"Brontosaurus": {
			"model": "SM_Brontosaurus",
			"type": "deco",
			"price": 100.5,
			"grid": true
		},
		"Dino Poop": {
			"model": "SM_DinoPoop",
			"type": "deco",
			"price": 100.5
		},
		"Dino Rib Cage": {
			"model": "SM_DinoRibCage",
			"type": "deco",
			"price": 100.5,
			"heightDelta": 0.25
		},
		"Egg Trash Can": {
			"model": "SM_EggTrashCan",
			"type": "trashbin",
			"price": 100.5
		},
		"Jurassic Fence Broken": {
			"type": "fence",
			"fence_options": {
				"hasPost": true,
				"flat": "SM_JurassicFence_Broken",
				"post": "SM_JurassicFencePost"
			}
			"price": 100.5
		},
		"Jurassic Lamp": {
			"type": "lamp",
			"model": "SM_WoodenFencePost",
			"price": 100.5
		}
	}