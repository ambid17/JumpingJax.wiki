# Non-portal levels
- Create a new scene
- Go to File>Build Settings, and drag in the new scene, not the build index on the right side
- Remove the MainCamera from the scene
- Go to Assets/Prefab/PerLevelNecessities
    - Add the Checkpoint, EventSystem, and PortalBhopPlayer prefabs to the scene
- In Assets/ScriptableObjects, right click > Create > ScriptableObjects > level
    - Update the level info scriptableObject created in that folder, leave the `IsPortalLevel` unchecked, fill out the rest of the `Set in Editor` properties, if necessary
    - the `Level Build Index` is the `BuildIndex` from the Build Settings
- Design the level
- Go back to the ScriptableObject, and set the `Number of Checkpoints`
    - on each `CheckPoint`, be sure to set its `Level`, this is the checkpoint order, starting from 1
- Open Assets/ScriptableObjects/LevelData > increase the size of `Levels` by one, and drag in the new level you created into the last slot

# Portal levels
- Follow the steps above
- From Assets/Prefabs/Portal, add `PortalPair` to the scene
    - On the `PortalPair`, move `Portal1` and `Portal2` to their starting spots, be sure to set the `Wall Collider` on each portal's `Portal` Script. This is the wall the portal is touching
- On the PortalBhopPlayer instance
    - navigate to the `PortalPlacement` script, and drag in the `PortalPair` into the `Portals` slot.
    - navigate under the instance to PortalBhopPlayer/CameraHolder/PlayerCamera, and drag in each of the portals to the `Portals` slot
