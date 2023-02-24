# Clip Library

## Documentation

Check the [API reference](API).

## How to use it?

You can add a submodule into your git repository:

```
git submodule add https://github.com/dacap/clip.git clip
```

Then you can add the `clip` subdirectory in your `CMakeLists.txt` file:

```cmake
# Disable clip examples and tests
set(CLIP_EXAMPLES OFF CACHE BOOL "Compile clip examples")
set(CLIP_TESTS OFF CACHE BOOL "Compile clip tests")

# In case that you have ${PNG_LIBRARY} set to support copy/paste images on Linux
#set(CLIP_X11_PNG_LIBRARY "${PNG_LIBRARY}")

# Add clip subdirectory to compile the library
add_subdirectory(clip)
```

Finally your project will need to be linked with the `clip` library:

```cmake
target_link_libraries(my-project clip)
```

And then you can include the `clip/clip.h` file (or just `clip.h`) to start using the library:

```cpp
#include "clip/clip.h"

int main() {
  clip::set_text("Hello World");
}
```

## Who is using `clip`?

The `clip` library was developed mainly for
[Aseprite](https://github.com/aseprite/aseprite), but there are
several projects that we've found using it so far:

* [agsimgui](https://github.com/ericoporto/agsimgui): Dear ImGui plugin for Adventure Game Studio
* [Blueberry](https://github.com/lotziko/Blueberry): Includes a C# (CLR) wrapper
* [clip2png2clip](https://github.com/607011/clip2png2clip): Convert image in clipboard to PNG, copy the PNG's data URL to clipboard
* [clipboard-helper](https://github.com/lunu-bounir/clipboard-helper): A helper utility to copy text into the clipboard used by a [Clipboard History Manager](https://add0n.com/clipboard-manager.html) extension
* [clipboard-uploader](https://github.com/FernandoVelcic/clipboard-uploader): Uploads the clipboard content into pastebin and imageshack
* [Cross-Platform-Pass-Man](https://github.com/Kerndog73/Cross-Platform-Pass-Man): A cross platform command-line password manager (can copy a password into the clipboard)
* [MoCkErY](https://github.com/LumiumEngine/MoCkErY): Gets the clipboard text (e.g. `Something like this`), changes the case of each letter (e.g. `SoMeThInG LiKe ThIs`), and replaces the clipboard text
* [node-native-clip](https://github.com/PepsRyuu/node-native-clip): A node.js wrapper
* [passtis](https://github.com/xavi-b/passtis/): ncurses password manager
* [RadioStream](https://github.com/khrynczenko/RadioStream): Simple, fast and light-weight radio player for desktop. Can copy different fields  into the clipboard (song title, station name, URL)
* [rust-clip-sys](https://github.com/SpiralP/rust-clip-sys): A rust wrapper
* [Shellextcopypath](https://github.com/Haek00/Shellextcopypath): A Windows Explorer extensions to copy the full path of a set of file items
* [tev](https://github.com/Tom94/tev): High dynamic range (HDR) image comparison tool for graphics people with an emphasis on OpenEXR images
* [uploadr](https://github.com/AlekEagle/uploadr): Uploadr is a simple CLI tool made to be a drop-in replacement for the now deprecated sharenix