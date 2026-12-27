# Workspace01 Privacy Policy

Last updated: 2026-12-27

Workspace01 is a Firefox add-on that organizes open tabs into named workspaces.

## Data handled

- Workspace names, their order, when they were created or renamed, and which workspace is active.
- The browser's internal id of the last active tab in each workspace.
- A workspace id on each tab, so the tab stays in its workspace after a session restore.

The add-on does not save tab URLs, page titles or page content.

## Where it is stored

Workspace details are stored in `browser.storage.local`. The workspace id on each tab is stored with Firefox's sessions API. Nothing is sent to the developer or to any third party. The add-on makes no network requests and loads no remote code.

## Data removal

Deleting a workspace removes its details and closes its tabs. "Reset all workspaces" clears the workspace list and removes the workspace id from open tabs. Uninstalling the add-on removes the data in `browser.storage.local`.

## Contact

Open an issue at https://github.com/ntrezowan/workspace01-firefox/issues
