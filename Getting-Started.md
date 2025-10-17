
Once the both the plugin and its dependency *Python Editor Script Plugin* is installed and enabled.\
You can now start to use the plugin the next time you launch your projects editor. If you have any issues with the installation, please refer back to the [Installation Guide](Installation).

## Usage

The plugin works through issuing voice commands, through any detected microphones, and sending them to the users current focus within the editor.
Such as:
- Active Toolkit (Node-Based Editor, Level Editor, etc)
- Active Window

These detected commands are then displayed within the visualiser located at the bottom centre of the current focused window, as seen here:
![Transcription-Visualizer Image](Images/Transcription-Visualizer.png)

[Further Information](Usage)
#### Voice Detection

Once installed, the Plugin uses a pre-enabled Push-To-Talk, Record Command then Send Command System. 
Where you press the binding to "Enable" voice recording, then press the bind again to "Disable" voice recording.
The default binding being `Left ALT`.

On the "Disabling" of the voice recording, the plugin will attempt to recognize the command and execute it. While also displaying a voice transcription in the Transcription Visualizer.

#### Commands

The plugin comes with a default set of commands, all bound in the various Phrase Tree Function Libraries.\
A full list of default commands is available in the [Commands Guide](Commands).
