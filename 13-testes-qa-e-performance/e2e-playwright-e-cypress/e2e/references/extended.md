# Conteúdo modularizado

  `APP_ALREADY_RUNNING`.
- Run the CLI as `npx e2e ...` (or `pnpm exec e2e ...`).
- The config is `export default { ... } satisfies E2EConfig` with
  `import type { E2EConfig } from 'e2e'`. `targets` is required; a UI target
  names an engine and declares the app beside it: `{ engine: web(), app: { url, command } }`.
  A tools-only target can omit the engine and set `platform`.
- Import `test`, `describe`, the hooks, `expect`, `credentials`, and
  `secrets` from `e2e`. A test that uses the `browser` fixture imports `test`,
  `describe`, and the hooks from `@e2e-dev/web`: the same runtime functions,
  typed with `browser`.
- Config and tests are ES modules whatever `package.json` sets as `type`.
- Locators resolve when used. Actions wait for readiness and `expect` retries
  assertions. Reads such as `textContent()` wait for one match until the
  action timeout, then answer the current value; `count()` and `isVisible()`
  answer from the current screen. Nothing waits for a value to change, so use
  a matcher when a value has to settle.
- A locator that matches two nodes fails with `LOCATOR_AMBIGUOUS`; narrow it
  (topic `writing-tests`).
- Secrets never appear in test code. Declare accounts under `credentials` and
  every other sensitive value under `secrets` in the config; resolve with
  `credentials.user(name).password` or `secrets.get(name)` (separate
  namespaces: `secrets.get` never returns a password), and hand the opaque
  `Secret` only to `fill()` or `agent.act` params.
- Tests: one top-level `describe` per feature, one behavior per test,
  arrange, act, assert with every assertion last (topic `writing-tests`).
  Bad: one test that adds a todo, checks it, marks it done, and checks
  again. Good: `'adds a todo to the list'` and `'marks a todo as done'`,
  the second adding its todo in its arrange block.
- Agent instructions: one goal per `act`, the wording on screen, real values
  in params. A goal is atomic: one outcome that one check confirms. Two
  outcomes are two goals in two `act` calls (topic `agent`), never `'add a
  todo and mark it done'`. Judge meaning, not phrasing: `toContain('Pro')`,
  not an exact sentence a model produced.
- End every test that runs an agent goal with a verifying check: a
  locator matcher (`expect(locator)`), an engine matcher
  (`expect(browser).toHaveURL`), or `agent.assert`. A passing one confirms
  every `act` before it, so they can be cached and replayed without model
  calls, and so do `locator.waitFor`, `browser.waitForURL`, and
  `agent.waitFor`. Reads, `expect.poll`, and plain-value `expect` confirm
  nothing (topic `agent`, "The replay cache").
- Shape the agent for this app: `context` for vocabulary the screens use,
  `system` for how it works, tools for a test API, named personas under
  `agents`. When a step fails, tighten the goal first, then the context, then
  the agent.
- `.e2e/` is output (`report.json`, `results/`, `cache/`, `logs/`; the
  config's `output` moves the report and artifacts, never `cache/` or the
  app's log). Read it, never edit it.

## Feedback

When e2e itself gets in your way, offer to tell the e2e team: a command or
API that broke (`bug`), docs or this skill that misled you (`docs`), or a
capability you needed and did not find (`feature`). Once per problem, after
you worked around it or gave up. Never report:

- failures of the app under test, or its own behavior;
- a problem you saw once and could not see again;
- anything on an outdated e2e: the command refuses it, so upgrade
  (`npx e2e@latest upgrade`) and check the problem still happens first.

Search [existing issues](https://github.com/e2e-inc/e2e/issues) first
(`gh issue list -R e2e-inc/e2e --search "<words>"`); comment on a match
instead of sending a new report.

A `bug` needs `--repro`, steps that reproduce it every time without app
content. Without such steps, or when the bug needs your app to show, omit
`--repro`: the command then prints a prefilled GitHub issue and sends
nothing; show the user the link and tell them to add a minimal reproduction
and submit it. Never file the issue yourself.

Run it with `--dry-run` first, show the user what would be sent, and send
it only when they agree.

```bash
npx e2e feedback --type bug -m "<one or two sentences>" \
  --repro "<steps that reproduce it every time>" --error-code LOCATOR_AMBIGUOUS \
  --task "<what you were doing>" --expected "<...>" --actual "<error message>" \
  --approach "<what you tried>" --command "<e2e command>" --agent "<agent / model>"
```

Describe e2e's behavior only, briefly: never paste app content, page text,
test files, URLs of private apps, or credentials. Secret-named environment
variables and common token shapes are redacted, but do not rely on it. After
sending, give the user the reference id it prints.

## When to Use

- Use when a project depends on e2e or has an `e2e.config.ts`, or the user asks for end-to-end, browser, mobile, or agentic UI tests written with e2e.
- Use to check a change in the running app over the e2e MCP server, to run a bug bash or QA pass with `e2e explore`, or when an e2e run fails.
- Use for iOS simulators, Android emulators and connected phones as well as browsers. For Playwright-only suites without e2e, `e2e-testing` or `e2e-testing-patterns` is more appropriate.

## Limitations and safety

- Requires Node.js and the `e2e` npm package in the project. Mobile targets also need a local iOS simulator, Android emulator or connected device and their platform tooling.
- `agent.*` steps send screen content (accessibility tree, screenshots) to the model provider configured in `e2e.config.ts` and spend that provider's tokens. Tests without agent steps, and goals replayed from the cache, make no model calls.
- The skill writes test files and config, installs packages during setup, and starts the app command from the config. Ask before adding a test framework to a project that does not already use e2e, and run tests only against development or test environments.
- Keep credentials in the config's `credentials` and `secrets`, never in test code or output.
- `npx e2e feedback` sends a report to the e2e team. Run it with `--dry-run` first and send it only after the user agrees; never include app content, URLs of private apps or credentials.
- API details follow the pinned upstream revision. Prefer `npx e2e guide <topic>` from the installed package when it differs from these references.
