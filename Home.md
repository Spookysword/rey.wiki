# Modules
These are the main modules of rey.

## grey
Graphics

 - `struct Window` A window struct. You can use multiple if you're wondering, by the way.
 - `struct Font` **WIP WIP WIP WIP WIP WIP WIP WIP WIP WIP WIP WIP WIP WIP WIP WIP WIP WIP WIP WIP WIP WIP WIP WIP WIP WIP WIP WIP WIP WIP WIP**
 - `void initGrey(unsigned int sampleRate)` Starts up all graphics. "sampleRate" controls the amount of anti-aliasing planned to be used.
 - `void closeGrey()` Frees up any possibly used memory.
 - `Window createWindow(int width, int height, const char* title` // Returns a valid Window struct.
 - `void deleteWindow(Window* win)` Deletes the Window from memory. Different from closeWindow, which closes the window.
 - `boolean shouldWindowClose(Window win)` Checks if a Window should be closed.
 - `void updateWindow(Window* win)` Handles updating the window, including polling events & general variables within the struct.
 - `void renderWindow(Window win)` Collects every draw call you've made and sends it in a few collective batches.
 - `void closeWindow(Window win)` Closes the Window. Different from deleteWindow, which deletes the Window from memory.
 - `void setWindowFlag(Window win, uint32_t flag, boolean state)` Sets a window flag's state. All the window flags can be found (here)[ ].**WIP WIP WIP WIP WIP WIP**
 - `Texture newTexture(Window* win, const char* path, int filter)` Loads a texture. Beware that the file path you link is relative to the .exe, so you need to have the resources within your build file.
Also, don't forget to call deleteTexture when you aren't going to use it anymore, otherwise it could cause memory leaks!
Also also, if you don't know what to put for filter, you can put either FILTER_NEAREST or FILTER_LINEAR.
(For reference, when upscaling/downscaling, FILTER_NEAREST can make it look blurry (better for realistic images), and FILTER_LINEAR can make it look pixelated (better for low-pixel images AKA pixel art).
 - `void deleteTexture(Window* win, Texture texture)` Deloads a texture, freeing up the memory it's using.
 - `boolean isKeyDown(Window win, int key)` Checks if a certain key is down. All keys can be found (here)[ ]. **WIP WIP WIP WIP WIP WIP WIP WIP WIP WIP WIP**
Note that this shouldn't be confused with isKeyPressed, which is only valid once on the frame the user clicks.
 - `boolean isKeyPressed(Window win, int key)` Checks if a certain key has been pressed. All keys can be found (here)[ ]. **WIP WIP WIP WIP WIP WIP WIP WIP WIP WIP WIP**
Note that this shouldn't be confused with isKeyDown, which is valid each frame that the user has the key down.
 - `void clearWindowBackground(Window win, Color color)` Clears the background with a color. Generally should be called each frame before drawing anything else.
 - `void setWireframeMode(Window win, Color color)` Enables or disables wireframe mode, which draws everything as lines.
 - `void drawTriangle(Window* win, float x1, float y1, float x2, float y2, float x3, float y3, Color color)` Draws a triangle with three given points and a color.
 - `void drawRectangle(Window* win, float x, float y, float width, float height, float rotation, Color color)` Draws a rectangle. Note that rotation is measured in degrees.
 - `void drawTexture(Window* win, Texture texture, float x, float y, float width, float height, float rotation, Color color)` Draws a texture. Note that rotation is measured in degrees.
 - `void drawCircle(Window* win, float x, float y, float radius, Color color)` Draws a circle.
 - `void drawRoundedRect(Window* win, float x, float y, float width, float height, float radius, float rotation, Color color)` Draws a rounded rectangle.

## arey
Audio

## prey
Physics

***And more to come...***