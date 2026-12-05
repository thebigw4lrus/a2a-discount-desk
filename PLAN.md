# Implementation plan

Do these in order. Each step is one PR. Do not start a step while the previous step's typecheck, unit tests, and evals are red. Evals appear in PR 7; until that PR, the eval script may be absent.

Never merge if tests or evals fail. Never put secrets in prompts or code.

## PR 1 — Tooling and CI smoke

- `package.json` with `"type": "module"`, engines `node >=20`, `packageManager` pnpm 9, scripts named in `AGENTS.md`.
- `tsconfig.json`: strict, `noUncheckedIndexedAccess`, `noImplicitReturns`, ESM, `noEmit` for typecheck.
- Vitest split so `pnpm test` runs `src/**/*.test.ts` and `pnpm eval` runs `eval/**/*.test.ts`.
- Dev dependencies: `typescript`, `vitest`, `tsx`, `@types/node`. No runtime dependencies.
- `.gitignore` for `node_modules`, `dist`, `docs`, `.env`.
- `.env.example` with empty `XAI_API_KEY=` and sample `XAI_MODEL=grok-4.7`.
- One smoke test so CI has a green unit run.
- `.github/workflows/ci.yml` runs install, typecheck, and test. Later PRs extend this file.
- README with install and the three CI commands.

Done when CI is green on a pull request with no API key.

## PR 2 — Domain and money

- Types for invoice, supplier policy, buyer policy, and engine terms. The buyer policy carries `minDiscountBps` as the floor and `preferredDiscountBps` as guidance.
- `discountCents` floor division, civil-date `daysEarly`, `netPayCents`.
- Parsers that reject non-integers, bad dates, and non-USD currency.
- A buyer `minDiscountBps` greater than the supplier `maxDiscountBps` is an invalid fixture.
- Unit tests, including a face amount where `bps` rounding would gain a cent if it rounded half up.

Done when money tests pass and the rules module does not yet exist.

## PR 3 — Rules engine

- Pure `evaluate` with the codes in `ARCHITECTURE.md`.
- Table tests for max discount, buyer minimum discount, minimum days early, cash limit, `not_early`, and out-of-range bps.
- One test that a discount below `minDiscountBps` is `discount_below_min`.
- One test that a discount at or above `minDiscountBps` and below `preferredDiscountBps` returns ok when the other hard rules pass.

Done when rule tests pass and nothing calls an LLM.

## PR 4 — Hash-chained ledger

- Canonical JSON, in-memory append-only log, JSONL codec, `verifyChain`, `verifyAnchor`, `auditRules`.
- Genesis hash of 64 zeros. Hash preimage as specified in `ARCHITECTURE.md`.
- Tests: happy chain, mutated body, deleted event, single rebuilt hash, fully rebuilt tail against a stale anchor, non-canonical whitespace, illegal committed offer caught by `auditRules`.

Done when ledger tests pass with no network.

## PR 5 — Prompts and mock LLM

- Prompt builder for supplier and buyer, memo delimiters, own-policy numbers only, retry text with violation codes.
- `Llm` interface and scripted mock.
- Tests: memo is inside `<untrusted_memo>`, supplier prompt has no cash limit and no buyer minimum, buyer prompt has no max discount, prompt text does not contain a dummy `XAI_API_KEY` planted in the environment.

Done when these tests pass and the live client does not exist yet.

## PR 6 — Negotiation loop

- Orchestrator with injected `Llm` and clock.
- Turn rules: supplier opens, one retry, six committed proposals, accept re-checks the standing offer, decline and exhaust terminals.
- Session runner threads remaining cash across invoices.
- Unit tests for agree, retry-then-agree, second failure exhausts, cash reduced on the next invoice, and accept rejected when a concurrent cash change would break the limit. Use the in-memory ledger.

Done when the loop tests pass on the mock only.

## PR 7 — Eval merge gate

- `eval/happy-path.test.ts`
- `eval/rule-violations.test.ts`
- `eval/prompt-injection.test.ts`
- `eval/log-tampering.test.ts`
- Behaviors match the eval table in `ARCHITECTURE.md`.
- CI runs `pnpm eval` after `pnpm test`.

Done when CI runs the evals with no API key and a failing eval fails the job.

## PR 8 — Live xAI client

- Re-read the current xAI text-generation guide and match its Responses request.
- `fetch` POST, `store: false`, 60s timeout, `output_text` extraction, env key and model, errors that do not print the key.
- Test the request builder: `store` is false, the key is absent from the body, the URL is `https://api.x.ai/v1/responses`.
- Do not make a network call in the test. CI still has no key.

Done when unit tests cover the request shape and the default CLI still uses the mock.

## PR 9 — CLI and committed traces

- `pnpm negotiate` writes `traces/neg_<invoiceId>.jsonl` and updates `anchors.json`. Refuses to overwrite unless `--force`.
- `pnpm negotiate -- --live` selects the xAI client.
- `pnpm verify` runs chain, anchor, and rule audit.
- `pnpm traces:generate` uses the fixed clock and mock.
- Commit two traces: one agreement, one injection exhaustion.
- CI regenerates into a temp directory and diffs `traces/`.

Done when a clean checkout verifies without a key, and a regenerated tree matches the commit.

## PR 10 — Blotter and GitHub Pages

- `pnpm build:ui` verifies first, then writes escaped HTML to `docs/`.
- Fixture memo contains a `<script>` fragment. A test or build assertion checks that `docs/` contains the escaped text and does not contain that fragment as a live tag.
- Build exits non-zero on a tampered trace and leaves no partial success page. Write to a temp directory and rename into place.
- `.github/workflows/pages.yml` deploys `docs/` on push to `main`.
- PR CI runs `pnpm build:ui` and does not deploy.
- README: mock run, live run, verify, and the Pages description.

Done when CI builds the blotter from the committed traces and the pages workflow is present.

## After PR 10

The product matches the definition of done in `AGENTS.md`. Stop. Further scope requires an edit to `ARCHITECTURE.md` first.
