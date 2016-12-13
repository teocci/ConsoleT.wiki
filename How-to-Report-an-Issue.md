Do not confuse forum and bug tracker. If you have questions concerning ConsoleZ use [![Join the chat at https://gitter.im/cbucher/console](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/cbucher/console?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge); otherwise, use a dedicated community web site, where people take time to help you, like stackoverflow or superuser.

# How to file a bug

1. Check if you **cannot** reproduce your problem **without** ConsoleZ. In this case, this is not a ConsoleZ bug and so don't create an issue.
Keep in mind that:

  * ConsoleZ is not a shell. The shell is the one you configured in tabs settings.
  * ConsoleZ reads the UNICODE console buffer and draw it.
ConsoleZ does not interpret, does not change, does not convert the characters.
You can show the hidden Windows console to be sure.
![show console window](https://github.com/cbucher/console/wiki/console_window.png)


2. Go to ConsoleZ [download section](https://github.com/cbucher/console/wiki/Downloads)
3. Verify if the latest version (experimental, beta or release) doesn't fix your problem
4. Go to ConsoleZ [issue tracker on GitHub](https://github.com/cbucher/console/issues)
5. Search for existing issues using the search field at the top of the page
6. File a new issue including the info listed below

_**When filing a new bug, please include:**_

* **Descriptive title** - use keywords so others can find your bug (avoiding duplicates)
* **Steps** to trigger the problem that are specific, and repeatable
What happens when you follow the steps, and **what you expected to happen** instead.
Include the exact text of any error messages if applicable (or upload screenshots).
* **Diagnostic report** - Create a diagnostic report and post it as code (surrounded by triple backquotes)
![diagnose](https://github.com/cbucher/console/wiki/diagnose.png)
* Include **only one** problem per ticket
* If you report a **crash**, you must provide a **crash dump**.

    By default, if you don't have installed a post mortem debugger, use Windows Error Reporting (WER). If you have installed Visual Studio you have replaced WER by Visual Studio. Verify the registry settings located in `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\AeDebug` to be sure.

    To generate a crash dump with **WER**: create registry key `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps`. If you didn't install a post mortem debugger, you should find crash dump here: `%LOCALAPPDATA%\CrashDumps`. (If you need assistance, you can read [this documentation](https://msdn.microsoft.com/en-us/library/windows/desktop/bb787181%28v=vs.85%29.aspx)).

    To generate a crash dump with **Visual Studio**: if Visual Studio is not installed as post mortem debugger, attach Visual Studio to the console.exe process or the shell process (depending on what is crashing). The shell PID is displayed in ConsoleZ status bar. When the crash occurred, type this command: `.dump /map C:\filename.dmp`. That is a period before the word dump (very important!).

    To generate a crash dump with **WinDbg**: if WinDbg is not installed as post mortem debugger, attach WinDbg to the console.exe process or the shell process (depending on what is crashing). The shell PID is displayed in ConsoleZ status bar. When the crash occurred, use the menu `Debug/Save Dump As...`.

    **Zip it and upload it to Dropbox, Google Drive, or a similar service, then indicate the link in the issue.**