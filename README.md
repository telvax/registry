# The Telvax package registry

The packages that [`tvpm`](https://github.com/telvax/telvax/blob/main/docs/reference/cli.md#tvpm) installs. This repository is
served as static files at **`https://telvax.github.io/registry`**, which is the registry `tvpm` uses when no other is given.
There is no server: publishing a package is a pull request.

```sh
tvpm search sentiment          # find a package
tvpm add leia                  # depend on it
```

## Layout

| Path | What it is |
|---|---|
| `index/<name>.json` | One JSON line per published version: `name`, `vers`, `deps`, `cksum` (SHA-256 of the archive), `yanked`, and `description` and `removed` when they apply. |
| `packages/<name>-<version>.nvpkg` | The package: a gzip-compressed tar of `telvax.toml`, `src/**/*.tvx`, `README.md` and `LICENSE*`. |
| `names.json` | Every package with its newest usable version and description, for `tvpm search`. |
| `owners.json` | The GitHub logins that may publish each name. |
| `advisories/<name>.md` | Security advisories of a package. |

## Publishing

1. Give the package a `description` and a `license` (an SPDX expression such as `MIT OR Apache-2.0`) in `telvax.toml`, or a
   `LICENSE` file. Make sure it passes `telvax check` and `telvax test`.
2. Fork and clone this repository, then, in the package:

   ```sh
   tvpm publish --registry ../registry
   ```

   That adds the archive and the index line, and updates `names.json`.
3. **A new name:** add it to `owners.json` with your GitHub login (`"leia": ["your-login"]`). **A new version of a name:**
   you must already be in its list.
4. Run `tvpm registry check ../registry --base <a clone of main> --author <your-login>` if you want to see what the check will
   say, and open a pull request.

The **check** workflow runs that command on every pull request:
* the index and the archives agree;
* the files that were published did not change;
* you own the names you touch;
* each new version unpacks, passes `telvax check` with its dependencies from this registry, and passes `telvax test`.

A maintainer reviews and merges it, and the package is online once GitHub Pages has published the commit, usually in about a
minute.

## Rules

* **Names** are one flat namespace: lowercase letters, digits and single `_`, starting with a letter, first come, first
  served. Names that are the same without their `_` (`leia_br`, `leiabr`) cannot both exist.
  * A name taken with no real package (squatting), or chosen to look like another package, is refused in review.
  * The owners of a squatted name can be asked to give it up.
* **Published files never change.** A version is fixed once merged: publish a new version instead. Only `yanked` and
  `removed` of its line can change, and a line is never deleted, so every `telvax.lock` keeps working.
* **Ownership.** The owners of a name are its list in `owners.json`. Any of them can publish, yank, and change the list. The
  first pull request of a name sets it.
* **Yanking:** `tvpm yank <name> <version> --registry <clone>` in a pull request by an owner. New resolutions skip a yanked
  version; lock files that already name it still install it. Yank a version that is broken or unsafe to start using.
* **Security.** Report a vulnerability in a package to its owners. If they do not answer, open an issue here or follow the
  [security policy of Telvax](https://github.com/telvax/telvax/blob/main/SECURITY.md).
  * The fixed version is published, the vulnerable ones are yanked, and the advisory goes in `advisories/<name>.md`: what
    is affected, the fixed version, and the date.
* **Removal** is only for malware, or for a legal reason that leaves no choice, and only by the maintainers.
  * The archive is deleted, and the line stays with `"removed": "<reason>"`.
  * Installing that version then fails with the reason, instead of a missing file.
* **Licenses.** Every package declares one. Packages are published under their own license; this repository only hosts them.

The rules are decided in [telvax/telvax#260](https://github.com/telvax/telvax/issues/260), and the check is
`tvpm registry check` in the `tvpm` of Telvax.
