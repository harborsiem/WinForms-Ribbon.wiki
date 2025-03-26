## RibbonToggleButton

In the markup file this control is called **ToggleButton**

**Public constructors, methods, properties and events:**

**Constructors:**

| Name                                | Description                                                  |
| ----------------------------------- | ------------------------------------------------------------ |
|                                     |                                                              |
| RibbonToggleButton(RibbonStrip, uint) | Initializes a new instance of the RibbonToggleButton class. |

**Methods:**

**Properties:**

| Name                                | Description                                                  |
| ----------------------------------- | ------------------------------------------------------------ |
|                                     |                                                              |
| BooleanValue |  Get, Set the toggle state.|
| CommandId | Get the Id; set by constructor. |
| CommandType |  Get the CommandType. Before this control is in view by the UI, the CommandType is Unknown. After this control is first time in UI view the CommandType is Boolean. |
| Enabled |  Get, Set the enabled state. |
| Name |  Get, Set an optional Name. |
| Ribbon | Get the RibbonStrip (set by constructor). |
| Keytip | Get, Set a Keytip string. If Keytip is only set by Markup resource you get a value of null (nothing). |
| Label | Get, Set a Label (LabelTitle) string. If Label is only set by Markup resource you get a value of null (nothing). |
| LabelDescription | Get, Set a LabelDescription string. (unused) If LabelDescription is only set by Markup resource you get a value of null (nothing). |
| TooltipTitle | Get, Set a TooltipTitle string. If TooltipTitle is only set by Markup resource you get a value of null (nothing). |
| TooltipDescription | Get, Set a TooltipDescription string. If TooltipDescription is only set by Markup resource you get a value of null (nothing). |
| LargeImage | Get, Set IUIImage. If value is only set by Markup resource you get a value of null (nothing). |
| SmallImage | Get, Set IUIImage. If value is only set by Markup resource you get a value of null (nothing). |
| LargeHighContrastImage | Get, Set IUIImage. If value is only set by Markup resource you get a value of null (nothing). |
| SmallHighContrastImage | Get, Set IUIImage. If value is only set by Markup resource you get a value of null (nothing). |
| Tag | Get, Set an optional Tag. |

**Events:**

| Name                                | Description                                                  |
| ----------------------------------- | ------------------------------------------------------------ |
|                                     |                                                              |
| ToggleChanged | User can handle the toggle changed event. |
| CreateUICommand                     | Control is created by the Ribbon Framework                   |
| DestroyUICommand                    | Control is destroyed by the Ribbon Framework                 |
