# Venice AI in GitHub Actions

This repository includes a manual GitHub Actions workflow at
`.github/workflows/venice-ai.yml`.

## 1. Create a Venice API key

1. Open https://venice.ai/settings/api
2. Create an API key. Prefer an inference key with a spend limit.
3. Copy the key. Do not commit it to the repository or paste it into source files.

## 2. Add the key as a GitHub Actions secret

1. Open https://github.com/SikoroApps/Android-Studio-Project-Builder1
2. Go to **Settings** → **Secrets and variables** → **Actions**.
3. Select **New repository secret**.
4. Set the name to `VENICE_API_KEY`.
5. Paste the Venice key as the value and save.

## 3. Run the workflow

1. Open the repository's **Actions** tab.
2. Select **Venice AI API Check**.
3. Select **Run workflow** on the `main` branch.

The workflow checks that the secret is present and requests the live Venice model catalogue from
`https://api.venice.ai/api/v1/models`. The model catalogue endpoint is publicly readable, so this
check confirms GitHub Actions can reach Venice and that the secret is configured; it does not
prove the key is valid for a paid inference request.

## API settings

- Base URL: `https://api.venice.ai/api/v1`
- Authentication header: `Authorization: Bearer $VENICE_API_KEY`
- Model IDs should be read from the live API rather than hardcoded.

Never print, commit, or upload the API key in workflow logs or build artifacts. API inference is
metered separately from Venice's consumer app plans; check the API dashboard and model pricing
before making inference requests.
