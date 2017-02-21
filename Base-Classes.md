These are c++ classes that can be extended with Blueprints.  

* **[MortalActor](https://github.com/LaOwlLol/FPDev/wiki/Mortal-Actor)** - Unreal Actor with basic health system.
* **FPDevCharacter** - Unreal Character with player Controller inputs, SkeletalMesh, First Person Camera, basic health system, WeaponComponent, Projectile, and Weapon Function (WeaponMechanic).
* **[FPDevProjectile](https://github.com/LaOwlLol/FPDev/wiki/Projectile)** - Basic projectile (so far unmodified from template?)
* **[WeaponComponent](https://github.com/LaOwlLol/FPDev/wiki/Weapon-Component)** - Custom SkeletalMesh for visual/audio of a weapon.
* **[WeaponMechanic](https://github.com/LaOwlLol/FPDev/wiki/Weapon-Mechanic)** - Custom UObject for defining weapon functionality.  


##Extending C++ Classes to create a Blueprint Class:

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