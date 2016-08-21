This lists the actions that a ChiliVN script can use.

## Basic formatting
Scripts consist of a list of actions. An action consists of a Lua table where the first element is a string identifying the action to call, and the second is the argument(s) (usually a table, but can also be a single var for some actions). For instance:

```Lua
local scripts = {
  intro = {
    {"AddBackground", {image = "bg/rainbowbridge.jpg", animation = {startAlpha = 0, endAlpha = 1, time = 1}}},
    -- ...
  }
}
```
The shown line adds a background with the specified image and animation.

If we don't need an animation, the line can be simplified to:
```Lua
{"AddBackground", "bg/rainbowbridge.jpg"},
```

For the listed actions, bolded args can be used on their own instead of in a table. Italicized args are optional.

## Image attributes
`x` and `y` values can be numbers or strings. Use strings for percentage values, e.g. `x = "0.8"` means an x position of 80% of screen width from the left.

The `anchor` is used as a reference point for positioning the image. For instance, if you have a 300x300 image named `img` and need it to just touch the bottom of a screen of height 768, you might normally do `img.y = 768 - 300`; but with anchors you can do:
```Lua
img.anchor = {0, 300}
img.y = 768
```

## Actions
### Common args
* _wait_ (boolean or float): If not false/nil, certain actions that normally auto-advance to the next script line will not do so. Number args wait for the specified number of seconds. Default true for AddText.

### AddBackground
Adds a background image that fills the window.
* __file__ (string): Image file to use as background.
* _animation_ (table)

### AddImage
Adds an image in front of the background. Can be animated when adding, as well as later.
* id (string): Identifier for this image, for when we want to modify it later.
* _defID_ (string): Image definition ID. Image definitions can be created in a separate file and loaded with the rest of the story, which is recommended to pre-set image properties such as file, dimensions and anchor.
* file (string)
* x (number, string)
* y (number, string)
* height (number)
* width (number)
* _anchor_ (table)
* _animation_ (table)

### AddText
Adds text to the text box.
* text (string)
* _name_ (string): Name of the person speaking.
* _speakerID_ (string): ID of the speaker. Speaker definitions can be created in a separate file and loaded with the rest of the story, allowing automatic assignment of side portraits and name labels.
* _instant_ (boolean): If true, writes all the text at once instead of using the "typewriter" animation.
* _append_ (boolean): If true, append to the text already in the text box.
* _noLog_ (boolean): If true, don't add this to the text log.
* _setPortrait_ (boolean): If false, don't change current side portrait.

### AddTextAsImage
Makes a text label that can be moved around and animated like an image.
* id (string): Identifier for this image, for when we want to modify it later.
* _defID_ (string): Image definition ID. Image definitions can be created in a separate file and loaded with the rest of the story, which is recommended to pre-set image properties such as file, dimensions and anchor.
* text (string)
* x (number, string)
* y (number, string)
* _height_ (number)
* _width_ (number)
* _align_ ("left", "right" or "center")
* _size_ (number)
* _color_ (number{4})
* _shadow_ (boolean)
* _anchor_ (table)
* _animation_ (table)

### ClearNVL
Removes all text from the NVL window.

### ClearText
Removes all the text in the text box. Also removes the name label and portrait.

### ChoiceDialog
Makes a popup box with one or more buttons. The player has to click one of the buttons to make a choice.
Args are a list of tables with the following key-value pairs:
* text (string): The text on the button.
* action (function): What happens when the button is pressed. This can be used to set variables, or jump to a different part of the script, etc.

### CustomAction
Calls a custom function provided by the script.
* __func__ (function)

### Exit
Unloads the currently loaded VN story and hides the window.

### JumpScript
Jumps to another portion of script.
* *script* (string) (does not accept table args)

### ModifyImage
Modifies an existing image (change its position, apply an animation, etc.)
* id (string): Identifier for the image to modify.
* _defID_ (string): Image definition ID. Image definitions can be created in a separate file and loaded with the rest of the story, which is recommended to pre-set image properties such as file, dimensions and anchor.
* _file_ (string)
* _x_ (number, string)
* _y_ (number, string)
* _height_ (number)
* _width_ (number)
* _anchor_ (table)
* _animation_ (table)

### PlayMusic
Plays an .ogg file as music. Looping music requires the use of a custom music widget, such as the Zero-K one. Any currently playing music will be stopped.
* __track__ (string): The track to play.
* _intro_ (string): Use this if the first part of the soundtrack sounds different from the looping part.
* _loop_ (boolean)

### PlaySound
Plays an .ogg or .wav file as a sound effect. For more information see Spring.PlaySoundFile on https://springrts.com/wiki/Lua_UnsyncedCtrl#Sounds 
* __file__ (string)
* _volume_ (number)
* _channel_ (number, string)

### RemoveImage
Removes the image with the specified ID. This is instantaneous; if you want a fade out animation, use `ModifyImage` with an animation that has `endAlpha = 0` and `removeTargetOnDone = true`.
* __id__ (string): Identifier for the image to remove.

### SetPortrait
Sets the portrait beside the text box.
* __file__ (string): Image file to use as portrait.

### SetNVLMode
Enables or disables NVL mode. NVL mode presents multiple lines on the screen at a time, in a window that takes up the whole screen. Use `ClearNVL` to clear the screen of text.
* __mode__ (boolean)
* _force_ (boolean): If false (default), don't change mode if we're already in the desired mode.

### SetVars
Sets one or more vars. Args is a table of key-value pairs to set, e.g. `{dogName = "Fido", dogAge = 3}`

### ShakeScreen
Shakes the screen for an "earthquake" effect. The effect starts at full strength and weakens to 20% of peak at the end of `time`. Technically an animation applied to the background. 
* time (number): Time the animation lasts, in seconds.
* _strengthX_ (number): Maximum offset of image on x-axis, in pixels.
* _strengthY_ (number): Maximum offset of image on y-axis, in pixels.

### StopMusic
Stops the current music.
* _continue_ (boolean): If true, Zero-K music player will attempt to play a new random track after this is called. Defaults to false.

### UnsetVars
Sets all the vars in the args table to nil. Args is a list of the variables to unset, e.g. `{"iDontWantThisAnymore", "thisToo"}`

### Wait
Waits for a number of seconds or until user clicks on screen, before advancing to next line in script.
* __time__ (number): If specified, wait for x seconds before advancing script; otherwise it waits indefinitely until the user clicks the screen.