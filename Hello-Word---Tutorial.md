## ZigMachine Tutorial

In case it could be useful for some curious minds, here is a little Hello World tutorial. 
If I forget to update it as the ZigMachine will evolve for sure, please open a ticket here!

### Files organization

 - `.`: at the root level, you will find basically only the `build.zig` file which defines how to compile your Zig code in Web Assembly.
   - `docs`: this is where the WASM Loader and the HTML using it is located. When your ZigMachine program is compiled, it is copied in this directory as `bootloader.wasm`
   - `tools`: a collection of tools I quickly hacked in python to preprocess assets, typically PNG files containing bitmap fonts. Feel free to use them or not. It is possible to decode directly PNG in Zig but who would do that on an Atari or an Amiga? Preprocessing is key to achieve performance and frankly speaking it is fairly easier to do it in Python. 
   - `src`: this is where the ZigMachine code lives:
      - `assets`: in Zig embedded data files need to be within the same directory as the code, so this is where I'm storing source gfx files to be converted to something more usable.
       - `effects`: a collection of oldskool demo effects you can use or not, kind of a Demo Framework.
       - `scenes`: this is where your main program will be, you can find some examples in this folder, some cracktros from The Empire, The Carebears,...
       - `sound`: nothing exciting for now, but the sound capability of the ZigMachine should be there one day or another
       - `utils`: a collection of utils (like console.log to debug in your browser, 3D math functions, datafiles loaders,...
       - `bootloader.zig`: This is BIOS somewhat of the ZigMachine. Nothing to be modified here until you want to modify the ZigMachine :)
       - `zigos.zig`: A very simple OS (which doesn't deserve to be named as OS) that gives you access to the Logical Framebuffers, set HBL handlers, clear the screen, set the border color...

### Hello World!

1. I recommend to use Visual Studio Code and its Zig extensions (Zig and Zig Language Server) but any text editor will work. Also install Zig of course :) And Python, at least to run the HTTP server to test (or use any other).
2. Create a file `hello.zig` in `src/scenes`
3. Copy this template (or not, up to you):

```zig
// --------------------------------------------------------------------------
// Imports
// --------------------------------------------------------------------------
const std = @import("std");

const ZigOS = @import("../zigos.zig").ZigOS;
const LogicalFB = @import("../zigos.zig").LogicalFB;
const Color = @import("../zigos.zig").Color;
const Resolution = @import("../zigos.zig").Resolution;

const Boot = @import("../effects/boot.zig").Boot;

const Console = @import("../utils/debug.zig").Console;

// --------------------------------------------------------------------------
// Constants
// --------------------------------------------------------------------------
const HEIGHT: u16 = @import("../zigos.zig").HEIGHT;
const WIDTH: u16 = @import("../zigos.zig").WIDTH;

// --------------------------------------------------------------------------
// Variables
// --------------------------------------------------------------------------

// --------------------------------------------------------------------------
// Demo
// --------------------------------------------------------------------------
pub const Demo = struct {
    boot: Boot = undefined,

    pub fn init(self: *Demo, zigos: *ZigOS) void {
        Console.log("hello init", .{});

        // Use first logical framebuffer and enable it
        var fb: *LogicalFB = &zigos.lfbs[0];
        fb.is_enabled = true;

        // add the Boot effect on this framebuffer
        self.boot.init(fb);

        Console.log("hello init done!", .{});
    }

    pub fn update(self: *Demo, zigos: *ZigOS, time_elapsed: f32) void {

        // update the boot effect
        self.boot.update();

        _ = zigos;
        _ = time_elapsed;
    }

    pub fn render(self: *Demo, zigos: *ZigOS, time_elapsed: f32) void {

        // render the Boot effect
        self.boot.render(zigos);

        _ = time_elapsed;
    }
};
```

4. Then edit `src/bootloader.zig` and change the line 10 to 

```zig
const Demo = @import("scenes/hello.zig").Demo;
```

5. Compile the program:

```zsh
zig build -Drelease=true -Dwasm
```

6. Run the webpage:

```zsh
cd docs
python -m http.server 3333
```

7. Open a browser to (http://localhost:3333/)

8. You should see the ZigMachine boot screen!

![image](https://user-images.githubusercontent.com/604708/211934422-c38a40db-cdcb-48a3-9c7b-016d1e4fbe04.png)

### Some simple principles:

- the ZigMachine has 4 logical framebuffers of 320x200 pixels in palette mode (each framebuffer byte is a reference to an index in the framebuffer palette of 256 colors)

So to enable and use one of the 4 framebuffers:

```zig
var fb: *LogicalFB = &zigos.lfbs[0]; // 0 is the first framebuffer
fb.is_enabled = true;
````

To set a particular palette entry you can do for example:

```zig
fb.setPaletteEntry(4, Color{ .r = 0xF0, .g = 0xF0, .b = 0xF0, .a = 255 });
```

- The ZigMachine bootloader loads a `Demo` screen:
    1. Call your `init(self: *Demo, zigos: *ZigOS)` function first
    2. Then each frame (1/60s) call your `update(self: *Demo, zigos: *ZigOS, time_elapsed: f32)` then `render(self: *Demo, zigos: *ZigOS, time_elapsed: f32)` functions forever

In each function your have a pointer to ZigOS and to your `Demo` variables (defined as `struct` attributes).

Feel free to look at the examples and hopefully it will make sense!
Zig is a low level language but contrary to C, it is not permissive at all (looking a little like ADA) so you will have to code cleanly :)
A little tough as the beginning but after a while that's pretty nice and safe!

I hope you'll enjoy it!







