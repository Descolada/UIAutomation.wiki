# What is the tree
The UIAutomation framework holds the entire desktop with all the windows and controls inside a big tree of consisting of elements. At the top is the root element: the Desktop itself. The Desktop elements direct are all the windows (Notepad, Chrome, etc), then in turn the windows have child elements (toolbars, main content, buttons, etc) and so on.

The UIAutomation tree is not a fixed structure. For example if a window closes, its element with all its child elements are destroyed. When a webpage reloads or navigates to a new page, the tree for the browser window also updates with the changes. Sometimes parts of the tree are not available right away, but only constructed when the client needs them (for example hovers over the element with the mouse).

Accessing the whole tree is usually undesirable because it contains thousands of elements, and searching through it for our elements of interest might take a very long time. Usually we try to get a part of the tree, for example a window element.

# Accessing the tree
There are multiple ways of getting elements from the tree, and here we go over some of the more important ones. To access the tree, we first need the UIA_Interface object. We can do that by calling the `UIA_Interface()` function which returns us exactly that. Usually we assign it to a variable for easier access: `UIA := UIA_Interface()`
## GetRootElement
UIA_Interface.GetRootElement()
Calling `UIA.GetRootElement` will get us the root, or Desktop element. This contains the whole desktop. If there are multiple desktops, then only the currently visible one is accessible.
## ElementFromHandle
UIA_Interface.ElementFromHandle(hwnd, activateChromiumAccessibility=False)
ElementFromHandle takes two arguments:
1) hwnd: this is the handle for the window of interest, and it is returned for example by the WinExist function. So to get the element for the Notepad window, we might do `notepadEl := UIA.ElementFromHandle(WinExist("ahk_exe notepad.exe"))`
2) activateChromiumAccessibility: some windows are actually web applications based on Chromium, the same thing Chrome and Edge browsers are based upon. Sometimes they do not activate accessibility for UIA automatically, so the ElementFromHandle might need to send additional signals to the window. If activateChromiumAccessibility is set to True then it does that, by default it is set to False.
## ElementFromPoint
UIA_Interface.ElementFromPoint(x="", y="", activateChromiumAccessibility=False)
ElementFromPoint does what the name suggests: gets an element from screen coordinates. If no coordinates are provided, the current mouse position is used. activateChromiumAccessibility does the same as in ElementFromHandle.
NB! AutoHotkey MouseGetPos returns coordinates by default relative to the active window. Make sure to change that to screen coordinates with `CoordMode, Mouse, Screen`
## SmallestElementFromPoint
UIA_Interface.SmallestElementFromPoint(x="", y="", activateChromiumAccessibility=False, windowEl="")
Gets ElementFromPoint and filters out the smallest child element that is under the point. If windowEl (element for the window under the point) is provided, then a deep search is performed for the smallest element, iterating over all the elements in the window to find the smallest one under the point (this might be very slow in large trees).
## GetFocusedElement
UIA_Interface.GetFocusedElement()
Retrieves the element that has the input focus, like a textbox or a button. The element might still have child elements as well.
## ElementFromIAccessible
UIA_Interface.ElementFromIAccessible(IAcc, childId=0)
Gets an element from a MSAA/Acc object (the predecessor for UIA). Currently this is not working.

# Moving around in the tree
Moving from one element to another inside the tree can generally be done in two ways: either using Find methods from UIA_Element object, or walking the tree with a TreeWalker. A more comprehensive explanation is provided in the UIA_Element and TreeWalker sections in this Wiki.