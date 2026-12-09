# Chameleon Repo Versions

This repo is currently (2026-12-02), just an inventory of pointers to the current versions of each Chameleon repo related to deploying an openstack site, but is not used by CI or treated as authoritative. It is currently used to ease development.

Eventually, the goal is to promote it to being authoritative and used for pinning build and deploy versions.

## Bumping the submodule pins to our branch tips

CI attempts to keep the pins up to date with out branches. To do it manually, run:

```
scripts/bump-pins.sh            # or: scripts/bump-pins.sh forks-release/blazar ...
git add -u && git commit
```

The script prints one line per new commit in each submodule, including commits that came in through a merge (for example an upstream sync). `git diff --submodule=log` only follows first parents, so it shows such a merge as a single line.

## Checking drift against upstream

This applies to subfolders forks-rolling (empty) and forks-release/*
Each of these is a Chameleon maintained fork of an upstream repo, mostly openstack.

scripts/upstream-drift.sh will print out how many commits our fork is behind the branch it was forked from.

