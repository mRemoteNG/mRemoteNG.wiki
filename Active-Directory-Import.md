## About
The Active Directory Import feature will scan your connected domain (by default) and let you import devices into the Connection panel.

## Use case
You have a number of Domain Controllers in your AD.  Instead of manually creating saved connections, you can import the entire `Domain Controllers` OU.

## How to use
1. Click `File > Import > Import from Active Directory` in the menu bar.
2. Fill out the domain you'd like to query.  The domain you're currently logged into will be filled by default.
3. Click the root, or a specific OU you'd like to import.
4. Check the `Import Sub OUs` if you'd like to import all the devices located within sub OUs on the currently selected OU.
5. Click the Import button.
6. A new folder with the name of the OU is added to the Connections panel.  Imported devices are added to that folder.