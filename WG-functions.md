The following functions and variables can be called from another Spring widget via `WG.VisualNovel`:
* `scriptFunctions`: Contains all the [[actions]] available to the VN widget.
* `StartStory(id)`: Loads and starts playing the story with the specified ID.
* `LoadStory(id)`: Loads the story with the specified ID, but doesn't start playing immediately.
* `CloseStory(id)`: Closes the current story and hides the window.
* `StartScript(script)`: Starts playing the story's specified script.
* `AdvanceScript(skipAnims)`: Advances to the next line in the script. If `skipAnims` is true, fast-forward all currently playing animations to end.
* `GetDefs()`: Returns a table with story definitions for the currently played story
* `GetData()`: Returns a table containing various variables (those that can be modified in the course of the VN gameplay, and require save/load support)

The ones you'll probably want to use are `StartStory()`, `LoadStory()`, `CloseStory()` and perhaps `StartScript()`, to start/end the VN story from another widget. `scriptFunctions.SetVars()` may also come in handy.