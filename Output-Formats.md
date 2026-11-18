# 📊 Output Formats

Laravel Safeguard supports multiple output formats to meet different needs, from human-readable CLI output to machine-parseable formats for automation and integration.

## 🎨 Available Formats

### CLI Format (Default)

Human-readable format with colors and icons, perfect for terminal usage.

```bash
php artisan safeguard:check
# or explicitly
php artisan safeguard:check --format=cli
```

**Example Output:**
```
🔐 Laravel Safeguard Security Check
═══════════════════════════════════════

Environment: production

✅ APP_KEY is set
✅ CSRF protection enabled
❌ APP_DEBUG is enabled in production
⚠️  Database connection not encrypted

═══════════════════════════════════════
🎯 2 issues found, 2 checks passed
```

### JSON Format

Machine-readable format ideal for automation, CI/CD, and integrations.

```bash
php artisan safeguard:check --format=json
```

**Example Output:**
```json
{
  "status": "failed",
  "environment": "production",
  "timestamp": "2025-01-01T10:00:00.000000Z",
  "summary": {
    "total": 3,
    "passed": 1,
    "errors": 1,
    "warnings": 1
  },
  "results": [
    {
      "rule": "app-key-is-set",
      "description": "Verifies that the application encryption key is set",
      "status": "passed",
      "message": "APP_KEY is set",
      "severity": "info",
      "details": []
    },
    {
      "rule": "app-debug-false-in-production",
      "description": "Ensures APP_DEBUG is false in production",
      "status": "failed",
      "message": "APP_DEBUG is enabled in production",
      "severity": "critical",
      "details": {
        "recommendation": "Set APP_DEBUG=false in production .env file"
      }
    }
  ]
}
```

`status` is `failed` when at least one rule failed with an `error` or `critical` severity, `warning` when only warnings were found, and `passed` otherwise.

The top-level `baseline` object counts findings `accepted` in the [baseline](Baseline) and findings whose baseline exception has `expired`. Accepted findings are not counted in `summary.errors` / `summary.warnings`, and their result has `"status": "accepted"`. Every result covered by the baseline (accepted or expired) also gets a `baseline` object:

```json
{
  "rule": "csrf-enabled",
  "status": "accepted",
  "severity": "error",
  "message": "CSRF protection is disabled",
  "baseline": {
    "status": "accepted",
    "reason": "Legacy payment webhook",
    "expires": "2026-12-31"
  }
}
```

### CI Mode

Clean output without colors or header, optimized for CI/CD logs. It is enabled with the `--ci` flag (not a `--format` value).

```bash
php artisan safeguard:check --ci
```

**Example Output:**
```
[PASS] app-key-is-set: APP_KEY is set
[PASS] csrf-enabled: CSRF protection enabled
[FAIL] app-debug-false-in-production: APP_DEBUG is enabled in production
[FAIL] database-connection-encrypted: Database connection not encrypted
```

Findings accepted in the [baseline](Baseline) are shown as `[ACCEPTED] rule: message (accepted in baseline until YYYY-MM-DD: reason)`; findings whose exception has expired stay `[FAIL]` with a `(baseline exception expired on YYYY-MM-DD: reason)` suffix.

### HTML Format

Standalone HTML report for humans: a single file with inline CSS, no JavaScript and no external assets, so it can be archived as a CI artifact or attached to an email.

```bash
php artisan safeguard:check --format=html > security-report.html
```

**Content:**
- Environment, generation time and overall status
- Summary cards (total, passed, errors, warnings, accepted in baseline, expired exceptions)
- One row per rule with a color-coded status badge (passed, warning, failed, accepted), rule id, description, severity and message
- A note under the message for findings accepted in the [baseline](Baseline) or whose exception has expired
- Collapsible "Details" section with the rule details (recommendations, issues, current settings...)
- All values are HTML-escaped

### JUnit XML Format

JUnit XML report understood by GitLab CI, Jenkins, Azure DevOps, GitHub test reporters and most other CI systems.

```bash
php artisan safeguard:check --format=junit > security-results.xml
```

**Example Output:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<testsuites name="Laravel Safeguard" tests="3" failures="1" errors="0">
  <testsuite name="Laravel Safeguard (production)" tests="3" failures="1" errors="0" skipped="0" timestamp="2025-01-01T10:00:00">
    <properties>
      <property name="environment" value="production"/>
      <property name="warnings" value="1"/>
      <property name="baseline_accepted" value="0"/>
      <property name="baseline_expired" value="0"/>
    </properties>
    <testcase name="app-key-is-set" classname="safeguard.production"/>
    <testcase name="app-debug-false-in-production" classname="safeguard.production">
      <failure message="APP_DEBUG is enabled in production" type="critical">Recommendation: Set APP_DEBUG=false in production .env file</failure>
    </testcase>
    <testcase name="database-connection-encrypted" classname="safeguard.production">
      <system-out>[warning] Database connection not encrypted
Recommendation: Enable SSL for the database connection</system-out>
    </testcase>
  </testsuite>
</testsuites>
```

**Mapping:**
- Every rule is a `<testcase>` named after the rule id, with `classname="safeguard.<environment>"`
- Rules failing with an `error` or `critical` severity produce a `<failure>` whose `type` is the severity and whose body lists the rule details
- Warnings do not fail the suite: they are reported in `<system-out>` (and counted in the `warnings` property), matching the CLI behavior
- Passed rules are empty test cases
- Findings accepted in the [baseline](Baseline) are reported as `<skipped message="Accepted in baseline until ...: reason"/>` (counted in the `skipped` attribute and the `baseline_accepted` property) and do not fail the suite
- Findings whose baseline exception has expired stay `<failure>` (or `<system-out>` for warnings), with `Baseline exception expired on ...: reason` as the first line of the body; they are counted in the `baseline_expired` property

### Exit Codes

The `json`, `junit` and `html` formats exit with `1` when at least one rule failed with an `error` or `critical` severity, and `0` otherwise (warnings never fail). Findings accepted in the [baseline](Baseline) do not fail; findings whose exception has expired do. The report is always written before exiting, so keep CI artifacts with `when: always` (GitLab), `always()` (GitHub Actions) or `succeededOrFailed()` (Azure DevOps).

Unknown `--format` values fall back to the default CLI output.

## 🔧 Usage Examples

### Development Workflow

```bash
# Quick check during development
php artisan safeguard:check

# Detailed check with recommendations
php artisan safeguard:check --verbose
```

### CI/CD Integration

```bash
# GitHub Actions / GitLab CI
php artisan safeguard:check --ci --fail-on-error

# Generate JSON report for processing
php artisan safeguard:check --format=json > security-report.json

# JUnit format for test integration
php artisan safeguard:check --format=junit > security-results.xml
```

### Reporting

```bash
# Generate HTML report
php artisan safeguard:check --format=html > reports/security-report.html

# Generate multiple formats
php artisan safeguard:check --format=json > security.json
php artisan safeguard:check --format=html > security.html
php artisan safeguard:check --format=junit > security.xml
php artisan safeguard:check --ci > security.txt
```

## 📚 Related Documentation

- **[🚀 CI/CD Integration](CI-CD-Integration)** - Using formats in pipelines
- **[🔧 Commands](Commands)** - Complete command reference
- **[💡 Examples](Examples)** - Real-world usage examples

---

[🏠 Home](Home) | [🔧 Commands](Commands) | [🚀 CI/CD Integration](CI-CD-Integration) | [💡 Examples](Examples)
