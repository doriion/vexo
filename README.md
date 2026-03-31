# vexo

## Windows: PowerShell Execution Policy Error

If you see this error when running `claude` on Windows:

```
claude : Impossible de charger le fichier ...\claude.ps1, car l'exécution de scripts est désactivée sur ce système.
```

or in English:

```
claude : File ...\claude.ps1 cannot be loaded because running scripts is disabled on this system.
```

This is a Windows PowerShell execution policy restriction. Fix it with one of the following options:

### Option 1: Allow scripts for the current user (recommended)

Run this once in PowerShell as your normal user:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Then retry running `claude`.

### Option 2: Bypass for the current session only

```powershell
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process
claude
```

### Option 3: Use `npx` instead

```powershell
npx claude
```

### Option 4: Use `cmd.exe` or Windows Terminal with cmd

```cmd
claude
```

The execution policy restriction only applies to PowerShell. `cmd.exe` runs `.cmd` wrappers instead of `.ps1` scripts and is not affected.

---

For more details on PowerShell execution policies, see:
https://go.microsoft.com/fwlink/?LinkID=135170
