There are two important thing you can do with projectiles:

##Ignore Collision with other Projectiles:

https://www.unrealengine.com/blog/collision-filtering

The First Person Template makes all Projectile a member of the Projectile category.  In the details editor of your Projectile blueprint expand the Collision group, give your projectile a Custom Preset and Check Ignore for other Projectiles. 

##Apply damage with FPDevProjectile HitEvent.

You will want to do this for any projectile class you create, so that they apply damage to MortalActor objects they collide with.  

As we develope the game mechanics this will evolve to incoperate different damage types.  This basic method will work for now.

###1. Add the HitEvent to EventGraph:

![add hitevent](https://cloud.githubusercontent.com/assets/1817852/22622543/88b687a4-eb02-11e6-990a-05503d27aa7a.png)

###2. Cast Other to Mortal and use ApplyPointDamage:

![hitevent damage](https://cloud.githubusercontent.com/assets/1817852/22622544/88bb1c42-eb02-11e6-8ab7-1a5cba8c2c0f.png)


