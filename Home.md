# Start Here

## Overview
Bank is a multi-system banking plugin for server admins.
This page is the quickest path to install, configure, and operate Bank safely.

## How It Works
Bank starts by loading configuration files, selecting a storage backend, registering commands and GUI handlers, then enabling player data loading and autosave.
Most admin changes are done in YAML files under `plugins/Bank/` and then applied with restart or `/bank admin reload`.

## Configuration
Admin setup order:
1. [Setup](Setup)
2. [Configuration System](Configuration-System)
3. [Storage and Persistence](Storage-and-Persistence)
4. [Commands and Permissions](Commands-and-Permissions)

Subsystem pages you will configure most often:
- `Bank.Save.*` and backend files for persistence
- `Bank.Type.*` for access modes (command/sign/block/npc)
- `Bank.Opentype.Subset.*` for limiting what `/bank open` can show
- `Bank.Money.*`, `Bank.Exp.*`, and `Bank.Loans.*` for economy rules

## Commands
Primary command root is `/bank`.
See [Commands and Permissions](Commands-and-Permissions) for complete command tree and permission mapping.

## Permissions
Permissions are split between command permissions (`conf/commands.yml`) and behavior permissions (`conf/permissions.yml`).
See [Commands and Permissions](Commands-and-Permissions).

## Data and Storage
Save backends: `SQLITE`, `MYSQL`, and `MONGODB`.
See [Storage and Persistence](Storage-and-Persistence).

## Examples
- New server setup: [Setup](Setup), then [Configuration System](Configuration-System), then [Commands and Permissions](Commands-and-Permissions)
- Multi-server deployment: [Storage and Persistence](Storage-and-Persistence) then [Backup, Recovery, and Migration](Backup-Recovery-and-Migration)

## Troubleshooting
If players cannot open their bank, start with world/gamemode restrictions, lock state, and storage connectivity.

## Related Pages
- [Commands and Permissions](Commands-and-Permissions)
- [Storage and Persistence](Storage-and-Persistence)
- [Configuration System](Configuration-System)
- [GUI and Inventory Interactions](GUI-and-Inventory-Interactions)
- [Admin Operations and Troubleshooting](Admin-Operations-and-Troubleshooting)
- [Backup, Recovery, and Migration](Backup-Recovery-and-Migration)
- [Version Compatibility and Known Limitations](Version-Compatibility-and-Known-Limitations)

## Contact
- Support Discord: [https://discord.gg/wkQ9pnG](https://discord.gg/wkQ9pnG)
- Spigot profile: [https://www.spigotmc.org/members/dablakbandit.20312/](https://www.spigotmc.org/members/dablakbandit.20312/)

