## 18.12.2026

```diff
[features]
+ Numeric inputs and slider right click input now support scientific notation like 1e9 and 2.5e-3
+ ColorPicker animation (Animations.ColorPicker) for opening and closing the color picker
+ KeyPicker key name now fades out and in when it changes (with Animations.KeyPicker enabled)
+ ContextMenu:SetPosition(Offset) to change a context menu's position offset

[changes]
+ Dropdown scrollbar is now only shown when the list has more items than fit
+ Context menus now resize when the element they are attached to is resized
+ ColorPicker resize handle is now smaller and placed in the bottom right corner

[fixed]
+ Fixed dropdown lists not lining up with the dropdown at DPI scales other than 100%
+ Fixed the dropdown scrollbar briefly showing when opening a dropdown
+ Fixed animated menus (KeyPicker, ColorPicker) leaving blank space at DPI scales above 100%
+ Fixed resizing a ColorPicker going off screen at DPI scales above 100%
+ Fixed resizing a ColorPicker moving faster than the mouse at DPI scales above 100%
```

## 27.11.2026

```diff
[features]
+ Library:UpdateDependencyBoxes(true) to update dependency boxes immediately
+ Groupbox:Resize(true) to resize without the animation

[changes]
+ Dependency boxes and groupbox sizes now update once per frame (Depbox.Visible updates on the next frame)
+ Groupbox resizing in hidden tabs is now skipped until the tab is opened
+ Groupbox resize animation now only plays for visible groupboxes
+ Dropdown lists and context menus are now created and sized when first opened
+ Large UIs load about 3.5x faster

[fixed]
+ Fixed a memory leak with resizing or collapsing groupboxes and opening context menus
```

## 08.11.2026

```diff
[features]
+ TopLeft, TopRight, BottomLeft and BottomRight options for NotifySide and Library:SetNotifySide
+ FormatValue option for Dropdowns (used for both the display and list values when FormatDisplayValue or FormatListValue are not set)
+ AutoWidth option for Dropdowns (widens the list so every value is fully visible)
+ Dividers for Dropdowns (Library:DropdownDivider(Title))
+ SubTabs (Tab:AddSubTab(Name, Icon), requires Tab with SubTabs enabled)

[changes]
+ Dropdown now support rich text
+ Refactored window fade animation to use CanvasGroup (the UI will look blurry during the animation)

[fixes]
+ Fixed divider text being slightly off-center vertically
```

## 06.11.2026

```diff
[changes]
+ Icons now always render as font icons at every size, with sprites only used as a fallback
+ Tab sides are now sized in whole pixels to avoid blurry or misaligned elements

[fixed]
+ Fixed font icons being slightly off-center horizontally
```

## 29.10.2026

```diff
[fixed]
+ Fixed search being case sensitive for non-English letters and fuzzy matching breaking on non-English characters
+ Fixed text strokes being too strong on light themes and not updating when the theme changes
```

## 28.10.2026

```diff
[changes]
+ Icons may transform to blurry ImageLabels instead of font TextLabels to correctly center the icon due to Roblox's font rendering issues on certain icon sizes

[fixed]
+ Fixed inconsistent sizes and gaps of the settings gear, ColorPickers and KeyPickers across elements
+ Fixed the settings menu not connecting to its gear button like other context menus
+ Fixed settings menus staying open after toggling the UI
```

## 27.10.2026

```diff
[features]
+ Window:AddCustomTab()
+ Library:CreateIcon(Icon, Properties, IsButton) and Library:ApplyIcon(Target, Icon)
+ AddSettings({ Width }) for certain elements (adds a gear button that opens a groupbox settings box)
+ SetCameraCFrame, GetCameraCFrame, Rotate, Zoom, LookAt, SetDistance, GetDistance, SetFieldOfView for Viewport element
+ Remove option in the KeyPicker right click menu to unbind the key
+ MaxHeight option and SetMaxHeight for Groupboxes, Tabboxes and Tabbox tabs (content becomes scrollable past the max height)

[changes]
+ Slider right click input now allows typing values past Min and Max
+ Font icons are now created directly as TextLabel or TextButton instead of an ImageLabel with a TextLabel child
+ Library:ApplyLucideIcon is deprecated, use Library:CreateIcon or Library:ApplyIcon instead

[fixed]
+ Fixed font icons rendering a pixel smaller and visually off center
```

## 25.10.2026

```diff
[features]
+ Clicking Press mode KeyPickers in the keybind menu now fires them
+ Press mode KeyPickers in the keybind menu are shown as buttons

[fixed]
+ Fixed SyncToggleState KeyPickers staying visually enabled in the keybind menu when the synced Toggle callback sets itself back to false
+ Fixed dependency boxes not properly changing its visibility
```

## 07.10.2026

```diff
[features]
+ Library.KeybindMenu (SetCollapsed, ToggleCollapsed, SetVisibilityControl, SetSettingsOpen, ToggleSettings, RefreshSettings)
+ Collapse for the Keybind Menu
+ Visibility settings panel for the Keybind Menu

[fixed]
+ Fixed AddImage not having rounded corners
+ Fixed groupbox and tabbox scrollbars appearing incorrectly at DPI scales below 100%
+ Fixed position of other boxes and gaps under groupboxes and dependency boxes that are created to be collapsed from the start
+ Fixed window and loading titles truncating too early or leaving a huge gap before the icon
```

## 03.10.2026

```diff
[changes]
+ Switched Lucide icons to use a font
+ Window and loading titles truncate with ellipsis when too long

[fixed]
+ Fixed groupbox and tabbox icon accent colors not updating while popped out
+ Fixed window title icon being not being properly positioned
```

## 28.09.2026

```diff
[features]
+ Icon, SetIcon for Buttons and SubButtons
+ AddTabbox for Tabbox tabs (SubTab:AddTabbox)

[changes]
+ Tabbox tabs now have Type "SubTab"
+ Tabbox.ParentBox can now be a Groupbox or a SubTab
+ Button and SubButton text moved from Base to a new Label (TextLabel), Base.Text is now empty

[fixed]
+ Fixed window footer growing thicker with CornerRadius
+ Fixed tab buttons scrollbar being visible on higher DPI scales
```

## 20.09.2026

```diff
[features]
+ KeepDisabledValuePosition for Dropdown (keeps DisabledValues in their Values order instead of moving them to the end)
+ SetMaxPopOutHeight(MaxHeight: number) for popout groupboxes and tabboxes
+ SetPopOutWidth(Width: number) for popout groupboxes and tabboxes
+ KeyPicker:SetMenuVisibility(Visible: boolean)

[fixed]
+ Fixed text and UI elements sizing incorrectly at different DPI scales or screen resolutions
+ Fixed dropdown arrows overlapping the footer when scrolling
```

## 04.09.2026

```diff
[features]
+ TabButtonsStyle for CreateWindow (Gap, Padding, CornerRadius, Indicator, IndicatorWidth, IndicatorHeight)
+ Library.Cursor:ChangeCrossColor(Color)
+ Library.Cursor:ResetCross()
+ Library.Cursor:ChangeIcon(ImageId)
+ Library.Cursor:ChangeIconColor(Color)
+ Library.Cursor:ChangeIconSize(Size)
+ Library.Cursor:ResetIcon()
+ Library.Cursor:ResetCursor()

[changes]
+ Library:ChangeCursorCrossColor, ResetCursorCross, ChangeCursorIcon, ChangeCursorIconColor, ChangeCursorIconSize and ResetCursorIcon are deprecated; use Library.Cursor instead

[fixed]
+ Fixed KeyPickers not updating visually when toggled from the keybind menu
```

## 31.08.2026

```diff
[features]
+ Tooltip support for tab buttons

[changes]
+ ColorPickers use the smallest possible size on Mobile now
+ SetValue will now set the Value but will not run the Callbacks when the element is disabled
+ Search now switches to the tab with the most prominent match

[fixed]
+ Fixed notifications resizing incorrectly
+ Fixed Toggle and Lock buttons on mobile impossible to click
+ Fixed KeyPickers and ColorPickers still able to be changed while disabled in the UI
+ Fixed KeyPickers and ColorPickers not updating visually if they are disabled or not
```

## 25.08.2026

```diff
[features]
+ Library:ApplyLucideIcon(ImageGui: ImageLabel | ImageButton, Icon: LucideIcon, Rotation: number?)
+ Groupbox/Tabbox pop-out into draggable element (enabled by default)
+ Tabbox and Groupbox :SetPoppedOut, :TogglePoppedOut
+ Fuzzy matching for sidebar and dropdown search
+ Window snapping to screen edges/center (Snapping, SnapAvoidCoreGui, SnapDistance, SnapMargin)
+ Window:SetSnapping(Enabled, Distance?, Margin?)
+ Automatic WCAG contrast checking for themes

[changes]
+ Dropdown search results are sorted by best match
+ Matching a Tab/Groupbox name in search reveals all of its contents
+ ZIndex changed to Siblings mode
+ Increased the maximum width for Button KeyPickers
+ Escape dismisses open menus/dialogs and releases text input focus (without toggling the window)
+ AccentColor focus-border tween applied to all text inputs
+ Hover feedback on KeyBox Execute and KeyPicker key display buttons

[fixes]
+ Fixed Tab:SetOrder()
+ Fixed Dropdown:SetValueImages()
+ Fixed KeyPicker sliding animation sometimes causing errors
+ Fixed Button KeyPickers not resizing properly to fit the text
+ Fixed mouse icon state not reverting properly
+ Fixed corner radiuses not properly changing with Dropdowns, KeyPickers, ColorPickers and certain Context Menus
```

## 23.08.2026

```diff
[features]
+ Import/Export Theme and Configuration JSON through the UI
```

## 20.08.2026

```diff
[features]
+ Groupbox Descriptions, Groupbox:SetDescription()

[changes]
+ :AddLeftGroupbox(...) and :AddRightGroupbox(...) are now deprecated; use :AddGroupbox({ ... }) instead
```

## 17.08.2026

```diff
[features]
+ ColorPicker.Resizable
+ Window.AlwaysOnTop, Window:SetAlwaysOnTop, Loading.AlwaysOnTop

[changes]
+ TextBox focus now tweens the border between OutlineColor and AccentColor
+ Added Hover highlights on Dropdown items, KeyPicker mode-select buttons, and ColorPicker context menu items

[fixes]
+ Implemented MinContainerWidth properly
```

## 12.08.2026

```diff
[features]
+ Large dropdown lists are now virtualized for faster opens and lower instance count
+ Dropdowns no longer crash the game with over 10,000 values
+ Dictionary Values support: key = selection identity, value = display label
+ Dropdown:SetValues now prunes stale selections that are no longer in Values

[changes]
+ Dropdown.DisabledValues and Dropdown.ValueImages now accept dictionary keys or labels
+ Dropdown:AddValues on dictionary Values merges maps (or key=label for arrays)
+ Sparse numeric tables are treated as arrays (value identity), not dictionaries

[fixes]
+ Multi-dropdown dictionary keys no longer stripped to display labels (Issue #109)
```

## 11.07.2026

```diff
[changes]
+ Loading configs now triggers element callbacks even if their value hasn't changed
```

## 09.07.2026

```diff
[changes]
+ Background Image now supports external URLs using getcustomasset
```

## 07.07.2026

```diff
[features]
+ Dropdown.DragSelect, Dropdown:SetDragSelect(Value: boolean) (only works on non-touch devices and Multi dropdowns)
+ Animations.Groupbox, Animations.KeyPicker

[changes]
+ Notification appear and disappear animations are now smooth

[fixes]
+ Fixed Library.ToggleKeybind
```

## 05.07.2026

```diff
[features]
+ Added Animations.ToggleWindow
+ Added Animations.TabSwitch, TabTransitionTime, TabSwipeOffset, TabSwipeFrom (left/right/top/bottom)
+ Added Animations.Dropdown
+ Window:SetAnimations(Animations, TabTransitionTime, TabSwipeOffset, TabSwipeFrom)
+ Added DisableCollapsing to AddLeftGroupbox, AddRightGroupbox

[changes]
+ KeyPickers now allow setting the bind to any modifier key if it was only pressed and not held down

[fixes]
+ Fixed Library.ToggleKeybind not working properly with modifier keys
+ Fixed KeyPickers firing while picking a bind for any KeyPicker
```

## 02.07.2026

```diff
[changes]
+ Save Manager and Theme Manager refactored
+ Save Manager now saves the keybind menu visibility and position
+ Save Manager and Theme Manager now show what theme is the default and what config is autoloaded inside the dropdowns

[fixes]
+ Fixed dialogs buttons breaking with Destructive buttons if ThemeManager:SetDefaultTheme was used
```

## 01.07.2026

```diff
[features]
+ Confirmation dialogs to destructive actions in Save Manager and Theme Manager
+ Groupbox collapsed state now saves in configuration files
```


## 28.06.2026

```diff
[features]
+ Groupbox:SetVisible(Visible: boolean), Groupbox:Show(), Groupbox:Hide()
+ Groupbox:AddTabbox()
+ Collapse Groupbox arrow (disable with DisableCollapsing option)
+ TitleColor, DescriptionColor options for Library:Notify({ ... })
+ Library.Scheme.BackgroundImage and "Background Image" option in Theme Manager
+ Library.Window

[changes]
+ Tabbox:AddTab() now returns Tab and TabStoringIndex
+ Window BackgroundImage can now be set even when it was previously not set during creation

[fixes]
+ Fixed searching restoring hidden elements each time
+ Fixed attempt to index nil with 'Destroy' errors in Dropdown:BuildDropdownList()
+ Fixed rounded corners with Tab buttons inside Tabbox
+ Fixed Tab button spacing when it doesn't have name
```

## 26.06.2026

```diff
[features]
+ :Destroy() function for every element
+ Volume option for Library:Notify()
+ KeyPicker for buttons (Only works with 'Press' mode, Callback to the button will have an passed value FromKeyPicker which will be true if it was activated by the key picker)
+ Icon and IconPosition parameters to Library:AddDraggableLabel() and Library:AddDraggableButton()
+ Slider.AllowRightClickInput (right click/double tap to open text input for specific value)
+ Library:AddDraggableImageButton()

[changes]
+ Implemented individual rounded corners for certain elements (dropdowns, right-click context menus)
+ Right-click context menus will now connect to the buttons visually
+ Dropdown:GetActiveValues() => Dropdown:GetActiveValues(ReturnCountForMulti: boolean) [true => returns value count]
+ The dropdown menu will now close if the button is not visible on the screen.
+ Other KeyPickers will no longer trigger when you are selecting the keybind
+ Mouse button KeyPickers will no longer trigger when you have the UI opened
+ Draggable labels, buttons, menus and image buttons will now find an position where they won't overlap other dragging elements

[fixes]
+ Fixed AllowNull not properly working with Multi dropdowns
+ Fixed dropdown context menu not matching button size on the X axis

[optimizations]
+ Obsidian Library table will now get properly garbage collected after calling Library:Unload()
```

## 21.04.2026

```diff
[features]
+ SaveManager:SetLoadingOrder(enabled: boolean, order: { })
```

## 05.04.2026

```diff
[features]
+ Library.Scheme.DestructiveColor
+ Library:CreateLoading(LoadingInfo)
~ Read documentation at http://docs.mspaint.cc/obsidian/core/library/loading
```

## 03.04.2026

```diff
[features]
+ Tab:SetVisible()
```

## 28.03.2026

```diff
[features]
+ Dropdown.FormatListValue(Value)
  - Randomized formatting will not be preserved as the function is called every time the context menu is rebuilt
```

## 24.03.2026

```diff
[features]
+ Input.VerifyValue(NewValue: string): boolean
+ Input.ClearTextOnBlur
+ KeyPicker.Blacklisted, KeyPicker.BlacklistedModifiers
+ KeyPicker.Whitelisted, KeyPicker.WhitelistedModifiers

[changes]
+ CornerRadius now applies to more elements
+ Height of the slider increased by 1px
```

## 17.03.2026

```diff
[features]
+ Window:SetCornerRadius(Radius: number)

[fixes]
+ Fixed Window:SetFooter not changing the label text
+ Fixed footer background not properly resizing
+ Fixed Tab buttons not respecting corner radius
```

## 16.01.2026

```diff
[features]
+ Library:ResetCursorIcon()
+ Library:ChangeCursorIcon(ImageId: string)
+ Library:ChangeCursorIconSize(Size: UDim2)
```

## 30.12.2025

```diff
[breaking changes]
! Library.Scheme:
  .Red -> .RedColor
  .Dark -> .DarkColor
  .White -> .WhiteColor
! WindowInfo.Compact -> WindowInfo.SidebarCompacted
! WindowInfo.SidebarMinWidth -> WindowInfo.MinSidebarWidth
! WindowInfo.MinContentWidth -> WindowInfo.MinContainerWidth
- WindowInfo.SidebarCollapseThreshold
- WindowInfo.SidebarHighlightCallback function
- WindowInfo.InitialSidebarWidth
- WindowInfo.InitialSidebarScale

[fixes]
+ Fixed DPI Scaling

[features]
+ WindowInfo.DisableCompactingSnap
  -> WindowInfo.CompactWidthActivation

[changes]
+ WindowInfo.SidebarCompactWidth default value (54) to new value (48)
+ Library:SetWatermark is deprecated due to Library:AddDraggableLabel having the same functionality
```

## 18.12.2025

```diff
+ Patched static key bypass inside Key Box
    * The AddKeyBox function now only takes the callback function
    * The callback function only returns the provided key, you need to implement your own handler inside the callback
```

## 09.11.2025

```diff
+ Added Library.ImageManager (https://docs.mspaint.cc/obsidian/core/library/utility#custom-asset-icons)
```

## 02.11.2025

```diff
+ Warning Box now follows the UI style of Obsidian (rounded corners with outlines)
+ Watermark now correctly resizes itself with new line characters
```

## 01.11.2025

```diff
+ The ignored indexes (SaveManager.SetIgnoreIndexes) are no longer applied when you load a configuration that contains them
```

## 5.10.2025

```diff
+ Added support for modifier keys in KeyPicker (for example: LCtrl + E)
+ Fixed DoClick not calling the correct callbacks
```

## 17.09.2025

```diff
+ Added support for custom icons (rbxasset, rbxassetid, rbxthumb, getcustomasset) for Tabs and Groupboxes
```

## 14.09.2025

```diff
+ Added `Press` mode to `KeyPicker`
```

## 19.08.2025

```diff
+ Fixed `KeyPicker` in Toggle mode not working properly when Key is nil
```

### 12.08.2025

```diff
+ Fixed `Tab:UpdateWarningBox()` not resizing properly
```

### 10.08.2025

```diff
+ Added a LockSize option `Tab:UpdateWarningBox()` to set the maximum size of the warning box to 3.25 size of the Tab Container (optional)
+ Added support for mouse button 3 (middle click)
```

### 17.07.2025

```diff
+ Added Description parameter to `Window:AddTab()` method to set a description for the tab
+ Updated `Window:AddTab()` method to accept a table with Name, Icon, and Description or a table with Name, Icon (optional), and Description (optional)
+ Updated `Library:CreateWindow()`'s WindowInfo parameter to include a `DisableSearch` option to disable the search box in the window
```

### 15.07.2025

```diff
+ Added watermark support to the library
+ Added `Library:SetWatermarkVisibility()` method to toggle the visibility of the watermark
+ Added `Library:SetWatermark()` method to set the watermark text
```

### 14.07.2025

```diff
+ Added `AddImage` component
```

### 13.07.2025

```diff
+ Updated lucide icons to the latest version
+ Changed lucide icons to be using `getcustomasset` to bypass ContentProvider detections
+ Added `AddViewport` component
```

### 12.07.2025

```diff
+ Added `ThemeManager:SetDefaultTheme()` method to set the default theme for the library
+ Improved `Library:SafeCallback()` to handle errors correctly and return everything correctly (previously it would only return the first return value)
+ Added `BackgroundImage` parameter to `Window` constructor to set a background image for the window
```

### 02.07.2025

```diff
+ Added dropdown support for `AddDependencyBox` and `AddDependencyGroupBox`
```

### 15.06.2025

```diff
+ Fixed Obsidian's `Library:Validate()` function to ignore arrays (setting modes option on AddKeyPicker would fail previously)
```

### 04.06.2025

```diff
+ Added Notify.Persist and Notify:Destroy() methods to make persistent notifications easier to manage
+ Added Icon parameter to Groupbox constructor that matches the accent color.
```

### 17.05.2025

```diff
+ Added a new `AddDependencyBox` and `AddDependencyGroupBox` methods to the `Groupbox` class
```

### 18.01.2024

```diff
+ Added a Hover Animation to Buttons
+ Added Risky to Buttons
+ Changed Toggle's Checkbox to Switch (Checkbox is still possible with AddCheckbox)
+ Dropdown disabled values moved to the bottom
+ Fixed DPI Scale issues (Title Wrapping, Slider Fill Bar and Dropdown Menu Size)
```
