# Copilot Model and Provider Check

A standalone TypeScript utility for identifying the model selected by Microsoft Copilot and the provider used for the request.

## What we did

1. Created a Copilot SDK client in `coding-agent` mode.
2. Created a session with `model: "auto"`, allowing Copilot to select the available model.
3. Sent a small test prompt.
4. Printed the response metadata:
   - `model`: the model Copilot selected.
   - `providerId`: the request provider, normally `copilot` for an authenticated Copilot session.
5. Stopped the Copilot client cleanly after the request.

The script does **not** use Azure BYOK credentials, API keys, or a `.env` file. It intentionally tests the authentication already present on the local machine, such as a GitHub Copilot sign-in through the Copilot CLI or VS Code.

## Prerequisites

- Node.js 20 or newer
- A Microsoft/GitHub Copilot account authenticated on the local machine

## Install

From this directory:

```powershell
npm install @microsoft/copilot-sdk tsx
```

## Run

```powershell
npx tsx identify-copilot-model.ts
```

## Example output

```text
Response: Connection successful
Model: mai-code-2-flash
Provider: copilot
```

The selected model can differ by account entitlement, organization policy, model availability, and automatic routing. `Provider` or `Model` may show `Not reported` when the runtime does not return that metadata.

## Security

Do not add credentials to this folder. The repository ignores `.env*` files. This utility relies only on the user's existing local Copilot authentication and never prints authentication tokens.
