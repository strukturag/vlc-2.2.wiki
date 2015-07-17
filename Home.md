## Repository layout
- `master` is a fork of the upstream `master` and regularly merged.
- `libde265-integration` contains all changes required to integrate libde265. No upstream changes are merged into this!
- `2.2.x-libde265-release` are branched off from the upstream release tags and `libde265-integration` is merged into these release branches.
- Release tags are named `2.2.x/libde265-N` (with `N` starting at `0` and the first release having no `-0`)

## Windows release
To create Windows packages (32/64bit) of a release, checkout the release tag `2.2.x/libde265-N` and run `vagrant up` in the checkout. The packages will be created in `build_result/<current-timestamp>`.