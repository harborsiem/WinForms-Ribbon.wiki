## RibbonDropDownColorPicker

In the markup file this control is called **DropDownColorPicker**

**Public constructors, methods, properties and events:**

**Constructors:**

| Name                                | Description                                                  |
| ----------------------------------- | ------------------------------------------------------------ |
|                                     |                                                              |
| RibbonDropDownColorPicker(RibbonStrip, uint) | Initializes a new instance of the RibbonDropDownColorPicker class. |

**Methods:**

**Properties:**

| Name                                | Description                                                  |
| ----------------------------------- | ------------------------------------------------------------ |
|                                     |                                                              |
| CommandId | Get the Id; set by constructor. |
| CommandType | Get the CommandType. Before this control is in view by the UI, the CommandType is Unknown. After this control is first time in UI view the CommandType is ColorAnchor. |
| Enabled | Get, Set the enabled state. |
| Name | Get, Set an optional Name. |
| Ribbon | Get the RibbonStrip (set by constructor). |
| Keytip | Get or set a Keytip string. If Keytip is only set by Markup resource you get a value of null (nothing). |
| Label | Get or set a Label (LabelTitle) string. If Label is only set by Markup resource you get a value of null (nothing). |
| TooltipTitle | Get or set a TooltipTitle string. If TooltipTitle is only set by Markup resource you get a value of null (nothing). |
| TooltipDescription | Get or set a TooltipDescription string. If TooltipDescription is only set by Markup resource you get a value of null (nothing). |
| LargeImage | Get or set IUIImage. If value is only set by Markup resource you get a value of null (nothing). |
| SmallImage | Get or set IUIImage. If value is only set by Markup resource you get a value of null (nothing). |
| LargeHighContrastImage | Get or set IUIImage. If value is only set by Markup resource you get a value of null (nothing). |
| SmallHighContrastImage | Get or set IUIImage. If value is only set by Markup resource you get a value of null (nothing). |
| Tag | Get, Set an optional Tag. |
| AutomaticColorLabel | Get, Set Defines the label for the “Automatic” color button. |
| Color | Get, Set The selected color.|
| ColorType | Get, Set The type of selected color. Can be: NoColor, Automatic or RGB (meaning specific color). |
| MoreColorsLabel | Get, Set Defines the label for the “More colors…” button. |
| NoColorLabel | Get, Set Defines the label for the “No color” button. |
| RecentColorsCategoryLabel |  Get, Set Defines the label for the “Recent colors” category. |
| StandardColors | Get, Set Standard Colors. |
| StandardColorsCategoryLabel |  Get, Set Defines the label for the “Standard colors” category. |
| StandardColorsTooltips |  Get, Set Tooltips for “Standard colors” category. |
| ThemeColors | Get, Set an optional Tag. |
| ThemeColorsCategoryLabel |  Get, Set Defines the label for the “Theme colors” category. |
| ThemeColorsTooltips |  Get, Set Tooltips for “Theme colors” category. |

**Events:**

| Name                                | Description                                                  |
| ----------------------------------- | ------------------------------------------------------------ |
|                                     |                                                              |
| ColorChanged | User can handle changed color. EventArgs are ColorPickerEventArgs. |
| Preview | User can handle changed selected item. EventArgs are ColorPickerEventArgs. |
| CancelPreview | User can handle changed selected item. EventArgs are ColorPickerEventArgs. |
| CreateUICommand                     | Control is created by the Ribbon Framework                   |
| DestroyUICommand                    | Control is destroyed by the Ribbon Framework                 |
