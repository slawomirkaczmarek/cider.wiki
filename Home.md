## Roadmap
- [x] Output JSON to communicate with machines
- [x] Download and update Game Porting Toolkit binary
- [x] Suppress Game Porting Toolkit console output
- [ ] Build a release process
- [ ] Move configuration to TOML
- [ ] Add support for plain wine (+ DXVK)

## Known Issues
- setting custom prefix dir through config does not check if the dir exists
- setting custom prefix dir through config does not treat it as a path, e.g. does not replace '~' with users's home

## Development
Git branching: https://conventional-branch.github.io

Commit messages convention: https://www.conventionalcommits.org