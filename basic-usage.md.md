# Basic Usage

P-Shooters is made to be modular. There's a lot of different ways to combine the different parts of the system to make different game types, but this guide will cover the most common use case: a simple pvp shooter where players respawn after being killed.

0. [Menu](#menu)
    1. [Auto Setup](#auto-setup)
    2. [Example Project](#example-project)
1. [Guns](#guns)
    1. [Ammo Tracking](#ammo-tracking)
    2. [Rapid fire & Alt fire](#rapid-fire--alt-fire)
    3. [Scopes](#scopes)
2. [Players](#Players)
    1. [Health bars](#health-bars)
    2. [Kill Feedback](#kill-feedback)
3. [Resources](#Resources)
    1. [Resources as Scores](#resources-as-scores)
    2. [Resources as Ammo](#resources-as-ammo)

# Menu

After [installing P-Shooters](/MMMaellon/P-Shooters/wiki/installation.md) there should be a new menu at the top of the Unity window.
> ![image](https://github.com/MMMaellon/P-Shooters/assets/52807725/bd7cc441-3fb2-45b6-89be-8f1db9683a7f)

This menu has 4 items:
1. A toggle for the auto setup
2. A link to this wiki
3. A shortcut to import the Example Project
4. A link to the P-Shooters Prefab folder within the project

## Auto Setup

Enable Auto Setup through the menu: P-Shooters > Auto Setup.

Auto Setup will edit your scene and fix missing references when you hit the Play Button or when you Build the project for testing or upload. It will also detect and report a lot of common issues. If P-Shooters starts breaking, there will likely be error logs being reported by Auto Setup.

To see Auto Setup's error logs, navigate to Window > General > Console and disable `Clear on Play` and `Clear on Build`. Then press the play button or build the project to trigger auto setup.
> ![image](https://github.com/MMMaellon/P-Shooters/assets/52807725/29bdf7d6-22c7-47f6-a633-14939861f591)

## Example Project

Import the Example Project though the menu: P-Shooters > Import Example Project

The example project is what I use to test new features of P-Shooters. It is a great resource for learning how the different pieces of P-Shooters come together.
> :exclamation: **WARNING** :exclamation: If you have directly edited the scripts, animations, or prefabs in the P-Shooters package, the Example Scene might not work as intended. You should always be making duplicates of any prefab you need to change.


# Guns

Import guns by dragging in a new gun prefab. Navigate to the prefabs folder through the menu: P-Shooters > Open Prefabs Folder.

Drag in one of the prefabs based on your needs and then right click the prefab and select "Unpack Prefab Completely".

> :exclamation: **WARNING** :exclamation: If you do not unpack the prefab, you run the risk of saving changes to the prefab which would affect all other guns using the same prefab and all future guns made from the same prefab.

The `P-Shooters - Default` prefab comes with most P-Shooters features already enabled whereas `P-Shooter - Simple` comes with the minimal set of features. `P-Shooter - Melee` is a prefab for a simple sword with a slash animation for desktop users. `P-Shooter - Melee Toggle Variant` uses its animation to animate the blade on and off like a light saber.

After adding the prefab and unpacking it, navigate to the Hierarchy panel and expand the new gameobject to reveal the `gunParent/recoil/models` gameobject. Replace the placeholder mesh at this point in the hierarchy with the mesh for your gun. It is recommended that you add colliders to your meshes here. For performance reasons, if you're adding a mesh collider, make sure that it is convex.
> ![image](https://github.com/MMMaellon/P-Shooters/assets/52807725/159ca041-ca43-45b5-b342-50cb79a4cdba)

Align the particle systemss in the `particles` gameobject so that bullets and shell casings (if you have them) are coming out of the right places. Also make sure to align the sounds, gunGripPosition, secondGrip, ammoEmptyLight, and scopeAnchor gameobjects so that they are aligned at the right place.
> :exclamation: **WARNING** :exclamation: Renaming these objects or changing the hierarchy may break animations.
 - **gunGripPosition** is the location that a player's hand snaps to when picking up the gun.
 - **secondGrip** is a second pickup that VR players can use to steady their aim.
 - **ammoEmptyLight** is a small light that comes on when the ammo is low or empty
 - **scopeAnchor** is where desktop users align their camera when they aim down sights with the `Alt` key

Finally, check to make sure that the colliders on the root of the P-Shooter covers the entire object.

> :exclamation: **WARNING** :exclamation: These colliders are trigger colliders and are used to make sure that the guns can be picked up with VRChat's built in raycast. By default the gun will have gravity and fall through the floor unless you added non-trigger colliders somewhere on your gun. I recommend adding it directly to your meshes in `gunParent/recoil/models` but you can add them to any point on the hierarchy of the P-Shooter object. The trigger colliders should be bigger than any other colliders you add otherwise the VRChat pickup raycast might not be able to reach them.

## Ammo Tracking

Separate magazine meshes should be placed in `gunParent/recoil/magParent/magPickup/place_mag_in_here`
> ![image](https://github.com/MMMaellon/P-Shooters/assets/52807725/0fcac92c-e10f-4e43-9013-999d102f8d17)


## Rapid fire & Alt fire
## Scopes
# Players
## Health bars
## Kill Feedback
# Resources
## Resources as Scores
## Resources as Ammo