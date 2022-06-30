# Installation instructions

### With the Unity Package Manager (recommended)

1. In the Unity Editor, in the toolbar, select Window -> Package Manager.
2. Select '+' -> add package from git URL...
3. Fill in: https://github.com/DenSheneer/DialogueGraphEditor.git
4. Press Add.

### Manual download
1. Download the latest release as a zip.
2. Extract the zip into your Unity project.
3. In the Unity editor, in the toolbar, select Window -> Package Manager.
4. Select '+' -> add package from disk...
5. Navigate to the extracted folder and select 'package.json'.

# Getting started

### Creating a dialogue tree

* There is a new 'Dialogue' tab in the toolbar.
* You can create Actor objects and open the editor from here.
* When creating a dialogue tree in the editor, do not forget to name and save it.

### Displaying the dialogue
1. Basic prefabs are provided in the package folder. (DialogueGraphEditor/Prefabs)
2. Drag the prefabs into the scene.
3. In the SceneController, select the SceneEvent as it's Scene Event.
4. Select the newly created Dialogue Object in the the SceneEvent.
5. Play the scene.
