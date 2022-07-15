Welcome to the UIAutomation wiki!

Short intro for UIAutomation:
https://docs.microsoft.com/en-us/dotnet/framework/ui-automation/ui-automation-overview
UIAutomation is a Microsoft accessibility framework that allows interacting with user-accessible elements (clicking buttons, sending text etc) in a programmatic way. It is the successor to the [Acc/MSAA framework](https://www.autohotkey.com/boards/viewtopic.php?t=26201).

UIAutomation framework holds the entire desktop with all the windows and controls inside a tree of elements: the root element is the Desktop itself, its children elements are all the windows (Notepad, Chrome, etc), then in turn the windows have child elements (toolbars, main content, buttons, etc) and so on.


You can view the tree with multiple different tools. This library has included two:
1) UIAViewer, which allows to inspect elements by hovering over them with your mouse
2) UIATreeInspector, which allows looking at windows statically by showing the whole tree for a window.
