
Once the both the plugin its dependency *Python Editor Script Plugin* is installed and enabled.\
You can now start to use the plugin the next time you launch your projects editor. If you have any issues with the installation, please refer back to the [Installation Guide](Basics/Installation).

## Usage

The plugin is designed on an activity based system, where actions can be performed based on the current active component of the editor.\

Such as:
- Active Toolkit (Node-Based Editor, Level Editor, etc)
- Active Window

[Further Information](Basics/Usage)
### Voice Commands

By default the plugin uses a Push-To-Talk system, where you can press a key to activate the voice recognition, and release to stop.\
With the default binding being `Left Shift + Space`.

On release of the Push-To-Talk Key, the plugin will attempt to recognize the command and execute it. While also displaying a voice transcription in the Transcription Visualizer.

#### Transcription Visualizer

The Transcription Visualizer is a small dynamicly sized window that displays by default the last 2 transcriptions.\
With the Visualizer hovering over the bottom center of the top active window in the editor.

![Transcription-Visualizer Image](Images/Transcription-Visualizer.png)

#### Commands

The plugin comes with a default set of commands, all bound in the various Phrase Tree Function Libraries.\
A full list of default commands is available in the [Commands Guide](Commands).
