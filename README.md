# Odoo Addon Migrator

Desktop migration assistant for custom addons. Compose forward upgrades across Odoo 14 through 20.

## Download v1.0.11

| Platform | Installer | Tested environment |
|---|---|---|
| Windows x86_64 | [Windows setup](https://github.com/UsamaFathi/Odoo-Addon-Migrator-Releases/releases/download/v1.0.11-windows/OdooAddonMigrator_Setup.exe) | Windows with Python 3.12 bundled |
| Ubuntu x86_64 | [Debian installer](https://github.com/UsamaFathi/Odoo-Addon-Migrator-Releases/releases/download/v1.0.11-ubuntu/OdooAddonMigrator_1.0.11_amd64.deb) | Ubuntu 22.04.5 LTS |

Run the Windows setup or install the Debian file with `sudo apt install ./OdooAddonMigrator_1.0.11_amd64.deb`. [Earlier releases](https://github.com/UsamaFathi/Odoo-Addon-Migrator-Releases/releases) remain available.

## Validate during migration

Enable **Validate in local Odoo** and select a local runtime configuration. The agent checks installation in a fresh database and runs addon tests in a separate database. An unresolved failure stays in the report for review. See the [local setup guide](MIGRATION_AGENT.md).

Ordinary migration uses the bundled Community Brain without requiring an Odoo source checkout. Runtime validation requires local Odoo and PostgreSQL. Enterprise overlays and customer code stay local.

## Validation and checksums

Both installers passed installation, startup, and uninstall checks. The Windows installer is unsigned. Test customer database upgrades in staging before deploying migrated addons.

- [SHA256 checksums](SHA256SUMS-v1.0.11.txt)
- [Windows manifest](release-manifest-v1.0.11-windows.json) and [notes](RELEASE_NOTES_v1.0.11.md)
- [Ubuntu manifest](release-manifest-v1.0.11-ubuntu.json) and [notes](RELEASE_NOTES_v1.0.11_UBUNTU.md)
