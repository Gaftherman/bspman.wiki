# Example Scripts

A collection of practical example scripts demonstrating bspguy's scripting capabilities.

---

## Table of Contents

- [Map Information](#map-information)
- [Entity Manipulation](#entity-manipulation)
- [Light Editing](#light-editing)
- [Entity Generation](#entity-generation)
- [Selection Tools](#selection-tools)
- [Search and Replace](#search-and-replace)
- [Utility Scripts](#utility-scripts)

---

## Map Information

### List All Entities

```angelscript
// Lists all entities in the map with their classnames
void main() {
    int count = Map::getEntityCount();
    print("=== Map: " + Map::getName() + " ===");
    print("Total entities: " + Convert::toString(count));
    print("");
    
    for (int i = 0; i < count; i++) {
        Entity@ ent = Map::getEntity(i);
        if (ent !is null) {
            string name = ent.getTargetname();
            string info = "[" + Convert::toString(i) + "] " + ent.getClassname();
            if (name != "") {
                info += " (" + name + ")";
            }
            print(info);
        }
    }
}
```

### Count Entities by Class

```angelscript
// Counts entities grouped by classname
void main() {
    dictionary classCounts;
    int count = Map::getEntityCount();
    
    for (int i = 0; i < count; i++) {
        Entity@ ent = Map::getEntity(i);
        if (ent !is null) {
            string cls = ent.getClassname();
            if (classCounts.exists(cls)) {
                int val = 0;
                classCounts.get(cls, val);
                classCounts.set(cls, val + 1);
            } else {
                classCounts.set(cls, 1);
            }
        }
    }
    
    print("=== Entity Class Summary ===");
    array<string> keys = classCounts.getKeys();
    for (uint i = 0; i < keys.length(); i++) {
        int val = 0;
        classCounts.get(keys[i], val);
        print(keys[i] + ": " + Convert::toString(val));
    }
}
```

### Find Entities Without Targetname

```angelscript
// Lists point entities that have no targetname
void main() {
    print("=== Unnamed Point Entities ===");
    int found = 0;
    
    for (int i = 0; i < Map::getEntityCount(); i++) {
        Entity@ ent = Map::getEntity(i);
        if (ent !is null) {
            // Skip worldspawn and brush entities
            if (i == 0 || ent.isBspModel()) continue;
            
            if (ent.getTargetname() == "") {
                print("[" + Convert::toString(i) + "] " + ent.getClassname() + 
                      " at " + ent.getOrigin().toString());
                found++;
            }
        }
    }
    
    print("Found " + Convert::toString(found) + " unnamed entities");
}
```

---

## Entity Manipulation

### Move Selected Entities

```angelscript
// Move all selected entities by a specified offset
void main() {
    Vec3 offset = Vec3(0, 0, 64);  // Move up 64 units
    
    array<Entity@>@ selected = Editor::getSelectedEntities();
    if (selected.length() == 0) {
        printWarning("No entities selected!");
        return;
    }
    
    for (uint i = 0; i < selected.length(); i++) {
        Entity@ ent = selected[i];
        Vec3 pos = ent.getOrigin();
        ent.setOriginVec(pos + offset);
    }
    
    Map::refresh();
    print("Moved " + Convert::toString(selected.length()) + " entities by " + offset.toString());
}
```

### Align Entities to Grid

```angelscript
// Snap selected entities to a 16-unit grid
void main() {
    float gridSize = 16.0;
    
    array<Entity@>@ selected = Editor::getSelectedEntities();
    if (selected.length() == 0) {
        printWarning("No entities selected!");
        return;
    }
    
    for (uint i = 0; i < selected.length(); i++) {
        Entity@ ent = selected[i];
        Vec3 pos = ent.getOrigin();
        
        // Snap to grid
        pos.x = Math::round(pos.x / gridSize) * gridSize;
        pos.y = Math::round(pos.y / gridSize) * gridSize;
        pos.z = Math::round(pos.z / gridSize) * gridSize;
        
        ent.setOriginVec(pos);
    }
    
    Map::refresh();
    print("Aligned " + Convert::toString(selected.length()) + " entities to " + 
          Convert::toString(int(gridSize)) + "-unit grid");
}
```

### Copy Entity Properties

```angelscript
// Copy all keyvalues from first selected entity to others
void main() {
    array<Entity@>@ selected = Editor::getSelectedEntities();
    
    if (selected.length() < 2) {
        printError("Select at least 2 entities (source + targets)");
        return;
    }
    
    Entity@ source = selected[0];
    print("Source entity: " + source.getClassname() + " (" + source.getTargetname() + ")");
    
    // Keys to skip copying
    array<string> skipKeys = {"classname", "origin", "angles", "model", "targetname"};
    
    for (uint i = 1; i < selected.length(); i++) {
        Entity@ target = selected[i];
        
        // Copy each keyvalue
        for (int k = 0; k < source.getKeyCount(); k++) {
            string key = source.getKeyAt(k);
            
            // Check if we should skip this key
            bool skip = false;
            for (uint s = 0; s < skipKeys.length(); s++) {
                if (key == skipKeys[s]) {
                    skip = true;
                    break;
                }
            }
            
            if (!skip) {
                target.setKeyvalue(key, source.getValueAt(k));
            }
        }
    }
    
    Map::refresh();
    print("Copied properties to " + Convert::toString(selected.length() - 1) + " entities");
}
```

---

## Light Editing

### Adjust All Light Brightness

```angelscript
// Multiply brightness of all light entities
void main() {
    float multiplier = 1.5;  // 150% brightness
    int modified = 0;
    
    for (int i = 0; i < Map::getEntityCount(); i++) {
        Entity@ ent = Map::getEntity(i);
        if (ent !is null && ent.getClassname() == "light") {
            string lightVal = ent.getKeyvalue("_light");
            if (lightVal != "") {
                // Parse "R G B Brightness" format
                array<string> parts = lightVal.split(" ");
                if (parts.length() >= 4) {
                    int brightness = Convert::toInt(parts[3]);
                    brightness = int(float(brightness) * multiplier);
                    brightness = int(Math::clamp(float(brightness), 0, 9999));
                    
                    string newVal = parts[0] + " " + parts[1] + " " + parts[2] + " " + 
                                   Convert::toString(brightness);
                    ent.setKeyvalue("_light", newVal);
                    modified++;
                }
            }
        }
    }
    
    Map::refresh();
    print("Modified " + Convert::toString(modified) + " lights (x" + 
          Convert::toString(multiplier) + " brightness)");
}
```

### Set Light Color

```angelscript
// Set all lights to a warm color
void main() {
    RGB warmColor = RGB(255, 220, 180);  // Warm white
    int modified = 0;
    
    for (int i = 0; i < Map::getEntityCount(); i++) {
        Entity@ ent = Map::getEntity(i);
        if (ent !is null && ent.getClassname() == "light") {
            // Preserve existing brightness
            string lightVal = ent.getKeyvalue("_light");
            int brightness = 200;  // Default
            
            if (lightVal != "") {
                array<string> parts = lightVal.split(" ");
                if (parts.length() >= 4) {
                    brightness = Convert::toInt(parts[3]);
                }
            }
            
            string newVal = Convert::toString(warmColor.r) + " " + 
                           Convert::toString(warmColor.g) + " " + 
                           Convert::toString(warmColor.b) + " " + 
                           Convert::toString(brightness);
            ent.setKeyvalue("_light", newVal);
            modified++;
        }
    }
    
    Map::refresh();
    print("Set " + Convert::toString(modified) + " lights to warm color");
}
```

### Create Light at Camera

```angelscript
// Create a light entity at camera position
void main() {
    Vec3 pos = Camera::getPos();
    
    Entity@ light = Map::createEntity("light");
    light.setOriginVec(pos);
    light.setKeyvalue("_light", "255 255 255 300");
    light.setKeyvalue("style", "0");
    
    Map::refresh();
    print("Created light at " + pos.toString());
}
```

---

## Entity Generation

### Create Entity Grid

```angelscript
// Create a grid of entities
void main() {
    string entityClass = "light";
    int gridX = 4;
    int gridY = 4;
    float spacing = 256.0;
    
    Vec3 startPos = Camera::getPos() + Camera::getForward() * 200;
    
    Editor::beginBatch();
    
    for (int x = 0; x < gridX; x++) {
        for (int y = 0; y < gridY; y++) {
            Vec3 pos = startPos + Vec3(float(x) * spacing, float(y) * spacing, 0);
            
            Entity@ ent = Map::createEntity(entityClass);
            ent.setOriginVec(pos);
            
            if (entityClass == "light") {
                ent.setKeyvalue("_light", "255 255 255 200");
            }
        }
    }
    
    Editor::endBatch();
    Map::refresh();
    
    int total = gridX * gridY;
    print("Created " + Convert::toString(total) + " " + entityClass + " entities");
}
```

### Create Circle of Entities

```angelscript
// Create entities in a circle around camera
void main() {
    int count = 8;
    float radius = 256.0;
    string entityClass = "light";
    
    Vec3 center = Camera::getPos() + Camera::getForward() * 300;
    
    Editor::beginBatch();
    
    for (int i = 0; i < count; i++) {
        float angle = (float(i) / float(count)) * 2.0 * 3.14159;
        
        Vec3 offset = Vec3(cos(angle) * radius, sin(angle) * radius, 0);
        Vec3 pos = center + offset;
        
        Entity@ ent = Map::createEntity(entityClass);
        ent.setOriginVec(pos);
        ent.setKeyvalue("targetname", "circle_" + Convert::toString(i));
        
        if (entityClass == "light") {
            // Cycle through colors
            RGB color;
            color.r = int(128 + 127 * cos(angle));
            color.g = int(128 + 127 * cos(angle + 2.09));
            color.b = int(128 + 127 * cos(angle + 4.18));
            ent.setKeyvalue("_light", color.toLightString());
        }
    }
    
    Editor::endBatch();
    Map::refresh();
    
    print("Created circle of " + Convert::toString(count) + " entities");
}
```

### Create Path of Entities

```angelscript
// Create path_corner entities in a line
void main() {
    int nodeCount = 10;
    float nodeSpacing = 128.0;
    string pathName = "patrol_path";
    
    Vec3 startPos = Camera::getPos() + Camera::getForward() * 100;
    Vec3 direction = Camera::getForward();
    
    Editor::beginBatch();
    
    for (int i = 0; i < nodeCount; i++) {
        Vec3 pos = startPos + direction * (float(i) * nodeSpacing);
        
        Entity@ node = Map::createEntity("path_corner");
        node.setOriginVec(pos);
        node.setKeyvalue("targetname", pathName + "_" + Convert::toString(i));
        
        // Link to next node
        if (i < nodeCount - 1) {
            node.setKeyvalue("target", pathName + "_" + Convert::toString(i + 1));
        }
    }
    
    Editor::endBatch();
    Map::refresh();
    
    print("Created path with " + Convert::toString(nodeCount) + " nodes");
}
```

---

## Selection Tools

### Select All by Classname

```angelscript
// Select all entities of a specific class
void main() {
    string targetClass = "monster_zombie";  // Change this
    
    Editor::deselectAll();
    int selected = 0;
    
    for (int i = 0; i < Map::getEntityCount(); i++) {
        Entity@ ent = Map::getEntity(i);
        if (ent !is null && ent.getClassname() == targetClass) {
            Editor::selectEntity(i);
            selected++;
        }
    }
    
    print("Selected " + Convert::toString(selected) + " " + targetClass + " entities");
}
```

### Select Nearby Entities

```angelscript
// Select all entities within radius of camera
void main() {
    float radius = 512.0;
    Vec3 center = Camera::getPos();
    
    Editor::deselectAll();
    int selected = 0;
    
    for (int i = 1; i < Map::getEntityCount(); i++) {  // Skip worldspawn
        Entity@ ent = Map::getEntity(i);
        if (ent !is null) {
            float dist = ent.distanceToPoint(center);
            if (dist <= radius) {
                Editor::selectEntity(i);
                selected++;
            }
        }
    }
    
    print("Selected " + Convert::toString(selected) + " entities within " + 
          Convert::toString(int(radius)) + " units");
}
```

### Invert Selection

```angelscript
// Invert the current entity selection
void main() {
    array<bool> wasSelected;
    int count = Map::getEntityCount();
    
    // Record current selection
    for (int i = 0; i < count; i++) {
        wasSelected.insertLast(Editor::isSelected(i));
    }
    
    // Invert
    Editor::deselectAll();
    int newSelected = 0;
    
    for (int i = 1; i < count; i++) {  // Skip worldspawn
        if (!wasSelected[i]) {
            Editor::selectEntity(i);
            newSelected++;
        }
    }
    
    print("Selection inverted: " + Convert::toString(newSelected) + " entities now selected");
}
```

---

## Search and Replace

### Replace Keyvalue

```angelscript
// Replace a keyvalue in all entities that have it
void main() {
    string keyName = "renderamt";
    string oldValue = "255";
    string newValue = "200";
    int replaced = 0;
    
    for (int i = 0; i < Map::getEntityCount(); i++) {
        Entity@ ent = Map::getEntity(i);
        if (ent !is null && ent.hasKey(keyName)) {
            if (ent.getKeyvalue(keyName) == oldValue) {
                ent.setKeyvalue(keyName, newValue);
                replaced++;
            }
        }
    }
    
    Map::refresh();
    print("Replaced " + Convert::toString(replaced) + " occurrences of " + 
          keyName + "=" + oldValue);
}
```

### Rename Targetnames

```angelscript
// Add prefix to all targetnames
void main() {
    string prefix = "area1_";
    int renamed = 0;
    
    for (int i = 0; i < Map::getEntityCount(); i++) {
        Entity@ ent = Map::getEntity(i);
        if (ent !is null) {
            string name = ent.getTargetname();
            if (name != "" && name.findFirst(prefix) != 0) {
                ent.setKeyvalue("targetname", prefix + name);
                renamed++;
                
                // Also update target references
                string target = ent.getKeyvalue("target");
                if (target != "") {
                    ent.setKeyvalue("target", prefix + target);
                }
            }
        }
    }
    
    Map::refresh();
    print("Renamed " + Convert::toString(renamed) + " entities with prefix: " + prefix);
}
```

### Find Broken Triggers

```angelscript
// Find trigger entities with invalid targets
void main() {
    print("=== Checking Trigger Targets ===");
    int broken = 0;
    
    // Build list of all targetnames
    dictionary targetnames;
    for (int i = 0; i < Map::getEntityCount(); i++) {
        Entity@ ent = Map::getEntity(i);
        if (ent !is null) {
            string name = ent.getTargetname();
            if (name != "") {
                targetnames.set(name, true);
            }
        }
    }
    
    // Check all targets
    for (int i = 0; i < Map::getEntityCount(); i++) {
        Entity@ ent = Map::getEntity(i);
        if (ent !is null) {
            string target = ent.getKeyvalue("target");
            if (target != "" && !targetnames.exists(target)) {
                print("[" + Convert::toString(i) + "] " + ent.getClassname() + 
                      " targets missing: " + target);
                broken++;
            }
        }
    }
    
    if (broken == 0) {
        print("All targets are valid!");
    } else {
        printWarning("Found " + Convert::toString(broken) + " broken target references");
    }
}
```

---

## Utility Scripts

### Export Entity List

```angelscript
// Print entity list in a format suitable for documentation
void main() {
    print("| Index | Classname | Targetname | Origin |");
    print("|-------|-----------|------------|--------|");
    
    for (int i = 0; i < Map::getEntityCount(); i++) {
        Entity@ ent = Map::getEntity(i);
        if (ent !is null) {
            string name = ent.getTargetname();
            if (name == "") name = "-";
            
            Vec3 pos = ent.getOrigin();
            string posStr = Convert::toString(int(pos.x)) + ", " + 
                           Convert::toString(int(pos.y)) + ", " + 
                           Convert::toString(int(pos.z));
            
            print("| " + Convert::toString(i) + " | " + ent.getClassname() + 
                  " | " + name + " | " + posStr + " |");
        }
    }
}
```

### Calculate Map Bounds

```angelscript
// Find the bounding box of all point entities
void main() {
    Vec3 minBounds = Vec3(999999, 999999, 999999);
    Vec3 maxBounds = Vec3(-999999, -999999, -999999);
    int counted = 0;
    
    for (int i = 1; i < Map::getEntityCount(); i++) {
        Entity@ ent = Map::getEntity(i);
        if (ent !is null && !ent.isBspModel()) {
            Vec3 pos = ent.getOrigin();
            
            minBounds.x = Math::min(minBounds.x, pos.x);
            minBounds.y = Math::min(minBounds.y, pos.y);
            minBounds.z = Math::min(minBounds.z, pos.z);
            
            maxBounds.x = Math::max(maxBounds.x, pos.x);
            maxBounds.y = Math::max(maxBounds.y, pos.y);
            maxBounds.z = Math::max(maxBounds.z, pos.z);
            
            counted++;
        }
    }
    
    if (counted > 0) {
        print("=== Entity Bounds ===");
        print("Min: " + minBounds.toString());
        print("Max: " + maxBounds.toString());
        
        Vec3 size = maxBounds - minBounds;
        print("Size: " + size.toString());
        
        Vec3 center = minBounds.lerp(maxBounds, 0.5);
        print("Center: " + center.toString());
    } else {
        print("No point entities found");
    }
}
```

### Debug Selected Entity

```angelscript
// Print all information about selected entity
void main() {
    array<Entity@>@ selected = Editor::getSelectedEntities();
    
    if (selected.length() == 0) {
        printWarning("No entity selected!");
        return;
    }
    
    Entity@ ent = selected[0];
    
    print("=== Entity Debug Info ===");
    print("Index: " + Convert::toString(ent.getIndex()));
    print("Classname: " + ent.getClassname());
    print("Targetname: " + ent.getTargetname());
    print("Origin: " + ent.getOrigin().toString());
    print("Angles: " + ent.getAngles().toString());
    print("Is BSP Model: " + (ent.isBspModel() ? "Yes" : "No"));
    if (ent.isBspModel()) {
        print("Model Index: " + Convert::toString(ent.getBspModelIdx()));
    }
    print("");
    print("=== All Keyvalues ===");
    
    for (int i = 0; i < ent.getKeyCount(); i++) {
        print("  " + ent.getKeyAt(i) + " = \"" + ent.getValueAt(i) + "\"");
    }
}
```
