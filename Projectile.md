There are a few thing you should do with projectiles:

## Add Components:

Adding components is the way to customize the projectile appearance in game. You should add components on top of the CollisionComponent and ensure any components you add are encompassed by the collisions comp's wire frame in the blueprint editor's view port tab.  Start by adding a StaticMeshComponent, like a sphere or a cone tilted on it's side to look like bullet, then select some material for the mesh.  You can even add particle affects and activate them in the projectile's event graph when it collides with another object (see HitEvent in the ApplyDamage section below).

Check out the BasicProjectile blueprint in Content/SandBoxContent/ObjectBlueprints for an _...uhmm... basic_ example. 

## Customize ProjectileMovement properties. 

This is probably where the meat of customizing your projectiles lies.  This is what projectiles are all about.

That said... I haven't had much time to mess with this yet!  >_<   

## Ignore Collision with other Projectiles:

https://www.unrealengine.com/blog/collision-filtering

We can use the collision filtering feature in UE4 to sort our projectiles into categories.  By default you probably want at least one Projectile object type so projectiles can use custom collision settings to define their interaction with each other.  Sometimes you will really want projectiles to ignore each other to improve the reliability of the spread pattern system (see [WeaponMechanic](https://github.com/LaOwlLol/FPDev/wiki/Weapon-Mechanic)).

In the details editor of your Projectile blueprint expand the Collision group, give your projectile a Custom Preset and Check Ignore for other Projectiles. 

![customprojectilecollision](https://cloud.githubusercontent.com/assets/1817852/25783063/6391cb30-331b-11e7-91ca-ddc40f2985fa.png)

## Apply damage with HitEvent.

You will want to do this for any projectile class you create, so that they apply damage to MortalActor objects they collide with.  

As we develop the game mechanics this will evolve to incorporate different damage types.  This basic method will work for now.

### 1. Add HitEvent to the EventGraph:

![add hitevent](https://cloud.githubusercontent.com/assets/1817852/22622543/88b687a4-eb02-11e6-990a-05503d27aa7a.png)

### 2. Use ApplyPointDamage on the HitEvent's OtherActor:

![hitevent damage](https://cloud.githubusercontent.com/assets/1817852/25782926/c3a89d12-3318-11e7-9d06-d2835a2f2c66.png)


