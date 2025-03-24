## EventLogger

EventLogger handles COM interface IUIEventLogger

**Public constructors, methods, properties and events:**

**Constructors:**

EventLogger is initialized by RibbonStrip and is available in RibbonStrip property EventLogger.

**Methods:**

| Name                                | Description                                                  |
| ----------------------------------- | ------------------------------------------------------------ |
|                                     |                                                              |
| Attach() | User have to call Attach for firing the event. |
| Detach() | User have to call Detach to suppress firing of event. |

**Properties:**

**Events:**

| Name                                | Description                                                  |
| ----------------------------------- | ------------------------------------------------------------ |
|                                     |                                                              |
| LogEvent | User can handle logging informations. EventArgs are EventLoggerEventArgs. |
