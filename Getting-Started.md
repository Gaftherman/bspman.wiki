# Getting Started

Starting with scripting in bspguy is incredibly simple. You don't need to compile anything; you just write text and run it!

## Script Location

bspguy will automatically create a folder for your scripts the first time you run it. You can find it here:
- **Windows**: `Documents\bspguy\scripts\`
- **Linux**: `~/Documents/bspguy/scripts/`

You can organize your scripts into subfolders inside this directory to keep things tidy.

## Setting up Autocompletion (Highly Recommended)

Writing code is much easier when the editor helps you. We recommend using **Visual Studio Code** (VSCode).

1. Install the `AngelScript` extension in VSCode.
2. In your bspguy release `.zip`, you will find a file called `as.predefined`.
3. Place this file in your scripts folder. VSCode will read it and automatically suggest bspguy commands and check for errors as you type!

## Writing Your First Script

Create a new file called `hello.as` in your scripts folder. Every script needs a starting point. bspguy looks for a function called `main`.

Open the file and type:
```angelscript
void main() {
    print("Hello from bspguy!");
}
```

## Running Scripts

**From the Editor:**
1. Open any map in bspguy.
2. Go to **Edit** → **Scripts** → **Run Script...**
3. Select your `hello.as` file.
4. Check the console window to see your message!

**From the Command Line (CLI):**
You can run scripts entirely in the background. This is great for batch processing multiple maps:
```cmd
bspguy script mymap.bsp hello.as -o mymap_modified.bsp
```