Contains commonly used and less commonly used tools which can be used to fix common issues with models.

## Convert to Resonite
Convert to Resonite will take a model and try to rename the bones on the model to Resonite compatable names. It will also take bones that are not humanoid ones and add "<noik>" to their name so Resonite doesn't confuse them. This can be useful for the NovaBeast which will make the chest poof dynamic bone the chest.

## Create Digitigrade Legs
To use this, first select the thighs of a model that has an Upper, Middle, Lower, Foot, and (optionally) Toe bones per leg. The tool will then create planti-grade legs and align the digitigrade leg bones to work with them. This is useful to allow use of digitigrade legs in platforms that don't natively support them and only support 1 knee. Platforms like this include VRChat, ChilloutVR, and Resonite. 

Created to perfectly align the legs according to the specs of [this](https://www.furaffinity.net/view/44035707/) tutorial

## Separate By Materials
This button will take all meshes and split them into separate meshes that each have 1 material.

## Separate By Loose Parts
This button will take all meshes and split them into parts based on if they're physically attached to other geometry.

## Apply Transforms
Applies transforms of the targeted armature and all of it's meshes.

## Remove Unused ShapeKeys
Removes unused shapekeys on every mesh attached to the targeted armature. Unused shapekeys are shapekeys that don't do anything. This won't remove shapekeys that contain the characters "=", "~", or "-".

## Remove Zero Weight Bones
Removes bones on the targeted armature that aren't weighted to any of the meshes parented to the armature. It ignores if the meshes have vertex groups for them, but instead checks if the bone actually moves anything more than .1% influence.

## Merge Bones to Active
This button will allow you to merge all selected bones to the active bone (the bright orange or bright blue outlined bone) while in edit or pose mode. It will automatically fix any weight paint issues that would arise from deleting the bones normally.

## Merge Bones to Individual Parents
This button will allow you to merge all selected bones to their parent bones while in edit or pose mode. It will automatically fix any weight paint issues that would arise from deleting the bones normally.