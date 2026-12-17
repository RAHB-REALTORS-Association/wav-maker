# Contributing to WAV Maker

Open an issue for a bug or proposed feature, then submit a focused pull request against `main`. Describe the problem, the resulting behavior, and the checks you performed. Support and review depend on maintainer availability.

## Local checks

Use the project virtual environment and install FFmpeg. CI uses Python 3.15 and Node.js 24.
Before running Python or installing dependencies, check the repository and nearby task directories for `.venv`, `venv`, or a documented environment and reuse it when available.

```sh
python -m pip install -r requirements.txt
python -m pip install pytest pytest-cov
python -m pytest tests/ --cov=app
node --test tests/js/*.test.js
```

For conversion changes, upload a small synthetic MP3 and verify the downloaded WAV is playable with the expected mono, 8 kHz, 16-bit format. Exercise voice script preparation when that feature changes. See the README and Build and Publish workflow for container and release checks.

Keep dependency manifests and lockfiles in sync. Update the relevant documentation when behavior or configuration changes.

## Data and security

Use synthetic data in examples, tests, screenshots, and reports. Do not commit secrets, tokens, `.env` files, personal information, live data exports, databases, backups, or generated reports. Report vulnerabilities privately using the [security policy](SECURITY.md).

## Community and license

Follow the [code of conduct](CODE_OF_CONDUCT.md). Contributions are provided under the repository's [MIT license](../LICENSE).
