Objects form the scene of a game, from player characters to enemies and environmental pieces.
Objects are static and do not have collisions or gravity applied to them. For objects that require collisions use the [PhysicsObject alternative](https://github.com/SXPanda/Octopus.js/wiki/Physics).


##Octopus.Object

The base object class, that all other object classes are derived from

####Initializing

Octopus.Object is merely a template of an object, and should not be initialized by itself.

####Properties

**position**
######*object*

position is an object with properties x and y, which relate to the x and y coordinate of an Octopus.Object's position in the scene.

####Methods

**updatePosition(x, y)**

Used to alter an objects position.

| Parameter | Data type | Description |
| --- | --- | --- |
| x | int, float | The object will move to this x coordinate in the scene |
| y | int, float | The object will move to this y coordinate in the scene |

**translate(x, y)**

Used to shift an objects position.

| Parameter | Data type | Description |
| --- | --- | --- |
| x | int, float | The x coordinate of the translation. The object will move this many pixels to the right (negative values move to the right) |
| y | int, float | The y coordinate of the translation. The object will move this many pixels up (negative values move the object down) |

***

##Octopus.Circle
######*[extends Octopus.Object](#octopusobject)*

Renders a circle in the scene

####Initializing

```
new Octopus.Circle(100, 100, 25, '#ff7d0a', '#000000');
```

| Parameter | Data type | Description |
| --- | --- | --- |
| x | int, float | The x coordinate of the circle's position |
| y | int, float | The y coordinate of the circle's position |
| r | int, float | The radius of the circle |
| fill | string | The colour to fill the circle. Can be in format rgb, rgba, hex or one of the CSS [Color Keywords](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value#Color_keywords) |
| stroke | string | The colour of the outline ('stroke') of the circle. Can be in format rgb, rgba, hex or one of the CSS [Color Keywords](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value#Color_keywords) |

####Properties

**fillColor**
######*string*

The colour to fill the circle. Can be in format rgb, rgba, hex or one of the CSS [Color Keywords](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value#Color_keywords). Setting this to false will remove the fill (transparent).

**strokeColor**
######*string*

The colour to stroke the circle. Can be in format rgb, rgba, hex or one of the CSS [Color Keywords](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value#Color_keywords) Setting this to false will remove the stroke (transparent).

**radius**
######*int, float*

The radius of the circle.

***

##Octopus.Rect
######*[extends Octopus.Object](#octopusobject)*

Renders a rect (rectangle) in the scene

####Initializing

```
new Octopus.Rect(100, 100, 50, 50, '#ff7d0a', '#000000');
```

| Parameter | Data type | Description |
| --- | --- | --- |
| x | int, float | The x coordinate of the circle's position |
| y | int, float | The y coordinate of the circle's position |
| w | int, float | The width of the rect in pixels |
| h | int, float | The height of the rect in pixels |
| fill | string | The colour to fill the circle. Can be in format rgb, rgba, hex or one of the CSS [Color Keywords](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value#Color_keywords) |
| stroke | string | The colour of the outline ('stroke') of the circle. Can be in format rgb, rgba, hex or one of the CSS [Color Keywords](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value#Color_keywords) |

####Properties

**fillColor**
######*string*

The colour to fill the circle. Can be in format rgb, rgba, hex or one of the CSS [Color Keywords](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value#Color_keywords). Setting this to false will remove the fill (transparent).

**strokeColor**
######*string*

The colour to stroke the circle. Can be in format rgb, rgba, hex or one of the CSS [Color Keywords](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value#Color_keywords) Setting this to false will remove the stroke (transparent).

**width**
######*int, float*

The width of the rect in pixels.

**height**
######*int, float*

The height of the rect in pixels.

***


##Octopus.Sprite
######*[extends Octopus.Rect](#octopusrect)*

Renders a sprite in the scene

####Initializing

```
new Octopus.Sprite(100, 100, 50, 50, '#ff7d0a', '#000000');
```

| Parameter | Data type | Description |
| --- | --- | --- |
| spriteSrc | string | A URL of an image |
| x | int, float | The x coordinate of the circle's position |
| y | int, float | The y coordinate of the circle's position |
| w | int, float | The radius of the circle |
| h | int, float | The radius of the circle |

####Properties

**sprite**
######*Image*

The Image to render

***

