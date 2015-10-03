Creating a mod is peanuts, the only requirements are

* ParkitectNexus Client
* Some Basic C# skills
* Some Git(Hub) skills
* Some Unity knowledge will go a long way
* Visual Studio or any other c# ide

Make sure that your Parkitect Game has a subfolder 'mods'. This folder will contain all the downloaded mods and the one's that your are currently developing.

Download or clone the https://github.com/ParkitectNexus/ModTemplate repo to a subfolder of 'mods' and rename accordingly. Open Visual Studio and go to File > New > Project from existing files. In the first screen, set the project type to C#. In the second navigate to your newly created folder and set the name of your mod, make sure that output type is set to class library. After the project is created, add references to (Parkitect Folder)/Parkitect_Data/Managed/Assembly-CSharp.dll and all the UnityEngine dll's.

Now we can write some code, create a class (for example 'Main') and let it extend from IMod. Implement the missing members.

The method onEnabled will be called when a level is loading, before the loading of the save starts. onDisabled will be called when the player quits the game, just before saving. The ParkitectNexus Client automatically register your mod if the user has enabled it.

Create a new class ExampleBehaviour and extend it from UnityEngine.MonoBehaviour and paste these methods:

    void Start()
    {
        StartCoroutine(SpawnGuests());
    }

    private IEnumerator SpawnGuests()
    {
        for (;;)
        {
            GameController.Instance.park.spawnGuest();

            yield return new UnityEngine.WaitForSeconds(1);
        }
    } 

Now go back to the Main class, place the following code in the class:


    private GameObject _go;
    public void onEnabled()
    {
        _go = new GameObject();
        _go.AddComponent<ExampleBehaviour>();
    }
    
    public void onDisabled()
    {
       UnityEngine.Object.Destroy(_go);
    }

You need to make sure onDisabled actually cleans up all the things you added or changed, otherwise hot reloading won't work and that will make mod development a lot harder.

Now the only thing we have left to do is configuring the mod.json so the ParkitectNexus Client knows how to register your mod in the game.

    {
        "BaseDir": "", << If your mod's code or project is in a subfolder, set it here
        "EntryPoint": "TestMod.Main", << The full qualified name of the class that extends from IMod
        "IsDevelopment": true, << May always be true, client will set it to false when users download your mod
        "Name": "Your First Mod", << Your mod name, will be used inside the mod launcher
        "Project": "YourMod.csproj"
    }

Now start the client and check if your mod is installed, launch the game if it is, now the game will spawn a new guest every second!
