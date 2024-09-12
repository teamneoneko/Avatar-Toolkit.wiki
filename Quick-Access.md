A hub for easy to access tools to get you started.

## Import Anything
Our new importer, "Import Anything" Is a new importer tool that creates a window that shows all files that it can import.
Here is a (hopefully) current list of what it supports:
* fbx
* gltf
* glb
* obj
* dae
* 3ds
* stl
* mtl
* x3d
* wrl
* pmx
* pmd

When selecting multiple files of different types, the files that share a type will be imported together (ex: obj and mtl will import together, and all gltf files will import together). 

## Export
Export brings up a menu that lets you export to different formats to be directly or indirectly brought into their target platform as an avatar. 

Export currently supports:
* FBX (for VRChat and CVR)
* Resonite (Exports a GLTF type file, the preferred format)

## Start Pose Mode
Start Pose Mode allows you to automatically switch to pose mode on the targeted armature for the addon.

## Stop Pose Mode
Stop Pose Mode will stop the current pose and reset the posing of all the bones on the targeted armature for the addon.

## Apply Pose as Rest Pose
This button will take the current pose the targeted armature is making and make it the default pose. This is useful for changing an avatar's default pose from T-Pose to A-Pose and vice versa.

## Apply Pose as ShapeKey
This button will take the current pose the targeted armature is making and make it into a shapekey. The shapekey is made for every mesh that is parented to the targeted armature and has an armature modifier pointing to the target armature. This is useful for making an "AH" shape for a character's mouth by opening the jaw and hitting this button.