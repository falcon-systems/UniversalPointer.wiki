## Base Installation
1. In your Unity Editor, go to 'Tools->Universal Pointer->Setup Wizard'

<img src="https://raw.githubusercontent.com/wiki/falcon-systems/UniversalPointer/images/systems-setup-wizard-window.jpg" width="243px" height="62px"/>

2. Init 2D or Init 3D to install the 2D or 3D physics raycaster on the main camera.

3. Init required systems to install all the components and scripts required by the system.

After completing the previous steps, your scene should have the following components:
* Physics Raycaster on main camera
* GL Renderer on main camera
* Event System with input module
* Input Events
* Selection System
* Rectangular Bounds
* Selection Groups

## Start generating input events
1. In your Unity Editor, go to 'Tools->Universal Pointer->Selection Wizard'

<img src="https://raw.githubusercontent.com/wiki/falcon-systems/UniversalPointer/images/getting-started-selection-wizard.jpg" width="284px" height="132px"/>


2. Select any game objects in your scene.
* To make the game object generate a click/press event, click on 'Add click listener'.
* To make the game object generate drag events, click on 'Add drag listener'.
* Manually: the buttons are a shortcut to add the scripts "GameObjectClickEventHandler" and GameObjectDragEventHandler"; add these scripts to the game object to make it generate events.

## Listening for events
There are 3 different ways to listen to connect to an event: using the editor, via code, or using bolt's visual scripting interface.

### Editor
1. Select the game object with the script containing the events you want to listen to: 'InputEvents' or 'SelectionSystem'.

<img src="https://raw.githubusercontent.com/wiki/falcon-systems/UniversalPointer/images/getting-started-input-events.jpg" width="273px" height="473px"/>

2. Select the Unity Event you want to listen to.

3. Add a game object reference to the event and select the method or function to call from that game object.

Note: To be able to receive the event properties, the method must have 'UniversalPointerScreenEvent' as its input type.

<img src="https://raw.githubusercontent.com/wiki/falcon-systems/UniversalPointer/images/getting-started-dynamic.jpg" width="228px" height="293px"/>

The package includes example scenes, scripts and macros (for bolt).

### Code

Example to listen for events that happen when multiple game objects are being selected.

```
var selectionSystem = GameObject.FindObjectOfType<SelectionSystem>();

selectionSystem = GameObject.FindObjectOfType<SelectionSystem>();
                        selectionSystem.SelectedMultipleGameObjectsEventHandler.AddListener(selectEvent =>
                        {
                            selectEvent.GetSelectedGameObjects().ForEach(localGameObject =>
                            {
                                localGameObject.GetComponent<Renderer>().material.color = colorOn;
                            });
                        });
```
_Snippet taken from the script 'ToggleColorOnMultipleSelection'_

### Bolt Installation
Refer to the dedicated bolt section.