## About
The Port Scan feature (under `Tools > Port Scan`) is similar to a [nmap](https://nmap.org/) port scan.  It will scan a range of IP addresses and to determine if specific mRemoteNG supported protocols are active.  Hosts can then be bulk imported into mRemoteNG.

## Example use case
You've just inherited a new network with little to no documentation.  Inputting a range of IP addresses and scanning your entire network should give you a good idea of what is currently online.  Importing those devices will then give you a quick (relatively, scanning a large subnet will take a while) way to get into those devices.

## How to use
1. Start the Port Scan feature by clicking `Tools > Port Scan` in the menu bar.
2. Input your Start IP and End IP of the range you'd like to scan.
3. Enter the Start Port and End Port that mRemoteNG should test for.  **Hint: if you leave this at the default of `0` & `0`, the test will be for the default protocol ports that mRemoteNG supports.**
4. Click Scan
5. Wait. Possibly a long time.
6. The table will populate, and eventually you'll get a notification that the scan has completed.  Alternatively, you can press Stop to end the scan at any time.
7. Change the dropdown to the protocol you'd like to import and click Import.