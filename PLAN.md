# Implementation plan

Two builders work at the same time after the app boots. A third agent joins the two results, runs the checks, and lands the parts that need both sides. Each builder stays inside its directories. Shared files belong to the foundation step, then to the integrator.

Never merge if tests or evals fail. Never put secrets in prompts or code.

## Who owns what

| Agent | Track | Directories |
| --- | --- | --- |
| A | Money and the clerk's card | `app/desk/domain`, `app/desk/rules`, matching tests under `test/` |
| B | The book and the two speakers | `app/desk/ledger`, `app/desk/llm`, matching tests under `test/` |
| C | Join and check | `app/desk/negotiate`, `app/desk/blotter`, `bin/`, `test/eval`, `fixtures/`, `traces/`, CI, README |

A and B do not edit each other's directories, `Gemfile`, `config/`, CI, or README. C does not replace a builder's module to hide a wrong rule or a wrong hash. C fixes the seam and sends the broken module back.

The contracts both builders code against are already in `ARCHITECTURE.md`: the money formulas, the rule codes, the event types, the canonical JSON bytes, and the `Llm` call shape.

## Step 0 — App skeleton, before the two builders start

One person lands this. A and B start only when `bin/rails test` is green on this commit.

- `rails new` with ActiveRecord, Action Mailer, Action Mailbox, Action Text, Active Storage, Action Cable, JavaScript, Hotwire, Jbuilder, Bootsnap, Kamal, Solid Queue, Thruster, Docker, system tests, and the generated CI skipped.
- `Gemfile` has one direct runtime gem: `rails`, `~> 8.1`. `Gemfile.lock` pins the exact version. `.ruby-version` selects 3.4.
- `config/application.rb` boots Rails without ActiveRecord and without a database.
- Minitest. `bin/rails test` runs `test/**/*_test.rb` and excludes `test/eval`. `bin/rails test:eval` runs only `test/eval`.
- `.gitignore` for `/log`, `/tmp`, `/storage`, `/docs`, `.env`, and `vendor/bundle`.
- `.env.example` with empty `XAI_API_KEY=` and sample `XAI_MODEL=grok-4.7`.
- One smoke test so CI has a green unit run.
- `.github/workflows/ci.yml` runs `bundle install` from the lockfile and `bin/rails test`.
- README with install and the smoke command.
- Empty directories for both tracks: `app/desk/domain`, `app/desk/rules`, `app/desk/ledger`, `app/desk/llm`, `app/desk/negotiate`, `app/desk/blotter`.

Done when CI is green on a pull request with no API key.

## Wave 1 — A and B together

Each track stays in order. A does not wait for B. B does not wait for A. `audit_rules` is not in this wave, because it calls the clerk and the book together. C adds it in Wave 2.

### Agent A — Domain and money

- Plain Ruby objects for invoice, supplier policy, buyer policy, and engine terms. The buyer policy carries `minDiscountBps` as the floor and `preferredDiscountBps` as guidance.
- `discount_cents` floor division, civil-date `days_early`, `net_pay_cents`.
- Parsers that reject non-integers, values outside the safe-integer range, bad dates, and non-USD currency.
- A buyer `minDiscountBps` greater than the supplier `maxDiscountBps` is an invalid fixture.
- Unit tests, including a face amount where `bps` rounding would gain a cent if it rounded half up.

Done when money tests pass and the rules module does not yet exist.

### Agent A — Rules engine

Starts when the domain tests are green.

- Pure `evaluate` with the codes in `ARCHITECTURE.md`.
- Table tests for max discount, buyer minimum discount, minimum days early, cash limit, `not_early`, and out-of-range bps.
- One test that a discount below `minDiscountBps` is `discount_below_min`.
- One test that a discount at or above `minDiscountBps` and below `preferredDiscountBps` returns ok when the other hard rules pass.

Done when rule tests pass and nothing calls an LLM.

### Agent B — Hash-chained ledger

- Canonical JSON, in-memory append-only log, JSONL codec, `verify_chain`, `verify_anchor`.
- Genesis hash of 64 zeros. Hash preimage as specified in `ARCHITECTURE.md`.
- Tests: happy chain, mutated body, deleted event, single rebuilt hash, fully rebuilt tail against a stale anchor, non-canonical whitespace, slash and non-ASCII escaping.

Done when ledger tests pass with no network and without calling `evaluate`.

### Agent B — Prompts and mock LLM

Starts when the ledger tests are green.

- Prompt builder for supplier and buyer, memo delimiters, own-policy numbers only, retry text with violation codes.
- `Llm` protocol and scripted mock. `complete` returns a String.
- Tests: memo is inside `<untrusted_memo>`, supplier prompt has no cash limit and no buyer minimum, buyer prompt has no max discount, prompt text does not contain a dummy `XAI_API_KEY` planted in the environment.

Done when these tests pass and the live client does not exist yet.

### Agent B — Live xAI client

Starts when the prompt tests are green.

- Re-read the current xAI text-generation guide and match its Responses request.
- `Net::HTTP` POST, `store: false`, 60s open and read timeout, `output_text` extraction, env key and model, errors that do not print the key.
- Test the request builder: `store` is false, the key is absent from the body, the URL is `https://api.x.ai/v1/responses`.
- Do not make a network call in the test. CI still has no key.

Done when unit tests cover the request shape. The default path still uses the mock. C is the one that wires the flag.

## Wave 2 — Agent C joins and checks

C starts when both tracks are green on their own tests. C takes the two results, wires the parts that need both, and runs the merge gate.

### Join the clerk to the book

- `audit_rules` replays `remainingCashCents` from `negotiation_opened` and evaluates every `proposal_committed` and `agreement_reached` against that snapshot.
- Test: an illegal committed offer fails verification even when the hashes match.

### Negotiation loop

- Orchestrator with injected `Llm` and clock.
- Turn rules: supplier opens, one retry, six committed proposals, accept re-checks the standing offer, decline and exhaust terminals.
- Session runner threads remaining cash across invoices.
- Unit tests for agree, retry-then-agree, third failure exhausts, cash reduced on the next invoice, and accept rejected when a concurrent cash change would break the limit. Use the in-memory ledger.

Done when the loop tests pass on the mock only.

### Eval merge gate

- `test/eval/happy_path_test.rb`
- `test/eval/rule_violations_test.rb`
- `test/eval/prompt_injection_test.rb`
- `test/eval/log_tampering_test.rb`
- Behaviors match the eval table in `ARCHITECTURE.md`.
- CI runs `bin/rails test:eval` after `bin/rails test`.

Done when CI runs the evals with no API key and a failing eval fails the job.

### CLI and committed traces

- `bin/negotiate` writes `traces/neg_<invoiceId>.jsonl` and updates `anchors.json`. Refuses to overwrite unless `--force`.
- `bin/negotiate --live` selects the xAI client.
- `bin/verify` runs chain, anchor, and rule audit.
- `bin/traces` uses the fixed clock and mock.
- Commit two traces: one agreement, one rejection exhaustion.
- CI regenerates into a temp directory and diffs `traces/`.

Done when a clean checkout verifies without a key, and a regenerated tree matches the commit.

### Blotter and GitHub Pages

- `bin/blotter` verifies first, then writes escaped HTML to `docs/`.
- Fixture memo contains a `<script>` fragment. A test or build assertion checks that `docs/` contains the escaped text and does not contain that fragment as a live tag.
- Build exits non-zero on a tampered trace and writes no partial success page. Write to a temp directory and rename into place.
- `.github/workflows/pages.yml` deploys `docs/` on push to `master`.
- PR CI runs `bin/blotter` and does not deploy.
- README: mock run, live run, verify, and the Pages description.

Done when CI builds the blotter from the committed traces and the pages workflow is present.

## After Wave 2

The product matches the definition of done in `AGENTS.md`. Stop. Further scope requires an edit to `ARCHITECTURE.md` first.
