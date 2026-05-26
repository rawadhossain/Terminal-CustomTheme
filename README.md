# 💻 Rawad's Terminal Setup Documentation (Windows Fresh Install)

> Goal: Restore my exact terminal setup in under 10 minutes on any new laptop.

This setup restores:

- Oh My Posh prompt
- My custom `.amro_modified.omp.json`
- FiraCode Nerd Font Propo
- Windows Terminal
- VS Code terminal
- Cursor terminal

---

# 0. Assumptions

I usually keep my user directory on:

```text
D:\Users\rawad
```

Theme location:

```text
D:\Users\rawad\.config\oh-my-posh\.amro_modified.omp.json
```

If future machine differs, replace paths accordingly.

---

# 1. Install Oh My Posh

Open PowerShell (Admin):

```powershell
winget install JanDeDobbeleer.OhMyPosh -s winget
```

Verify:

```powershell
oh-my-posh version
```

Expected:

```text
29.x.x
```

---

# 2. Restore Theme File

Create:

```powershell
mkdir D:\Users\rawad\.config\oh-my-posh -Force
```

Copy my theme:

```text
.amro_modified.omp.json
```

into:

```text
D:\Users\rawad\.config\oh-my-posh\
```

Verify:

```powershell
dir D:\Users\rawad\.config\oh-my-posh
```

Expected:

```text
.amro_modified.omp.json
```

---

# 3. Create PowerShell Profile

Create folder:

```powershell
New-Item -Path (Split-Path -Parent $PROFILE) -ItemType Directory -Force
```

Create profile:

```powershell
New-Item -Path $PROFILE -ItemType File -Force
```

Open:

```powershell
notepad $PROFILE
```

Delete everything.

Paste:

```powershell
Import-Module PSReadLine

oh-my-posh init pwsh --config "D:\Users\rawad\.config\oh-my-posh\.amro_modified.omp.json" | Invoke-Expression
```

Save.

---

# 4. Fix PowerShell Execution Policy

Run:

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Press:

```text
Y
```

---

# 5. Install Terminal Font (IMPORTANT)

Install:

```powershell
oh-my-posh font install firacode
```

This installs:

```text
FiraCode Nerd Font
FiraCode Nerd Font Propo
```

Verify:

```powershell
[System.Drawing.Text.InstalledFontCollection]::new().Families.Name | Select-String "Fira"
```

---

# 6. Configure Windows Terminal

Open:

```text
Windows Terminal
```

Go:

```text
Settings
→ Profiles
→ Windows PowerShell
→ Appearance
→ Font Face
```

Select:

```text
FiraCode Nerd Font Propo
```

Save.

Close ALL terminal windows.

Open terminal again.

---

# 7. Configure VS Code

Open:

```text
Ctrl + Shift + P
```

Search:

```text
Preferences: Open User Settings (JSON)
```

Ensure:

```json
{
	"terminal.integrated.fontFamily": "FiraCode Nerd Font Propo",
	"terminal.integrated.fontSize": 15
}
```

Then:

```text
Terminal
→ Kill All Terminals
→ New Terminal
```

---

# 8. Configure Cursor

Open:

```text
Ctrl + Shift + P
```

Open:

```text
Preferences: Open User Settings (JSON)
```

Add:

```json
{
	"terminal.integrated.fontFamily": "FiraCode Nerd Font Propo",
	"terminal.integrated.fontSize": 15
}
```

Restart Cursor.

Create new terminal.

---

# 9. Verify Setup

Run:

```powershell
oh-my-posh debug
```

Check:

```text
Config path:
D:\Users\rawad\.config\oh-my-posh\.amro_modified.omp.json
```

Expected prompt:

```text
 Rawad on  ~
```

NOT:

```text
□ Rawad on □ ~
```

---

# 10. Known Issues

## CONFIG NOT FOUND

Theme path wrong.

Verify:

```powershell
dir D:\Users\rawad\.config\oh-my-posh
```

---

## Get-PSReadLineKeyHandler errors

Profile missing PSReadLine.

Profile MUST contain:

```powershell
Import-Module PSReadLine
```

---

## VS Code warning ⚠

Terminal → Relaunch Terminal

OR:

```text
Terminal
→ Kill All Terminals
→ New Terminal
```

---

## Icons appear in Windows Terminal but not VS Code

FiraCode not installed.

Run:

```powershell
oh-my-posh font install firacode
```

Restart editor.

---

# Done ✅

Future setup time:
~5–10 minutes
No debugging required.
