# The Map — QuickMove Operations as a System

**Prepared by:** Shirish | AI Ops Engineer Assignment | StampMyVisa
**Start time:** [Start Time: 31 Jul 2026, 10:00 PM IST
End Time: 1 Aug 2026, 12:30 AM IST
Total Time: ~2 hours 30 minutes]

---

## 1. The full system, phase by phase

QuickMove's job isn't "relocation." It's **running five parallel, city-specific supply chains for every single customer, in sync, for 8 cities, at once.** Below is every workflow I could find — grouped by phase, with the stakeholders and handoffs for each.

### Phase 0 — Pre-sale / Intake
| # | Workflow | Stakeholders | Handoff |
|---|---|---|---|
| 1 | **Lead intake & qualification** | Customer, Ops | Customer submits move details (origin, destination city, date, budget, family size, pets) → Ops manually logs into a Sheet |
| 2 | **Requirement gathering & scoping call** | Customer, Ops | Ops calls/WhatsApps customer to confirm scope (furnished vs unfurnished, move-in date flexibility, special items) |
| 3 | **City capability check** | Ops (internal) | Ops checks (from memory/old sheets) whether destination city has active partners for all 5 services — **not always documented** |

### Phase 1 — Housing
| # | Workflow | Stakeholders | Handoff |
|---|---|---|---|
| 4 | **Property shortlisting** | Ops, Property partners (per city) | Ops WhatsApps/emails partner with requirements → partner sends options back, usually unstructured (PDFs, photos, voice notes) |
| 5 | **Shortlist curation & presentation to customer** | Ops, Customer | Ops manually reformats partner replies into something presentable |
| 6 | **Viewing scheduling (virtual/physical)** | Ops, Partner, Customer | Three-way coordination over WhatsApp for time slots |
| 7 | **Lease negotiation & finalization** | Ops, Partner, Customer, Landlord | Terms go back and forth; final terms often live only in a WhatsApp thread |
| 8 | **Deposit / rent payment coordination** | Ops, Customer, Partner/Landlord | Payment proof (screenshots) shared manually, no reconciliation system |

### Phase 2 — Move logistics
| # | Workflow | Stakeholders | Handoff |
|---|---|---|---|
| 9 | **Packers & movers vendor selection** | Ops, Logistics partners (per city) | Ops requests quotes from 2–3 vendors per move via WhatsApp |
| 10 | **Move-day scheduling** | Ops, Mover, Customer | Depends on lease start date *and* mover availability — two independent calendars that must sync |
| 11 | **Inventory & valuables declaration** | Ops, Mover, Customer | Usually a paper/WhatsApp-photo list, not standardized — insurance disputes originate here |
| 12 | **Move-day execution monitoring** | Ops, Mover, Customer | Real-time WhatsApp check-ins; no structured "on time / delayed / issue" status |

### Phase 3 — Utilities (×4 services × 8 cities = up to 32 distinct playbooks)
| # | Workflow | Stakeholders | Handoff |
|---|---|---|---|
| 13 | **Electricity connection setup** | Ops, Utility provider, Customer | City-specific forms + ID proof, submitted manually per customer |
| 14 | **Internet/broadband setup** | Ops, ISP, Customer | Installation slot booking, dependent on move-in date |
| 15 | **Gas connection setup** | Ops, Gas provider, Customer | Often requires physical verification visit |
| 16 | **Water connection/transfer** | Ops, Municipal body, Customer | Slowest, most bureaucratic, most city-variable workflow |
| 17 | **Old-address utility disconnection/transfer-out** | Ops, Old provider, Customer | **Frequently forgotten** — see failure modes |

### Phase 4 — Paperwork / identity
| # | Workflow | Stakeholders | Handoff |
|---|---|---|---|
| 18 | **Bank account address update** | Ops, Customer, Bank | Requires forms + proof of new address, which doesn't exist yet until utilities are live — circular dependency |
| 19 | **Government ID address update** (Aadhaar, PAN, voter ID, license) | Ops, Customer, Govt authority | Multi-week external timelines Ops doesn't control |
| 20 | **Subscription/courier address migration** (e-comm, OTT, insurance) | Ops, Customer | Long tail of small updates, easy to drop |
| 21 | **Vehicle RC/registration transfer** (edge case, not all customers) | Ops, Customer, RTO | Only applies to car owners moving state — easy to miss in scoping |

### Phase 5 — Post-move
| # | Workflow | Stakeholders | Handoff |
|---|---|---|---|
| 22 | **Local orientation** (hospitals, schools, groceries, transit) | Ops, Customer | Manually assembled per city, rarely kept current |
| 23 | **Issue resolution / complaint handling** | Ops, Customer, relevant vendor | Ad hoc — whichever ops person is free picks it up |
| 24 | **NPS / feedback collection** | Ops, Customer | Inconsistently sent, rarely analyzed |

### Phase 6 — Internal / backend (the invisible half)
| # | Workflow | Stakeholders | Handoff |
|---|---|---|---|
| 25 | **Vendor/partner onboarding** (new city or new partner) | Ops, new partner, leadership | No structured intake — quality varies wildly |
| 26 | **Vendor invoice reconciliation & payment** | Ops, Finance, Vendor | Manual matching against WhatsApp quotes |
| 27 | **Ops handoff / shift change** (staff leave, sick, resign) | Ops-to-ops | **No structured handover** — context lives in one person's head + their phone |
| 28 | **Playbook maintenance** (updating which vendor/provider is current, per city) | Ops (internal) | Nobody owns this; playbooks silently go stale as the company grows 20%/quarter |

That's 28 distinct workflows across 6 phases, run by 5 people, for 8 cities, entirely inside WhatsApp + Sheets + email.

---

## 2. Top 3 highest-leverage automation opportunities — ranked

### #1: A central relocation tracker / orchestration layer
**Why it's #1, not #2 or #3:** every other workflow above is *already* automatable in isolation — but none of that automation compounds without a system of record. Right now, the "database" is 5 people's WhatsApp scroll history. At 200+ relocations/month growing 20% QoQ, that's not a minor inefficiency — it's a structural ceiling. You cannot hire your way out of it (each new ops hire needs the same tribal knowledge transferred by hand), and you cannot automate any *individual* workflow (utilities, paperwork, etc.) in a way that's visible to the rest of the team without first having a shared source of truth. This is the "fix the foundation" move — it's the highest leverage because it's a *precondition* for the other two, not just a workflow alongside them. This is what I built (see Submission 2).

### #2: Utility setup automation
**Why #2:** this is the highest **volume**, most **rule-based** work in the system — 4 utilities × 200+ relocations/month = 800+ near-identical, city-specific but well-defined tasks. Unlike property shortlisting (which needs human judgment/relationship management) or paperwork (which depends on external govt timelines Ops doesn't control), utility setup is a checklist problem: given a city + move-in date, there is a *deterministic* list of forms, providers, and lead times. This is the workflow most ready to go from "ops person manually messages 4 providers" to "system auto-generates the right requests on the right timeline."

### #3: Address-change paperwork generation
**Why #3, not #2:** the *volume* is comparable to utilities, but the leverage is lower per hour invested, because a meaningful chunk of the timeline is outside QuickMove's control (bank processing, govt turnaround). Automating the *drafting* of forms/letters (AI is excellent at this — personalizing the same 5–6 templates per customer) still saves real ops time, but it doesn't remove external bottlenecks the way utility setup or the tracker does. Still very much worth building — just after the two above.

**What I didn't rank in the top 3, and why:** property shortlisting looks like the "sexy" one to automate (matching customers to listings), but it's the workflow most dependent on human relationship judgment and partner responsiveness — the failure mode there is a people problem, not a data problem, so software has less leverage there per hour of engineering time.

---

## 3. Metrics to define per workflow

**Housing (shortlisting → lease signed)**
- Time from requirement submission → first shortlist delivered (target: <48h)
- Time from shortlist → lease signed
- Partner response rate & response time, per city (surfaces which cities have weak partner coverage)
- % of shortlists that convert to a viewing / a lease (partner quality signal)

**Move logistics**
- Vendor on-time rate (per vendor, per city)
- % of moves with a documented inventory/valuables list (currently probably near 0%)
- Move-day incident rate (damage, delay, no-show)

**Utilities**
- Days-to-live per utility, per city (electricity/internet/gas/water separately — they have very different SLAs)
- % of relocations with all 4 utilities live before move-in date (this is the real customer-experience metric, not "did we submit the form")
- Old-address disconnection completion rate (the workflow most likely to be silently skipped)

**Paperwork**
- % of customers with all ID/bank updates completed within 30 days of move
- Time-to-completion by document type (bank vs govt ID — very different, shouldn't be averaged together)

**Post-move**
- Issue resolution time, first-response time
- NPS response rate (a low rate here is itself a signal ops isn't closing the loop)

**System-level (the ones nobody's tracking today)**
- **Ops load balance**: relocations per ops person, concurrent (this predicts burnout before it happens)
- **Playbook staleness**: days since a city's vendor list was last verified/updated
- **Handoff completeness**: when a relocation changes hands between ops staff, is there a written record, or does it move on trust?

---

## 4. Edge cases and failure modes most people would miss

1. **Timeline whiplash**: customer changes move-in date *after* utility disconnection has already been requested at the old address — creates either a gap (no power before move) or double billing. This requires utilities to be *linked* to move date changes, not scheduled once and forgotten.
2. **The circular dependency in paperwork**: banks often require proof of new address, but "proof of new address" (a utility bill) doesn't exist until utilities are *already* set up — so paperwork can't start until Phase 3 is partly done, but Ops usually treats Phase 3 and 4 as parallel tracks. Sequencing this wrong causes weeks of rejected bank forms.
3. **Partner go-dark risk**: a property partner in a city stops responding mid-negotiation, with no fallback partner pre-identified — customer's timeline silently slips and nobody notices until the customer complains.
4. **Tribal knowledge walkout**: an ops person leaves the company (resignation, leave) and their WhatsApp threads — the *only* record of in-flight relocations — leave with them, or at best get screenshotted badly.
5. **Multi-person ID mismatch**: a family relocating has multiple members (spouse, kids) each needing separate document updates on different external timelines — this is usually scoped as "one task" when it's actually N parallel sub-workflows.
6. **Physical-presence requirement collision**: a utility provider requires the customer's physical presence for installation, but the customer is still in the old city for a notice period at work — nobody checks for this conflict during scheduling.
7. **Playbook rot**: with 20% QoQ growth, city vendor lists change (a partner drops off, a new one comes on), but there's no versioning or "last verified" date — an ops person can be working off month-old, wrong information without knowing it.
8. **Silent customer churn**: a customer stops responding mid-process (common during a stressful move) — there's no automatic escalation trigger, so the relocation just... stalls, with no one flagged to check in.
9. **Weekend/holiday blindness**: government offices and some utility providers have city-specific closures that aren't in any shared calendar — timelines get built assuming 7-day availability that doesn't exist.
10. **Unwinding a cancellation**: if a customer cancels mid-relocation, there's no checklist for *un-booking* what's already been set in motion (mover deposits, partial utility applications) — this is a pure cost leak nobody's measuring.
11. **The "city not in our 8" case**: what happens when a lead comes in for a 9th city? Right now this likely gets handled ad hoc by whichever ops person picks it up, with no playbook — silently worse service, no one flagging it as an edge case.

---

## 5. What I'd build next (beyond this assignment's scope)
Once the tracker (Submission 2) exists as a system of record, the natural next moves are: (a) auto-generated city playbooks that flag staleness, (b) AI-drafted paperwork/customer messages personalized per relocation, (c) a lightweight WhatsApp-bot layer so ops doesn't have to leave the tool they already live in to update status.
