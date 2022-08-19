# Menus

## menu_main

**Description**
This will add a menu item to your main window (the game itself). Think of this as the main menu for any application.

**Arguments**
Argument|Type|Description
---|---|---
callback|function|Anything inside here is pushed to the main menu

**Syntax**
```
ui.menu_main(function() {
 //
});
```

## menu_strip

**Description**
This will add a menu strip such as "File", "Edit", "Build", etc.

**Arguments**
Argument|Type|Description
---|---|---
_label|string|What you want to display as the menu item
_id|string|The unique hash to identify this menu item by
_on_click|function|Anything inside here is ran when the user clicks on this menu item

**Syntax**
```
ui.menu_strip("File", "mnuFile", function() {
  show_message("I clicked on file");
});
```

## menu_item

**Description**
This will add a menu item into the menu strip itself. These will be things like "New Project", "Open Project", "Exit", etc.

**Arguments**
Argument|Type|Description
---|---|---
_label|string|What you want to display as the menu item
_id|string|The unique hash to identify this menu item by
_on_click|function|Anything inside here is ran when the user clicks on this menu item
_shortcut|string|This will be the short cut key to display. You still need to handle this yourself

**Syntax**
```
ui.menu_strip("File", "mnuFile", function() {
  ui.menu_item("New Project", "mnuFileNewProject", function() {
    show_message("I clicked on File then New Project");
  });
});
```

### Examples

#### Main Menu Example

```
ui.menu_main(function() {
  ui.menu_strip("File", "mnuFile", function() {
    ui.menu_item("New", "mnuFileNew", function() {
      show_message("New");
    });

    ui.menu_item("Open", "mnuFileOpen", function() {
      show_message("Open");
    });
  });

  ui.menu_strip("Edit", "mnuEdit", function() {
    // do nothing
  });

  ui.menu_strip("Help", "mnuHelp", function() {
    ui.menu_item("About", "mnuHelpAbout", function() {
      show_message("About");
    });
  });
});
```