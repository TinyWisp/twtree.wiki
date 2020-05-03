* [Features](#features)
* [Getting Started](#getting-started)
* API
   * [props](#twtree-props)
   * [events](#twtree-events)
   * [methods](#twtree-methods)
   * [node props](#twtree-node-props)
   * [dragAndDrop props](#twtree-draganddrop-props)
   * [slots](#twtree-slots)
* Detail
   * [method: search](#search)
   * [method: sort](#sort)
* [Demo](#demo)
* [License](#license)
* [Thanks](#thanks)

# Features
 * checkbox
 * async loading
 * drag and drop
 * context menu
 * button
 * customizable appearance

# Getting Started

 npm
 ```
   npm install twtree --save
 ```

 import the library
 ```
   import TWTree from 'twtree'
 ```

# TWTree props

Property | Type | Default | Description
---|---|---|---
tree | Array | [] | an array of nestable nodes which forms the tree
defaultAttrs | object | {} | default attributes of all nodes
checkboxLinkage| boolean | true | affect its parent and child nodes when user check/uncheck a node's checkbox
dragImageOffsetX | string | 20px | the image's horizontal position relative to the mouse pointer while the user is dragging a node
dragImageOffsetY | string | 10px | the image's vertical position relative to the mouse pointer while the user is dragging a node
animationDuration | string | 0.5s | how long the animation should take. when set to 0, the animations will be disabled
multiSelect | boolean | false | specifies whether the user is able to select multiple nodes
fnLoadData | function(node) | null | a callback function for loading data. return an array of nodes or a promise which will resolve to an array of nodes
fnIsDroppable | function(dragAndOver) | null | a callback function used to check if it is allowed to drop the dragged node presently
fnBeforeDrag | function(node) | null | returning false will cancel the action
fnBeforeCheck | function(node) | null | returning false will cancel the action
fnBeforeUncheck | function(node) | null | returning false will cancel the action
fnBeforeSelect | function(node) | null | returning false will cancel the action
fnBeforeExpand | function(node) | null | returning false will cancel the action
fnBeforeCollpase | function(node) | null | returning false will cancel the action
fnBeforeContextMenu | function(node) | null | returning false will cancel the action

# TWTree events

Event | Description
---|---
rename (node, node.title, title) | emitted when a node's title is changed
edit (node) | emitted when a node's title is switched to edit mode
quitEdit (node) | emmited when a node's title quits edit mode
focus (node, event) | emitted when focus is given to an input box
blur (node, event) | emitted when an input box lose its focus
input (node, event) | emitted when an input box is inputted
keydown (node, event) | emitted when the user is pressing a key in an input box
keyup (node, event) | emitted when the user releases a key in an input box
keypress (node, event) | emitted when the user presses a key in an input box
deselect (node) | emitted when a node is deselected
select (node) | emitted when a node is selected
click (node) | emitted when the user clicks on a node
create (node) | emitted when a node is added
remove (node) | emitted when a node is removed
move (node, fromParent, fromPos, toParent, toPos) | emitted when the user moves a node to another place
checkboxStateChange (node, oldState, state) | emitted when a node's checkbox state is changed
check (node) | emitted when the user check a node's checkbox
uncheck (node) | emitted when the user uncheck a node's checkbox
dragStart (dragAndDrop) | emitted when the user starts dragging a node
dragOver (dragAndDrop) | emmited when a node is being dragged over a node
dragEnter (dragAndDrop) | emmited when a dragged node enters a node
dragLeave (dragAndDrop) | emmited when a dragged node leaves a node
dragEnd (dragAndDrop) | emmited when a drag operation ends

# TWTree methods

Method | Description
---|---
traverse(fnDoSomething) | traverse all nodes. fnDoSomething(node)
getNode(id) | get a node by its id
getNestedTree | return a nested tree
getFlatTree | return an array that inclues all the nodes
getSelected() | return an array of nodes that are selected
getSelectedOne() | return the first one if multiple nodes are selected
setAttr(node, key, val) <br> setAttr(node, key, subKey, val) | set an attribute of a node
getAttr(node, key) <br> getAttr(node, key, subKey) | get an attribute of a node
setTitle(node, title) | set the title of a node
edit(node) | make a node's title editable
quitEdit(node) | make a node's title not editable
getTitleElement(node) | get a node's title element
focus(node) | give focus to a node's input box if its title is being editted
getNewTitle(node) | get the new title of a node when it's being editted
deselect(node) | deselect a node
select(node) | select a node
hideContextMenuOnDisplay() | hide the contextmenu
create(node, parentNode, pos) | add a node to the parentNode
remove(node) | remove a node
move(node, toParent, toPos) | move a node to a new place
search(keyword, fnMatch) <br> search(keywrod) | search all the nodes and return the nodes that match the keyword [detail](#search)
sort(node, recursive, fnCompare) <br> sort(node, recursive) | sort a node's children [detail](#sort)
clearSearchResult() | clear all the search results
expand(node) | expand a node
collapse(node) | collapse a node
toggleDirectoryState(node) | expand or collapse a directory node according its state
getNodeElement() | get the element of a node
getOffset(node) | get the node's offset position
setCheckboxState(node, state) | set the state of a checkbox
check(node) | check a node's checkbox
uncheck(node) | uncheck a node's checkbox
toggleCheckbox(node) | check or uncheck a node's checkbox according its state
getChecked() | get the checked nodes
getUndetermined() | get the undetermined nodes
getUnchecked() | get the unchecked nodes

# TWTree node props

__.xxx, which are very useful sometimes, are generated and maintained by the component automatically, and you should avoid mutating them manually. 

Property | Type | Default | Description
---|---|---|---
id | any | | unique identity
title | string | | title
hasChild | boolean | false |
children | Array | [] |
directoryState| string | expanded | the state of a directory node. alternative values：expanded, collapsed, loading
selected | boolean | false | whether is selected
checkbox.show | boolean | false | show a checkbox before the node
checkbox.disable | boolean | false | disable the checkbox
checkbox.state | string | unchecked | the state of a checkbox. alternative values： checked, unchecked, undetermined
style.height | string | 2em | the height of the node
style.indent | string | 20px | the indent related to its parent node
style.fontSize | string | 12px | font size
style.hoverBgColor | string | #e7f4f9 | background color of the node when mouse is hovering on it
style.dragOverBgColor | string | #e7f4f9 | background color of the node when another node is being dragged over it
style.selectedBgColor | string | #bae7ff | background color of the node when it is selected
__.parent | object |  |  parent node
__.path | object |  | an array of ancestor nodes
__.depth | object |  | depth
__.pos | object |  | position
__.gpos | object |  | global position
__.isVisible | boolean | | whether is visible
__.isEditing | boolean | false | whether the user is editing the title
__.isSearchResult | boolean | false | whether the node matches the keyword
__.isDroppable  | boolean | true | whether the dragged node is is able to be dropped presently
__.dragOverArea | string | null | which area the mouse is over on the node. alternative values： prev, self, next, null
__.mousex | string  | 0 | mouse's left position relative to the node element's position
__.mousey | string  | 0 | mouse's top position relative to the node element's position

![some important attributes of __](https://tinywisp.github.io/twtree/node-internal-attributes.png)

# TWTree dragAndDrop props

Property | Type | Description
---|---|---
dragNode | object | the dragged node
overNode | object | the node that mouse is over
overArea | string | which area the mouse is over on the node. alternative values： prev, self, next, null
isDroppable | boolean | wether it is droppable

# TWTree slots

Name | Bound Variables | Description
---|---|---
switcher|node|
icon|node|
checkbox|node|
title|node|
extra|node| extra content. can be used to show buttons
contextmenu|node|
drag-image|dnd| |
drag-arrow|dnd| |

![slots](https://tinywisp.github.io/twtree/slots.png)

# search
**Prototype**: search(keyword, fnMatch), search(keyword)  
**Description**: search the tree and return the matched nodes.
**Parameters**:
Name|Type|Description
---|---|---
keyword| any |
fnMatch | function(node, keyword) | optional. <br> it is a function that checks if a node matches the keyword, and it must return true or false. <br> if it is not provided and keyword is a string, the method will search the tree by nodes' titles.


# sort
**Prototype**: sort(node, recursive, fnCompare), sort(node, recursive)  
**Description**: sort a node's children using a user-defined comparison function.  
**Parameters**:
Name|Type|Description
---|---|---
node | object\|null | if it is null, the method will sort the top level nodes.
recursive | boolean |
fnCompare | function(node1, node2) | optional. <br>it is the function that compares two nodes, and it must return an integer. <br> return value meaning: <br> &nbsp;&nbsp;<0, node1 will come first. <br>&nbsp;&nbsp; >0, node2 will come first. <br> &nbsp;&nbsp;=0, the two node's positions will be left unchanged. <br> if it is not supplied, the method will sort the nodes by their titles.


# Demo

demo | source
 --- | ---
 [basic](https://tinywisp.github.io/twtree/#/example/basic) | [source](https://github.com/TinyWisp/twtree/blob/master/src/views/BasicExample.vue)
 [checkbox](https://tinywisp.github.io/twtree/#/example/checkbox) | [source](https://github.com/TinyWisp/twtree/blob/master/src/views/CheckboxExample.vue)
 [radio button](https://tinywisp.github.io/twtree/#/example/radio-button) | [source](https://github.com/TinyWisp/twtree/blob/master/src/views/RadioButtonExample.vue)
 [ansyc loading](https://tinywisp.github.io/twtree/#/example/async) | [source](https://github.com/TinyWisp/twtree/blob/master/src/views/AsyncExample.vue)
 [edit](https://tinywisp.github.io/twtree/#/example/edit) | [source](https://github.com/TinyWisp/twtree/blob/master/src/views/EditExample.vue)
 [button](https://tinywisp.github.io/twtree/#/example/button) | [source](https://github.com/TinyWisp/twtree/blob/master/src/views/ButtonExample.vue)
 [drag and drop](https://tinywisp.github.io/twtree/#/example/drag-and-drop) | [source](https://github.com/TinyWisp/twtree/blob/master/src/views/DragAndDropExample.vue)
 [context menu](https://tinywisp.github.io/twtree/#/example/contextmenu) | [source](https://github.com/TinyWisp/twtree/blob/master/src/views/ContextMenuExample.vue)
 [search](https://tinywisp.github.io/twtree/#/example/search) | [source](https://github.com/TinyWisp/twtree/blob/master/src/views/SearchExample.vue)
 [multiple select](https://tinywisp.github.io/twtree/#/example/multi-select) | [source](https://github.com/TinyWisp/twtree/blob/master/src/views/MultiSelectExample.vue)
 [sort](https://tinywisp.github.io/twtree/#/example/sort) | [source](https://github.com/TinyWisp/twtree/blob/master/src/views/SortExample.vue)
 [no root](https://tinywisp.github.io/twtree/#/example/no-root) | [source](https://github.com/TinyWisp/twtree/blob/master/src/views/NoRootExample.vue)
 [custom appearance](https://tinywisp.github.io/twtree/#/example/custom-appearance) | [source](https://github.com/TinyWisp/twtree/blob/master/src/views/CustomAppearanceExample.vue)

# License
 * MIT
 * Everyone can use it freely for commercial purpose.

# Thanks
Icons in TWTree component and these demos are from:
 *  [bytesize icons](https://github.com/danklammer/bytesize-icons)
 *  [material icons](https://github.com/danklammer/bytesize-icons)
 *  [feather icons](https://feathericons.com/)
 *  [kde](https://kde.org/)