The _**Impulse Engine**_ is a custome UCharacterMovementComponent for defining aircraft movement characteristics.  The aircraft movement characteristics are not intended to emulate real aircraft.  That said my intention is to provide the designer enough variables to define a variety of 'engine profiles'.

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

## Creating your own custom **_Impulse Engine_**:

1. Navigate to " C++ Classes -> LaOwlSandbox " in the Content Browser select the ImpulseEngineComponet class and right click to select "Create Blueprint class based on ImpulseEngineComponent".

2.  Name your custom engine type and be sure to save under "Content -> SandboxContent ->Mechanic Blueprints".

3.  Edit the Movement Characteristics values.


## Using your custom **_Impulse Engine_**:

All you have to do is select your ImpulseEngineComponet subclass as _Impulse Engine Type_ of a ShipCharacter subclass (probably ShipPlayerCharacter, unless you are creating a AI ship).
