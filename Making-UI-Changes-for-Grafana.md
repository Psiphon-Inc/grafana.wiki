## Preface
In order to update the version of Grafana we're using (https://github.com/Psiphon-Inc/grafana), we need to merge our changes into a new branch created from upstream master. It's best to fork off of a stable grafana release rather than off of master. You pick a release by looking at the tags on https://github.com/grafana/grafana. Do not use a beta tag.
### Never ran grafana before?
There is a good developer guide here: https://github.com/grafana/grafana/blob/master/contribute/developer-guide.md. At the top there is a link to a blog post that expands on this guide as well.

## Next Steps
Assume you're forking off of grafana version x.y.z.
1. Clone Psiphon-Inc/grafana.
2. Create a new branch tagged with the grafana version you'll be working off of (i.e. "x.y.z-psiphon").
3. Set the remote upstream repo to the grafana version from grafana/grafana (https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/configuring-a-remote-for-a-fork).
4. Sync your fork with upstream grafana (https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/syncing-a-fork). **Make sure you're synching with version x.y.z.**
5. Build and run your grafana fork to make sure you have a known-to-work version on the repo.
6. Make changes while continuing to ensure your fork is in sync with upstream.