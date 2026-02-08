## Admin Scanning Dashboard

The admin scanning dashboard lets registry operators review extension scan results, manage file-level decisions, and handle quarantined extensions. Access requires the admin role.

The dashboard is available in the web UI at **Admin Dashboard > Extension Scans**.

### Features

- **Scan list** — Browse all extension scans with filtering by status, namespace, and date range.
- **Scan details** — View threats and validation failures found in each scan.
- **Admin decisions** — Allow or block quarantined extensions.
- **File decisions** — Block or allow individual files by SHA256 hash. Blocked files feed into the [Blocklist Check](./Extension-Scanning#blocklist-check).
- **Scan statistics** — Overview counts of scans by status and admin decisions.

### Scan Statuses

Each scan progresses through a lifecycle:

| Status | Meaning |
|--------|---------|
| `STARTED` | Scan has been initiated. |
| `VALIDATING` | Extension is undergoing publish checks (similarity, secrets, blocklist). |
| `SCANNING` | Extension is being scanned by external scanners (e.g., antivirus). |
| `PASSED` | Extension passed all checks and is published. |
| `REJECTED` | Extension failed an enforced check and was rejected automatically. |
| `QUARANTINED` | Extension flagged for admin review. Downloads disabled until decided. |
| `ERRORED` | An error occurred during the scan process. |

Terminal states are `PASSED`, `REJECTED`, `QUARANTINED`, and `ERRORED`. No further automatic transitions happen after these.

### Scan Statistics

The `/admin/scans/counts` endpoint returns counts grouped by scan status and admin decisions:

| Counter | Source |
|---------|--------|
| `STARTED` | Scans in `STARTED` status. |
| `VALIDATING` | Scans in `VALIDATING` status. |
| `SCANNING` | Scans in `SCANNING` status. |
| `PASSED` | Scans in `PASSED` status. |
| `QUARANTINED` | Scans in `QUARANTINED` status. |
| `AUTO_REJECTED` | Scans in `REJECTED` status (automatically rejected by an enforced check). |
| `ERROR` | Scans in `ERRORED` status. |
| `ALLOWED` | Quarantined scans that an admin decided to allow. |
| `BLOCKED` | Quarantined scans that an admin decided to block. |
| `NEEDS_REVIEW` | Quarantined scans without a decision yet (`QUARANTINED - ALLOWED - BLOCKED`). |

### Admin Decision Workflow

Admin decisions apply **only** to scans in `QUARANTINED` status. Each scan can have at most one decision.

1. Review the scan details for a quarantined extension.
2. Check the listed threats and validation failures.
3. Choose one of two actions:
   - **Allow** — The extension is activated and published. The scan status changes to `PASSED`. File hashes from enforced threats are added to the allow list.
   - **Block** — The extension remains inactive. File hashes from enforced threats are added to the block list for future publishes.

---

## Admin Scan API

All endpoints are under `/admin/scans` and require admin authentication.

### Scan Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/admin/scans/counts` | Get scan statistics (counts by status). |
| `GET` | `/admin/scans` | List scans with pagination, filtering, and sorting. |
| `GET` | `/admin/scans/filterOptions` | Get available filter values (namespaces, statuses). |
| `GET` | `/admin/scans/{scanId}` | Get details for a single scan including threats. |
| `POST` | `/admin/scans/decisions` | Submit an admin decision (approve, quarantine, reject). |

### File Decision Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/admin/scans/files` | List file decisions with pagination. |
| `GET` | `/admin/scans/files/{fileId}` | Get details for a single file decision. |
| `GET` | `/admin/scans/files/counts` | Get file decision statistics. |
| `POST` | `/admin/scans/files/decisions` | Create a file decision (block or allow a file hash). |
| `DELETE` | `/admin/scans/files/decisions` | Remove a file decision. |

### Example: List Recent Scans

```
GET /admin/scans?page=0&size=20&sort=createdAt,desc
```

### Example: Block an Extension

```
POST /admin/scans/decisions
Content-Type: application/json

{
  "scanId": 123,
  "decision": "BLOCK",
  "reason": "Suspicious obfuscated code detected"
}
```

### Example: Block a File Hash

```
POST /admin/scans/files/decisions
Content-Type: application/json

{
  "sha256": "abc123...",
  "decision": "BLOCKED",
  "reason": "Known malicious payload"
}
```

Blocked file hashes are checked by the [Blocklist Check](./Extension-Scanning#blocklist-check) during future publishes.

---

## Long-Running External Scanners

For advanced scanning (e.g., antivirus, YARA rules), Open VSX supports async external scanners. These are separate services that receive scan jobs, process them independently, and report results back.

### How It Works

1. When an extension is published, the server creates a `ScannerJob` for each registered external scanner.
2. The server invokes the scanner's HTTP endpoint with the extension file.
3. The scanner processes the file asynchronously.
4. The server polls the scanner for results.
5. When results are ready, they are persisted and the scan is completed.

### Scanner Job Lifecycle

```
CREATED → INVOKED → POLLING → COMPLETED
                            → FAILED
                            → TIMED_OUT
```

### Scanner Registration

External scanners are registered via configuration. Each scanner defines:

- **Name** — Unique identifier for the scanner.
- **Invoke URL** — HTTP endpoint to submit files for scanning.
- **Poll URL** — HTTP endpoint to check scan status and retrieve results.
- **Authentication** — Credentials for scanner API access.
- **Timeouts** — How long to wait before marking a job as timed out.

### Job Recovery

The `ExtensionScanJobRecoveryService` automatically recovers stale or stuck scanner jobs on startup. Jobs that were in progress when the server restarted are re-queued for processing.

### Scan Completion

When all scanner jobs for an extension complete:

1. Results are aggregated by `ExtensionScanCompletionService`.
2. Threats are persisted to the database.
3. The extension's scan status is updated.
4. If any scanner found threats and the check is enforced, the extension may be quarantined.
