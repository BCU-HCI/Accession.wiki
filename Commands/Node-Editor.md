# Node Editor Commands

---

## Movement

Moves the specified node in the provided direction and amount.

Example:
`Node <INDEX> Move <DIRECTION> <AMOUNT>`

---

## Add

Opens the Node Add Context Menu on Node-Based Editors.

Example:
`Node Add`

<details>
<Summary>Child Commands</Summary>

### Select
Selects the specified item from the Node Add Context Menu.

Example:
`Select <INDEX>`

### Search
Applies changes to the Node Add Context Menu's SearchBar.

<details>
<summary>Child Commands</summary>

#### Add
Adds a word to the Node Add Context Menu's SearchBar.

Example:
`Search Add <WORD>`


#### Remove
Removes the specified amount of words from the Node Add Context Menu's SearchBar.

Example:
`Search Remove <AMOUNT>`


#### Reset
Resets the Node Add Context Menu's SearchBar.

Example:
`Search Reset`


</details>


### Scroll
Scrolls the Node Add Context Menu's Tree View in the specified direction and amount.

Example:
`Scroll <DIRECTION> <AMOUNT>`

### Close
Closes the Node Add Context Menu.

Example:
`Close`

</details>

---

## Remove
Removes the specified node from the Node Editor.

Example:
`Node <INDEX> Remove`

---

## Select
Applies changes to the Node Editor's selection set.

<details>
<summary>Child Commands</summary>

### Toggle State
Toggles the specified nodes selection state.

Example:
`Node Select <INDEX>`


### Reset
Resets the Node Editor's selection set.

Example:
`Node Select Reset`


### Move
Moves the Node Editor's selection set in the specified direction and amount.

Example:
`Node Select Move <DIRECTION> <AMOUNT>`


### Straighten
Straightens the Nodes in the Node Editor's selection set, based on their connections.

Example:
`Node select Straighten`


### Alignment
Aligns the Nodes in the Node Editor's selection set, based on the specified position.

Example:
`Node Select Alignment <POSITION>`

### Comment
Creates a Comment Node around the Node Editor's selection set.

Example:
`Node Select Comment`

</details>

---

## Compile
Compiles the Linked Blueprint, if the Node Editor is a child of a Blueprint Editor.

Example:
`Graph Compile`