## Nextcloud Synchronization

Overleaf CE+ supports importing projects from **Nextcloud** and synchronizing project files with Nextcloud in both directions.
Unlike [Git Synchronization](Extended-CE%3A-Git-Synchronization), synchronization is automatic once enabled for a project; you can also request **Sync now**.

## Administrator setup

Enable Nextcloud synchronization and list the Nextcloud installations users may connect to:

```bash
NEXTCLOUD_SYNC_ENABLED=true
NEXTCLOUD_SYNC_SERVERS=https://cloud.example.org, https://cloud.university.de
```

The current implementation requires HTTPS for Nextcloud server URLs; HTTP URLs are rejected.
Include the installation subpath if applicable, for example `https://example.org/nextcloud`. Users can choose a server when more than one is configured.

Optional settings:

- `NEXTCLOUD_SYNC_SERVER_NAMES`
    * display names for the servers, in the same order as their URLs. A server without a custom name is displayed by its URL.
- `NEXTCLOUD_SYNC_INTERVAL_SECONDS`
   * periodic synchronization interval, in seconds (default: `300`).
- `NEXTCLOUD_SYNC_WORKER_CONCURRENCY`
   * maximum number of synchronization jobs processed simultaneously (default: `4`, allowed range: `1-32`).

### Token encryption

Nextcloud app passwords are stored encrypted. By default, CE+ creates or uses a key file at:

```text
/var/lib/overleaf/data/.token-cipher.json
```

**Keep this file persistent and backed up.** If the key is lost, the stored credentials cannot be decrypted and users must reconnect.

<details>
<summary><h4>Technical details</h4></summary>

The optional encryption settings are:

| Nextcloud-specific variable | Shared fallback | Purpose |
| --- | --- | --- |
| `NEXTCLOUD_TOKEN_CIPHER_FILE` | `TOKEN_CIPHER_FILE` | Key file path |
| `NEXTCLOUD_TOKEN_CIPHER_PASSWORD` | `TOKEN_CIPHER_PASSWORD` | Explicit encryption password |
| `NEXTCLOUD_TOKEN_CIPHER_LABEL` | `TOKEN_CIPHER_LABEL` | Key label |

Nextcloud-specific settings take precedence, and an explicit password takes precedence over a file.

A key file can also be supplied manually using this format:

```json
{
  "cipherLabel": "OL_CEP-v3",
  "cipherPasswords": {
    "2026.7-v3": "your-old-secret-password"
    "OL_CEP-v3": "your-secret-password"
  }
}
```

The label must not contain `:` and must end in `-v3`. Store the actual password securely.

The default key file may also be used by the Git and Zotero integrations.
</details>


## Connecting your account

Open **Account Settings -> Project synchronisation -> Nextcloud**, select a server if necessary, and choose **Link**. Approve access in the Nextcloud authorization window. You can also start the connection from a project's **Integrations -> Nextcloud** panel.

Nextcloud supplies an app password automatically; there is no need to register an OAuth application or create an app password manually. Linking an account does **not** enable synchronization for all projects.

## Importing a project from Nextcloud

From the project list, select **New Project -> Import from Nextcloud**. Choose a folder or a zip file. Overleaf creates a new project named after the folder or zip, adding a suffix such as `(1)` if needed.

Importing does not establish ongoing synchronization. You can enable it afterwards, if desired.

## Synchronizing a project

Open the project and select **Integrations -> Nextcloud**, then enable **Sync this project with my Nextcloud account**.

Files are synchronized with the Nextcloud folder **`Overleaf/<project name>`**. For example, an Overleaf project called `Paper` uses `Overleaf/Paper`. Renaming the Overleaf project also attempts to rename its Nextcloud folder.

If the destination folder already exists, Overleaf may reuse it when its files match the project. Otherwise, the integration panel offers ways to resolve the conflict, such as overwriting the destination or renaming the existing folder. **Overwriting deletes the previous contents; it is not a merge.** Folders already associated with another synchronization cannot be overwritten or taken over.

Synchronization checks run when the project is opened, periodically while it remains open, and once more when the editor is closed. You can also select **Sync now**. Changes made in Nextcloud while the Overleaf project is closed are checked when the project is opened again.

### Collaborators and permissions

Invited Overleaf collaborators may connect Nextcloud and synchronize their own copies, provided their Nextcloud folders are not already used by another synchronization.

| Access to the Overleaf project | Synchronization |
| --- | --- |
| Owner or invited editor | Two-way: additions, edits and deletions |
| Invited reviewer | Two-way; imported document changes are applied as tracked suggestions |
| Invited viewer | Export only; changes in Nextcloud are not imported into Overleaf |
| Access through a project link only | Not available |

Archived, trashed and inaccessible projects cannot be synchronized. **Linked files** in Overleaf can be exported to Nextcloud, but Nextcloud changes cannot replace their original linked content.

### Shared Nextcloud folders

Sharing a folder in Nextcloud does **not** allow several Overleaf accounts to synchronize that same folder independently.

A Nextcloud folder can be linked to only one synchronization, even when the users are collaborators on the same Overleaf project. This restriction also applies when the required folder contains a subfolder that is already used by another synchronization.

For example, if one collaborator synchronizes `Paper` to a Nextcloud folder and shares it with another collaborator, the second collaborator can access that shared folder in Nextcloud, but cannot create a separate Overleaf synchronization pointing to it. To synchronize a separate copy, the second collaborator must use a different, independent Nextcloud folder.

If Overleaf detects an existing association, rename the Overleaf project to use a different destination, or disable synchronization in the Overleaf account that originally linked the folder. Simply giving the shared folder another name does not make it an independent copy.

## Conflicts and recovery

When a file has changed on both sides, **Integrations -> Nextcloud** shows the affected files. For each one, choose **Keep Overleaf version**, **Keep Nextcloud version**, or **Decide later**, then apply your choices. Keeping one version may overwrite or delete the other. Files without conflicts can continue synchronizing.

If synchronization was interrupted, examine the affected files in both systems and select **Resume after review**. If the project folder is missing, the panel can offer **Export to a new folder**; restoring the original folder may also resolve the problem. For folder-name collisions, use the choices offered in the integration panel.

## Stopping synchronization or disconnecting

Turning off synchronization for a project keeps its files in both places, but removes that project's folder association and saved synchronization state. Enabling synchronization again requires a new setup and may reveal an existing-folder conflict.

Unlinking the Nextcloud account in Account Settings is different: Overleaf retains existing project associations for possible restoration when you reconnect the same Nextcloud account on the same server. Files in both systems are kept.

## Limitations

Synchronization transfers project files, not Overleaf comments or revision history.
Empty subfolders may not appear in the other system until they contain files.

Synchronization uses periodic checks rather than Nextcloud webhooks because webhooks require additional configuration and administrator privileges on each Nextcloud server,
and their delivery may be delayed or unreliable.

File-size limits, permissions and unsupported or conflicting names can also prevent transfers.

See also: [CE+ Git Synchronization](Extended-CE%3A-Git-Synchronization) | [Nextcloud Files documentation](https://docs.nextcloud.com/server/latest/user_manual/en/files/index.html).
