# wtcp

Keep both `bin/wtcp` and `test/test_wtcp.sh` compatible with macOS Bash 3.2. Keep explicit dependency checks for `git` and `rsync`.

- Reject absolute paths and `..` path segments. A dry run must leave the destination unchanged. Overwriting requires `--force`.
- Cover behavior changes in `test/test_wtcp.sh` and run `make test`. On macOS, use `PATH="/bin:$PATH" make test` to exercise the system Bash even when Homebrew Bash is installed.

## Release Process

- Homebrew formula updates are automated from tags via `.github/workflows/release.yml`.
- Required secret in `satococoa/wtcp`: `HOMEBREW_TAP_GITHUB_TOKEN` (must have push access to `satococoa/homebrew-tap`).
- Release steps:
  1. Ensure `main` is up to date and CI is green.
  2. Create and push a tag: `git tag vX.Y.Z && git push origin vX.Y.Z`
  3. Create GitHub release: `gh release create vX.Y.Z --title vX.Y.Z --notes "<notes>"`
  4. Confirm `release.yml` succeeded and `satococoa/homebrew-tap` got an auto-commit updating `wtcp.rb`.
