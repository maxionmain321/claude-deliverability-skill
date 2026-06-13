# Symptom → Cause → Fix Matrix

Reference for the `check-deliverability` Phase 2 runbooks.

---

## Reply / open / bounce symptoms

| Symptom | Likely cause | Fix |
|---|---|---|
| Bounce rate >5% | Bad list quality | Pause; re-verify with a real-time email validator; reuse only `status=ok` |
| Bounce rate >10% | Blacklist hit OR very bad list | Pause immediately. Check MXToolbox. Discard the list or domain. Run Runbook C. |
| Bounce rate 3–5% | Yellow zone - list or reputation | Pause; verify list; if the list passes, slow sending 50% for 2 weeks |
| Open rate <20% (caveat: privacy-protection noise) | Reputation degrading; many inboxes never auto-opened | Check SPF/DKIM/DMARC, check warmup score, consider rotating the cohort |
| Reply rate 0% after 500+ sends | Copy is off OR landing in spam | Run a lightweight placement test; if it's inboxing, rewrite the first line + re-run a banned-words scan |
| Reply rate dropped >25% week-over-week (same ICP/copy) | Copy fatigue OR shared-infra contamination | Pause + rotate copy. Don't wait to "confirm the trend." |
| Reply rate <1% on ≥200 sends per inbox | The 1% rule - dead-from-day-one | Auto-flag the inbox/domain for triage or retirement |
| Emails landing in spam (placement test) | DNS auth missing / reputation burned / copy fingerprint | Run the diagnostics in `diagnostics.md`; if auth is clean, swap copy and reduce volume |
| Gmail "via" warning shown | Sender domain doesn't match the from address | Check the sending-domain config; reply-to MUST equal the sending domain |
| High open rate but 0 replies | CTA too high-effort OR copy lacks specificity | Shorten the CTA to <5 words; add a concrete research signal; tighten word count |
| Variables show literal `{{var}}` in sent emails | CSV column-name mismatch | Column names must exactly match: `first_name`, `company_name`, etc. |

---

## Platform-specific symptoms

These examples are drawn from two common sending platforms (Instantly and PlusVibe). The shape of each gotcha recurs across platforms - adapt to whatever you run.

### Instantly-style API

| Symptom | Cause | Fix |
|---|---|---|
| `401 Unauthorized` | Wrong Bearer token format OR expired key | Header must be exactly `Authorization: Bearer {key}`. Re-check your stored key. |
| `?search=<email>` returns inconsistent results | Known API flakiness | Retry 3–4× before treating as missing |
| `bulk-create` fails on >1000 leads | Batch-size cap | Split into batches of 1000 |
| Open tracking still showing data after disable | Cache lag | Wait 24 h; re-pull |
| Per-inbox signature drift | A `{{accountSignature}}`-style variable only expands in sequences, not one-off sends | Set the per-inbox signature directly on the account |

### PlusVibe-style API

| Symptom | Cause | Fix |
|---|---|---|
| PATCH schedule loses the weekend-off setting | API requires all 7 days=true (weekend-off is UI-only) | Don't encode weekend-off via API; configure it in the UI |
| MCP `set_campaign_schedule` errors | MCP schema bug | Use a direct REST PATCH instead |
| `add_leads_to_campaign` >500 fails | Lead-add caps at 500/call | Batch in 500s |
| Campaign skipping too many leads on add | An "active-pause-campaign" skip flag over-rejects from completed campaigns | Set it False at upload when your own DB cooldown filter handles re-contact rules |

### MX gateway / DNS

| Symptom | Cause | Fix |
|---|---|---|
| Hard bounces concentrated at Barracuda / Mimecast / Proofpoint / MXLogic recipients | Sending from Google Workspace into an enterprise gateway | Segment by MX, route enterprise leads through a Microsoft 365 / SMTP cohort only, separate campaign |
| SPF / DKIM / DMARC missing | DNS records not provisioned OR propagation incomplete | Run the `dig` verifier in `diagnostics.md`. Wait 15–30 min for propagation; up to 48 h max |
| DMARC reports show failures from your own sending | DKIM selector moved or expired | Re-publish DKIM at the correct selector for the current provider |
| Reply-to mismatch flagged in DMARC | A cross-domain reply-to header is set | Remove the override; reply-to MUST equal the sending domain |

---

## When to throw it away

Don't keep debugging. Replace and start over when:

- The domain is on 3+ blacklists
- Open rate stays below 20% after trying everything
- Bounce rate stays above 8% with a re-verified list
- The API key has been leaked (regenerate immediately)
- The inbox is <30 days old and burned (replace, don't repair)

Cold email infrastructure is disposable. A domain costs a few dollars. Time is worth more than preserving a burned sender.
