## Installation

Detailed installation instructions can be found in the [Overleaf Toolkit](https://github.com/overleaf/toolkit/).
To run a custom image, add a file named docker-compose.override.yml with the following or similar content into the `overleaf-toolkit/config` directory:

```yml
---
services:
    sharelatex:
        image: sharelatex/sharelatex:ext-ce
```

If you want to build a Docker image of the extended CE based on the upstream v5.5.n version, check out the tag, corresponding to version v5.5.0-ext-v3.2 by running:
```
git checkout v5.5.0-ext-v3.2
```
After building the image, switch to the latest state of the repository, rewiev the `server-ce/hotfix` directory, and build the patched images sequentially: v5.5.1-ext-v3.2,i ..., v5.5.n-ext-v3.2.

Alternatively, you can download a prebuilt image from Docker Hub:
```
docker pull overleafcep/sharelatex:5.5.6-ext-v3.2
```
Make sure to update the image name in `overleaf-toolkit/config/docker-compose.override.yml` accordingly.
