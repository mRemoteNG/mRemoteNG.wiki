Folders in mRemoteNG can not only be used to categorize connections but also to apply properties to the underlying connections.

_Example:_
You have 10 Remote Desktop enabled servers in one domain and 15 in another domain.
Normally you would spend a lot of time creating all those connections and setting the individual properties like username, password, etc.
In mRemote there is an easier way. You just create two folders, one for domain A and one for domain B and set all properties there.
Then create the Connections and let them inherit every property. The only properties left to fill on Connection basis are the Connection's name and hostname. Everything else will be inherited from the parent folder.

"Sounds cool, but how to do it?"
I'll show you how to do it!

First add a new folder.

![](https://github.com/mRemoteNG/mRemoteNG/blob/develop/mRemoteV1/Resources/Help/Screenshots/Configuration/10.png)

Then give it a name and fill all the properties you need (just like you did with the test Connection).

![](https://github.com/mRemoteNG/mRemoteNG/blob/develop/mRemoteV1/Resources/Help/Screenshots/Configuration/11.png)

![](https://github.com/mRemoteNG/mRemoteNG/blob/develop/mRemoteV1/Resources/Help/Screenshots/Configuration/12.png)

When you're done setting the values you can either just drag the test Connection inside the folder or create a new one.

![](https://github.com/mRemoteNG/mRemoteNG/blob/develop/mRemoteV1/Resources/Help/Screenshots/Configuration/13.png)

Right now nothing has changed and nothing will be inherited.
To enable inheritance switch to the inheritance view by clicking the dedicated button.


![](https://github.com/mRemoteNG/mRemoteNG/blob/develop/mRemoteV1/Resources/Help/Screenshots/Configuration/14.png)

The properties that show up now are almost the same as before, but you can only select yes or no.

![](https://github.com/mRemoteNG/mRemoteNG/blob/develop/mRemoteV1/Resources/Help/Screenshots/Configuration/15.png)

When no is selected the property will not be inherited, yes indicates an inherited property.
For this test set "Inherit Everything" to Yes.

Now if you switch back to the properties view (the button left of the inheritance button) you should see that not much is left of all those properties.

![](https://github.com/mRemoteNG/mRemoteNG/blob/develop/mRemoteV1/Resources/Help/Screenshots/Configuration/16.png)

Only the Name and Hostname/IP properties are left over, everything else will be inherited from the parent folder.
Of course you can also only let some of the properties be inherited.

Just play around with this a bit and you'll get the hang of it.