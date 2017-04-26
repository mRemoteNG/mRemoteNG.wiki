### mRemoteNG.log

The mRemoteNG.log is located in the following location:

**MSI/Installed version:** `%APPDATA%\mRemoteNG\mRemoteNG.log`

(example: `C:\Users\[username]\AppData\Roaming\mRemoteNG\mRemoteNG.log`)

 

**Portable version:** `[location of mRemoteNG.exe]\mRemoteNG.log`

### Crash at Startup

Try deleting your [user.config](https://github.com/mRemoteNG/mRemoteNG/wiki/User-settings-file) file:
https://support.microsoft.com/en-us/kb/956762

### Crash Information

* Provide the Stack Trace from the crash prompt or from the Windows Application Event Log ([example](https://blogs.msdn.microsoft.com/cobold/2010/03/01/collecting-crash-dumps/))
* Check `C:\Users\All Users\Microsoft\Windows\WER\Report*` folders for any reports related to mRemoteNG
* Check [`%LOCALAPPDATA%\CrashDumps`](https://msdn.microsoft.com/en-us/library/windows/desktop/bb787181(v=vs.85).aspx) for any mRemoteNG.exe.*.dmp files
* Attach the Error Reports, Dumps and mRemoteNG.log to a new [Issue](https://github.com/mRemoteNG/mRemoteNG/issues)