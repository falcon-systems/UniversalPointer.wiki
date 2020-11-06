## Input Unity Events - Located in the InputEvents script
### PointerBeginDragEventHandler
Gets called when the system registers the beginning of a drag event.

```
UnityPointerEvent PointerBeginDragEventHandler
```

### PointerDraggingEventHandler
Gets called when the system registers an ongoing drag event.

```
UnityPointerEvent PointerBeginDragEventHandler
```

### PointerEndDragEventHandler
Gets called when the system registers the end of a drag event.

```
UnityPointerEvent PointerDraggingEventHandler
```

### PointerClickedEventHandler
Gets called when the system registers a click event.

```
UnityPointerEvent PointerClickedEventHandler
```

## Selection Unity Events - Located in the SelectionSystem script
### SelectedGameObjectEventHandler
Gets called when the system registers a game object has been selected.

```
UnitySelectionEvent SelectedGameObjectEventHandler
```

### UnselectedGameObjectEventHandler
Gets called when the system registers a game object has been unselected.

```
UnitySelectionEvent UnselectedGameObjectEventHandler
```

### SelectedMultipleGameObjectsEventHandler
Gets called when 1 or more game objects have been selected.

```
UnitySelectionEvent SelectedMultipleGameObjectsEventHandler
```

### UnselectedMultipleGameObjectsEventHandler
Gets called when 1 or more game objects have been unselected.

```
UnitySelectionEvent UnselectedMultipleGameObjectsEventHandler
```

### FinishedSelectingMultipleGameObjectsEventHandler
Gets called after the selection process has finished and the resulting game objects have been selected.

```
UnitySelectionEvent FinishedSelectingMultipleGameObjectsEventHandler
```