## RibbonSplitButtonGallery

In the markup file this control is called **SplitButtonGallery**

**Public constructors, methods, properties and events:**

**Constructors:**

| Name                                | Description                                                  |
| ----------------------------------- | ------------------------------------------------------------ |
|                                     |                                                              |
| RibbonSplitButtonGallery(RibbonStrip, uint) | Initializes a new instance of the RibbonSplitButtonGallery class. |

**Methods:**

| Name                                | Description                                                  |
| ----------------------------------- | ------------------------------------------------------------ |
|                                     |                                                              |
| InvalidateCategories()              | Invalidates the GalleryCategories.                           |
| InvalidateItemsSource()             | Invalidates the GalleryItemItemsSource or GalleryCommandItemsSource. |

**Properties:**

| Name                                | Description                                                  |
| ----------------------------------- | ------------------------------------------------------------ |
|                                     |                                                              |
| BooleanValue | Get, Set a BooleanValue.|
| CommandId | Get the Id; set by constructor. |
| CommandType | Get the CommandType. Before this control is in view by the UI, the CommandType is Unknown. After this control is first time in UI view the CommandType is Collection or CommandCollection. |
| Enabled | Get, Set the enabled state. |
| Name | Get, Set an optional Name. |
| Ribbon | Get the RibbonStrip (set by constructor). |
| Keytip | Get, Set a Keytip string. If Keytip is only set by Markup resource you get a value of null (nothing). |
| Label | Get, Set a Label (LabelTitle) string. If Label is only set by Markup resource you get a value of null (nothing). |
| TooltipTitle | Get, Set a TooltipTitle string. If TooltipTitle is only set by Markup resource you get a value of null (nothing). |
| TooltipDescription | Get, Set a TooltipDescription string. If TooltipDescription is only set by Markup resource you get a value of null (nothing). |
| LargeImage | Get, Set UIImage. If value is only set by Markup resource you get a value of null (nothing). |
| SmallImage | Get, Set UIImage. If value is only set by Markup resource you get a value of null (nothing). |
| LargeHighContrastImage | Get, Set UIImage. If value is only set by Markup resource you get a value of null (nothing). |
| SmallHighContrastImage | Get, Set UIImage. If value is only set by Markup resource you get a value of null (nothing). |
| Tag | Get, Set an optional Tag. |
| SelectedItem | Get, Set a SelectedItem. |
| GalleryCategories | Get a GalleryCategories. |
| GalleryItemItemsSource | Get a GalleryItemItemsSource. |
| GalleryCommandItemsSource | Get a GalleryCommandItemsSource. |

**Events:**

| Name                                | Description                                                  |
| ----------------------------------- | ------------------------------------------------------------ |
|                                     |                                                              |
| SelectedIndexChanged | User can handle changed selected item. EventArgs are GalleryItemEventArgs. |
| Preview | User can handle changed selected item. EventArgs are GalleryItemEventArgs. |
| CancelPreview | User can handle changed selected item. EventArgs are GalleryItemEventArgs. |
| CategoriesReady | Ready to fill GalleryCategories by code. |
| ItemsSourceReady | Ready to fill GalleryItemItemsSource or GalleryCommandItemsSource by code. |
| CreateUICommand                     | Control is created by the Ribbon Framework                   |
| DestroyUICommand                    | Control is destroyed by the Ribbon Framework                 |
