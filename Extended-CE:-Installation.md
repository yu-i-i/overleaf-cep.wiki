## Installation

Detailed installation instructions can be found in the [Overleaf Toolkit](https://github.com/overleaf/toolkit/).
To run a custom image, add a file named `docker-compose.override.yml` with the following or similar content into the `overleaf-toolkit/config` directory:

```yml
---
services:
    sharelatex:
        image: sharelatex/sharelatex:ext-ce
```
If you use the `git-bridge` image, update the version number in `overleaf-toolkit/config/version` to match the upstream version, for example:
```
6.3.4
``` 

If you want to build a Docker image of the latest CE+ based on the upstream `v6.3.4` release,
check out the tag `v6.3.4-ext-v5.2`:
```bash
git checkout v6.3.4-ext-v5.2
```
Then change to the `server-ce` directory and run `make`.

Alternatively, you can pull a prebuilt image from Docker Hub:
```
docker pull overleafcep/sharelatex:6.3.4-ext-v5.2
```
Make sure to update the image name in `overleaf-toolkit/config/docker-compose.override.yml` accordingly before starting the container.

<details>
<summary>Notes for updating pre 6.3.4-ext-v5.2</summary>

If you want to build a Docker image of the extended CE based on the upstream `v6.3.0` release, first check out the tag corresponding to `v6.3.0-ext-v5.1`:
```
git checkout v6.3.0-ext-v5.1
```
After building this image, switch to the the branch `ext-ce-v6.3`, rewiev the `server-ce/hotfix` directory, and build the patched images sequentially: 6.3.0-ext-v5.1, ..., 6.3.n-ext-v5.1.
</details>

<details>
<summary>Notes for updating 5.5.x-ext</summary>

- When updating from v5.5.2-ext-v3.2 to v5.5.3-ext-v3.2, remove [this line](https://github.com/yu-i-i/overleaf-cep/blob/1822cfc1b65dfb0ba4392e1ae4764d0999f4ec1f/server-ce/hotfix/5.5.3/Dockerfile#L16) from `server-ce/hotfix/5.5.3/Dockerfile`
- 5.5.6-ext-v3.3 should be build on top of 5.5.6-ext-v3.2, using the hotfix directory: `server-ce/hotfix/5.5.6-ext-3.3`
</details>
