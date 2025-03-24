## RibbonButton

In the markup file this control is called **Button**

**Public constructors, methods, properties and events:**

**Constructors:**

| Name                                | Description                                                  |
| ----------------------------------- | ------------------------------------------------------------ |
|                                     |                                                              |
| RibbonButton(RibbonStrip, uint) | Initializes a new instance of the RibbonButton class. |

**Methods:**

**Properties:**

| Name                                | Description                                                  |
| ----------------------------------- | ------------------------------------------------------------ |
|                                     |                                                              |
| CommandId | Get the Id; set by constructor. |
| CommandType | Get the CommandType. Before this control is in view by the UI, the CommandType is Unknown. After this control is first time in UI view the CommandType is Action. |
| Enabled | Get, Set the enabled state. |
| Name | Get, Set an optional Name. |
| Ribbon | Get the RibbonStrip (set by constructor).  |
| Keytip | Get or set a Keytip string. If Keytip is only set by Markup resource you get a value of null (nothing). |
| Label | Get or set a Label (LabelTitle) string. If Label is only set by Markup resource you get a value of null (nothing). |
| LabelDescription | Get or set a LabelDescription string. (unused) If LabelDescription is only set by Markup resource you get a value of null (nothing). |
| TooltipTitle | Get or set a TooltipTitle string. If TooltipTitle is only set by Markup resource you get a value of null (nothing). |
| TooltipDescription | Get or set a TooltipDescription string. If TooltipDescription is only set by Markup resource you get a value of null (nothing). |
| LargeImage | Get or set IUIImage. If value is only set by Markup resource you get a value of null (nothing). |
| SmallImage | Get or set IUIImage. If value is only set by Markup resource you get a value of null (nothing). |
| LargeHighContrastImage | Get or set IUIImage. If value is only set by Markup resource you get a value of null (nothing). |
| SmallHighContrastImage | Get or set IUIImage. If value is only set by Markup resource you get a value of null (nothing). |
| Tag |  Get, Set an optional Tag. |

**Events:**

| Name                                | Description                                                  |
| ----------------------------------- | ------------------------------------------------------------ |
|                                     |                                                              |
| Click | User can handle the click of the button.|
| CreateUICommand                     | Control is created by the Ribbon Framework                   |
| DestroyUICommand                    | Control is destroyed by the Ribbon Framework                 |
