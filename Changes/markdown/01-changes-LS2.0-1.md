Title: Changes in LS2.0-1
Subtitle: What was added, changed and removed in SD Core Solo for Linux since LS2.0-0 (23 November 2026), by section and in alphabetical order.
Columns: 23 11 66

**This is the list of what changed between LS2.0-0 (23 November 2026) and LS2.0-1 of SD Core Solo for Linux.** The release
changelog (`sdsys/changelog`) has the full story of each change: what it does, why, and what it does not do. This document is
the short form. LS2.0-1 is released together with SD Core for Linux LC2.0-1 and the two Windows versions.

## How to read it

- Every row is one thing that was **added**, **changed** or **removed**. A fix is a change.
- The rows are grouped into sections, and **within each section they are in alphabetical order**.
- A row is one or two lines. The User documentation and the Getting Started pages have the detail; so does the changelog.
- Names are in lower case as SD writes them.
- Solo has one account and one administrator, whoever types `admin`. Everything that lets something reach beyond the account,
  or leave the machine, is **off as delivered**, and the administrator turns it on.

## Read this first: changes that alter what an existing system does

| Name | Change | What |
|---|---|---|
| A fresh install | Changed | with the defaults taken, has **ssh off and no ssh server package** (an ssh server already installed is kept, with Solo's own listener off) and **no API**; each is one of three choices in the installer |
| `remote.api`, `remote.ssh` | Changed | **installed with remote access, `open` lets the port through the firewall and `local` / `off` take it out**, through the remote-access helper, as SD Core's verbs do; installed without, `open` prints the command to type, as before |
| `delete` of a program | Changed | **also deletes its compiled program, its local catalog entries in the VOC and its private catalog entry**, each said; a program in the global catalog is refused outside the administrator session (13052), whose delete removes the global entry too; `all` does the same |
| `tool.remote` view keys | Changed | **the views take SD Core's keys: 1 doors, 3 servers, 4 connected, 5 TLS** (they were 1 to 4: 3 opened Connected, where in SD Core it opens Servers); 2 and 6 are SD Core's views of other accounts and do nothing here |
| The administrator pages' confirm box | Changed | asked you to type a name, a word or a number after Run before a delete, a restore, a logout or opening a door; now **Run in the box is the one step**. Cancel is still the default, so Enter alone never runs anything |

## Sections

ADMIN, TCL, TOOLS, REMOVED.

## ADMIN

| Name | Change | What |
|---|---|---|
| `deletesdsolo.sh` firewall and helper | Changed | runs `sudo` (it used `sudo -n`, which failed silently where a password was wanted), as SD Core's uninstaller does; removes the remote-access helper's sudoers rule (and the helper, when no other Solo uses it) with the data, keeps them with it |
| `deletesdsolo.sh` keep or delete question | Changed | Enter now keeps your data and configuration, as SD Core's uninstaller and both Windows uninstallers do; an answer that is neither keep nor delete asks again (Enter and any other answer used to stop the uninstall) |
| `installsdsolo.sh` API question | Changed | a menu of three choices: no API, local API access only, local and remote API access; no API is the default |
| `installsdsolo.sh` confirmation | Changed | the install's and the upgrade's "Continue?" default to no ([y/N]): Enter cancels and changes nothing |
| `installsdsolo.sh` remote access | Added | says first that remote access needs `sudo` and asks "Install with remote access?" (Enter: without, and the menus then offer two answers each); with it, root's helper `/usr/local/sbin/sd-solo-fw` and a sudoers rule for you alone, so `remote.api` and `remote.ssh` open and close Solo's two ports as SD Core's verbs do |
| `installsdsolo.sh` firewall rules | Changed | an open API or ssh port goes into `ufw` (even when it is not turned on) or every active firewalld zone, recorded in `~/SDCoreSolo/fw-zones`; an upgrade or a reload of kept data keeps a zone or address limit you set; the uninstaller removes only the rules it added |
| `installsdsolo.sh` ssh key | Changed | the installer no longer asks for or takes an ssh public key; `--ssh-key` and a control file's `ssh-public-key-file` naming a key are refused with the command that adds a key afterwards |
| `installsdsolo.sh` ssh question | Changed | a menu of three choices, asked before the API: no ssh server, local ssh access only, local and remote ssh access; when an ssh server is already installed it is kept and the first choice is no ssh access (Solo's own listener off); the tightest is the default |

## TCL

| Name | Change | What |
|---|---|---|
| `delete.file` | Changed | refuses `bp`, `bp.out`, `$hold` and `$savedlists` (data and dictionary), by name or through another VOC entry pointing at them, as it refuses `voc` and `$acc`; they go only with an uninstall that deletes your data |
| `set.job delete` | Changed | stopped a run of the job that was going; now lets it finish, as SD Core does (the timer still goes first) |

## TOOLS

| Name | Change | What |
|---|---|---|
| `!tkconfirm` | Changed | its third argument (the name to type) is ignored and `res` is never `wrong`; a program's seven-argument call is unchanged |
| The debugger's full screen | Changed | no longer stops with "Unassigned variable DBG.THEMED" when a stop is left at once (the IDE running on to the first mark, a WATCH whose condition is not met, a program whose source is not found) |
| `tool.ai`, `tool.backups`, `tool.bulk`, `tool.catalog`, `tool.config`, `tool.dict`, `tool.files`, `tool.gates`, `tool.jobs`, `tool.menus`, `tool.query`, `tool.remote`, `tool.sessions`, `tool.viewers`, `tool.voc` | Changed | the box that showed the command asks nothing more: no name, word or number is typed before it runs |
| `tool.bulk` undo file | Changed | `&bulk.undo&` is closed to other Linux users each time a run or an undo opens it; it was readable by every local user |
| `tool.jobs` D | Changed | deleting a job lets a run already going finish, and the box says so |

## REMOVED

| Name | Change | What |
|---|---|---|
| Messages 11810 and 11813 | Removed | "nothing was run: what was typed is not ..." and "type ... to run it", which only the typed-name step used |
| The installer's ssh key question | Removed | "Path to a public key to add for ssh into sd"; add a key after the install with `tools/solo-ssh.sh key-add` |
| The typed-name step of the confirm box | Removed | the second box that asked for a name after Run; Run is the one step |
