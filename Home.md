# TeamControlium Nodejs Framework - @controlium/framework
ESM-only, Node.js >= 22.

Node.js tooling & integration agnostic test automation framework for driving by 
driver wrapped test-runner (e.g. `@controlium/cucumber`) being used for writing
tests. This package carries the technical load: starting/connecting to AUTs and
APIs (`API_AUTWrapper`), suite/test lifecycle (`LifecycleHooks`),
and settings resolution (`SettingsRegistry`) — see the pages below.

This results in Test Suites that are clear and easy for testers to use, without
giving up high test counts, high coverage, or test/results visibility.

Controlium rebuilds and expands on an existing Node.js test automation library built across
prior client engagements; a clean-room rewrite that uses the prior learnings and
experience only as proof of what's genuinely needed, not as a spec to copy.

Prior librarys already run across multiple browser-based & API-based products end-to-end,
covering the ground Controlium is rebuilding one clean layer at a time: API testing (this
package, done), browser/UI testing (planned), a page-object/component model, request
mocking, SQL-database and file-based test data, and integration with test management and
execution platforms — pushing results into tools like Zephyr against Jira test cases today,
with the same seam meant to extend to cloud execution grids and whatever platform a given
engagement already uses.

What that lineage delivers: sustainable test suites that scale to high test counts without
losing clarity, give the business real visibility into coverage and risk, and produce
reports a developer can use to find and fix a defect fast — not just a pass/fail count.


```sh
npm install @controlium/framework
```

## Pages

- [API_AUTWrapper](API_AUTWrapper) — start, connect to, and call AUTs/APIs under test.
- [LifecycleHooks](LifecycleHooks) — wire framework setup/teardown into a test runner.
- [SettingsRegistry](SettingsRegistry) — resolve configuration from env vars, npm config, or profiles.
