# Best Practices for bspguy Scripts

Guidelines for writing efficient, maintainable, and safe AngelScript code in bspguy.

---

## Code Organization

### Use Descriptive Names

```angelscript
// Bad
void main() {
    Entity@ e = Map::getEntity(0);
    int c = Map::getEntityCount();
}

// Good
void main() {
    Entity@ worldspawn = Map::getEntity(0);
    int entityCount = Map::getEntityCount();
}
```

### Break Code into Functions

```angelscript
// Keep main() clean and readable
void main() {
    print("Starting entity cleanup...");
    
    int removed = removeUnusedEntities();
    int fixed = fixBrokenTargets();
    
    Map::refresh();
    print("Cleanup complete: " + Convert::toString(removed) + " removed, " + 
          Convert::toString(fixed) + " fixed");
}

int removeUnusedEntities() {
    // Implementation...
    return 0;
}

int fixBrokenTargets() {
    // Implementation...
    return 0;
}
```

### Comment Your Code

```angelscript
// Aligns all selected entities to a grid
// Grid size can be configured below
void main() {
    float gridSize = 16.0;  // Units per grid cell
    
    array<Entity@>@ selected = Editor::getSelectedEntities();
    
    // Process each selected entity
    for (uint i = 0; i < selected.length(); i++) {
        Entity@ ent = selected[i];
        Vec3 pos = ent.getOrigin();
        
        // Snap each axis to nearest grid point
        pos.x = Math::round(pos.x / gridSize) * gridSize;
        pos.y = Math::round(pos.y / gridSize) * gridSize;
        pos.z = Math::round(pos.z / gridSize) * gridSize;
        
        ent.setOriginVec(pos);
    }
    
    Map::refresh();
}
```

---

## Performance

### Cache Entity Count

```angelscript
// Bad: getEntityCount() called every iteration
for (int i = 0; i < Map::getEntityCount(); i++) {
    // ...
}

// Good: Cache the count
int count = Map::getEntityCount();
for (int i = 0; i < count; i++) {
    // ...
}
```

### Collect Then Process

When deleting or significantly modifying entities, collect first:

```angelscript
// Collect indices to delete
array<int> toDelete;
int count = Map::getEntityCount();

for (int i = 0; i < count; i++) {
    Entity@ ent = Map::getEntity(i);
    if (ent !is null && shouldDelete(ent)) {
        toDelete.insertLast(i);
    }
}

// Delete in reverse order (preserves earlier indices)
for (int i = int(toDelete.length()) - 1; i >= 0; i--) {
    Map::deleteEntity(toDelete[i]);
}
```

### Minimize refresh() Calls

```angelscript
// Bad: Refreshing after each modification
for (int i = 0; i < 100; i++) {
    Entity@ ent = Map::getEntity(i);
    ent.setOrigin(0, 0, float(i) * 10);
    Map::refresh();  // Don't do this!
}

// Good: Refresh once at the end
for (int i = 0; i < 100; i++) {
    Entity@ ent = Map::getEntity(i);
    ent.setOrigin(0, 0, float(i) * 10);
}
Map::refresh();  // Single refresh
```

---

## Safety

### Always Check for Null

```angelscript
Entity@ ent = Map::getEntity(someIndex);
if (ent is null) {
    printError("Entity not found!");
    return;
}

// Safe to use ent here
```

### Validate Indices

```angelscript
void processEntity(int index) {
    if (index < 0 || index >= Map::getEntityCount()) {
        printError("Invalid entity index: " + Convert::toString(index));
        return;
    }
    
    Entity@ ent = Map::getEntity(index);
    // ...
}
```

### Protect Worldspawn

```angelscript
// Never delete worldspawn (index 0)
void deleteEntities(array<int>& indices) {
    for (uint i = 0; i < indices.length(); i++) {
        if (indices[i] == 0) {
            printWarning("Cannot delete worldspawn!");
            continue;
        }
        Map::deleteEntity(indices[i]);
    }
}
```

### Use Batch Mode for Multiple Creations

```angelscript
// Allows single undo for all created entities
Editor::beginBatch();

for (int i = 0; i < 50; i++) {
    Entity@ ent = Map::createEntity("light");
    ent.setOrigin(float(i) * 32, 0, 0);
}

Editor::endBatch();
```

---

## Error Handling

### Provide Feedback

```angelscript
void main() {
    array<Entity@>@ selected = Editor::getSelectedEntities();
    
    if (selected.length() == 0) {
        printWarning("Please select at least one entity!");
        return;
    }
    
    if (selected.length() > 100) {
        printWarning("Processing " + Convert::toString(selected.length()) + 
                    " entities, this may take a moment...");
    }
    
    // Process...
    
    print("Successfully processed " + Convert::toString(selected.length()) + " entities");
}
```

### Validate Input

```angelscript
void setAllLightBrightness(int brightness) {
    // Validate input
    if (brightness < 0 || brightness > 9999) {
        printError("Brightness must be between 0 and 9999");
        return;
    }
    
    // Process...
}
```

### Handle Missing Keys

```angelscript
string getEntityHealth(Entity@ ent) {
    if (!ent.hasKey("health")) {
        return "0";  // Default value
    }
    return ent.getKeyvalue("health");
}
```

---

## Common Patterns

### Iterator Pattern

```angelscript
// Process all entities of a type
void forEachLight(/* callback would go here */) {
    int count = Map::getEntityCount();
    for (int i = 0; i < count; i++) {
        Entity@ ent = Map::getEntity(i);
        if (ent !is null && ent.getClassname() == "light") {
            // Process light
        }
    }
}
```

### Configuration at Top

```angelscript
// Configuration - easy to modify
const float GRID_SIZE = 16.0;
const string TARGET_CLASS = "light";
const bool VERBOSE_OUTPUT = true;

void main() {
    // Use configuration constants...
    if (VERBOSE_OUTPUT) {
        print("Processing " + TARGET_CLASS + " entities...");
    }
}
```

### Progress Reporting

```angelscript
void main() {
    int count = Map::getEntityCount();
    int processed = 0;
    
    for (int i = 0; i < count; i++) {
        Entity@ ent = Map::getEntity(i);
        if (ent !is null) {
            // Process...
            processed++;
            
            // Report every 100 entities
            if (processed % 100 == 0) {
                print("Processed " + Convert::toString(processed) + "/" + 
                      Convert::toString(count) + "...");
            }
        }
    }
    
    print("Done! Processed " + Convert::toString(processed) + " entities");
}
```

---

## Debugging Tips

### Print Debug Information

```angelscript
void debugEntity(Entity@ ent) {
    if (ent is null) {
        print("DEBUG: Entity is null");
        return;
    }
    
    print("DEBUG: Entity " + Convert::toString(ent.getIndex()));
    print("  Class: " + ent.getClassname());
    print("  Name: " + ent.getTargetname());
    print("  Origin: " + ent.getOrigin().toString());
    print("  Keys: " + Convert::toString(ent.getKeyCount()));
}
```

### Step-by-Step Execution

```angelscript
void main() {
    print("Step 1: Loading entities...");
    int count = Map::getEntityCount();
    print("  Found " + Convert::toString(count) + " entities");
    
    print("Step 2: Finding targets...");
    Entity@ target = Map::findByTargetname("my_target");
    if (target is null) {
        printError("  Target not found! Aborting.");
        return;
    }
    print("  Found target at " + target.getOrigin().toString());
    
    print("Step 3: Processing...");
    // ...
    
    print("Done!");
}
```

### Use printWarning and printError

```angelscript
// Warnings for non-critical issues
printWarning("Entity has no targetname, using default");

// Errors for critical failures
printError("Failed to create entity!");
```

---

## File Organization

### Script Naming

Use descriptive names:
- `create_light_grid.as` - Creates a grid of lights
- `fix_broken_targets.as` - Repairs broken target references
- `select_all_monsters.as` - Selects all monster entities

### Folder Structure

Organize scripts by category:
```
scripts/
├── entities/
│   ├── create_grid.as
│   └── delete_unused.as
├── lights/
│   ├── adjust_brightness.as
│   └── set_color.as
├── selection/
│   ├── select_by_class.as
│   └── invert_selection.as
└── utilities/
    ├── export_list.as
    └── debug_selected.as
```

---

## Version Control Tips

### Header Comments

```angelscript
/*
 * Script: Fix Broken Targets
 * Author: Your Name
 * Version: 1.0
 * Date: 2025-01-06
 * 
 * Description:
 *   Finds and reports entities with broken target references.
 *   Optionally removes the broken target keyvalues.
 */

void main() {
    // ...
}
```

### Changelog

```angelscript
/*
 * Changelog:
 * v1.2 - Added support for killtarget
 * v1.1 - Fixed issue with empty targetnames
 * v1.0 - Initial release
 */
```
