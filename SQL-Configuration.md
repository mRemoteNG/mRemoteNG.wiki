## Warning

_**The SQL feature is in an early beta stage and not intended for use in an productive environment!
I recommend you to do a full backup of your connections and settings before switching to SQL Server.**_

## Steps to configure your SQL Server

1. Create a new Database called "mRemoteNG" on your SQL Server.
1. Run the SQL Script below on the newly created Database.
1. Give the users that you want to grant access to the mRemote Connections Database Read/Write permissions on the Database.

## Steps to configure mRemoteNG for SQL

1. Start mRemoteNG if it's not already running.
1. Go to Options - Connections.
1. Check the box that says "Use SQL Server to load & save connections".
1. Fill in your SQL Server hostname or ip address.
1. If you do not use your Windows logon info to authenticate against the SQL Server fill in the correct Username and Password.
1. Click OK to apply the changes. The main window title should now change to "mRemoteNG | SQL Server".
1. Now click on File - Save to update the tables on your SQL Server with the data from the loaded connections xml file. (Do not click File - New, this doesn't work yet)
1. You should now be able to do everything you were able to do with the XML storage plus see the changes live on another mRemoteNG instance that is connected to the same Database.

## SQL Table creation Script
[Click here to view the SQL script](../blob/develop/mRemoteV1/Resources/Help/SQLScript.txt)