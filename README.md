<!-- odoo-nix:begin header -->

<div align="center">

<img src="shopfloor_mobile_base_auth_oauth/static/description/icon.svg" width="80" alt="">

# Avunu Shopfloor app addons

Sign-in, camera scanning and brand colors for the Shopfloor mobile apps

[![CI](https://github.com/Avunu/shopfloor-app-addons/actions/workflows/ci.yml/badge.svg?branch=18.0)](https://github.com/Avunu/shopfloor-app-addons/actions/workflows/ci.yml)
[![License: AGPL-3](https://img.shields.io/badge/license-AGPL--3-blue)](LICENSE)
[![Odoo 18.0](https://img.shields.io/badge/Odoo-18.0-blue)](https://github.com/odoo/odoo/tree/18.0)
[![Documentation](https://img.shields.io/badge/docs-docs.avunu.net-blue)](https://docs.avunu.net/shopfloor-app-addons/)

</div>

<!-- odoo-nix:end header -->

## Overview

These addons extend the mobile apps of [OCA/shopfloor-app](https://github.com/OCA/shopfloor-app).

<!-- odoo-nix:begin addons -->

## Addons

### [Shopfloor Mobile Base auth via Google/Apple sign-in](shopfloor_mobile_base_auth_oauth/README.md)

`shopfloor_mobile_base_auth_oauth`

Lets a technician sign into a Shopfloor mobile app (e.g. `shopfloor_repair_mobile`) with
their own Google or Apple account instead of typing an `auth.api.key` by hand.
Google/Apple's job is entirely a **login-time** alternative — once signed in, the app
holds a real `auth.api.key` and every REST call after that carries it in the `API-KEY`
header exactly as it would for an api_key-flavored app. See
`shopfloor_mobile_base_auth_api_key`, which this module reuses directly rather than
duplicating.

### [Shopfloor Mobile Base theming via Carbon](shopfloor_mobile_base_theme_carbon/README.md)

`shopfloor_mobile_base_theme_carbon`

Matches a Shopfloor mobile app's brand color to the backend's Carbon theme
(`web_theme_carbon`). It is a bridge between `shopfloor_mobile_base` and
`web_theme_carbon`: neither depends on the other, so it lives in its own module.

### [Shopfloor Mobile Camera Scanning](shopfloor_mobile_camera_scan/README.md)

`shopfloor_mobile_camera_scan`

Adds **device-camera barcode scanning** to the OCA **Shopfloor** mobile app, without
replacing it. Every scenario's search bar (reception, single product transfer, cluster
picking, checkout, …) gains a camera button. A camera scan is delivered through the
**exact same code path** as a hardware wedge scanner, so no scenario needs to be
modified.

<!-- odoo-nix:end addons -->

<!-- odoo-nix:begin installation -->

## Installation

In a project built with [odoo-nix](https://github.com/Avunu/odoo-nix):

```sh
odoo module add Avunu/shopfloor-app-addons 18.0-release
```

Anywhere else, clone the repository and add it to your `addons_path`:

```sh
git clone --branch 18.0-release https://github.com/Avunu/shopfloor-app-addons.git
```

Each addon is also a zip and a wheel on the [releases page](https://github.com/Avunu/shopfloor-app-addons/releases).

The addons build on others from [Avunu/web-addons](https://github.com/Avunu/web-addons), [OCA/connector](https://github.com/OCA/connector), [OCA/rest-framework](https://github.com/OCA/rest-framework), [OCA/server-auth](https://github.com/OCA/server-auth), [OCA/server-env](https://github.com/OCA/server-env), [OCA/server-tools](https://github.com/OCA/server-tools), [OCA/shopfloor-app](https://github.com/OCA/shopfloor-app), [OCA/web](https://github.com/OCA/web) and [OCA/web-api](https://github.com/OCA/web-api). Each addon's `__manifest__.py` lists what it needs.

<!-- odoo-nix:end installation -->

<!-- odoo-nix:begin support -->

## Support

- Documentation: [docs.avunu.net/shopfloor-app-addons/](https://docs.avunu.net/shopfloor-app-addons/)
- Bug reports and questions: [GitHub issues](https://github.com/Avunu/shopfloor-app-addons/issues)
- E-mail: <mail@avu.nu>

<!-- odoo-nix:end support -->

<!-- odoo-nix:begin development -->

## Development

```sh
direnv allow         # or: nix develop --no-pure-eval
devenv up            # PostgreSQL, Odoo and Mailpit
odoo db provision    # a database with every addon here installed
odoo test shopfloor_mobile_base_auth_oauth
```

Pull requests go to `18.0`. The managed files, checks and release flow are described in the [standards documentation](https://docs.avunu.net/odoo-nix/docs/standards/).

<!-- odoo-nix:end development -->

## Third-party material

`shopfloor_mobile_camera_scan` includes `html5-qrcode` 2.3.8 (Apache-2.0) in `static/lib/html5-qrcode/`, with its license beside it.

<!-- odoo-nix:begin license -->

## License

AGPL-3, Copyright (c) Avunu LLC → [LICENSE](LICENSE)

Except `shopfloor_mobile_camera_scan`: LGPL-3.

<!-- odoo-nix:end license -->
