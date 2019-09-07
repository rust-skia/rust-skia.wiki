This template is recommended to be used for new Skia Milestone update PRs.

---

This PR updates rust-skia to support Skia's `chrome/mXX` branch.

- [ ] Skia can be built.
- [ ] skia-bindings.
- [ ] skia-safe.
- [ ] Update `README.md` ([rendered](https://github.com/USER/BRANCH))  
  > Most important here is to change the Skia branch name and the current commit hash at the top of the `README.md` file.
- [ ] Update & add new wrappers by diffing include files.  
  > Add TODOs for everything that can not be updated right now, and attempt to stay compatible with previous versions of skia-safe without trying too hard before version 1.0. Use `deprecated` attributes if needed.
  - [ ] `core/`
  - [ ] `gpu/` (vk / gl)
  - [ ] `svg/`
  - [ ] `utils/`
  - [ ] `modules/skshaper`
  - [ ] `modules/skparagraph`
- [ ] Chrome XX stable released? ([Schedule](https://www.chromestatus.com/features/schedule))
- [ ] Any pending changes in the Skia `chrome/mXX` branch that aren't synchronized yet?
- [ ] Do the hashes in `skia-bindings/Cargo.toml` under `[package.metadata]` match the submodules `depot_tools` and `skia`?
- [ ] Rebase on or merge with master.
- [ ] Update versions of `skia-bindings/Cargo.toml` and `skia-safe/Cargo.toml` and also add the version to the new `deprecated` attributes.
