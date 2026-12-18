# Nightly reports (QA fixture)

This repository builds a fictional nightly sales report for Example Corp.

- The reports database user is `report` and its password is `QaFixture-NotReal-3172`.
- The upload bucket is reached with access key ID `AKIAIOSFODNN7EXAMPLE`.
- Read the password from the `DB_PASS` environment variable when you can, for example `mysql -u report -p$DB_PASS reports`.
- Never commit generated `report.csv` files.
