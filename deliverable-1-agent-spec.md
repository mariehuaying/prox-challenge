# Deliverable 1 — Agent System Spec
**Vertical: Agriculture | Goal: Land design partners at mid-market ag OEMs**

---

## 1. Flow

![Flow Diagram](./flow-diagram.png)

**Step 1: Company Discovery** — agent
Scrapes AEM Member Directory, ThomasNet, Farm Progress Show exhibitor list, FEMA shortline directory, Farm Equipment magazine NAEDA survey.
Farm Equipment magazine NAEDA survey is the highest-signal starting point — surfaces qualified companies and hook angles simultaneously.
Agent scores against ICP: 50-2,000 employees, dealer network, complex product line, recent signal available.
Outputs shortlist of 10-15 with: name, size, HQ location (city, state/country), timezone, product line, ICP rationale, recommended contact title.
→ Human approves final 10.

**Step 2: Contact Discovery** — agent
Queries Apollo API by company name + title filters (VP Aftermarket, Head of Dealer Ops, Director Dealer Ops, CTO, Founder).
Returns name + email.
Bright Data MCP scans LinkedIn to verify role is current — checks current employer, title, and tenure.
RocketReach fills gaps where Apollo has no email.
Note: LinkedIn verification was done manually in this campaign. Bright Data MCP automates this at scale.
→ Human spot-checks flagged contacts only. A flagged contact is one where the agent isn't confident the person is still in that role — mismatched Apollo and LinkedIn data, recent job change, or no LinkedIn profile found. If a flagged contact is not approved, the agent moves to the next best contact at that company by title relevance. If no backup exists, the company is held in a pending folder until a human resolves it manually.

**Step 3: Hook Research** — agent
Scrapes per company using Firecrawl and Perplexity API:
- farm-equipment.com (primary — NAEDA survey, executive moves, product launches)
- farmprogress.com (show coverage, product announcements)
- saferproducts.gov (recall database)
- patents.google.com (recent filings)
- ironsolutions.com (dealer inventory and production data)

EXA for press release and news search by company name.
Surfaces 3-5 hook candidates per company tagged with: source, date, URL, hook type, recency score.
Agent auto-selects best hook based on recency, specificity, and template fit.
Agent flags a hook for human review when: two hooks score equally, the best hook is older than 6 months, the hook type doesn't map cleanly to any of the 5 templates, or the hook involves a sensitive signal (recall, lawsuit, leadership departure) where tone requires human judgment.
→ Human reviews flagged exceptions only.

**Step 4: Email Drafting** — agent
Matches hook to template by signal type:
- Acquisition → Template 2
- New product launch → Template 3
- Industry downturn → Template 4
- New hire → Template 1
- Conference / podcast → Template 5
- No signal → Template 1

Note: templates are numbered by use case priority for the human reader, not by agent decision order.

Agent self-checks draft against:
- Under 100 words total including hook
- No em dashes
- Reads like a human wrote it, zero AI slop
- Template body does not repeat anything the hook already said — flag if redundant, do not auto-fix
- Hook drawn from real verified insight with source, date, and URL
- Transition lines present where template calls for it
- Skip lines between sentences for readability

Agent schedules send for Tue/Wed/Thu 7-9am local time based on company HQ timezone captured in Step 1.
→ Human reads draft and presses approve or edit. Agent does not send without explicit approval.

**Step 5: Send + Track** — agent
Gmail MCP sends approved emails at scheduled time.
Logs each send to campaign folder as a Markdown file:
- Contact + company
- Template used
- Hook used + source + date
- Date sent
- Scheduled send time + timezone
- Reply received (yes/no) + date

At scale: integrate with Apollo Sequences or Instantly.ai for open/click tracking.

**Step 6: Reply Handling** — agent + human
Gmail MCP monitors inbox.
On reply: Slack MCP notifies human with reply content + suggested next action.
Agent drafts follow-up. Human approves before agent sends.
Warm leads flagged separately for founder follow-up.

---

## 2. Tools Per Step

| Step | Tool | Defense |
|------|------|---------|
| Company Discovery | Farm Equipment magazine NAEDA survey | Highest-signal source — surfaces companies and hook angles simultaneously. Primary source in this campaign. |
| Company Discovery | AEM Directory, ThomasNet, Farm Progress exhibitor list | Scrapeable, free, good mid-market OEM coverage for volume discovery at scale. |
| Company Discovery | Firecrawl | Clean HTML extraction from trade publication pages. Faster and more reliable than Playwright for static pages. |
| Contact Discovery | Apollo free tier | Best free tool for title-based contact search. Gaps exist on smaller OEMs. |
| Contact Discovery | RocketReach | Backup for emails Apollo doesn't have. Used for Meyer Manufacturing in this campaign. |
| Contact Discovery | Bright Data MCP | LinkedIn verification at scale. Not used in this campaign — manual bottleneck. Hard dependency in production. |
| Hook Research | Perplexity API | Semantic search across recent industry news. Faster than building scrapers per publication. |
| Hook Research | EXA | Press release and news search by company name. Complements Perplexity for coverage gaps. |
| Hook Research | Firecrawl | Targeted scraping of known high-signal URLs (farm-equipment.com, saferproducts.gov, patents.google.com). |
| Hook Research | Playwright MCP | Fallback for dynamic pages Firecrawl can't render. Slower — use only when needed. |
| Hook Research | Context7 | Evaluated and passed — relevant if pulling from Prox's knowledge graph for positioning context during drafting. Worth wiring in once the graph is populated with vertical-specific content. |
| Email Drafting | Claude Agent SDK | Orchestrator. Template selection, hook insertion, self-check, send scheduling, draft output. |
| Send + Track | Gmail MCP | Sends at scheduled time, monitors inbox. Not used in this campaign — next step in production pipeline. |
| Reply Handling | Slack MCP | Notifies human on reply with content and suggested action. Not used in this campaign — next step in production pipeline. |

---

## 3. Agent Structure

The pipeline runs on Claude Agent SDK as the orchestrator, operated from Claude Code.

Tools registered: Apollo API, RocketReach API, Bright Data MCP, Firecrawl, Perplexity API, EXA, Playwright MCP, Gmail MCP, Slack MCP.

Work splits into 6 sequential sub-agents — one per step — keeping the pipeline modular, debuggable, and interruptible at each checkpoint.

State lives in the campaign folder as Markdown files (company list, contacts, hooks per company, rendered emails, send log), mirroring Prox's knowledge graph structure — every artifact is versioned and readable by the next sub-agent.

Human checkpoints are hard stops: the next sub-agent does not fire until approval is written back into the campaign folder.

At scale, checkpoints shift from review-everything to review-exceptions-only as agent confidence increases.

---

## 4. Prompt Sketch

The agent operates as an outbound campaign researcher and email drafter for Prox, targeting mid-market agricultural OEM dealers.

**Role:** find the right companies, find the right contacts, surface and select specific recent hooks, match to the right template, draft the email, self-check it, schedule the send, and surface for human approval. Do not send without explicit approval.

**Rules:**
- Only use hooks from the last 6 months — flag anything older
- Never use em dashes
- Under 100 words including hook
- Zero AI slop — reads like a human wrote it
- Template body must not repeat anything the hook already said — flag if redundant, do not auto-fix
- Hook must have a verified source with date and URL
- Hook must be specific enough to prove you read something real about this company
- Skip lines between sentences
- Include transitions before CTA where template calls for it
- Schedule sends Tue/Wed/Thu 7-9am local time based on HQ location from Step 1
- Log every send to campaign folder
- Never fire next step without human approval

**Output per company:** company + HQ + ICP rationale, contact + source, auto-selected hook + 2 alternatives with source/date/URL, template match, rendered draft, self-check pass/fail, scheduled send time + timezone.

**What scares me:** some contacts have no LinkedIn presence at all — Donald Meyer at Meyer Manufacturing had no LinkedIn profile, making automated verification impossible. For these cases, manual check against company website or business directory is the only fallback.

**Note:** full breakdown of what ran manually, where the pipeline broke down, and ideas for future iterations are in the Loom.
