# aur-tagcheck

Checks whether AUR packages match the newest release tag of the git repo they are built from.

```
$ aur-tagcheck
STATUS    NAME         INSTALLED  AUR      UPSTREAM  NOTE
OUTDATED  example-bin  1.4.0-1    1.4.0-1  v1.5.0
UPDATE    other        2.0.0-1    2.1.0-1  v2.1.0

1 OUTDATED, 1 UPDATE, 40 OK
```

## Install

Needs an Arch-based system with `pacman`, `git` and Python 3.11 or newer. There are no other dependencies.

```
git clone https://github.com/wolfanger/aur-tagcheck
install -Dm755 aur-tagcheck/aur-tagcheck ~/.local/bin/aur-tagcheck
```

## Usage

```
aur-tagcheck              # every foreign package (pacman -Qm), problems only
aur-tagcheck -a           # also list aligned and skipped packages
aur-tagcheck <package>    # specific packages, installed or not
aur-tagcheck --json       # every result as JSON
```

| Status | Meaning |
|---|---|
| `OUTDATED` | upstream has a newer release tag than the AUR package |
| `UPDATE` | the AUR package is newer than the installed one |
| `NOTAG` | upstream has no tag for the AUR package's version |
| `OFFTAG` | built from a pinned commit whose files differ from the one tagged for its version |
| `BEHIND` | `-git` package whose installed commit is not the branch head |
| `OK` | aligned |
| `SKIP` | nothing to compare: no public git repo, no tags, or not in the AUR |
| `ERROR` | a lookup failed |

The exit status is 0 if everything is aligned, 1 if something needs attention and 2 if a lookup failed.

## How it works

- The upstream repo comes from the package's `source` entries in the AUR, or its homepage if none of them is a git repo.
- Tags are read with `git ls-remote`, so nothing is cloned and no API token is needed. If a package pins a commit other than the tagged one, only those commit objects are fetched, to compare their tree hashes. PKGBUILD code is never run.
- Only tags named like the packaged one are compared, and pre-releases are ignored. On GitHub, a newer tag is also ignored while an older one is still marked as the latest release.
- Packages with a version in their name, such as `electron45-bin`, are only compared within that series.
- `.SRCINFO` files are cached in `~/.cache/aur-tagcheck` until the AUR package changes. The first run is slower because the AUR serves them at about one per second.

## Configuration

Optional, in `~/.config/aur-tagcheck.toml`:

```toml
[libsoup]
series = "2.74"                      # only consider 2.74.* tags

[some-package]
repo = "https://github.com/me/repo"  # use this repo instead

[another-package]
ignore = true                        # don't check at all
```

## License

[MIT](LICENSE)
