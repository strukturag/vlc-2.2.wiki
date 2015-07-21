## Repository layout
- `master` is a fork of the upstream `master` and regularly merged.
- `libde265-integration` contains all changes required to integrate libde265. This is rebased to upstream release tags in preparation of new releases.
- `2.2.x-libde265-release` are branched off from the upstream release tags and `libde265-integration` is merged into these release branches.
- Release tags are named `libde265-2.2.x.y/2.2.x`.

## Windows release
To create Windows packages (32/64bit) of a release, checkout the release tag `libde265-2.2.x.y/2.2.x` and run `vagrant up` in the checkout. The packages will be created in `build_result/<current-timestamp>`.