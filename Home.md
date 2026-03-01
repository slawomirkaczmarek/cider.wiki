## Whiteboard
- [ ] Build a release process
- [ ] Move configuration to TOML - crate: https://docs.rs/toml_edit/latest/toml_edit/
- [ ] Add support for plain wine (+ DXVK) - add runtime update verification (host list of supported versions), .app rename on download, runtime selection per prefix, updates of both runtimes and libraries
- [ ] Shortcuts for run command - preselected prefix and command to run
- [ ] Review and further standardize output - both text and JSON
- [ ] Refer to prefix as jug, because why not?

## Known Issues
- setting custom prefix dir through config does not check if the dir exists
- setting custom prefix dir through config does not treat it as a path, e.g. does not replace '~' with users's home

## Development
Git branching: https://conventional-branch.github.io

Commit messages convention: https://www.conventionalcommits.org