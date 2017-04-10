The _**Impulse Engine**_ is an aircraft component that defines movement characteristics of an aircraft.  This Actor component also extends UPrimitiveComponent so that designers may use the UE4 component editor to customize the graphics associated with the aircraft (yes aircraft, having an engine on the aircraft allows you to attach components in the aircraft blueprint not ImpulseEngine blueprint).

The aircraft movement characteristics do not entirely emulate real aircraft.  That said my intention is to provide the designer enough variables to define a variety of 'engine profiles'.

All actors in Unreal have a world position.
Each game play tick the aircraft's position changes by:
`Velocity * GetActorForwardVector()`
Movement Characteristics of the Impulse Engine effect how Velocity changes under different conditions (different inputs).

## Movement Characteristics:

* float **EngineImpulse** - The aircraft current forward velocity.   This value is clamped between MinEngineImpulse and MaxEngineImpulse.  It's recommended this value remain greater than Zero, otherwise the aircraft will move in reverse.

* float **CruiseImpulse** - The ship's initial and baseline velocity.  As long as no break or thrust Impulse is applied to the engine the ship's _EngineImpulse_ will tend toward this value.

* float **BaseAccelerationRate** - This is the base rate of change to velocity under thrust impulse. 

* float **BaseBreakRate** - This is the base rate of change to velocity while applying break impulse. 

* float **BaseImpulseDecayRate** - The rate of change to velocity whenever _EngineImpulse_ is greater than _CruiseImpulse_. The base rate of change to velocity when thruster is released.

* float **BaseBreakDecayRate** - The rate of change to velocity whenever _EngineImpulse_ is less than _CruiseImpulse_. The base rate of change to velocity when break is released.

* float **MaxEngineImpulse** - The maximum _EngineImpulse_ value.  The aircraft's top speed.

* float **MinEngineImpulse** - The minimum _EngineImpulse_ value.  The aircraft's min speed.

## Creating your own **_Impulse Engine_**:

1. Navigate to " C++ Classes -> FPDev " in the Content Browser select the ImpulseEngineComponet class and right click to select "Create Blueprint class based on ImpulseEngineComponent".

![extendimpulseengine](https://cloud.githubusercontent.com/assets/1817852/24840900/91422a24-1d3c-11e7-9d94-190689c36108.png)

2.  Name your custom engine type and be sure to save under "Content -> FirstPersonCPP -> Blueprints".

3.  Edit the Movement Characteristics values.

4.  Select your Engine type in your aircraft blueprint.

More details on this guide later...