## Groups

Groups are organized with a key and a set of game objects.

The definition looks like this:

```
private Dictionary<string, HashSet<GameObject>> selectedGameObjectsGroups = new Dictionary<string, HashSet<GameObject>>();
```

Groups can work with the selection system or independently.

## Selection System integration

Inside the SelectionSystem.cs script, use these 2 methods `StoreSelectionInGroup` and `SelectGroup` to store/retrieve groups that were previously selected.

```
StoreSelectionInGroup(string groupName)
```

```
SelectGroup(string groupName)
```

## Your own logic

If you prefer to not use the selection system to store/retrieve groups, then call the `SelectionGroups` directly.

```
void AddToGroup(string groupName, List<GameObject> gameObjects)
```

```
void AddToGroup(string groupName, GameObject localGameObject)
```

```
List<GameObject> GetGroup(string groupName)
```

```
void RemoveGroup(string groupName)
```