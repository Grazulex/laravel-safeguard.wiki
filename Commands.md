# 🔧 Commands Reference

Laravel Safeguard provides several artisan commands for running security checks, managing rules, and generating reports. This comprehensive guide covers all available commands and their options.

## 🔐 `safeguard:check`

Run security checks on your Laravel application.

### Syntax
```bash
php artisan safeguard:check [options]
```

### Options

| Option | Description | Example | Default |
|--------|-------------|---------|---------|
| `--env=ENVIRONMENT` | Specify environment to check | `--env=production` | Current environment |
| `--format=FORMAT` | Output format (cli, json, html, junit, sarif) | `--format=json` | `cli` |
| `--fail-on-error` | Exit with error code if rules fail | `--fail-on-error` | `false` |
| `--ci` | CI-friendly output (no colors) | `--ci` | `false` |
| `--env-rules` | Use environment-specific rules only | `--env-rules` | `false` |
| `--baseline=PATH` | Use this [baseline file](Baseline) of accepted findings | `--baseline=ci/safeguard-baseline.json` | `safeguard.baseline.path` |
| `--no-baseline` | Ignore the [baseline](Baseline): every finding counts | `--no-baseline` | `false` |
| `--severity=LEVEL` | Run only rules with specific severity | `--severity=critical` | All severities |
| `--rules=RULES` | Run only specific rules | `--rules=app-key-is-set,csrf-enabled` | All enabled rules |
| `--verbose` | Show detailed output | `--verbose` | `false` |
| `--quiet` | Suppress output (except errors) | `--quiet` | `false` |

### Examples

```bash
# 🔍 Basic security check
php artisan safeguard:check

# 🌍 Check specific environment
php artisan safeguard:check --env=production

# 🎯 Use only environment-specific rules
php artisan safeguard:check --env=production --env-rules

# 📊 Get JSON output for automation
php artisan safeguard:check --format=json

# 🧪 JUnit XML report for GitLab, Jenkins, Azure DevOps...
php artisan safeguard:check --format=junit > security-results.xml

# 🛡️ SARIF 2.1.0 report for GitHub code scanning
php artisan safeguard:check --format=sarif > safeguard.sarif

# 🌐 Standalone HTML report
php artisan safeguard:check --format=html > security-report.html

# 🚀 CI/CD usage (no colors, fail on error)
php artisan safeguard:check --ci --fail-on-error

# 📎 Use a specific baseline of accepted findings, or ignore it
php artisan safeguard:check --ci --baseline=ci/safeguard-baseline.json
php artisan safeguard:check --ci --no-baseline

# 🚨 Check only critical issues
php artisan safeguard:check --severity=critical --fail-on-error

# 🎯 Run specific rules only
php artisan safeguard:check --rules=app-key-is-set,csrf-enabled

# 📝 Detailed output with recommendations
php artisan safeguard:check --verbose

# 🔇 Silent mode (errors only)
php artisan safeguard:check --quiet --fail-on-error
```

### Exit Codes

- `0`: All checks passed successfully
- `1`: One or more checks failed with an `error` or `critical` severity. With the default `cli` format this only happens with `--fail-on-error` or `--ci`; the `json`, `junit`, `html` and `sarif` formats always return `1` in that case. Warnings never change the exit code. Findings accepted in the [baseline](Baseline) do not count; findings whose baseline exception has expired count again. An invalid baseline file (or a missing file given with `--baseline`) also returns `1`.
- `2`: Configuration error or invalid arguments

### Sample Output

**CLI Format (default):**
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

**JSON Format:**
```json
{
  \"status\": \"failed\",
  \"environment\": \"production\",
  \"timestamp\": \"2025-01-01T10:00:00Z\",
  \"checks\": [
    {
      \"rule\": \"app-key-is-set\",
      \"status\": \"passed\",
      \"severity\": \"critical\",
      \"message\": \"APP_KEY is properly set\"
    },
    {
      \"rule\": \"app-debug-false-in-production\",
      \"status\": \"failed\",
      \"severity\": \"critical\",
      \"message\": \"APP_DEBUG is enabled in production\",
      \"recommendations\": [\"Set APP_DEBUG=false in production .env file\"]
    }
  ],
  \"summary\": {
    \"total\": 10,
    \"passed\": 8,
    \"failed\": 1,
    \"warnings\": 1
  }
}
```

## 📋 `safeguard:list`

Display all available security rules and their current status.

### Syntax
```bash
php artisan safeguard:list [options]
```

### Options

| Option | Description | Example | Default |
|--------|-------------|---------|---------|
| `--enabled` | Show only enabled rules | `--enabled` | Show all |
| `--disabled` | Show only disabled rules | `--disabled` | Show all |
| `--environment=ENV` | Show rules for specific environment | `--environment=production` | All environments |
| `--severity=LEVEL` | Show rules with specific severity | `--severity=critical` | All severities |
| `--format=FORMAT` | Output format (table, json, csv) | `--format=json` | `table` |
| `--filter=PATTERN` | Filter rules by name pattern | `--filter=database` | No filter |

### Examples

```bash
# 📋 List all rules
php artisan safeguard:list

# ✅ List only enabled rules
php artisan safeguard:list --enabled

# ❌ List only disabled rules
php artisan safeguard:list --disabled

# 🌍 List rules for specific environment
php artisan safeguard:list --environment=production

# 🚨 List critical rules only
php artisan safeguard:list --severity=critical

# 📊 JSON output for automation
php artisan safeguard:list --format=json

# 🔍 Filter rules by pattern
php artisan safeguard:list --filter=database

# 📁 CSV export
php artisan safeguard:list --format=csv > rules-export.csv
```

### Sample Output

```
┌──────────────────────────────────┬─────────┬─────────────┬─────────────────────────────────────────┐
│ Rule ID                          │ Status  │ Severity    │ Description                             │
├──────────────────────────────────┼─────────┼─────────────┼─────────────────────────────────────────┤
│ app-key-is-set                   │ ✅ On   │ critical    │ Verifies that Laravel application...   │
│ app-debug-false-in-production    │ ✅ On   │ critical    │ Ensures APP_DEBUG is false in...       │
│ csrf-enabled                     │ ✅ On   │ critical    │ Ensures CSRF protection is enabled     │
│ no-secrets-in-code               │ ✅ On   │ critical    │ Detects hardcoded secrets in...        │
│ database-connection-encrypted    │ ✅ On   │ critical    │ Verifies database connections...        │
│ password-policy-compliance       │ ✅ On   │ critical    │ Verifies password policy meets...      │
│ two-factor-auth-enabled          │ ❌ Off  │ warning     │ Validates two-factor auth config...     │
└──────────────────────────────────┴─────────┴─────────────┴─────────────────────────────────────────┘

📊 Summary: 6 enabled, 1 disabled (7 total rules)
```

## 🧪 `safeguard:test-rule`

Test individual security rules in isolation.

### Syntax
```bash
php artisan safeguard:test-rule <rule-id> [options]
```

### Arguments

| Argument | Description | Required |
|----------|-------------|----------|
| `rule-id` | The ID of the rule to test | Yes |

### Options

| Option | Description | Example | Default |
|--------|-------------|---------|---------|
| `--env=ENVIRONMENT` | Environment context for testing | `--env=production` | Current environment |
| `--verbose` | Show detailed test output | `--verbose` | `false` |
| `--format=FORMAT` | Output format (cli, json) | `--format=json` | `cli` |

### Examples

```bash
# 🧪 Test a specific rule
php artisan safeguard:test-rule app-debug-false-in-production

# 🌍 Test rule in specific environment context
php artisan safeguard:test-rule database-connection-encrypted --env=production

# 📝 Detailed test output
php artisan safeguard:test-rule no-secrets-in-code --verbose

# 📊 JSON output for automation
php artisan safeguard:test-rule csrf-enabled --format=json
```

### Sample Output

```
🧪 Testing Rule: app-debug-false-in-production
═══════════════════════════════════════════════

Environment: production
Severity: critical

✅ Rule passed: APP_DEBUG is properly disabled in production

Execution time: 15ms
Memory usage: 2.1MB
```

## 🏗️ `safeguard:make-rule`

Generate a new custom security rule.

### Syntax
```bash
php artisan safeguard:make-rule <name> [options]
```

### Arguments

| Argument | Description | Required |
|----------|-------------|----------|
| `name` | Name of the rule class | Yes |

### Options

| Option | Description | Example | Default |
|--------|-------------|---------|---------|
| `--path=PATH` | Custom path for the rule | `--path=app/Security/Rules` | `app/SafeguardRules` |
| `--namespace=NAMESPACE` | Custom namespace | `--namespace=App\\Security\\Rules` | `App\\SafeguardRules` |
| `--severity=LEVEL` | Default severity level | `--severity=critical` | `error` |
| `--template=TYPE` | Rule template type | `--template=database` | `basic` |

### Examples

```bash
# 🏗️ Create a basic custom rule
php artisan safeguard:make-rule CustomSecurityRule

# 📁 Create rule with custom path and namespace
php artisan safeguard:make-rule ApiSecurityRule \\
  --path=app/Security/Rules \\
  --namespace=App\\Security\\Rules

# 🚨 Create critical rule with template
php artisan safeguard:make-rule DatabaseSecurityRule \\
  --severity=critical \\
  --template=database
```

### Sample Output

```
🏗️ Creating custom security rule...

✅ Rule created successfully!

File: app/SafeguardRules/CustomSecurityRule.php
Namespace: App\\SafeguardRules

Next steps:
1. Implement the check() method
2. Add the rule to your config/safeguard.php
3. Test your rule with: php artisan safeguard:test-rule custom-security-rule
```

## 📊 `safeguard:report`

Generate comprehensive security reports.

### Syntax
```bash
php artisan safeguard:report [options]
```

### Options

| Option | Description | Example | Default |
|--------|-------------|---------|---------|
| `--format=FORMAT` | Report format (html, pdf, json, csv) | `--format=html` | `html` |
| `--output=FILE` | Output file path | `--output=reports/security.html` | Auto-generated |
| `--env=ENVIRONMENT` | Environment to report on | `--env=production` | All environments |
| `--template=TEMPLATE` | Report template | `--template=executive` | `detailed` |
| `--include-passed` | Include passed checks in report | `--include-passed` | `false` |
| `--email=EMAIL` | Email report to address | `--email=team@company.com` | No email |

### Examples

```bash
# 📊 Generate HTML report
php artisan safeguard:report --format=html

# 📧 Generate and email PDF report
php artisan safeguard:report --format=pdf --email=security@company.com

# 🌍 Production environment report
php artisan safeguard:report --env=production --output=prod-security-report.html

# 📈 Executive summary report
php artisan safeguard:report --template=executive --format=pdf

# 📋 Complete CSV export
php artisan safeguard:report --format=csv --include-passed --output=complete-audit.csv
```

## 🔄 `safeguard:cache`

Manage security rule caching for improved performance.

### Syntax
```bash
php artisan safeguard:cache [action] [options]
```

### Actions

| Action | Description | Example |
|--------|-------------|---------|
| `clear` | Clear security rule cache | `php artisan safeguard:cache clear` |
| `rebuild` | Rebuild security rule cache | `php artisan safeguard:cache rebuild` |
| `status` | Show cache status | `php artisan safeguard:cache status` |

### Examples

```bash
# 🗑️ Clear cache
php artisan safeguard:cache clear

# 🔄 Rebuild cache
php artisan safeguard:cache rebuild

# 📊 Check cache status
php artisan safeguard:cache status
```

## 📋 `safeguard:config`

Manage Safeguard configuration.

### Syntax
```bash
php artisan safeguard:config [action] [options]
```

### Actions

| Action | Description | Example |
|--------|-------------|---------|
| `show` | Display current configuration | `php artisan safeguard:config show` |
| `validate` | Validate configuration file | `php artisan safeguard:config validate` |
| `export` | Export configuration | `php artisan safeguard:config export` |

### Options

| Option | Description | Example | Default |
|--------|-------------|---------|---------|
| `--format=FORMAT` | Output format (json, yaml, php) | `--format=json` | `json` |
| `--output=FILE` | Output file path | `--output=config-export.json` | STDOUT |

### Examples

```bash
# 📋 Show current configuration
php artisan safeguard:config show

# ✅ Validate configuration
php artisan safeguard:config validate

# 📁 Export configuration as JSON
php artisan safeguard:config export --format=json --output=safeguard-config.json
```

## 🔍 Advanced Usage Patterns

### Batch Operations

```bash
# Run multiple commands in sequence
php artisan safeguard:check --env=staging --fail-on-error && \\
php artisan safeguard:check --env=production --fail-on-error && \\
php artisan safeguard:report --format=html --output=weekly-report.html
```

### Conditional Execution

```bash
# Only generate report if checks pass
php artisan safeguard:check --quiet --fail-on-error && \\
php artisan safeguard:report --format=pdf --email=team@company.com
```

### Scripted Automation

```bash
#!/bin/bash
# scripts/comprehensive-security-audit.sh

echo \"🔐 Starting comprehensive security audit...\"

# Test individual critical rules first
for rule in \"app-key-is-set\" \"app-debug-false-in-production\" \"csrf-enabled\"; do
    php artisan safeguard:test-rule $rule --env=production
    if [ $? -ne 0 ]; then
        echo \"❌ Critical rule $rule failed\"
        exit 1
    fi
done

# Run full security check
php artisan safeguard:check --env=production --fail-on-error

# Generate reports
php artisan safeguard:report --env=production --format=html --output=security-report.html
php artisan safeguard:report --env=production --format=json --output=security-data.json

echo \"✅ Security audit completed successfully\"
```

## 🐛 Debugging Commands

### Verbose Output

Add `--verbose` to any command for detailed debugging information:

```bash
php artisan safeguard:check --verbose
php artisan safeguard:test-rule app-key-is-set --verbose
```

### Debug Mode

Enable Laravel's debug mode for additional debugging:

```bash
APP_DEBUG=true php artisan safeguard:check --verbose
```

### Configuration Debugging

```bash
# Check if configuration is valid
php artisan safeguard:config validate

# Show current configuration
php artisan safeguard:config show

# List all available rules
php artisan safeguard:list --format=json
```

## 🎯 Best Practices

### 1. **CI/CD Integration**
```bash
# Use appropriate flags for automation
php artisan safeguard:check --ci --fail-on-error --format=json
```

### 2. **Environment-Specific Checks**
```bash
# Use environment-specific rules for accurate results
php artisan safeguard:check --env=production --env-rules
```

### 3. **Progressive Security**
```bash
# Start with critical issues, then expand
php artisan safeguard:check --severity=critical --fail-on-error
```

### 4. **Regular Reporting**
```bash
# Schedule regular comprehensive reports
php artisan safeguard:report --format=html --email=security@company.com
```

### 5. **Performance Optimization**
```bash
# Use caching for better performance
php artisan safeguard:cache rebuild
```

## 📚 Related Documentation

- **[⚡ Quick Start](Quick-Start)** - Get started with basic commands
- **[⚙️ Configuration](Configuration)** - Configure command behavior
- **[🚀 CI/CD Integration](CI-CD-Integration)** - Use commands in pipelines
- **[📊 Output Formats](Output-Formats)** - Understand different output formats
- **[🆘 Troubleshooting](Troubleshooting)** - Solve command-related issues

---

**Next Step**: [📊 Learn about output formats](Output-Formats)

[🏠 Home](Home) | [⚡ Quick Start](Quick-Start) | [⚙️ Configuration](Configuration) | [📊 Output Formats](Output-Formats)
