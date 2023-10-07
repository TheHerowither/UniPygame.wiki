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

## Functions
### MultilineTextRenderer(font_object, text, color, background)
A funtion that returns a surface with the text rendered in multiple lines, split from the newline character