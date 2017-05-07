Weapon Mechanics control the function of the character's weapon.  To change the properties of the character's weapons use the Weapon Mechanics helper functions _'Weapon Modifiers'_ after retrieving the character's _'WeaponFunction'_ member with _GetWeaponFunction()_.

You may  make Blueprint class extension of the WeaponMechanic base class to customize your own WeaponMechnic type.  Members of a WeaponMechanic are mutable 

_ArmedCharacter_ Subclasses have a  _Weapon Mechanic Type_ member to allow a default WeaponMechanic subclass to be assigned to them when they are spawned. _ArmedCharacter_ has a _SetWeaponMechanic()_ will take a WeaponMechanic subclass and constructs a new object to use as the character's _WeaponMechanic_.  (It will be added soon anyway, you can construct your custom WeaponMechanic and do a shallow copy of the members for now.)


### Weapon Modifiers:

* **ToggleFullAutomatic()** - Switch between semi-automatic and full-automatic.  
* **ChangePattern(bool[] NewPattern, int32 Width)** - Change _SpreadPattern_ to the given NewPattern array, with given Width. Returns false if invalid pattern and width is given (ie NewPattern.Num() < Width see _SpreadPattern_ below)
* **ModifyShotMultiplier(int32 Multiplier)** - Change _ShotMultiplier_, the number of rounds fired per trigger pull, to Multiplier.  This helper checks that a minimum of 1 round fires per trigger pull. There is no maximum.
* **UpgradeShotMultiplier(int32 Bonus)** - Increase _ShotMultiplier_ by Bonus. No upper limit.
* **DowngradeShotMultiplier(int32 Penalty)** - Decrease _ShotMultiplier_ by Penalty. 
* **ModifyFireDelay(float Delay)** - Set _FireDelay_, the cool down or delay between trigger pulls, to Delay. No maximum, minimum of _MultiplierDelay_ * _ShotMultiplier_.   Automatically set to minimum when it is exceeded.
* **IncreaseFireDelay(float Delta)** - Increase _FireDelay_ by Detla. No maximum.
* **DecreaseFireDelay(float Delta)** - Decrease _FireDelay_ by Delta. Automatically set to minimum if exceeded.
* **ModifyShotMultiplierDelay(float Delay)** - Set _MutliplierDelay_, the delay between rounds, to Delay. No max enforced. Minimum of 0.001. Automatically set to minimum when it is exceeded.  The minimum may change in the future.
* **IncreaseShotMultiplierDelay(float Delta)** - Increase _MultiplierDelay_ by Delta.
* **DecreaseShotMultiplierDelay(float Delta)** - Decrease _MultiplierDelay_ by Delta.
* **ModifySpreadDepth(float Depth)** - Set the _SpreadDepth_, the distance away from the barrel the _SpreadPattern_ reaches the _SpreadArea_, to Depth. No maximum.  Minimum of zero point zero.  _SpreadDepth_ is automatically set to minimum if it is exceeded. Minimum may change in the future.
* **IncreaseSpreadDepth(float Delta)** - Increase _SpreadDepth_ by Delta.
* **DecreaseSpreadDepth(float Delta)** - Decreade _SpreadDepth_ by Delta.
* **ModifySpreadArea(float Area)** - Set _SreadArea_, the unit squared size or 2D space _SpreadPattern_ fit in, to Area. No maximum. Minimum of zero point zero.  _SpreadArea_ automatically ser to minimum if is its exceeded. 
* **IncreaseSpreadArea(float Delta)** - Increase _SpreadArea_ by Delta.
* **DecreaseSpreadArea(float Delta)** - Decrease _SpreadArea_ by Delta.

# **In Depth:**

### SpreadPattern, SpreadDepth, and SpreadArea Explained:

The "Weapon Spread" system allows you to define a variety of weapons that fire multiple projectiles scattered like a buck shot shotgun or spread like a  multi-rocket system. 

![speadpatterndepthareaex](https://cloud.githubusercontent.com/assets/1817852/23107813/a48ebfc8-f6c9-11e6-83fd-57714da44ae0.png)

The image above show how a 2D array is used.  The default WeaponMechanic has three elements with the middle (or second) element true.  This results in a single shot which reaches the center of the radical SpreadDepth away from the barrel of the weapon. 

Use ChangePattern(NewPattern, Width)  to change the spread pattern.  The "NewPattern" you provide is in the form of a one dimensional array. You may define a 2D array patterns by providing an array of length Width*N, where N is the height of your 2D pattern. Invalid NewPattern Width combinations (length/width is not an integer) will not apply and return false. 


### ShotMultiplier,  MultiplierDelay, and FireDelay Explained:
     
A  WeaponMechanic with a ShotMultiplier greater than one fires multiple rounds. (even with a pattern! ooh! ahh!)  Rounds are repeated automatically at MultiplierDelay intervals and trigger the WeaponComponent animations and sound for each round.  

FireDelay on the other hand controls the delay between trigger pulls. It's important to note that FireDelay can be no less than ShotMultiplier * MultiplierDelay.  Otherwise the player could pull the trigger more rapidly than multi round bursts leading to undesired behavior.  This limit is enforced, and when the MultiplierDelay is modified the current FireDelay is checked and increased if it became invalid, by change to MultiplierDelay change.  (_Please let me know with an issue if you find a way to break this_)

If the WeaponMechanic has FullAutomatic set to true via ToggleFullAutomatic() the player can hold the fire button to fire repeated rounds.  
