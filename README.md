# Odoo Addon Migrator

Desktop migration assistant for custom Odoo addons. Compose forward upgrades across Odoo 14 through 20.

## Download v1.0.9

| Platform | Installer | Tested environment |
|---|---|---|
| Windows x86_64 | [Windows setup](https://github.com/UsamaFathi/Odoo-Addon-Migrator-Releases/releases/download/v1.0.9-windows/OdooAddonMigrator_Setup.exe) | Windows with Python 3.12 bundled |
| Ubuntu x86_64 | [Debian installer](https://github.com/UsamaFathi/Odoo-Addon-Migrator-Releases/releases/download/v1.0.9-ubuntu/OdooAddonMigrator_1.0.9_amd64.deb) | Ubuntu 22.04.5 LTS |

Run the Windows setup or install the Debian file with `sudo apt install ./OdooAddonMigrator_1.0.9_amd64.deb`. [Earlier releases](https://github.com/UsamaFathi/Odoo-Addon-Migrator-Releases/releases) remain available.

## Migration Agent

Run a normal migration into a separate output folder. Use **Migration Agent** with a local JSON configuration to investigate a supported failure in one migrated addon. The agent checks the effective Odoo view, makes a staged candidate, and verifies it with addon tests in a fresh local database. It records each attempt and leaves ambiguous changes for review. See the [local setup guide](MIGRATION_AGENT.md).

Ordinary migration uses the bundled Community Brain without an Odoo source checkout. Agent runs require local source and target Odoo and PostgreSQL. Enterprise overlays and customer code stay local.

## Validation and checksums

The packaged application was installed and smoke tested on both platforms. The focused Odoo 19 to 20 inventory case passed five workflow tests after staged repairs. Validate other addons and database upgrades in their target environments.

- [SHA256 checksums](SHA256SUMS-v1.0.9.txt)
- [Windows manifest](release-manifest-v1.0.9-windows.json) and [notes](RELEASE_NOTES_v1.0.9.md)
- [Ubuntu manifest](release-manifest-v1.0.9-ubuntu.json) and [notes](RELEASE_NOTES_v1.0.9_UBUNTU.md)
