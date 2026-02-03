# Dock Manager Specification 

### Contents

1. [Revision History](#revision-history)
2. [Overview](#overview)
3. [User Stories](#user-stories)
    1. [End User Experience](#end-user-experience)
    2. [Developer Experience](#developer-experience)
4. [Functionality](#functionality)
    1. [User Interface](#user-interface)
    2. [Globalization/Localization](#globalization)
    3. [Navigation](#navigation)
    4. [API](#api)
5. [Acceptance criteria](#acceptance)
6. [Accessibility](#accessibility)
7. [Internationalization](#i18n)
8. [Assumptions and Limitations](#assumptions-and-limitations)
9. [Test Scenarios](#test-scenarios)
10. [References](#references)

- [ ] Konstantin Dinev  | Date:
- [ ] Radoslav Mirchev  | Date:
- [ ] Svilen Dimchevski | Date:

## <a name='revision-history'>1. Revision History</a>

| Version   | User             | Date              | Notes                    |
| --------: | ---------------- | ----------------- | ------------------------ |
| 0.1       | Stefan Ivanov    | Oct 11, 2019      | Initial draft            |
| 0.2       | Diyan Dimitrov   | Aug 25, 2020      | API spec                 |
| 0.3       | Diyan Dimitrov   | Oct 30, 2020      | Update API spec          |
| 0.4       | Dimitar Dimitrov | Nov 24, 2020      | Localization             |
| 0.5       | Diyan Dimitrov   | Aug 11, 2021      | CSS Parts                |
| 0.5       | Ivaylo Barakov   | Aug 30, 2023      | Moved spec from igniteui |
| 0.6       | Ivaylo Barakov   | Sep 12, 2023      | Update API section       |

## <a name='revision-history'>2. Overview</a>
The Dock Manager provides a framework for complex layouts splitting the view into multiple smaller ones. This can be done recursively in order to create arbitrary layouts that can be manipulated and adjusted at runtime.

## <a name='user-stories'>3. User Stories</a>

### <a name='end-user-stories'>End User Stories</a>
As an end user:
* I want to be able to dock a pane to the left, right, top, or bottom to any level of nesting including the global/root one.
* I want to split my full-screen window in left and right pane in order to compare document versions.
* I want to dock a real-time log pane at the bottom of my window.
* I want to dock a pane with commands and operations to the top of my window similar to the MS Office Ribbon.
* I expect a visual indication (joystick) about the available positions to dock panes that is contextual to the pane over which my cursor currently is positioned.
* I want to be able to maximize/minimize a pane.
* I expect to be able to have multiple tabbed views for a certain pane.
* I expect to be able to iterate through the tabs of a pane by pressing the Ctrl+F6/Shift+Ctrl+F6 key (Cmd to replace Ctrl on a Mac). Upon reaching the last tab of a pane pressing Ctrl+F6 would take me to the next pane. Upon reaching the first tab of a pane pressing the Shift+Ctrl+F6 would take me to the previous pane.
* I expect to be able to iterate through the dock manager windows by pressing the Alt+F6/Alt+Ctrl+F6 key.
* I want to be able to reorder the tabs in a pane via drag and drop.
* I want to list all tabs of a pane that are not visible in a dropdown when the total amount of tabs cannot be fit in the width available.

![](https://i.ibb.co/wwzSHR1/Many-Tabs.png)

* I want to stash all the panes that I don't need at the moment in a tray. 
* I want to pin a docked pane, which would send it (including all the tabs it may have) to the tray for that pane.
* I want to open the tray and unpin a certain pane (with all the tabs it may have) to bring it to its last docked position or float it.
* I want to close a pane (docked or floating), which would remove it from the dock manager layout, including all the tabs it may have.
* I want to open the tray and drag an item to a destination pane and dock it to a certain position.
* I want to open/close the tray area similar to how a navigation drawer may slide in and out.
* I want to be able to resize the tray by dragging its border towards the panes adjacent to it.
* I expect that if I close my application and open it again, it would show the last layout I have created.
* I want to be able to save my layout so that I can apply it later and use it again.
* I expect that if I have a layout and load another one the panes in my current layout will be taken and docked accordingly to the newly loaded one respecting the tree structure depicting the organization of panes.
* I want to move the splitting border between two panes to change their relative sizes. 
* I want to move the splitting border between a pane and a split-pane which will cause the window to force the resizing of its children accordingly.
* When moving the splitting border causes a pane to not be able to fit its visible tabs anymore, I expect the active tab to move to the first position so that it is always visible and the tab that comes last to be removed as a tab and appear in a dropdown. On the contrary, if moving the splitting border makes more space in a pane for a tab, the last tab that got moved to the dropdown will be moved back in as a tab.

![](https://i.ibb.co/wwzSHR1/Many-Tabs.png)

* I want to take a pane and float it on top of all others.
* I want to take a floating pane and drag it outside the dock manager/browser window.
* I want to list all applicable actions for a pane in a dropdown that is shown from an action icon.

![](https://i.ibb.co/w6W3PB4/Many-Actions.png)

* I want to dock a pane as a tab of another view without splitting the content area.
* I expect a dialog that would list all the panes in the dock manager and let me navigate between them choosing which on to move my focus to in the end.
* I want to double click a pane header in order to maximize it or restore it to its original size once maximized.
* I want to double click a pane header while holding a modifier key CTRL/CMD in order to float it or dock it to its original place once floated.

### <a name='developer-stories'>Developer Stories</a>
As a developer:
* I want to define a tree structure that defines the hierarchy of my panes.
* I want to define relative proportions for the area that siblings occupy from a certain pane.
* I want to be able to dock panes programmatically by making changes to the tree.
* I want to be able to persist the organization of panes and load it next time that the dock manager is opened.
* I want to be able to exclude certain panes from the organization upon persisting it.
* I want to be able to define a special content pane (document content), which would be the main one and cannot be unpinned/minimized/sent to the tray. Its tabs are positioned at the top of the window unlike panes that have tabs at the bottom.

![](https://i.ibb.co/c3g3Vkh/Document-Tab.png)

* I want to be able to freeze/unfreeze tabs in the document pane via pin/unpin action icon which would keep them in view under any circumstances - if necessary multiple rows of frozen tabs will be shown with the ones not frozen filling up the available space.
* I expect that it is easy to distinguish the document area from the docked panes i.e. document area has tabs at the top, while for a pane they are always rendered at the bottom.
* I want to be able to unpin and pin panes programatically.
* I want to be able to determine whether an action (unpin, close etc.)on a given pane affects all its child panes recursively (default) or affects just the parent and makes its former children into present siblings.
* I want to be able to set a certain pane as floatable which will make it appear above all others programmatically.
* I want to be able to close a certain pane programmatically persisting its state upon closing e.g. pinned/unpinned.
* I want to load a set of documents each in its own tab for a certain pane.
* I expect that each tab sizes according to the document name it has to display.
* I expect to have a tray, which can be opened or closed and it comes out of the box.
* I expect to have a suggestive layout visualization (joystick), which shows all possible docking action and it comes out of the box.
* I want to be able to define allowable docking positions for a give pane, by default it can be docked in all directions.
* I want to be able to freeze the arrangement of panes so that the user cannot resize or rearrange them but may only flip through the tabs in a certain pane and browse the document that it displays.
* I want to be able to set a minimum width and height values for every pane of the dock manager.
* I expect to be provided with a template for the tab name that by default displays only text allowing icons or images to be added to it.
* I expect to be provided with a template for the pane name that by default displays only text allowing icons or images to be added to it.
* I want to be able to change the language of all strings shown in context menus, tooltips, etc. and/or provide custom strings for each of them

## <a name='functionality'>4. Functionality</a>

### <a name='user-interface'>User Interface</a>

**Design Hands-Off:**

![](https://i.ibb.co/3MZn2js/Main-Pane.png)
![](https://i.ibb.co/kcxvPW3/Screenshot-2021-01-12-at-18-08-09.png)
[Handoff for Navigator](https://app.zeplin.io/project/5e1dc49b8d4208bda9a22acf/screen/5ffdc9bd264aa8161d0a20fe)

### <a name='globalization'>Globalization/Localization</a>

The Dock Manager component supports localizing the strings shown in the context menus, tooltips and aria attributes. By default the Dock Manager detects the language of the page by searching for a `lang` attribute on any of its parents. If the `lang` attribute is not set or is set to a value which the Dock Manager does not support, the default language used is English(`en`). The Dock Manager exposes `resourceStrings` property which allows the user to modify the strings. If the `resourceStrings` property is set by the user, the Dock Manager will use it no matter what `lang` attribute is set.

The Dock Manager provides built-in localized strings for the following languages: English(`en`), Japanese(`jp`), Korean(`ko`) and Spanish(`es`). In order to provide resource strings for another language use the `addResourceStrings(language, resourceStrings)` method where `language` is the custom string that has to be set to the `lang` attribute and `resourceStrings` is an implementation of `IgcDockManagerResourceStrings` containing all custom resource strings.

### <a name='api'>API Reference</a>

### Component

#### `<igc-dockmanager>`

A powerful, flexible dock manager component for laying out, docking, undocking, pinning, and floating panes of content.

**Tag Name:** `igc-dockmanager`

**Module Import:**
```typescript
import { defineComponents, IgcDockManagerComponent } from 'igniteui-dockmanager';

defineComponents(IgcDockManagerComponent);
```

### Properties

#### Layout and Configuration

##### `layout`
- **Type:** `IgcDockManagerLayout`
- **Description:** The layout configuration of the Dock Manager. Defines the structure of panes, including root pane, floating panes, and their relationships.

##### `activePane`
- **Type:** `IgcContentPane | null`
- **Default:** `null`
- **Description:** Determines the active content pane. The active pane typically has focus and may be visually highlighted.

##### `maximizedPane`
- **Type:** `IgcContentPane | IgcSplitPane | IgcTabGroupPane`
- **Description:** Determines the pane that is currently maximized. When set, the specified pane fills the entire dock manager area.

#### Docking Behavior

##### `allowInnerDock`
- **Type:** `boolean`
- **Default:** `true`
- **Description:** Whether docking inside a pane is allowed. When true, panes can be docked into other panes to create nested layouts.

##### `allowSplitterDock`
- **Type:** `boolean`
- **Default:** `false`
- **Description:** Whether docking over splitter is allowed. Enables docking directly in a split pane by dragging a pane over one of its splitters.

##### `allowRootDock`
- **Type:** `boolean`
- **Default:** `true`
- **Description:** Determines whether docking into the root-level pane is allowed. When set to true (default), panes can be docked directly into the root container. This is done by creating a new root pane and repositioning the existing root pane as a sibling to the newly docked content pane.

##### `proximityDock`
- **Type:** `boolean`
- **Default:** `false`
- **Description:** Determines whether docking indicators are displayed based on proximity while docking.

##### `useFixedSizeOnDock`
- **Type:** `'none' | 'vertical' | 'horizontal' | 'both'`
- **Default:** `'none'`
- **Description:** Specifies which docking orientations should apply the `FixedSize` sizing mode when panes are dynamically created via docking. This setting affects only dynamically created panes via user docking actions. It does not apply to programmatically created panes or layout restorations.

#### Pane Actions

##### `allowMaximize`
- **Type:** `boolean`
- **Default:** `true`
- **Description:** Whether maximize action button is displayed for the panes.

##### `closeBehavior`
- **Type:** `PaneActionBehavior`
- **Default:** `'allPanes'`
- **Description:** Which panes get affected by close operations. Determines whether clicking the close button closes only the selected pane or all panes in a tab group.

##### `unpinBehavior`
- **Type:** `PaneActionBehavior`
- **Default:** `'allPanes'`
- **Description:** Determines which panes are affected by particular pane action such as closing or unpinning. Controls whether the selected pane or all panes are unpinned when clicking the unpin button.

#### Floating Panes

##### `allowFloatingPanesResize`
- **Type:** `boolean`
- **Default:** `true`
- **Description:** Whether floating panes can be resized.

##### `containedInBoundaries`
- **Type:** `boolean`
- **Default:** `false`
- **Description:** Whether pane dragging stops when any of the pane's sides goes outside the DockManager's bounds. When true, floating panes are constrained within the dock manager boundaries.

#### Visual Behavior

##### `showPaneHeaders`
- **Type:** `'always' | 'onHoverOnly'`
- **Default:** `'always'`
- **Description:** Determines when to display the pane headers - always or on hover of the pane.

##### `showHeaderIconOnHover`
- **Type:** `'none' | 'closeOnly' | 'moreOptionsOnly' | 'all'`
- **Default:** `'none'`
- **Description:** Which header icons are shown on hover. Controls the visibility behavior of header action buttons.

##### `enableDragCursor`
- **Type:** `boolean`
- **Default:** `false`
- **Description:** Enables changing the mouse cursor when hovering over a tab or pane header. When set to true, the cursor changes from the default to pointer, indicating that the header can be dragged (e.g., to dock or float the pane).

#### Auto-scrolling

##### `autoScrollConfig`
- **Type:** `{ edgeThreshold: number, scrollSpeed: number }`
- **Default:** `{ edgeThreshold: 20, scrollSpeed: 15 }`
- **Description:** Configuration for edge auto-scrolling behavior during drag & resize operations.
  - `edgeThreshold`: Distance in pixels from the container's edge that triggers scrolling.
  - `scrollSpeed`: Number of pixels to scroll per interval (affects scroll rate).

#### Keyboard Navigation

##### `disableKeyboardNavigation`
- **Type:** `boolean`
- **Default:** `false`
- **Description:** Disables all keyboard navigation within the dock manager.

#### Localization

##### `resourceStrings`
- **Type:** `IgcDockManagerResourceStrings | undefined`
- **Description:** The resource strings of the dock manager. Used for localizing UI text. In version 2.0+, localization should be configured using the `igniteui-i18n-core` package instead of this property.

#### Context Menu

##### `contextMenuPosition`
- **Type:** `ContextMenuPosition`
- **Description:** Position to open the context menu.

#### Internal/Advanced Properties

##### `dropPosition`
- **Type:** `IgcDockManagerPoint`
- **Description:** The drop position (pane) when docking.

##### `draggedPane`
- **Type:** `IgcContentPane | IgcSplitPane | IgcTabGroupPane | null`
- **Description:** Determines the pane that is currently dragged.

##### `direction`
- **Type:** `string` (readonly)
- **Description:** Gets the direction of the Dock Manager (ltr/rtl).

##### `isValidDrop`
- **Type:** `boolean`
- **Description:** Whether the last drop/drag target was valid.

### Methods

#### `dropPane(): Promise<boolean>`
Completes the drop operation for the currently dragged pane.

**Returns:** Promise that resolves to true if the drop was successful, false otherwise.

#### `removePane(pane: IgcDockManagerPane): Promise<void>`
Removes a pane from the layout.

**Parameters:**
- `pane`: The pane to remove from the layout.

**Returns:** Promise that resolves when the pane is removed.

#### `focusPane(contentId: string): Promise<void>`
Sets focus to a specific content pane by its ID.

**Parameters:**
- `contentId`: The ID of the content pane to focus.

**Returns:** Promise that resolves when the pane receives focus.

#### `scrollPaneIntoView(pane: IgcDockManagerPane): void`
Scrolls a pane into view within the dock manager container.

**Parameters:**
- `pane`: The pane to scroll into view.

#### `getDockedPanesContainerRect(): DOMRect | undefined`
Gets the bounding rectangle of the docked panes container.

**Returns:** The DOMRect of the container, or undefined if not available.

#### `focusElement(): void`
Sets focus to the dock manager element.

### Events

All events are `CustomEvent` instances that can be listened to using standard DOM event listeners or framework-specific event binding.

#### Dock manager events

##### `activePaneChanged`
- **Type:** `CustomEvent<IgcActivePaneEventArgs>`
- **Description:** Emitted when the active content pane changes.

**Event Args:**
```typescript
interface IgcActivePaneEventArgs {
  oldPane: IgcContentPane | null;
  newPane: IgcContentPane | null;
}
```

##### `layoutChange`
- **Type:** `CustomEvent`
- **Description:** Emitted after the layout has been programmatically updated.

#### Pane Events

##### `paneClose`
- **Type:** `CustomEvent<IgcPaneCloseEventArgs>`
- **Description:** Emitted when a pane is closed. Can be cancelled to prevent closing.

##### `panePinnedToggle`
- **Type:** `CustomEvent<IgcPanePinnedEventArgs>`
- **Description:** Emitted when a pane is pinned or unpinned. Can be cancelled to prevent the pin state change.

##### `paneScroll`
- **Type:** `CustomEvent<IgcPaneScrollEventArgs>`
- **Description:** Emitted when the user scrolls within a pane's content.

#### Drag Events

##### `paneDragStart`
- **Type:** `CustomEvent<IgcPaneDragStartEventArgs>`
- **Description:** Emitted when a pane drag operation begins. Can be cancelled to prevent dragging.

##### `paneDragOver`
- **Type:** `CustomEvent<IgcPaneDragOverEventArgs>`
- **Description:** Emitted repeatedly as a pane is dragged.

##### `paneDragEnd`
- **Type:** `CustomEvent<IgcPaneDragEndEventArgs>`
- **Description:** Emitted when a pane drag operation ends. Can be cancelled to prevent the drop.

#### Floating Pane Resize Events

##### `floatingPaneResizeStart`
- **Type:** `CustomEvent<IgcFloatingPaneResizeEventArgs>`
- **Description:** Emitted when a floating pane resize interaction begins. Can be cancelled to prevent resizing.

##### `floatingPaneResizeMove`
- **Type:** `CustomEvent<IgcFloatingPaneResizeMoveEventArgs>`
- **Description:** Emitted while a floating pane is being resized.

##### `floatingPaneResizeEnd`
- **Type:** `CustomEvent<IgcFloatingPaneResizeEventArgs>`
- **Description:** Emitted when a floating pane resize interaction ends.

#### Splitter Events

##### `splitterResizeStart`
- **Type:** `CustomEvent<IgcSplitterResizeEventArgs>`
- **Description:** Emitted when a splitter resize starts. Can be cancelled to prevent resizing.

##### `splitterResizeEnd`
- **Type:** `CustomEvent<IgcSplitterResizeEventArgs>`
- **Description:** Emitted when a splitter resize ends.

#### Header Connection Events

##### `paneHeaderConnected`
- **Type:** `CustomEvent<IgcPaneHeaderConnectionEventArgs>`
- **Description:** Emitted when an `<igc-pane-header>` is connected to the DOM.

##### `paneHeaderDisconnected`
- **Type:** `CustomEvent<IgcPaneHeaderConnectionEventArgs>`
- **Description:** Emitted when an `<igc-pane-header>` is disconnected from the DOM.

##### `tabHeaderConnected`
- **Type:** `CustomEvent<IgcTabHeaderConnectionEventArgs>`
- **Description:** Emitted when an `<igc-tab-header>` is connected to the DOM.

##### `tabHeaderDisconnected`
- **Type:** `CustomEvent<IgcTabHeaderConnectionEventArgs>`
- **Description:** Emitted when an `<igc-tab-header>` is disconnected from the DOM.

### Types and Interfaces

#### Layout Types

##### `IgcDockManagerLayout`
The main layout configuration object.

```typescript
interface IgcDockManagerLayout {
  rootPane?: IgcDockManagerPane;
  floatingPanes?: IgcSplitPane[];
}
```

##### `IgcDockManagerPane`
Union type representing any type of pane.

```typescript
type IgcDockManagerPane = IgcContentPane | IgcSplitPane | IgcTabGroupPane | IgcDocumentHost;
```

##### `IgcContentPane`
Represents a content pane - the basic unit containing user content.

```typescript
interface IgcContentPane {
  type: 'contentPane';
  contentId: string;
  header?: string;
  tabHeaderId?: string;
  unpinnedHeaderId?: string;
  allowClose?: boolean;
  allowPinning?: boolean;
  allowDocking?: boolean;
  allowFloating?: boolean;
  allowMaximize?: boolean;
  hidden?: boolean;
  disabled?: boolean;
  isPinned?: boolean;
  isMaximized?: boolean;
  documentOnly?: boolean;
  acceptsInnerDock?: boolean;
  size?: number;
  floatingHeight?: number;
  floatingWidth?: number;
  floatingLocation?: IgcDockManagerPoint;
}
```

##### `IgcSplitPane`
Represents a split pane container that can hold multiple child panes.

```typescript
interface IgcSplitPane {
  type: 'splitPane';
  orientation: SplitPaneOrientation; // 'horizontal' | 'vertical'
  panes: IgcDockManagerPane[];
  size?: number;
  floatingHeight?: number;
  floatingWidth?: number;
  floatingLocation?: IgcDockManagerPoint;
  allowEmpty?: boolean;
  isMaximized?: boolean;
  useFixedSize?: boolean; // New in 1.16.0
}
```

##### `IgcTabGroupPane`
Represents a tab group that displays multiple panes as tabs.

```typescript
interface IgcTabGroupPane {
  type: 'tabGroupPane';
  panes: IgcContentPane[];
  size?: number;
  selectedIndex?: number;
  allowEmpty?: boolean;
}
```

##### `IgcDocumentHost`
Represents a document host area where documents are displayed as tabs.

```typescript
interface IgcDocumentHost {
  type: 'documentHost';
  rootPane?: IgcDockManagerPane;
  size?: number;
}
```

#### Enums and String Union Types

Starting with version 2.0, TypeScript enums have been refactored to string union types. Const objects are provided for backward compatibility.

##### `DockManagerPaneType` / `IgcDockManagerPaneType`
```typescript
type DockManagerPaneType = 'splitPane' | 'contentPane' | 'tabGroupPane' | 'documentHost';

const IgcDockManagerPaneType = {
  splitPane: 'splitPane',
  contentPane: 'contentPane',
  tabGroupPane: 'tabGroupPane',
  documentHost: 'documentHost'
} as const;
```

##### `SplitPaneOrientation` / `IgcSplitPaneOrientation`
```typescript
type SplitPaneOrientation = 'horizontal' | 'vertical';

const IgcSplitPaneOrientation = {
  horizontal: 'horizontal',
  vertical: 'vertical'
} as const;
```

##### `PaneActionBehavior` / `IgcPaneActionBehavior`
```typescript
type PaneActionBehavior = 'selectedPane' | 'allPanes';

const IgcPaneActionBehavior = {
  selectedPane: 'selectedPane',
  allPanes: 'allPanes'
} as const;
```

##### `UnpinnedLocation` / `IgcUnpinnedLocation`
```typescript
type UnpinnedLocation = 'left' | 'right' | 'top' | 'bottom';

const IgcUnpinnedLocation = {
  left: 'left',
  right: 'right',
  top: 'top',
  bottom: 'bottom'
} as const;
```

##### `ContextMenuPosition`
```typescript
type ContextMenuPosition = 'start' | 'center' | 'end' | 'stretch';
```

#### Helper Types

##### `IgcDockManagerPoint`
```typescript
interface IgcDockManagerPoint {
  x: number;
  y: number;
}
```

##### `IgcDockManagerResourceStrings`
Interface for localization strings. See the localization section in README.md for usage with version 2.0+.

### Slots

The Dock Manager provides several slots for customizing various UI elements:

#### Button Slots

- **`paneHeaderCloseButton`** - Custom close button for pane headers
- **`tabHeaderCloseButton`** - Custom close button for tab headers
- **`closeButton`** - Alias for pane/tab close button
- **`moreTabsButton`** - Slot for the "more tabs" button
- **`maximizeButton`** - Slot for maximize buttons
- **`minimizeButton`** - Slot for minimize buttons
- **`pinButton`** - Slot for pin buttons
- **`unpinButton`** - Slot for unpin buttons
- **`moreOptionsButton`** - Slot for more-options buttons on tab headers

#### Other Slots

- **`splitterHandle`** - Slot for custom splitter handle

### CSS Custom Properties

The Dock Manager exposes numerous CSS custom properties for styling:

#### Colors

- `--igc-background-color` - Background color
- `--igc-active-color` - Active element color
- `--igc-border-color` - Border color
- `--igc-splitter-background` - Splitter background color
- `--igc-splitter-background-hover` - Splitter background color on hover

#### Sizing (v1.18.0+)

- `--igc-splitter-thickness` - Thickness of splitters (replaces `--igc-splitter-width`)
- `--igc-resize-handle-size` - Size of resize handles (replaces `--igc-resize-handle-height`)
- `--igc-resize-handle-thickness` - Thickness of resize handles (replaces `--igc-resize-handle-width`)

#### Resize Target Borders (v1.18.0+)

- `--igc-resize-target-border-color` - Color of the border highlighting the pane being resized
- `--igc-resize-target-border-width` - Width of the resize target border
- `--igc-resize-target-border-style` - Style of the resize target border (solid, dashed, etc.)

#### Scrollbars (v1.15.0+)

CSS variables are available for styling scrollbars (exact variable names may vary by implementation).

### CSS Parts

The Dock Manager exposes several CSS parts for advanced styling:

#### Pane Parts

- `pane` - Content panes
- `pane-header` - Pane headers
- `header-title` - Header title area

#### Tab Parts

- `tab-header` - Tab headers
- `tab-header-close-button` - Close button on tabs
  - Options: `active`, `inactive`, `selected`, `hovered`, `hover`
- `tabs-more-menu-content` - More tabs menu content container
- `tabs-more-menu-item` - Individual items in the more tabs menu

#### Splitter Parts

- `splitter` - Splitter elements
- `splitter-handle` - Splitter handle (drag area)
  - Options: `horizontal`, `vertical`

### Content ID Parts (v1.14.0+)

Each pane with a `contentId` also exposes that ID as a CSS part, allowing for per-pane styling.

---

## Migration Guide: v1.x to v2.0

### Breaking Changes

#### 1. Import Changes

**Before (v1.x):**
```typescript
import { defineCustomElements } from 'igniteui-dockmanager/loader';

defineCustomElements();
```

**After (v2.0+):**
```typescript
import { defineComponents, IgcDockManagerComponent } from 'igniteui-dockmanager';

defineComponents(IgcDockManagerComponent);
```

#### 2. Localization

**Before (v1.x):**
```typescript
import { IgcDockManagerResourceStringsES } from 'igniteui-dockmanager';

dockManager.resourceStrings = IgcDockManagerResourceStringsES;
```

**After (v2.0+):**
```typescript
import { registerI18n } from 'igniteui-i18n-core';
import { DockManagerResourceStringsES } from 'igniteui-i18n-resources';

registerI18n(DockManagerResourceStringsES, 'es');
```

### Recommended Updates

#### Enum to String Union Types

While backward compatibility is maintained, it's recommended to update to string literals:

**Before:**
```typescript
const layout: IgcDockManagerLayout = {
  rootPane: {
    type: IgcDockManagerPaneType.splitPane,
    orientation: IgcSplitPaneOrientation.horizontal,
    panes: []
  }
};
```

**After (recommended):**
```typescript
const layout: IgcDockManagerLayout = {
  rootPane: {
    type: 'splitPane',
    orientation: 'horizontal',
    panes: []
  }
};
```

---

## Version History

- **2.0.0** (Current) - Lit framework migration, localization refactoring
- **1.18.0** - Splitter docking, edge docking, fixed-size enhancements
- **1.17.0** - Fixed-size on dock, auto-scroll improvements
- **1.16.0** - Splitter docking, fixed-size split panes
- **1.15.0** - Close/unpin behaviors
- **1.14.0** - Proximity dock, contained boundaries, show pane headers
- **1.13.0** - Inner dock controls, focus pane method
- **1.12.5** - Pane scroll event

See [CHANGELOG.md](./CHANGELOG.md) for complete version history.

## <a name='accessibility'>6. Accessibility </a>

### <a name='keyboard'>6.1 Keyboard Navigation </a>

| Key                             | Result                     |
| ------------------------------- | -------------------------- |
| Shift + Arrow up                | With multiple tabs in a tab group splits the view and docks the focused tab above |
| Cmd/Ctrl + Shift + Arrow up     | Dock to global top         |
| Shift + Arrow down              | With multiple tabs in a tab group splits the view and docks the focused tab below |
| Cmd/Ctrl + Shift + Arrow down   | Dock to global bottom      |
| Shift + Arrow right             | With multiple tabs in a tab group splits the view and docks the focused tab right |
| Cmd/Ctrl + Shift + Arrow right  | Dock to global right       |
| Shift + Arrow left              | With multiple tabs in a tab group splits the view and docks the focused tab left  |
| Cmd/Ctrl + Shift + Arrow left   | Dock to global left        |
| Alt + F3.                       | Closes document/tab        |
| Cmd/Ctrl + F6                   | Focus next tab in document host     |
| Cmd/Ctrl + Arrow right          | Focus next tab in document host     |
| Cmd/Ctrl + Shift + F6           | Focus previous tab in document host |
| Cmd/Ctrl + Arrow left           | Focus previous tab in document host |
| Alt + F6                        | Focus next content pane             |
| Alt + Shift + F6                | Focus previous content pane         |
| Cmd/Ctrl + F7                   | Show the navigator and iterate panes and documents starting from the first document forward |
| Cmd/Ctrl + F8                   | Show the navigator and iterate panes and documents starting from the first document forward |
| Alt + F7                        | Show the navigator and iterate panes and documents starting from the first pane forward |
| Alt + F8                        | Show the navigator and iterate panes and documents starting from the first pane forward |
| Cmd/Ctrl + Shift + F7           | Show the navigator and iterate panes and documents starting from the last document backwards |
| Cmd/Ctrl + Shift + F8           | Show the navigator and iterate panes and documents starting from the last document backwards |
| Alt + Shift + F7                | Show the navigator and iterate panes and documents starting from the last pane backwards |
| Alt + Shift + F8                | Show the navigator and iterate panes and documents starting from the last pane backwards |

### <a name='aria'>6.2 ARIA Support </a>

A

## <a name='i18n'>7. Internationalization </a>

### <a name='rtl'>7.1 RTL Support </a>

A

## <a name='assumptions-and-limitations'>8. Assumptions and Limitations </a>

A

## <a name='test-scenarios'>9. Test Scenarios </a>

### Automation

#### Initial view

* S

#### Interaction

* S

#### Keyboard Navigation/Interaction

* S
#### API <-> UI updates

* A
#### Localization

* S
### Manual

* S
