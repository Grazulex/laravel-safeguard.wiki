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
  "timestamp": "2025-01-01T10:00:00Z",
  "checks": [
    {
      "rule": "app-key-is-set",
      "status": "passed",
      "severity": "critical",
      "message": "APP_KEY is properly set"
    },
    {
      "rule": "app-debug-false-in-production",
      "status": "failed",
      "severity": "critical",
      "message": "APP_DEBUG is enabled in production",
      "recommendations": ["Set APP_DEBUG=false in production .env file"]
    }
  ],
  "summary": {
    "total": 10,
    "passed": 8,
    "failed": 1,
    "warnings": 1
  }
}
```

### CI Format

Clean format without colors, optimized for CI/CD environments.

```bash
php artisan safeguard:check --format=ci
```

**Example Output:**
```
Laravel Safeguard Security Check
Environment: production

[PASS] APP_KEY is set
[PASS] CSRF protection enabled
[FAIL] APP_DEBUG is enabled in production
[WARN] Database connection not encrypted

2 issues found, 2 checks passed
```

### HTML Format

Rich HTML format for reports and documentation.

```bash
php artisan safeguard:check --format=html > security-report.html
```

**Features:**
- Interactive report with collapsible sections
- Color-coded results
- Detailed recommendations
- Summary statistics
- Responsive design

### JUnit XML Format

Compatible with test reporting systems.

```bash
php artisan safeguard:check --format=junit > security-results.xml
```

**Example Output:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<testsuites name="Laravel Safeguard Security Check" tests="4" failures="1" time="0.5">
  <testsuite name="Security Rules" tests="4" failures="1" time="0.5">
    <testcase name="app-key-is-set" classname="Security" time="0.1"/>
    <testcase name="app-debug-false-in-production" classname="Security" time="0.1">
      <failure message="APP_DEBUG is enabled in production"/>
    </testcase>
  </testsuite>
</testsuites>
```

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
php artisan safeguard:check --format=ci --fail-on-error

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
php artisan safeguard:check --format=ci > security.txt
```

## 📚 Related Documentation

- **[🚀 CI/CD Integration](CI-CD-Integration)** - Using formats in pipelines
- **[🔧 Commands](Commands)** - Complete command reference
- **[💡 Examples](Examples)** - Real-world usage examples

---

[🏠 Home](Home) | [🔧 Commands](Commands) | [🚀 CI/CD Integration](CI-CD-Integration) | [💡 Examples](Examples)
