So this project was originally started with the First person shooter template, but priorities have changed a bit.  This page is intended to help you setup your Unreal project settings to be compatible with all of the project's code objects.


## Input:

Head over to the project's input setting by going to Edit--->Project Settings...--->Input
Now make sure you have all the bindings included in the following Image.

![input_v0 2](https://cloud.githubusercontent.com/assets/1817852/24333840/173d9bcc-1225-11e7-860c-a639a772ef9e.png)

Most of these should have been included by creating the template project.  The new entries are for the PlayerShip class. Thruster, Break, and Impulse are new.  

## Compiling trouble:

When you update to the latest version of the project it may fail to compile because your project is not including all of the UE4 modules required by the AI or some other new system.  Locate the build file in your unreal project "..\FPDev\Source\FPDev\FPDev.Build.cs" and use Visual Studio to make sure it appears as follows. 

`
// Copyright 1998-2016 Epic Games, Inc. All Rights Reserved.

using UnrealBuildTool;

public class FPDev : ModuleRules
{
	public FPDev(TargetInfo Target)
	{
		PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "InputCore", "HeadMountedDisplay", "GameplayTasks" });
	}
}
`

## Making the Player Character a Ship:

The First Person Shooter template naturally starts with a first person character (an extension of FPDevCharacter class).  We want to change to use a Ship (an extension of PlayerShip class).

Extend the Player class if you haven't already by following [this guide](https://github.com/LaOwlLol/FPDev/wiki/PlayerShip).

Select the PlayerShip (self) root pawn object in the Components view, and edit the 'Pawn' properties in Details view  like show in the following image. 

![testplayership settings](https://cloud.githubusercontent.com/assets/1817852/24086796/037d5618-0ce4-11e7-833f-99d1e6d020f1.png)

This is really optional, but you may want to have the Camera Boom also follow controller input. Also check out 'Lag' cataegory thats how you get camera to trail behind on a velocity increase.  

![boomsettings](https://cloud.githubusercontent.com/assets/1817852/24086832/a3e8ddfc-0ce4-11e7-8009-252607f2adbf.png)

You should have pulled the latest Game class from the source code, but you may need to tell the default map, or your current map to use this GameMode class.

At the top of the World Outliner view double click on the World object to open its settings. The make sure Game Mode-->GameMode Override is correctly set.  

![gamemode settings](https://cloud.githubusercontent.com/assets/1817852/24086950/4b8a8cda-0ce6-11e7-9b50-c049049fc191.png)


## Good to go!?

I think that's it... for now. Let me know if you have any trouble. 

