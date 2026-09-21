# Contributing

Contribution guidelines for this repository live in [`CONTRIBUTING.md`](https://github.com/ihrapsa/hassio-addons/blob/master/CONTRIBUTING.md) at the root of the repo — check that file first for the most current process.

## General guidance for app repositories like this one

- **Fork and branch:** fork the repository, create a feature branch, and open a pull request against `master`.
- **Keep changes scoped:** since this repo is a fork of [bradsjm/hassio-addons](https://github.com/bradsjm/hassio-addons), try to keep app-specific changes isolated to the relevant app folder (e.g. `app-hyperhdr/`) to ease merging upstream changes.
- **Versioning:** if you bump an app's version, update its `config.json`/changelog as applicable so Home Assistant's Supervisor detects the update correctly.
- **Test locally:** validate that the Dockerfile builds and the app starts cleanly before opening a PR — see Home Assistant's [add-on development docs](https://developers.home-assistant.io/docs/add-ons) for testing an app locally.
- **Issues:** use the repository's [Issues](https://github.com/ihrapsa/hassio-addons/issues) tab to report bugs or request features.

## Licensing of contributions

This repository is dual-licensed (GPL-3.0 and MIT — see [Licensing](Licensing)). Check `CONTRIBUTING.md` and the relevant `LICENSE-*.md` file for how this applies to submitted code.