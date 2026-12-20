# HealthBytes — recipe and wellness prototypes

**Status:** Original Flutter and Django source snapshots recovered; private migration verified. Neither implementation is production-ready.

The mobile implementation contains meal and water diary views, fitness UI and onboarding. The Django implementation contains relational models for recipes, ingredients, dietary preferences, user profiles and meal plans, together with forms, templates and recommendation logic.

## Verification and limitations

15/15 Python files passed AST parsing. The Flutter code was inspected but not compiled; its widget test is empty. The Django settings and database and mobile configuration and assets were excluded from the review. Authentication, data ownership and meal-plan model/view consistency require further work. Template provenance and redistribution permissions need review. No real user data or cloud services were used, and no functional test results are claimed.

The original selected source was preserved unchanged in a curated private recovery package and migrated to the existing private repository. The remote tree contains 78 files and retains the original initial commit; recovery commit `5972033d`. Future development should use synthetic data, environment-based configuration and local tests.

[Back to portfolio](../README.md)
