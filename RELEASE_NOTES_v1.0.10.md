# Odoo Addon Migrator v1.0.10 — Windows x86_64

- Enable **Validate in local Odoo** during migration to check installation and addon tests in separate disposable databases. Repairs enter the output after they pass the runtime checks.
- The static pass catches supported legacy view modifiers, tree architecture, and Python or XML action modes that are older than the chosen starting version.
- Repeated findings are grouped across steps. The generated patch excludes Git internals.

The installer includes the same schema 8 Community Brain as v1.0.9. Source-free migration remains available without local Odoo. The optional runtime checks require local Odoo and PostgreSQL. Enterprise overlays stay local.

This installer passed installation, startup, and uninstall checks. The project workflow also ran five passing tests on a previously repaired stock addon in Odoo 20. Existing customer database upgrades require separate validation.

[Setup guide](https://github.com/UsamaFathi/Odoo-Addon-Migrator-Releases/blob/main/MIGRATION_AGENT.md) · [SHA256 checksums](https://github.com/UsamaFathi/Odoo-Addon-Migrator-Releases/blob/main/SHA256SUMS-v1.0.10.txt)
