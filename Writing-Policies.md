# Writing Policies

Policies are markdown documents that guide the AI's decisions. Good policies are specific and concrete; bad policies are vague. The AI reads them verbatim as part of its evaluation prompt.

## Where to edit

**Ops → Settings → Policies** → click any policy to open the markdown editor → edit → Save.

Or add new ones with **+ Add Policy** at the top of the Policies card.

## Anatomy of a policy

Each policy has:
- **Category** — which incident type it applies to (e.g., `pihole`, `plex`)
- **Rule name** — stable key like `safe_categories` (no spaces; used for logging)
- **Short description** — one-line summary
- **Auto action** (optional) — `whitelist`, `deny`, `escalate`, `diagnose` — a hint to the AI about what this policy prescribes
- **Markdown content** — the full document the AI reads

## What makes a good policy

1. **Be explicit about the action.** The AI should never have to guess what you want.
2. **Give concrete examples.** Listing specific domains / symptoms helps.
3. **Cover edge cases.** "If X is uncertain, escalate instead of auto-acting."
4. **Keep it under 500 words.** Longer policies get ignored or muddled.

### Example — good

```markdown
# Safe categories — auto-approve

**Applies to:** Pi-hole unblock requests for domains in these categories.

- Shopping (amazon.com, target.com, walmart.com, etc.)
- News (nytimes.com, cnn.com, bbc.com, etc.)
- Social media (reddit.com, twitter.com, facebook.com, etc.)
- Streaming (netflix.com, youtube.com, spotify.com, etc.)
- Education (wikipedia.org, khanacademy.org, etc.)

**Action:** whitelist
**Confidence threshold for auto-execution:** 0.85
**Action params:** include the specific domain in `action_params.domain`

If the domain looks like an analytics/tracking subdomain of a legitimate service
(e.g., `analytics.spotify.com`), escalate instead of auto-approving.
```

### Example — bad

```markdown
# Be careful with blocked stuff

Don't unblock ads but do unblock normal stuff.
```

Problems: no specific action, no examples, no definition of "ads" vs "normal", no edge-case handling.

## Multiple policies per category

All **enabled** policies for an incident's category are sent to the AI. Stack them to cover the decision tree:

- `pihole/safe_categories` → auto-approve obvious cases
- `pihole/dangerous_categories` → auto-deny ads/malware
- `pihole/unknown_domains` → escalate ambiguous

The AI picks which policy applies to the current incident.

## Adjusting policies based on real incidents

When a recommendation surprises you:

1. Read the **Reasoning** field on the incident
2. Notice what the AI referenced — or didn't
3. Edit the relevant policy to make your intent clearer
4. Click **Re-evaluate with Claude** on the incident → the AI reads with the updated policy
5. If it now behaves correctly, you've improved the rule for future incidents too

## Disabling vs deleting

- **Disable** (toggle off) — removes from prompts but keeps the policy editable for later
- **Delete** — gone for good; the action is audit-logged

## Creating a custom category + policy

1. **Settings → Categories → + Add Category** — e.g., `key=ups`, `label=UPS Battery`, service_module blank
2. **Settings → Policies → + Add Policy** with category=ups:
   - `rule_name=runtime_low`
   - `auto_action=escalate`
   - Markdown: when UPS runtime is below 5 minutes, escalate immediately with power-draw context
3. Now users can submit `ups` incidents via the Report Issue form and the AI will follow your policy

For a custom category to actually **do** something (not just escalate), you'd need to add a service module in code. See the main repo's `CONTRIBUTING.md`.
