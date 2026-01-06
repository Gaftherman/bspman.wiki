# Getting Started with bspguy Scripts

This guide will help you set up and write your first bspguy script.

## Prerequisites

- bspguy with AngelScript support
- A text editor (VS Code recommended)
- Basic programming knowledge

## Script Location

bspguy looks for scripts in your Documents folder:

| Platform | Path |
|----------|------|
| Windows | `C:\Users\<YourName>\Documents\bspguy\scripts\` |
| Linux | `~/Documents/bspguy/scripts/` |

The folder is created automatically when bspguy starts.

**Tip:** Use **Edit → Scripts → Open Scripts Folder** to quickly navigate there.

## Creating Your First Script

### Step 1: Create a New File

Create a file named `hello_world.as` in your scripts folder:

```angelscript
void main() {
    print("Hello from bspguy script!");
    print("Map loaded: " + Map::getName());
}
```

### Step 2: Run the Script

1. Open a map in bspguy
2. Go to **Edit → Scripts → Run Script...**
3. Select `hello_world.as`
4. Check the console for output

## Understanding the Script Structure

### Entry Points

bspguy looks for one of these functions (in order):
1. `void main()` - Primary entry point
2. `void run()` - Alternative
3. `void execute()` - Alternative

```angelscript
// Any of these work:
void main() { }
void run() { }
void execute() { }
```

### AngelScript Basics

AngelScript is similar to C++ with some differences:

```angelscript
// Variables
int count = 10;
float speed = 3.5f;
string name = "player";
bool active = true;

// Arrays
array<int> numbers = {1, 2, 3, 4, 5};
array<string> names;
names.insertLast("item1");

// Loops
for (int i = 0; i < 10; i++) {
    print(Convert::toString(i));
}

// Conditionals
if (count > 5) {
    print("High count");
} else {
    print("Low count");
}

// Handle types (reference counting)
Entity@ ent = Map::getEntity(0);  // @ means handle
if (ent !is null) {              // Use 'is' for null checks
    print(ent.getClassname());
}
```

### Important: Handle Types (@)

Entity objects use **handles** (similar to pointers). Always use `@` and check for null:

```angelscript
// Correct: Use @ for entity handles
Entity@ ent = Map::getEntity(0);

// Correct: Check for null with 'is' or '!is'
if (ent !is null) {
    // Safe to use
}

// Incorrect: Don't use == for null comparison
if (ent == null) { }  // Wrong!
```

## Core Concepts

### Working with Entities

```angelscript
void main() {
    // Get entity count
    int total = Map::getEntityCount();
    
    // Iterate all entities
    for (int i = 0; i < total; i++) {
        Entity@ ent = Map::getEntity(i);
        if (ent !is null) {
            // Access classname
            string cls = ent.getClassname();
            
            // Check specific type
            if (cls == "light") {
                // Read keyvalue
                string brightness = ent.getKeyvalue("_light");
                print("Light: " + brightness);
            }
        }
    }
}
```

### Finding Specific Entities

```angelscript
void main() {
    // Find by targetname
    Entity@ door = Map::findByTargetname("main_door");
    if (door !is null) {
        print("Found door!");
    }
    
    // Find by classname (returns first match)
    Entity@ spawn = Map::findByClassname("info_player_start");
    if (spawn !is null) {
        Vec3 pos = spawn.getOrigin();
        print("Spawn at: " + pos.toString());
    }
}
```

### Creating Entities

```angelscript
void main() {
    // Create a new light entity
    Entity@ light = Map::createEntity("light");
    
    // Set position
    light.setOrigin(0, 128, 64);
    
    // Set keyvalues
    light.setKeyvalue("_light", "255 255 200 300");
    light.setKeyvalue("style", "0");
    
    // Refresh to see changes
    Map::refresh();
    
    print("Created light at origin!");
}
```

### Modifying Existing Entities

```angelscript
void main() {
    // Double the brightness of all lights
    int count = Map::getEntityCount();
    int modified = 0;
    
    for (int i = 0; i < count; i++) {
        Entity@ ent = Map::getEntity(i);
        if (ent !is null && ent.getClassname() == "light") {
            // Get current light value
            string lightVal = ent.getKeyvalue("_light");
            // Parse and modify... (simplified example)
            ent.setKeyvalue("_light", "255 255 255 400");
            modified++;
        }
    }
    
    Map::refresh();
    print("Modified " + Convert::toString(modified) + " lights");
}
```

### Working with Vectors

```angelscript
void main() {
    // Create vectors
    Vec3 pos1 = Vec3(100, 200, 50);
    Vec3 pos2 = Vec3(300, 200, 50);
    
    // Vector math
    Vec3 direction = pos2 - pos1;
    float dist = direction.length();
    Vec3 normalized = direction.normalized();
    
    print("Distance: " + Convert::toString(dist));
    
    // Midpoint
    Vec3 mid = pos1.lerp(pos2, 0.5);
    
    // Use with camera
    Vec3 camPos = Camera::getPos();
    Vec3 forward = Camera::getForward();
    Vec3 inFront = camPos + forward * 100;  // 100 units ahead
}
```

### Batch Operations for Undo

When creating multiple entities, use batch mode to group them:

```angelscript
void main() {
    Editor::beginBatch();  // Start batch
    
    // Create 10 entities
    for (int i = 0; i < 10; i++) {
        Entity@ ent = Map::createEntity("info_target");
        ent.setOrigin(float(i) * 64, 0, 0);
        ent.setKeyvalue("targetname", "target_" + Convert::toString(i));
    }
    
    Editor::endBatch();  // End batch - creates single undo entry
    Map::refresh();
    
    print("Created 10 entities (Ctrl+Z to undo all)");
}
```

### Working with Selection

```angelscript
void main() {
    // Get selected entities
    array<Entity@>@ selected = Editor::getSelectedEntities();
    
    if (selected.length() == 0) {
        print("No entities selected!");
        return;
    }
    
    // Process each selected entity
    for (uint i = 0; i < selected.length(); i++) {
        Entity@ ent = selected[i];
        Vec3 pos = ent.getOrigin();
        pos.z += 64;  // Move up
        ent.setOriginVec(pos);
    }
    
    Map::refresh();
    print("Moved " + Convert::toString(selected.length()) + " entities up");
}
```

## Debugging Tips

### Print Everything

```angelscript
print("Step 1: Starting script");
print("Entity count: " + Convert::toString(Map::getEntityCount()));

Entity@ ent = Map::getEntity(1);
if (ent is null) {
    printError("Entity is null!");
    return;
}

print("Got entity: " + ent.getClassname());
```

### Use printWarning and printError

```angelscript
Entity@ target = Map::findByTargetname("my_target");
if (target is null) {
    printWarning("Target not found, creating new one");
    @target = Map::createEntity("info_target");
}
```

### Check Validity

```angelscript
Entity@ ent = Map::getEntity(someIndex);
if (ent is null || !ent.isValid()) {
    printError("Invalid entity reference!");
    return;
}
```

## Common Patterns

### Iterate Entities of Specific Class

```angelscript
void processAllLights() {
    int count = Map::getEntityCount();
    for (int i = 0; i < count; i++) {
        Entity@ ent = Map::getEntity(i);
        if (ent !is null && ent.getClassname() == "light") {
            // Process light...
        }
    }
}
```

### Create Entity at Camera

```angelscript
void createAtCamera() {
    Vec3 pos = Camera::getPos() + Camera::getForward() * 100;
    Entity@ ent = Map::createEntity("info_target");
    ent.setOriginVec(pos);
    Map::refresh();
}
```

### Safe Entity Deletion

```angelscript
void deleteEntitiesByClass(string classname) {
    // Collect indices first (deleting changes indices!)
    array<int> toDelete;
    
    for (int i = 0; i < Map::getEntityCount(); i++) {
        Entity@ ent = Map::getEntity(i);
        if (ent !is null && ent.getClassname() == classname) {
            toDelete.insertLast(i);
        }
    }
    
    // Delete in reverse order to preserve indices
    for (int i = int(toDelete.length()) - 1; i >= 0; i--) {
        Map::deleteEntity(toDelete[i]);
    }
    
    Map::refresh();
}
```

## Next Steps

- Read the [Getting Started](https://github.com/Gaftherman/bspguy-angelscript-implementation/wiki/Getting-Started) guide for setup instructions
- Explore the [API Reference](https://github.com/Gaftherman/bspguy-angelscript-implementation/wiki/API-Reference) for all available functions
- Check out [Example Scripts](https://github.com/Gaftherman/bspguy-angelscript-implementation/wiki/Example-Scripts) for practical examples
