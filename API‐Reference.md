# UniPygame API-Reference



## Classes
All of the classes from UniPygame
### Scene
The basic scene class, the base for the entire unipygame ecosystem
#### Parameters
* surf - The pygame surface to draw on. Should be the result of `pygame.display.set_mode`
* clear_color - The color used for clearing the screen
* update_func - A function, this function will be called every frame
* awake_func - A function, this one will be called on `scene.Awake()`
## Functions