---
title: "4-Week 24-Hour Hackathon Project Plan"
duration: "28 days prep (T-28 to T-0) + 24h live + 7 days wrap-up (T+1 to T+7)"
format: "In-person (hybrid/online fallbacks noted where operationally critical)"
target_participants: "40–60 participants (~12–16 teams of 3–4)"
status: "Draft v1.0 — ready for organizer review"
---

# 4-Week 24-Hour Hackathon Project Plan

> **How to use this file:** Copy into GitHub/Notion/Obsidian. Tick `- [ ]` boxes as tasks complete. `T-X` = days before event day (`T-0`). `T+X` = days after. Items marked `[Assumption]` are inferred and must be verified for your venue/region.

---

## 1. Executive Overview & Team Ownership (RACI)

### 1.1 Event Snapshot

| Field | Value |
|---|---|
| Event name | `[Assumption]` "MiniHack 24" (replace with working title) |
| Format | In-person, 24-hour overnight hackathon |
| Target size | 40–60 participants; 12–16 teams of 3–4 |
| Audience | Students and early-career builders |
| Theme | General software/AI prototype (open track) |
| Organizing team | 4 core organizers (roles may overlap if team is smaller) |
| Budget tier | Lean / low-budget; modest sponsored tier compared |
| Prep window | T-28 to T-0 (28 days) |
| Live event | 24 hours (T-0 09:00 to T+1 09:00) `[Assumption]` |
| Wrap-up | T+1 to T+7 |
| Currency | USD `[Assumption]` — replace with local currency |

### 1.2 Realistic Success Metrics

| Metric | Target | How measured |
|---|---|---|
| Registration-to-check-in show rate | 65–75% (plan for 25–40% no-show) | Check-in count ÷ confirmed registrations |
| Team formation completion | ≥90% of attendees in a team by T-0 11:00 | Team roster sheet |
| Submission completion rate | ≥85% of formed teams submit before hard freeze | Submission portal export |
| Demo timing adherence | ≥90% of demos within allotted slot; judging block ends on time | Timekeeper log |
| Participant NPS | ≥40 | Post-event survey (T+1 to T+3) |
| Incident count (CoC/safety) | 0 serious; all reports acknowledged <15 min | Incident log |
| Mentor utilization | ≥60% of teams book ≥1 mentor slot | Office-hours sign-up sheet |

### 1.3 Key Planning Assumptions

- `[Assumption]` Venue is a university/co-working space with overnight access permission; fire code and security rules must be confirmed in writing by T-21.
- `[Assumption]` Participants are 18+; if minors attend, guardian consent and overnight supervision policy are required (confirm by T-21).
- `[Assumption]` Venue provides basic Wi-Fi and power; organizer supplies extension cords, power strips, and a backup hotspot.
- `[Assumption]` No venue fee (sponsored/donated space); if a fee applies, add to budget line 1.
- `[Assumption]` Prizes are non-cash or modest cash/gift cards; check local tax/legal rules for prize distribution.
- `[Assumption]` All participants bring laptops; organizers provide limited loaner dongles/adapters only.
- `[Assumption]` Food is ordered after final RSVP cutoff (T-5) to minimize waste and dietary errors.

### 1.4 RACI Matrix

**Roles:** **LP** = Lead Producer; **LV** = Logistics & Venue; **TJ** = Tech/Judging & Mentors; **CS** = Comms/Sponsors & Community.
**R** = Responsible (does the work); **A** = Accountable (final call); **C** = Consulted; **I** = Informed.

| Workstream | LP | LV | TJ | CS |
|---|---|---|---|---|
| Scope, theme, rules, CoC & IP policy | A/R | C | C | C |
| Venue booking, overnight clearance, fire code | C | A/R | I | I |
| Budget & sponsorship | A | C | I | R |
| Registration & participant comms | I | I | C | A/R |
| Wi-Fi/power capacity & backup connectivity | I | A/R | C | I |
| Submission portal & test run | C | I | A/R | I |
| Mentor recruitment & office hours | I | I | A/R | C |
| Judge recruitment, briefing, rubric | A | I | R | C |
| Catering & dietary cutoff | C | A/R | I | I |
| Run-of-show & timekeeping | A/R | C | C | C |
| Day-of operations & staff rotation | A | R | R | R |
| Risk register & go/no-go | A/R | C | C | C |
| Post-event wrap-up & sponsor thank-you | A | C | C | R |

---

## 2. Master 4-Week Task Plan (Weeks 1–4)

**Priority legend:** P0 = blocks event; P1 = needed for quality; P2 = nice-to-have.
**Status:** `[ ]` = open, `[x]` = done.

### Week 1: Foundation & Scope [T-28 to T-22]

| Task ID | Status | Task | Owner | Due | Priority | Dependency | Definition of Done |
|---|---|---|---|---|---|---|---|
| W1-01 | [ ] | Lock event date, 24h window, and venue shortlist (2–3 options) | LP | T-28 | P0 | — | Date and 3 venue options documented in shared tracker |
| W1-02 | [ ] | Define theme, tracks, eligibility, and team size (3–4) | LP | T-27 | P0 | W1-01 | One-page scope doc approved by all 4 organizers |
| W1-03 | [ ] | Draft Code of Conduct and IP/ownership rules | LP | T-27 | P0 | W1-02 | CoC + IP policy published in shared drive; all organizers sign off |
| W1-04 | [ ] | Confirm venue booking and request overnight access in writing | LV | T-26 | P0 | W1-01 | Signed venue agreement or written email confirmation on file |
| W1-05 | [ ] | Confirm fire code, max occupancy, security contact, and overnight rules | LV | T-25 | P0 | W1-04 | Written venue checklist with occupancy cap and emergency contact |
| W1-06 | [ ] | Set budget baseline (lean vs. modest tier) and approval threshold | LP | T-25 | P0 | W1-02 | Budget matrix v1 approved; contingency % set (10–15%) |
| W1-07 | [ ] | Build sponsorship one-pager and target list (10–15 prospects) | CS | T-24 | P1 | W1-06 | One-pager PDF + prospect sheet with contact status |
| W1-08 | [ ] | Create registration form (demographics, dietary, skills, CoC acceptance) | CS | T-24 | P0 | W1-03 | Form live; test submission received and logged |
| W1-09 | [ ] | Set up shared workspace (GitHub/Notion/Obsidian) and file structure | LP | T-23 | P1 | W1-02 | Workspace link shared; all organizers can edit |
| W1-10 | [ ] | Draft run-of-show v0 (24h skeleton) and demo math | LP | T-23 | P1 | W1-02 | Skeleton schedule with judging block formula documented |
| W1-11 | [ ] | Identify 8–12 mentor candidates and 4–6 judge candidates | TJ | T-22 | P1 | W1-02 | Candidate list with contact status and availability |
| W1-12 | [ ] | Draft risk register v1 (10+ risks) | LP | T-22 | P1 | W1-04 | Risk table with owners and triggers in shared workspace |

### Week 2: Launch & Confirmations [T-21 to T-15]

| Task ID | Status | Task | Owner | Due | Priority | Dependency | Definition of Done |
|---|---|---|---|---|---|---|---|
| W2-01 | [ ] | Launch registration and publish event page | CS | T-21 | P0 | W1-08 | Public page live; registration link shared in 3+ channels |
| W2-02 | [ ] | Confirm overnight venue clearance and security handoff procedure | LV | T-21 | P0 | W1-05 | Written security contact + handoff time confirmed |
| W2-03 | [ ] | Confirm minors policy and consent form (if applicable) | LP | T-21 | P0 | W1-03 | Policy documented; consent form drafted or "18+ only" stated |
| W2-04 | [ ] | Send sponsor outreach to top 10 prospects | CS | T-20 | P1 | W1-07 | 10 emails sent; tracker updated with sent dates |
| W2-05 | [ ] | Recruit and confirm 4–6 judges (backup list of 2) | TJ | T-19 | P0 | W1-11 | Judge confirmations in writing; backup names listed |
| W2-06 | [ ] | Recruit and confirm 8–12 mentors with shift availability | TJ | T-19 | P0 | W1-11 | Mentor roster with time slots; 2 backups confirmed |
| W2-07 | [ ] | Set up submission portal (repo/video/demo fields) | TJ | T-18 | P0 | W1-02 | Portal live; test submission by organizer completed |
| W2-08 | [ ] | Finalize judging rubric (100% weighted) and score sheet | TJ | T-18 | P0 | W2-07 | Rubric published; score sheet tested by 2 organizers |
| W2-09 | [ ] | Confirm AV needs with venue (projector, mics, screen, sound) | LV | T-17 | P0 | W1-04 | AV checklist signed off; backup plan for AV failure noted |
| W2-10 | [ ] | Run Wi-Fi/power capacity check with venue IT | LV | T-17 | P0 | W1-04 | Written capacity estimate (devices, outlets, bandwidth) + gap list |
| W2-11 | [ ] | Order/borrow power strips, extension cords, tape, dongles | LV | T-16 | P0 | W2-10 | Kit list purchased/borrowed with receipts or loan log |
| W2-12 | [ ] | Send registration reminder + overbooking guidance (target 1.3–1.4× capacity) | CS | T-15 | P1 | W2-01 | Reminder sent; registration cap set to 1.3–1.4× target |
| W2-13 | [ ] | Confirm backup hotspot / secondary connectivity plan | LV | T-15 | P1 | W2-10 | Hotspot device or phone plan confirmed; failover steps documented |

### Week 3: Logistics & Tech Readiness [T-14 to T-8]

| Task ID | Status | Task | Owner | Due | Priority | Dependency | Definition of Done |
|---|---|---|---|---|---|---|---|
| W3-01 | [ ] | Publish participant welcome packet v1 (Wi-Fi, schedule, rules, contacts) | CS | T-14 | P1 | W2-01 | Packet PDF/link shared; includes emergency contacts and channels |
| W3-02 | [ ] | Set up Discord/Slack channels (announcements, help, mentors, submissions) | CS | T-14 | P1 | W2-01 | Channels created; invite link tested by 2 organizers |
| W3-03 | [ ] | Finalize mentor office-hours schedule and booking method | TJ | T-13 | P0 | W2-06 | Schedule published; booking sheet live with 2-hour blocks |
| W3-04 | [ ] | Run submission portal end-to-end test (submit, edit, export) | TJ | T-13 | P0 | W2-07 | Test submission exported; edge cases (late edit, missing video) documented |
| W3-05 | [ ] | Confirm catering vendor, menu, allergens, and dietary cutoff date | LV | T-12 | P0 | W1-06 | Vendor confirmed in writing; dietary cutoff set at T-5 |
| W3-06 | [ ] | Print signage, badges, team table cards, and schedule posters | LV | T-12 | P1 | W2-01 | Print order placed; pickup date confirmed (T-2) |
| W3-07 | [ ] | Draft judge briefing pack (rubric, timing, tie-breaker, CoC) | TJ | T-11 | P0 | W2-08 | Pack reviewed by LP; judge briefing meeting scheduled T-2 |
| W3-08 | [ ] | Confirm overnight staff shift rotation (2 organizers awake at all times) | LP | T-11 | P0 | W2-02 | Shift table published; each organizer confirms their slots |
| W3-09 | [ ] | Finalize run-of-show v1 with demo math and buffer | LP | T-10 | P0 | W1-10 | Run-of-show v1 approved; demo formula verified |
| W3-10 | [ ] | Send dietary and accessibility reminder to registrants | CS | T-10 | P1 | W3-05 | Reminder sent; responses logged by T-5 cutoff |
| W3-11 | [ ] | Build day-of operational checklists (venue/tech, welcome, food/safety) | LV | T-9 | P1 | W2-11 | Checklists in shared workspace; items assigned |
| W3-12 | [ ] | Confirm prize/sponsor commitments and delivery dates | CS | T-9 | P1 | W2-04 | Written commitments; prizes received or pickup scheduled T-2 |
| W3-13 | [ ] | Test backup connectivity failover (hotspot + venue Wi-Fi) | LV | T-8 | P1 | W2-13 | Failover test logged; who-does-what documented |
| W3-14 | [ ] | Send judge briefing invite and rubric preview | TJ | T-8 | P1 | W3-07 | Invite sent; 80%+ judges confirm attendance |

### Week 4: Final Sprint [T-7 to T-0]

| Task ID | Status | Task | Owner | Due | Priority | Dependency | Definition of Done |
|---|---|---|---|---|---|---|---|
| W4-01 | [ ] | Send final logistics email (schedule, what to bring, venue access, CoC) | CS | T-7 | P0 | W3-01 | Email sent to all confirmed registrants; opened rate tracked |
| W4-02 | [ ] | Close dietary changes and send final catering count | LV | T-5 | P0 | W3-05 | Final count + allergen list sent to vendor; confirmation received |
| W4-03 | [ ] | Finalize team formation plan (mixer format, table assignments) | LP | T-5 | P1 | W3-09 | Mixer script + table map drafted |
| W4-04 | [ ] | Confirm final judge and mentor attendance; activate backups if needed | TJ | T-4 | P0 | W3-14 | Final roster locked; backups notified |
| W4-05 | [ ] | Pick up print materials, badges, signage | LV | T-3 | P1 | W3-06 | Materials in organizer possession; count verified |
| W4-06 | [ ] | Run judge briefing dry run (rubric, timing, tie-breaker) | TJ | T-2 | P0 | W3-07 | All judges briefed; questions logged; score sheet finalized |
| W4-07 | [ ] | Run full tech dry run: projector, mics, portal, timer, backup hotspot | LV | T-2 | P0 | W3-04 | Dry run checklist passed; failures fixed or fallback assigned |
| W4-08 | [ ] | Print final run-of-show, checklists, and emergency contact sheet | LP | T-2 | P0 | W3-09 | Printables in folder; one copy per organizer |
| W4-09 | [ ] | Send T-1 reminder (arrival time, what to bring, Wi-Fi, CoC) | CS | T-1 | P0 | W4-01 | Reminder sent; final headcount estimate logged |
| W4-10 | [ ] | Confirm catering delivery time and overnight snack drop-off | LV | T-1 | P0 | W4-02 | Vendor confirms delivery window in writing |
| W4-11 | [ ] | Run go/no-go check: venue, Wi-Fi, catering, judges, portal, staff | LP | T-1 | P0 | W4-07 | Go/no-go checklist signed; fallbacks assigned for any "no" |
| W4-12 | [ ] | Pack organizer day-of kit (printables, cables, first-aid, tape, signs) | LV | T-1 | P0 | W4-08 | Kit packed and inventoried; stored for T-0 morning |
| W4-13 | [ ] | Send T-0 morning reminder with check-in time and venue entrance | CS | T-0 07:00 | P0 | W4-09 | Reminder sent; Discord/Slack pinned message updated |
| W4-14 | [ ] | Execute T-0 setup and opening (see Section 4) | LP | T-0 08:00 | P0 | W4-11 | Setup checklist complete by 08:45; doors open 09:00 |

---

## 3. Week 4 Day-by-Day Countdown (T-7 to T-0)

### T-7 — Final Logistics Email
- [ ] Send final logistics email (schedule, what to bring, venue access, CoC link, emergency contact).
- [ ] Pin message in Discord/Slack with schedule and Wi-Fi instructions.
- [ ] Confirm registration list and flag anyone missing CoC acceptance.

### T-5 — Catering & Dietary Cutoff
- [ ] Close dietary changes; send final count + allergen list to vendor.
- [ ] Get written vendor confirmation of delivery window and contact.
- [ ] Finalize team formation mixer script and table map.

### T-3 — Print Pickup & Materials
- [ ] Pick up badges, signage, team table cards, schedule posters.
- [ ] Verify counts against registration list; print 10% extras.
- [ ] Pack printables into labeled folders (one per organizer).

### T-2 — Dry Runs
- [ ] Run judge briefing dry run; confirm rubric, timing, tie-breaker.
- [ ] Run full tech dry run: projector, mics, portal, timer, backup hotspot.
- [ ] Print final run-of-show, checklists, emergency contact sheet.
- [ ] Confirm final judge/mentor roster; activate backups if any cancellation.

### T-1 — Go/No-Go
- [ ] Confirm catering delivery time and overnight snack drop-off.
- [ ] Run go/no-go checklist: venue, Wi-Fi, catering, judges, portal, staff rotation.
- [ ] Assign fallbacks for any "no" item; record in risk log.
- [ ] Pack organizer day-of kit; inventory against checklist.
- [ ] Send T-1 reminder (arrival time, what to bring, Wi-Fi, CoC).

### T-0 Morning — Setup & Doors
- [ ] Arrive at venue 08:00; run venue/tech setup checklist.
- [ ] Test Wi-Fi, power strips, projector, mics, timer, portal.
- [ ] Set up check-in table, badges, signage, team formation area.
- [ ] Post Wi-Fi and schedule in Discord/Slack; send T-0 reminder at 07:00.
- [ ] Go/no-go huddle at 08:45; doors open 09:00.

---

## 4. 24-Hour Event-Day Run-of-Show

**Event window:** T-0 09:00 to T+1 09:00. `[Assumption]` Venue allows overnight access and teardown until T+1 11:00.

### 4.1 Demo Math Verification

**Formula:** `Total judging time = Teams × (Pitch + Q&A + Transition) + Buffer`

- Team count: 12–16 teams (use **16 max** for worst-case math).
- Format: **Stage pitch** = 3 min pitch + 2 min Q&A + 1 min transition = **6 min/team**.
- 16 teams × 6 min = **96 min**.
- Add 15 min judge deliberation + 10 min buffer = **121 min total**.
- **Judging block allotted: 2h 15m (135 min)** → fits with 14 min spare.
- **Science-fair expo fallback:** 16 teams × 4 min per judge visit + 20 min deliberation = 84 min; use if stage AV fails or teams exceed 16.

> **Rule:** If confirmed teams >16, switch to expo format or cap stage pitch at 2 min + 1 min Q&A (16 × 4 = 64 min + 25 min = 89 min).

### 4.2 Hour-by-Hour Schedule

| Time | Duration | Block | Owner | Notes / Definition of Done |
|---|---|---|---|---|
| T-0 08:00 | 60m | Organizer setup | LV | Venue/tech checklist complete by 08:45 |
| T-0 09:00 | 45m | Check-in & badge pickup | CS | 80% of expected attendees checked in by 09:45 |
| T-0 09:45 | 20m | Welcome + CoC + rules briefing | LP | CoC and IP policy read aloud; questions logged |
| T-0 10:05 | 40m | Team formation mixer | LP | ≥90% of attendees in a team by 10:45 |
| T-0 10:45 | 15m | Theme/track overview + mentor intro | TJ | Mentor office-hours booking link shared |
| T-0 11:00 | 4h | Hacking block 1 | TJ | Mentor rounds at 12:00 and 14:00; water station checked |
| T-0 12:00 | 60m | Lunch (staggered by team) | LV | Allergen labels visible; dietary meals separated |
| T-0 13:00 | 3h | Hacking block 1 continues | TJ | Mentor rounds continue; help desk staffed |
| T-0 16:00 | 15m | Checkpoint announcement | LP | Remind teams: submission portal fields and deadline |
| T-0 16:15 | 3h45m | Hacking block 2 | TJ | Mentor rounds at 17:00 and 19:00 |
| T-0 18:00 | 60m | Dinner | LV | Dietary meals separated; water refilled |
| T-0 19:00 | 3h | Hacking block 2 continues | TJ | Quiet/nap zone opens at 22:00 |
| T-0 22:00 | 30m | Midnight snack + hydration check | LV | Snack distributed; water stations restocked |
| T-0 22:30 | 8h30m | Overnight hacking | LP/LV | 2 organizers awake at all times; shift table followed |
| T-0 23:00 | 15m | Submission portal reminder (-10h) | TJ | Announcement posted in Discord/Slack |
| T+1 05:00 | 15m | Submission portal warning (-4h) | TJ | Announcement posted; teams confirm portal access |
| T+1 07:00 | 15m | Submission warning (-2h) | TJ | Announcement posted; help desk staffed for upload issues |
| T+1 08:00 | 15m | Submission warning (-1h) | TJ | Announcement posted; backup upload method ready |
| T+1 08:45 | 15m | Final warning (-15m) | TJ | Announcement posted; timer visible on screen |
| T+1 09:00 | — | **Hard code freeze** | TJ | Portal closes; late submissions logged but not judged |
| T+1 09:00 | 30m | Judge calibration + submission export | TJ | Score sheets distributed; export verified |
| T+1 09:30 | 2h15m | Judging block (stage pitch) | TJ | 16 teams × 6 min = 96 min + 15 min deliberation + buffer |
| T+1 11:45 | 20m | Judge deliberation + tie-breaker | TJ | Winner list signed by 2 judges |
| T+1 12:05 | 20m | Awards + closing remarks | LP | Prizes/certificates distributed; thank-you to sponsors |
| T+1 12:25 | 35m | Teardown & cleanup | LV | Venue checklist signed; trash removed; lost-and-found boxed |
| T+1 13:00 | — | Venue handoff | LV | Keys/access returned; security contact notified |

### 4.3 Overnight Staff Shift Rotation

| Shift | Awake organizers | Backup contact | Handoff check |
|---|---|---|---|
| 22:00–02:00 | LP + LV | TJ on call | Water/snack restock; quiet zone check |
| 02:00–06:00 | TJ + CS | LP on call | Headcount check; security check; portal status |
| 06:00–09:00 | LP + TJ | LV on call | Breakfast setup; submission warnings; judge arrival |

---

## 5. Rules, Submission Workflow & Judging Rubric

### 5.1 Submission Rules (publish in welcome packet and opening ceremony)

- **Repo:** Public or organizer-accessible repo with README (project name, team, setup, demo link).
- **Demo:** Live demo or 2–3 min recorded video if live demo is unstable.
- **Video:** Optional but recommended; max 3 minutes; must show working prototype.
- **Pre-built code:** Allowed only if clearly disclosed in README; core hack must be built during the 24h window.
- **AI tools:** Allowed; disclose tools used in README. No fully pre-generated project submitted as new work.
- **Submission deadline:** Hard freeze at T+1 09:00; portal timestamps are authoritative.
- **Late policy:** Late submissions logged but not judged; organizer discretion only for portal failure with screenshot proof.
- **Tie-breaker:** (1) Higher score on "Working Prototype"; (2) higher score on "Impact"; (3) judge panel vote; (4) Lead Producer decides.
- **CoC:** Violations reported to any organizer; acknowledgment <15 min; serious incidents may lead to disqualification. `[Assumption]` Follow venue and local legal requirements.

### 5.2 Judging Rubric (100% weighted)

| Criterion | Weight | 1 — Poor | 3 — Solid | 5 — Excellent |
|---|---|---|---|---|
| Working Prototype | 30% | Static mockup or broken demo | Core flow works with minor issues | End-to-end demo works reliably; edge cases handled |
| Technical Execution | 20% | Minimal code; unclear architecture | Reasonable stack; readable repo | Clean architecture; thoughtful tradeoffs; reproducible setup |
| Impact & Relevance | 20% | No clear problem or user | Clear problem; plausible user | Compelling problem; validated need; clear next step |
| Innovation & Creativity | 15% | Generic tutorial clone | Fresh angle on known problem | Novel approach or surprising use of tech |
| Presentation & Demo | 10% | Unclear; over time; no demo | Clear pitch; demo shown | Crisp story; live demo; strong Q&A |
| Use of AI Tools (disclosed) | 5% | No disclosure or misuse | Tools disclosed; appropriate use | Thoughtful use; clear human contribution |
| **Total** | **100%** | | | |

**Scoring anchors:** Judges score each criterion 1–5; weighted total = Σ(score × weight). Two judges per team where possible; average scores; tie-breaker per 5.1.

---

## 6. Budget Matrix (Lean vs. Modest Tier)

**Currency:** USD `[Assumption]`. **Unit cost assumptions:** 50 participants + 8 organizers/mentors/judges = **58 people**. Lean tier assumes donated venue, basic AV, and minimal prizes. Modest tier assumes modest sponsorship.

| Line item | Unit assumption | Lean tier | Modest tier | Notes |
|---|---|---|---|---|
| Venue / AV | `[Assumption]` $0 donated vs. $500 sponsored | $0 | $500 | Confirm venue fee and AV rental in writing |
| Power / networking extras | $80 lean / $180 modest | $80 | $180 | Power strips, extension cords, tape, backup hotspot |
| Food / coffee / midnight snacks | $12/person lean; $22/person modest × 58 | $696 | $1,276 | Order after T-5 dietary cutoff; include allergens |
| Printing / signage / badges | $60 lean / $120 modest | $60 | $120 | Badges, signs, table cards, schedule posters |
| Prizes / swag | $150 lean / $600 modest | $150 | $600 | `[Assumption]` Check tax/legal rules for prizes |
| Contingency buffer (10–15%) | 12% of subtotal | $118 | $321 | Use for late catering, extra cords, emergency prints |
| **Total** | | **$1,104** | **$2,997** | Round up to nearest $50 for approval |

> **Note:** Lean tier assumes no venue fee and minimal prizes. If venue fee applies, add it to line 1 and recalculate contingency.

---

## 7. Day-Of Operational Checklists

### 7.1 Venue & Tech Kit

- [ ] Extension cords (≥10) and power strips (≥8) labeled and packed.
- [ ] Gaffer tape (2 rolls), cable ties, and labels for chargers.
- [ ] Dongles/adapters: USB-C, HDMI, mini-DP, and 2 spare laptop chargers.
- [ ] Backup hotspot device charged + phone hotspot plan confirmed.
- [ ] Projector, screen, 2 mics, speaker, and backup audio cable tested.
- [ ] Timer/clock visible on stage and in Discord/Slack.
- [ ] Signage: check-in, team tables, quiet zone, food allergens, emergency exit.
- [ ] First-aid kit and fire extinguisher location confirmed.
- [ ] Lost-and-found box and trash bags.

### 7.2 Participant Welcome Packet

- [ ] Wi-Fi network name + password (and backup network).
- [ ] Full schedule and submission deadline (T+1 09:00 hard freeze).
- [ ] Emergency contacts: 2 organizer phone numbers + venue security.
- [ ] Rules: CoC, IP policy, AI tool disclosure, pre-built code policy.
- [ ] Discord/Slack channels: announcements, help, mentors, submissions.
- [ ] Venue map: bathrooms, quiet/nap zone, water stations, exits.
- [ ] What to bring: laptop, charger, adapter, student ID if required.

### 7.3 Food & Overnight Safety

- [ ] Allergen labels on every food item; dietary meals separated and labeled.
- [ ] Water stations refilled at 12:00, 18:00, 22:00, 02:00, 06:00.
- [ ] Quiet/nap zone designated and signposted; lights dimmed.
- [ ] Security contact posted at check-in and in Discord/Slack.
- [ ] First-aid kit accessible; one organizer trained in basic first aid `[Assumption]`.
- [ ] Overnight headcount check at 02:00 and 06:00.
- [ ] Incident log started; any CoC report acknowledged <15 min.

---

## 8. Risk Register (10+ Real Failure Modes)

| Risk | Likelihood | Impact | Trigger Signal | Preventive Action | Live Fallback & Owner |
|---|---|---|---|---|---|
| Wi-Fi saturation | High | High | Slow uploads; portal timeouts | Capacity check T-17; wired backup; limit video uploads | Switch to hotspot; stagger uploads; TJ owns |
| Tripped circuits / insufficient outlets | Medium | High | Breakers trip; teams share outlets | Power audit T-17; labeled power strips; separate circuits | Move teams to backup outlets; LV owns |
| Late catering or wrong dietary counts | Medium | Medium | Vendor no-show at delivery time | Confirm T-1; final count T-5; backup snack plan | Call backup vendor; distribute emergency snacks; LV owns |
| Submission portal crash near deadline | Medium | High | 500 errors; slow load at -1h | Test T-13; export backup; alternate upload form | Switch to backup form/email; TJ owns |
| Overnight venue lockout / security issue | Low | High | Security denies access; alarm triggers | Written clearance T-21; security contact posted | Call venue contact; move to backup room; LV owns |
| High no-show rate (>40%) | Medium | Medium | Check-in <60% at 09:45 | Overbook 1.3–1.4×; waitlist; reminder T-1 | Merge small teams; adjust demo math; LP owns |
| Judge/mentor cancellation | Medium | Medium | Confirmation missing at T-4 | Backup list of 2 judges/mentors | Activate backup; adjust rubric coverage; TJ owns |
| Team dispute / CoC incident | Low | High | Report to organizer; escalation | CoC read aloud; incident log; 2 organizers on call | Separate parties; document; disqualify if needed; LP owns |
| AV failure during demos | Medium | High | No projector/sound at judging | Dry run T-2; backup cables/mic | Switch to expo format; use laptop screens; LV owns |
| Organizer burnout / sleep coverage | Medium | High | Missed shift; fatigue signs | Shift table T-11; 2 awake at all times | Call backup organizer; shorten shift; LP owns |
| Power outage | Low | High | Lights/outlets off | Backup hotspot; flashlights; venue contact | Pause event; notify participants; LV owns |
| Registration spam / fake signups | Low | Medium | Duplicate emails; no-shows | CoC acceptance; confirmation email; manual review | Remove duplicates; cap waitlist; CS owns |

---

## 9. Post-Event Wrap-Up (T+1 to T+7)

| Task ID | Status | Task | Owner | Due | Definition of Done |
|---|---|---|---|---|---|
| P-01 | [ ] | Distribute winner prizes and certificates | CS | T+2 | Winners confirmed received; photos/logged |
| P-02 | [ ] | Send feedback survey (NPS, food, mentors, timing) | CS | T+2 | Survey sent; target ≥40% response by T+5 |
| P-03 | [ ] | Publish public recap + photo album (with consent) | CS | T+4 | Recap posted; photos consent-checked |
| P-04 | [ ] | Send sponsor thank-you with metrics (attendance, demos, reach) | CS | T+5 | Thank-you sent; metrics sheet attached |
| P-05 | [ ] | Reconcile budget and receipts; close contingency | LP | T+5 | Budget actuals vs. plan documented; variance explained |
| P-06 | [ ] | Collect and archive submissions, score sheets, and judge notes | TJ | T+5 | Archive link shared; access restricted to organizers |
| P-07 | [ ] | Run internal retrospective (what worked, what broke, next time) | LP | T+7 | Retro doc with 5 action items and owners |
| P-08 | [ ] | Update risk register and runbook with lessons learned | LP | T+7 | Updated file committed to shared workspace |
| P-09 | [ ] | Return borrowed equipment and venue keys | LV | T+3 | Loan log closed; venue confirms handoff |
| P-10 | [ ] | Send participant thank-you + link to photos/recap | CS | T+5 | Email sent; Discord/Slack archived |

---

*End of plan. Review all `[Assumption]` items before locking the budget and venue agreements.*