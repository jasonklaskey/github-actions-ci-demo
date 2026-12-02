# github-actions-ci-demo

A small CI pipeline with GitHub Actions: lint, test and build a Docker image for a tiny Python app.

## What it's for

Learning how a CI pipeline fits together. Every push and pull request runs the same checks, so broken code is caught before it merges.

## Pipeline

The workflow in `.github/workflows/ci.yml` runs three steps:

1. **Lint** with flake8
2. **Test** with pytest
3. **Build** the Docker image from the `Dockerfile`

## Run it locally

```bash
pip install -r requirements.txt
flake8 .
pytest
docker build -t ci-demo .
docker run --rm ci-demo
```

## Files

- `app.py`: a tiny function to test
- `test_app.py`: pytest tests
- `Dockerfile`: builds the image
- `requirements.txt`: dev dependencies
