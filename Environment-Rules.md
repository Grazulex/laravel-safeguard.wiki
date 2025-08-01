# 🌍 Environment-Specific Rules

Laravel Safeguard allows you to configure different security rules for different environments. This ensures that your security checks are appropriate for each stage of your deployment pipeline, balancing security with development productivity.

## 🎯 Overview

Different environments have different security requirements:

- **🖥️ Local/Development**: Relaxed rules for developer productivity
- **🧪 Testing/Staging**: Moderate security to catch issues before production
- **🌐 Production**: Strict security rules for live applications
- **🔧 CI/CD**: Optimized rules for automated testing

## ⚙️ Configuration

Environment-specific rules are configured in `config/safeguard.php`:

```php
<?php

return [
    'environments' => [
        'local' => [
            'app-key-is-set',
            'storage-writable',
            'csrf-enabled',
        ],
        'testing' => [
            'app-key-is-set',
            'env-has-all-required-keys',
            'no-secrets-in-code',
        ],
        'staging' => [
            'app-debug-false-in-production',
            'app-key-is-set',
            'csrf-enabled',
            'database-connection-encrypted',
            'no-secrets-in-code',
        ],
        'production' => [
            'app-debug-false-in-production',
            'app-key-is-set',
            'env-file-permissions',
            'database-connection-encrypted',
            'database-credentials-not-default',
            'password-policy-compliance',
            'secure-cookies-in-production',
            'https-enforced-in-production',
            'encryption-key-rotation',
            'sensitive-data-encryption',
        ],
    ],
];
```

## 🏠 Environment Profiles

### 🖥️ Local Development

**Purpose**: Enable development while maintaining basic security

**Philosophy**: Don't block developers but ensure basic setup is correct

**Recommended Rules**:
```php
'local' => [
    // ✅ Essential for Laravel to function
    'app-key-is-set',
    'storage-writable',
    
    // ✅ Basic security (should work in development)
    'csrf-enabled',
    
    // ✅ Development helpers
    'env-has-all-required-keys',
],
```

**Typically Disabled**:
- `app-debug-false-in-production` - Debug mode is acceptable locally
- `https-enforced-in-production` - HTTPS not required for local development
- `secure-cookies-in-production` - Not needed for local development
- Most file permission checks

**Example Output**:
```bash
php artisan safeguard:check --env=local

🔐 Laravel Safeguard Security Check (Local)
═══════════════════════════════════════════

Environment: local

✅ APP_KEY is set
✅ Storage directories are writable
✅ CSRF protection enabled
✅ All required environment variables present

═══════════════════════════════════════════
🎯 All checks passed! (4 checks)
```

### 🧪 Testing/Staging Environment

**Purpose**: Test production-like security without blocking development

**Philosophy**: Catch production issues early while maintaining deployment flexibility

**Recommended Rules**:
```php
'staging' => [
    // 🚨 Critical production prep
    'app-debug-false-in-production',
    'app-key-is-set',
    
    // 🛡️ Security essentials
    'csrf-enabled',
    'no-secrets-in-code',
    
    // 🗄️ Database security
    'database-connection-encrypted',
    'database-credentials-not-default',
    
    // 📁 Basic file security
    'env-file-permissions',
],
```

**Characteristics**:
- Stricter than local but more forgiving than production
- Focus on critical security issues
- Can use warnings instead of failures for some rules
- Good environment for testing CI/CD integration

**Example Configuration**:
```php
'staging' => [
    'app-debug-false-in-production',
    'app-key-is-set',
    'csrf-enabled',
    'database-connection-encrypted',
    'no-secrets-in-code',
    'env-file-permissions',
],
```

### 🌐 Production Environment

**Purpose**: Maximum security for live applications

**Philosophy**: Zero tolerance for security issues in production

**Comprehensive Rules**:
```php
'production' => [
    // 🚨 Critical configuration
    'app-debug-false-in-production',
    'app-key-is-set',
    'env-has-all-required-keys',
    
    // 🛡️ Security hardening
    'csrf-enabled',
    'secure-cookies-in-production',
    'https-enforced-in-production',
    'no-secrets-in-code',
    
    // 🗄️ Database security
    'database-connection-encrypted',
    'database-credentials-not-default',
    'database-backup-security',
    
    // 🔑 Authentication security
    'password-policy-compliance',
    'session-security-settings',
    'two-factor-auth-enabled',
    
    // 📁 File system security
    'env-file-permissions',
    'sensitive-files-hidden',
    'storage-writable',
    
    // 🔒 Encryption security
    'encryption-key-rotation',
    'sensitive-data-encryption',
],
```

**Characteristics**:
- All critical security rules enabled
- Strict validation for all security aspects
- Should block deployment if any issues found
- Regular monitoring and auditing

### 🔧 CI/CD Environment

**Purpose**: Optimized rules for automated testing and deployment

**Philosophy**: Fast, reliable security validation for pipelines

**Optimized Rules**:
```php
'ci' => [
    // 🚨 Deployment blockers
    'app-debug-false-in-production',
    'app-key-is-set',
    'no-secrets-in-code',
    
    // ⚡ Fast checks only
    'env-has-all-required-keys',
    'csrf-enabled',
    
    // 🎯 Critical production prep
    'database-credentials-not-default',
],
```

**Performance Considerations**:
```php
// Optimize for CI/CD
'performance' => [
    'max_scan_files' => 5000,        // Reduce for speed
    'timeout_seconds' => 120,        // Shorter timeout
    'parallel_processing' => true,   // Enable parallelization
],

'scan_paths' => [
    'app/',
    'config/',
    // Exclude 'tests/', 'vendor/' for speed
],
```

## 🎛️ Usage Patterns

### Running Environment-Specific Checks

```bash
# Use rules specific to production environment
php artisan safeguard:check --env=production --env-rules

# Run all enabled rules with production context
php artisan safeguard:check --env=production

# Check multiple environments
php artisan safeguard:check --env=staging --env-rules
php artisan safeguard:check --env=production --env-rules
```

### Progressive Security Validation

```bash
#!/bin/bash
# Progressive security validation script

# Level 1: Local development checks
echo \"🖥️ Level 1: Local development checks\"
php artisan safeguard:check --env=local --env-rules --fail-on-error

# Level 2: Staging environment checks
echo \"🧪 Level 2: Staging environment checks\"
php artisan safeguard:check --env=staging --env-rules --fail-on-error

# Level 3: Production readiness checks
echo \"🌐 Level 3: Production readiness checks\"
php artisan safeguard:check --env=production --env-rules --fail-on-error

echo \"✅ All security levels passed!\"
```

### Environment Detection

Laravel Safeguard automatically detects your current environment, but you can override it:

```bash
# Auto-detect environment (uses APP_ENV)
php artisan safeguard:check

# Override environment
php artisan safeguard:check --env=production

# Use environment-specific rules only
php artisan safeguard:check --env=production --env-rules
```

## 🏗️ Advanced Environment Configuration

### Custom Environments

Define rules for custom environments:

```php
'environments' => [
    'development' => [
        'app-key-is-set',
        'storage-writable',
    ],
    'testing' => [
        'app-key-is-set',
        'env-has-all-required-keys',
        'no-secrets-in-code',
    ],
    'preview' => [
        'app-debug-false-in-production',
        'app-key-is-set',
        'csrf-enabled',
    ],
    'staging' => [
        'app-debug-false-in-production',
        'app-key-is-set',
        'csrf-enabled',
        'database-connection-encrypted',
    ],
    'production' => [
        // ... all production rules
    ],
    'demo' => [
        'app-key-is-set',
        'csrf-enabled',
        'no-secrets-in-code',
    ],
],
```

### Inheritance Patterns

Create rule inheritance for similar environments:

```php
// Define base rule sets
$baseRules = [
    'app-key-is-set',
    'csrf-enabled',
];

$productionLikeRules = array_merge($baseRules, [
    'app-debug-false-in-production',
    'database-connection-encrypted',
    'no-secrets-in-code',
]);

return [
    'environments' => [
        'local' => $baseRules,
        'staging' => $productionLikeRules,
        'production' => array_merge($productionLikeRules, [
            'env-file-permissions',
            'secure-cookies-in-production',
            'https-enforced-in-production',
            'password-policy-compliance',
        ]),
    ],
];
```

### Conditional Environment Rules

Apply rules based on conditions:

```php
'environments' => [
    'production' => array_filter([
        'app-debug-false-in-production',
        'app-key-is-set',
        'csrf-enabled',
        
        // Only enable if feature is configured
        config('app.ssl_enabled') ? 'https-enforced-in-production' : null,
        config('auth.two_factor') ? 'two-factor-auth-enabled' : null,
        
        // Always include these
        'database-connection-encrypted',
        'no-secrets-in-code',
    ]),
],
```

## 📊 Environment Comparison

| Rule | Local | Staging | Production | Reason |
|------|-------|---------|------------|---------|
| `app-key-is-set` | ✅ | ✅ | ✅ | Essential for all environments |
| `app-debug-false-in-production` | ❌ | ✅ | ✅ | Debug OK locally, not in live environments |
| `csrf-enabled` | ✅ | ✅ | ✅ | Security essential everywhere |
| `https-enforced-in-production` | ❌ | ⚠️ | ✅ | Not needed locally, critical in production |
| `secure-cookies-in-production` | ❌ | ⚠️ | ✅ | Only relevant with HTTPS |
| `database-connection-encrypted` | ❌ | ✅ | ✅ | Performance impact locally acceptable |
| `env-file-permissions` | ❌ | ✅ | ✅ | File permissions matter in server environments |
| `two-factor-auth-enabled` | ❌ | ❌ | ⚠️ | Optional but recommended for production |

Legend:
- ✅ Required
- ⚠️ Recommended
- ❌ Not needed

## 🎯 Best Practices

### 1. **Start Strict, Relax as Needed**
```php
// Start with production rules for all environments
'environments' => [
    'local' => array_diff($productionRules, [
        'app-debug-false-in-production',
        'https-enforced-in-production',
    ]),
    'production' => $productionRules,
],
```

### 2. **Use Progressive Validation**
```bash
# In CI/CD pipeline
php artisan safeguard:check --env=staging --env-rules --fail-on-error
php artisan safeguard:check --env=production --env-rules --fail-on-error
```

### 3. **Document Environment Differences**
```php
// config/safeguard.php
return [
    'environments' => [
        // Local: Developer-friendly rules
        'local' => [
            'app-key-is-set',        // Essential for Laravel
            'storage-writable',      // Required for functionality
        ],
        
        // Production: Maximum security
        'production' => [
            'app-debug-false-in-production', // Security: No debug info
            'https-enforced-in-production',  // Security: Encrypted traffic
            // ... all security rules
        ],
    ],
];
```

### 4. **Test Environment Configurations**
```bash
# Test all environments work
php artisan safeguard:list --environment=local
php artisan safeguard:list --environment=staging
php artisan safeguard:list --environment=production

# Validate configurations
php artisan safeguard:config validate
```

### 5. **Monitor Environment Drift**
```bash
# Regular environment audits
php artisan safeguard:check --env=staging --format=json > staging-audit.json
php artisan safeguard:check --env=production --format=json > production-audit.json

# Compare environments
diff staging-audit.json production-audit.json
```

## 📚 Related Documentation

- **[⚙️ Configuration Guide](Configuration)** - Complete configuration options
- **[📝 Rules Reference](Rules-Reference)** - All available security rules
- **[🚀 CI/CD Integration](CI-CD-Integration)** - Environment-specific CI/CD setup
- **[💡 Examples Collection](Examples)** - Real-world environment configurations

---

**Next Step**: [📊 Learn about output formats](Output-Formats)

[🏠 Home](Home) | [⚙️ Configuration](Configuration) | [📝 Rules Reference](Rules-Reference) | [🚀 CI/CD Integration](CI-CD-Integration)
