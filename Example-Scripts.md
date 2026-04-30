# Example Scripts

The best way to learn is by modifying existing code. Here are some practical examples you can copy and paste into your own `.as` files.

## 1. Map Information Summary
This script prints basic information about the current map.

```angelscript
void main() {
    print("--- Map Info ---");
    print("Name: " + Map::getName());
    print("Total Entities: " + Convert::toString(Map::getEntityCount()));
    
    // Get camera position
    Vec3 camPos = Camera::getPos();
    print("You are looking from: " + camPos.toString());
}
```

## 2. Mass Editing with LINQ (Change Light Colors)
Instead of writing complex loops, we use our built-in `Where` function to easily find and modify specific entities.
```angelscript
void main() {
    // Get all entities
    array<Entity@>@ allEnts = Map::getAllEntities();
    
    // Filter ONLY the lights
    array<Entity@>@ lights = allEnts.Where(function(e) { 
        return e.getClassname() == "light"; 
    });
    
    print("Found " + lights.length() + " lights. Turning them red...");
    
    // Begin a batch so we can undo this action easily in the editor
    Editor::beginBatch();
    for (uint i = 0; i < lights.length(); i++) {
        lights[i].setKeyvalue("_light", "255 0 0 200");
    }
    Editor::endBatch();
    
    // Update the 3D view
    Map::refresh();
}
```

## 3. Delete Specific Entities
Find all `info_player_deathmatch` entities and remove them.
```angelscript
void main() {
    array<Entity@>@ allEnts = Map::getAllEntities();
    
    array<Entity@>@ spawns = allEnts.Where(function(e) { 
        return e.getClassname() == "info_player_deathmatch"; 
    });
    
    Editor::beginBatch();
    for (uint i = 0; i < spawns.length(); i++) {
        Map::deleteEntity(spawns[i].getIndex());
    }
    Editor::endBatch();
    
    print("Deleted " + spawns.length() + " deathmatch spawns.");
    Map::refresh();
}
```