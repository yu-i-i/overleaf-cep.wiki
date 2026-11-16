## Git Integration

The Git integration allows you to clone your Overleaf project into a local Git repository, treating your Overleaf project as a remote repository that you can push to and pull from. For details, refer to the [Overleaf documentation](https://docs.overleaf.com/integrations-and-add-ons/git-integration-and-github-synchronization/git-integration).


If you're using the Toolkit, you can enable the Git integration by setting
```bash
GIT_BRIDGE_ENABLED=true
SERVER_PRO=true
```
in your `config/overleaf.rc` file. Additionally, update the version number in `overleaf-toolkit/config/version` so that it matches the upstream version.

If you're using a custom `docker-compose.yml` file, refer to the [Overleaf Server Pro configuration](https://docs.overleaf.com/on-premises/configuration/overleaf-toolkit/server-pro-only-configuration/git-integration).

The personal access tokens of the Git integration also authenticate the [Review Comments API](Extended-CE%3A-Comments-API).
