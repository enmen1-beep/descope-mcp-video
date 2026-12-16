# Fixing the Cursor MCP `uv` Error on Windows

## Problem

Cursor reported that the local MCP server could not start:

```text
'uv' is not recognized as an internal or external command,
operable program or batch file.
Connection closed
MCP error -32000
```

This means the server command in Cursor's `mcp.json` depends on `uv`, but `uv` is not installed or is not available in Cursor's environment.

The project file involved was:

```text
C:\Users\dell\Documents\AI_Project001\descope-mcp-video\v1_local.py
```

## Step 1: Find the Windows Python executable

Open PowerShell in the project folder and run:

```powershell
Get-Command python
Get-Command py
```

Use an absolute executable path, rather than relying on `python` or `py` being resolved inside Cursor.

An example result on this machine is:

```text
C:\Users\dell\AppData\Local\Microsoft\WindowsApps\python.exe
```

## Step 2: Open Cursor MCP configuration

Open:

```text
C:\Users\dell\.cursor\mcp.json
```

Find the entry for the local Notes server.

## Step 3: Replace the macOS-style `uv` command

The original configuration used an unavailable `uv` executable and a macOS project path.

Replace the server command with the absolute Windows Python executable and pass `v1_local.py` as the script argument.

Use this structure:

```json
{
  "mcpServers": {
    "user-notes-local": {
      "command": "C:\\Users\\dell\\AppData\\Local\\Microsoft\\WindowsApps\\python.exe",
      "args": [
        "C:\\Users\\dell\\Documents\\AI_Project001\\descope-mcp-video\\v1_local.py"
      ]
    }
  }
}
```

Adjust the Python path and project path if `Get-Command` returned a different location.

## Step 4: Save the configuration

Save `mcp.json` after replacing:

- `uv` with the absolute Windows Python executable
- the macOS project path with the Windows project path

Keep the JSON paths escaped with double backslashes.

## Step 5: Reload the MCP server

In Cursor:

1. Open MCP settings.
2. Find `user-notes-local` or `notes-local`.
3. Reload or restart the server.
4. If no reload button is available, fully restart Cursor.

## Step 6: Verify the server

The server should display a successful local connection and register these tools:

- `list_my_notes`
- `add_a_note`
- `delete_a_note`

Then test in Cursor with a prompt such as:

```text
Add a note saying MCP test
```

Follow with:

```text
Show my saved notes
```

## Step 7: If startup still fails

Confirm that Python can start the file directly:

```powershell
& "C:\Users\dell\AppData\Local\Microsoft\WindowsApps\python.exe" "C:\Users\dell\Documents\AI_Project001\descope-mcp-video\v1_local.py"
```

For a stdio server, this command may appear to wait silently. That is normal: it is waiting for MCP protocol messages on standard input.

If this command reports a missing package, install dependencies in the same environment:

```powershell
& "C:\Users\dell\AppData\Local\Microsoft\WindowsApps\python.exe" -m pip install fastmcp
```

Then restart Cursor and reload the server.

## Result

The MCP server now starts through Windows Python over stdio, loads `v1_local.py`, and registers as the `notes` server.
