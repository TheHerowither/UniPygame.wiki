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

## Functions