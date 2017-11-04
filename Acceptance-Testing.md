## Overview

This document will list out all testing scenarios that should be performed before releasing a version to the public.

At the moment, all acceptance testing must be performed manually. This should be automated as soon as possible.
> Table of contents
> - [Loading the program](#loading-the-program)
> - [Testing Connections](#testing-connections)
> - [Main Menus](#main-menus)
> - [Toolbars](#toolbars)
> - [Connection Tree Panel](#connection-tree-panel)
> - [Config Panel](#config-panel)
> - [Connection Window](#connection-window)
> - [Options window](#options-window)
> - [Quick Connect Toolbar](#quick-connect-toolbar)
> - [External Programs](#external-programs)
> - [Port Scan](#port-scan)
> - [SSH File Transfer](#ssh-file-transfer)
> - [Miscellaneous tests](#miscellaneous-tests)

## Scenarios

### Loading the program
1. Load with confCons in standard location
1. Load with confCons in a custom location
1. Load without any standard location confCons file available
   - Should create new file in standard location
1. Load without any custom location confCons file available
   - Should create new file in custom location
1. Load with corrupt confCons
   - Should see error message about not being able to load. mRemoteNG exits.
1. Load with encrypted confCons
1. Load from SQL database


### Testing Connections
1. Test establishing connections (at the very least, test all with RDP and SSH)
   1. Double click tree node
   1. Right click tree node
      1. Connect
      1. Connection with options
         1. Connect to console session (rdp only)
         1. Connect in Full Screen mode (rdp only)
         1. Connect without credentials
         1. Choose panel before connecting
   1. Drag tree node onto connection panel
   1. Using Quick Connect Toolbar
      1. Type hostname and connect
      1. Use the Connections dropdown (the world icon)
   1. Single click tree node
      1. Set Options → Connections → Single click on connection opens it
      1. Click on a connection once
1. Test disconnecting from connections (use RDP and SSH)
   1. Right click connection tab → Disconnect
   1. Double click connection tab
   1. Right click tree node → Disconnect
   1. Click the X on top right of connection panel
   1. Attempt to close mRemoteNG using the X in top right corner
   1. Attempt to close mRemoteNG using File → Exit


### Main Menus
1. File
    1. New Connection
       1. Click on a folder in the connections tree window
       1. Click File → New Connection
       1. Verify new connection is created under the folder you had previously selected
       1. Retest using the keyboard shortcut Ctrl+N
    1. New Folder
       1. Click on a folder in the connections tree window
       1. Click File → New Folder
       1. Verify new folder is created under the folder you had previously selected
       1. Retest using the keyboard shortcut Ctrl+Shift+N
    1. New Connections File
       1. Verify this opens a 'save as' dialog to create the new file
    1. Open Connections File...
       1. Verify this opens an 'open' file dialog to open a file
    1. Save Connection File
       1. Make a verifiable change to the connect tree
       1. Click File → Save Connection File
       1. Close and reopen mRemoteNG. Verify that the change persisted through the restart.
       1. Retest using the keyboard shortcut Ctrl+S
    1. Save Connections File As...
       1. Verify this opens a 'save as' dialog to create the new file
       1. Retest using the keyboard shortcut Ctrl+Shift+S
    1. Delete
       1. Empty folder
          1. Click on an empty folder in the connections tree
          1. Click File → Delete
          1. Verify folder has been deleted
       1. Non-empty folder (not nested)
          1. In the connections tree, click on a folder that contains at least one connection
          1. Click File → Delete
          1. Verify the folder and the connection(s) it contained have been deleted
       1. Non-empty folder (nested)
          1. In the connections tree, click on a folder that contains at least one connection and at least one other folder that also contains connections. (The selected folder contains a folder which contains connections)
          1. Click File → Delete
          1. Verify the folder and all sub items it contained have been deleted
       1. Connection
          1. Click on connection in the connections tree
          1. Click File → Delete
          1. Verify connection has been deleted
       1. Root node
          1. Click on the root node in the connections tree (it should be named "Connections")
          1. Verify that File → Delete is greyed out (disabled)
       1. PuTTY node
          1. Click on a PuTTY node in the connections tree (under "PuTTY Saved Sessions")
          1. Verify that File → Delete is greyed out (disabled)
    1. Rename Folder
    1. Duplicate
    1. Import
        1. Import from File
        1. Import from Active Directory
        1. Import from Port Scan
    1. Export to file...
        1. Export all items
        1. Export currently selected folder
        1. Export currently selected connection
        1. Export without usernames
        1. Export without passwords
        1. Export without domains
        1. Export without inheritance
    1. Exit
        1. Verify this closes the program
1. View
    1. Add Connection Panel
       1. Verify that it creates a panel
    1. Connection Panels
       1. Verify that this contains a list of all currently created panels
       1. Click a panel - it should select and focus that panel
    1. Connections
       1. Toggle on and off
    1. Config
       1. Toggle on and off
    1. Notifications
       1. Toggle on and off
    1. Screenshots
       1. Toggle on and off
    1. Jump to
       1. Click each item in the list - they should all focus their respective UI element
    1. Reset Layout
       1. Move a few windows around and then reset the layout. Verify that layout changes (and appears to be the default)
       1. Toggle showing Connections and Config screens (in the View menu). Reset the layout and verify that Connections and Config windows are both shown. Verify that the correct menu items show as toggled ON in the View menu.
       1. Reset the layout without changing anything (reset the layout twice). Layout should not change between first and second reset.
    1. Quick Connect Toolbar
       1. Toggle on and off
    1. External Tools Toolbar
       1. Toggle on and off
    1. Fullscreen
       1. Verify application goes into full screen mode.
       1. Also test using key "F11"
1. Tools
    1. SSH File Transfer
       1. Just verify that this creates the SSH File Transfer panel. More testing will be done on this later
    1. External Tools
       1. Just verify that this creates the External Tools panel. More testing will be done on this later
    1. Port Scan
       1. Verify that
    1. Components Check
       1. Verify that this creates the Components Check panel.
    1. Options
       1. Just verify that this opens the Options window. More testing will be done on this later
1. Help
    1. mRemoteNG Help
    1. Website
       1. Verify that this opens the mRemoteNG website homepage
    1. Donate
       1. Verify that this opens the mRemoteNG website Contribute page
    1. Support Forum
       1. Verify that this opens the mRemoteNG forum
    1. Report A Bug
       1. Verify that this opens the mRemoteNG page for reporting bugs
    1. Announcements
    1. Check for updates
       1. Verify that the page reports the correct version number for the installed application
       1. Verify that the page reports the correct version number for the currently available version
    1. About
       1. Verify this page reports the correct version number of the installed application
       1. Verify Copyright information is shown
       1. Verify Credits are shown
       1. Verify Change log is shown


### Toolbars
1. Main Menu (File, View, Tools, Help)
1. Quick Connect Toolbar
    1. Can connect to hostname typed into quick connect area
    1. History of quick connect entries is saved in drop down
    1. Can select previous entries from historical drop down
    1. Quick connect world icon
      1. Entries that exist in connection tree are also shown here
      1. Currently connected entries have a 'play' icon
      1. Currently disconnected entries have a 'pause' icon
      1. Clicking an entry begins a connection
1. External Tools Toolbar
    1. External tools show up in toolbar
    1. Clicking external tool starts that tool
      1. Try with Cmd.exe (tests terminal programs)
      1. Try with Notepad (tests standard hwndhandle programs)


### Connection Tree Panel
1. Button menu
  1. New Connection
     1. Verify that this creates a new connection node under the currently selected container
  1. New Folder
     1. Verify that this creates a new container node under the currently selected container
  1. View
     1. Expand all folders
     1. Collapse all folders
  1. Sort
     1. Ascending
     1. Descending (there is not a button for this yet)
1. Connections Tree
  1. Renaming items
     1. Folder node
        1. Hover-rename
           1. Select folder node
           1. Click node once and hover mouse
           1. Node name should become a text box and allow renaming. Rename node and enter/click somewhere else
           1. Verify that tree node and the Config window value for the node name have correctly changed
        1. Context menu
           1. Right click folder node → Rename
           1. Node name should become a text box and allow renaming. Rename node and enter/click somewhere else
           1. Verify that tree node and the Config window value for the node name have correctly changed
        1. Config panel rename
           1. Select folder node
           1. Modify name in the Config panel
           1. Verify that tree node and the Config window value for the node name have correctly changed
        1. Keyboard Shortcut
           1. Select folder node and use the keyboard shortcut for renaming nodes
           1. Node name should become a text box and allow renaming. Rename node and enter/click somewhere else
           1. Verify that tree node and the Config window value for the node name have correctly changed
     1. Connection node
        1. Hover-rename
           1. Select connection node
           1. Click node once and hover mouse
           1. Node name should become a text box and allow renaming. Rename node and enter/click somewhere else
           1. Verify that tree node and the Config window value for the node name have correctly changed
        1. Context menu
           1. Right click connection node → Rename
           1. Node name should become a text box and allow renaming. Rename node and enter/click somewhere else
           1. Verify that tree node and the Config window value for the node name have correctly changed
        1. Config panel rename
           1. Select connection node
           1. Modify name in the Config panel
           1. Verify that tree node and the Config window value for the node name have correctly changed
        1. Keyboard Shortcut
           1. Select connection node and use the keyboard shortcut for renaming nodes
           1. Node name should become a text box and allow renaming. Rename node and enter/click somewhere else
           1. Verify that tree node and the Config window value for the node name have correctly changed
     1. Root node
        1. Hover-rename
           1. This rename method should not work for this node type
        1. Context menu
           1. The Rename menu item should be disabled or not visible for this node type
        1. Config panel rename
           1. The Name property should be read-only for this node type
        1. Keyboard Shortcut
           1. Select root node and use the keyboard shortcut for renaming nodes
           1. Verify that nothing happens
     1. PuTTY Saved Sessions root node
        1. Hover-rename
           1. This rename method should not work for this node type
        1. Context menu
           1. The Rename menu item should be disabled or not visible for this node type
        1. Config panel rename
           1. The Name property should be read-only for this node type
        1. Keyboard Shortcut
           1. Select PuTTY Saved Sessions root node and use the keyboard shortcut for renaming nodes
           1. Verify that nothing happens
     1. PuTTY connection
        1. Hover-rename
           1. This rename method should not work for this node type
        1. Context menu
           1. The Rename menu item should be disabled or not visible for this node type
        1. Config panel rename
           1. The Name property should be read-only for this node type
        1. Keyboard Shortcut
           1. Select PuTTY connection node and use the keyboard shortcut for renaming nodes
           1. Verify that nothing happens
  1. Moving items
     1. Folder
        1. Drag a folder (empty) to a different folder
        1. Drag a folder with one item in it to a different folder
        1. Drag a folder that contains a folder that contains a connection to a different folder. (Moving a folder with nested items)
        1. Drag a folder onto a connection. (Folder should be moved to the same folder level as that connection and be placed underneath it in the order)
        1. Attempt to drag a folder onto itself (cursor should change and nothing else happens)
        1. Attempt to drag a folder onto one of its children (cursor should change and nothing else happens)
        1. Attempt to drag a folder onto the PuTTY Saved Sessions root node (cursor should change and nothing else happens)
        1. Attempt to drag a folder onto a PuTTY connection node (cursor should change and nothing else happens)
     1. Connection
        1. Drag a connection to a different folder
        1. Drag a connection onto another connection (dragged connection should be moved to the same folder level as the target connection and be placed underneath it in the order)
        1. Attempt to drag a connection onto itself (cursor should change and nothing else happens)
        1. Attempt to drag a connection onto the PuTTY Saved Sessions root node (cursor should change and nothing else happens)
        1. Attempt to drag a connection onto a PuTTY connection node (cursor should change and nothing else happens)
     1. Root node (named "Connections")
        1. Attempt to drag the root node - nothing should happen
     1. PuTTY Saved Sessions root node
        1. Attempt to drag the PuTTY Saved Sessions root node - nothing should happen
     1. PuTTY connection
        1. Attempt to drag a PuTTY connection node - nothing should happen
  1. Context menu (right click)
     1. Root node
        1. Import
           1. Import from File...
           1. Import from Active Directory
           1. Import from Port Scan
        1. Export to file
        1. New Connection
        1. New Folder
        1. Sort
           1. Ascending
           1. Descending
     1. Connection
        1. Connect (just verify that the menu item exists - thorough testing of this is done in another section)
        1. Connect with options (just verify that the menu item exists - thorough testing of this is done in another section)
        1. External Tools (just verify that the menu item exists - thorough testing of this is done in another section)
        1. Verify that menu item "Transfer File (SSH)" is only active for SSH connections
        1. Duplicate
           1. Duplicates this connection node
        1. Rename (just verify that the menu item exists - thorough testing of this is done in another section)
        1. Delete
           1. Deletes this connection node
        1. Import
           1. Import from File...
           1. Import from Active Directory
           1. Import from Port Scan
        1. Export to file
        1. New Connection
           1. Creates new connection under currently selected node
        1. New Folder
           1. Creates new folder under currently selected node
        1. Sort
           1. Ascending
           1. Descending
        1. Move Up
           1. Should move selected connection up by one place
           1. When connection is the top-most item, nothing happens
           1. Retest using keyboard shortcut
        1. Move Down
           1. Should move selected connection down by one place
           1. When connection is the bottom-most item, nothing happens
           1. Retest using keyboard shortcut
     1. Folder
        1. Connect (just verify that the menu item exists - thorough testing of this is done in another section)
        1. Connect with options (just verify that the menu item exists - thorough testing of this is done in another section)
        1. External Tools (just verify that the menu item exists - thorough testing of this is done in another section)
        1. Transfer File (SSH) not enabled or not visible
        1. Duplicate
           1. Empty folder
              1. Verify the folder is duplicated
           1. Non-empty folder (no nesting -   1+ connection nodes)
              1. Verify that the folder and all connection nodes are duplicated
           1. Non-empty folder (with nesting - contains a folder that contains other items)
              1. Verify that the folder and all sub-items are duplicated (fully recursive duplication)
        1. Rename (just verify that the menu item exists - thorough testing of this is done in another section)
        1. Delete
           1. Empty folder
              1. Verify the folder is deleted
           1. Non-empty folder (no nesting -   1+ connection nodes)
              1. Verify that the folder and all connections that it contained are deleted
           1. Non-empty folder (with nesting - contains a folder that contains other items)
              1. Verify that the folder and all sub-items are deleted (fully recursive delete)
        1. Import
           1. Import from File...
           1. Import from Active Directory
           1. Import from Port Scan
        1. Export to file
        1. New Connection
           1. Creates new connection within the currently selected folder
        1. New Folder
           1. Creates new folder within the currently selected folder
        1. Sort
           1. Ascending
              1. Verify that this sorts all sub-items of the folder, A-Z
              1. Verify that no sorting is done for parent or sibling nodes of the currently selected folder
           1. Descending
              1. Verify that this sorts all sub-items of the folder, Z-A
              1. Verify that no sorting is done for parent or sibling nodes of the currently selected folder
        1. Move Up
           1. Should move selected connection up by one place
           1. When connection is the top-most item, nothing happens
           1. Retest using keyboard shortcut
        1. Move Down
           1. Should move selected connection down by one place
           1. When connection is the bottom-most item, nothing happens
           1. Retest using keyboard shortcut
     1. PuTTY Saved Sessions root node
        1. No context menu items should be available for this node type
     1. PuTTY connection
        1. Connect (just verify that the menu item exists - thorough testing of this is done in another section)
        1. Connect with options (just verify that the menu item exists - thorough testing of this is done in another section)
        1. External Tools (just verify that the menu item exists - thorough testing of this is done in another section)
        1. Verify that menu item "Transfer File (SSH)" is active
1. Search bar
    1. When the connection tree panel has focus, "Ctrl-F" puts cursor in search box
    1. When search box has focus, "Esc" releases focus
    1. The first match is selected as user types
    1. No item is selected if nothing matches search term
    1. "Down arrow" selects next matching item
    1. "Up arrow" selects previous matching item
    1. "Enter" begins a connection with currently selected item


### Config Panel
1. Button menu
  1. Categorized
     1. Verify that when this button is toggled, the property grid is organized by category sections
  1. Alphabetical
     1. Verify that when this button is toggled, the property grid is organized alphabetically by property name
  1. Properties
     1. Verify that this button is enabled for every connection tree node type
        1. Root node
        1. Connection node
        1. Folder node
        1. PuTTY Saved Sessions root node
        1. PuTTY connection node
     1. When this button is toggled, the property grid shows properties appropriate for the tree node type that is selected
        1. Root node
           1. Name (read-only)
           1. Password protect
        1. Connection node
           1. Name
           1. Description
           1. Icon
           1. Panel
           1. Hostname/IP
           1. Username (for most protocols)
           1. Password (for most protocols)
           1. Domain (for some protocols)
           1. Protocol
           1. Port
           1. (Depending on protocol selected, other properties may be available)
           1. External Tool Before
           1. External Tool After
           1. MAC Address
           1. User Field
        1. Folder node
           1. Name
           1. Description
           1. Icon
           1. Panel
           1. Hostname/IP
           1. Username (for most protocols)
           1. Password (for most protocols)
           1. Domain (for some protocols)
           1. Protocol
           1. Port
           1. (Depending on protocol selected, other properties may be available)
           1. External Tool Before
           1. External Tool After
           1. MAC Address
           1. User Field
        1. PuTTY Saved Sessions root node
           1. Name (read-only)
           1. Panel
        1. PuTTY connection node
           1. Verify that all properties are read-only
           1. Verify that clicking a PuTTY connection node makes a link appear called "PuTTY Sessions Settings"
           1. Verify that clicking the "PuTTY Sessions Settings" loads the selected PuTTY connection in PuTTY
           1. Verify that clicking the "PuTTY Sessions Settings" runs the version of PuTTY used by mRemoteNG
  1. Inheritance
     1. Verify that the Inheritance button is disabled for items whose parent is the root node
     1. Verify that the Inheritance button is enabled for items whose parent is NOT the root node
     1. Verify that when setting an inheritance property to 'true', the corresponding property in the Property grid view is no longer shown. (Cannot set a value that is being inherited)
     1. Verify that when setting an inheritance property to 'false', the corresponding property in the Property grid view is shown.
     1. Inheritance chaining
        1. Create a nested folder structure, ending with a connection node (folder A contains folder B, folder B contains connection C). Note: the connection node should point to a valid host - we will need to validate that the connection works.
        1. Set folder B and connection C to inherit a verifiable property such as protocol or username
        1. Set the correct property on folder A
        1. Test the settings by initiating a connection with 'connection C'. (C inherits from B which inherits from A)
        1. Verify the connection was successfully made.
     1. Temporary inheritance disabling
        1. Set a connection node's inheritance values to something non-default
        1. Move the connection node to be a child of the root node
        1. Verify that inheritance is disabled for that connection node
        1. Move the connection node to be a child of a folder
        1. Verify that inheritance is enabled for the connection node and set the the values you set in the first step
  1. Default Properties
     1. Verify all properties available for Connections/Folders are available in the default properties
     1. Verify that new connections and folders are created with the currently set default properties view
  1. Default Inheritance
     1. Verify all inheritance options available for Connections/Folders are available in the default inheritance view
     1. Verify that new connections and folders are created with the currently set default inheritance
  1. Connection Icon
     1. Click on icon next to the status light.
        1. Verify that list of possible icons is shown
        1. Click a different icon in the list
           1. Verify that the icon next to the status light changes
           1. Verify that the Icon property in the property grid changes
           1. Open a connection to the server, verify that the new icon is shown in the connection tab
     1. In the property grid, change the Icon property to something else
        1. Verify that the icon next to the status light changes
        1. Verify that the Icon property in the property grid changes
        1. Open a connection to the server, verify that the new icon is shown in the connection tab
  1. Status light
     1. Verify that light turns green when host responds to ping
     1. Verify that light turns red when host does not respond to ping
     1. Verify that clicking the status light button initiates a new ping
1. Property grid
  1. Verify that properties for connections and folders are editable
  1. Right click anywhere in the property grid
     1. Verify that menu item "Show Help Text" is available
     1. Toggle "Show Help Text" off
        1. Verify that the Description panel in the Config panel is no longer shown
     1. Toggle "Show Help Text" on
        1. Verify that the Description panel in the Config panel is shown
        1. Click a property in the property grid. Verify that the description changes to match the property you selected


### Connection Window
   1. Alt+Tab between mRemoteNG and another program. Verify that current connection regains focus if it was previously the focus. Do this for each major connection type (RDP, SSH, VNC, HTTP(S))


### Options window
1. Startup/Exit page
  1. Save connections on exit
     1. Setting ON:   Verify that connections are saved when exiting the app
     1. Setting OFF: Verify that changes are not automatically saved when exiting the app
  1. Reconnect to previously opened sessions on startup
     1. Setting ON:
        1. Open a connection
        1. Close mRemoteNG
        1. Open mRemoteNG
        1. Verify that previous connection opens automatically
     1. Setting OFF:
        1. Open a connection
        1. Close mRemoteNG
        1. Open mRemoteNG
        1. Verify that previous connection does not open automatically
  1. Allow only a single instance of the application
     1. What is this supposed to do?
  1. Check proper installation of components at startup
     1. Setting ON:
        1. Open mRemoteNG
        1. Verify that the Components Check panel is opened automatically
     1. Setting OFF:
        1. Open mRemoteNG
        1. Verify that the Components Check panel is NOT opened automatically
1. Appearance page
  1. Language
     1. Specify a language
        1. Change language to something other than your local language
        1. Restart mRemoteNG
        1. Verify that language is being used for localized strings (menus/context items/etc)
     1. Automatic language
        1. Choose Automatically detect
        1. Restart mRemoteNG
        1. Verify that your local language is being used for localized strings (menus/context items/etc)
  1. Show description tooltips in connection tree
     1. Setting ON:
        1. Ensure a node in the connections tree has a Description set in the Config window
        1. Hover the mouse over that node in the tree
        1. Verify that a tool tip pops up for that node that contains the text provided in the Description property.
        1. Verify that moving the mouse off the node makes the tool tip disappear
     1. Setting OFF:
        1. Ensure a node in the connections tree has a Description set in the Config window
        1. Hover the mouse over that node in the tree
        1. Verify that no tool tip appears
  1. Show full connections file path in window title
     1. Setting ON: Verify that the mRemoteNG window title contains the fully qualified path to the current connections file
     1. Setting OFF: Verify that the mRemoteNG window title contains only the file name of the current connections file
  1. Always show System Tray Icon
     1. Setting ON: Verify that the mRemoteNG icon appears in the System Tray
     1. Setting OFF: Verify that the mRemoteNG icon does not appear in the System Tray
  1. Minimize to System Tray
     1. Setting ON:
        1. Minimize mRemoteNG
        1. Verify that the mRemoteNG icon appears in the System Tray
        1. Double click the mRemoteNG icon in the System Tray
        1. Verify that mRemoteNG is un-minimized and the System Tray icon disappears
     1. Setting OFF:
        1. Minimize mRemoteNG
        1. Verify that mRemoteNG minimizes to the task bar and no icon is created in the System Tray
1. Tabs & Panels page
  1. Always show panel tabs
     1. Setting ON:
        1. Create one connection panel (ensure only one connection panel exists)
        1. Verify that you can see the panel tab
     1. Setting OFF:
        1. Create one connection panel (ensure only one connection panel exists)
        1. Verify that you can NOT see the panel tab
  1. Open new tab to the right of the currently selected tab
     1. Setting ON:
        1. Initiate 2 connections
        1. Select the left-most connection
        1. Initiate another connection
        1. Verify that the third connection was created between the first two connections (to the right of the left-most connection). (C1, C3, C2)
     1. Setting OFF:
        1. Initiate 2 connections
        1. Select the left-most connection
        1. Initiate another connection
        1. Verify that the third connection was created at the furthest right position (C1, C2, C3)
  1. Show logon information on tab names
     1. Setting ON:
        1. Connect to a host using the connection tree - ensure the node had the username property set
        1. Verify that the connection tab name contains text similar to "<ConnectionName> (<domain>\<username>)"
     1. Setting OFF:
        1. Connect to a host using the connection tree - ensure the node had the username property set
        1. Verify that the connection tab name DOES NOT contain text similar to "<ConnectionName> (<domain>\<username>)"
  1. Show protocols on tab names
     1. Setting ON:
        1. Connect to a host
        1. Verify that the connection tab name contains text similar to "<Protocol>: <ConnectionName>"
     1. Setting OFF:
        1. Connect to a host
        1. Verify that the connection tab name DOES NOT contain text similar to "<Protocol>: <ConnectionName>"
  1. Identify quick connect tabs by adding the prefix "Quick:"
     1. Setting ON:
        1. Connect to a host using the Quick Connect toolbar
        1. Verify that the connection tab name contains text similar to "Quick: <ConnectionName>"
     1. Setting OFF:
        1. Connect to a host using the Quick Connect toolbar
        1. Verify that the connection tab name DOES NOT contain text similar to "Quick: <ConnectionName>"
  1. Double click on tab closes it
     1. Setting ON:
        1. Connect to a host
        1. Double click the connection tab
        1. Verify that the connection closes (or that a warning popup is shown for closing the connection)
     1. Setting OFF:
        1. Connect to a host
        1. Double click the connection tab
        1. Verify that nothing happens
  1. Always show panel selection dialog when opening connections
     1. Setting ON:
        1. Connect to a host
        1. Verify that the popup box is shown for selecting a panel
        1. Select a panel
        1. Verify that the new connection is docked to the panel you selected
     1. Setting OFF:
        1. Connect to a host
        1. Verify that the connection is docked to your currently selected panel or a new default panel is provided without a popup box
  1. Use only Notifications panel (no messagebox popups)
     1. Setting ON:
        1. Attempt to connect to a server that doesn't exist
        1. Verify that no error box pops up
        1. Verify that the Notifications panels has a message about not being able to connect
     1. Setting OFF:
        1. Attempt to connect to a server that doesn't exist
        1. Verify that an error box pops up with a message about not being able to connect
  1. Switch to Notifications panel on:
     1. Informations
        1. Setting ON:
        1. Setting OFF:
     1. Warnings
        1. Setting ON:
        1. Setting OFF:
     1. Errors
        1. Setting ON:
        1. Setting OFF:
1. Connections page
  1. Single click on connection opens it
     1. Setting ON:
        1. Click on a connection node in the connection tree (single click)
        1. Verify that the connection is initiated
     1. Setting OFF:
        1. Click on a connection node in the connection tree (single click)
        1. Verify that the connection is only selected in the tree
  1. Single click on opened connection switches to it
     1. Setting ON:
        1. Open 2 connections from the connection tree
        1. Click between the connections in the connection tree (single click)
        1. Verify that clicking an open connection in the connection tree switches to its connection tab
     1. Setting OFF:
        1. Open 2 connections from the connection tree
        1. Click between the connections in the connection tree (single click)
        1. Verify that clicking an open connection in the connection tree just selects that node in the tree. No changes should be made to the active connection tab.
  1. Set hostname like display name when creating new connections
     1. Setting ON:
        1. Create a new connection node in the connection tree
        1. Rename the connection node
        1. Verify that the "Hostname/IP" property for the connection is the same as the "Name" property
     1. Setting OFF:
        1. Create a new connection node in the connection tree
        1. Rename the connection node
        1. Verify that the "Hostname/IP" property does not change
  1. RDP Reconnection Count
  1. Auto Save every # Minutes
  1. For empty Username, Password or Domain fields use:
     1. no information
     1. my current credentials (windows logon info)
     1. the following
  1. When closing connections
     1. Warn me when closing connections
     1. Warn me only when closing multiple connections
     1. Warn me only when exiting mRemoteNG
     1. Do not warn me when closing connections
1. SQL Server page
  1. Just verify that this page exists. More in-depth testing will be performed in another section
1. Updates page
  1. Check for updates and announcements
     1. Daily
     1. Weekly
     1. Monthly
  1. Check Now
  1. Use a proxy server to connect
1. Theme page
  1. Change the theme
  1. Add a theme
  1. Default theme
1. Advanced page
  1. Write log file (mRemoteNG.log)
     1. Setting ON:
     1. Setting OFF:
  1. Encrypt complete connection file
     1. Setting ON:
     1. Setting OFF:
  1. Automatically get session information
     1. Setting ON:
     1. Setting OFF:
  1. Automatically try to reconnect when disconnected from server (RDP & ICA only)
     1. Setting ON:
     1. Setting OFF:
  1. Use custom PuTTY path
     1. Setting ON:
     1. Setting OFF:
  1. Launch PuTTY
     1. Verify that clicking this button launches the version of PuTTY used by mRemoteNG
  1. Maximum PuTTY wait time
  1. XULRunner path


### Quick Connect Toolbar
1. Click the chevron next to the protocol name
    1. Verify that a list of all supported protocols are shown
1. Click the world icon
    1. Verify that a list of all connection tree items are shown
    1. Currently connected entries have a 'play' icon
    1. Currently disconnected entries have a 'pause' icon
    1. Clicking an entry begins a connection
1. Starting conenctions
    1. Type a valid host and select a valid protocol
        1. Hitting 'enter' should connect to the host
        1. Clicking the protocol button should connect to the host
1. Quick Connect History
    1. Attempt to connect to several hosts by typing in the Connect text box. Use different protocols for some hosts
    1. Click the chevron to the right of the text box
    1. Verify that a list of recent Quick Connect attempts is shown


### External Programs
1. Clicking "New" button adds an item to the list
    1. Focus is immediately given to the "Display name" text box
1. Changing the given item in the editor area also changes the list view
    1. Display name
    1. Filename
    1. Arguments
    1. Wait for exit
    1. Try to integrate
1. Clicking "Delete" button removes selected item
1. Starting external tools
    1. Starting tool without file path does nothing
    1. Starting tool with valid file path works
1. Arguments (test with cmd.exe)
    1. Normal text arguments are passed to application
        1. `/k echo hello world`
    1. Special arguments are replaced by connection info data when the external tool is run against a connection info (right click connection tree entry and select external tool)
        1. `%NAME%`
        1. `%HOSTNAME%`
        1. `%PORT%`
        1. `%USERNAME%`
        1. `%PASSWORD%`
        1. `%DOMAIN%`
        1. `%DESCRIPTION%`
        1. `%MACADDRESS%`
        1. `%USERFIELD%`
    1. Environment variables are also expanded
        1. `%PATH%`
    1. Can access environment variables that overlap with mRemoteNG variables by using `\%`
        1. `\%HOSTNAME\%` (shows current machine name, not connection info hostname)
        1. `\%USERNAME\%` (shows current user name, not connection info username)
1. Can integrate the following programs (their window is always shown within ours):
    1. Notepad (tests normal hwnd handle programs)
1. Can integrate the following programs (their window is always shown within ours):
    1. Notepad (tests normal hwnd handle programs)


### Port Scan


### SSH File Transfer


### Miscellaneous tests
   1. Alt+Tab between mRemoteNG and another program, verify that nothing weird happens. Do this with and without an active connection open.