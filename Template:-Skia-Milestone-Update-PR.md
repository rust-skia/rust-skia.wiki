This template should be used for new Skia Milestone update PRs, which can be added as soon new `chrome/m**` branches appear in https://github.com/google/skia.

---

This PR updates rust-skia to support Skia's `chrome/mXX` branch.

- [x] Update `README.md` ([rendered](https://github.com/pragmatrix/rust-skia/blob/mXX/README.md))  
  > Most important here is to change the Skia branch name and the current Skia submodule tag at the top of the `README.md` file.
- [ ] Diff the the following files to see if the build organization has changed significantly:
  - [ ] `/BUILD.gn`
  - [ ] `/modules/skshaper/BUILD.gn`
  - [ ] `/modules/paragraph/BUILD.gn`
- [ ] Skia builds ([release notes](https://github.com/google/skia/blob/chrome/mXX/RELEASE_NOTES.txt)).
- [ ] `/skia-bindings` builds.
- [ ] `/skia-safe`: Update & add new wrappers by diffing include files.  
  > Add TODOs for everything that can not be updated right now, and attempt to stay compatible with previous versions of skia-safe without trying too hard before version 1.0. Use `deprecated` attributes if needed.
  - [ ] `codec/`
  - [ ] `core/`
  - [ ] `docs/`
  - [ ] `effects/`
  - [ ] `gpu/`
    - [ ] `d3d/`
    - [ ] `gl/`
    - [ ] `mtl/`
    - [ ] `vk/`
  - [ ] `modules/`
    - [ ] `paragraph/`
    - [ ] `shaper/`
  - [ ] `pathops/`
  - [ ] `svg/`
  - [ ] `utils/`
- [ ] Review `Send` & `Sync` implementations for new wrappers.
- [ ] Review `Debug` implementation for new wrapper types and functions.
- [ ] Any pending changes in the Skia `chrome/mXX` branch that aren't synchronized yet?
- [ ] Rebase on or merge with master.
- [ ] Do the `rust-skia:` commits in the `skia-bindinngs/skia` subdirectory match with `master`.
- [ ] Update versions of `skia-bindings/Cargo.toml` and `skia-safe/Cargo.toml` and also add the version to the new `deprecated` attributes.
- [ ] Do the tags/hashes in `skia-bindings/Cargo.toml` under `[package.metadata]` match the submodules `depot_tools` and `skia`?
- [ ] Test builds we don't do on the CI:
  - [ ] Cross-compiles to macOS ARM (#466) (`gl` builds of skia-org don't compile, but `skia-safe` does):
    ```zsh
    cargo build -vv -p skia-safe --features gl,vulkan,metal,textlayout,webp --target aarch64-apple-darwin
    cargo run -vv --features vulkan,metal,textlayout,webp --target aarch64-apple-darwin
    ```
    Command should fail with `Bad CPU type in executable (os error 86)` on Intel machines.
  - [ ] Compiles to Catalyst targets on macOS (#548).
    ```zsh
    make macos-qa
    ```
- [ ] Do one final review of all the changes.
- [ ] Run `cargo doc` with all features and fix all warnings.

