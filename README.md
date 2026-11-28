# 🛡️ DriftGuard

**The Dependabot for APIs.** Dependabot keeps your dependencies up to date — DriftGuard
finds the API calls in your code that a provider has shut down or is about to: retired
AI models, removed endpoints, sunset SDKs, dead CI runners. And it tells you when a provider
page your code copies by hand — a price list, a log schema — changes ([Watch](#watch-provider-pages)).

```
📄 src/llm.py
  🔴 [critical] L12   Retired Claude model — requests to it fail
         ↳ model="claude-3-opus-20240229"
         💡 Move to a current model (claude-sonnet-5-5, claude-opus-5-5 or claude-haiku-5-5).
         🔗 https://platform.claude.com/docs/en/about-claude/model-deprecations
```

## Quick start

### GitHub Action (recommended — nothing to host)

```yaml
# .github/workflows/driftguard.yml
name: DriftGuard
on: [push, pull_request]
jobs:
  scan:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: jcalhinho/driftguard@v1
        with:
          min-severity: warning      # info | warning | critical
          # fail-on-findings: "false"
          # ignore: "tests/** docs/**"
```

Findings show up as inline annotations on the affected lines of your pull requests.

### CLI

```bash
pip install git+https://github.com/jcalhinho/driftguard
driftguard scan .                                   # human-readable report
driftguard scan . --min-severity critical --format json
driftguard scan . --ignore 'tests/**' --only OpenAI
driftguard rules                                    # list the rules
driftguard watch .                                  # watched provider pages that changed
```

Exit code is `1` when something is found (use `--no-fail` to only report).

### GitHub App (issues and fix PRs, automatically)

Install the app on your repos: it scans them right away, then on every push to the default
branch, and opens an **issue** listing what breaks — or a **fix PR** when a safe mechanical
fix exists and the repo opts in with `mode: pr`. Self-hosting: see [SETUP.md](./SETUP.md).

## Configuration

Optional `.driftguard.yml` at the repo root — read by the CLI, the Action and the App:

```yaml
mode: issue              # App only: issue (default) | pr
min_severity: warning    # info | warning | critical
ignore_rules:            # rule ids, see `driftguard rules`
  - stripe-pinned-old-api-version
ignore_paths:            # globs
  - tests/**
  - docs/**
only_providers: []       # e.g. [OpenAI, Stripe]
```

To silence a single line, add a `driftguard: ignore` comment on it:

```python
MODEL = "gpt-4-32k"  # driftguard: ignore — archived benchmark, never called
```

**Severities** — 🔴 **critical**: calls fail today · 🟠 **warning**: shutdown announced or SDK
unsupported · 🔵 **info**: legacy, plan the migration.

## Watch provider pages

Some drift is not in a call your code makes but in values it copies from a provider: a price table,
context windows, the format of a log file written by a tool. List those pages under `watch` in
`.driftguard.yml`:

```yaml
watch:
  - id: anthropic-pricing
    url: https://platform.claude.com/docs/en/about-claude/pricing.md
    why: Claude prices in src/pricing.ts            # shown when it changes
  - id: continue-log-writer
    url: https://raw.githubusercontent.com/continuedev/continue/main/core/data/log.ts
    start: "export class DataLogger"                # optional: only watch from here…
    end: "export const"                             # …to here
```

`driftguard watch .` fetches each page, keeps its readable text (HTML tags, scripts and styles
removed; Markdown and code as they are) and compares its SHA-256 with `.driftguard.lock.json`:

| Status | Meaning |
|---|---|
| ✅ unchanged | Same text as when it was recorded. |
| 🟠 changed | The text changed: check your code against it. |
| 🟠 moved | The address now redirects somewhere else. |
| 🔵 new | No fingerprint recorded yet (or the address changed in the list). |
| 🔴 unreachable / no-section / empty | Error or 404, the `start`/`end` markers are gone, or nothing readable (a page drawn by JavaScript). |

After reviewing a change and updating your code, record the new fingerprints and commit the lock file:

```bash
driftguard watch . --update
git add .driftguard.lock.json
```

Prefer a page's **Markdown version** when the site offers one (often the page address plus `.md`): it
has no menus around the content, so it only changes when the content does. For a file in a GitHub
repository, watch its `raw.githubusercontent.com` address, and narrow it with `start` and `end` to the
part you depend on. Exit code is `1` while something needs a look (`--no-fail` to only report).

In the Action, run it on a schedule, since provider pages change without your code changing:

```yaml
on:
  schedule:
    - cron: "17 6 * * 1"   # every Monday
jobs:
  watch:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: jcalhinho/driftguard@v1
        with:
          scan: "false"
          watch: "true"
```

The job fails and lists the pages to review in its summary; GitHub emails you about the failure.

## Rules covered (77)

Every rule links to the provider's official announcement, carries the date the change took
effect, and ships with examples and counter-examples that the test suite checks.

| Provider | Breaking change | Severity | Effective |
|---|---|---|---|
| Anthropic | [Retired Claude model — requests to it fail](https://platform.claude.com/docs/en/about-claude/model-deprecations) | 🔴 critical | — |
| Anthropic | [Claude Mythos Preview is deprecated — retirement date to be announced](https://platform.claude.com/docs/en/about-claude/model-deprecations) | 🟠 warning | 2026-06-09 |
| Anthropic | [Claude Opus 4.5 is deprecated — requests fail from 2027-01-22](https://platform.claude.com/docs/en/about-claude/model-deprecations) | 🟠 warning | 2026-11-23 |
| Anthropic | [Claude Sonnet 4.5 is deprecated — requests fail from 2026-11-30](https://platform.claude.com/docs/en/about-claude/model-deprecations) | 🟠 warning | 2026-09-30 |
| Apple | [The Dark Sky API is shut down](https://developer.apple.com/weatherkit/get-started/) | 🔴 critical | 2023-03-31 |
| AWS | [Deprecated AWS Lambda runtime (no patches; updates get blocked)](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html#runtimes-deprecated) | 🟠 warning | — |
| AWS | [AWS SDK for JavaScript v2 (aws-sdk) reached end of support](https://aws.amazon.com/blogs/developer/announcing-end-of-support-for-aws-sdk-for-javascript-v2/) | 🟠 warning | 2025-09-08 |
| AWS | [S3 path-style URLs are deprecated (unsupported for buckets created after 2020-09-30)](https://aws.amazon.com/blogs/aws/amazon-s3-path-deprecation-plan-the-rest-of-the-story/) | 🔵 info | — |
| Cohere | [Retired Cohere model — requests fail](https://docs.cohere.com/docs/deprecations) | 🔴 critical | 2026-04-04 |
| Cohere | [Deprecated Cohere model or endpoint (Command 2024, Generate, Summarize, Connectors)](https://docs.cohere.com/docs/deprecations) | 🟠 warning | 2025-09-15 |
| Firebase | [Firebase Dynamic Links is shut down (all links return 404)](https://firebase.google.com/support/dynamic-links-faq) | 🔴 critical | 2025-08-25 |
| Firebase | [FCM legacy HTTP/XMPP APIs are shut down](https://firebase.google.com/docs/cloud-messaging/send/v1-api) | 🔴 critical | 2024-07-22 |
| GitHub | [Authenticating with ?access_token= in the URL is no longer supported](https://developer.github.com/changes/2020-02-10-deprecating-auth-through-query-param/) | 🔴 critical | — |
| GitHub | [actions/upload-artifact and download-artifact v1–v3 fail](https://github.blog/changelog/2024-04-16-deprecation-notice-v3-of-the-artifact-actions/) | 🔴 critical | 2025-01-30 |
| GitHub | [actions/cache v1 and v2 no longer work](https://github.blog/changelog/2024-12-05-notice-of-upcoming-releases-and-breaking-changes-for-github-actions/) | 🔴 critical | 2025-02-01 |
| GitHub | [Retired GitHub-hosted runner image (jobs never start)](https://github.com/actions/runner-images#available-images) | 🔴 critical | — |
| GitHub | [The OAuth Authorizations API (/authorizations) was removed](https://developer.github.com/changes/2020-02-14-deprecating-oauth-auth-endpoint/) | 🔴 critical | 2020-11-13 |
| GitHub | [The OAuth password grant flow is disabled](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps) | 🔴 critical | — |
| Google | [Gemini 1.0 and 1.5 models are shut down (requests return 404)](https://ai.google.dev/gemini-api/docs/deprecations) | 🔴 critical | 2025-09-24 |
| Google | [Gemini 2.0 Flash models are shut down](https://ai.google.dev/gemini-api/docs/deprecations) | 🔴 critical | 2026-06-01 |
| Google | [Retired Google embedding model — requests fail](https://ai.google.dev/gemini-api/docs/deprecations) | 🔴 critical | 2026-08-10 |
| Google | [Retired Gemini model (preview, Live, TTS or computer use) — requests fail](https://ai.google.dev/gemini-api/docs/deprecations) | 🔴 critical | 2026-11-17 |
| Google | [The Google Image Charts API (chart.googleapis.com/chart) is shut down](https://developers.google.com/chart/image) | 🔴 critical | — |
| Google | [Retired Imagen, Veo or Gemini image/video preview model — requests fail](https://ai.google.dev/gemini-api/docs/deprecations) | 🔴 critical | 2026-10-22 |
| Google | [Google Optimize has been shut down](https://support.google.com/optimize/answer/12979939) | 🔴 critical | 2023-09-30 |
| Google | [The PaLM API (text-bison, chat-bison) is shut down](https://ai.google.dev/gemini-api/docs/migrate) | 🔴 critical | — |
| Google | [Universal Analytics (UA-… properties, analytics.js) stopped processing data](https://support.google.com/analytics/answer/11583528) | 🔴 critical | 2023-07-01 |
| Google | [gemini-2.5-flash-image shuts down on 2027-03-15](https://ai.google.dev/gemini-api/docs/deprecations) | 🟠 warning | 2027-03-15 |
| Google | [gemini-3.1-flash-lite shuts down on 2027-05-07](https://ai.google.dev/gemini-api/docs/deprecations) | 🟠 warning | 2027-05-07 |
| Google | [The google-generativeai / @google/generative-ai SDKs are deprecated and unsupported](https://ai.google.dev/gemini-api/docs/migrate) | 🟠 warning | 2025-11-30 |
| Google | [The Google Sign-In platform library (gapi.auth2) is deprecated](https://developers.google.com/identity/sign-in/web/deprecation-and-sunset) | 🟠 warning | 2023-03-31 |
| Google | [gemini-embedding-001 shuts down on 2028-05-14](https://ai.google.dev/gemini-api/docs/deprecations) | 🔵 info | 2028-05-14 |
| IEX | [IEX Cloud is shut down](https://en.wikipedia.org/wiki/Investors_Exchange) | 🔴 critical | 2024-08-31 |
| Meta | [The Instagram Basic Display API is shut down](https://developers.facebook.com/blog/post/2024/09/04/update-on-instagram-basic-display-api/) | 🔴 critical | 2024-12-04 |
| Microsoft | [Azure AD Graph (graph.windows.net) is retired](https://learn.microsoft.com/en-us/graph/migrate-azure-ad-graph-overview) | 🔴 critical | 2025-08-31 |
| Microsoft | [ADAL authentication libraries are out of support](https://learn.microsoft.com/en-us/entra/identity-platform/msal-migration) | 🟠 warning | 2023-06-30 |
| Mistral | [Retired Mistral model — requests fail](https://docs.mistral.ai/getting-started/models/models_overview/) | 🔴 critical | 2026-10-31 |
| Mistral | [Mistral Large 3, Medium 3.5 and Voxtral 26.0x models retire on 2027-04-30](https://docs.mistral.ai/getting-started/models/models_overview/) | 🟠 warning | 2026-10-31 |
| MongoDB | [Atlas Data API, App Services and Device Sync are shut down](https://www.mongodb.com/docs/atlas/app-services/deprecation/) | 🔴 critical | 2025-09-30 |
| OpenAI | [The Assistants API is shut down](https://developers.openai.com/api/docs/assistants/migration) | 🔴 critical | 2026-08-26 |
| OpenAI | [chatgpt-4o-latest is shut down](https://developers.openai.com/api/docs/deprecations) | 🔴 critical | 2026-02-17 |
| OpenAI | [codex-mini-latest is shut down](https://developers.openai.com/api/docs/deprecations) | 🔴 critical | 2026-02-12 |
| OpenAI | [dall-e-2 and dall-e-3 are shut down](https://developers.openai.com/api/docs/deprecations) | 🔴 critical | 2026-05-12 |
| OpenAI | [The /v1/edits endpoint is shut down](https://developers.openai.com/api/docs/deprecations) | 🔴 critical | 2024-01-04 |
| OpenAI | [GPT-3 completion models (text-davinci-003, text-curie-001, code-davinci-002…) are shut down](https://developers.openai.com/api/docs/deprecations) | 🔴 critical | 2024-01-04 |
| OpenAI | [GPT-3 similarity/search embedding models are shut down](https://developers.openai.com/api/docs/deprecations) | 🔴 critical | 2024-01-04 |
| OpenAI | [gpt-3.5-turbo-0301 / -0613 / -16k-0613 snapshots are shut down](https://developers.openai.com/api/docs/deprecations) | 🔴 critical | 2024-09-13 |
| OpenAI | [gpt-4-32k models are shut down](https://developers.openai.com/api/docs/deprecations) | 🔴 critical | 2025-06-06 |
| OpenAI | [gpt-4-turbo-preview / gpt-4-1106-preview are shut down](https://developers.openai.com/api/docs/deprecations) | 🔴 critical | 2026-03-26 |
| OpenAI | [gpt-4-vision-preview is shut down](https://developers.openai.com/api/docs/deprecations) | 🔴 critical | 2024-12-06 |
| OpenAI | [gpt-4.5-preview is shut down](https://developers.openai.com/api/docs/deprecations) | 🔴 critical | 2025-07-14 |
| OpenAI | [o1-preview (2025-07-28) and o1-mini (2025-10-27) are shut down](https://developers.openai.com/api/docs/deprecations) | 🔴 critical | 2025-10-27 |
| OpenAI | [gpt-4o-realtime-preview / gpt-4o-audio-preview are shut down](https://developers.openai.com/api/docs/deprecations) | 🔴 critical | 2026-05-07 |
| OpenAI | [The Realtime API beta interface is shut down](https://developers.openai.com/api/docs/deprecations) | 🔴 critical | 2026-05-12 |
| OpenAI | [OpenAI image, video or audio model shut down in 2026 — requests fail](https://developers.openai.com/api/docs/deprecations) | 🔴 critical | 2026-10-23 |
| OpenAI | [OpenAI text and reasoning model shut down in 2025–2026 — requests fail](https://developers.openai.com/api/docs/deprecations) | 🔴 critical | 2026-10-23 |
| OpenAI | [gpt-5.1, gpt-5.3-codex and gpt-5.4-nano shut down on 2027-04-01](https://developers.openai.com/api/docs/deprecations) | 🟠 warning | 2027-04-01 |
| OpenAI | [GPT-5 (base, mini, nano, pro), o3 and o3-pro shut down on 2026-12-11](https://developers.openai.com/api/docs/deprecations) | 🟠 warning | 2026-12-11 |
| OpenAI | [gpt-image-1-mini, gpt-image-1.5 and chatgpt-image-latest shut down on 2026-12-01](https://developers.openai.com/api/docs/deprecations) | 🟠 warning | 2026-12-01 |
| OpenAI | [gpt-image-2 shuts down on 2027-02-10](https://developers.openai.com/api/docs/deprecations) | 🟠 warning | 2027-02-10 |
| OpenAI | [Dated GPT-4o and GPT-4.1 snapshots shut down on 2027-01-14](https://developers.openai.com/api/docs/deprecations) | 🟠 warning | 2027-01-14 |
| OpenAI | [The /v1/prompts endpoint and the Evals API shut down on 2026-11-30](https://developers.openai.com/api/docs/deprecations) | 🟠 warning | 2026-11-30 |
| OpenAI | [First-generation gpt-realtime and gpt-audio models shut down on 2027-01-20](https://developers.openai.com/api/docs/deprecations) | 🟠 warning | 2027-01-20 |
| OpenAI | [Pre-1.0 OpenAI SDK interface (openai.ChatCompletion.create, OpenAIApi) was removed](https://github.com/openai/openai-python/discussions/742) | 🟠 warning | 2023-11-06 |
| OpenAI | [tts-1, tts-1-hd and gpt-4o-mini-tts shut down on 2027-01-06](https://developers.openai.com/api/docs/deprecations) | 🟠 warning | 2027-01-06 |
| OpenAI | [whisper-1, the gpt-4o transcription models and /v1/audio/translations shut down on 2027-02-26](https://developers.openai.com/api/docs/deprecations) | 🟠 warning | 2027-02-26 |
| SendGrid | [The v2 Web API with username/password (api_user) is retired](https://www.twilio.com/docs/sendgrid/for-developers/sending-email/upgrade-your-authentication-method-to-api-keys) | 🟠 warning | — |
| Slack | [files.upload is retired](https://docs.slack.dev/changelog/2024-04-a-better-way-to-upload-files-is-here-to-stay/) | 🔴 critical | 2025-11-12 |
| Slack | [channels.*, groups.*, im.* and mpim.* methods are retired](https://api.slack.com/changelog/2020-01-deprecating-antecedents-to-the-conversations-api) | 🔴 critical | 2021-02-24 |
| Slack | [rtm.start is deprecated — use rtm.connect (or the Events API / Socket Mode)](https://api.slack.com/methods/rtm.connect) | 🟠 warning | — |
| Stripe | [The Charges API is legacy and cannot handle SCA / 3D Secure](https://docs.stripe.com/payments/payment-intents/migration) | 🟠 warning | — |
| Stripe | [stripe.redirectToCheckout() is removed from Stripe.js](https://docs.stripe.com/changelog/clover/2025-09-30/remove-redirect-to-checkout) | 🟠 warning | 2025-09-30 |
| Stripe | [The Sources API is deprecated](https://docs.stripe.com/payments/payment-methods/transitioning) | 🟠 warning | — |
| Stripe | [Stripe API version pinned to a pre-2020 release](https://docs.stripe.com/upgrades) | 🔵 info | — |
| Twilio | [Twilio Programmable Video reaches end of life on 2026-12-05](https://help.twilio.com/articles/20950630029595-Programmable-Video-End-of-Life-Notice) | 🟠 warning | 2026-12-05 |
| Twilio | [Lookup v1 is superseded by Lookup v2](https://www.twilio.com/docs/lookup/v2-api) | 🔵 info | — |
| Yahoo | [YQL (query.yahooapis.com) is shut down](https://developer.yahoo.com/yql/) | 🔴 critical | 2019-01-03 |

Missing an API? Rules are plain YAML — see [CONTRIBUTING.md](./CONTRIBUTING.md), about
10 minutes per rule.

## How it stays trustworthy

- **Issues by default.** A PR is only opened for strictly equivalent replacements
  (e.g. `actions/cache@v2` → `@v4`); everything else is reported, never rewritten.
- **No noise on every push.** Each finding is reported once, keyed on the code itself —
  not the line number — so editing a file doesn't re-open issues.
- **Read-only scan.** The App downloads a tarball of the default branch into a temporary
  directory and deletes it after the scan; nothing is executed.

## Project layout

```
driftguard/        # Engine + CLI: scanner, rules loader, fixer, reports, watch (provider pages)
driftguard/data/   # The rules base (rules.yaml)
app/               # GitHub App service (FastAPI): webhooks, issues, PRs
action.yml         # GitHub Action
deploy/            # Dockerfile + compose
bench/             # Rust scanner benchmark
tests/             # pytest suite (engine, every rule, app, CLI)
```

## Pricing

Free for everyone — public and private repositories, individuals and teams. The engine,
rules, CLI and Action are open source (MIT).

## Development

```bash
python3 -m venv .venv && .venv/bin/pip install -e ".[app,dev]"
.venv/bin/pytest -q && .venv/bin/ruff check .
```
