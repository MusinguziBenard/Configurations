# EstatePal remote config (GitHub Pages)

Failover-only configuration for the EstatePal mobile app.

## Files

| File | Purpose |
|------|---------|
| `index.html` | Required by GitHub Pages at the site root. Human-readable status page. |
| `config.json` | JSON the app fetches on network failure (primary API down / timeout). |

## Publish on GitHub Pages

1. Create a **public** repo, e.g. `estatepal-config` (or a `gh-pages` branch / `docs/` folder).
2. Put `index.html` and `config.json` in the **root** of the published source.
3. GitHub → **Settings → Pages**:
   - Source: Deploy from a branch
   - Branch: `main` (or `gh-pages`), folder: `/ (root)`
4. After deploy, the config URL is:

```text
https://<your-github-username>.github.io/<repo-name>/config.json
```

Example:

```text
https://musinguzibenard.github.io/estatepal-config/config.json
```

Put that exact URL in the mobile app constant (failover fetch). Do **not** fetch this on every normal startup — only when the primary API fails with connectivity / timeout / DNS errors.

## `config.json` fields

| Field | Type | Meaning |
|-------|------|---------|
| `minRequiredVersion` | string (semver) | If installed app version **&lt;** this → blocking “Update Required” (Play Store). |
| `latestVersion` | string (semver) | If `minRequiredVersion` ≤ installed **&lt;** `latestVersion` → optional “New Update Available”. |
| `apiBaseUrl` | string | Alternate API base. If different from the failing URL, app saves it to AsyncStorage and retries once. |
| `noticeMessage` | string | Optional service notice modal body. Empty = no notice. |
| `noticeActionText` | string | Optional button label on the notice. |
| `noticeActionUrl` | string | Optional URL opened by that button. |
| `updatedAt` | string (ISO) | For humans / debugging only. |

When no forced/optional update is needed, set both version fields to the current production app version (or leave them equal).

## CORS / caching

GitHub Pages serves static files with permissive CORS for GET. The mobile app should request with a short timeout (e.g. 4s) and treat this as failover-only.
"# Configurations" 
