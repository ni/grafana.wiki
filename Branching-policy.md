## Maintained branches:

- **ni/priv**: This is a single branch for all changes that _won't_ ever be upstreamed, such as NI specific styling.
- **ni/pub/\<topic-branch\>**: These are separate topic branches for changes we intend to upstream. After development on a branch is finished, we should open a PR merging it into grafana/grafana's main. If the community accepts it, we should delete the topic branch after uptaking a Grafana tagged version that contains the change. If the change is rejected, we should apply the topic branch to ni/priv and delete it.
- **ni/current**: This is the default branch, but no PRs should be merged directly into it. When we decided to update a new Grafana release, we will reset ni/current to point to the corresponding tagged commit and then rebase with ni/priv and all ni/pub branches.

## Workflows
### Making a NI specific change
todo
### Making a change that will be upstreamed
todo
### Updating to the latest version of Grafana upstream
**Replicating tags**
```
git fetch upstream --tags
git push origin --tags
```
todo