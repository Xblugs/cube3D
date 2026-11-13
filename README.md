*This project has been created as part of the 42 curriculum by aeudes, cczerwin.*  

# cube3D

This project aims to render a 3D space onto a 2D screen using raycasting and the minilibx.

Base algorithm can be found in algo.md, it was made before starting to code and was **not** updated.  

math.md contains the details, calculations were mostly taken from Wynnliam blog, see ressources for more information.

### Required steps to build the project:

This project requires:
- GNU Make
- a C compiler with libc (preferably GCC or Clang)
- X11 (used through mlx)

<br>

Build with `make` and start by giving it a map *(located in the maps folder)*.  

A map is incorrect if it's open, this means if any outer border is not a wall the program will refuse to start, same will happen if the parameters given in the map are incorrect or missing.

Maps that are playable are located in `./maps/good_maps/`.  
For exemple:
`./cube3D ./maps/good_maps/creepy.cub`

## Controls

You can move using **WASD**, **arrow keys** or **mouse buttons**.

| Action | Primary Keys | Alternate Keys |  Mouse Keys |
| :--- | :---: | :---: | :---: |
| **Move Forward** | <kbd>W</kbd> | <kbd>↑</kbd> | <kbd>Scroll up</kbd>
| **Move Left** | <kbd>A</kbd> | <kbd>←</kbd> | 
| **Move Backward** | <kbd>S</kbd> | <kbd>↓</kbd> | <kbd>Scroll down</kbd>
| **Move Right** | <kbd>D</kbd> | <kbd>→</kbd> | 
| **Turn Left** | <kbd>Q</kbd> | | <kbd>Left click</kbd>
| **Turn Right** | <kbd>E</kbd> | | <kbd>Right click</kbd>

A mouse middle click on screen gives information about the current position and the clicked pixel.  

Our cube3D implementation doesn't accept multiple inputs, it will only compute the last pressed key.

Press <kbd>Esc</kbd> to close cube3D.

## Ressources

[Wynnliam blog (Implementing raycasting part 1 to 4)](https://wynnliam.github.io/blog/)  
[Permadi raycasting tutorial](https://permadi.com/1996/05/ray-casting-tutorial-table-of-contents/)  
[ismail_assil article about raycasting](https://ismailassil.medium.com/ray-casting-c-8bfae2c2fc13)  