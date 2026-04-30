# API Reference

Welcome to the complete API reference for bspguy. This document lists all the functions, objects, and tools you can use in your AngelScript files to interact with the map and the editor.

---

## 🗺️ Map Operations (`Map::`)
These functions allow you to read, create, and delete elements in the currently loaded map.

| Returns | Function | Description |
| :--- | :--- | :--- |
| `string` | `Map::getName()` | Returns the filename of the current map. |
| `int` | `Map::getEntityCount()` | Returns the total number of entities in the map. |
| `Entity@` | `Map::getEntity(int index)` | Gets an entity by its ID (0 is always the `worldspawn`). |
| `Entity@` | `Map::findByTargetname(const string&in name)` | Finds the first entity with this exact targetname. |
| `Entity@` | `Map::findByClassname(const string&in name)` | Finds the first entity with this exact classname. |
| `Entity@` | `Map::createEntity(const string&in classname)` | Creates a new entity and adds it to the map. |
| `void` | `Map::deleteEntity(int index)` | Deletes an entity permanently. |
| `void` | `Map::refresh()` | **Important:** Updates the 3D viewer. Call this at the end of your script! |

---

## 🛠️ Editor & Selection (`Editor::`)
Use these functions to group changes (so the user can Undo them easily) and interact with selected objects.

| Returns | Function | Description |
| :--- | :--- | :--- |
| `void` | `Editor::beginBatch()` | Starts grouping actions. |
| `void` | `Editor::endBatch()` | Ends grouping actions. Creates a single Undo history step. |
| `Entity@[]@` | `Editor::getSelectedEntities()` | Returns an array of all entities the user has currently selected. |
| `int` | `Editor::getSelectedCount()` | Returns how many entities are selected. |
| `void` | `Editor::selectEntity(int index)` | Selects a specific entity in the editor. |
| `void` | `Editor::deselectEntity(int index)` | Deselects a specific entity. |
| `void` | `Editor::deselectAll()` | Clears the current selection. |
| `bool` | `Editor::isSelected(int index)` | Returns `true` if the entity is currently selected. |

---

## 🎥 Camera (`Camera::`)
Get the current position of the player's camera in the 3D viewport. Useful for spawning objects exactly where you are looking.

| Returns | Function | Description |
| :--- | :--- | :--- |
| `Vec3` | `Camera::getPos()` | Returns the (X, Y, Z) coordinates of the camera. |
| `Vec3` | `Camera::getAngles()` | Returns the Pitch, Yaw, and Roll of the camera. |
| `Vec3` | `Camera::getForward()` | Returns the direction the camera is facing as a normalized vector. |
| `float` | `Camera::getX()`, `getY()`, `getZ()` | Returns individual coordinates of the camera. |

---

## 📦 The `Entity` Object
When you get an entity using `Map::getEntity()`, you can use these methods to modify it.

*Example usage:* `ent.setOrigin(0, 0, 0);`

| Returns | Method | Description |
| :--- | :--- | :--- |
| `bool` | `isValid()` | Always check this! Returns true if the entity still exists. |
| `string` | `getClassname()` | Gets the entity class (e.g., `light`, `func_door`). |
| `string` | `getTargetname()` | Gets the targetname of the entity. |
| `string` | `getKeyvalue(const string&in key)` | Gets the value of a specific key (e.g., `model` or `renderamt`). |
| `void` | `setKeyvalue(const string&in key, const string&in val)`| Changes or adds a keyvalue. |
| `bool` | `hasKey(const string&in key)` | Returns `true` if the entity has this key. |
| `void` | `removeKeyvalue(const string&in key)` | Deletes a key from the entity. |
| `Vec3` | `getOrigin()` | Returns the position of the entity as a Vec3. |
| `void` | `setOriginVec(const Vec3&in vec)` | Moves the entity to a new Vec3 position. |
| `Vec3` | `getAngles()` | Returns the rotation of the entity. |
| `void` | `setAnglesVec(const Vec3&in vec)` | Changes the rotation of the entity. |
| `bool` | `isBspModel()` | Returns `true` if this entity is a brush/solid (like `func_wall`). |
| `float` | `distanceTo(const Entity&in other)` | Calculates the distance between this entity and another. |

---

## 📊 Arrays & LINQ (`array<T>`)
Arrays are lists of items (like a list of entities). bspguy includes **LINQ**, a powerful system to search through lists without writing complex loops.

| Returns | Method | Description |
| :--- | :--- | :--- |
| `uint` | `length()` | Returns the number of items in the list. |
| `void` | `insertLast(const T&in value)` | Adds a new item to the end of the list. |
| `void` | `removeAt(uint index)` | Removes an item at a specific position. |
| `array<T>@` | `Where(filter callback)` | Returns a **new list** containing only the items that match your rule. |
| `T&` | `First(filter callback)` | Returns the **first item** that matches your rule. |
| `int` | `Count(filter callback)` | Counts how many items match your rule. |
| `bool` | `Any(filter callback)` | Returns `true` if at least one item matches your rule. |

*LINQ Example:*
```angelscript
// Find all monsters
array<Entity@>@ monsters = allEnts.Where(function(e) { 
    return e.getClassname().findFirst("monster_") != -1; 
});