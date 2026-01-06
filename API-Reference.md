# API Reference

Complete reference for all types, methods, and functions available in bspguy's AngelScript API.

---

## Table of Contents

- [Global Functions](#global-functions)
- [Namespaces](#namespaces)
  - [Map Namespace](#map-namespace)
  - [Camera Namespace](#camera-namespace)
  - [Editor Namespace](#editor-namespace)
  - [Math Namespace](#math-namespace)
  - [Convert Namespace](#convert-namespace)
- [Types](#types)
  - [Entity](#entity-type)
  - [Vec3](#vec3-type)
  - [RGB](#rgb-type)

---

## Global Functions

These functions are available without any namespace prefix.

### print
```angelscript
void print(const string &in message)
```
Prints a message to the console with `[Script]` prefix.

**Example:**
```angelscript
print("Hello World!");
// Output: [Script] Hello World!
```

### printWarning
```angelscript
void printWarning(const string &in message)
```
Prints a warning message to the console with `[Script WARNING]` prefix.

**Example:**
```angelscript
printWarning("Entity not found!");
// Output: [Script WARNING] Entity not found!
```

### printError
```angelscript
void printError(const string &in message)
```
Prints an error message to the console with `[Script ERROR]` prefix.

**Example:**
```angelscript
printError("Failed to create entity!");
// Output: [Script ERROR] Failed to create entity!
```

---

## Namespaces

### Map Namespace

Functions for accessing and manipulating map entities.

#### getName
```angelscript
string Map::getName()
```
Returns the name of the currently loaded map (without path or extension).

**Example:**
```angelscript
print("Current map: " + Map::getName());
```

#### getEntityCount
```angelscript
int Map::getEntityCount()
```
Returns the total number of entities in the map.

**Example:**
```angelscript
int count = Map::getEntityCount();
print("Total entities: " + Convert::toString(count));
```

#### getEntity
```angelscript
Entity@ Map::getEntity(int index)
```
Returns a handle to the entity at the specified index. Returns `null` if index is out of range.

**Parameters:**
- `index`: Zero-based entity index (0 to getEntityCount()-1)

**Example:**
```angelscript
Entity@ worldspawn = Map::getEntity(0);  // Entity 0 is always worldspawn
if (worldspawn !is null) {
    print("Map WAD: " + worldspawn.getKeyvalue("wad"));
}
```

#### findByTargetname
```angelscript
Entity@ Map::findByTargetname(const string &in name)
```
Finds the first entity with the specified targetname. Returns `null` if not found.

**Example:**
```angelscript
Entity@ door = Map::findByTargetname("main_door");
if (door !is null) {
    print("Found door at: " + door.getOrigin().toString());
}
```

#### findByClassname
```angelscript
Entity@ Map::findByClassname(const string &in classname)
```
Finds the first entity with the specified classname. Returns `null` if not found.

**Example:**
```angelscript
Entity@ spawn = Map::findByClassname("info_player_start");
if (spawn !is null) {
    Vec3 pos = spawn.getOrigin();
    print("Player start at: " + pos.toString());
}
```

#### createEntity
```angelscript
Entity@ Map::createEntity(const string &in classname)
```
Creates a new entity with the specified classname and adds it to the map.

**Example:**
```angelscript
Entity@ light = Map::createEntity("light");
light.setOrigin(0, 128, 64);
light.setKeyvalue("_light", "255 255 255 200");
```

#### deleteEntity
```angelscript
void Map::deleteEntity(int index)
```
Deletes the entity at the specified index. Cannot delete worldspawn (index 0).

**Warning:** After deletion, entity indices shift. Be careful when deleting in loops.

**Example:**
```angelscript
// Delete entity at index 5
Map::deleteEntity(5);
```

#### refresh
```angelscript
void Map::refresh()
```
Refreshes the visual display of all entities. Call this after making changes to see updates.

**Example:**
```angelscript
Entity@ ent = Map::getEntity(1);
ent.setOrigin(100, 200, 300);
Map::refresh();  // Update the 3D view
```

---

### Camera Namespace

Functions for accessing the editor camera.

#### getX / getY / getZ
```angelscript
float Camera::getX()
float Camera::getY()
float Camera::getZ()
```
Returns individual camera position components.

#### getPitch / getYaw / getRoll
```angelscript
float Camera::getPitch()
float Camera::getYaw()
float Camera::getRoll()
```
Returns individual camera angle components (in degrees).

#### getPos
```angelscript
Vec3 Camera::getPos()
```
Returns the camera position as a Vec3.

**Example:**
```angelscript
Vec3 camPos = Camera::getPos();
print("Camera at: " + camPos.toString());
```

#### getAngles
```angelscript
Vec3 Camera::getAngles()
```
Returns the camera angles (pitch, yaw, roll) as a Vec3.

#### getForward
```angelscript
Vec3 Camera::getForward()
```
Returns the normalized direction vector the camera is looking.

**Example:**
```angelscript
// Create entity 100 units in front of camera
Vec3 pos = Camera::getPos() + Camera::getForward() * 100;
Entity@ ent = Map::createEntity("info_target");
ent.setOriginVec(pos);
```

---

### Editor Namespace

Functions for editor operations like selection and undo grouping.

#### beginBatch
```angelscript
void Editor::beginBatch()
```
Begins a batch operation. All entities created until `endBatch()` will be grouped into a single undo operation.

#### endBatch
```angelscript
void Editor::endBatch()
```
Ends a batch operation and creates an undo entry for all batched entity creations.

**Example:**
```angelscript
Editor::beginBatch();
for (int i = 0; i < 10; i++) {
    Entity@ light = Map::createEntity("light");
    light.setOrigin(float(i) * 64, 0, 128);
}
Editor::endBatch();  // All 10 lights can be undone with single Ctrl+Z
```

#### getSelectedEntities
```angelscript
array<Entity@>@ Editor::getSelectedEntities()
```
Returns an array of all currently selected entities.

**Example:**
```angelscript
array<Entity@>@ selected = Editor::getSelectedEntities();
print("Selected " + Convert::toString(selected.length()) + " entities");
for (uint i = 0; i < selected.length(); i++) {
    print("  - " + selected[i].getClassname());
}
```

#### getSelectedCount
```angelscript
int Editor::getSelectedCount()
```
Returns the number of currently selected entities.

#### selectEntity
```angelscript
void Editor::selectEntity(int index)
```
Adds the entity at the specified index to the selection.

#### deselectEntity
```angelscript
void Editor::deselectEntity(int index)
```
Removes the entity at the specified index from the selection.

#### deselectAll
```angelscript
void Editor::deselectAll()
```
Clears the current selection.

#### isSelected
```angelscript
bool Editor::isSelected(int index)
```
Returns true if the entity at the specified index is currently selected.

---

### Math Namespace

Mathematical utility functions.

#### degToRad
```angelscript
float Math::degToRad(float degrees)
```
Converts degrees to radians.

#### radToDeg
```angelscript
float Math::radToDeg(float radians)
```
Converts radians to degrees.

#### round
```angelscript
float Math::round(float x)
```
Rounds a float to the nearest integer.

#### min / max
```angelscript
float Math::min(float a, float b)
float Math::max(float a, float b)
```
Returns the minimum or maximum of two values.

#### clamp
```angelscript
float Math::clamp(float value, float minVal, float maxVal)
```
Clamps a value between min and max.

**Example:**
```angelscript
float brightness = Math::clamp(intensity, 0, 255);
```

#### lerp
```angelscript
float Math::lerp(float a, float b, float t)
```
Linear interpolation between a and b by factor t (0-1).

**Example:**
```angelscript
float midpoint = Math::lerp(0, 100, 0.5);  // Returns 50
```

---

### Convert Namespace

Type conversion functions.

#### toString (int)
```angelscript
string Convert::toString(int value)
```
Converts an integer to a string.

#### toString (float)
```angelscript
string Convert::toString(float value)
```
Converts a float to a string.

#### toInt
```angelscript
int Convert::toInt(const string &in str)
```
Parses an integer from a string.

#### toFloat
```angelscript
float Convert::toFloat(const string &in str)
```
Parses a float from a string.

**Example:**
```angelscript
string health = entity.getKeyvalue("health");
int hp = Convert::toInt(health);
hp *= 2;
entity.setKeyvalue("health", Convert::toString(hp));
```

---

## Types

### Entity Type

Reference type representing a BSP entity. Obtained via `Map::getEntity()`, `Map::findByTargetname()`, `Map::findByClassname()`, or `Map::createEntity()`.

#### Keyvalue Methods

##### getKeyvalue
```angelscript
string getKeyvalue(const string &in key) const
```
Returns the value of a keyvalue, or empty string if not found.

##### setKeyvalue
```angelscript
void setKeyvalue(const string &in key, const string &in value)
```
Sets or adds a keyvalue.

##### hasKey
```angelscript
bool hasKey(const string &in key) const
```
Returns true if the entity has the specified key.

##### removeKeyvalue
```angelscript
void removeKeyvalue(const string &in key)
```
Removes a keyvalue from the entity.

##### getKeyCount
```angelscript
int getKeyCount() const
```
Returns the total number of keyvalues.

##### getKeyAt / getValueAt
```angelscript
string getKeyAt(int index) const
string getValueAt(int index) const
```
Gets the key or value at the specified index (for iteration).

**Example:**
```angelscript
// Print all keyvalues
for (int i = 0; i < ent.getKeyCount(); i++) {
    print(ent.getKeyAt(i) + " = " + ent.getValueAt(i));
}
```

#### Identity Methods

##### getClassname
```angelscript
string getClassname() const
```
Returns the entity's classname.

##### getTargetname
```angelscript
string getTargetname() const
```
Returns the entity's targetname (empty if none).

##### getIndex
```angelscript
int getIndex() const
```
Returns the entity's index in the entity list.

##### isValid
```angelscript
bool isValid() const
```
Returns true if the entity reference is still valid.

#### Transform Methods

##### getOrigin / setOrigin
```angelscript
Vec3 getOrigin() const
void setOrigin(float x, float y, float z)
void setOriginVec(const Vec3 &in origin)
```

##### getOriginX / getOriginY / getOriginZ
```angelscript
float getOriginX() const
float getOriginY() const
float getOriginZ() const
```

##### getAngles / setAngles
```angelscript
Vec3 getAngles() const
void setAngles(float pitch, float yaw, float roll)
void setAnglesVec(const Vec3 &in angles)
```

##### getAnglesPitch / getAnglesYaw / getAnglesRoll
```angelscript
float getAnglesPitch() const
float getAnglesYaw() const
float getAnglesRoll() const
```

#### Model Methods

##### isBspModel
```angelscript
bool isBspModel() const
```
Returns true if this entity uses a brush model.

##### getBspModelIdx
```angelscript
int getBspModelIdx() const
```
Returns the BSP model index, or -1 if point entity.

#### Distance Methods

##### distanceTo
```angelscript
float distanceTo(const Entity &in other) const
```
Returns the distance to another entity.

##### distanceToPoint
```angelscript
float distanceToPoint(const Vec3 &in point) const
```
Returns the distance to a point.

---

### Vec3 Type

Value type representing a 3D vector. Used for positions, angles, and directions.

#### Constructors
```angelscript
Vec3()                      // Zero vector (0, 0, 0)
Vec3(float x, float y, float z)
Vec3(const Vec3 &in other)  // Copy constructor
```

#### Properties
```angelscript
float x
float y
float z
```

#### Operators
```angelscript
Vec3 + Vec3     // Addition
Vec3 - Vec3     // Subtraction
Vec3 * float    // Scalar multiplication
Vec3 / float    // Scalar division
-Vec3           // Negation
Vec3 == Vec3    // Equality
Vec3 += Vec3    // Add-assign
Vec3 -= Vec3    // Subtract-assign
Vec3 *= float   // Multiply-assign
Vec3 /= float   // Divide-assign
```

#### Methods

##### length / lengthSq
```angelscript
float length() const     // Magnitude
float lengthSq() const   // Squared magnitude (faster)
```

##### dot
```angelscript
float dot(const Vec3 &in other) const
```
Dot product.

##### cross
```angelscript
Vec3 cross(const Vec3 &in other) const
```
Cross product.

##### normalized / normalize
```angelscript
Vec3 normalized() const  // Returns normalized copy
void normalize()         // Normalizes in place
```

##### distance
```angelscript
float distance(const Vec3 &in other) const
```
Distance to another point.

##### lerp
```angelscript
Vec3 lerp(const Vec3 &in other, float t) const
```
Linear interpolation.

##### toString
```angelscript
string toString() const
```
Returns "x y z" format string.

#### Static Functions (Vec3 namespace)

```angelscript
Vec3 Vec3::fromString(const string &in str)  // Parse "x y z"
Vec3 Vec3::zero()      // (0, 0, 0)
Vec3 Vec3::one()       // (1, 1, 1)
Vec3 Vec3::up()        // (0, 0, 1)
Vec3 Vec3::forward()   // (1, 0, 0)
Vec3 Vec3::right()     // (0, 1, 0)
```

---

### RGB Type

Value type representing an RGB color (0-255 per channel).

#### Constructors
```angelscript
RGB()                  // White (255, 255, 255)
RGB(int r, int g, int b)
RGB(const RGB &in other)
```

#### Properties
```angelscript
int r
int g
int b
```

#### Methods

##### lerp
```angelscript
RGB lerp(const RGB &in other, float t) const
```
Linear interpolation between colors.

##### clamp
```angelscript
void clamp()
```
Clamps all channels to 0-255 range.

##### toString
```angelscript
string toString() const
```
Returns "r g b" format string.

##### toLightString
```angelscript
string toLightString() const
```
Returns "r g b 200" format for GoldSrc light entities.

#### Static Functions (RGB namespace)

```angelscript
RGB RGB::fromString(const string &in str)  // Parse "r g b"
RGB RGB::white()    // (255, 255, 255)
RGB RGB::black()    // (0, 0, 0)
RGB RGB::red()      // (255, 0, 0)
RGB RGB::green()    // (0, 255, 0)
RGB RGB::blue()     // (0, 0, 255)
RGB RGB::yellow()   // (255, 255, 0)
RGB RGB::cyan()     // (0, 255, 255)
RGB RGB::magenta()  // (255, 0, 255)
```

**Example:**
```angelscript
RGB color = RGB::red().lerp(RGB::blue(), 0.5);  // Purple
Entity@ light = Map::createEntity("light");
light.setKeyvalue("_light", color.toLightString());
```
