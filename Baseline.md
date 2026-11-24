# 📎 Baseline of Accepted Findings

A failing rule blocks CI. Sometimes a finding is known and its risk is accepted for a limited time (a legacy endpoint, a fix planned for the next sprint...). The baseline lets you record that decision, with a reason and an expiry date, so the finding stops blocking until the exception expires.

## How it works

- A **failed check whose rule is listed in the baseline** is reported as **accepted**: it is still shown, but it no longer counts as an error or a warning, so it does not change the exit code.
- Once the **expiry date has passed**, the finding is flagged as **expired** and blocks again like any other finding.
- An exception is valid up to and including its expiry date (in the application timezone).
- Rules that pass are never affected, even if they are listed in the baseline.
- Without a baseline file, nothing changes.

## The `safeguard-baseline.json` file

By default the file is read from the project root (`base_path('safeguard-baseline.json')`):

```json
{
    "accepted": [
        {
            "rule": "csrf-enabled",
            "reason": "Legacy payment webhook, removed with ticket #123",
            "expires": "2026-12-31"
        },
        {
            "rule": "database-connection-encrypted",
            "reason": "Internal network only until the DB migration",
            "expires": "2027-03-31"
        }
    ]
}
```

Every entry requires:

| Field | Description |
|-------|-------------|
| `rule` | The rule id, as shown by `php artisan safeguard:list` |
| `reason` | Why the risk is accepted (shown in every report) |
| `expires` | Last day the exception is valid, in `YYYY-MM-DD` format |

A plain JSON list of entries (without the `accepted` key) is also accepted. A rule may only appear once.

If the file exists but is invalid (bad JSON, missing field, invalid date, duplicate rule), `safeguard:check` prints the problem and exits with `1`: a broken baseline never silently accepts anything.

Commit the file with your code so that every accepted risk is reviewed in pull requests.

## Configuration

```php
// config/safeguard.php
'baseline' => [
    'enabled' => true,
    'path' => base_path('safeguard-baseline.json'),
],
```

Set `enabled` to `false` to ignore the baseline everywhere. See [Configuration](Configuration).

## Command options

```bash
# Use the configured baseline (default)
php artisan safeguard:check --ci

# Use another baseline file (the file must exist)
php artisan safeguard:check --ci --baseline=ci/safeguard-baseline.json

# Ignore the baseline: every finding counts
php artisan safeguard:check --ci --no-baseline
```

## Output

CLI:

```
☑️ CSRF protection is disabled
   📎 Accepted in baseline until 2026-12-31: Legacy payment webhook, removed with ticket #123
❌ Database connection is not encrypted
   ⏰ Baseline exception expired on 2026-10-31: Internal network only until the DB migration

═══════════════════════════════════════
🎯 1 issues found, 12 checks passed
   (1 errors/critical)
📎 1 accepted findings in baseline
⏰ 1 baseline exceptions have expired
```

CI mode (`--ci`):

```
[ACCEPTED] csrf-enabled: CSRF protection is disabled (accepted in baseline until 2026-12-31: Legacy payment webhook, removed with ticket #123)
[FAIL] database-connection-encrypted: Database connection is not encrypted (baseline exception expired on 2026-10-31: Internal network only until the DB migration)
```

Machine-readable formats (see [Output Formats](Output-Formats)):

- **JSON**: accepted results have `"status": "accepted"`; results covered by the baseline get a `baseline` object (`status`, `reason`, `expires`); a top-level `baseline` object counts `accepted` and `expired` findings.
- **JUnit**: accepted findings are reported as `<skipped>` test cases (the `skipped` attribute counts them); expired ones stay `<failure>` with the expiry note in the body.
- **SARIF**: accepted findings are reported with the `note` level and a `suppressions` entry carrying the reason; expired ones keep their level with the expiry note in the message.
- **HTML**: accepted findings get an `accepted` badge, expired ones a red note, and the summary shows both counts.

## Programmatic usage

```php
use Grazulex\LaravelSafeguard\Baseline\Baseline;
use Grazulex\LaravelSafeguard\Services\SafeguardManager;

$manager = app(SafeguardManager::class);

// Loaded from the configuration by default
$results = $manager->runChecks();

// Or use a specific baseline / none at all
$manager->setBaseline(Baseline::fromFile(base_path('ci/safeguard-baseline.json')));
$manager->setBaseline(null);

// Back to the configured baseline
$manager->resetBaseline();
```

See [API Reference](API-Reference) for details.
