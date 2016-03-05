#Cache
The InputController can be used to detect user inputs

##Methods

**getInput(key)**

Reads the state of a key (pressed = true, not pressed = false)
This will return 0 if no input is registered by the specified name.

| Parameter | Data type | Description |
| --- | --- | --- |
| key | String | The name of the input to check. Inputs are registered using the function registerInput |

Example usage

```
InputController.getInput('left');
```

***

**getAxis(axisName)**

Reads the state of a registered axis. Returns 1, 0 or -1.
This will return 0 if no axis is registered by the specified name.

| Parameter | Data type | Description |
| --- | --- | --- |
| axisName | String | The axis to read the state of. |

Example usage

```
InputController.getAxis('horizontal');
```

***
**registerInput(inputName, keyString)**

Registers an input with the specified name.

| Parameter | Data type | Description |
| --- | --- | --- |
| inputName | String | The name with which to refer to the input. This is the name you must use in getInput |
| keyString | String | A string representation of a keyboard input.  |

Example usage

```
InputController.registerInput('fire', 'x');
```

***

**registerInput(axisName, positiveKeyString, negativeKeyString)**

Registers an axis with the specified name.

| Parameter | Data type | Description |
| --- | --- | --- |
| inputName | String | The name with which to refer to the input. This is the name you must use in getInput |
| positiveKeyString | String | A string representation of a keyboard input. If this key is pressed the axis will have a value of 1.  |
| negativeKeyString | String | A string representation of a keyboard input. If this key is pressed the axis will have a value of -1.  |

Example usage

```
InputController.registerAxis('horizontal', 'left', 'right');
```