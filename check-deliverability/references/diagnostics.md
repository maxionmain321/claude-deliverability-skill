# Diagnostic Commands

Reference for the `check-deliverability` Phase 2 runbooks. Run these when something feels off.

> Shell note: the `dig` / `curl` commands assume a Unix-like shell (macOS, Linux, WSL, or Git Bash on Windows). On plain Windows `cmd`/PowerShell, use `nslookup -type=TXT` in place of `dig`, or run them inside WSL.

---

## DNS verification (run on every sending domain in the affected campaign)

```bash
DOMAIN=example.com

# SPF - should show v=spf1 ... ~all
dig +short TXT $DOMAIN | grep spf1

# DKIM - selector varies by provider, check your provider's DKIM docs
# Google Workspace
dig +short TXT google._domainkey.$DOMAIN
# Microsoft 365 (and most resellers)
dig +short TXT selector1._domainkey.$DOMAIN
dig +short TXT selector2._domainkey.$DOMAIN
# Some providers use a 'default' selector
dig +short TXT default._domainkey.$DOMAIN

# DMARC - should show v=DMARC1; p=...; rua=mailto:dmarc@...
dig +short TXT _dmarc.$DOMAIN

# MX - should match the sending provider
dig +short MX $DOMAIN
```

Empty output on SPF / DKIM / DMARC = block the launch, fix DNS at the registrar, wait 15–30 min for propagation, re-verify.

---

## Blacklist checks

- **MXToolbox:** https://mxtoolbox.com/blacklists.aspx - enter the sending domain. Checks 30+ blacklists at once.
- **Mail-tester:** https://www.mail-tester.com - send a test email from the affected inbox, get a deliverability score. Target ≥9/10.
- **Spamhaus DBL:** https://check.spamhaus.org/ - domain blacklist, the most consequential.
- **SURBL:** https://www.surbl.org/surbl-analysis - URL/domain blacklist for content URLs.

---

## Auth verification (curl)

```bash
# Instantly v2 auth test (example)
curl -H "Authorization: Bearer $INSTANTLY_API_KEY" \
  "https://api.instantly.ai/api/v2/workspace"
# Expected: 200 with workspace details

# PlusVibe auth test (example, per workspace)
curl -H "Authorization: Bearer $PLUSVIBE_API_KEY" \
  "https://api.plusvibe.ai/api/v1/workspaces"
# Expected: 200 with the workspace list
```

Store keys in environment variables / a secrets manager - never hard-code them in scripts you commit.

---

## Health pulls during an incident

Pull these from whatever platform you send on (MCP server or REST):

```
# Per-step analytics - find the cohort with the worst placement
GET /api/v2/campaigns/analytics/steps?campaign_id=$CAMPAIGN_ID&include_opportunities_count=true
Authorization: Bearer $YOUR_API_KEY

# Warmup health per inbox        -> get_warmup_analytics / get_warmup_stats
# Account state (disconnected?)   -> list_accounts / check_email_account_health
# Campaign analytics             -> get_campaign_analytics / get_analytics_stats
```

---

## The 1% rule query (if you store sends/replies in your own DB)

```sql
-- Inboxes hitting the 1% rule: ≥200 sent, <1% reply rate
SELECT inbox_email,
       SUM(sent)    AS total_sent,
       SUM(replies) AS total_replies,
       (SUM(replies)::float / NULLIF(SUM(sent), 0)) * 100 AS reply_pct
FROM   campaign_metrics_daily
WHERE  campaign_start_date >= NOW() - INTERVAL '60 days'
GROUP  BY inbox_email
HAVING SUM(sent) >= 200
   AND (SUM(replies)::float / NULLIF(SUM(sent), 0)) < 0.01
ORDER  BY total_sent DESC;
```

(Adjust table/column names to your schema. If you don't store this, pull it from the platform's analytics instead.)

---

## Common quick checks

### "Master inbox is empty but the campaign says replies"
The reply-to address doesn't match the sending domain. Reply-to MUST equal the sending domain.

### "Emails land in spam despite warmup"
Run the DNS verifier first. If it's clean, check:
- Em dashes in copy - many filters weight them; remove them
- Spammy words - run a banned-words scan
- Hyperlinked company name in the signature - strip the `.com`
- Old reputation - burned domains don't recover; retire and replace

### "Email 1 lands in the Promotions tab"
- Email 1 = zero links. Strip all.
- No inline images.
- Plain-text formatting; no inline CSS.
- No marketing phrases ("click here", "act now").

### "Domain says NS_MISMATCH on connect"
NS propagation isn't done. Wait 15–20 min, retry.

### "Provisioning pending"
Normal for most inbox providers - a 4-6 hour wait. Come back later.

### "Mailbox export returns 0 rows"
Status-filter mismatch. Filter by `status: "ACTIVE"`, not "IN_PROGRESS".

---

## Escalation paths

1. **Provider status pages** - your infra provider + registrar. If their pool is unhealthy, everyone on it suffers.
2. **r/coldemail** - community signal-checking when a symptom feels novel.
3. **A paid consultant** - an hour for $100–300 is cheaper than wasting a week debugging an infrastructure-level issue.
