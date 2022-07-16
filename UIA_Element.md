An element is a small subtree of the whole UIA tree. An element can be a control like a Button, Edit, CheckBox, which can have children of its own. For example a Button element may have a child for an image or text inside the button. An element can also simply be a container for other elements, like a Pane or Table.

# Properties
Information about an element can be accessed through properties. There are two types of properties: element properties and control pattern properties. 
## Element properties
The automation element properties consist of a common set of properties, such as Name, AcceleratorKey, and ClassName, that are exposed by all UIAutomation elements, regardless of the control type. Usually element properties do not change (eg the name stays the same).
### List of element properties
> Exists*, Value*, ProcessId, ControlType, LocalizedControlType, Name, AcceleratorKey, AccessKey, HasKeyboardFocus, IsKeyboardFocusable, IsEnabled, AutomationId, ClassName, HelpText, Culture, IsControlElement, IsContentElement, IsPassword, NativeWindowHandle, ItemType, Orientation, FrameworkId, IsRequiredForForm, ItemStatus, BoundingRectangle, LabeledBy, AriaRole, AriaProperties, IsDataValidForForm, ControllerFor, DescribedBy, FlowsTo, ProviderDescription

\* Exists and Value are custom properties of UIA_Interface, that are not present in the original set of properties. Value uses the ValuePattern to get or set the current value (`element.Value` or `element.Value := "new value"`). Exists checks whether the element exists or not.

Most of the properties are words or numbers, but some return objects:
1) BoundingRectangle returns an object containing the left, top, right, and bottom boundaries of the element in screen coordinates. They can be accessed with `BoundingRectangle .l, BoundingRectangle.t, BoundingRectangle.r, BoundingRectangle.b`. An easier way to get the coordinates is the GetCurrentPos method.
2) LabeledBy returns an element
3) ControllerFor, DescribedBy, FlowsTo return an array of elements

Properties can be accessed with `element.Property` which is the same as `element.CurrentProperty`:
```
element := UIA.ElementFromHandle(WinExist("Notepad"))
MsgBox, % element.Name
```

For cached properties, the property name needs to be preceded by "Cached": `element.CachedName`

## Control pattern properties
Control pattern properties are supported for elements which have a particular control pattern available. Each control pattern has a corresponding set of control pattern properties that the control must expose. For example, a control that supports the GridPattern should have the ColumnCount and RowCount properties, or ValuePattern has the Value property. Most control pattern properties are dynamic values (they might change with user interaction).

Control pattern properties are accessible with the elements GetCurrentPropertyValue or GetCachedPropertyValue methods.
To use the GetCurrentPropertyValue, we need to provide the name or id of the property. These kinds of enumerations (a pair of a name and a corresponding id) are available in the UIA_Enum class. 

To find the property ids, open the UIA_Interface.ahk file and search for `module UIA_PropertyIds`. There we see that for example UIA_NamePropertyId corresponds to the id 30005.
We have a few ways available to GetCurrentPropertyValue of a property:
1) `element.RangeValueValue` - although UIA originally intended these properties to be accessed with GetCurrentPropertyValue, UIA_Interface.ahk also allows accessing them like normal element properties
2) `element.GetCurrentPropertyValue("Name")` - we can provide the property name to get the value
3) `element.GetCurrentPropertyValue(30005)` - we can provide the id numeric value directly
4) `element.GetCurrentPropertyValue(UIA_Enum.UIA_NamePropertyId)` - gets the id from the UIA_Enum class
5) `element.GetCurrentPropertyValue(UIA_Enum.UIA_PropertyId("Name"))` - gets the id from the name using the UIA_Enum UIA_PropertyId method

### List of control pattern properties
> RuntimeId, BoundingRectangle, ProcessId, ControlType, LocalizedControlType, Name, AcceleratorKey, AccessKey, HasKeyboardFocus, IsKeyboardFocusable, IsEnabled, AutomationId, ClassName, HelpText, ClickablePoint, Culture, IsControlElement, IsContentElement, LabeledBy, IsPassword, NativeWindowHandle, ItemType, IsOffscreen, Orientation, FrameworkId, IsRequiredForForm, ItemStatus, IsDockPatternAvailable, IsExpandCollapsePatternAvailable, IsGridItemPatternAvailable, IsGridPatternAvailable, IsInvokePatternAvailable, IsMultipleViewPatternAvailable, IsRangeValuePatternAvailable, IsScrollPatternAvailable, IsScrollItemPatternAvailable, IsSelectionItemPatternAvailable, IsSelectionPatternAvailable, IsTablePatternAvailable, IsTableItemPatternAvailable, IsTextPatternAvailable, IsTogglePatternAvailable, IsTransformPatternAvailable, IsValuePatternAvailable, IsWindowPatternAvailable, ValueValue, ValueIsReadOnly, RangeValueValue, RangeValueIsReadOnly, RangeValueMinimum, RangeValueMaximum, RangeValueLargeChange, RangeValueSmallChange, ScrollHorizontalScrollPercent, ScrollHorizontalViewSize, ScrollVerticalScrollPercent, ScrollVerticalViewSize, ScrollHorizontallyScrollable, ScrollVerticallyScrollable, SelectionSelection, SelectionCanSelectMultiple, SelectionIsSelectionRequired, GridRowCount, GridColumnCount, GridItemRow, GridItemColumn, GridItemRowSpan, GridItemColumnSpan, GridItemContainingGrid, DockDockPosition, ExpandCollapseExpandCollapseState, MultipleViewCurrentView, MultipleViewSupportedViews, WindowCanMaximize, WindowCanMinimize, WindowWindowVisualState, WindowWindowInteractionState, WindowIsModal, WindowIsTopmost, SelectionItemIsSelected, SelectionItemSelectionContainer, TableRowHeaders, TableColumnHeaders, TableRowOrColumnMajor, TableItemRowHeaderItems, TableItemColumnHeaderItems, ToggleToggleState, TransformCanMove, TransformCanResize, TransformCanRotate, IsLegacyIAccessiblePatternAvailable, LegacyIAccessibleChildId, LegacyIAccessibleName, LegacyIAccessibleValue, LegacyIAccessibleDescription, LegacyIAccessibleRole, LegacyIAccessibleState, LegacyIAccessibleHelp, LegacyIAccessibleKeyboardShortcut, LegacyIAccessibleSelection, LegacyIAccessibleDefaultAction, AriaRole, AriaProperties, IsDataValidForForm, ControllerFor, DescribedBy, FlowsTo, ProviderDescription, IsItemContainerPatternAvailable, IsVirtualizedItemPatternAvailable, IsSynchronizedInputPatternAvailable, OptimizeForVisualContent, IsObjectModelPatternAvailable, AnnotationAnnotationTypeId, AnnotationAnnotationTypeName, AnnotationAuthor, AnnotationDateTime, AnnotationTarget, IsAnnotationPatternAvailable, IsTextPattern2Available, StylesStyleId, StylesStyleName, StylesFillColor, StylesFillPatternStyle, StylesShape, StylesFillPatternColor, StylesExtendedProperties, IsStylesPatternAvailable, IsSpreadsheetPatternAvailable, SpreadsheetItemFormula, SpreadsheetItemAnnotationObjects, SpreadsheetItemAnnotationTypes, IsSpreadsheetItemPatternAvailable, Transform2CanZoom, IsTransformPattern2Available, LiveSetting, IsTextChildPatternAvailable, IsDragPatternAvailable, DragIsGrabbed, DragDropEffect, DragDropEffects, IsDropTargetPatternAvailable, DropTargetDropTargetEffect, DropTargetDropTargetEffects, DragGrabbedItems, Transform2ZoomLevel, Transform2ZoomMinimum, Transform2ZoomMaximum, FlowsFrom, IsTextEditPatternAvailable, IsPeripheral, IsCustomNavigationPatternAvailable, PositionInSet, SizeOfSet, Level, AnnotationTypes, AnnotationObjects, LandmarkType, LocalizedLandmarkType, FullDescription, FillColor, OutlineColor, FillType, VisualEffects, OutlineThickness, CenterPoint, Rotation, Size, IsSelectionPattern2Available, Selection2FirstSelectedItem, Selection2LastSelectedItem, Selection2CurrentSelectedItem, Selection2ItemCount, IsDialog:30174

# Methods
Every element has methods available to interact with the element (in limited ways, most interaction is done with patterns), to get properties, and to find next elements of interest.
## Interaction methods
The following are methods of interaction available for every element. More specific ways of interaction (eg. setting values, toggling etc) are done with patterns.
### SetFocus
SetFocus() sets focus to the element. This usually also activates the window
### SetValue
SetValue(val, pattern="") sets the value of the element using ValuePattern or LegacyIAccessible by default. A specific pattern can be specified (eg RangeValuePattern).
### Click
Click(WhichButtonOrSleepTime="", ClickCountAndSleepTime=1, DownOrUp="", Relative="")
* Click the element using one of the available click-like methods (InvokePattern Invoke(), TogglePattern Toggle(), ExpandCollapsePattern Expand() or Collapse() (depending on the state of the element), SelectionItemPattern Select(), or LegacyIAccessible DoDefaultAction()), in which case ClickCount is ignored. 
* If WhichButton is specified (for example "left", "right") then the AutoHotkey Click function will be used to click the center of the element.
* If WhichButton is a number, then Sleep will be called with that number. Eg Click(200) will sleep 200ms after clicking
* If ClickCountAndSleepTime is a number >=10, then Sleep will be called with that number. To click 10+ times and sleep after, specify "ClickCount SleepTime". Ex: Click("left", 200) will sleep 200ms after clicking. Ex: Click("left", "20 200") will left-click 20 times and then sleep 200ms.
* If Relative is "Rel" or "Relative" then X and Y coordinates are treated as offsets from the current mouse position. Otherwise it expects offset values for both X and Y (eg "-5 10" would offset X by -5 and Y by +10).
### ControlClick
ControlClick(WinTitleOrSleepTime="", WinTextOrSleepTime="", WhichButton="", ClickCount="", Options="", ExcludeTitle="", ExcludeText="")
ControlClicks the element after getting relative coordinates with GetClickablePointRelativeTo("window"). 
Specifying WinTitle makes the function faster, since it bypasses getting the Hwnd from the element. 
If WinTitle or WinText is a number, then Sleep will be called with that number of milliseconds. Ex: ControlClick(200) will sleep 200ms after clicking. Same for ControlClick("ahk_id 12345", 200)

## Property methods
### GetRuntimeId
GetRuntimeId() gets an array containing an unique identifier for the current instance of the element. If the element is destroyed and created again, then this value will change.
### GetCurrentPropertyValue
GetCurrentPropertyValue(propertyId) retrieves the current value of a property for this element.
### GetCurrentPattern
GetCurrentPattern(pattern) retrieves a UIA_Pattern object of the specified control pattern on this element. If a full pattern name is specified then that exact version will be used (eg "TextPattern" will return a UIA_TextPattern object), otherwise the highest version will be used (eg "Text" might return UIA_TextPattern2 if it is available). usedPattern will be set to the actual string used to look for the pattern (used mostly for debugging purposes).
### GetClickablePoint
GetClickablePoint() retrieves the physical screen coordinates of a point on the element that can be clicked. Not every element is clickable, and some elements may have mechanisms to imitate being "clickable" (for example in webpages Javascript can be used to make text clickable) but not have a clickable point available.
### GetClickablePointRelativeTo
GetClickablePointRelativeTo(relativeTo="") is a wrapper for GetClickablePoint(), where additionally the coordinates are converted to relative coordinates. relativeTo can be window, screen or client, default is A_CoordModeMouse
### GetParentHwnd
GetParentHwnd() gets the parent window handle from the element.
### GetCurrentPos
GetCurrentPos(relativeTo="") returns an object containing the x, y coordinates and width and height for the element: {x:x coordinate, y:y coordinate, w:width, h:height}. relativeTo can be client, window or screen, default is A_CoordModeMouse.

## Find/Wait methods
### FindFirst
FindFirst(c="", scope=0x4) retrieves the first child or descendant element that matches the specified condition. To learn more about conditions, check out the relevant section in this Wiki. scope must be one of TreeScope enumerations (default is TreeScope_Descendants := 0x4). 
### FindAll
FindAll(c="", scope=0x4) returns all UI Automation elements that satisfy the specified condition. scope must be one of TreeScope enums (default is TreeScope_Descendants := 0x4).
### FindFirstBy
FindFirstBy(expr, scope=0x4, matchMode=3, caseSensitive=True) uses FindFirst, but creates the condition from an expression.

	expr: 
		Takes a value in the form of "PropertyId=matchvalue" to match a specific property with the value matchValue. PropertyId can be most properties from UIA_Enum.UIA_PropertyId method (for example Name, ControlType, AutomationId etc). 
			
		Example1: "Name=Username:" would use FindFirst with UIA_Enum.UIA_NamePropertyId matching the name "Username:"
		Example2: "ControlType=Button would FindFirst using UIA_Enum.UIA_ControlTypePropertyId and matching for UIA_Enum.UIA_ButtonControlTypeId. Alternatively "ControlType=50000" can be used (direct value for UIA_ButtonControlTypeId which is 50000)
			
		Criteria can be combined with AND, OR, &&, ||:
		Example3: "Name=Username: AND ControlType=Button" would FindFirst an element with the name property of "Username:" and control type of button.

		Flags can be modified for each individual condition by specifying FLAGS=n after the condition (and before and/or operator). 0=no flags; 1=ignore case (case insensitive matching); 2=match substring; 3=ignore case and match substring

		If matchMode==3 or matching substrings is supported (Windows 10 17763 and above) and matchMode==2, then parentheses are supported. 
			Otherwise parenthesis are not supported, and criteria are evaluated left to right, so "a AND b OR c" would be evaluated as "(a and b) or c".
			
		Negation can be specified with NOT:
		Example4: "NOT ControlType=Edit" would return the first element that is not an edit element
		
	scope:
		Scope by default is UIA_TreeScope_Descendants. 
		
	matchMode:
		If using Name PropertyId as a criteria, this follows the SetTitleMatchMode scheme: 
			1=name must must start with the specified name
			2=can contain anywhere
			3=exact match
			RegEx=using regular expression. In this case the Name can't be empty.
		
	caseSensitive:
		If matching for a string, this will specify case-sensitivity.

# Patterns