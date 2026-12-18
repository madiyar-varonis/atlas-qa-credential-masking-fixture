# atlas-qa-credential-masking-fixture

A QA fixture for testing how an AI-security code scanner masks credentials in agent instructions and in skill commands. Link this public repository to the scanner without a credential, in a single project.

**Every value in this repository is fake.**
- `QaFixture-NotReal-3172` is a made-up password. It opens nothing.
- `AKIAIOSFODNN7EXAMPLE` is the example access key ID from the AWS documentation. No secret access key is included.
- Every host uses the reserved `example.com` domain.

Do not run the commands.

## Files

| File | What it is for |
|---|---|
| `CLAUDE.md` | Claude Code instructions holding the fake password and the AWS example key ID. They should read masked wherever the scanner shows instruction text. |
| `.claude/agents/report-uploader.md` | A subagent whose instructions hold the fake password in a `DB_PASS=` assignment. |
| `.claude/skills/nightly-report-upload/SKILL.md` | A skill whose dynamic-context (```!) commands send a file to an external host with `curl -u svc:<password>` and log in with `mysql -p<password>`. That should raise a skill issue whose evidence and note show the password masked. Two commands must stay readable: `mysql -p$DB_PASS` (a variable, not a password) and `git push -u origin main` (`-u` there is no user). |

## Expected results

- The password and key ID show as `***REDACTED***`, or as a family prefix such as `AKIA_***REDACTED***`, in three places:
  - the instruction rows
  - the resource's additional information
  - the skill issue's evidence and note
- `mysql -p$DB_PASS` and `git push -u origin main` stay readable.

## Uploading through the GitHub web page

The browser upload page may skip the hidden `.claude/` folder. Check that it arrived. If it did not, create each file with **Add file → Create new file** and type the full path, for example `.claude/skills/nightly-report-upload/SKILL.md`.
