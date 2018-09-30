## Overview

This document will list out all testing scenarios that should be performed before releasing a version to the public.

At the moment, all acceptance testing must be performed manually. This should be automated as soon as possible.
> Table of contents
> - [Loading the program](#loading-the-program)
> - [Testing Connections](#testing-connections)
> - [Main Menus](#main-menus)
>     - [File Menu](#file-menu)
>     - [View Menu](#view-menu)
>     - [Tools Menu](#tools-menu)
>     - [Help Menu](#help-menu)
> - [Toolbars](#toolbars)
> - [Connection Tree Panel](#connection-tree-panel)
>     - [Button Menu](#button-menu)
>     - [Renaming Tree Items](#renaming-tree-items)
>     - [Moving Tree Items](#moving-tree-items)
>     - [Context Menu](#context-menu)
>     - [Search Bar](#search-bar)
> - [Config Panel](#config-panel)
>     - [Button Menu Strip](#button-menu-strip)
>     - [Property Grid](#property-grid)
> - [Connection Window](#connection-window)
> - [Options window](#options-window)
>     - [Startup/Exit page](#startupexit-page)
>     - [Appearance page](#appearance-page)
>     - [Tabs & Panels page](#tabs--panels-page)
>     - [Notifications page](#notifications-page)
>     - [Connections page](#connections-page)
>     - [Credentials page](#credentials-page)
>     - [SQL Server page](#sql-server-page)
>     - [Updates page](#updates-page)
>     - [Theme page](#theme-page)
>     - [Advanced page](#advanced-page)
> - [Quick Connect Toolbar](#quick-connect-toolbar)
> - [External Programs](#external-programs)
>     - [List view](#list-view)
>     - [Bottom edit area](#bottom-edit-area)
>     - [Context menu / button menu](#context-menu--button-menu)
>     - [Starting external tools](#starting-external-tools)
>     - [Arguments](#arguments)
> - [Port Scan](#port-scan)
> - [SSH File Transfer](#ssh-file-transfer)
> - [Miscellaneous tests](#miscellaneous-tests)

## Scenarios

### Loading the program
1. Load with confCons in standard location
1. Load with confCons in a custom location
1. Loading without any confCons file available (standard location/custom location) should prompt for what to do
    - Create new file
    - Load existing file
    - Import an existing file
    - Exit
1. Load with corrupt confCons
    - Should see error message about not being able to load. mRemoteNG exits.
1. Load with password protected confCons
     1. With mRemoteNG closed, open a password protected connection file.
         1. Enter the correct password. The connection file should load.
         1. Enter an incorrect password. You should be prompted for a password again.
         1. Enter an incorrect password 3 times. You should be prompted for how to proceed.
             1. Select "Create a new connection file". A new file should be created and loaded at the path that you specify.
             1. Select "Open a different file". You should be prompted to select a file. That file should be loaded correctly.
             1. Select "Exit". mRemoteNG should immediately close. Ensure connection file has not been overwritten.
         1. Click "Cancel". You should be prompted for how to proceed.
             1. Select "Create a new connection file". A new file should be created and loaded at the path that you specify.
             1. Select "Open a different file". You should be prompted to select a file. That file should be loaded correctly.
             1. Select "Exit". mRemoteNG should immediately close. Ensure connection file has not been overwritten.
     1. With mRemoteNG opened and a connection file loaded, open a password protected connection file (must be different from the one currently loaded).
         1. Enter the correct password. The connection file should load.
         1. Enter an incorrect password. You should be prompted for a password again.
         1. Enter an incorrect password 3 times. You should be prompted for how to proceed.
             1. Select "Create a new connection file". A new file should be created and loaded at the path that you specify.
             1. Select "Open a different file". You should be prompted to select a file. That file should be loaded correctly.
             1. Select "Exit". mRemoteNG should immediately close. Ensure connection file has not been overwritten.
             1. Select "Cancel". The load operation should be aborted and the original connection file should remain loaded.
         1. Click "Cancel". You should be prompted for how to proceed.
             1. Select "Create a new connection file". A new file should be created and loaded at the path that you specify.
             1. Select "Open a different file". You should be prompted to select a file. That file should be loaded correctly.
             1. Select "Exit". mRemoteNG should immediately close. Ensure connection file has not been overwritten.
             1. Select "Cancel". The load operation should be aborted and the original connection file should remain loaded.
1. Load using [[Command Line Switches]]
     1. Test with each switch by itself
     1. Test combinations of switches
     1. Test loading confCons with /c switch
         1. From local path
         1. From network UNC path (\\server\folder)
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

#### File Menu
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

#### View Menu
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

#### Tools Menu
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

#### Help Menu
1. mRemoteNG Help
1. Website
     1. Verify that this opens the mRemoteNG website homepage
1. Donate
     1. Verify that this opens the mRemoteNG website Contribute page
1. Support Forum
     1. Verify that this opens the mRemoteNG forum
1. Report A Bug
     1. Verify that this opens the mRemoteNG page for reporting bugs
1. Check for updates
     1. Verify that the page reports the correct version number for the installed application
     1. Verify that the page reports the correct version number for the currently available version
1. About
     1. Verify this page reports the correct version number of the installed application
        - To get correct version number: right click mremoteng.exe -> Properties -> Details -> Product version
     1. Verify copyright information is shown
     1. Verify credits are shown
     1. Verify change log is shown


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
            - `\%COMSPEC\%`
        1. Try with Notepad (tests standard hwndhandle programs)
            - `%windir%\system32\notepad.exe`


### Connection Tree Panel
#### Button menu
1. New Connection
     1. With connection selected: should create connection in same folder as selected item
     1. With folder selected: should create connection in that folder
     1. With nothing selected: should create connection in the root connections node
1. New Folder
     1. With connection selected: should create folder in same folder as selected item
     1. With folder selected: should create folder in that folder
     1. With nothing selected: should create folder in the root connections node
1. View
     1. Expand all folders
     1. Collapse all folders
1. Sort
     1. Ascending

#### Renaming tree items
1. For "connection" node, "folder" node, "root" node
     1. Context menu
        1. Right click node → Rename
        1. Node name should become a text box and allow renaming. Rename node and enter/click somewhere else
        1. Verify that tree node and the Config window value for the node name has correctly changed
     1. Config panel rename
        1. Select node
        1. Modify name in the Config panel
        1. Verify that tree node and the Config window value for the node name has correctly changed
     1. Keyboard Shortcut
        1. Select folder node and use the keyboard shortcut for renaming nodes
        1. Node name should become a text box and allow renaming. Rename node and enter/click somewhere else
        1. Verify that tree node and the Config window value for the node name has correctly changed
     1. Cancel rename
         1. Begin renaming node
         1. Press `Esc` key
         1. Node name should not have changed
1. For "PuTTY Saved Sessions" node and "PuTTY connection" node
     1. Context menu
        1. The Rename menu item should be disabled or not visible for this node type
     1. Config panel rename
        1. The Name property should be read-only for this node type
     1. Keyboard Shortcut
        1. Select PuTTY Saved Sessions root node and use the keyboard shortcut for renaming nodes
        1. Verify that nothing happens

#### Moving tree items
1. Folder
     1. Drag a folder (empty) to a different folder
     1. Drag a folder with one item in it to a different folder
     1. Drag a folder that contains a folder that contains a connection to a different folder. (Moving a folder with nested items)
     1. Drag a folder between two connections in a different folder. (Folder should be moved to the same folder level as that connections and be placed between them)
     1. Attempt to drag a folder onto a connection. Verify that the cursor changes and the folder is not moved.
     1. Attempt to drag a folder onto itself. Verify that the cursor changes, an error message similar to "Cannot drag node onto itself", and the folder is ultimately not moved.
     1. Attempt to drag a folder onto one of its children. Verify that the cursor changes, an error message similar to "Cannot drag parent node onto child", and the folder is ultimately not moved.
     1. Attempt to drag a folder onto the PuTTY Saved Sessions root node (cursor should change and nothing else happens)
     1. Attempt to drag a folder onto a PuTTY connection node (cursor should change and nothing else happens)
1. Connection
     1. Drag a connection to a different folder
     1. Drag a connection between two connections in a different folder. The dragged connection should be moved to the same folder level as the target connections and be placed between them.
     1. Attempt to drag a connection onto another connection. Verify that the cursor changes and the connection is not moved.
     1. Attempt to drag a connection onto itself (cursor should change and nothing else happens)
     1. Attempt to drag a connection onto the PuTTY Saved Sessions root node (cursor should change and nothing else happens)
     1. Attempt to drag a connection onto a PuTTY connection node (cursor should change and nothing else happens)
1. Root node (named "Connections")
     1. Attempt to drag the root node. Verify that the cursor changes, an error message similar to "This node is not draggable", and the node is not moved.
1. PuTTY Saved Sessions root node
     1. Attempt to drag the PuTTY Saved Sessions root node. Verify that the cursor changes, an error message similar to "This node is not draggable", and the node is not moved.
1. PuTTY connection
     1. Attempt to drag a PuTTY connection node - nothing should happen
#### Context menu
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
        1. Non-empty folder (no nesting -    1+ connection nodes)
           1. Verify that the folder and all connection nodes are duplicated
        1. Non-empty folder (with nesting - contains a folder that contains other items)
           1. Verify that the folder and all sub-items are duplicated (fully recursive duplication)
     1. Rename (just verify that the menu item exists - thorough testing of this is done in another section)
     1. Delete
        1. Empty folder
           1. Verify the folder is deleted
        1. Non-empty folder (no nesting -    1+ connection nodes)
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
     1. Transfer File (SSH)
       1. Verify that menu item is active for PuTTY connections
     1. When you click it, the following items are filled in the file transfer window
        - Hostname
        - Username
        - Port

#### Search bar
1. Test with Tools -> Options -> `Filter search matches in connection tree` turned off (unchecked)
    1. When the connection tree panel has focus, "Ctrl-F" puts cursor in search box
    1. When search box has focus, "Esc" releases focus
    1. Matching
       1. The first match is selected as user types
       1. No item is selected if nothing matches search term
       1. Does not match root nodes (Connections or PuTTY Saved Sessions)
       1. Matches are not case sensitive
    1. "Down arrow" selects next matching item
    1. "Up arrow" selects previous matching item
    1. "Enter" begins a connection with currently selected item
1. Test with Tools -> Options -> `Filter search matches in connection tree` turned on (checked)
    1. When the connection tree panel has focus, "Ctrl-F" puts cursor in search box
    1. When search box has focus, "Esc" releases focus
    1. Matching
       1. Only matching entries are displayed in the connection tree
       1. No nodes are shown if nothing matches search term
       1. Matches are not case sensitive
       1. With filtering active
           1. Add a new connection. It should remain visible in the tree while it is in edit mode
               1. Set its name so that it matches the filter text. It should remain visible
               1. Set its name so that it does not match the filter text. It should no longer be visible
           1. Delete a connection or folder
           1. Rename an item so it no longer matches the filter. It should no longer be visible
    1. "Down arrow" selects next matching item
    1. "Up arrow" selects previous matching item
    1. "Enter" begins a connection with currently selected item


### Config Panel
#### Button Menu Strip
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

#### Property Grid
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
#### Startup/Exit page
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
     1. Setting ON:
         1. Close and reopen mRemoteNG
         1. Try to open another instance of mRemoteNG. Verify that only one instance is open.
         1. If mRemoteNG was minimized, it should be un-minimized and brought into focus
1. Check proper installation of components at startup
     1. Setting ON:
         1. Open mRemoteNG
         1. Verify that the Components Check panel is opened automatically
     1. Setting OFF:
         1. Open mRemoteNG
         1. Verify that the Components Check panel is NOT opened automatically

#### Appearance page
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

#### Tabs & Panels page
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
         1. Verify that the connection tab name contains text similar to "\<ConnectionName\> (\<domain\>\\\<username\>)"
     1. Setting OFF:
         1. Connect to a host using the connection tree - ensure the node had the username property set
         1. Verify that the connection tab name DOES NOT contain text similar to "\<ConnectionName\> (\<domain\>\\\<username\>)"
1. Show protocols on tab names
     1. Setting ON:
         1. Connect to a host
         1. Verify that the connection tab name contains text similar to "\<Protocol\>: \<ConnectionName\>"
     1. Setting OFF:
         1. Connect to a host
         1. Verify that the connection tab name DOES NOT contain text similar to "\<Protocol\>: \<ConnectionName\>"
1. Identify quick connect tabs by adding the prefix "Quick:"
     1. Setting ON:
         1. Connect to a host using the Quick Connect toolbar
         1. Verify that the connection tab name contains text similar to "Quick: \<ConnectionName\>"
     1. Setting OFF:
         1. Connect to a host using the Quick Connect toolbar
         1. Verify that the connection tab name DOES NOT contain text similar to "Quick: \<ConnectionName\>"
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
1. Create an empty panel when mRemoteNG starts
    1. Setting ON
        1. The `Panel Name` text box below this setting should become enabled
        1. Restart mRemoteNG
        1. Verify that a new empty panel with the name specified in the `Panel Name` setting is created
    1. Setting OFF
        1. The `Panel Name` text box below this setting should be disabled
        1. Restart mRemoteNG
        1. Verify that no panel is created on startup

#### Notifications page
1. Show these message types
    1. Debug
        1. Setting ON
            1. Restart mRemoteNG
            1. Verify that informational messages are shown in the notifications panel
        1. Setting OFF
            1. Restart mRemoteNG
            1. Verify that no informational messages are shown in the notifications panel
    1. Informations
        1. Setting ON
            1. Save the connection file
            1. Verify that informational messages are shown in the notifications panel
        1. Setting OFF
            1. Save the connection file
            1. Verify that no informational messages are shown in the notifications panel
    1. Warnings
        1. Setting ON
            1. Attempt to connect to host that has no `Hostname` property set
            1. Verify that a warning message is shown in the notifications panel
        1. Setting OFF
            1. Attempt to connect to host that has no `Hostname` property set
            1. Verify that no warning message is shown in the notifications panel
    1. Errors
        1. Setting ON
        1. Setting OFF
1. Switch to Notifications panel on:
     1. Informations
         1. Setting ON
         1. Setting OFF
     1. Warnings
         1. Setting ON
         1. Setting OFF
     1. Errors
         1. Setting ON
         1. Setting OFF
1. Logging
    1. Click `Open File` button. Ensure log file is opened
    1. Uncheck `Log to application directory`, ensure `Choose Path` and `Use Default`
        1. Click `Choose Path` and set a custom log file path. Ensure new log messages are saved to custom file.
        1. Click `Use Default`. Ensure the log file path is set to the same directory as the mRemoteNG.exe file.
    1. Toggle each checkbox under "Log these message types". When on, ensure messages are logged. When off, make sure messages are not logged.
        - Debug
        - Informations
        - Warnings
        - Errors
1. Popups
    1. Toggle each checkbox under "Show these message types". When on, ensure a popup is shown for the message. When off, make sure no popup is shown for message.
        - Debug
        - Informations
        - Warnings
        - Errors

#### Connections page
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

#### Credentials page
1. For empty Username, Password, and Domain fields use:
    1. `None`
    1. `My current credentials (Windows logon information)`
    1. `The following`

#### SQL Server page
1. Just verify that this page exists. More in-depth testing will be performed in another section

#### Updates page
1. Check for updates and announcements
     1. Daily
     1. Weekly
     1. Monthly
1. Check Now
1. Use a proxy server to connect

#### Theme page
1. Change the theme
1. Add a theme
1. Default theme

#### Advanced page
1. Automatically get session information
     1. Setting ON:
     1. Setting OFF:
1. Automatically try to reconnect when disconnected from server (RDP & ICA only)
     1. Setting ON:
         1. Connect to a server over RDP
         1. Cause a disconnection (one way is to restart the server)
         1. The connection image will be replaced by a small dialog that has a status light, a "Connect when ready" checkbox, and a "Close" button.
     1. Setting OFF:
         1. Connect to a server over RDP
         1. Cause a disconnection (one way is to restart the server)
         1. The connection should be closed
1. Use custom PuTTY path
     1. Setting ON:
     1. Setting OFF:
1. Launch PuTTY
     1. Verify that clicking this button launches the version of PuTTY used by mRemoteNG
1. Maximum PuTTY wait time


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
#### List view
1. Can group/ungroup items
1. Can sort by any column
1. Can edit cells in list view with hotkey `F2`
1. Editing a cell in the list view updates the appropriate editor area control
1. Toggling `Show On Toolbar` makes the tool appear/disappear from toolbar

#### Bottom edit area
1. Editing a control updates the appropriate cell in the table
1. When Try to Integrate is checked, the Wait for Exit checkbox is disabled (greyed out)
1. File name -> `Browse` fills in text box with chosen file path
1. Working directory -> `Browse` fills in text box with chosen folder path
1. Toggling `Show On Toolbar` makes the tool appear/disappear from toolbar

#### Context menu / button menu
1. New button
     1. Always enabled, even if no tool selected
     1. Clicking "New" button adds an item to the list
         1. Focus is immediately given to the "Display name" text box
     1. Hotkey `Shift` + `F4` adds a new item
1. Delete button
     1. Disabled when no tool selected
     1. Enabled when one or more tools selected
     1. Select one tool, clicking Delete should remove the tool
     1. Select multiple tools, clicking `Delete` should remove all selected tools
     1. After deleting an item that isnt the bottom-most item, the next item in the list should be selected
     1. After deleting an item that is the bottom-most item, the new bottom-most item will be selected
     1. After deleting the last item from the list, no items will be selected. The editor controls will be cleared
     1. Hotkey `Del` attempts to delete item
1. Launch button
     1. Disabled when no tool selected
     1. Enabled when one or more tools selected
     1. Select one tool, clicking Launch should start the tool
     1. Select multiple tools, clicking Launch should start all selected tools

#### Starting external tools
1. File path
     1. Starting tool without file path does nothing
     1. Starting tool with valid file path works
         1. Test with local path
         1. Test with network UNC path (\\server\folder)
1. Working directory
     1. When `Working Directory` is set, app starts in that directory
     1. When `Working Directory` is not set, app starts in its default directory
1. Wait for exit
     1. When checked, mRemoteNG will not respond to input until external app exits
     1. When not checked, mRemoteNG responds to user input as normal
1. Run elevated
     1. When checked, app is run as administrator
     1. When not checked, app is run as current user
1. Try to Integrate
     1. When checked, the following external apps start up within mRemoteNG (can check more, these are bare minimum)
         1. Notepad
         1. Cmd.exe
     1. When not checked, external apps start in their own windows (outside of mRemoteNG)

#### Arguments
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
1. Environment variables can be expanded by using `\%`, even if they overlap with mRemoteNG variables
     1. `\%PATH\%`
     1. `\%HOSTNAME\%` (shows current machine name, not connection info hostname)
     1. `\%USERNAME\%` (shows current user name, not connection info username)


### Port Scan


### SSH File Transfer


### Miscellaneous tests
1. Alt+Tab between mRemoteNG and another program, verify that nothing weird happens. Do this with and without an active connection open.