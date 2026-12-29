# Access Control Data Analyzer

[![CI](https://github.com/nextking12/acs-analyzer/actions/workflows/ci.yml/badge.svg)](https://github.com/nextking12/acs-analyzer/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A Python-based audit utility for analyzing synthetic access-control
cardholder exports.

The Streamlit interface runs a set of access-control audit rules, summarizes
the results by severity, and exports consolidated findings as CSV and a
printable executive HTML report.

> Use synthetic or approved test data only. Do not upload operational security
> data or personally identifiable information.

This analyzer is the first product in a planned Engineering Toolkit for
physical security professionals.

## Preview

![Access Control Data Analyzer dashboard](assets/dashboard.png)

<details>
<summary>Executive HTML report preview</summary>

![Executive audit report](assets/executive-report.png)

</details>

## Requirements

- Python 3.13 or later
- [uv](https://docs.astral.sh/uv/)

## Install

```bash
uv sync
```

## Run

Start the Streamlit application:

```bash
uv run streamlit run app.py
```

Open the local URL shown in the terminal. Choose **Use sample data** to run the
built-in synthetic demo without uploading a file, or upload your own cardholder
CSV. The sample file also lives at `sample_data/sample_cardholders.csv`.

### Run with Docker

You can also run the application in a container without installing Python or
`uv` locally:

```bash
docker compose up --build
```

Or build and run directly with Docker:

```bash
docker build -t acs-analyzer .
docker run --rm -p 127.0.0.1:8501:8501 --read-only --tmpfs /tmp acs-analyzer
```

Then open [http://localhost:8501](http://localhost:8501). The container runs as
a non-root user, binds only to `127.0.0.1` by default, and includes a built-in
healthcheck.

## Audit Rules

The analyzer currently reports:

| Rule | Severity |
| --- | --- |
| Expired active credential | High |
| Missing or invalid expiration date on an active credential | High |
| Duplicate nonblank badge number | High |
| Active credential missing a department | Medium |

Duplicate badges produce one finding for each affected record. The source row
identifies its position after CSV parsing, with the first data row numbered 2.
Use the rule and severity filters to review results in the application, or
download the complete findings CSV and executive report.

## CSV Format

The CSV must contain these columns:

| Column | Description |
| --- | --- |
| `cardholder_name` | Cardholder display name |
| `badge_number` | Credential or badge identifier |
| `department` | Cardholder department or organizational group |
| `credential_status` | Credential state, such as `active` or `inactive` |
| `expiration_date` | Credential expiration date |

Additional columns are preserved in the results. Column names are normalized
by trimming whitespace and converting them to lowercase. A source column that
conflicts with a report field is prefixed with `source_` in the output.

Example:

```csv
cardholder_name,badge_number,department,credential_status,expiration_date
Alex Morgan,10001,Operations,active,2025-12-31
Jordan Lee,10002,Engineering,active,2027-01-15
```

Empty, malformed, or incomplete CSV files produce an error in the application.

## Development

Run linting, formatting checks, and tests:

```bash
uv run ruff check .
uv run ruff format --check .
uv run pytest
```

The same checks run in CI on every push to `main` and on every pull
request (see [.github/workflows/ci.yml](.github/workflows/ci.yml)).

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for release history.

## License

This project is licensed under the [MIT License](LICENSE).
