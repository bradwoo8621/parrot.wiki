# Release Log

#### 0.5.9
let NText default delay 300ms after text changed to set value to model  
add comp: {hierarchyPublisher: func/false} attribute, call it if is a function, and pass 4 arguments(parent model, data id, event of row model, index of row model) to this function. or do nothing if is false. anyway, default behavior(call #update of parent model, to force refresh components) should be prevented if the attribute is declared.

#### 0.5.8
add a flag into component clicked, prevent the request sending in afterDidUpdate which invoked by component updating by click

#### 0.5.7
revert popover from display:'' to display:block

#### 0.5.6
let NSelect option click support deferred, use comp: {optionClick: function() {return deferred;}}

#### 0.5.5
for all popover components:  
change display:block to display:''  
add css: {popover: 'custom-popover-css'}

#### 0.5.4
let didUpdate check on loading status, same as didMount. Only for NSelect.

#### 0.5.3
add dataId as fifth parameter into validation global rule function.  
or as fourth parameter if validation rule is defined as a function directly

#### 0.5.2
fixed: when array tab has array component inside, focus lost when data changed in internal array component

#### 0.5.1
remove tabIndex when component is disabled

#### 0.5.0
NFile mobile support

#### 0.4.31
Move popover control methods to mixin.  
Fixed: lost validation listener in NFormCell, retrieve them.

#### 0.4.30
Extract Mixin popover and array component.  
Extract react lifecycle methods to component base.

#### 0.4.29
Mobile NDateTime, NSelect, NSelectTree support, there are 2 modes: backdrop or fixOnBottom

#### ~~0.4.28~~
~~Mobile original date picker and select support.~~

#### 0.4.27
Let width support string

#### 0.4.26
Fix NSelect layout in IE9/10.  

#### 0.4.25
fix: exception raised in render proxy on NSelect, NRadio, NArrayCheck since NCodeTableWrapper has not layout.

#### 0.4.24
fix the package version mistake. v0.4.22 and v0.4.23 is not published to npm successfully.

#### 0.4.23
Let cell component monitor visible attribute. In previous versions, only NFormCell monitors visible attribute.

#### 0.4.22
Fix NSelect layout in IE9/10.  
Let nodeClick only responds label click in NTree.  
Fix more row operations dropdown cannot display correct in NTable.

#### 0.4.21
Let NSelect gain focus when choose option.  
Fixed: expandLevel not effective in NTree.

#### 0.4.20
Incorrect style of NSelect in IE10, clear and drop icon aligns to left, correct is aligns to right.  
Button must click twice in firefox, change to mouseup event.

#### 0.4.19
Fixed: NTable lost error when in 2 level arrays data model

#### 0.4.18
Fix Issue: #47, #48.  
Let NTable support no data reminder

#### 0.4.17
Let NFile support the latest bootstrap-file-input (4.3.3)  
Fix: cannot keyin IME (oriental charset) in filter text of NSelect  
Fix: forbid the arrow up/down to change scroll of window when NSelect popover opened

#### 0.4.16
Let the first option be active in NSelect  
Add support for NFile in array type  
Add index header text and width constants for NTable  
Add default time wrapper and run clock option for NDateTime

#### 0.4.15
Fix comparision when text input, and set method of model interface.

#### 0.4.14
Let NSelect support up/down arrow key to navigate options, and enter key to choose option.  
Add `rowModel` as second parameter (the first is a JSON object) in rowOperation of NTable.

#### 0.4.13
Add `delay` for NFormCell, see guide of NFormCell for more information.

#### 0.4.12
Add TAB control when dialog shown, force focus to dialog when other control gain the focus.  
Add NText.TRIM to switch the auto trim for NText input, default is false. And `{comp: {trim: boolean}}` for single control.

#### 0.4.11
Fix the NSearch cannot render in view mode in table cell.  
Fix: evt.model is window when validate fired in some case

#### 0.4.10
Fix the flicking on NArrayTab when remove data from model.  
Let NTable support column.headerAlign, add into header style.  
Let NArrayTab rebuild state.tabs every render

#### 0.4.9
Set label when not defined in inline cell editor

#### 0.4.8
Set parent for validate 'table'.  
Add inputName to file.  

#### 0.4.7
Fix: lost focus when key in filter text of NSelect popup

#### 0.4.5
add instance level receiver proxy for code table  
let style of NButton can be a function

#### 0.4.4
upgrade moment-taiwan to 0.0.4  
fixed: left invalid text in datetime picker

#### 0.4.3
fix: onloading tag will not change  
remove "please select" from NSelect in view mode

#### 0.4.2
add global code table remote proxy

#### 0.4.1
Add code table remote visitor proxy.
See [Sample Code](https://github.com/bradwoo8621/parrot/wiki/Code-Table-Customized-Visitor)

#### 0.4.0
Add `$pt.ComponentConstants.CODETABLE_PARENT_VALUE_KEY` and `$pt.ComponentConstants.CODETABLE_RECEIVER_PROXY` to change the ajax behavior of codetable

#### 0.3.3
1. add `transformer` to avoid the conflict rendering in view mode of NText, because of NLabel also has attribute `convertor`. if `transformer` is defined in NText, `convertor` will be ignored.
1. add `$pt.extendCodeTable` method, let codetable class can be extended.
1. a new key `view` had been added. will apply to NLabel when any component is renderred in view mode if the default view renderer is NLabel.
1. Bugs  
    * remove the onclick from dropdown button of split button.
    * now NArrayTab can jump to the correct tab if element added or removed

#### 0.3.2
1. Fix the incorrect display value when NText with `convertor` attribute and in view mode. (Because the covertor.view function was called twice).
1. Let NSelect support an array data source again. (in 0.3.1, must be a code table object)

#### 0.3.1
1. Support asynchronous remote request when define remotely code table on NArrayCheck, NRadio, NSelect, NTree and NSelectTree.
1. Asynchronous request on code table which defined on table columns is not supported, prepare the code table data before render table.

#### 0.2.x
1. Remove NDate2 and NSelect2

#### 0.1.x
1. Let form component support view mode.  
1. Move form component registration to $pt.LayoutHelper.  
1. remove activeTabIndex from NTab/NFormTab/NArrayTab, keep active in properties.  
1. Refact NDate and NSelect, remove dependencies on bootstrap-datetimepicker and select2.
1. Remove dependencies on React-Bootstrap.
1. Upgrade React from 0.13 to 0.14, never support 0.13 from this version.
1. Remove dependency on jquery.browser

#### 0.0.5
1. Model: New API #applyCurrentToBase, #firePostChangeEvent.   
1. CodeTable: New API #listAllChildren, #listWithHierarchyKeys.  
1. ComponentBase: New API #registerToComponentCentral, #unregisterFromComponentCentral.  
1. LayoutHelper: New API #registerComponent, #unregisterComponent, #getComponent, #forceUpdate.  
1. NModalFrom: Show as floating and modal mode. Accept function for `buttons.cancel`.  
1. NText: Support format and value converter.    
1. NArrayCheck: New Component.  
1. NTree: Collapse and expand all nodes.   
1. NFormButton: Support drop down style.  
1. NTable. Support row operation buttons hide in popover of more operation button. Support operation enabled monitor.  
1. NSelectTree: New Component for supporting tree selection and multiple selection.
