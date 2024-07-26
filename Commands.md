# Command Lists

Each command is defined in its relevant `Phrase Tree Function Library` class, and is executed the recieved transcription is successful in Phrase Tree propagation.\

Certain commands work on a context basis, and only become available when its parent is active.\
For example, the Node Editors *Node Add* command opens functionality relevant to its underlying Context Menu. These commands then become the focus for future voice input, until the context is exited (via closing of the context menu).

## Default Command Sections:
- [View](Commands/View.md)
- [Node Editor](Commands/Node-Editor.md)
- [Keyboard Input](Commands/Keyboard-Input.md)
- [Window](Commands/Window.md)