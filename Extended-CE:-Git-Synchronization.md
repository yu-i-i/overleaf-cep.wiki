# Extended CE: Git Synchronization

The Git synchronization feature allows you to link your Overleaf project to a **GitHub, GitLab, Gitea / Forgejo** repository, which acts as the remote repository for your project and provides a way to synchronize changes between the two. For details, refer to the [Overleaf GitHub synchronization documentation](https://docs.overleaf.com/integrations-and-add-ons/git-integration-and-github-synchronization/github-synchronization). Synchronization with GitLab, Gitea / Forgejo works almost identically to GitHub synchronization.

<div align="center">
  <img src="images/GitHub-Synchronization.png"
       width="600"
  >
</div>
<br>

Please note that the implementation in CE+ differs from the official Overleaf implementation in several ways:

- There is no misleading distinction between Push and Pull. CE+ provides a single **Sync** operation that performs a two-way merge.
- Synchronization is performed on behalf of the user who initiates it, so commits are attributed to that account.
- Repositories that have been force-pushed are handled more reliably, reducing the need for manual conflict resolution.
- A linked repository can be unlinked from a project, allowing another repository to be linked later.
- When exporting an Overleaf project to a new Git repository, you can choose the branch name. This branch becomes the default branch of the newly created repository.
- When importing a repository into Overleaf, you can select which branch to import.

Synchronization is **manual**, not automatic. As in upstream Overleaf, you can import a selected branch of an existing repository as a new Overleaf project or export an existing Overleaf project to a new repository. You cannot directly link two already-existing projects/repositories.

## Administrator setup

To enable synchronization, create an OAuth application for each provider you want to use. The **Client ID** and **Client Secret** are provided when the application is created. In each callback URL below, replace `https://your.overleaf.site` with your `OVERLEAF_SITE_URL`.

Enabling a provider requires its OAuth client ID and secret. The module reports a startup error if either is missing. Use the provider's web URL. For numeric settings, use positive integer numbers.

### GitHub

Create a [GitHub OAuth application](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/creating-an-oauth-app) with the callback URL:

```text
https://your.overleaf.site/user/github-sync/oauth2/callback
```

Configure the following required environment variables:

```bash
GITHUB_SYNC_ENABLED=true
GITHUB_SYNC_CLIENT_ID=xxxxxxxxxxxxxxxxxxxx
GITHUB_SYNC_CLIENT_SECRET=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

Optional variables:

- `GITHUB_SYNC_URL` (default `https://github.com`)
   * For GitHub Enterprise Server, set this to the web URL of the server where you registered the OAuth application, for example `https://github.example.org`.
- `GITHUB_SYNC_TITLE` (default `GitHub`)
   * Name shown in the Overleaf integrations panel and account settings.
- `GITHUB_API_MAX_CONCURRENCY` (default `5`)
   * Maximum concurrent file operations per GitHub batch.

### GitLab

Create a [GitLab OAuth application](https://docs.gitlab.com/integration/oauth_provider/) with the callback URL:

```text
https://your.overleaf.site/user/gitlab-sync/oauth2/callback
```

Select the scopes `api`, `read_user`, `read_repository`, and `write_repository`. 

Configure the following required environment variables:

```bash
GITLAB_SYNC_ENABLED=true
GITLAB_SYNC_CLIENT_ID=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
GITLAB_SYNC_CLIENT_SECRET=xxxxx-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

Optional variables:

- `GITLAB_SYNC_URL` (default `https://gitlab.com`)
   * For self-managed GitLab, set the server's web URL, for example `https://gitlab.example.org`.
- `GITLAB_SYNC_TITLE` (default `GitLab`)
   * Name shown in the Overleaf integrations panel and account settings.
- `GITLAB_API_MAX_CONCURRENCY` (default `5`)
   * Maximum concurrent file operations per GitLab batch.
- `GITLAB_MERGE_REQUEST_POLL_INTERVAL_MS` (default `1000`)
   * Milliseconds to wait between GitLab status checks while a merge request is pending. Increase it to poll less often.
- `GITLAB_MERGE_REQUEST_TIMEOUT_MS` (default `60000`)
   * How long Overleaf polls for merge readiness, in milliseconds. Increase it if GitLab regularly needs longer to determine whether it can merge.
     A status check already in progress may finish after this deadline.

### Gitea / Forgejo

Create an OAuth2 application following the [Gitea](https://docs.gitea.com/development/oauth2-provider/) or [Forgejo](https://forgejo.org/docs/latest/user/authentication/oauth2-provider/) documentation. Use this callback URL for **both** providers:

```text
https://your.overleaf.site/user/gitea-sync/oauth2/callback
```

Configure the following required environment variables:

```bash
GITEA_SYNC_ENABLED=true
GITEA_SYNC_URL=https://myserver.example.org/gitea
GITEA_SYNC_CLIENT_ID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
GITEA_SYNC_CLIENT_SECRET=xxx_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

Optional variables:

- `GITEA_SYNC_BRANDING` (default `gitea`)
   * Set to `forgejo` for a Forgejo server.
- `GITEA_SYNC_TITLE` (default Gitea or Forgejo, according to branding)
   * Name shown in the Overleaf integrations panel and account settings.
- `GITEA_API_MAX_CONCURRENCY` (default `5`)
   * Maximum concurrent file operations per Gitea or Forgejo batch.
- `GITEA_SYNC_MERGE_RETRY_ATTEMPTS` (default `10`)
   * Maximum merge attempts per pull request while Gitea or Forgejo is checking mergeability, including the first attempt.
     Overleaf waits 1.5 seconds between attempts.

## Token encryption

Authorization tokens are stored encrypted. By default, a random encryption password is generated on first use and stored in:

```text
/var/lib/overleaf/data/.token-cipher.json
```

**Keep this file persistent and backed up.** If it is lost, users must reconnect their accounts.

The same file is also used by default to store the encryption password for Zotero authorization tokens.

<details>
<summary><h4>Technical details</h4></summary>

The encryption file can also be created manually. It has the following format:

```json
{
  "cipherLabel": "OL_CEP-v3",
  "cipherPasswords": {
    "OL_CEP-v3": "your-secret-password"
    "2026.7-v3": "your-old-secret-password"
  }
}
```

In most cases, a single password is sufficient.

The `cipherLabel` field specifies which entry from `cipherPasswords` is used to encrypt newly created tokens.
The label format is almost arbitrary: it must not contain a colon (`:`), and it must end with the suffix `-v3`.

The token encryption file, password, and label can be configured using the common environment variables
`TOKEN_CIPHER_FILE`, `TOKEN_CIPHER_PASSWORD`, and `TOKEN_CIPHER_LABEL`.
To override these settings for a specific provider, prefix the variable names with `GITHUB_`, `GITLAB_`, or `GITEA_`.

For example, for GitLab:

```bash
GITLAB_TOKEN_CIPHER_FILE=/var/lib/overleaf/data/gitlab-token-cipher.json
# Alternatively, specify the password directly instead of using a file:
# GITLAB_TOKEN_CIPHER_LABEL=OL_CEP-v3
# GITLAB_TOKEN_CIPHER_PASSWORD=your-secret-password
```

- Provider-specific variables take precedence over their common counterparts.
- If an encryption password is set through an environment variable, the password file is ignored.
- If no label is specified through an environment variable, it defaults to `OL_CEP-v3`.

</details>

## Known limitations

- Conflicts may require merging a temporary branch manually. A failed or interrupted synchronization may have applied some changes; retrying does not always guarantee recovery.
- Very large repositories may encounter API rate limits, size limits, or timeouts.
- Git LFS and submodules are not supported as project content. Symbolic links are imported as regular files and can be replaced when synchronized back.
- Externally linked files, tracked changes, and comments may not be preserved correctly when affected files are synchronized.
- Access permissions and protected branches can prevent synchronization. Gitea/Forgejo behavior may depend on server version.
