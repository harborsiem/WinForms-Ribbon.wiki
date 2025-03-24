## RibbonTabGroup (ContextualTabs)

In the markup file this control is called **TabGroup**

**Public constructors, methods, properties and events:**

**Constructors:**

| Name                                | Description                                                  |
| ----------------------------------- | ------------------------------------------------------------ |
|                                     |                                                              |
| RibbonTabGroup(RibbonStrip, uint) | Initializes a new instance of the RibbonTabGroup class. |

**Methods:**

**Properties:**

| Name                                | Description                                                  |
| ----------------------------------- | ------------------------------------------------------------ |
|                                     |                                                              |
| CommandId | Get the Id; CommandId is set by constructor. |
| CommandType | Get the CommandType. Before this control is in view by the UI, the CommandType is Unknown. After this control is first time in UI view the CommandType is Context. |
| ContextAvailable | Get, Set ContextAvailable. |
| Name |  Get, Set an optional Name. |
| Ribbon | Get the RibbonStrip (set by constructor). |
| Keytip | Get or set a Keytip string. If Keytip is only set by Markup resource you get a value of null (nothing). |
| Label | Get or set a Label (LabelTitle) string. If Label is only set by Markup resource you get a value of null (nothing). |
| TooltipTitle | Get or set a TooltipTitle string. If TooltipTitle is only set by Markup resource you get a value of null (nothing). |
| TooltipDescription | Get or set a TooltipDescription string. If TooltipDescription is only set by Markup resource you get a value of null (nothing). |
| Tag |  Get, Set an optional Tag. |

**Events:**

| Name                                | Description                                                  |
| ----------------------------------- | ------------------------------------------------------------ |
|                                     |                                                              |
| CreateUICommand                     | Control is created by the Ribbon Framework                   |
| DestroyUICommand                    | Control is destroyed by the Ribbon Framework                 |
