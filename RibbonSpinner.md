## RibbonSpinner

In the markup file this control is called **Spinner**

**Public constructors, methods, properties and events:**

**Constructors:**

| Name                                | Description                                                  |
| ----------------------------------- | ------------------------------------------------------------ |
|                                     |                                                              |
| RibbonSpinner(RibbonStrip, uint) | Initializes a new instance of the RibbonSpinner class. |

**Methods:**

**Properties:**

| Name                                | Description                                                  |
| ----------------------------------- | ------------------------------------------------------------ |
|                                     |                                                              |
| CommandId | Get the Id; set by constructor. |
| CommandType | Get the CommandType. Before this control is in view by the UI, the CommandType is Unknown. After this control is first time in UI view the CommandType is Decimal. |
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
| RepresentativeString |  Get, Set a RepresentativeString. This value must be set in InitializeComponent. |
| DecimalValue | Get, Set a DecimalValue. |
| Increment | Get, Set a Increment. |
| MaxValue | Get, Set a maximum value. |
| MinValue | Get, Set a minimum value. |
| DecimalPlaces | Get, Set the count of decimal places. |
| FormatString | Get, Set a FormatString. |

**Events:**

| Name                                | Description                                                  |
| ----------------------------------- | ------------------------------------------------------------ |
|                                     |                                                              |
| ValueChanged | User can handle changed spinner value. |
| CreateUICommand                     | Control is created by the Ribbon Framework                   |
| DestroyUICommand                    | Control is destroyed by the Ribbon Framework                 |
