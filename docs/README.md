---
title: "Avunu Shopfloor app addons"
description:
  "Google and Apple sign-in, device-camera barcode scanning, and a brand colour taken
  from the backend's Carbon theme, for the Shopfloor mobile apps."
---

Google and Apple sign-in, device-camera barcode scanning, and a brand colour taken from
the backend's Carbon theme, for the Shopfloor mobile apps. These are Odoo 18.0 modules
that extend [OCA/shopfloor-app](https://github.com/OCA/shopfloor-app), built and
maintained by [Avunu LLC](https://avunu.net) for our own client work and published for
anyone to use.

<!-- odoo-nix:begin addons -->

<!-- prettier-ignore-start -->

## Addons

### [Shopfloor Mobile Base auth via Google/Apple sign-in](shopfloor_mobile_base_auth_oauth.md)

`shopfloor_mobile_base_auth_oauth`

Lets a technician sign into a Shopfloor mobile app (e.g. `shopfloor_repair_mobile`) with
their own Google or Apple account instead of typing an `auth.api.key` by hand.
Google/Apple's job is entirely a **login-time** alternative — once signed in, the app
holds a real `auth.api.key` and every REST call after that carries it in the `API-KEY`
header exactly as it would for an api_key-flavored app. See
`shopfloor_mobile_base_auth_api_key`, which this module reuses directly rather than
duplicating.

### [Shopfloor Mobile Base theming via Carbon](shopfloor_mobile_base_theme_carbon.md)

`shopfloor_mobile_base_theme_carbon`

Matches a Shopfloor mobile app's brand color to the backend's Carbon theme
(`web_theme_carbon`). It is a bridge between `shopfloor_mobile_base` and
`web_theme_carbon`: neither depends on the other, so it lives in its own module.

### [Shopfloor Mobile Camera Scanning](shopfloor_mobile_camera_scan.md)

`shopfloor_mobile_camera_scan`

Adds **device-camera barcode scanning** to the OCA **Shopfloor** mobile app, without
replacing it. Every scenario's search bar (reception, single product transfer, cluster
picking, checkout, …) gains a camera button. A camera scan is delivered through the
**exact same code path** as a hardware wedge scanner, so no scenario needs to be
modified.

<!-- prettier-ignore-end -->

<!-- odoo-nix:end addons -->

## Branches

`18.0` is the default branch and the one pull requests go to. Its code targets Odoo
18.0, the series named in `.odoo-series`. `18.0-release` moves only when a release is
made, and is the branch to install or pin. When a newer Odoo series is maintained, it
gets its own pair of branches (`19.0` and `19.0-release`, …).

## Install

Requires Odoo 18.0 and a PostgreSQL database. Pick the module or modules you want; each
pulls in the modules it depends on (see below), and those must be on your `addons_path`
first.

With a plain Odoo checkout, clone this repository on its `18.0-release` branch and add
it to the addons path:

```sh
git clone --branch 18.0-release https://github.com/Avunu/shopfloor-app-addons.git
odoo-bin --addons-path=odoo/addons,/path/to/shopfloor-app-addons,<your other addons paths> \
  -d <database> -i <module> --stop-after-init
```

With [odoo-nix](https://github.com/Avunu/odoo-nix), add the repository from the dev
shell. `odoo module add` accepts an `owner/repo` and a branch, adds it as a submodule,
and the addons path is regenerated from the folders present (run `direnv reload`
afterwards):

```sh
odoo module add Avunu/shopfloor-app-addons 18.0-release
```

## Dependencies

Each module's `__manifest__.py` is the source of truth. None of the modules lists an
Odoo core module directly; they depend on the following. The OCA repositories listed are
the 18.0 branches (`18.0-release` for Avunu's); clone the ones your chosen modules need,
along with whatever those modules need in turn (their own manifests list it).

| Module                               | Needs from OCA or others                                                                                                                                                                                                                                                      | Python packages |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| `shopfloor_mobile_base_auth_oauth`   | `shopfloor_mobile_base` and `shopfloor_mobile_base_auth_api_key` ([OCA/shopfloor-app](https://github.com/OCA/shopfloor-app)), `auth_oidc` ([OCA/server-auth](https://github.com/OCA/server-auth)), `server_environment` ([OCA/server-env](https://github.com/OCA/server-env)) | none            |
| `shopfloor_mobile_camera_scan`       | `shopfloor_mobile_base` ([OCA/shopfloor-app](https://github.com/OCA/shopfloor-app))                                                                                                                                                                                           | none            |
| `shopfloor_mobile_base_theme_carbon` | `shopfloor_mobile_base` ([OCA/shopfloor-app](https://github.com/OCA/shopfloor-app)), `web_theme_carbon` ([Avunu/web-addons](https://github.com/Avunu/web-addons))                                                                                                             | none            |

`web_theme_carbon` in turn needs `web_responsive` and `web_dark_mode` from
[OCA/web](https://github.com/OCA/web).

## Development

The repository carries its own development environment, built by
[odoo-nix](https://github.com/Avunu/odoo-nix) in addons mode. OCB and the repositories
these modules depend on are flake inputs pinned in `flake.lock`, and the Python
environment is locked in `nix/`. You need Nix with flakes, and optionally direnv.

```sh
git clone https://github.com/Avunu/shopfloor-app-addons.git && cd shopfloor-app-addons
direnv allow                  # or: nix develop --no-pure-eval
devenv up                     # PostgreSQL, Odoo and Mailpit
odoo db provision             # a database with every module here installed
odoo test shopfloor_mobile_base_auth_oauth
```

After `nix flake update`, or when a module gains a `depends` or a Python requirement,
run `odoo project relock` and commit `flake.lock` and `nix/`. A new dependency on
another repository also needs its input and an `externalSources` entry in `flake.nix`.
See odoo-nix's
[A repository of addons](https://github.com/Avunu/odoo-nix/blob/main/docs/scaffolding/addons-repository.md).

## Tests

Odoo runs a module's tests when you install or update it with `--test-enable`. Select a
module's tests with a `--test-tags` filter and use a throwaway database:

```sh
odoo-bin -c odoo.conf -d <testdb> -i <module> \
  --test-enable --test-tags /<module> --stop-after-init
```

None of the modules has automated tests yet, so for now the command only checks that a
module installs. Notes from the module READMEs:

- `shopfloor_mobile_base_auth_oauth`'s Google and Apple sign-in flow has no automated
  harness and is verified by hand.
- `shopfloor_mobile_camera_scan` is tried by hand in a working Shopfloor mobile app:
  open any scenario and tap the camera button in its search bar. Camera access needs
  HTTPS or `localhost`; otherwise the browser blocks it.

## Licence

Every module is licensed under the
[GNU Affero General Public License v3.0 or later](https://github.com/Avunu/shopfloor-app-addons/blob/18.0/LICENSE),
except `shopfloor_mobile_camera_scan`, which is licensed under the
[GNU Lesser General Public License v3.0 or later](https://github.com/Avunu/shopfloor-app-addons/blob/18.0/LICENSES/LGPL-3.0-or-later.txt).
Each module's `__manifest__.py` also states its licence (`AGPL-3` or `LGPL-3`, Odoo's
identifiers for version 3).

`shopfloor_mobile_camera_scan` vendors `html5-qrcode` 2.3.8 (Apache-2.0) under
`static/lib/html5-qrcode/`. It keeps its own licence, whose text sits next to the
vendored file.

## Provenance

`shopfloor_mobile_base_auth_oauth` and `shopfloor_mobile_camera_scan` moved here, with
their history, from
[Avunu/avunu-odoo-addons](https://github.com/Avunu/avunu-odoo-addons) in November 2026,
when Avunu split that repository into one repository per OCA area.
`shopfloor_mobile_base_theme_carbon` was first developed in a private Avunu project and
imported here.
