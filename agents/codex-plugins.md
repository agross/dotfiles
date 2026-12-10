# Codex plugin manifest

`codex-plugins.json` records the desired third-party marketplaces and plugins.
It is a dotfiles format, not a native Codex configuration file.

Run from the dotfiles checkout on either Mac:

```sh
python3 bin/sync-codex-plugins --dry-run
python3 bin/sync-codex-plugins
```

Requires Python 3 and a Codex CLI supporting `plugin marketplace list/add`,
`plugin list --available --json`, and `plugin add`. The default manifest
resolves relative to the script, including when invoked through a symlink. Use
`--manifest /absolute/path/to/manifest.json` to select another manifest.

The script registers missing Git marketplaces, installs missing plugins, and
enables disabled entries. It skips enabled installed plugins. It reports
conflicting marketplace sources without replacing them. Errors return exit
status 1; independent marketplaces and plugins still run. Dry runs never
register marketplaces or install plugins. For an unregistered marketplace, a dry
run can only plan the installs; it checks availability after registration during
a real run.

The manifest's `marketplaces` entries are the desired third-party plugin set.
Bundled, runtime, and curated OpenAI plugins and their service configuration
remain managed by the host, outside dotfiles. Machine-specific cache paths are
deliberately omitted. The script does not copy caches, remove extra plugins,
refresh marketplaces, or upgrade already installed plugins. Versions are not
pinned: the CLI has no plugin-version argument. New installs use the target
host's marketplace snapshot.

## Other machines

Run this script on each host. Restart Codex sessions after installation so skill
discovery refreshes.

Shared skills under `~/.agents/skills` already use the dotfiles tree on both
hosts. This manifest does not install standalone skills under
`~/.codex/skills/`.
