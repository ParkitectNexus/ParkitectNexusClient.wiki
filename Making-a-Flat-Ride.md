This is going to walk you through how to make a *very* basic Flat Ride. It won't cover loading models or [[Asset Bundles]] -- instead, we're going to use a default Unity Cube Primitive, and you can add your own models later on.

The ride we're going to make is going to be a little 1x1 white box on a larger pad. Guests will walk up to the box, disappear inside of it, and then pop out a little while later.

This tutorial does expect that you have at least a working knowledge of how the Unity Engine works -- namely, how `GameObjects` and `Components` work.

# Getting Started

First, if you haven't already, follow the steps under [[Getting Started]], including setting up `Main.cs` and `mod.json`. For this example, our mod will be called `MagicSquare`, so you can call it that if you wish. You won't need to add their `ExampleBehaviour` script; we'll be doing it later in this tutorial.

By the end of it, this is what your `Main` class should look like:

``` c#
    using UnityEngine;

	public class Main : IMod
	{
		private GameObject _go;
		public void onEnabled()
		{
			_go = new GameObject();
		}

		public void onDisabled()
		{
			Object.Destroy(_go);
		}

		public string Name
		{
			get { return "Magic Square"; }
		}

		public string Description
		{
			get { return "Bigger on the inside"; }
		}

		public string Identifier { get; set; }
		public string Path { get; set;}
	}
```

# Classes

Our Flat Ride will require 3 classes total: a "Main" class, a "Loader" class, and a "Ride" class:

* The Main class should already have been set up -- it's going to inherit from `IMod` and create a new GameObject, then attach our Loader class to it.

* The "Loader" class is going to be the class which initializes our FlatRide and changes most of its settings. It's going to be in charge of fetching the model, modifying basic ride details like the price, intensity, name, etc., adding waypoints so our guests can pathfind on the ride's "pad", and adding seats for our guests to sit in.

* The Ride class will inherit from `FlatRide` and will be the thing we actually build in Parkitect. It'll be in control of the current ride "State" and the ride's current duration.

# The Ride Class

We're going to start by making our ride class. Let's call it `MagicSquare` and let it inherit from `FlatRide`. You'll notice the moment we inherit from `FlatRide` that it gets a red squiggle underneath -- `FlatRide` is an abstract class, and it requires us to have the `Tick` method. Let's implement that now:

```c#
	private float runTime = 0.0f;

	public override void tick(StationController stationController)
	{
		runTime += Time.deltaTime;
	}
```

This is called every frame, and is going to be the main way we control the ride. Right now, we've set it up so it keeps track of how long the ride's been running and stores it in `runTime` -- make sure you put `using UnityEngine;` at the top of your script so you can access `Time.deltaTime`.

However, as it stands now, this isn't doing anything. We're going to need to define a couple states for our ride to be in. Let's use an enum for this, and call our states "Running" and "Stopped".

```c#
	public enum CycleState
	{
		Running,
		Stopped
	}
```

If you call your enum `State`, keep in mind that you may get an error -- there's already `Attraction.State`, which does something completely different. You can still call it `State` if you'd like, but you have to say `public new enum State`.

Anyway, let's continue:

```c#
	public CycleState cyclingState;
	public float maxRunTime = 60.0f;
	private float runTime = 0.0f;

	public override void tick(StationController stationController)
	{
		if (cyclingState == CycleState.Running)
		{
			runTime += Time.deltaTime;
			if(runTime >= maxRunTime)
			{
				runTime = 0.0f;
				cyclingState = CycleState.Stopped;
			}
		}
	}
```

Now, as long as we're in the `Running` state, we'll increment the run time. As soon as our run time exceeds the maximum run time, it'll switch us to the `Stopped` state, the ride will stop, and the run time will reset to 0 until the next time we begin running again.

Now, let's get some initialization done:

```c#
	public override void Start()
	{
		guestsCanRaiseArms = false;
		cyclingState = CycleState.Stopped;
		base.Start();
	}

	public override void onStartRide()
	{
		base.onStartRide();
		cyclingState = CycleState.Running;
	}
```

What this does is initialize the ride in the `Stopped` state. As soon as the underlying `FlatRide` class gets the okay to go, it'll swap the state into the `Running` state, which will begin incrementing our `runTime` variable until we hit the `maxRunTime` and go back into the `Stopped` state. This creates what computer geeks call a "State Machine", and they're used *everywhere*.

However, keep in mind that the underlying ride doesn't know anything about our state machine. We have to tell it when we can let guests in or kick them out. Let's do that now:

```c#
	public override bool shouldLetGuestsIn(StationController stationController)
	{
		return cyclingState == CycleState.Stopped;
	}

	public override bool shouldLetGuestsOut()
	{
		return cyclingState == CycleState.Stopped;
	}
```

These 2 methods are pretty simple -- all they do is just tell Parkitect "When I say the ride is stopped, you can let guests on/off." If you *really* wanted to, you could get more complex than this, add more states to our CurrentState enum and have a delay between people getting out and people getting in -- but let's keep it like this for the purposes of our tutorial.

That sums up the "Ride" part of the tutorial! This is going to be the only thing which Parkitect will "know" about -- the rest will be our mod that adds this ride into the list of FlatRides Parkitect knows about.