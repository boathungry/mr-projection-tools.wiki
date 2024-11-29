# Scripts

## ActivateAllDisplays.cs
ActivateAllDisplays is a script used to activate all connected displays so that they can be used by the program. 
It is necessary to include it in a scene when you intend to show something on multiple monitors. 

It is attached to the main camera of the XR-rig prefab included with this package.

## CameraInputManager.cs
CameraInputManager manages interaction between the user and the overhead camera.

### Inspector
These attributes are exposed in the inspector:
- `orthographicCamera`: The camera that will be used as an overhead camera.

### Functions
#### SwapDisplay
Cycles the displays through the available cameras.

If there is one active display, the camera depth will be changed to render the next camera on top of the current one.
If there are more than one active displays, the cameras will cycle through target displays. The script will assume each camera has its own target display.

```
void SwapDisplay()
```

#### CheckMultipleDisplaysActive
Checks if multiple screens are being used by the program.

```
bool checkMultipleDisplaysActive()
```

**Returns:**

True if multiple displays are active, False otherwise.

## Camera Input Actions

### Zoom
Zoom the overhead camera in or out based on if the input is negative or positive.

Default bindings:
- Negative: Up arrow (Keyboard)
- Positive: Down arrow (Keyboard)

### Move
Pan the overhead camera around.

Default bindings:
- Up: W (Keyboard)
- Down: S (Keyboard)
- Left: A (Keyboard)
- Right: D (Keyboard)

### Reset
Reset the current scene. Requires an event manager in the scene to work.

Default bindings:
- Backspace (Keyboard)

### Exit
Close the program.

Default bindings:
- Esc (Keyboard)


### Swap
Calls SwapDisplay in CameraInputManager.cs to cycle through cameras.

Default bindings:
- Spacebar (Keyboard)

# Prefabs
