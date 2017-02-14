MortalActors just implement the health system.

Events:

* **IsHealthDepleated()**:  By default checks if the Actor's health is > 0.0 and returns false if so.  Called in Tick() method and fires when true HealthDepleated().  Override this method to define when this Actor dies.  If you override Tick() the be sure to use this check to and fire HealthDepleated when true.
* **HealthDepleated()**: By default destroys this Actor.  Override to define what happens to an actor when it's health is depleated.
* **TakeDamage([...See Params...])**:  By default subtracts argument DamageAmount from Actors total health.  Override this method to define how damage applies to this Actor.  

Here is an example where I added a static mesh component and assigned it a 1M_Cube_Champfer static mesh from the starter content with the M_Concrete_Grime material also from stater content.

![bpexample](https://cloud.githubusercontent.com/assets/1817852/22622429/4fd582b2-eaff-11e6-8996-052d6b1e669b.png)


I've also Overridden the HeathDepleatedEvent (part of MortalActors health system) to spawn an explosion Emitter effect at the cubes location and destroy the actor.

While you should override the TakeDamage method I do not intend for you call it directly to apply damage to this actor.  Instead it is called by the engine on an Apply<Type>DamageEvent. See this Blog: https://www.unrealengine.com/blog/damage-in-ue4