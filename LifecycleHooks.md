```ts
import { LifecycleHooks } from '@controlium/framework';
```

Four static methods a test-runner driver calls from its own native hooks.

| Method | Call from | Signature |
|---|---|---|
| `beforeSuite` | once, before any test runs | `(): void` |
| `beforeTest` | before each test | `(): Promise<void>` |
| `afterTest` | after each test | `(): Promise<void>` |
| `afterSuite` | once, after every test has run | `(): void` |

## Wiring into a runner

```ts
cucumber.BeforeAll(LifecycleHooks.beforeSuite);

cucumber.Before(async function (this: IWorld) {
  Settings.setContext({ sourceName: 'World', parameters: this.parameters });
  await LifecycleHooks.beforeTest();
});

cucumber.After(LifecycleHooks.afterTest);

cucumber.AfterAll(LifecycleHooks.afterSuite);
```

Call `Settings.setContext(...)` (from `@controlium/utils`) before `beforeTest()` —
`beforeTest()` resolves settings (`Log Level`, `Log Max Lines`) against whatever context is
bound at that point.

`@controlium/cucumber`'s `wireCucumberHooks` does this wiring for Cucumber-JS directly:

```ts
import * as Cucumber from '@cucumber/cucumber';
import { wireCucumberHooks } from '@controlium/cucumber';

wireCucumberHooks(Cucumber);
```

## What each method does

- **`beforeTest`** — resolves and applies `Logger.loggingLevel`/`Logger.maxLines` from
  settings; checks the previous test closed every AUT/API and freed every port it opened.
- **`afterTest`** — clears `Settings` context, resets `Detokeniser`, closes and deregisters
  every AUT/API (`API_AUTWrapper.closeAllAUTsAndAPIs()`), clears any staged one-shot
  header/query-param override, clears `Logger`'s output callback.
- **`beforeSuite`** / **`afterSuite`** — log a suite start/end marker.

## Step timeout (Cucumber-JS)

```ts
import { wireCucumberStepTimeout } from '@controlium/cucumber';

wireCucumberStepTimeout(Cucumber);
```

Resolves `SettingsRegistry`'s `Default Step Timeout` setting (env var
`CUCUMBER_STEP_TIMEOUT`, npm config `testStepTimeout`, default `30000`) and applies it via
`cucumber.setDefaultTimeout`. See [SettingsRegistry](SettingsRegistry).
