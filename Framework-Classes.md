These are c++ classes.  Most of them are extendable into blueprint classes for gameplay tuning and type sand boxing.  Combine and extend them in what ever way works for your sandbox, but modify them on your own branch only please.  

## Stable Work In Progress classes:

* **[MortalActor](https://github.com/LaOwlLol/FPDev/wiki/Mortal-Actor)** - Unreal Actor with basic health system.  Use this class to make targets with health. 
* **ShipPawn** - Unreal Pawn with basic health system, and weapon system, projectile, without a WeaponComponent.  Ship also has a Impluse Engine system (more on this later). This Class has no control over it's Engine, so will likely not be great for extending. 
* **PlayerShip**  A ShipPawn with input bindings and spring arm camera.
* **[FPDevProjectile](https://github.com/LaOwlLol/FPDev/wiki/Projectile)** - Basic projectile (so far unmodified from template?)
* **[WeaponMechanic](https://github.com/LaOwlLol/FPDev/wiki/Weapon-Mechanic)** - Custom UObject for defining weapon functionality.  
* **[ImpulseEngineComponent](https://github.com/LaOwlLol/FPDev/wiki/ImpulseEngineComponent)** - Custom UPrimitiveComponent for defining ship movement characteristics.  

## Semi-Deprecated classes:

* **MortalCharacter** - Unreal Character with basic health system, weapon system, Projectile, and WeaponComponent.
* **NonPlayerCharacter** - This was a basic implementation of the AI example in Unreal Engine 4.X by Example (Carnall).  It will likely be modified heavily, and/or become discarded in favor of a ship version.
* **[WeaponComponent](https://github.com/LaOwlLol/FPDev/wiki/Weapon-Component)** - Custom SkeletalMesh for visual/audio of a weapon.  Still in use for MortalCharater which is the base for NonPlayerCharacter.

## Deprecated classes:

* **FPDevCharacter** - Unreal Character with player Controller inputs, SkeletalMesh, First Person Camera, basic health system, WeaponComponent, Projectile, and Weapon Function (WeaponMechanic).  Unlike ShipPawn projectile does not inherit velocity of the character.    


## Extending C++ Classes to create a Blueprint Class:

###1. In Content Browser open the C++ Source folder:

![sourcefolder](https://cloud.githubusercontent.com/assets/1817852/22622353/38dd68a6-eafd-11e6-98d9-815d8eb77430.png)

You must click on the little folder icon to select the C++ folder.

###2. Right click on a "Base Class" to extend and select the "Create Blueprint class based on ...." option.

![extend](https://cloud.githubusercontent.com/assets/1817852/22622388/0dbbf40c-eafe-11e6-8186-ab953452aec8.png)

I'll show you an example with the MortalActor class.

###3. Give your Blueprint Class a name, and BE SURE TO Save in the Blueprints folder.

![nameblueprint](https://cloud.githubusercontent.com/assets/1817852/22622403/9e57bf50-eafe-11e6-94e8-6f8550150a63.png)

BE SURE TO SAVE IN THE BLUEPRINTS FOLDER!

###4.  Customize you class in the Blueprints Editor.

![browsetobps](https://cloud.githubusercontent.com/assets/1817852/22622422/07ba2136-eaff-11e6-84af-44906b310549.png)

If the BP editor does not open automatically navigate to your new BP class in the content browser and open the BP editor by double clicking your new BP class.