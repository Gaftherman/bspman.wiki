# Best Practices

To keep your scripts running smoothly and avoid unexpected editor crashes, follow these golden rules.

## 1. Always check for `null`
When finding entities, the map might not have what you are looking for. Always check if an entity exists before modifying it.
```angelscript
// WRONG: Might crash if the map has no player starts!
Entity@ spawn = Map::findByClassname("info_player_start");
spawn.setOrigin(0, 0, 0); 

// CORRECT: Safe check
Entity@ spawn = Map::findByClassname("info_player_start");
if (spawn !is null) {
    spawn.setOrigin(0, 0, 0);
}
```

## 2. Use `Editor::beginBatch()` for multiple changes
If your script modifies 100 entities, you don't want the user to press `Ctrl+Z` 100 times to undo it. 

Always wrap multiple changes between `Editor::beginBatch()` and `Editor::endBatch()`. This groups all actions into a single History event.

## 3. Call `Map::refresh()` at the end
If you change an entity's position or color via a script, the 3D viewer won't update automatically. Always call `Map::refresh()` as the very last line of your script so the user can see the changes instantly.

## 4. Don't overcomplicate your searches
If you just need to find one entity by its targetname, don't loop through all entities. Use the built-in fast search:
```angelscript
// Fast and efficient
Entity@ door = Map::findByTargetname("bunker_door");
```