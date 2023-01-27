Welcome to the UltraPowerUps wiki!

# How to Create a Power Up

To create a Power Up you should first create a `MonoBehaviour` which will serve as the power up's code. 
This MonoBehaviour should contain 3 functions, `Start()`, `Update()` and `EndPowerUp()`. 
Start will contain the code which initialises the power . 
Update will have the effects of the power up and a check to see whether the power up has ended.
EndPowerUp will have the code which disables the power up,

You can see an example of a power up in the [NoCooldown.cs](https://github.com/RogueKill/UltraPowerUps/blob/master/NoCooldowns.cs) file

## How to Register a power up

There is a function called `RegisterPowerUp()` which takes 4 arguments, `Type power`, `Sprite sprite`, `String name` and `Color color`. Power is the class which is the power up, sprite is the icon of the power up which is displayed on the power up itself (eg. dual wield power up), name is the name of the power up and color is the color of the power up. An example of this function being used would be
`RegisterPowerUp(typeof(NoCooldowns), sprite, "NoCooldowns", new Color(0.6f, 0.6f, 0.6f));`

## How to get your power up

To get your power up you can access the `Dictionary<string, PowerUp> powerUps` and use `TryGetValue("Power up Name")`

## How to Spawn a power up

To spawn your power up you can use the `SpawnPowerUp(PowerUp power)` function which takes in your `PowerUp` which you retrieved from the dictionary, it will spawn the power up and return the gameobject allowing you to change the parent and set the position