# elmer-syncd

ElmerSyncd is a cross-platform Go server for DOSwriter desktop file synchronization. It provides a root-scoped HTTP file API and a WebSocket endpoint for LAN file browsing and synchronization.

## Table of Contents

- [Section 1. Running elmer-syncd from Windows console](#section-1-running-elmer-syncd-from-windows-console)
- [Section 2. Running elmer-syncd from Linux console](#section-2-running-elmer-syncd-from-linux-console)
- [Section 3. Building elmer-syncd on Windows](#section-3-building-elmer-syncd-on-windows)
  - [3a. Building from Command or PowerShell terminal](#3a-building-from-command-or-powershell-terminal)
  - [3b. Building from VS Code](#3b-building-from-vs-code)
- [Section 4. Building elmer-syncd on Linux](#section-4-building-elmer-syncd-on-linux)
- [Section 5. Coding an elmer-syncd Client](#section-5-coding-an-elmer-syncd-client)

## Section 1. Running elmer-syncd from Windows console

### Requirements

- Windows 10 or later
- A built `elmer-syncd.exe`
- Go is not required when running a prebuilt executable

### 1.1 Installing elmer-syncd.exe on Windows

Download the elmer-syncd.exe executable :


`elmer-syncd.exe` is a Windows console executable. It does not require a graphical application interface.

### 1.1.1. Copy the executable to a Windows folder

1. Create a folder for command-line utilities, for example:
   `C:\Tools\elmer-syncd`
2. Copy `elmer-syncd.exe` into this folder.

### 1.1.2. Add the folder to the Windows PATH

Adding the folder to the Windows `Path` environment variable allows `elmer-syncd.exe` to be executed from any Command Prompt or PowerShell location.

1. Open the Windows Start menu and search for **Edit the system environment variables**.
2. Select **Environment Variables**.
3. Under **User variables**, select `Path` and click **Edit**.
4. Click **New** and enter:
   `C:\Tools\elmer-syncd`
5. Click **OK** to close all dialogs.

Use the User Path rather than System Path if the executable is only needed by your account.

Close and reopen any existing terminal windows so they receive the updated PATH.

### 1.1.3. Open a terminal from File Explorer

To open a terminal directly in the folder currently displayed in File Explorer:

1. Navigate to the desired folder.
2. Click the address bar.
3. Type `cmd` or `powershell`.
4. Press Enter.

The terminal opens with that folder as its working directory.

### 1.1.4. Reference

Microsoft documentation:

[PATH command — Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/path)

This explains how Windows uses the PATH environment variable to locate executable files.

### 1.1.5 Display Help screen

<p>Run elmer-syncd in Help mode after installing in a folder and adding to the Window PATH. Running without arguments or with a Help option prints Help and exits. It does not start the server.

These console commands :
<br>elmer-syncd
<br>elmer-syncd -h
<br>elmer-syncd --help
<br>Will output this Help message :

<br>ElmerSyncd - LAN file sync server
<br>Usage:
<br>  elmer-syncd [options]
<br>Options:
<br>  -root string       root directory to expose (default ".")
<br>  -bind string       bind address (default "127.0.0.1")
<br>  -port int          port to listen on (default 12345)
<br>  -token string      API token (optional)
<br>  -allow-lan         listen on 0.0.0.0 for LAN access
<br>  -show-ip           print LAN IP addresses and example URLs, then exit
<br>  -help, --help, -h  show this help screen
<br>Example:
  <br>elmer-syncd --root "C:\ClientApp-files" --port 12345 --token "token1234" --allow-lan

### Start the server

Use a dedicated folder as the allowed file root:

```powershell
elmer-syncd --root "C:\ClientApp-files" --port 12345 --token "token1234" --allow-lan
```

Available arguments:

| Argument | Default | Description |
|---|---|---|
| `--root` | `.` | Directory exposed to remote clients |
| `--bind` | `127.0.0.1` | Address on which the server listens |
| `--port` | `12345` | HTTP and WebSocket port |
| `--token` | empty | Optional API token |
| `--allow-lan` | false | Sets bind address to `0.0.0.0` |
| `--show-ip` | false | Prints LAN addresses and example URLs, then exits |

If `--root` is omitted, the server uses the process working directory. If `--token` is omitted, token authentication is disabled.


If you get errors when trying to connect from the client, run these tests from Windows after the server starts:

```powershell
Invoke-RestMethod `
  -Uri "http://127.0.0.1:12345/api/list?path=." `
  -Headers @{ "X-API-Token" = "token1234" }
```

Or:

```powershell
curl.exe -i -H "X-API-Token: token1234" "http://127.0.0.1:12345/api/list?path=."
```

For Android or another device on the LAN, replace `127.0.0.1` with the Windows PC's LAN IP address. Allow TCP port `12345` through Windows Firewall. Press `Ctrl+C` to stop the server.

