This page is meant to be a collection of common questions and odd quirks that you may experience when using mRemoteNG.


***
#### I can't open more than X number of RDP sessions. New sessions fail with error code 3334
The issue here is likely the amount of resources available to the RDP component to open the connection. This was alleviated in [MR-714](https://mremoteng.atlassian.net/browse/MR-714) and [MR-864](https://mremoteng.atlassian.net/browse/MR-864).

Other things you can do to help reduce the issue:
- On your RDP connections, set CacheBitmaps to False (this reduces the memory usage of each connection)
- Consider removing KB2830477 if you have it installed. This seems to increase the likelyhood of getting 3334 error codes.

***
