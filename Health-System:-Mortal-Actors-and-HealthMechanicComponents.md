Mortal Framework Classes and Health Mechanic Components allow you to define any number of custom health systems and assign them to Any number of actor types.  

##  HealthMechanicComponents

A HealthMechanicComponent has a Health value (float type) and the events described below.  Each event can be overridden to define custom behavior.

The base class HealthMechanicComponent uses it's TickComponent(...) method like so:

1. Call IsHealthDepleted.
2. If true call HealthDepleted.

If you override TickComponent() of a HealthMechanicComponent subclass be sure not to break this functionality by either calling Super::TickComponent(...) or Implementing your own scheme to replace this.

Events:

* **IsHealthDepleted()**:  By default checks if Health is greater than 0.0 and returns true if that not the case.
* **HealthDepleted()**: By default destroys this Actor.  Override to define what happens to an actor when it's health is depleted. Be aware that not forgetting to adjust the Actor's health or destroy the actor will allow TickComponent to continue to call HealthDepleted.
* **TakeDamage([...See Params...])**:  By default subtracts argument DamageAmount from Actors total health.  Override this method to define how damage applies to this Actor.  

Here is a simple example of a health depleted event which spawns an explosion then destroy's the owning actor. 

![healthdepleted expload](https://cloud.githubusercontent.com/assets/1817852/25783541/39ce078e-3323-11e7-83c8-cdb1b99703c8.png)

## Mortal Actors:

_Mortal Actor(s)_ is the term I'm using for my framework classes that implement the health system.  There are three Mortal Actor base classes which extend the three major Unreal Engine gameplay framework classes Actor, Pawn, and Character.  There will be a number of sub classes for MortalCharacter (to separate functionality for ships vs humanoids et cetera), and there may be some extension of MortalActor and MortalPawn. 

### Assign HealthMechanic to a Mortal Class.:

When you make a subclass of MortalActor (or MortalPawn, or MortalCharacter) you should pay attention to the Health Mechanic tab in the details view.  Here is where you assign a custom health system to game play actors using the _Health Mechanic Type_ field.


