TWTree props

属性 | 类型 | 默认值 | 说明 | 备注
---|---|---|---|---
tree | Array | [] | 树的结点数据 |
defaultAttrs | Object | {} | 结点默认属性 |
checkboxLinkage| Boolean | true | 选中取消复选框时，是否对他的父结点或子结点进行联动操作 | 
maxSelectCount | Number | 1 | 最多选择多少个结点 |
fnLoadData | Function | null | 加载数据的回调函数 | 
fnIsDroppable | Function | null | 拖放操作时判断当前是否可放下拖动中的元素 |
fnBeforeDrag | Function | null | 开始拖动元素时调用，返回false则停止拖放操作，返回true则继续 |
fnBeforeCheck | Function | null | 点击选中复选框时调用，返回false则停止选中复选框，返回true则继续 |
fnBeforeUncheck | Function | null | 点击取消复选框时调用，返回false则停止取消复选框，返回true则继续  |
fnBeforeSelect | Function | null | 点击选中某个结点时调用，返回false则停止选中结点，返回true则继续 |
fnBeforeExpand | Function | null | 展开目录时调用，返回false则停止展开，返回true则继续 |
fnBeforeCollpase | Function | null | 折叠目录时调用，返回false则停止折叠，返回true则继续 |
fnBeforeContextMenu | Function | null | 展示右键菜单时调用，返回false则停止展示菜单，返回true则继续 |
fnMatch | Function | null | 搜索时判断该结点是否和搜索关键词匹配的回调函数 |


TWTree events


事件 | 说明 | 备注
---|---|---
rename (node, node.title, title) | 修改结点标题 |
edit (node) | 编辑结点标题 |
quitEdit (node) | 退出编辑结点编题 |
focus (node, event) | 编辑结点标题时，输入框获得焦点 |
blur (node, event) | 编辑结点标题时，输入框失去焦点 |
input (node, event) | 编辑结点标题时，有文字输入 |
keydown (node, event) | 编辑结点标题时，有按键按下 |
keyup (node, event) | 编辑结点标题时，有按键释放 |
keypress (node, event) | 编辑结点标题时，按键按下 |
deselect (node) | 取消选择结点 |
select (node) | 选中结点 |
create (node) | 添加子结点 |
remove (node) | 删除结点 |
move (node, fromParent, fromPos, toParent, toPos) | 移动结点 |
checkboxStateChange (node, oldState, state) | 复选框状态变化 |
check (node) | 复选框选中 |
uncheck (node) | 复选框取消 |
dragStart (dragAndDrop) | 开始拖动 |
dragOver (dragAndDrop) | 拖放操作时，鼠标在某个结点上移动 |
dragEnter (dragAndDrop) | 拖放操作时，鼠标进入某个结点 |
dragEnter (dragAndDrop) | 拖放操作时，鼠标离开某个结点 |
dragEnter (dragAndDrop) | 结束拖放操作 |

TWTree methods

方法 | 说明 | 备注
---|---|---
traverse(fnDoSomething) | 遍历所有结点 |
getNode(id) | 根据id获取结点 |
getSelected() | 获取选中的结点 |
getSelectedOne() | 获取选中的第一个结点 |
setAttr(node, key, val) <br> setAttr(node, key, subKey, val) | 设置结点属性 | 
getAttr(node, key) <br> getAttr(node, key, subKey) | 获取结点属性 |
setTitle(node, title) | 设置结点标题 |
edit(node) | 使结点进入编辑模式 |
quitEdit(node) | 使结点退出编缉模式 |
getTitleElement(node) | 获取结点的DOM元素 |
focus(node) | 编辑模式时，使输入框获得焦点 |
getNewTitle(node) | 编辑模式时，获取新标题 |
deselect(node) | 取消结点的选中状态 |
select(node) | 选中结点 |
hideContextMenuOnDisplay() | 隐藏正在显示的右键菜单 |
create(node, parentNode, pos) | 为某结点添加子结点 |
remove(node) | 删除结点 |
move(node, toParent, toPos) | 移动结点 |
search(keyword) | 搜索树 |
clearSearchResult() | 清除搜索结果 |
expand(node) | 展开目录结点 |
collapse(node) | 折參目录结点 |
getNodeElement() | 获取结点的DOM元素 |
getOffset(node) | 获得结点的像素位置 |
setCheckboxState(node, state) | 设置复选框状态 |
check(node) | 选中复选框 |
uncheck(node) | 取消复选框 |
toggleCheckbox(node) | 选中或消取复选框 |
getChecked() | 获取复选框为选中的结点 |
getUndetermined() | 获取复选框状态不明确的目录结点 |
getUnchecked() | 获取复选框未被选中的结点 |
toggleDirectoryState(node) | 展开/折叠目录结点  |

TWTree node props

属性 | 类型 | 说明 | 备注
---|---|---|---
id | mixed | 唯一标识 |
title | String | 标题 |
hasChild | Boolean | 是否有子结点 |
children | Array | 子结点 |
directoryState| String | 目录结点状态 | 枚举值：expanded, collapsed, loading
checkbox.show | Boolean | 是否显示复选框 |
checkbox.disable | Boolean | 是否禁用复选框 |
checkbox.state | String | 复选框状态  | 枚举值： checked, unchecked, undetermined
style.height | String | 结点高度 | 如"2em"
style.indent | String | 相对于父结点的缩进 | 如"20px"
style.fontSize | String | 字符尺寸 | 如“12px”
style.hoverBgColor | String | 鼠标移动经过该结点时的背景色 |
style.selectedBgColor | String | 选中时的背景色 |
__.isSelected | Boolean | 是否选中 |
__.isEditing | Boolean | 是否正在编辑标题 |
__.isSearchResult | Boolean | 是否是搜索结果 |
__.isDroppable  | Boolean | 拖放操作时，是否可放下 |
__.dragOverArea | String | 拖放操作时，鼠标在该结点上的位置 | 枚举值： top, self, bottom
__.mousex | String  | 拖放操作时鼠标的位置  |
__.mousey | String  | 拖放操作时鼠标的位置  |

TWTree dragAndDrop props
属性 | 类型 | 说明 | 备注
---|---|---|---
dragNode | Object | 拖动的结点 |
overNode | Object | 拖放操作时，当前鼠标在哪个结点上 |
overArea | String | 拖放操作时，鼠标在当前结点上的位置 | 枚举值： top, self, bottom
isDroppable | Boolean | 是否可放下 |

TWTree slot
名称 | 变量 | 说明 | 备注
---|---|---|---
switcher|node|展开折叠目录及异步加载数据时的那个图标|
icon|node|图标|
checkbox|node|复选框|
title|node|标题|
extra|node|额外内容|可用来实现按钮功能
contextmenu|node|右键菜单|
drag-image|dnd|拖动结点时，跟随鼠标移动的图形|dnd见前面的dragAndDrop|
drag-arrow|dnd|拖动结点时，显示在结点标题左边的小箭头|dnd见前面的dragAndDrop|