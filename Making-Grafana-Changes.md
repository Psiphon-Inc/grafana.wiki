## Never ran grafana before?
Yes, but I don't need to know the details. Use our own [grafana build script](https://github.com/Psiphon-Inc/pde/blob/master/grafana/deploy/grafana-build.sh). This build process clones a fresh grafana repo, checks out the configured branch (subject to change), symlinks the gopath, and builds a new docker image.

Yes, and I want to know [more](https://github.com/grafana/grafana/blob/master/contribute/developer-guide.md). At the top there is a link to a blog post that expands on this guide as well.


## Upgrading the grafana version
### Preface
If you're updating the version of [Grafana](https://github.com/grafana/grafana) we're using, it's best to fork off of a stable grafana release rather than off of master. Pick a release by looking at the tags on the repo; do not use a beta tag.

Assume you're forking off of grafana version x.y.z.
1. Clone [Psiphon-Inc/grafana](https://github.com/Psiphon-Inc/grafana).
2. Create a new branch tagged with the grafana version you'll be working off of (i.e. "x.y.z-psiphon").
3. [Set the remote upstream](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/configuring-a-remote-for-a-fork) repo to the grafana version from grafana/grafana.
4. [Sync your fork](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/syncing-a-fork) with upstream grafana. **Make sure you're synching with version x.y.z.**
5. Build and run your grafana fork to make sure you have a known-to-work version on the repo.
6. Make changes while continuing to ensure your fork is in sync with upstream.


## Pushing an image
Running `make build-docker-full` will create a new docker image for the grafana built on your machine (either manually or from the [build script](https://github.com/Psiphon-Inc/pde/blob/master/grafana/deploy/grafana-build.sh)). Run the following to view your available images:
```
docker images
```

Your fresh grafana image should be in the repo "grafana/grafana" with the tag "dev". Tag and push the image:
```
docker tag grafana/grafana:dev ${DOCKER_REGISTRY_URL}/${IMAGE_PATH}:${BRANCH}
docker push ${DOCKER_REGISTRY_URL}/${IMAGE_PATH}:${BRANCH}
```