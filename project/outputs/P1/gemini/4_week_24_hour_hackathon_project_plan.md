---
title: "4-Week 24-Hour Mini Hackathon Execution Plan"
duration: "28 days prep (T-28 to T-0) + 24h live event + 7 days wrap-up (T+1 to T+7)"
format: "In-person (with documented online/hybrid operational fallbacks)"
target_participants: "40–60 participants (~12–16 teams of 3–4)"
status: "Draft / Ready for Customization"
---

# 4-Week 24-Hour Mini Hackathon Execution Plan

> **Internal Working Document:** Compatible with GitHub, Notion, and Obsidian. Check off tasks (`- [x]`) as completed. All inferred costs, legal policies, and venue rules are tagged with `[Assumption]` and must be verified locally before execution.

---

## 1. Executive Overview & Team Ownership (RACI)

### Event Snapshot
- **Format:** 24-hour in-person sprint (Software & AI Prototype focus)
- **Target Attendance:** 40–60 active participants (12–16 teams of 3–4 people)
- **Registration Target:** 75–90 confirmed RSVPs (accounts for expected 25–40% no-show rate)
- **Audience:** Students and early-career builders
- **Organizing Team:** 4 core roles (overlapping coverage for overnight shifts)
- **Budget Currency:** USD (`$`) `[Assumption]`

### Target Success Metrics (KPIs)
| Metric | Target | Measurement Method |
| :--- | :--- | :--- |
| **Check-in Show Rate** | $\ge 65\%$ of confirmed RSVPs | Registration sheet vs. badge scan at `T-0` |
| **Team Formation Rate** | $\ge 95\%$ of solo attendees placed | Team roster locked at Hour 2 |
| **Submission Completion** | $\ge 80\%$ of active teams submit | Valid Devpost/GitHub link by Hard Freeze |
| **Demo Timing Adherence** | $100\%$ finish within allotted block | Stage timer log vs. Run-of-Show |
| **Participant NPS** | $\ge +40$ | Post-event survey (`T+1` to `T+5`) |

### Key Planning Assumptions
- `[Assumption]` All participants are 18+ (if minors attend, signed parental consent forms and dedicated chaperone rules are required).
- `[Assumption]` Venue is provided free or at a heavily discounted rate by a university, coworking space, or sponsor.
- `[Assumption]` Venue permits 24-hour continuous occupancy, overnight sleeping bags/quiet zones, and complies with local fire code.
- `[Assumption]` Participants bring their own laptops, chargers, and adapters; event provides power strips, Wi-Fi, and meals.

### RACI Matrix
*Legend: **R** = Responsible (does the work), **A** = Accountable (final sign-off), **C** = Consulted, **I** = Informed.*

| Workstream | Lead Producer (`LP`) | Logistics & Venue (`LV`) | Tech, Judging & Mentors (`TJ`) | Comms, Sponsors & Community (`CS`) |
| :--- | :---: | :---: | :---: | :---: |
| **Scope, Budget & Risk** | **A/R** | C | C | C |
| **Venue, Overnight Clearance & Safety** | A | **R** | I | I |
| **Wi-Fi, Power & Backup Connectivity** | I | **R** | C | I |
| **Catering, Hydration & Dietary Mgmt** | A | **R** | I | I |
| **Rules, CoC, IP Policy & Legal** | **A/R** | C | C | I |
| **Submission Portal & Dev Infra** | I | I | **A/R** | I |
| **Mentor & Judge Recruitment/Briefing** | I | I | **A/R** | C |
| **Registration, Overbooking & Comms** | C | I | I | **A/R** |
| **Sponsorships, Prizes & Swag** | A | I | C | **R** |
| **Day-Of Run-of-Show & Stage Timing** | **A/R** | R | R | R |
| **Post-Event Wrap-Up & Metrics** | **A** | C | C | **R** |

---

## 2. Master 4-Week Task Plan (Weeks 1–4)

### Week 1: Foundation & Scope (`T-28` to `T-22`)
| Task ID | Status | Task | Owner | Due | Priority | Dependency | Definition of Done |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| `W1-01` | [ ] | Lock event date, theme, and target capacity (40–60 attendees) | `LP` | `T-28` | P0 | None | One-page brief approved by all 4 organizers |
| `W1-02` | [ ] | Finalize budget tier (Lean vs. Modest) and open expense tracker | `LP` | `T-27` | P0 | `W1-01` | Shared spreadsheet live with line-item caps |
| `W1-03` | [ ] | Secure venue booking with written 24-hour overnight occupancy clearance `[Assumption]` | `LV` | `T-26` | P0 | `W1-01` | Signed confirmation/email stating overnight access, HVAC, security, and max capacity |
| `W1-04` | [ ] | Conduct venue Wi-Fi stress-test and electrical circuit/outlet audit | `LV` | `T-25` | P0 | `W1-03` | Written report confirming DHCP pool size ($\ge 150$ IPs), Mbps down/up, and breaker map |
| `W1-05` | [ ] | Draft Code of Conduct, IP ownership rules, and pre-built code/AI policy `[Assumption]` | `LP` | `T-25` | P0 | `W1-01` | Published draft reviewed by all organizers |
| `W1-06` | [ ] | Build registration form (Luma/Eventbrite) with dietary, T-shirt, and age (18+) fields | `CS` | `T-24` | P0 | `W1-05` | Test registration completed; auto-confirmation email fires cleanly |
| `W1-07` | [ ] | Define sponsor ask deck (1-pager) and send outreach to 10–15 local tech/AI leads | `CS` | `T-24` | P1 | `W1-02` | 15 personalized outreach emails sent and logged in CRM tracker |
| `W1-08` | [ ] | Draft shortlist of 6–8 mentors and 4–5 judges (target: 4 mentors, 3 judges confirmed) | `TJ` | `T-23` | P0 | `W1-01` | Outreach sent with exact date, time slot, and judging rubric preview |
| `W1-09` | [ ] | Configure Discord/Slack workspace with channels (`#announcements`, `#team-formation`, `#help-desk`, `#submissions`) | `TJ` | `T-22` | P1 | `W1-01` | Bot permissions, roles (Organizer, Mentor, Judge, Hacker), and welcome message tested |

### Week 2: Launch & Confirmations (`T-21` to `T-15`)
| Task ID | Status | Task | Owner | Due | Priority | Dependency | Definition of Done |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| `W2-01` | [ ] | Launch public registration targeting 75–90 RSVPs (overbooking buffer for 25–40% no-show rate) | `CS` | `T-21` | P0 | `W1-06` | Live registration link distributed via campus clubs, Discord servers, and founder networks |
| `W2-02` | [ ] | Lock sponsor commitments and confirm prize pool / API credits | `CS` | `T-18` | P1 | `W1-07` | Written confirmation of cash/in-kind items and logos received |
| `W2-03` | [ ] | Confirm at least 3 judges and 4–6 technical mentors across overlapping shifts | `TJ` | `T-17` | P0 | `W1-08` | Calendar invites accepted for judging window and mentor office hours |
| `W2-04` | [ ] | Request catering quotes for 3 main meals + coffee + midnight snack (veg/vegan/halal/GF options) `[Assumption]` | `LV` | `T-16` | P0 | `W1-03` | 2+ itemized quotes received with confirmed late-night/early-morning delivery feasibility |
| `W2-05` | [ ] | Procure backup connectivity plan (dedicated 5G mobile hotspot + unlimited/high-cap data SIM) | `LV` | `T-16` | P0 | `W1-04` | Hardware reserved/tested at venue with speed test logged |
| `W2-06` | [ ] | Set up submission portal (Devpost, Taikai, or dedicated GitHub/Google Form fallback) | `TJ` | `T-15` | P0 | `W1-05` | Draft event live with required fields matching Section 5 rules |
| `W2-07` | [ ] | Review registration velocity; trigger second recruitment wave if $< 50$ RSVPs | `CS` | `T-15` | P1 | `W2-01` | RSVP count audited; waitlist enabled if $> 85$ RSVPs |

### Week 3: Logistics & Tech Readiness (`T-14` to `T-8`)
| Task ID | Status | Task | Owner | Due | Priority | Dependency | Definition of Done |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| `W3-01` | [ ] | Run end-to-end test submission on portal using a dummy team account | `TJ` | `T-14` | P0 | `W2-06` | Dummy repo, video, and pitch deck submitted, viewed, and scored by organizer |
| `W3-02` | [ ] | Publish mentor office-hours schedule and sign-up sheet (Calendly/Discord thread) | `TJ` | `T-13` | P1 | `W2-03` | Slots mapped across Hours 2–20 with no dead zones $> 2$ hours |
| `W3-03` | [ ] | Conduct 30-minute judge briefing call (rubric calibration, tie-breaker, demo timing) | `TJ` | `T-12` | P0 | `W2-03` | All confirmed judges attend or acknowledge recorded brief + rubric doc |
| `W3-04` | [ ] | Send RSVP confirmation blast requiring 1-click re-confirmation (prune ghost registrations) | `CS` | `T-11` | P0 | `W2-01` | Email sent; non-responders flagged for waitlist promotion at `T-8` |
| `W3-05` | [ ] | Finalize catering vendor selection and menu; hold final headcount for `T-7` | `LV` | `T-10` | P0 | `W2-04` | Deposit paid or PO issued; delivery times and campus gate access confirmed |
| `W3-06` | [ ] | Finalize floor plan (hacking zones, quiet/nap zone, food station, help desk, demo stage) | `LV` | `T-9` | P1 | `W1-04` | Annotated diagram shared with venue staff and organizing team |
| `W3-07` | [ ] | Close initial RSVPs, promote waitlist to hit 75–90 confirmed, and lock dietary counts | `CS` | `T-8` | P0 | `W3-04` | Final participant CSV exported with verified dietary restrictions |

### Week 4: Final Sprint (`T-7` to `T-0`)
| Task ID | Status | Task | Owner | Due | Priority | Dependency | Definition of Done |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| `W4-01` | [ ] | Submit final headcount and dietary breakdown to catering vendor (Hard Cutoff) | `LV` | `T-7` | P0 | `W3-07` | Vendor confirms order in writing; receipt archived |
| `W4-02` | [ ] | Send printables to print shop (name badges, directional signage, table numbers, QR posters) | `CS` | `T-6` | P1 | `W3-07` | Print order confirmed for pickup by `T-2` |
| `W4-03` | [ ] | Assemble Venue & Tech Kit (power strips, extension cords, gaffer tape, dongles, hotspot, first aid) | `LV` | `T-4` | P0 | `W2-05` | Physical box packed and verified against Section 7 checklist |
| `W4-04` | [ ] | Send `T-3` Participant Welcome Packet email (address, check-in window, schedule, Discord link, rules) | `CS` | `T-3` | P0 | `W3-06` | Delivered to all confirmed attendees; bounce list cleared |
| `W4-05` | [ ] | Assign overnight organizer shift rotation (minimum 2 organizers awake per shift) | `LP` | `T-2` | P0 | `W1-03` | Written shift table (e.g., 00:00–04:00, 04:00–08:00) accepted by all 4 organizers |
| `W4-06` | [ ] | Run full Opening Ceremony + Demo AV dry run on venue projector/mics (or test backup adapter kit) | `TJ` | `T-1` | P0 | `W4-03` | HDMI/USB-C adapters, audio output, slide clicker, and stage timer verified working |
| `W4-07` | [ ] | Execute `T-0` Go/No-Go checklist and open doors for check-in | `LP` | `T-0` | P0 | `W4-06` | Wi-Fi live, power strips taped down, check-in desk staffed, emergency contacts posted |

---

## 3. Week 4 Day-by-Day Countdown (`T-7` to `T-0`)

### `T-7` (Hard Cutoffs)
- [ ] Submit final catering headcount and allergen/dietary list; verify late-night delivery driver phone number.
- [ ] Confirm emergency contact numbers for venue security, facilities, and local non-emergency police/medical.
- [ ] Lock judging panel and backup judge contact.

### `T-5` (Print & Portal Check)
- [ ] Verify badge CSV formatting (First Name, Last Name, Pronouns optional, Dietary tag icon).
- [ ] Confirm Discord/Slack invite link does not expire and has no join limit.
- [ ] Re-verify API credits / sponsor promo codes work with a test account.

### `T-3` (Participant Communications)
- [ ] Send `T-3` Welcome Email: venue entrance instructions, parking/transit, packing list (laptop, charger, water bottle, jacket/sleeping bag), schedule, and Code of Conduct.
- [ ] Post `#announcements` pin in Discord/Slack with Wi-Fi SSID/password placeholder and submission portal URL.
- [ ] Send calendar reminder to mentors and judges with exact arrival times and parking instructions.

### `T-2` (Physical Assets & Shifts)
- [ ] Pick up printed badges, QR code posters, and directional signage.
- [ ] Charge backup 5G hotspot, portable power banks, and bluetooth speaker/timer.
- [ ] Confirm overnight shift schedule and caffeine/food plan for organizers.

### `T-1` (On-Site Pre-Flight)
- [ ] Pick up shelf-stable snacks, bottled water/electrolytes, coffee supplies, and trash bags.
- [ ] Confirm venue keycard/access code works for after-hours entry and exit.
- [ ] Test stage AV (projector, microphones, HDMI/USB-C dongles, timer display).

### `T-0 Morning` (Go/No-Go)
- [ ] Tape down all extension cords and power strips (zero trip hazards).
- [ ] Post physical Wi-Fi + QR Schedule + Emergency Contact sheets at every table cluster.
- [ ] Verify quiet/nap zone signage and clear pathway to fire exits.
- [ ] Run 5-minute organizer huddle: assign check-in roles, confirm first meal ETA.

---

## 4. 24-Hour Event-Day Run-of-Show

*Baseline assumes 10:00 AM Day 1 start through 10:00 AM Day 2 code freeze, followed by judging and teardown.*

### Verified Demo Timing Math
To guarantee the judging block finishes on schedule without rushing teams or judges, use this formula:

$$\text{Total Demo Time} = N \times (P + Q + B)$$

- **$N$** = Maximum expected submitting teams = **16 teams** (at 60 participants / 3–4 per team)
- **Format:** Single-track **Stage Pitch** (keeps energy high for 40–60 people; if $N > 16$, switch to Science-Fair Expo).
- **$P$** = Live Pitch / Demo = **3.0 minutes**
- **$Q$** = Judge Q&A = **1.5 minutes**
- **$B$** = Transition / HDMI swap / buffer = **0.5 minutes** (30 seconds)

$$\text{Total Demo Time} = 16 \times (3.0 + 1.5 + 0.5) = 16 \times 5.0 = \mathbf{80\text{ minutes}}$$

- **Allocated Run-of-Show Judging Block:** **90 minutes (`10:30`–`12:00`)**, leaving **10 minutes** of hard contingency buffer for AV hiccups or late speaker swaps.

### Hour-by-Hour Schedule
| Clock Time | Event Hour | Activity | Owner | Operational Notes |
| :--- | :---: | :--- | :---: | :--- |
| `08:30 – 09:30` | `T-1.5h` | Venue Setup & Power/Wi-Fi Test | `LV` | Tape cords, set check-in desk, brew coffee |
| `09:30 – 10:15` | `T-0.5h` | Participant Check-In & Badges | `CS` | Verify 18+ waiver, hand out Wi-Fi/packet, coffee |
| `10:15 – 10:45` | `H0.25` | Opening Ceremony & Rules Brief | `LP` | 10m welcome, 10m rules/rubric, 10m sponsor intro |
| `10:45 – 11:30` | `H0.75` | Team Formation Mixer | `TJ` | Speed-pitching for solo builders; lock teams by 11:30 |
| `11:30 – 13:00` | `H1.5` | **Hacking Block 1** | All | Organizers audit team roster & Discord handles |
| `13:00 – 14:00` | `H3.0` | **Lunch** + Hydration Check | `LV` | Label allergens clearly; keep lines moving from 2 sides |
| `14:00 – 17:00` | `H4.0` | **Hacking Block 2** + Mentor Round 1 | `TJ` | 15-min office-hours slots; focus on scope reduction |
| `17:00 – 19:00` | `H7.0` | **Hacking Block 3** | All | Restock water/snacks; confirm dinner delivery ETA |
| `19:00 – 20:00` | `H9.0` | **Dinner** | `LV` | Clear lunch trash bags; wipe high-traffic tables |
| `20:00 – 22:00` | `H10.0` | **Hacking Block 4** + Mentor Round 2 | `TJ` | Technical unblocking & API debugging |
| `22:00 – 00:00` | `H12.0` | **Hacking Block 5** + Midnight Setup | `LV` | Open Quiet/Nap Zone; dim non-work lights slightly |
| `00:00 – 00:30` | `H14.0` | **Midnight Snack** + Shift Swap 1 | `LV` / `LP` | Shift A (`LP`+`TJ`) rests 00:30–04:30; Shift B (`LV`+`CS`) on duty |
| `00:30 – 04:30` | `H14.5` | **Overnight Hacking Block 6** | Shift B | Patrol exits hourly; monitor noise, power, and health |
| `04:30 – 08:00` | `H18.5` | **Early Morning Hacking** + Shift Swap 2 | Shift A | Shift A on duty 04:30–08:30; brew fresh coffee at 06:30 |
| `08:00 – 09:00` | `H22.0` | **Breakfast** + **`-2h` Submission Ping** | `TJ` / `CS` | Discord + loud mic ping: "Create draft submission NOW" |
| `09:00 – 09:45` | `H23.0` | Final Polish + **`-1h` Submission Ping** | `TJ` | Mandatory check that repo links are public & accessible |
| `09:45 – 10:00` | `H23.75` | **`-15m` Final Warning** | `LP` | Countdown timer on main projector |
| `10:00` | **`H24.0`** | **HARD CODE FREEZE** | `LP` / `TJ` | Portal locked; verify submitted commit timestamps |
| `10:00 – 10:30` | `Post+0` | Demo Queue Setup & Judge Arrival | `TJ` | Lock speaking order; preload decks/AV check |
| `10:30 – 12:00` | `Post+0.5` | **Live Demos & Judging (16 Teams)** | `LP` / `TJ` | Strict 3m pitch + 1.5m Q&A + 0.5m swap (80m + 10m buffer) |
| `12:00 – 12:30` | `Post+2.0` | Judge Deliberation & Group Photo | `LP` / `CS` | Lock scores; organize audience choice vote if desired |
| `12:30 – 13:00` | `Post+2.5` | **Awards & Closing Ceremony** | `LP` | Announce winners, distribute prizes/certificates, thank sponsors |
| `13:00 – 14:00` | `Post+3.0` | **Teardown & Venue Handover** | `LV` | Coil cables, bag trash, photo-document clean venue |

---

## 5. Rules, Submission Workflow & Judging Rubric

### Core Rules
1. **Team Size:** 3–4 participants (solo or duo allowed only with organizer approval).
2. **Fresh Code Policy (Anti-Cheating):** All project code, designs, and assets must be created during the 24-hour hacking window. Standard open-source libraries, frameworks, and public APIs are permitted. Pre-built project scaffolds or recycled hackathon entries result in disqualification.
3. **AI Tool Usage Policy:** Generative AI coding assistants (Copilot, Cursor, Claude, ChatGPT, etc.) and LLM APIs **are permitted**. Teams must disclose major AI tools used in their `README.md` and understand their own code during judge Q&A.
4. **Code of Conduct:** Zero tolerance for harassment, discrimination, or sabotage. Violations trigger immediate removal without refund/prize eligibility.

### Submission Requirements (Due by `10:00` Hard Freeze)
Every team must submit **one** entry on the submission portal containing:
- [ ] **Project Title & 1-Line Pitch**
- [ ] **Public Code Repository URL** (GitHub/GitLab with commit history timestamped inside the 24h window and a brief `README.md` setup guide)
- [ ] **Live Demo OR 2-Minute Fallback Video** (Loom/YouTube unlisted) in case live Wi-Fi or local builds fail on stage
- [ ] **Optional Slide Deck** (PDF/Google Slides, max 5 slides)

### Weighted Judging Rubric (Total: 100%)
Each judge scores independently from **1 to 5** on each criterion.

| Criterion | Weight | `1` (Weak) | `3` (Solid) | `5` (Exceptional) |
| :--- | :---: | :--- | :--- | :--- |
| **Technical Execution** | **30%** | Hard-coded mockup; fails to run live | Core workflow works; minor bugs or rough edges | Impressive, working prototype with real integrations/depth |
| **Problem & Impact** | **25%** | Unclear problem or trivial novelty | Clear user need with reasonable solution | High-value, specific problem solved with measurable potential |
| **Innovation & Creativity** | **20%** | Direct clone of an existing common tool | Fresh angle or clever combination of APIs | Genuinely original approach or creative AI/software workflow |
| **Completeness & UX** | **15%** | Broken UI; impossible to navigate | Usable prototype demonstrating the main path | Polished, intuitive experience ready for immediate user testing |
| **Demo & Pitch Clarity** | **10%** | Over time; unclear what the product does | Clear explanation within time limit | Compelling live demo + crisp, accurate answers in Q&A |

### Tie-Breaker Procedure
1. Higher weighted score in **Technical Execution (30%)**.
2. If still tied, higher weighted score in **Problem & Impact (25%)**.
3. If still tied, instant 60-second **Judges' Majority Vote** during deliberation.

---

## 6. Budget Matrix (Lean vs. Modest Tier)

*All figures are estimates in USD (`$`) `[Assumption]` calculated for **50 active participants + 10 staff/mentors/judges = 60 total heads**.*

| Category | Itemized Basis / Unit Cost `[Assumption]` | Lean / Zero-Budget Tier | Modest Sponsored Tier | Notes |
| :--- | :--- | :---: | :---: | :--- |
| **Venue & AV** | University/partner space vs. coworking rental | $0 (Donated) | $400 | Assumes projector/mics included |
| **Power & Networking** | Power strips, tape, backup 5G SIM (`$50`) | $50 | $120 | Borrow strips from organizers in Lean tier |
| **Food & Coffee** | Lean: `$12`/head (pizza/snacks/drip coffee); Modest: `$35`/head (3 full meals + midnight + drinks) | $720 | $2,100 | Biggest variable cost; cap via catering cutoff |
| **Printing & Signage** | Badges, QR sheets, directional posters | $30 | $120 | Digital-only schedule reduces print spend |
| **Prizes & Swag** | Lean: API credits/certificates; Modest: `$600` cash/gear + `$250` stickers/basic shirts | $0 (In-kind) | $850 | Partner with sponsors for credits/swag |
| **Subtotal** | *Direct Operational Costs* | **$800** | **$3,590** | *Per-participant cost: `$13.33` vs. `$59.83`* |
| **Contingency (12%)** | Emergency cables, ice, extra UberEats buffer | **$96** | **$431** | Do not pre-allocate to swag or prizes |
| **Grand Total** | **Estimated All-In Budget** | **$896** | **$4,021** | *Verify local currency & tax rates* |

---

## 7. Day-Of Operational Checklists

### Venue & Tech Kit (`LV` / `TJ`)
- [ ] 10–15 heavy-duty power strips (surge-protected) + 4–6 extension cords (25ft+)
- [ ] 2 rolls of gaffer tape (to secure floor cables without residue)
- [ ] HDMI, USB-C to HDMI, DisplayPort, and Apple Lightning/USB-C adapters (2+ of each)
- [ ] Backup 5G mobile hotspot (fully charged + charging cable + tested data SIM)
- [ ] Clicker / presenter remote + spare AAA batteries
- [ ] Printed directional signs, table numbers, QR schedule posters, and Wi-Fi tent cards
- [ ] Masking tape, sharpies, scissors, zip ties, whiteboard markers

### Participant Welcome Packet (`CS`)
- [ ] Venue Wi-Fi network name (SSID) and password
- [ ] Direct links to Discord/Slack, Submission Portal, and Live Schedule
- [ ] On-site organizer phone number(s) and Help Desk location
- [ ] Building emergency exits, security desk number, and nearest hospital address
- [ ] Summary of Code of Conduct, Wi-Fi etiquette (no heavy torrents/downloads), and quiet-zone hours

### Food & Overnight Safety (`LV`)
- [ ] Allergen labels printed and placed in front of every dish (Vegan, Vegetarian, GF, Nuts, Dairy)
- [ ] Continuous water refill station + electrolyte packets + paper cups
- [ ] Quiet / Nap Zone designated with posted "No Calls / Low Voice" signage
- [ ] Basic first-aid kit (band-aids, pain relievers, antiseptic wipes, cough drops)
- [ ] After-hours venue security phone number posted at the Help Desk
- [ ] Flashlight / headlamp for overnight perimeter checks

---

## 8. Risk Register (10 Real Failure Modes)

| Risk | Likelihood | Impact | Trigger Signal | Preventive Action | Live Fallback & Owner |
| :--- | :---: | :---: | :--- | :--- | :--- |
| **1. Wi-Fi Saturation / Drop** | High | High | Latency spikes; >10 attendees report disconnects | Audit DHCP pool (`W1-04`); ban large downloads; keep videos off Wi-Fi | Activate backup 5G hotspot for judging stage & submission upload desk (`LV`/`TJ`) |
| **2. Tripped Circuits / No Outlets** | Medium | High | Breaker trips or sparks at table cluster | Map circuits (`W1-04`); spread high-draw laptops across separate outlets | Redistribute power strips to working circuits; call facilities immediately (`LV`) |
| **3. Late Catering / Wrong Dietary** | Medium | Medium | Vendor >20 min late or missing vegan/GF boxes | Confirm delivery ETA morning-of; reserve 10% buffer | Order backup pizzas/salads via delivery app using Contingency budget (`LV`) |
| **4. Submission Portal Crash** | Low | Critical | 500 errors or slow uploads during final hour | Run test submission (`W3-01`); ping `-2h` and `-1h` to create drafts early | Open Google Form fallback collecting GitHub URL + Loom link (`TJ`) |
| **5. Overnight Lockout / Security** | Low | Critical | Badge stops opening doors after 22:00 | Written 24h access clearance (`W1-03`); test keycard at `T-1` | Keep 1 organizer inside to let people in; escalate to 24/7 campus security (`LV`) |
| **6. High No-Show Rate (>40%)** | High | Medium | <35 attendees checked in by `10:15` | Overbook RSVPs to 75–90 (`W2-01`); require `T-11` re-confirmation | Collapse team size target to 2–3; keep energy high & re-time judging block (`LP`) |
| **7. Judge / Mentor Cancellation** | Medium | Medium | Email/text cancellation <24h before event | Recruit 1 backup judge & overlapping mentor shifts (`W2-03`) | Promote senior mentor or Lead Producer to judge panel (`TJ`) |
| **8. Team Dispute / CoC Incident** | Low | High | Complaint received at Help Desk or Discord | Enforce clear CoC & team-split rules at Opening Ceremony | Separate parties immediately; mediate privately; remove violator if needed (`LP`) |
| **9. Demo AV / Laptop Failure** | High | Medium | Team laptop fails to mirror to projector | Test adapters (`W4-06`); require 2-min fallback video on submission | Play fallback video from organizer laptop or swap to backup HDMI machine (`TJ`) |
| **10. Organizer Burnout / Sleep Gap** | High | Medium | Single organizer awake >18h straight | Hard shift rotation (`W4-05`): minimum 2 organizers resting while 2 patrol | Pause non-essential tasks; rely on Discord announcements for quiet hours (`LP`) |

---

## 9. Post-Event Wrap-Up (`T+1` to `T+7`)

| Task ID | Status | Task | Owner | Due | Priority | Definition of Done |
| :--- | :---: | :--- | :---: | :---: | :---: | :--- |
| `P-01` | [ ] | Send post-event thank-you email with feedback survey (NPS + 3 open questions) | `CS` | `T+1` | P0 | Sent to all checked-in participants, mentors, and judges |
| `P-02` | [ ] | Verify and publish winning project links + event photos (confirm photo consent) | `CS` | `T+2` | P1 | Recap post live on LinkedIn/X/Discord with credited repos |
| `P-03` | [ ] | Distribute prizes, digital certificates, and sponsor promo codes | `LP` | `T+3` | P0 | All winning teams confirm receipt via email |
| `P-04` | [ ] | Send sponsor thank-you brief (attendance, submissions, NPS, top project highlights) | `CS` | `T+4` | P1 | Personalized 1-page PDF/email sent to each sponsor |
| `P-05` | [ ] | Reconcile all receipts, reimburse organizers, and close budget tracker | `LP` | `T+5` | P0 | Final actuals vs. budget variance documented at `$0` outstanding owed |
| `P-06` | [ ] | Hold 45-minute internal retrospective (What worked / What broke / Keep-Change-Drop) | All | `T+7` | P1 | Retro notes saved inside this repo/doc for the next cohort |