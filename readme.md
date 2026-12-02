# Bastion Crossroads

Maintained by [sclfcz](https://github.com/sclfcz).

Bastion Crossroads is a 2D tower defense game. Place towers to defend the city against waves of enemies.

Open `project.godot` in Godot 3.2.3 and press F5 to play. Report issues in the [issue tracker](https://github.com/sclfcz/bastion-crossroads/issues).

## Project conventions

### Lower case letters only for filenames

To avoid issues when multiple contributors are working on the same project across various
file systems and operating systems.

### Node names

Use `CamelCase` style for node names.  
This is the default style used in Godot and, moreover, it's easier to reference node names which don't have dash symbol or whitespaces in their name

### Code style

There are no strict requirements on code style, but try to be consistent with the code that you'll find.

Ideally the code should follow [the official GDScript style guide](http://docs.godotengine.org/en/latest/getting_started/scripting/gdscript/gdscript_styleguide.html).

For the order of variables, signals, functions, please follow this order (simplified from [GDQuest's guidelines](https://www.gdquest.com/open-source/guidelines/godot-gdscript/#in-short)):

```
1.  Extends and class_name
2.  """docstring"""

3.  Signals
4.  Node dependencies
5.  Constants
6.  Variables (properties)

7.  Built-in virtual callbacks (eg: \_ready, \_input, \_process, ...)
8.  Signal callbacks (eg: on_button_pressed, on_area_entered, on_body_entered, ...)
9.  Methods
```
 
## Reference Kingdom Rush gameplay

- https://www.youtube.com/watch?v=kHcO2NFInuY
- https://www.youtube.com/watch?v=dZ56Y2FYYU0

## Asset licenses

- **Game assets** [CC-BY](https://creativecommons.org/licenses/by/4.0/)
- The `top-down-tanks-redux` and `tower-defense-top-down` asset packs are available under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
