# Township Canada Snowflake Native App

Snowflake Marketplace app for Canadian legal land descriptions (DLS/NTS): SQL functions for validating, parsing and standardizing, a 100-row demo dataset, and a Streamlit setup wizard. Live conversion is optional: the consumer sets up an AWS Lambda and API Gateway proxy to the Township Canada Batch API (`https://developer.townshipcanada.com/batch/legal-location`).

## Commands

```bash
snow stage copy setup_script.sql @township_canada_pkg.stage_content.app_stage/ --overwrite
```

This uploads to the live package stage. The full release sequence (upload, register version, security scan, release channel) is in `DEPLOY.md`. `scripts/upload.py` is a Python alternative for the upload step; it reads `SNOWFLAKE_ACCOUNT` and `SNOWFLAKE_USER` and prompts for the password.

## Verification

CI (`.github/workflows/ci.yml`) checks that `manifest.yml` and `setup_script.sql` exist and compiles the Python:

```bash
find . -name "*.py" -exec python -m py_compile {} \;
```

CI does not execute the SQL. To check behavior, run the queries in `DEPLOY.md` step 5 ("Test locally"). That step drops and recreates the `township_canada_app` application.

## Gotchas

- Increment the version number for each release. Check existing ones with `SHOW VERSIONS IN APPLICATION PACKAGE township_canada_pkg;` (`DEPLOY.md`).
- If the DEFAULT release channel already has 2 versions, drop the oldest first, keeping the previous one as rollback. Consumers on that channel receive updates automatically (`DEPLOY.md`).
- `manifest.yml`, `scripts/deploy.sql` and `CORE.VERSION()` still say 1.0, while `DEPLOY.md` records later versions.

## Docs map

- `README.md`: consumer-facing functions and AWS setup.
- `DEPLOY.md`: releasing a new version.
- `scripts/deploy.sql`: first-time package setup and listing.
