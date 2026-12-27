# Workspace01 for Firefox

Groups the tabs of one Firefox window into named workspaces. Switching hides one set of tabs and shows another, so nothing is closed or reloaded.

Chrome version: [workspace01-chrome](https://github.com/ntrezowan/workspace01-chrome)

## Install

Install it from [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/workspace01/). Needs Firefox 140 or later.

To run it from source, open `about:debugging#/runtime/this-firefox`, click **Load Temporary Add-on…** and select `manifest.json`. Firefox removes it when it closes.

If Firefox asks about hidden tabs, allow it.

## Use

- Click `+` to create a workspace. The first one takes the tabs already open. Later ones start with a blank tab.
- Click a workspace to switch, or use the arrow keys and `Enter`.
- Drag rows to reorder them.
- Hover over a row to hibernate, rename or delete it.
- The toolbar icon shows the first two letters of the current workspace.

| Action | What happens to the tabs |
| ------ | ------------------------ |
| Switch | Hidden or shown, never closed |
| Hibernate | Unloaded from memory, and reloaded when opened again |
| Delete | Closed |
| Reset all workspaces | Kept and shown again; the workspace list is cleared |

## How it works

Firefox can hide tabs, so inactive workspaces stay in the same window. Each tab stores its workspace id through the sessions API, which lets workspaces survive a restart when Firefox restores the session.

## Notes

- Pinned tabs show in every workspace, because Firefox cannot hide them.
- It does not run in private windows.

## Permissions

| Permission | Why |
| ---------- | --- |
| `tabs` | Find, create, switch, unload and close tabs |
| `tabHide` | Hide and show tabs |
| `storage` | Save workspace names, order and the active workspace |
| `sessions` | Save the workspace id on each tab |

It makes no network requests. See [PRIVACY.md](PRIVACY.md).

## Build

`./build.sh` creates `dist/workspace01-firefox-<version>.zip`.

## License

[MIT](LICENSE)
