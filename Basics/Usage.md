
Once installed, upon launching an Unreal Project with the plugin enabled an initialisation step will occur *(This will only occur once, per plugin install)*. This will install and prep some further dependencies, used in the Python Runtime.

If correctly installed, the Transcription Visualisation Widget will appear:
![Unreal With Plugin Window.png](Images/Transcription-Visualizer.png)\
*However, if it fails to appear refer back to [Plugin Installation](Basics/Installation) and verify with the built-in console.*

## How it Works
The command system works by only providing the commands that currently apply to the users activity. Aka whatever Window, Toolkit, or Context Menu, etc that is currently the "Active" UI target.

Primarily, interactable components within the editor are applied with an index. These can be inter acted with through an initial identifying command aka *"NODE"* or *"TOOLBAR"*, followed by an index *0-100* etc. As you can see here:

![Unreal w/ Plugin Window](Images/Unreal-Window.png)

*Further commands can be found [HERE](Commands).*

### Command Contexts

For context / modal UI elements, their commands become the priority until the connect UI element is dismissed (Typically with commands: *"Exit"* or *"Cancel"*, or even with normal mouse interactions).

Examples of "locked" command contexts:

- *Node Add Menu*

![Node Add Menu](Images/Node-Add-Menu.png)

- *Graph Locomotion*

![Graph Locomotion](Images/Graph-Locomotion.png)
