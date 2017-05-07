WeaponEntity is a work in progress.  It's intended to provide the physical appearance of a weapon, the intent is that this is separate from the firing mechanic of the weapon, since some weapons may appear the same but fire differently under the effect power-ups without necessarily changing appearance.

_WeaponEnity_ contains a _USkeletalMeshComponent_ and provides the basic interface for weapons including an activation animation and sound references.

A basic _"Activation"_ sound and animation are available. _WeaponEntity_ contains a _USoundBase_ reference member and a _UAnimMontage_ reference member each are returned by _GetActivationSound()_ and _GetActivationAnimation()_.

The _WeaponEntity_ class contains an _Activation Point_ scene component.  Use the view port tab of the blueprint editor to position this where the weapon "activates" at.  For firearm this is the spawn point of projectiles.  How this is used on other weapon types is to be determined. 

There is currently an issue with attaching _WeaponEntity_ objects to a Character.  Hence this class is a work in progress. 
 
## Using _WeaponEntity_  

If you create a blueprint subclass of ArmedCharacter your blueprint event graph can call _Attach Weapon_ and select a _WeaponEntity_ subclass as the _WeaponClass_ argument.

![attach weapon](https://cloud.githubusercontent.com/assets/1817852/25785270/233e66e8-3342-11e7-8589-c6cbf30c6430.png)