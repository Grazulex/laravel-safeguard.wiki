# 📦 Installation Guide

Laravel Safeguard is a powerful security auditing package for Laravel applications. Follow this guide to get it installed and configured in your project.

## 🔧 Requirements

- **PHP**: 8.3 or higher
- **Laravel**: 12.19 or higher

## 📥 Installation via Composer

Install Laravel Safeguard using Composer:

```bash
composer require --dev grazulex/laravel-safeguard
```

> **💡 Note**: We recommend installing this as a development dependency since it's primarily used for auditing and CI/CD processes.

## ⚙️ Publishing Configuration

Publish the configuration file to customize the security rules:

```bash
php artisan vendor:publish --tag=safeguard-config
```

This will create a `config/safeguard.php` file in your Laravel application with all available security rules.

## ✅ Verification

Verify the installation by running:

```bash
php artisan safeguard:list
```

This should display all available security rules like:

```
🛡️ Available Security Rules:
───────────────────────────────────────

Environment & Configuration:
✓ app-debug-false-in-production
✓ env-has-all-required-keys
✓ app-key-is-set
✓ no-secrets-in-code

Security Rules:
✓ csrf-enabled
✓ composer-package-security
...
```

## 🚀 Basic Usage

Run your first security check:

```bash
php artisan safeguard:check
```

## 📚 Next Steps

Now that you have Laravel Safeguard installed, here's what to do next:

- **[⚡ Quick Start Guide](Quick-Start)** - Run your first security check
- **[⚙️ Configuration Guide](Configuration)** - Configure your security rules
- **[📝 Rules Reference](Rules-Reference)** - Learn about available security rules
- **[🚀 CI/CD Integration](CI-CD-Integration)** - Set up automated security checks

## 🏗️ Installation in Different Environments

### Laravel 12.x Projects
```bash
composer require --dev grazulex/laravel-safeguard
php artisan vendor:publish --tag=safeguard-config
```

### Existing Projects with Custom Setup
For projects with complex setups, you may need additional configuration:

```bash
# Install the package
composer require --dev grazulex/laravel-safeguard

# Publish configuration
php artisan vendor:publish --tag=safeguard-config

# Clear caches to ensure proper loading
php artisan config:clear
php artisan cache:clear
```

### Framework-Agnostic Usage
While primarily designed for Laravel, you can use the core security rules in any PHP project:

```bash
composer require grazulex/laravel-safeguard
```

Then manually configure the rules and services as needed.

## 🆘 Troubleshooting Installation

### Composer Issues
If you encounter Composer issues:

```bash
# Clear Composer cache
composer clear-cache

# Update Composer
composer self-update

# Install with verbose output
composer require --dev grazulex/laravel-safeguard -vvv
```

### Laravel Auto-Discovery
Laravel Safeguard uses package auto-discovery. If you need to manually register the service provider:

```php
// config/app.php
'providers' => [
    // ...
    Grazulex\LaravelSafeguard\LaravelSafeguardServiceProvider::class,
],
```

### Permission Issues
Ensure your storage directories are writable:

```bash
chmod -R 755 storage/
chmod -R 755 bootstrap/cache/
```

### Configuration Cache Issues
If you're having issues with configuration caching:

```bash
php artisan config:clear
php artisan config:cache
```

## 🔄 Updating Laravel Safeguard

To update to the latest version:

```bash
composer update grazulex/laravel-safeguard
```

After updating, republish the configuration if there are new options:

```bash
php artisan vendor:publish --tag=safeguard-config --force
```

## 📋 Installation Checklist

- [ ] PHP 8.3+ installed
- [ ] Laravel 12.19+ project
- [ ] Package installed via Composer
- [ ] Configuration published
- [ ] Installation verified with `safeguard:list`
- [ ] First security check run successfully

## 🤝 Need Help?

If you encounter any issues during installation:

- Check the **[🆘 Troubleshooting](Troubleshooting)** guide
- Review the **[❓ FAQ](FAQ)** for common questions
- Open an issue on the GitHub repository

---

**Next Step**: [⚡ Run your first security check with our Quick Start Guide](Quick-Start)

[🏠 Home](Home) | [⚡ Quick Start](Quick-Start) | [⚙️ Configuration](Configuration) | [📝 Rules Reference](Rules-Reference)
