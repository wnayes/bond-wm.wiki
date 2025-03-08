1. Bump versions across all packages.
2. Commit version changes.
3. `pnpm build --force` for good measure.
4. `pnpm publish -r` (with `--dry-run` if unsure)
5. Run the `./scripts/update-react-config-release.mjs` process (see comments in script)