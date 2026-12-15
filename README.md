# Personal Agent Toolkit

My deployment repository for the skills, MCP settings, hooks, and agents I use across multiple devices. [Skillshare](https://github.com/runkids/skillshare) manages the collection and distributes resources to my AI tools; Git keeps the shared files in sync between machines.

This repository holds **third-party vendored skills** only. Personal skills and global instructions (`AGENTS.md`) live in [enihsyou/dotfiles](https://github.com/enihsyou/dotfiles) and are linked to the AI tools' directories by dotbot on each device.

## Usage

1. Install Skillshare using its [setup instructions](https://github.com/runkids/skillshare#readme).
2. Clone this repository directly into Skillshare's storage directory (`~/.config/skillshare` on macOS/Linux, `%APPDATA%/skillshare` on Windows). The repository's `skills/` and `extras/` directories become Skillshare's sources.
3. Configure each device's targets in the local `config.yaml`, with `git_root: root`.
4. Deploy the collection:

   ```sh
   skillshare sync --all -g
   ```

After publishing changes from one device, update another with:

```sh
skillshare pull
skillshare sync --all -g
```

`config.yaml` is excluded from Git. Paths, target selections, and any MCP or hook definitions stored there must be configured on each device. Only files tracked in this repository travel between devices.

## Updating vendored skills

Each vendored skill records its upstream repository, subdirectory, commit and file hashes in `skills/.metadata.json`. To pull upstream updates into this repository:

```sh
task vendor-update
```

Or run the steps manually:

```sh
skillshare check --all --json
skillshare update --all --dry-run --diff
skillshare update --all --diff
skillshare sync --all -g
skillshare push -m "Update vendored skills" --pull
```

`skillshare update` skips skills with local edits by default; use `--merge` to keep local edits or `--force` to discard them and take upstream. Review audit output and `--diff` before pushing. `.metadata.json` is tracked in this repository and its merge conflicts are resolved automatically by `skillshare pull`.

## Vendor skill modifications

No manual modifications currently.

Record future vendor skill edits here with the skill name, affected files, reason for the change, and upstream version or commit. Keep this record current when updating vendor skills.
