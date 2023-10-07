# UniPygame API-Reference



## Classes
All of the classes from UniPygame
### Scene
The basic scene class, the base for the entire unipygame ecosystem
#### Parameters:
* surf - The pygame surface to draw on. Should be the result of `pygame.display.set_mode`
* clear_color - The color used for clearing the screen
* update_func - A function, this function will be called every frame
* awake_func - A function, this one will be called on `Scene.Awake()`
#### Functions:
* .stop() - This function stops the scene loop, and sets the `Scene.get_running()` to false
* .get_active() - Returns True if the scene is enabled and False if not
* .get_running() - Returns True if the scene running and False if it has been stopped. Should be used for the main loop
* .Awake() - Should be called before the loop starts, calls all the awake functions from objects, and the awake functions from the scene
* .Update(fps_limiter : int = 60) - The update call, shuld be called every mainloop cycle, fps_limiter limits the amount of frames per second the scene has, is regularly at 60. Cannot be None
* .create_scene() - Returns a new scene. this should be used every time you make an extra scene thats not the main scene. This basically copies the main scene, but sets some important parameters
* .switch_to_scene(scene) - Switches the scene that is being rendered to the copied scene you give the function
#### Variables:
* .surf - The surface that the scene gets rendered too
* .clear_color - The color used for clearing the surface
* .delta_time - The time it takes to render a frame, should be used for movement
* .local_scene_time - The time that has passed since this scene has been enabled
* .total_time - The time that has passed since the program has started
* .total_frames - The amount of frames that the scene has been active for
* .frames_per_second - The amount of frames being rendered per second
* .fps - The same as `Scene.frames_per_second`

### Entity
The basic Entity, it can only be a rect for now
#### Parameters:
* scene - The scene the object should be drawn too
* color - The color of the rect
* rect - The `pygame.Rect` object that is to be drawn
* frame_function - A function, this one will be called every frame
* awake_function - A function, this one will be called only once: on the `Scene.Awake()`
* components - A list of UniPygame components
* layer - The draw layer of the object
#### Functions:
* .GetComponent(component : class) - Get the class instance of the component with the type you specify in the component parameter
* .HasComponent(component : class) - The same as the previus, however it just checks if the object has the component of the type specified
* .toggle() - Toggles the object
* .Instantiate(entity, at_position) - Returns a copy of the object specified, and puts it to the `at_position`
* .Destroy(entity) - Destroys the entity specified
#### Variables:
* .scene - The scene the object is appended too
* .rect - The objects rect
* .color - The color of the object
* .position - The position of the objecy
* .enabled - Boolean, decides if the object is being rendered or not
* .frame_function - The function thats being called every fram
* .awake_function - The function that gets called in `Scene.Awake()`
* .components - A list of the component classes
* .layer - The draw layer of the object
* .id - The objects id

### Sprites
Sprite class, used for drawing, or blitting, surfaces or images to the scene
#### Parameters:
* scene - The scene the object should be drawn too
* image - The surface that will be drawn
* frame_function - A function, this one will be called every frame
* awake_function - A function, this one will be called only once: on the `Scene.Awake()`
* components - A list of UniPygame components
* layer - The draw layer of the object
#### Functions:
* .GetComponent(component : class) - Get the class instance of the component with the type you specify in the component parameter
* .HasComponent(component : class) - The same as the previus, however it just checks if the object has the component of the type specified
* .toggle() - Toggles the object
* .Instantiate(entity, at_position) - Returns a copy of the object specified, and puts it to the `at_position`
* .Destroy(entity) - Destroys the entity specified
#### Variables:
* .scene - The scene the object is appended too
* .image - The surface of the object that gets drawn to the screen
* .rect - The objects rect
* .position - The position of the objecy
* .enabled - Boolean, decides if the object is being rendered or not
* .frame_function - The function thats being called every fram
* .awake_function - The function that gets called in `Scene.Awake()`
* .components - A list of the component classes
* .layer - The draw layer of the object
* .id - The objects id
## Audio
### AudioPlayer
The basic audio player from UniPygame
#### Parameters:
* clip - Path to the audio file
* volume - A float, sets the volume of the clip
* channel - The channel to be played on, if two clips have the same channel, they cannot be played at the same time
#### Functions:
* .get_clip() - Returns the path to the clip
* .get_volume() - Returns the volume
* .get_channel() - Returns the channel
* .get_playing() - Returns true if the player is playing, false if not
* .play() - Playes the clip
* .pause() - Pauses the clip
* .resume() - Unpauses the clip
* .stop() - Stops playing the clip
* .toggle() - Toggles play or pause on the clip
* .set_volume(new_volume) - Sets the volume to the volume specified
#### Variables:
* .clip - The path to the clip
* .volume - The volume of the clip
* .channel - The channel of the clip
### JsonPlayer
This player requires a json file in this format 
```json
{
    "song-name" : "path/to/song"
}
```
#### Parameters:
* paths_jsonpath - The path to the json file in the specified format
* volume - The volume of all songs
#### Functions:
* .get_clips() - Returns a list of paths
* .get_players() - Returns a list of AudioPlayers
* .playall() - Plays all tracks
* .pauseall() - Pauses all tracks
* .resumall() - Resumes all tracks
* .stopall() - Stops all tracks
* .toggleall() - Toggles all tracks
* .setvolumeall(new_volume) - Sets all tracks volume to the volume specified
* .play(clip) - Playes the clip specified
* .pause(clip) - Pauses the clip specified
* .resume(clip) - Unpauses the clip specified
* .stop(clip) - Stops playing the clip specified
* .toggle(clip) - Toggles play or pause on the clip specified
* .set_volume(clip new_volume) - Sets the volume to the volume specified on the clip specified
#### Variables:
* .path - The path to the jsonfile

## Input
The UniPygame input system is a complex system, that makes detecting keypresses way easier than the pygame way of detecting keypresses.
### Keys
Key codes are used to detect keypresses, in UniPygame there is an enum for key codes
If you want normal buttons like numbers or letters, you need to use `GetKeyCode(key)`, the key parameter just needs to be a char/string that contains the one letter you want to detect.
For example, lets say you want to detect the player pressing the 'a' key, this is how that would look like
```python
if Input.GetKeyPressed(GetKeyCode("a")):
    do_something()
```
This would have to be in a update function for either an entity, sprite or the scene.
For special key codes like enter/return or numpad keys you have to use KeyCode
#### Special key Codes
The syntax is
`KeyCode`
* .Return - The key code for enter/return
* .LeftShift - The left shift key
* .RightShift - The right shift key
* .Tab - The tab key
* .CapsLock - Caps lock key
* .Escape - The escape key
* .NumpadPlus - Numpad plus key
* .NumpadMinus - Numpad minus key
* .NumpadMultiply - Numpad multiply key
* .NumpadDivide - Numpad divide key
* .Numpad0 thru .Numpad 9 - The numpad number keys
* .ArrowUp - Up arrow key
* .ArrowDown - Down arrow key
* .ArrowLeft - Left arrow key
* .ArrowRight - Right arrow key

## Functions
### MultilineTextRenderer(font_object, text, color, background)
A funtion that returns a surface with the text rendered in multiple lines, split from the newline character