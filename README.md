# RepoGuardian Test Suite Controller

RepoGuardian is a FastAPI dashboard for generating and reviewing realistic GitHub issue scenarios. It includes seeded examples for duplicate issues, regressions, security reports, and contentious discussions.

## Requirements

- Python 3.9+
- A GitHub personal access token with permission to create and update issues when using the seeder

Install the Python dependencies:

```bash
python -m pip install fastapi uvicorn requests pydantic
```

## Run the dashboard

```bash
python app.py
```

Open <http://127.0.0.1:8000> in a browser.

## Seed GitHub issues

Set a token in the environment before running the seeder:

```bash
export GITHUB_TOKEN="your-token"
python seed.py
```

The target repository is configured by `REPO_OWNER` and `REPO_NAME` near the top of `seed.py`. Review those values and the issue dataset before running it, since the script creates, comments on, and closes issues through the GitHub API.

## Project files

- `app.py` - FastAPI server, dashboard API, and in-memory issue data
- `index.html` - Standalone dashboard markup and client-side behavior
- `seed.py` - GitHub REST API seeder for realistic issue scenarios