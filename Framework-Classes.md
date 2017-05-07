This _Framework_ is at least a collection of c++ classes most of which are intended to be extended into Blueprints to define custom functionality. This makes each c++ class a type of sand boxing for designers to tune gameplay by adjusting data used at run time.  Combine and extend them in what ever way works for your sandbox.

All classes are subject to change since this is always a work in progress.  I'll try to categories content by how mush its likely to change.


## Mostly Stable :

* **[MortalActor](https://github.com/LaOwlLol/FPDev/wiki/Health-System:-Mortal-Actors-and-HealthMechanicComponents)** - Unreal Actor with basic health system.  Use this class to make targets or environmental objects with health.
* **[MortalPawn](https://github.com/LaOwlLol/FPDev/wiki/Health-System:-Mortal-Actors-and-HealthMechanicComponents)** - Unreal Actor with basic health system.  Use this class to make simple move-able objects with health.
* **[MortalCharacter](https://github.com/LaOwlLol/FPDev/wiki/Health-System:-Mortal-Actors-and-HealthMechanicComponents)** - Unreal Character with basic health system.  Use this class (also see subclasses) to make complex moving characters with health.
* **[HealthMechanicComponent](https://github.com/LaOwlLol/FPDev/wiki/Health-System:-Mortal-Actors-and-HealthMechanicComponents)** - The basic health system interface.  Extend this class to define custom health system and assign your custom health system blueprint to a MortalActor's Health Mechanic Type member variable. 
* **ShipPlayerCharacter**  An ArmedCharacter subclass with ship movement (ImpulseEngine) component, movement control interface, and input bindings.  Intended to be the base class for Flying Vehicles controlled by a player.
* **HumanoidPlayerCharacter**  An ArmedCharacter subclass with walking movement control interface, and input bindings.  Intended to be the base class for Walking Humaniods controlled by a player.   
* **[Projectile](https://github.com/LaOwlLol/FPDev/wiki/Projectile)** - Projectile interface and base class. Extend this class to define a projectile type.
* **[WeaponMechanic](https://github.com/LaOwlLol/FPDev/wiki/Weapon-Mechanic)** - Base class for weapon firing functionality.  Extend this class to define a custom firing mechanic, and assign it to a ArmedCharacter's Weapon Mechanic type member variable. Or create a custom WeaponMechanic and use it as the template for a weapon functionality to be assigned at runtime with ArmedCharacter's _SetWeaponMechanic_ helper method. 
* **[ImpulseEngineComponent](https://github.com/LaOwlLol/FPDev/wiki/ImpulseEngineComponent)** - Custom UCharacterMovementComponent for defining ship movement characteristics.  

## Under Construction:

* **[WeaponEntity](https://github.com/LaOwlLol/FPDev/wiki/WeaponEntity)** - intended to be the physical appear of a weapon, for characters with no weapon fixed to skeletal mesh.

## Semi-Deprecated classes:

None at this time. (convert to LaOwlSandbox if you are still using FPDev classes)

## Deprecated classes:

None at this time. (convert to LaOwlSandbox if you are still using FPDev classes)