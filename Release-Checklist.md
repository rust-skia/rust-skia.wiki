## For every release candidate

- [ ] Update versions according to semantic versioning:
  - [ ] `skia-bindings/Cargo.toml`
    - [ ] Update the `version` entry.
    - [ ] Update the `[package.metadata]`'s `skia` entry to point to the tag of the `skia-bindings/skia/` submodule.
  - [ ] `skia-safe/Cargo.toml`
    - [ ] Update the `version` entry.
    - [ ] Update the `version` entry of the dependency to `../skia-bindings`.
  - [ ] `README.md` update the two tags at the top that point to the tag of the `skia-bindings/skia/` submodule.
- [ ] Commit changes to `master`.
- [ ] Push `master`.
- [ ] `git checkout release`
- [ ] `git merge master --ff-only`
- [ ] `git push upstream release`, which should build all the binaries.
- [ ] `release` goes through CI


## For the final release

- [ ] `release` branch: Verify artifacts visually
  - [ ] `linux-qa`
  - [ ] `macos-qa`
  - [ ] `windows-qa`
- [ ] `git checkout release`
- [ ] `git pull upstream release`
- [ ] Run crate specific tests:
  - [ ] `make crate-bindings-binaries` which builds the crate by downloading prebuilt Skia binaries. 
  - [ ] `make crate-bindings-build` which builds the crate by downloading the Skia sources.  
  Expect both builds to finish successfully. Errors after that can be ignored.
- [ ] Publish
  - If skia-bindings & skia-safe have been updated:
    - [ ] `make publish-only`
    - [ ] If the previous steps failed publishing skia-safe, because skia-bindings is not listed yet, run `make publish-safe`.
  - If only skia-safe has been updated:
    - [ ] `make publish-safe`
- [ ] `make crate-post-release-test` (should output "Hello, world!")
- [ ] Update docs
  - [ ] `make update-doc`
- [ ] Add a new tag and release notes to the `release` branch.