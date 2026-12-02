# agent-framework

A TypeScript library, published on npm as `@hiddendevs/agent-framework`. It builds LLM agents from configuration. The user guide is in `README.md` and `docs/`. The layers and the design rules are in `docs/architecture.md`.

## Commands

Use Node.js 22.12 or newer. CI runs Node.js 22, 24 and 26.

| Task | Command |
|---|---|
| Install | `npm ci` |
| Lint | `npm run lint` |
| Type check (builds first) | `npm run typecheck` |
| Test (builds first, then runs Vitest) | `npm test` |
| One test file | `npx vitest run tests/tools/tool-set.spec.ts` |
| Build into `dist/` | `npm run build` |
| Format check | `npm run format:check` |
| Format | `npm run format` |

Before you finish a change, run `npm run lint`, `npm run typecheck` and `npm test`. CI runs the same three commands in this order.

## Code

- `src/index.ts` is the public API. If you add or remove an export, update `README.md` and `docs/` in the same change.
- Prettier sets the style: 4 spaces, 120 columns, double quotes, trailing commas. Run `npm run format` after you edit.
- The compiler uses `experimentalDecorators` (legacy decorators), `verbatimModuleSyntax` and `exactOptionalPropertyTypes`. Use `import type` for type-only imports. Use `.js` extensions in relative imports, because the module setting is `NodeNext`.
- Return errors from tools and models as data, not as exceptions. The agent loop fails only when it exhausts its budget. See `docs/error-handling.md`.
- `@anthropic-ai/sdk` and `openai` are optional peer dependencies. Keep provider-specific code in `src/providers/<provider>/`. Code in `src/agent/` uses only the `ModelClient` interface.

## Tests

- Tests are in `tests/` and end in `.spec.ts` or `.test.ts`.
- Do not call a real model API in a test. Use a scripted fake `ModelClient` or the `clientFactory` option. See `docs/testing.md`.
- Clear the registry in `beforeEach` with `ToolRegistry.clearToolClasses()` and `ToolRegistry.clearToolInstances()`. Reason: registration is global, and a duplicate tool name throws.
- A discovery test must write module files into a temporary folder. In a `.mjs` file, call the decorator as a function, because plain JavaScript has no decorator syntax.

## Release

The publish workflow runs when a GitHub release is published. The release tag must match the `version` in `package.json`. A tag with a hyphen, for example `v1.2.0-beta.1`, publishes with the npm tag `next`. Do not run `npm publish` from a local machine.

## Examples

`examples/` holds three separate projects. They use the local checkout through `yalc`. See `examples/README.md`. They are not part of the build or the tests of the library.
