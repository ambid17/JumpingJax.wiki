# Non-portal levels
- Create a new scene
- Remove the MainCamera from the scene
- Go to Assets/Prefab/PerLevelNecessities
    - Add the Checkpoint, EventSystem, and PortalBhopPlayer prefabs to the scene
- In Assets/ScriptableObjects, right click > Create > ScriptableObjects > level
    - Update the level info scriptableObject created in that folder, leave the `IsPortalLevel` unchecked, fill out the rest of the `Set in Editor` properties, if necessary
- Design the level
- Go back to the ScriptableObject, and set the `Number of Checkpoints`
- Open Assets/ScriptableObjects/LevelData > increase the size of `Levels` by one, and drag in the new level you created into the last slot

# Portal levels
- Follow the steps above
- From Assets/Prefabs/Portal, add `PortalPair` to the scene
    - On the `PortalPair`, move `Portal1` and `Portal2` to their starting spots, be sure to set the `Wall Collider` on each portal's `Portal` Script. This is the wall the portal is touching
- On the PortalBhopPlayer instance
    - navigate to the `PortalPlacement` script, and drag in the `PortalPair` into the `Portals` slot.
    - navigate under the instance to PortalBhopPlayer/CameraHolder/PlayerCamera, and drag in each of the portals to the `Portals` slot
