Welcome to the UltraPowerUps wiki!

We'll be walking you through creating a simple powerup which will remove weapon cooldowns temporarily, this should give you a basic understanding of how power ups work in this mod

# How to Create a Power Up

Create a class which inherits from TimedPowerUp simiarly to this:
`public class NoCooldownPowerUp : TimedPowerUp`

Inside your class you are going to have 3 important functions, Start, Update and OnDestroy. These behave the exact same as the unity versions of these functions however the code looks a bit different. Heres an example of the Start and Update function from that NoCooldown power up.

```      
        protected override void Start()
        {
            base.Start();

            this.wc = MonoSingleton<WeaponCharges>.Instance;
        }

        protected override void Update()
        {
            base.Update();

            wc.MaxCharges();
        }
```

As you can see these functions have the base.Start() or base.Update() function call at the beginning, this just calls the basic stuff required by a power up which is provided by the TimedPowerUp class (The onDestroy class does not require this). This is about everything you need to create a basic power up using UltraPowerUps, the slightly less obvious part is how to register a power up.


## How to Register a power up

On load of your plugin (Start or Awake) you need to register your power ups so they can be used through out your mod, it is done in the following format:

```
PowerUpManager.RegisterPowerUp(
    new PowerUpInfo()
    {
        ID = $"{Plugin.PLUGIN_GUID}.powerup.hellishstrength",
        BehaviourType = typeof(HellishStrengthPowerUp),
        DurationSeconds = 25f,
        Color = new(1f, 0.2f, 0.3f),
        FPSOnly = true,
        Icon = null
    }
)
```
Your powerup is going to have an ID which is what you'll use to retrieve your power up during gameplay, the behaviour type which is your actual power up script from earlier, the duration for how long the power up is, the color for the power up (eg. the Dual Wield power up is yellow), whether the power up can be used in clash mode and the icon for the power up (the image in the middle of a power up). This is pretty self explanitory


## How to Spawn a power up

To spawn your power up you can use the `PowerUpManager.CreatePowerUpPickup(string id, Vector3 position)` function which takes in the id of your power up, and the position you want to spawn it at. Simply call this function and it will create a power up which looks identical to the ones already implemented in the base game.