JSPG is a simple script that allows you to create text adventures using just JS (and JQuery). The JSPG itself only creates basic flow of the game - draw scene description and available actions - all other gameplay features you can add via JavaScipt coding.

#### Scenes & Actions
The game flow is simple -- the game draws the scene and then several actions appears to choose. When action is chosen -- action-related code is executing (e.g. transition to the next scene).
<br/>So the Scenes and Actions for each scene are directly linked to each other and presented as one object.
<br/>All scene objects are defined in `Game.js` file, inside `Scenes` variable.

##### Scenes
Each scene has several properties:
<br />`desc` - scene text description (e.g. 'Today is a beautiful day'). It can be single (string) or (array) of strings. Each (string) will be displayed in separate bubble, one by one.
<br />`type` - type of the scene (string, optional). Next types are available:
 - If not given or `Scene` -- scene description will be drawn as simple scene bubble;
 - `Dialog` -- scene with portrait, displayed in the left corner of the bubble;
 - `Title` and `Subtitle` -- can be used to draw the begining of the game or chapter.

`portrait` - URL for portrait image (string, only used when scene type is 'Dialog')
<br />`exec` - code to execute. Where:
 - `exec.pre` -- (string) code to execute before scene appears
 - `exec.post` -- (string) code to execute after scene appears

`actions` - object that contains scene actions (object, optional)

##### Actions
Each action that placed in `Scene.actions` has several properties:
<br />`type` - type of the action (string, optional). 
 - `Dialog` -- action bubble will be displayed, 
 - `Hidden` -- no action bubble will be displayed,
 - if not given -- simple action bubble will be displayed on answer.

`name` - (string) displayed action name.
<br />`desc` - description displayed in answer bubble (string, optional). If not given - `name` is displayed.
<br />`portrait` - URL for portrait image (string, only used when action type is 'Dialog')
<br />`exec` - code to execute once action is selected (string)

#### Some API stuff
**Game.showScene(Scenes.SceneName)** or **Game.goTo("SceneName")**
<br />Shows given scene

**Game.AH.hideActionButtons()**
<br />Hides actions from screen

**Game.AH.showActionButtons()**
<br />Shows current actions
