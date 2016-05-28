The following functions can be called from another Spring widget via `WG`:
* `GetDefs()`: Returns a table with story definitions for the currently played story
* `GetData()`: Returns a table containing various variables (those that can be modified in the course of the VN gameplay, and require save/load support)
* `StartScript(script)`: Starts playing the story's specified script.
* `AdvanceScript(skipAnims)`: Advances to the next line in the script. If `skipAnims` is true, fast-forward all currently playing animations to end.
* `StartStory(id)`: Loads and starts playing the story with the specified ID.