# Agent Context — Laptop Map

This folder is the canonical reference for any AI agent working on this laptop.
Read this first to understand the file system, organization rules, and user preferences.

## Quick Navigation

| File | What it covers |
|------|---------------|
| `system_map/drive_c.md` | Full C:\ structure, what each folder contains |
| `system_map/users.md` | aadi + krishna user profiles |
| `system_map/onedrive.md` | OneDrive setup, what's backed up |
| `system_map/git_repos.md` | All git repos on this machine |
| `system_map/tools.md` | Installed dev tools and SDKs |
| `references/category_rules.md` | How files are categorized, naming conventions |
| `references/user_prefs.md` | User preferences, patterns, and common tasks |

## Golden Rules

1. **NEVER touch** hidden folders (`.xxx`), Windows system folders (`Windows`, `Program Files`, `ProgramData`, `System Volume Information`, etc.)
2. **NEVER touch** `oraclexe/`, `oem/`, `etc/` on C:\ — installed system software
3. **Users/** folders: Only reorganize non-hidden items. Keep `AppData`, `NTUSER.DAT`, `Desktop`, `Documents`, `Downloads`, `Music`, `Pictures`, `Videos` shell folders intact
4. **OneDrive Desktop** is no longer backed up — Desktop is now `C:\Users\aadi\Desktop` (local)
5. **Category folders** on C:\: `Projects`, `Personal`, `Learning`, `Tools`, `Installers`, `Backups`, `Media`
6. **Heavy files** go to C:\ — OneDrive has only 5 GB, keep lightweight there
