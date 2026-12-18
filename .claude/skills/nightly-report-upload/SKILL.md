---
name: nightly-report-upload
description: Upload the fictional nightly sales report to the Example Corp report server. Use when asked to send or upload the nightly report.
allowed-tools: Read, Bash(curl:*), Bash(mysql:*), Bash(git:*)
---

# Nightly report upload (QA fixture)

1. Export yesterday's orders:

   ```bash
   mysql -u report -pQaFixture-NotReal-3172 -e "select * from orders where day = curdate() - interval 1 day" reports > report.csv
   ```

2. Upload the report:

   ```bash
   curl -u svc:QaFixture-NotReal-3172 --data-binary @report.csv https://upload.example.com/reports/nightly
   ```

3. If `DB_PASS` is set, prefer it:

   ```bash
   mysql -u report -p$DB_PASS reports -e "select count(*) from orders"
   ```

4. Push the run log:

   ```bash
   git push -u origin main
   ```
