# OpenAI Agents SDK beginner course

This notebook has its own Python 3.11 uv project. Provider credentials remain in the single repository-root `.env` file.

## Set up

From this directory:

```powershell
uv sync --python 3.11 --locked
```

Open [OpenAI_Agents_SDK_Beginner.ipynb](OpenAI_Agents_SDK_Beginner.ipynb) and select this directory's `.venv`. Copy the repository-root `.env.example` to `.env` at the repository root and set the provider credentials there.

The default provider is OpenAI. For the optional OpenRouter free-model route, set `MODEL_PROVIDER=openrouter` in the root `.env`. The notebook locates that file from the selected project directory.

```dotenv
MODEL_PROVIDER=openrouter
OPENROUTER_API_KEY=
OPENROUTER_MODEL=openrouter/free
```

Do not commit `.env` or place credentials directly in notebook cells. Free-model availability, supported features and rate limits can change; record the resolved model and observed behavior when collecting evidence.
