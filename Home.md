Welcome to the FPDev wiki!

May 7, 2017:  Refactor Complete!

I've done a quick run through of the wiki and tried to update as much as possible in a short time so I could merge updated code. 

So there is a lot of work to still do to get my demo back to as _"polished"_ (lollolol) as it was.  while the core bit of the framework have been refactored a lot of the tuned bits are now out of order.  So please be patient, and if you encounter any problems let me know!

April 30, 2017:  I'm currently working on a large refactor of the project which will probably include renaming a lot of files and the UE4 sandbox project.  I hope to have code soon, but also documents in this wiki updated to reflect changes. 

Motivation and things expected to change:

The way the  Mortal Interface was used as a mix-in to UE4 Gameplay Framework (Actor, Pawn, Character specifically) complicated the creation of both Ship Pawns and Ship Characters.  So I'me working on refactoring the hierarchy by making Health a component and potentially cleaning up a few of the other component as well (weapons, impulse engines). 

[Check out a demo of the recent features here! ](https://youtu.be/KLyGWIcC1z8)

## Guide to this Project

1. [About](https://github.com/LaOwlLol/LaOwlSandbox/wiki/About-LaOwlSandBox) this project.
2. How to use this project:
    1. [Getting Started](https://github.com/LaOwlLol/LaOwlSandbox/wiki/Setup): how to import into your own sandbox.
    2. See [Framework Classes](https://github.com/LaOwlLol/LaOwlSandbox/wiki/Framework-Classes) for more about use the framework object types.
        1. Create a [Mortal Actor](https://github.com/LaOwlLol/LaOwlSandbox/wiki/Health-System:-Mortal-Actors-and-HealthMechanicComponents) as a target dummy.
    3. Advanced:
        1. [Weapon Mechanics](https://github.com/LaOwlLol/LaOwlSandbox/wiki/Weapon-Mechanic)

![spread](https://cloud.githubusercontent.com/assets/1817852/23106266/4eba86fe-f6b0-11e6-8e93-09cbb761db57.png)``