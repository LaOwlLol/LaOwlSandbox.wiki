_WeaponCompnents_ extend _USkeletalMeshComponent_ and provide the basic implementation of _IWeaponInterface_.  As _IWeaponInterface_ subclass they will provide a basic Has<Action>Sound, Get<Action>Sound, Has<Action>Animation, and Get<Action>Animation helper methods.  

Currently a basic _"Activation"_ sound and animation are available. _WeaponComponent_ contains a _USoundBase_ member and a _UAnimMontage_ member each returned by _GetActivationSound()_ and _GetActivationAnimation().

Get methods will be BlueprintNativeEvents.  This means they can be overridden in a blueprint event graph to do any number of things and return the appropriate sound or animation type.  For example audio may be manipulated to randomize sound wave, and improve overall sound production for a game. 

## Extending _WeaponComponent_

Select a skeletal mesh, material, activation sound, and animation. 

![extend weaponcomponent](https://cloud.githubusercontent.com/assets/1817852/23150638/7802a59a-f7ba-11e6-866d-2aaa8a5f9516.png)


## Using Your _WeaponComponent_  

In your character blueprint graph use the _Attach Weapon_ function and select your _WeaponComponet_ extension as the Comp Class argument.   At the time being this will only work if you have no _WeaponComponent_ currently attached, so it may be best to use your characters BeginPlay event to call the _Attach Weapon_ function.  Other wise you can bind it to a keyboard event as shown.

![attach weapon](https://cloud.githubusercontent.com/assets/1817852/23150692/f0fbc850-f7ba-11e6-94ec-32e817ac8456.png)