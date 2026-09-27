## Environment Variables

In addition to the [environment variables used in upstream Overleaf Server CE](https://docs.overleaf.com/on-premises/configuration/overleaf-toolkit/environment-variables),
the following variables has been added in Extended CE:

- `MAX_UPLOAD_SIZE`
  * Specifies the maximum size of an uploaded project or file (in MB). The default value is 50 MB.  
  * The nginx server must be configured accordingly. If using overleaf-toolkit, set for example `client_max_body_size 100M;`
    in `overleaf-toolkit/config/nginx/nginx.conf`.  
  * If Git integration is enabled, set `GIT_BRIDGE_REPOSTORE_MAX_FILE_SIZE` accordingly. Note that this value is specified **in bytes**.
- `OVERLEAF_EMAIL_SMTP_PASS_FILE`
  * Used to provide the email password from a file rather than directly via the environment variable `OVERLEAF_EMAIL_SMTP_PASS`. Useful when used with Docker Compose secrets.
- `OVERLEAF_HISTORY_RESTORE`
  * If set to `true`, users can restore projects or files from history snapshots. This functionality has existed in CE for a long time and works without visible issues, but it is still considered experimental.
    To enable restoring from history for projects created before this variable was set to `true`, run the following in `mongosh`:
    ```javascript
    db.projects.updateMany({}, { $set: { "overleaf.history.rangesSupportEnabled": true } });
    ```
- `ENABLE_PANDOC_CONVERSIONS`
  * If set to `true`, enables the experimental upstream Pandoc conversion features. See [Pandoc Conversions](Extended-CE:-Pandoc-Conversions) for details
- ~~`OVERLEAF_THEMED_DASHBOARD`~~
  * ~~If set to `true`, experimental themed support for project list and admin tools dashboards is enabled~~ (removed in `6.2.0-ext-v5.0`)
- ~~`ENABLE_EDITOR_TABS`~~
  * ~~If set to `true`, enables the experimental upstream editor tabs feature~~ (removed in `6.3.0-ext-v5.1`, enabled by default)
