## What is integrated with Bolt?
All game logic uses cases supported via code are supported with Bolt. This means sending/receiving input, single/multiple selects/deselects, group selection manipulations.

## How to integrate
1. **Backup your project**. I've had situations were bolt fails to deserialize something and my entire graph is lost.
2. Download and install Bolt.
3. Download and install Universal Pointer
4. Go to the folder titled "Integrations" under the "Universal Pointer" folder and unpack the "Bolt integrations package". If things are executed correctly, you should have a folder called "Bolt" under "Integrations" that has a "Scripts", "Scene", and "Macros" folder.
5. Open the example scene provided under the bolt integration folder.
6. Rebuild Bolt units by going to 'Tools->Bolt->Build Unit Options'.
7. Add a flow machine to a Game Object and create a new macro
8. Add a unit to expose the "SelectionSystem". The example scene macro uses "GameObject.FindObjectOfType", connected to an exposed literal unit.
9. Add a Unit of type "On Unity Event With Params".
10. Connect the "SelectionSystem" "FinishSelectingMultipleGameObjectsEventHandler" event to the "On Unity Event With Params" unit.
11. Add a unit of type "UniversalPointerSelectionEvent" and connect it to the previously created unity event
12. Connect the output of the selection event to a forloop.
13. Connect the forloop to a debug message.