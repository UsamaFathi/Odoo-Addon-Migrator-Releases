# Migration Agent

Use **Migration Agent** in the desktop header. Select one migrated addon and an
existing local target Odoo installation with the addon's dependencies.
The agent uses the supplied source Community addons to trace the old view
and inspects the target runtime's combined view.

Example configuration for an Odoo 19 to 20 trial:

```json
{
  "addon_root": "C:/migration/output/my_addon",
  "source_addons": ["C:/odoo19/addons"],
  "target_addons": ["C:/odoo20/addons", "C:/local/enterprise20"],
  "python": "C:/odoo20/venv/Scripts/python.exe",
  "odoo_bin": "C:/odoo20/odoo-bin",
  "odoo_config": "C:/local/test-odoo20.conf",
  "source_version": 19,
  "target_version": 20,
  "minimum_tests": 5,
  "repair_limit": 2
}
```

Include the native Community addons directory first. Other target paths can
supply dependencies installed in the actual target setup. Use trusted local
runtime and addon trees. The selected Odoo interpreter must have its normal
database dependencies and any external libraries required by the addons.
The agent reads local PostgreSQL connection settings and creates randomly
named, disposable databases for attempts. It retains them for inspection.

The agent first reproduces the install failure. If the loader reports a
missing parent view, the agent compares the view's declared name, model, and
parent identity in the two source versions. It requires a unique replacement
within the original provider. It checks simple locators in the effective
combined view of a clean target database. For before/after operations, a
former field parent can be narrowed to the field itself when the old locator
has disappeared and that field occurs once. The inserted element and its
attributes remain unchanged. The agent retests the staged patch in another
fresh database. If a workflow test then fails on a removed ORM field, the
agent can update a literal test call argument. It requires the same model and
provider, an exact match of the native field and compute definitions after
rename, a unique replacement, and a failing line inside that literal ORM call.
Test assertions and business code are left intact.

The report records all attempts, patches, locator counts, installed-state
checks, and target workflow test counts. A verified candidate has a confirmed
install and the configured minimum test count with zero failures and errors.
If Odoo reports an unsupported failure, the candidate is ambiguous, or tests
cannot verify it, the result requires review. Review the staged diff before
deploying. The original addon remains untouched.

The agent handles supported inherited views and precise ORM test call repairs. Legacy
access policies and Python import redesigns receive diagnostic guidance.
Database upgrades, permission policy, and workflows without tests need their
own validation. Source trees and reports stay local.
