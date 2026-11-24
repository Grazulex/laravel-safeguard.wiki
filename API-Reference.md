# 🔌 API Reference

Laravel Safeguard provides a comprehensive PHP API for programmatic access to security checking functionality.

## 🏗️ Core Classes

### SafeguardManager

Main entry point for programmatic access.

```php
use YourOrg\LaravelSafeguard\SafeguardManager;

$safeguard = app(SafeguardManager::class);

// Run all checks
$results = $safeguard->check();

// Run specific rules
$results = $safeguard->check(['app-debug-false', 'app-key-set']);

// Run with options
$results = $safeguard->check([], [
    'format' => 'json',
    'environment' => 'production',
    'fail_on_error' => false,
]);
```

### RuleResult

Represents the result of a single rule check.

```php
use YourOrg\LaravelSafeguard\Results\RuleResult;

// Create successful result
$result = RuleResult::passed('Check completed successfully');

// Create failed result
$result = RuleResult::failed('Security issue detected', [
    'recommendations' => ['Fix this issue', 'Update configuration'],
    'severity' => 'critical',
]);

// Create warning result
$result = RuleResult::warning('Potential issue detected');

// Access result data
$result->isSuccessful(); // bool
$result->getMessage(); // string
$result->getSeverity(); // string
$result->getRecommendations(); // array
$result->getMetadata(); // array
```

### CheckResults

Collection of rule results with summary information.

```php
use YourOrg\LaravelSafeguard\Results\CheckResults;

$results = $safeguard->check();

// Summary information
$results->getTotalChecks(); // int
$results->getPassedCount(); // int
$results->getFailedCount(); // int
$results->getWarningCount(); // int
$results->hasFailures(); // bool
$results->isSuccessful(); // bool

// Access individual results
foreach ($results->getResults() as $ruleName => $result) {
    echo "{$ruleName}: {$result->getMessage()}\n";
}

// Filter results
$failedResults = $results->getFailedResults();
$warningResults = $results->getWarningResults();
$passedResults = $results->getPassedResults();

// Export formats
$json = $results->toJson();
$array = $results->toArray();
```

## 🎯 Rule Development API

### BaseRule

Abstract base class for all rules.

```php
use YourOrg\LaravelSafeguard\Rules\BaseRule;
use YourOrg\LaravelSafeguard\Results\RuleResult;

class CustomSecurityRule extends BaseRule
{
    public function name(): string
    {
        return 'custom-security-check';
    }
    
    public function description(): string
    {
        return 'Checks custom security configuration';
    }
    
    public function severity(): string
    {
        return 'high'; // 'low', 'medium', 'high', 'critical'
    }
    
    public function environments(): array
    {
        return ['production', 'staging'];
    }
    
    public function check(): RuleResult
    {
        if ($this->isSecure()) {
            return RuleResult::passed('Security check passed');
        }
        
        return RuleResult::failed('Security issue detected', [
            'recommendations' => $this->getRecommendations(),
            'metadata' => $this->collectMetadata(),
        ]);
    }
    
    protected function isSecure(): bool
    {
        // Your security logic here
        return true;
    }
    
    protected function getRecommendations(): array
    {
        return [
            'Update your configuration',
            'Review security settings',
        ];
    }
    
    protected function collectMetadata(): array
    {
        return [
            'checked_at' => now()->toISOString(),
            'environment' => app()->environment(),
        ];
    }
}
```

### RuleInterface

Interface that all rules must implement.

```php
interface RuleInterface
{
    public function name(): string;
    public function description(): string;
    public function severity(): string;
    public function environments(): array;
    public function check(): RuleResult;
}
```

## 🔧 Configuration API

### Programmatic Configuration

```php
use YourOrg\LaravelSafeguard\Configuration\SafeguardConfig;

// Create configuration instance
$config = new SafeguardConfig([
    'rules' => [
        'app-debug-false-in-production',
        'app-key-is-set',
    ],
    'environments' => ['production'],
    'output' => [
        'format' => 'json',
        'verbose' => true,
    ],
]);

// Use custom configuration
$results = $safeguard->checkWithConfig($config);

// Merge with existing configuration
$mergedConfig = $config->merge([
    'rules' => ['additional-rule'],
]);
```

### Environment-Specific Configuration

```php
$config = SafeguardConfig::forEnvironment('production', [
    'rules' => [
        'app-debug-false',
        'session-secure',
        'database-encrypted',
    ],
    'performance' => [
        'parallel_execution' => true,
    ],
]);
```

## 📊 Formatters API

### Built-in Formatters

The formatters behind `safeguard:check --format=json|junit|html|sarif` can be used directly. They take the collection returned by `SafeguardManager::runChecks()` (or `runChecksForEnvironment()`) and the environment name, and return a string.

```php
use Grazulex\LaravelSafeguard\Formatters\HtmlFormatter;
use Grazulex\LaravelSafeguard\Formatters\JsonFormatter;
use Grazulex\LaravelSafeguard\Formatters\JunitFormatter;
use Grazulex\LaravelSafeguard\Formatters\SarifFormatter;
use Grazulex\LaravelSafeguard\Services\SafeguardManager;

$results = app(SafeguardManager::class)->runChecks();
$environment = app()->environment();

// JSON format
$json = (new JsonFormatter())->format($results, $environment);

// HTML format (self-contained page, inline CSS, no JavaScript)
$html = (new HtmlFormatter())->format($results, $environment);

// JUnit XML format
$xml = (new JunitFormatter())->format($results, $environment);

file_put_contents(storage_path('logs/safeguard-junit.xml'), $xml);

// SARIF 2.1.0 format (GitHub code scanning)
$sarif = (new SarifFormatter())->format($results, $environment);
```

`AbstractFormatter::summarize($results)` returns the counters used by all formats:

```php
use Grazulex\LaravelSafeguard\Formatters\AbstractFormatter;

$summary = AbstractFormatter::summarize($results);
// ['total' => 10, 'passed' => 8, 'errors' => 1, 'warnings' => 1]
```

Findings accepted in the [baseline](Baseline) are counted neither in `errors` nor in `warnings` (so `total` can be greater than `passed + errors + warnings`). Baseline counters and helpers:

```php
AbstractFormatter::baselineSummary($results); // ['accepted' => 1, 'expired' => 0]
AbstractFormatter::isAccepted($check);        // failed finding accepted by the baseline
AbstractFormatter::isExpired($check);         // failed finding whose exception has expired
AbstractFormatter::baselineOf($check);        // ['status' => 'accepted'|'expired', 'reason' => ..., 'expires' => 'YYYY-MM-DD'] or null
```

### Baseline

`SafeguardManager::runChecks()` and `runChecksForEnvironment()` apply the [baseline of accepted findings](Baseline): a failed check covered by the baseline gets a `baseline` key (`status`, `reason`, `expires`). The baseline is loaded from the `safeguard.baseline` configuration on first use.

```php
use Grazulex\LaravelSafeguard\Baseline\Baseline;
use Grazulex\LaravelSafeguard\Baseline\InvalidBaselineException;
use Grazulex\LaravelSafeguard\Services\SafeguardManager;

$manager = app(SafeguardManager::class);

$manager->getBaseline();      // ?Baseline, loaded from the configuration
$manager->setBaseline(Baseline::fromFile('/path/to/baseline.json'));
$manager->setBaseline(null);  // disable the baseline
$manager->resetBaseline();    // reload from the configuration on next use

$baseline = Baseline::fromArray([
    ['rule' => 'csrf-enabled', 'reason' => 'Legacy webhook', 'expires' => '2026-12-31'],
]);
$baseline->entryFor('csrf-enabled')?->isExpired(); // false until the end of 2026-12-31
$annotated = $baseline->apply($results);
```

`Baseline::fromFile()`, `fromArray()` and `fromConfig()` throw `InvalidBaselineException` for an unreadable file, invalid JSON, a missing field, an invalid date or a duplicate rule.

### Custom Formatter

Implement `FormatterInterface` (or extend `AbstractFormatter` to reuse its helpers). Each item of the collection is an array with the keys `rule`, `description`, `severity` and `result` (a `SafeguardResult`), plus `baseline` for failed checks covered by the [baseline](Baseline).

```php
use Grazulex\LaravelSafeguard\Formatters\AbstractFormatter;
use Illuminate\Support\Collection;

class CustomFormatter extends AbstractFormatter
{
    public function format(Collection $results, string $environment): string
    {
        $output = "Custom Security Report ({$environment})\n";
        $output .= "======================\n\n";

        foreach ($results as $check) {
            $status = $check['result']->passed() ? 'PASS' : 'FAIL';
            $output .= "[{$status}] {$check['rule']}: {$check['result']->message()}\n";
        }

        return $output;
    }
}

$output = (new CustomFormatter())->format($results, app()->environment());
```

Custom formatters are not selectable through `--format`; use them from your own code or command.

## 🎣 Events API

### Available Events

```php
use YourOrg\LaravelSafeguard\Events\CheckStarted;
use YourOrg\LaravelSafeguard\Events\CheckCompleted;
use YourOrg\LaravelSafeguard\Events\RuleExecuted;

// Listen to events
Event::listen(CheckStarted::class, function (CheckStarted $event) {
    Log::info('Security check started', [
        'rules' => $event->rules,
        'environment' => $event->environment,
    ]);
});

Event::listen(RuleExecuted::class, function (RuleExecuted $event) {
    Log::info('Rule executed', [
        'rule' => $event->ruleName,
        'result' => $event->result->isSuccessful(),
        'duration' => $event->duration,
    ]);
});

Event::listen(CheckCompleted::class, function (CheckCompleted $event) {
    Log::info('Security check completed', [
        'total' => $event->results->getTotalChecks(),
        'failed' => $event->results->getFailedCount(),
        'duration' => $event->duration,
    ]);
});
```

### Custom Event Handling

```php
class SecurityNotificationHandler
{
    public function handle(CheckCompleted $event): void
    {
        if ($event->results->hasFailures()) {
            // Send notification
            Notification::route('slack', config('slack.security-channel'))
                ->notify(new SecurityFailureNotification($event->results));
        }
    }
}

// Register handler
Event::listen(CheckCompleted::class, [SecurityNotificationHandler::class, 'handle']);
```

## 🔌 Extensions API

### Rule Collections

```php
use YourOrg\LaravelSafeguard\Collections\RuleCollection;

class SecurityRuleCollection extends RuleCollection
{
    public function rules(): array
    {
        return [
            new AppDebugRule(),
            new AppKeyRule(),
            new DatabaseSecurityRule(),
            new SessionSecurityRule(),
        ];
    }
    
    public function name(): string
    {
        return 'security-essentials';
    }
    
    public function description(): string
    {
        return 'Essential security rules for Laravel applications';
    }
}

// Register collection
$safeguard->registerCollection(new SecurityRuleCollection());

// Use collection
$results = $safeguard->checkCollection('security-essentials');
```

### Rule Providers

```php
use YourOrg\LaravelSafeguard\Providers\RuleProvider;

class CustomRuleProvider extends RuleProvider
{
    public function rules(): array
    {
        return [
            'database-security' => DatabaseSecurityRule::class,
            'file-permissions' => FilePermissionsRule::class,
            'api-security' => ApiSecurityRule::class,
        ];
    }
    
    public function collections(): array
    {
        return [
            'web-security' => WebSecurityCollection::class,
            'api-security' => ApiSecurityCollection::class,
        ];
    }
}

// Register provider
$safeguard->registerProvider(new CustomRuleProvider());
```

## 🧪 Testing API

### Rule Testing

```php
use YourOrg\LaravelSafeguard\Testing\RuleTester;

class CustomRuleTest extends TestCase
{
    public function testCustomRule()
    {
        $tester = new RuleTester(new CustomSecurityRule());
        
        // Test passing scenario
        $this->mockSecureEnvironment();
        $result = $tester->run();
        $this->assertTrue($result->isSuccessful());
        
        // Test failing scenario
        $this->mockInsecureEnvironment();
        $result = $tester->run();
        $this->assertFalse($result->isSuccessful());
        $this->assertEquals('high', $result->getSeverity());
    }
    
    private function mockSecureEnvironment()
    {
        config(['app.debug' => false]);
        config(['app.key' => 'base64:' . base64_encode(random_bytes(32))]);
    }
    
    private function mockInsecureEnvironment()
    {
        config(['app.debug' => true]);
    }
}
```

### Safeguard Testing

```php
use YourOrg\LaravelSafeguard\Testing\SafeguardTester;

class SafeguardIntegrationTest extends TestCase
{
    public function testSecurityChecks()
    {
        $tester = new SafeguardTester();
        
        // Test specific rules
        $results = $tester->check(['app-debug-false', 'app-key-set']);
        
        $this->assertTrue($results->isSuccessful());
        $this->assertEquals(2, $results->getTotalChecks());
        $this->assertEquals(0, $results->getFailedCount());
        
        // Test with custom configuration
        $results = $tester->checkWithConfig([
            'rules' => ['custom-rule'],
            'environment' => 'testing',
        ]);
        
        $this->assertInstanceOf(CheckResults::class, $results);
    }
}
```

## 📚 Related Documentation

- **[🎨 Custom Rules](Custom-Rules)** - Creating custom security rules
- **[⚙️ Configuration](Configuration)** - Configuration options
- **[🔧 Commands](Commands)** - Command-line interface
- **[💡 Examples](Examples)** - Usage examples

---

[🏠 Home](Home) | [🎨 Custom Rules](Custom-Rules) | [⚙️ Configuration](Configuration) | [💡 Examples](Examples)
