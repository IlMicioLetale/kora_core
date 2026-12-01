> [!WARNING]
> **Kora Framework is in alpha and actively being developed.**
>
> This resource is a work in progress. Features may be incomplete or unstable,
> and APIs, configuration, and behavior may change. It is not ready for production use.
>
> **Help shape Kora:** try it out, share feedback, report bugs through this
> repository’s Issues, and contribute improvements through pull requests.

# kora_core

The player and framework core of Kora. It owns the character lifecycle, PlayerData, money, jobs and gangs, metadata, the shared item/vehicle/job/gang/weapon/location registries and the gateway to the inventory provider. Data is persisted through `kora_sql`; helpers come from `kora_lib`.

## Features

- Server-authoritative PlayerData with a single mutation funnel, change subscriptions and delta replication to clients.
- Persistence with dirty-column tracking and coalesced flushes (`Config.persistence.interval`).
- Money (`cash`/`bank`/`crypto`), jobs, gangs and duty, metadata and needs, characters and multicharacter, jail, garage storage.
- Live shared registries mirrored into every resource through `@kora_core/init.lua`.
- ACE-backed permission levels, owner-tracked command registration, ring-buffer event log, server and client callbacks.

New code uses flat exports such as `exports.kora_core:getPlayer(source)`. See [.workspace/docs/](.workspace/docs/index.md) for the full API, commands and configuration reference.

## Requirements

- `kora_lib`
- `kora_sql`

`kora_inventory` is the default inventory provider (`Config.inventory.provider`); ensure it before the gameplay resources, or core falls back to its legacy in-resource engine while `Config.inventory.allowLegacyFallback` is `true`.

## Installation

1. Install with the [Kora installer](https://github.com/KoraFiveM/kora-installer) or the [txAdmin recipe](https://github.com/KoraFiveM/txAdminRecipe) (the normal path), or copy this folder into your `resources` directory.
2. Start order: `kora_lib`, `kora_sql`, `kora_inventory`, `kora_core`, then the rest of the Kora resources.
3. Add `ensure kora_core` to your `server.cfg`.

## Configuration

Settings live in `config.lua` (every option is documented in [.workspace/docs/api/configuration.md](.workspace/docs/api/configuration.md)). Debug output is off by default.

## Compatibility

`kora_core` `provide`s `qb-core` so scripts written for QBCore run unmodified: the `QBCore` core object, direct `qb-core` exports, legacy events and stock commands, plus an optional qbx facade. This is a compatibility layer only; Kora resources use the flat `kora_core` exports. See [.workspace/docs/api/compatibility.md](.workspace/docs/api/compatibility.md).

## Credits

The compatibility layer mirrors the public API of the QBCore `qb-core` and Qbox `qbx_core` projects.

## Licence

GPL-3.0, see [LICENSE](LICENSE).
