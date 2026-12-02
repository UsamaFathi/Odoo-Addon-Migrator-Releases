# Odoo Addon Migrator v1.0.9 - Ubuntu x86_64

- The trained schema 8 Community Brain supports upward addon migrations through Odoo 20.
- The Migration Agent reproduces supported inherited-view failures in local Odoo, checks a proposed replacement against the effective view, and retests the addon in a separate database.
- With exact native evidence, the agent can update a literal ORM field in an affected test call and keep the test assertions intact. Cases without sufficient evidence remain in the report for review.
- The focused Odoo 19 to 20 inventory case passed all five Odoo 20 workflow tests after the staged repairs. Other workflows and database upgrades require their own validation.

This release includes one installer, `OdooAddonMigrator_1.0.9_amd64.deb`. Source-free migration uses the bundled Community Brain. The optional Migration Agent requires a local Odoo test runtime and local PostgreSQL. Enterprise overlays stay local.

[Download and setup](https://github.com/UsamaFathi/Odoo-Addon-Migrator-Releases) | [SHA256 checksums](https://github.com/UsamaFathi/Odoo-Addon-Migrator-Releases/blob/main/SHA256SUMS-v1.0.9.txt)
