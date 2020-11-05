## Creating input events using the package provided default event handlers.
1. In your Unity Editor, go to 'Tools->Universal Pointer->Selection Wizard'
2. Select any game objects in your scene.
3.1 To make the game object generate a click/press event, click on 'Make clickable'.
3.2 To make the game object generate drag events, click on 'Make draggable'.
3.3 Manually: the buttons are a shortcut to add the scripts "GameObjectClickEventHandler" and GameObjectDragEventHandler"; add these scripts to the game object to make it generate events.

## Listening to input events
There are 3 different ways to listen to connect to an input event: using the editor, via code, or using bolt's visual scripting interface.
### Editor
1. Select the 'Input Events' game object in the scene.

-exampleimagegoeshere-

2. Select the Unity Event you want to listen to.

-exampleimagegoeshere-

3. Add a game object reference to the event and select the method or function to call from that game object.
Note: To be able to receive the event properties, the method must have 'UniversalPointerScreenEvent' as its input type.

-exampleimagegoeshere-

### Code

Example to listen for events that happen when multiple game objects are being selected.

```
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

## Listening for selection events