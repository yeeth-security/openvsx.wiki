## Extension Scanning

Open VSX can scan extensions at publish time to detect security threats and abuse. Scanning is disabled by default and must be explicitly enabled.

When enabled, extensions go through up to three checks before being accepted:

1. **Secret Detection** — Scans files for leaked credentials, API keys, and tokens.
2. **Blocklist Check** — Compares file hashes against a known-bad file database.
3. **Namespace Similarity** — Prevents typosquatting by detecting names too similar to existing extensions.

Each check can be independently enabled, enforced, or made optional.

### How It Works

When a publisher runs `ovsx publish`, the server:

1. Receives and extracts the `.vsix` archive.
2. Runs all enabled publish checks.
3. If any **enforced** check finds issues, publishing is rejected with an error.
4. If a check is enabled but **not enforced**, findings are recorded but publishing proceeds.
5. If a check errors and is marked **required**, publishing fails. If not required, the error is logged and publishing continues.

### Shared Flags

All three checks share the same configuration pattern:

| Flag | Meaning |
|------|---------|
| `enabled` | Turns the check on or off. |
| `enforced` | When `true`, findings block publishing. When `false`, findings are recorded but publishing proceeds (monitor-only mode). |
| `required` | When `true`, errors during the check block publishing. When `false`, errors are logged and publishing continues. |

This lets you roll out checks gradually: first enable in monitor-only mode (`enforced: false`), then enforce once you're confident in the results.

---

### Global Scanning Settings

These properties control the overall scanning system and shared archive limits.

```yaml
ovsx:
  scanning:
    enabled: true
    max-archive-size-bytes: 536870912
    max-single-file-bytes: 268435456
    max-entry-count: 50000
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `ovsx.scanning.enabled` | boolean | `false` | Master switch. When disabled, no scanning is performed. |
| `ovsx.scanning.max-archive-size-bytes` | long | `536870912` (512 MB) | Maximum total uncompressed archive size. Shared by all checks. |
| `ovsx.scanning.max-single-file-bytes` | long | `268435456` (256 MB) | Maximum single file size. Files exceeding this are skipped. |
| `ovsx.scanning.max-entry-count` | int | `50000` | Maximum number of ZIP entries to process. |

---

## Secret Detection

Scans extension files for leaked secrets such as API keys, tokens, and passwords. Uses regex-based rules inspired by [gitleaks](https://github.com/gitleaks/gitleaks).

### Configuration

```yaml
ovsx:
  scanning:
    secret-detection:
      enabled: true
      enforced: true
      required: true
      rules-path: 'classpath:scanning/secret-detection-custom-rules.yaml'
      suppression-markers: 'secret-detector:ignore,gitleaks:allow'
      max-findings: 200
      timeout-seconds: 10
      timeout-check-interval: 100
      minified-line-threshold: 10000
      long-line-no-space-threshold: 1000
      regex-context-chars: 100
      debug-preview-chars: 10
      gitleaks:
        auto-fetch: true
        force-refresh: false
        output-path: '/tmp/secret-detection-rules-gitleaks.yaml'
        scheduled-refresh: true
        refresh-cron: '0 0 3 * * *'
        skip-rule-ids: 'generic-api-key'
```

### Core Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `ovsx.scanning.secret-detection.enabled` | boolean | `false` | Enable secret detection. |
| `ovsx.scanning.secret-detection.enforced` | boolean | `true` | Block publishing when secrets are found. |
| `ovsx.scanning.secret-detection.required` | boolean | `true` | Block publishing if the check itself errors. |
| `ovsx.scanning.secret-detection.rules-path` | string | (empty) | Comma-separated YAML rule file paths. Supports `classpath:` prefix. |
| `ovsx.scanning.secret-detection.suppression-markers` | string | (empty) | Comma-separated inline markers that skip a line from scanning. |
| `ovsx.scanning.secret-detection.max-findings` | int | `200` | Stop scanning after this many findings. |
| `ovsx.scanning.secret-detection.timeout-seconds` | int | `5` | Abort scanning after this many seconds. |
| `ovsx.scanning.secret-detection.timeout-check-interval` | int | `100` | Check for timeout every N lines. |

### File Filtering Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `ovsx.scanning.secret-detection.minified-line-threshold` | int | `10000` | Skip files with lines longer than this (minified code). |
| `ovsx.scanning.secret-detection.long-line-no-space-threshold` | int | `1000` | Skip lines longer than this without spaces. |
| `ovsx.scanning.secret-detection.regex-context-chars` | int | `100` | Characters of context around a keyword match. |
| `ovsx.scanning.secret-detection.debug-preview-chars` | int | `10` | Characters to include in debug log previews. |

Binary files are automatically skipped based on MIME type detection.

### Gitleaks Integration

The scanner can fetch rules from the official [gitleaks](https://github.com/gitleaks/gitleaks) project. Fetched rules are merged with any custom rules defined in `rules-path`.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `ovsx.scanning.secret-detection.gitleaks.auto-fetch` | boolean | `false` | Download gitleaks rules at startup. |
| `ovsx.scanning.secret-detection.gitleaks.force-refresh` | boolean | `false` | Re-download even if rules already exist. |
| `ovsx.scanning.secret-detection.gitleaks.output-path` | string | (empty) | File path to write fetched rules. Required when auto-fetch is enabled. |
| `ovsx.scanning.secret-detection.gitleaks.scheduled-refresh` | boolean | `false` | Periodically refresh rules on a cron schedule. |
| `ovsx.scanning.secret-detection.gitleaks.refresh-cron` | string | `0 0 3 * * *` | Cron expression for refresh schedule (default: daily at 3 AM). |
| `ovsx.scanning.secret-detection.gitleaks.skip-rule-ids` | string | `generic-api-key` | Comma-separated rule IDs to exclude (noisy false positives). |

### Suppression Markers

Publishers can suppress false positives by adding a marker comment on the same line as the flagged code. For example, if `suppression-markers` includes `secret-detector:ignore`:

```javascript
const API_KEY = "test-key-for-docs"; // secret-detector:ignore
```

The scanner will skip that line.

---

## Blocklist Check

Compares SHA256 hashes of files inside the extension against a database of known-bad files (`file_decision` table). Files previously marked as `BLOCKED` by an admin will prevent publication.

### Configuration

```yaml
ovsx:
  scanning:
    blocklist-check:
      enabled: true
      enforced: true
      required: true
      user-message: 'Extension blocked due to policy violation'
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `ovsx.scanning.blocklist-check.enabled` | boolean | `false` | Enable blocklist checking. |
| `ovsx.scanning.blocklist-check.enforced` | boolean | `true` | Block publishing on blocklist match. |
| `ovsx.scanning.blocklist-check.required` | boolean | `true` | Block publishing if the check errors. |
| `ovsx.scanning.blocklist-check.user-message` | string | `Extension blocked due to policy violation` | Error message shown to the publisher. |

File hashes are checked in parallel for performance.

---

## Namespace Similarity

Prevents typosquatting and namespace confusion by comparing new extension/namespace names against existing ones. Uses edit distance to detect names that are suspiciously similar.

### Configuration

```yaml
ovsx:
  scanning:
    similarity:
      enabled: true
      enforced: true
      required: true
      similarity-threshold: 0.2
      only-check-new-extensions: true
      skip-if-publisher-verified: false
      only-protect-verified-names: false
      allow-similarity-to-own-names: true
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `ovsx.scanning.similarity.enabled` | boolean | `true` | Enable similarity checking. |
| `ovsx.scanning.similarity.enforced` | boolean | `true` | Block publishing on similarity match. |
| `ovsx.scanning.similarity.required` | boolean | `true` | Block publishing if the check errors. |
| `ovsx.scanning.similarity.similarity-threshold` | double | `0.2` | Maximum edit distance as a fraction of name length. Valid range: `0.0`–`0.3`. Higher = stricter. |
| `ovsx.scanning.similarity.only-check-new-extensions` | boolean | `false` | Only check the first upload of an extension (skip version updates). |
| `ovsx.scanning.similarity.skip-if-publisher-verified` | boolean | `false` | Skip checks for verified publishers. |
| `ovsx.scanning.similarity.only-protect-verified-names` | boolean | `false` | Only compare against verified publishers' extensions. |
| `ovsx.scanning.similarity.allow-similarity-to-own-names` | boolean | `true` | Exclude namespaces where the publisher is a member. |

### Threshold Explained

The threshold controls how many edits (insertions, deletions, substitutions) are tolerated before two names are considered "too similar." The formula is:

```
max_allowed_distance = threshold * max(len(name_a), len(name_b))
```

Names are **flagged** when their Levenshtein distance is **at or below** `max_allowed_distance`. A higher threshold means a larger distance window, so more names get caught.

- `0.1` — lenient. Only nearly identical names are flagged (within ~10% edit distance).
- `0.2` (default) — moderate. Names within ~20% edit distance are flagged.
- `0.3` — strictest. Names within ~30% edit distance are flagged. May produce more false positives.

### Example

With `similarity-threshold: 0.2`, publishing `vscod-python` (12 chars) would be blocked because the existing `vscode-python` (13 chars) is too similar:

- `max_allowed_distance = 0.2 * 13 = 2.6`
- Levenshtein distance between the two names = 1 (one missing character)
- `1 <= 2.6` → **flagged** as too similar

---

## Recommended Deployment Strategy

1. **Start in monitor-only mode.** Enable all checks with `enforced: false`. This logs findings without blocking publishers.

2. **Review findings.** Use the [Admin Scanning Dashboard](./Admin-Scanning-Dashboard) to review scan results and tune thresholds.

3. **Enforce gradually.** Once satisfied with accuracy, set `enforced: true` for each check.

```yaml
# Phase 1: Monitor only
ovsx:
  scanning:
    enabled: true
    secret-detection:
      enabled: true
      enforced: false
      required: false
    blocklist-check:
      enabled: true
      enforced: false
      required: false
    similarity:
      enabled: true
      enforced: false
      required: false
```

```yaml
# Phase 2: Enforce
ovsx:
  scanning:
    enabled: true
    secret-detection:
      enabled: true
      enforced: true
      required: true
    blocklist-check:
      enabled: true
      enforced: true
      required: true
    similarity:
      enabled: true
      enforced: true
      required: true
```
