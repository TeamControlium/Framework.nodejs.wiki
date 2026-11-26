```ts
import { SettingsRegistry } from '@controlium/framework';
```

A named catalogue of settings, each resolved from an environment variable, npm package
config, profile parameter, or default — in that order.

## Register a setting

```ts
SettingsRegistry.register<string>('My Setting', {
  processEnvName: 'MY_SETTING',
  npmPackageConfigName: 'mySetting',
  profileParameterName: '$.mySetting',
  defaultValue: 'default-value',
  cast: (raw, source) => String(raw),   // optional — parse/validate the raw resolved value
});
```

All fields optional except the key. Re-registering the same key overwrites its descriptor.

## Resolve it

```ts
const value = SettingsRegistry.resolve<string>('My Setting');

// per-call overrides — e.g. a different env var name for this one call site
const other = SettingsRegistry.resolve<string>('My Setting', { processEnvName: 'OTHER_ENV_VAR' });

SettingsRegistry.has('My Setting');  // true/false
```

Throws if `key` was never registered, or if `cast` throws on the resolved value.

## Settings `@controlium/framework` registers itself

| Key | Env var | npm config | Profile param | Default |
|---|---|---|---|---|
| `Log Level` | `TEST_LOG_LEVEL` | `testLogLevel` | `$.logLevel` | `'Framework Debug'` |
| `Log Max Lines` | `TEST_LOG_MAX_LINES` | `testLogMaxLines` | `$.logMaxLines` | `200` |
| `Default Step Timeout` | `TEST_STEP_TIMEOUT` | `testStepTimeout` | — | `30000` |

Resolve any of these the same way:

```ts
const level = SettingsRegistry.resolve<string>('Log Level');
```
