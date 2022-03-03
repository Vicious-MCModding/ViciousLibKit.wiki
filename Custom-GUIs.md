Yes I know like 10 billions apis exist for custom GUIs. VLK has them though because I felt like making my own.

# CustomGUIInventory
The main system uses a chest gui to function. To create a GUI, call CustomGUIInventory#newGUI. This will return a GUI instance you'll be able to use.

The GUI consists of an array of GUIElements as well as an instance of an inventory. The GUIElements handle interaction with the inventory. When an item in the inventory is clicked, the GUIElement corresponding to the slot will receive a method call depending on the click type.

Adding GUI Elements is very simple, all you need to do is call myGUI.setElement(element,index) or myGUI.setElement(element,row,column) and then if players are currently accessing the gui call myGUI.updateElement(element) to update the GUI.

# GUIElement
The GUIElement