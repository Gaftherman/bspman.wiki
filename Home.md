# AngelScript Scripting in bspguy

bspguy includes a powerful scripting system powered by [AngelScript](https://www.angelcode.com/angelscript/), allowing you to automate entity manipulation, perform batch operations, and create custom map editing workflows.

## Table of Contents

- [Getting Started](https://github.com/Gaftherman/bspguy-angelscript-implementation/wiki/Getting-Started)
- [API Reference](https://github.com/Gaftherman/bspguy-angelscript-implementation/wiki/API-Reference)
- [Example Scripts](https://github.com/Gaftherman/bspguy-angelscript-implementation/wiki/Example-Scripts)
- [Best Practices](https://github.com/Gaftherman/bspguy-angelscript-implementation/wiki/Best-Practices)

## Overview

The scripting system provides:

| Feature | Description |
|---------|-------------|
| **Entity Access** | Read and modify all entities in the loaded map |
| **Entity Creation** | Create new entities with full keyvalue support |
| **Vector Math** | Built-in `Vec3` type for spatial calculations |
| **Color Support** | `RGB` type for light colors and rendercolor |
| **Camera Access** | Get current editor camera position and angles |
| **Selection System** | Work with user-selected entities |
| **Batch Operations** | Group operations for single undo |
| **Organized API** | Clean namespaces: `Map`, `Camera`, `Editor`, `Math`, `Convert` |

## Script Location

Scripts are stored in your Documents folder:
- **Windows**: `Documents\bspguy\scripts\`
- **Linux**: `~/Documents/bspguy/scripts/`

The folder is created automatically when bspguy starts. You can organize scripts into subfolders for better organization.

## Running Scripts

1. Open a map in bspguy
2. Go to **Edit** → **Scripts** → **Run Script...**
3. Select a `.as` file from the scripts folder
4. The script executes immediately

You can also access **Edit** → **Scripts** → **Open Scripts Folder** to quickly navigate to your scripts directory.

## Script Structure

Every script needs an entry point function. bspguy looks for these in order:
1. `void main()`
2. `void run()`
3. `void execute()`

```angelscript
void main() {
    print("Hello from bspguy script!");
}
```

## Quick Example

```angelscript
// List all entities with their classnames
void main() {
    int count = Map::getEntityCount();
    print("Map: " + Map::getName());
    print("Total entities: " + Convert::toString(count));
    
    for (int i = 0; i < count; i++) {
        Entity@ ent = Map::getEntity(i);
        if (ent !is null) {
            print("[" + Convert::toString(i) + "] " + ent.getClassname());
        }
    }
}
```

## Next Steps

- Read the [Getting Started](https://github.com/Gaftherman/bspguy-angelscript-implementation/wiki/Getting-Started) guide for setup instructions
- Explore the [API Reference](https://github.com/Gaftherman/bspguy-angelscript-implementation/wiki/API-Reference) for all available functions
- Check out [Example Scripts](https://github.com/Gaftherman/bspguy-angelscript-implementation/wiki/Example-Scripts) for practical examples
