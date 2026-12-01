# Agent Evidence: proposed £19/month Pro demand test

Unpublished change to the existing site. No new website, payment flow, account or backend.

## What changed
- Replaced the always-visible unpriced automated-testing button with an optional Pro proposal after all five task outcomes are recorded. Partial and failed outcomes count as recorded. Demo data never qualifies.
- Proposed saved assessment library, historical comparisons, improved reporting and automated retesting; all explicitly planned and unavailable. Existing single-device experiment saving, reports and CSV remain free.
- Extracted the existing script to agent-evidence/app.js and retained existing state key and GA4 ID.
- Added visible-panel impression tracking, price-specific interest events, repeat-click protection and an honest local-only confirmation when tracking is unavailable.
- Consent defaults off. Withdrawal immediately disables collection; regranting works without duplicate script loading. Production-host allowlist excludes preview/test use. Demo mode disables GA collection as well as custom events.
- Events contain only fixed metadata, never site/agent/task/notes/date inputs. Page location is a constant, without query or fragment; referrer is blank. No contact details are requested. GA itself can process device/network information, as disclosed.
- Preserved guide links and canonical URLs. Expanded the existing shopping-agent testing guide with repeatable comparisons and an accurate proposed-plan explanation.
- Added responsive styling and seven automated behavioural regression tests.

## Measurement
Use existing GA4 property/tag G-NYF5KW1DQC. No real GA hits are sent from preview. Production delivery needs verification in GA4 after approval and publication; it has not been verified here.

| Event | Meaning | Deduplication |
| --- | --- | --- |
| report_completed | All five outcomes first recorded with analytics enabled | Once per locally saved experiment; preserved existing event |
| upgrade_impression | At least 25% of eligible Pro panel intersects the viewport with consent | Once per locally saved experiment |
| upgrade_interest | Explicit click on “I'd consider Pro at £19/month” | Once per locally saved experiment |

Demand events carry product=agent_evidence, experiment_id=pro_gbp19_v1, plan=pro, proposed_price=19, currency=GBP, billing_period=month. Price is proposed subscription pricing, not revenue; no purchase/value event is emitted.

In GA4 create event-scoped custom dimensions for experiment_id and plan if needed. Use an Exploration with upgrade_impression followed by upgrade_interest, filtered to pro_gbp19_v1, and report users at each step plus raw event totals. Use interest users / exposed users as the primary stated-interest rate. Track report_completed separately as free-tool usage. A returning assessment or consent granted after completion can produce an impression without a new completion event, so do not treat all-time event counts as a strict three-step funnel.

Compare first-time users and returning users where sample sizes permit. Exclude your own production testing using GA4 internal-traffic controls. Review the property's Enhanced Measurement settings before launch; disable automatic form interaction and outbound/download tracking if enabled to keep this tool's reporting focused on the explicitly instrumented events. No GA property settings were changed by this code update.

## Interpretation and decision
- A price-visible click following real use is stated commercial interest, not validated willingness to pay, a lead, a trial, a reservation or revenue.
- No-consent activity is intentionally absent. Ad blockers can also suppress delivery. The local success message indicates an event was sent to the analytics API, not confirmed received by GA4.
- Counts are deduplicated per local experiment, not per person or company. Clearing data, a new experiment, another browser or concurrent tabs can create repeats. Prefer user-based rates and disclose the small-sample/consent bias.
- Set a decision threshold before observing results. Suggested initial research checkpoint: 100 exposed consenting users; 10 price-interest users warrants customer interviews, not a full build. This is a proposed internal decision rule, not an industry benchmark. With fewer users, report raw counts and continue distribution rather than claiming a proven market.
- To establish willingness to pay, the next experiment should offer a clearly scoped working paid pilot. This implementation intentionally cannot collect contact details or payments.

## Verification
Run `node --check agent-evidence/app.js` and `node --test tests/agent-evidence.test.cjs`.
Automated coverage: free reports/CSV, completion gating, visibility gating, repeat clicks/reloads, consent withdrawal/regrant, demo exclusion, preview exclusion, blocked storage, payload privacy and reset. Browser QA additionally checks the real five-step flow and priced-interest confirmation. No production deployment or main-branch merge is authorised until the owner approves the preview.
