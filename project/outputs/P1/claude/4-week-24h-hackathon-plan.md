---
title: "24-Hour Mini Hackathon: 4-Week Project Plan"
duration: "28 days prep (T-28 to T-0) + 24 h hacking window + 7 days wrap-up (T+1 to T+7)"
format: "In-person, overnight; online fallbacks only where operationally critical"
target_participants: "40-60 attendees (12-16 teams of 3-4); registration overbooked for 25-40% no-show"
status: draft
---

# 24-Hour Mini Hackathon: 4-Week Project Plan

> **Conventions.** `T-X` = X days before event day (Saturday, `T-0`). `H+n` = n hours after hacking starts (Sat 11:00). Owners: **LP** = Lead Producer, **LV** = Logistics & Venue, **TJ** = Tech/Judging & Mentors, **CS** = Comms/Sponsors & Community. Currency: USD `[Assumption]`. Anything tagged `[Assumption]` is inferred and must be verified before it is treated as fact.

---

## 1. Executive Overview & Team Ownership (RACI)

### 1.1 Event Snapshot

| Item | Value |
|---|---|
| Hacking window | Sat 11:00 → Sun 11:00 (exactly 24 h); code freeze Sun 11:00 |
| Organizer on-site envelope | Sat 07:30 → Sun 16:30 (about 33 h, shift-rotated) |
| Venue | One indoor venue with overnight access, capacity ≥ 70 `[Assumption: campus or community hall]` |
| Participants | On-site cap 64; expected 48-60 attendees; 12-18 teams (design capacity: 18 teams, see 4.2) |
| Team size | 3-4 (solo/duo discouraged; mixer pairs them) |
| Theme | General software/AI prototype (no tracks) |
| Judging | 6 panel judges (3 expo zones × 2) + 2 reserve; 8 mentors |
| Budget tier | Lean baseline committed; Modest only if sponsor trigger is met (Section 6) |
| Fallback (hybrid) | Remote judge/mentor via video call only; participants must be on-site |

### 1.2 Overbooking Funnel (single source of numbers used everywhere)

| Stage | Count | Rule |
|---|---:|---|
| Applications | 80-100 (cap 100) | Registration open T-21 → T-10 |
| Accepted (T-9) | 80 | Remainder go to waitlist in application order |
| Reconfirmed (deadline T-7 18:00) | about 68 expected (85%) | Unconfirmed seats released; waitlist wave 24 h window closes T-6 18:00 |
| On-site cap | 64 | Reconfirmed beyond 64 become standby (admitted at 10:00 Sat for no-shows) |
| Expected check-in | 56-58 (88-90% of 64) | Overall show/accepted ≈ 70% (30% no-show; planning band 25-40%) |
| Worst case (40% no-show) | 48 attendees → 12 teams | Still viable; demo math covers 10-18 teams |
| Catering headcount (per meal) | 70 | `ceil(0.9 × 64) = 58` participants + 4 organizers + 8 mentors/judges |

### 1.3 Success Metrics

| Metric | Target | Measured by |
|---|---|---|
| Show rate (check-ins ÷ accepted) | ≥ 60%; ≥ 85% of reconfirmed | Check-in scanner export |
| Team formation by 11:00 Sat | ≥ 90% of check-ins on a team of 3-4 | Mixer sign-up sheet |
| Submission completion rate | ≥ 80% of registered teams submit a valid entry by freeze | Portal export vs. 16:00 team list |
| Demo timing adherence | Expo ends ≤ 12:35; finals start ≤ 13:20; awards start ≤ 14:15 | Timekeeper log |
| Participant NPS | ≥ +40 with ≥ 50% survey response | Post-event survey |
| Judge/mentor show rate | ≥ 85% of confirmed | Check-in sheet |
| Budget variance | Actuals within ±10% of chosen tier total | Reconciliation sheet |
| Safety | 0 unresolved CoC or medical incidents at close | Incident log |

### 1.4 Key Planning Assumptions

- `[Assumption]` Venue grants overnight access Sat 07:30 → Sun 17:00 and allows outside catering; confirmed in writing by T-24 (W1-08).
- `[Assumption]` Overnight fire-code occupancy permits ≥ 70 people sleeping/working after hours; venue provides written confirmation.
- `[Assumption]` Age policy is 18+ only; minors would require guardian consent and are out of scope.
- `[Assumption]` Power: 64 laptops × 65 W + extras ≈ 5 kW peak; local circuits are 230 V/16 A (need ≥ 3 independent circuits) or 120 V/15 A (need ≥ 4).
- `[Assumption]` Venue Wi-Fi can deliver ≥ 150 Mbps shared and ≥ 3 access points; otherwise the backup plan in W3-06 becomes primary.
- `[Assumption]` Submission portal is a free stack (Google Form + GitHub org template repo).
- `[Assumption]` Judges and mentors volunteer without fees.

### 1.5 RACI (R = Responsible, A = Accountable, C = Consulted, I = Informed)

| Workstream | LP | LV | TJ | CS |
|---|:-:|:-:|:-:|:-:|
| Charter, scope, success metrics | A/R | C | C | C |
| Budget & tier decision | A/R | C | I | C |
| Venue & overnight clearance | C | A/R | C | I |
| Registration, waitlist & roster | A | I | I | R |
| Comms & community growth | C | I | C | A/R |
| Sponsors & in-kind | C | I | I | A/R |
| Wi-Fi, networking & submission portal | I | C | A/R | I |
| Power, equipment & venue kit | I | A/R | C | I |
| Rules, Code of Conduct & safety | A/R | C | C | C |
| Judges, rubric & scoring | C | I | A/R | C |
| Mentors | I | I | A/R | C |
| Food, catering & dietary | I | A/R | I | C |
| Printables & signage | I | C | I | A/R |
| Run-of-show & overnight staffing | A | R | R | R |
| Post-event wrap-up | A | R | R | R |

---

## 2. Master 4-Week Task Plan

### Week 1: Foundation & Scope [T-28 to T-22]

| Task ID | Status | Task | Owner | Due | Priority | Dependency | Definition of Done |
|---|:-:|---|:-:|:-:|:-:|---|---|
| W1-01 | [ ] | Write the one-page event charter: date, 24 h clock (Sat 11:00 → Sun 11:00), capacity 64, theme, success metrics | LP | T-28 | P0 | — | Charter committed to repo/Notion and approved in writing by all 4 organizers |
| W1-02 | [ ] | Build budget v1 with Lean and Modest columns using Section 6 line items | LP | T-27 | P0 | W1-01 | Sheet totals match Section 6 within 5%; every line has an owner |
| W1-03 | [ ] | Shortlist 3 venues and request written answers on overnight access (≥ 33 h), occupancy ≥ 70, outside catering, after-hours security, quiet hours, cost | LV | T-27 | P0 | W1-01 | 3 written replies logged in a ranked comparison table |
| W1-04 | [ ] | Send 15 judge invitations (target 8 confirmed: 6 panel + 2 reserve) with the Sun 11:00-15:00 window | TJ | T-26 | P1 | W1-01 | 15 invites sent; tracker lists name, status, reply date |
| W1-05 | [ ] | Walk the top venue and map outlets, circuits, fire exits, nap/quiet room and overnight door access | LV | T-26 | P0 | W1-03 | Floor plan saved; usable power ≥ 5 kW across ≥ 3 independent circuits confirmed, or a shortfall plan logged `[Assumption: 230 V/16 A]` |
| W1-06 | [ ] | Measure venue Wi-Fi at 3 points and request AP count and uplink capacity | TJ | T-26 | P0 | W1-03 | Speed tests (down/up/latency) logged; gap vs. 150 Mbps target recorded |
| W1-07 | [ ] | Draft Code of Conduct, 3-step incident procedure, IP clause (teams keep ownership) and photo-consent wording | LP | T-25 | P0 | W1-01 | 2-page doc with a named reporting contact and phone; venue contact has reviewed it |
| W1-08 | [ ] | Sign the venue agreement with written overnight clearance | LV | T-24 | P0 | W1-05, W1-06 | Signed document on file quoting Sat 07:30 → Sun 17:00 access, capacity and security contact |
| W1-09 | [ ] | Define the age policy: 18+ only, or guardian-consent form for 16-17 `[Assumption: 18+ only]` | LP | T-24 | P1 | W1-07 | Policy sentence added to FAQ and registration form |
| W1-10 | [ ] | Write build rules: pre-built code policy, AI-tool policy, team size 3-4, eligibility | TJ | T-24 | P0 | W1-01 | 1-page rules doc reviewed by LP |
| W1-11 | [ ] | Draft a one-page sponsor prospectus with Lean vs. Modest asks and deliverables | CS | T-24 | P1 | W1-02 | PDF exported; both ask tiers priced from Section 6 |
| W1-12 | [ ] | Draft judging rubric v1 and submission requirements | TJ | T-23 | P0 | W1-10 | Rubric weights sum to 100%; requirement list ready to build the portal |
| W1-13 | [ ] | Send 12 mentor invitations (target 8 confirmed) | TJ | T-23 | P1 | W1-01 | 12 invites sent; tracker created |
| W1-14 | [ ] | Build the registration form and landing page (dates, venue, CoC, age policy, dietary, consent) | CS | T-22 | P0 | W1-07, W1-08, W1-10 | Form tested on mobile with 3 test entries; page staged but not public |
| W1-15 | [ ] | Create the Discord (or Slack) server and GitHub org with channels and roles | CS | T-22 | P1 | W1-01 | Channels `#announcements #find-a-team #mentor-help #submissions` live; invite link works |
| W1-16 | [ ] | Send 20 sponsor/in-kind outreach emails using the prospectus | CS | T-22 | P1 | W1-11 | 20 sends logged with reply tracker |
| W1-17 | [ ] | Set budget guardrails: Lean committed; upgrade to Modest only if ≥ $3,750 sponsor cash/in-kind is committed by T-15 | LP | T-22 | P0 | W1-02, W1-08 | Rule written into the charter; venue cost reflected in the sheet |

### Week 2: Launch & Confirmations [T-21 to T-15]

| Task ID | Status | Task | Owner | Due | Priority | Dependency | Definition of Done |
|---|:-:|---|:-:|:-:|:-:|---|---|
| W2-01 | [ ] | Publish the landing page and open registration (cap 100 applications) | CS | T-21 | P0 | W1-14, W1-15 | Public URL live; test application received; CoC linked |
| W2-02 | [ ] | Send launch messages to 13 named channels: 8 student clubs, 3 Discord servers, 2 faculty mailing lists, each with its own UTM link | CS | T-21 | P0 | W2-01 | 13 sends logged with timestamps and UTM links |
| W2-03 | [ ] | Draft the overbooking/waitlist policy and 4 email templates (accept, reconfirm, waitlist, release) | LP | T-20 | P0 | W1-01 | Policy page matches Section 1.2 numbers; 4 templates approved |
| W2-04 | [ ] | Confirm in writing that the venue's insurance covers an overnight event `[Assumption: venue policy applies]` | LV | T-19 | P0 | W1-08 | Written confirmation on file, or a one-day event insurance quote logged |
| W2-05 | [ ] | Request 2 catering quotes covering 6 meal events, with final-headcount cutoff terms | LV | T-19 | P0 | W1-08 | 2 written quotes state price per head, dietary options, delivery windows and cutoff ≥ 72 h before |
| W2-06 | [ ] | Choose the submission stack and define the submission template (repo URL, demo URL, 2-min video, description, AI-use disclosure) | TJ | T-19 | P0 | W1-12 | Stack named; field list approved by LP |
| W2-07 | [ ] | Check registration at T-18: ≥ 40 applications, else send a second push to 6 targeted communities | CS | T-18 | P1 | W2-02 | Count logged; second push sent same day if below 40 |
| W2-08 | [ ] | Publish the participant FAQ and Code of Conduct page | CS | T-18 | P1 | W1-07, W2-01 | FAQ covers sleeping, food, Wi-Fi, rules, AI policy; page live |
| W2-09 | [ ] | Write Run-of-Show v1 using Section 4 as the base | LP | T-17 | P0 | W1-08 | Time-stamped schedule shared with all organizers |
| W2-10 | [ ] | Build the submission portal MVP (form + template repo) | TJ | T-17 | P0 | W2-06 | A test team can submit end to end in < 5 min |
| W2-11 | [ ] | Follow up with all sponsor leads who replied or stayed silent | CS | T-17 | P1 | W1-16 | Each lead marked committed, declined or no reply; commitments valued in USD |
| W2-12 | [ ] | Get written venue-IT commitments: dedicated SSID, ≥ 3 APs, no captive portal, common dev ports open | TJ | T-16 | P0 | W1-06, W1-08 | Written reply received; gaps listed for W3-06 |
| W2-13 | [ ] | Define the overnight access protocol: wristbands, re-entry rule, security contact, lockout plan | LV | T-16 | P0 | W1-08, W2-04 | 1-page protocol signed off by venue security contact |
| W2-14 | [ ] | Confirm ≥ 6 panel judges + 2 reserve for Sun 11:00-15:00 | TJ | T-16 | P0 | W1-04, W1-12 | 8 written confirmations; each judge has declared conflicts of interest |
| W2-15 | [ ] | Confirm ≥ 8 mentors and publish the slot grid for 3 mentor rounds | TJ | T-16 | P1 | W1-13, W2-09 | 8 written confirmations; each mentor assigned to ≥ 1 round |
| W2-16 | [ ] | Decide the budget tier: Modest only if ≥ $3,750 sponsor cash/in-kind is committed | LP | T-15 | P0 | W2-11, W1-17 | Decision logged with commitment total; budget sheet updated |
| W2-17 | [ ] | Check registration at T-15: ≥ 80 applications, else run an emergency push to 10 additional communities | CS | T-15 | P0 | W2-07 | Count logged; emergency push sent same day if below 80 |

### Week 3: Logistics & Tech Readiness [T-14 to T-8]

| Task ID | Status | Task | Owner | Due | Priority | Dependency | Definition of Done |
|---|:-:|---|:-:|:-:|:-:|---|---|
| W3-01 | [ ] | Sign sponsor agreements or in-kind letters and issue invoices | CS | T-14 | P1 | W2-16 | Each commitment documented with amount, deliverables and payment date |
| W3-02 | [ ] | Order or borrow the power and network kit listed in Section 7 | LV | T-13 | P0 | W2-16, W1-05 | Quantities ordered/borrowed; receipts or loan emails on file |
| W3-03 | [ ] | Finalize the rubric and scoring sheet with weighted formula | TJ | T-12 | P0 | W1-12, W2-14 | A test row reproduces the 100-point maximum; judges have view access |
| W3-04 | [ ] | Run the submission portal test with 3 dummy teams (mobile upload, broken link, late edit) | TJ | T-12 | P0 | W2-10 | All 3 test entries pass; failure log is empty; email fallback documented |
| W3-05 | [ ] | Load-test on-site Wi-Fi with 25 devices streaming and pushing to GitHub | TJ | T-11 | P0 | W2-12 | Per-device throughput logged; ≥ 1.5 Mbps each sustained 15 min, else gap list produced |
| W3-06 | [ ] | Secure backup connectivity: 2 hotspot data plans and 1 spare travel router | TJ | T-10 | P0 | W3-05 | Devices in hand and tested; SSIDs/passwords stored in the ops sheet |
| W3-07 | [ ] | Close registration at 23:59 and export applications | CS | T-10 | P0 | W2-17 | Form closed; export saved with timestamp |
| W3-08 | [ ] | Sign the catering order with a variable headcount range (60-72) and the final-headcount cutoff set at T-5 | LV | T-10 | P0 | W2-05, W2-16 | Signed order lists 6 delivery slots and cutoff date |
| W3-09 | [ ] | Accept 80 applicants, notify the waitlist, and send reconfirmation + dietary + team-status form (deadline T-7 18:00) | CS | T-9 | P0 | W3-07, W2-03 | 80 acceptance emails and all waitlist notices sent; form link tested |
| W3-10 | [ ] | Send the judge and mentor briefing packs v1 (schedule, rubric, expectations) | TJ | T-9 | P1 | W3-03, W2-15 | Every confirmed judge and mentor acknowledges receipt |
| W3-11 | [ ] | Design printables: badges, schedule card, Wi-Fi card, CoC card, signage | CS | T-8 | P1 | W2-09 | Print-ready PDFs created; names left blank until roster freeze |
| W3-12 | [ ] | Publish the overnight staff shift schedule (Section 4 blocks) | LP | T-8 | P0 | W2-09, W2-13 | All 4 organizers sign off; each has ≥ 4 h of protected rest |
| W3-13 | [ ] | Assign judges to 3 expo zones and prepare scoring sheets per zone | TJ | T-8 | P0 | W3-03 | Zone map and judge-to-zone table shared; reserve judges named |
| W3-14 | [ ] | Assemble the first-aid kit and list emergency contacts and the nearest hospital | LV | T-8 | P1 | W2-13 | Kit checked against list; contacts on a printable card |
| W3-15 | [ ] | Send reconfirmation reminder #1 and open `#find-a-team` with mixer instructions | CS | T-8 | P1 | W3-09 | Reminder sent to all unconfirmed; channel pinned message live |

### Week 4: Final Sprint [T-7 to T-0]

| Task ID | Status | Task | Owner | Due | Priority | Dependency | Definition of Done |
|---|:-:|---|:-:|:-:|:-:|---|---|
| W4-01 | [ ] | Close reconfirmation at 18:00, release unconfirmed seats and send the waitlist wave (24 h window to T-6 18:00) | CS | T-7 | P0 | W3-09, W3-15 | Release and waitlist emails sent; roster v0 exported |
| W4-02 | [ ] | Close the waitlist wave at T-6 18:00 (final RSVP cutoff) and freeze roster v1; trigger an emergency recruit if reconfirmed < 54 | CS | T-6 | P0 | W4-01 | Roster v1 frozen at ≤ 64 with dietary and team data; emergency recruit sent only if needed |
| W4-03 | [ ] | Submit the final catering headcount (70 per meal, midnight snack 64) with dietary breakdown | LV | T-5 | P0 | W4-02, W3-08 | Written confirmation from the caterer including allergen labels and delivery slots |
| W4-04 | [ ] | Place the print order for badges, schedule cards and signage using roster v1 | CS | T-5 | P0 | W4-02, W3-11 | Print shop confirms 86 badges and pickup on T-3 |
| W4-05 | [ ] | Run a second portal rehearsal with the final template repo and a 10-submission burst | TJ | T-5 | P0 | W3-04 | 10 submissions accepted in < 5 min; backup email route verified |
| W4-06 | [ ] | Collect printed materials and verify counts | CS | T-3 | P1 | W4-04 | Badge count = 86; schedule cards ≥ 80; signage sheet ticked |
| W4-07 | [ ] | Hold a 30-min judge briefing call on rubric, anchors, conflicts and zone rules | TJ | T-3 | P0 | W3-10, W3-13 | ≥ 7 of 8 judges attended or watched the recording |
| W4-08 | [ ] | Hold a mentor briefing and publish the slot board for rounds 1-3 | TJ | T-3 | P1 | W3-10 | Slot board live; ≥ 7 of 8 mentors acknowledged |
| W4-09 | [ ] | Send Logistics Email #2: schedule, transport, what to bring, Wi-Fi note, CoC reminder | CS | T-3 | P0 | W4-02 | Sent to all roster v1 and standby; open rate logged |
| W4-10 | [ ] | Run Go/No-Go #1 against the checklist (venue, catering, ≥ 48 reconfirmed, ≥ 6 judges, portal, Wi-Fi) | LP | T-3 | P0 | W4-03, W4-05, W2-14, W3-05 | Decision logged; any red item has an owner and a T-1 deadline |
| W4-11 | [ ] | Dry-run AV and the 3 expo zones plus the finals stage on site `[Assumption: venue access on T-2 evening]` | TJ | T-2 | P0 | W3-13, W4-05 | Mics, projector, HDMI/USB-C, zone layout and Wi-Fi checked; issues fixed or assigned |
| W4-12 | [ ] | Pack the venue and tech kit and tick every line in Section 7 | LV | T-2 | P0 | W3-02, W3-06, W3-14 | Checklist 100% ticked; kit staged for Sat 07:30 |
| W4-13 | [ ] | Rehearse the overnight access and lockout protocol with venue security | LV | T-2 | P0 | W2-13 | Security contact confirms door plan, re-entry procedure and phone line |
| W4-14 | [ ] | Reconfirm catering delivery times and driver phone numbers for all 6 slots | LV | T-1 | P0 | W4-03 | Caterer replies with a written confirmation of slots |
| W4-15 | [ ] | Send the T-1 reminder with check-in QR, walk-in/standby rule and arrival time | CS | T-1 | P0 | W4-09 | Sent to roster and standby; QR scans in a test |
| W4-16 | [ ] | Set up the check-in kit: roster, QR scanner, standby list, sorted badges | CS | T-1 | P0 | W4-06 | Dry-run check-in of 5 people takes < 2 min each |
| W4-17 | [ ] | Run Go/No-Go #2 and print run-of-show and role cards | LP | T-1 | P0 | W4-10, W4-14, W4-16, W4-13 | Go decision logged; 8 printed run-of-show copies |
| W4-18 | [ ] | Run T-0 setup and the 08:30 final go/no-go; open doors at 09:00 | LP | T-0 | P0 | W4-17, W4-12 | Doors open 09:00; Wi-Fi, power, food and check-in confirmed working |

---

## 3. Week 4 Day-by-Day Countdown (T-7 to T-0)

### T-7
- [ ] Close reconfirmation at 18:00, release unconfirmed seats, send waitlist wave (W4-01)
- [ ] Share that the **final RSVP cutoff is T-6 18:00** (waitlist wave closes) in the waitlist email
- [ ] Confirm the printable designs have no open edits (W3-11)
- [ ] Check that all 8 judges and 8 mentors have the briefing pack (W3-10)

### T-5
- [ ] Verify roster v1 is frozen at ≤ 64 (W4-02, completed T-6 18:00); if reconfirmed < 54, emergency recruit sent
- [ ] Submit final catering headcount (70 per meal, snack 64) and dietary breakdown (W4-03)
- [ ] Place print order for 86 badges, schedule cards, signage (W4-04)
- [ ] Rehearse submission portal with a 10-entry burst (W4-05)

### T-3
- [ ] Collect printing and tick the counts (W4-06)
- [ ] Hold judge briefing call (W4-07) and mentor briefing (W4-08)
- [ ] Send Logistics Email #2 (W4-09)
- [ ] Run Go/No-Go #1 (W4-10)

### T-2
- [ ] Dry-run AV, expo zones and finals stage on site (W4-11)
- [ ] Pack and tick the venue and tech kit (W4-12)
- [ ] Rehearse the overnight access protocol with security (W4-13)

### T-1
- [ ] Reconfirm all 6 catering delivery slots (W4-14)
- [ ] Send the T-1 reminder with check-in QR (W4-15)
- [ ] Set up the check-in kit and test 5 check-ins (W4-16)
- [ ] Run Go/No-Go #2 and print run-of-show and role cards (W4-17)
- [ ] Charge hotspots, mics and phones; set Sat alarms for 06:30

### T-0 Morning
- [ ] 07:30 Arrive, run the Section 7 kit checklist and place signage
- [ ] 08:00 Test Wi-Fi with 10 devices, projector, and mics; verify outlets in every row
- [ ] 08:30 Final go/no-go; breakfast arrives; check-in station live (W4-18)
- [ ] 08:45 Brief security contact, first-aid owner and one-line CoC reporting plan
- [ ] 09:00 Open doors

---

## 4. 24-Hour Event-Day Run-of-Show

### 4.1 Schedule (Sat = Day 1, Sun = Day 2)

| Clock | H-hour | Block | What happens | Owner |
|---|:-:|---|---|:-:|
| Sat 07:30 | H-3.5 | Setup | Staff arrive; run Section 7 kit list; place signage; test Wi-Fi, projector, mics | LV/TJ |
| Sat 08:30 | H-2.5 | Go/No-Go | Final go/no-go; breakfast arrives; check-in station goes live | LP |
| Sat 09:00 | H-2 | Check-in + breakfast | Doors open; badges, wristbands, allergen table; breakfast until 10:00 | CS |
| Sat 10:00 | H-1 | Standby release | Admit standby/walk-ins up to cap 64; close reserved-seat check-in | CS |
| Sat 10:00 | H-1 | Team formation mixer | 30-min mixer with skill cards; goal: all check-ins on 3-4 person teams | CS |
| Sat 10:30 | H-0.5 | Opening ceremony | 30 min: welcome 5, CoC & safety 5, rules & submission 8, prizes 4, judges & mentors 5, logistics 3 | LP |
| Sat 11:00 | H+0 | **Hacking starts** | Clock on screen; portal opens for project registration | LP |
| Sat 13:00 | H+2 | Lunch | Lunch 13:00-14:00; hacking continues | LV |
| Sat 13:30 | H+2.5 | Mentor round 1 | 13:30-15:30; idea validation; 15-min bookable slots | TJ |
| Sat 16:00 | H+5 | Project registration lock | Teams register name + 2-line pitch; **final team count N** fixed; zones assigned | TJ |
| Sat 17:30 | H+6.5 | Micro-session | 15 min: how to demo + submission walkthrough | TJ |
| Sat 19:00 | H+8 | Dinner | Dinner 19:00-20:00 | LV |
| Sat 20:00 | H+9 | Shift block 1 starts | LP + TJ on floor; LV + CS rest until 00:00 | LP |
| Sat 20:30 | H+9.5 | Mentor round 2 | 20:30-22:30; technical unblock | TJ |
| Sat 22:00 | H+11 | Quiet hours | Music off; nap zone lights down; hourly security sweep begins (logged) | LV |
| Sun 00:00 | H+13 | Midnight snack | 00:00-01:00; LV + CS return to floor | LV |
| Sun 00:30 | H+13.5 | Shift block 2 | LV + CS on floor; LP + TJ sleep 00:30-04:30 | LV |
| Sun 03:00 | H+16 | Morale check | Hot drinks refill; nap-zone headcount; water stations restocked | CS |
| Sun 04:30 | H+17.5 | Shift block 3 | LP + TJ on floor; LV + CS rest 04:30-07:30 | LP |
| Sun 07:30 | H+20.5 | Breakfast | 07:30-08:30; LV + CS back on floor; all 4 organizers on-site by 08:00 | LV |
| Sun 07:30 | H+20.5 | Mentor round 3 | 07:30-09:30; demo and pitch coaching | TJ |
| Sun 09:00 | H+22 | **Submission ping -2h** | Discord + screen banner: portal closes 11:00 | TJ |
| Sun 10:00 | H+23 | **Submission ping -1h** | Banner + email; 2-min video fallback reminder | TJ |
| Sun 10:45 | H+23.75 | **Submission ping -15m** | "Submit now, fix later"; staff walk the floor | TJ |
| Sun 11:00 | H+24 | **Hard code freeze** | Portal closes; commits after 11:00 not judged | TJ |
| Sun 11:00 | H+24 | Verification + expo setup | 11:00-11:30 check repo access, timestamps, demo links; teams set up tables 11:10-11:30 | TJ |
| Sun 11:30 | H+24.5 | Round 1: Expo | 11:30-12:30; 3 zones × 2 judges (math in 4.2) | TJ |
| Sun 12:30 | H+25.5 | Lunch + shortlist | Lunch 12:30-13:15; judges deliberate 12:30-13:00 and pick 4 finalists | TJ |
| Sun 13:00 | H+26 | Finalist notice | Announce finalists; stage tech check 13:00-13:15 | LP |
| Sun 13:15 | H+26.25 | Finals | 13:15-13:50; stage pitches; People's Choice voting open 11:30-13:50 | LP |
| Sun 13:50 | H+26.8 | Final deliberation | 13:50-14:10; tally scores and People's Choice | TJ |
| Sun 14:10 | H+27.2 | Awards | 14:10-14:40 | LP |
| Sun 14:40 | H+27.7 | Closing | Survey QR (5 min), group photo, sponsor thanks until 15:00 | CS |
| Sun 15:00 | H+28 | Teardown | 15:00-16:30; cleanup, lost and found, return borrowed gear | LV |
| Sun 16:30 | H+29.5 | Handover | Venue walkthrough sign-off; 15-min staff hot-wash; ride plan for each organizer `[Assumption: venue booked to 17:00]` | LP |

### 4.2 Demo Math (judging block fit)

**Formulas** (Expo round):

- `Slot S = P + Q + T`, where P = demo minutes, Q = Q&A minutes, T = scoring + changeover minutes
- `Teams per zone = ceil(N / Z)`, where N = teams, Z = zones
- `Expo time = ceil(N / Z) × S`
- Constraint: `Expo time ≤ Block − Buffer`

**Inputs:** P = 4, Q = 2, T = 2 → **S = 8 min**; Z = 3 zones; Block = 11:30-12:30 = 60 min; Buffer = 12 min (20%).

| N (teams) | Teams per zone | Expo time | Fits in 60 − 12 = 48 min? |
|---:|---:|---:|:-:|
| 10 | 4 | 32 min | Yes |
| 12 | 4 | 32 min | Yes |
| 14 | 5 | 40 min | Yes |
| 16 | 6 | 48 min | Yes |
| 18 | 6 | 48 min | Yes (capacity) |
| 19+ | 7 | 56 min | No → open Zone D |

- **Capacity:** `N_max = Z × floor((60 − 12) / 8) = 3 × 6 = 18` teams.
- **Lever if N > 18:** open Zone D (4 zones → N_max = 24) using the 2 reserve judges as the panel; the 12 min buffer stays.
- **Finals:** F = 4 finalists; pitch 4 + Q&A 2 + changeover 1 = 7 min → `4 × 7 = 28 min`; buffer 7 min → **35 min block (13:15-13:50)**. ✓
- **Judge load:** each panel scores ≤ 6 teams × 8 min = 48 min; no judge is on duty > 60 min in Round 1.
- **Shortlist rule:** each zone nominates its top 2 → 6 nominees → all judges pick 4 finalists in 30 min (12:30-13:00).

---

## 5. Rules, Submission Workflow & Judging Rubric

### 5.1 Submission Rules

- **Required items:** (1) repo link (public or access granted to `hackathon-judges` account), (2) README with run instructions and team list, (3) demo URL or screenshots, (4) 2-minute backup demo video link, (5) 150-word description, (6) AI-use disclosure, (7) LICENSE file.
- **Deadline:** portal closes Sun 11:00:00; commits timestamped after 11:00 are not judged. Late-edit window: none.
- **Pre-built code policy:** allowed: public libraries, frameworks, templates and boilerplate declared in README. Not allowed: a project started before 11:00 Sat or existing private project code. Ideas, designs and research before the event are allowed. First commit timestamp must be after Sat 11:00 except boilerplate.
- **Verification:** TJ checks commit history for every team during 11:00-11:30. A suspected violation goes to a 2-judge review; confirmed violation = disqualification, recorded in the incident log.
- **AI tool policy:** AI coding assistants are allowed. Teams must disclose tool names and what they produced in the README. Teams must explain any major component during Q&A. Fabricated data, fake benchmarks or undisclosed generated output are treated as a rules violation.
- **Tie-breaker procedure:** (1) higher average Technical Execution score; (2) higher Completeness & Working Demo score; (3) judges' majority hand-vote after a 2-minute re-pitch; (4) head judge's casting vote.

### 5.2 Judging Rubric (100%)

Weighted score = Σ (weight × score ÷ 5). Scores of 2 and 4 are interpolations between the anchors.

| Criterion | Weight | Score 1 (weak) | Score 3 (solid) | Score 5 (excellent) |
|---|:-:|---|---|---|
| Problem Clarity & Impact | 20% | Problem is vague or user unclear | Clear problem and user; plausible benefit | Specific user, evidence of need, clear measurable benefit |
| Technical Execution | 25% | Mostly mock-ups; core logic missing | Core feature works with minor bugs; reasonable architecture | Robust core, thoughtful architecture, tests or safeguards, hard problem solved |
| Innovation & Creativity | 20% | Copy of a common tutorial | Familiar idea with a fresh angle | Novel approach or combination with a clear advantage |
| Completeness & Working Demo | 20% | Demo fails or is mostly slides | Main flow runs end to end in the demo | Polished end-to-end demo plus README and run-through that anyone can repeat |
| Presentation & Communication | 15% | Unclear story, over time | Clear story, within time, handles most questions | Compelling story, crisp timing, confident and accurate Q&A |
| **Total** | **100%** | | | |

**Example:** scores 4/5/3/4/5 → (20×4/5) + (25×5/5) + (20×3/5) + (20×4/5) + (15×5/5) = 16 + 25 + 12 + 16 + 15 = **84**.

---

## 6. Budget Matrix (Lean vs. Modest Tier)

Currency: USD `[Assumption]`. Basis: 70 people for food (58 participants + 12 staff/mentors/judges), 86 badges, about 60 expected attendees.

| Category | Unit-cost assumption | Lean (free/near-zero baseline) | Modest (sponsored) |
|---|---|---:|---:|
| Venue / AV | Lean: venue donated; $150 overnight security/cleaning fee, AV borrowed. Modest: $900 flat for 33 h + $250 AV rental | $150 | $1,150 |
| Power / networking extras | Lean: 10 cords × $6 + 2 hotspot plans × $20. Modest: 22 surge strips × $10 + 2 plans × $30 + 1 router $90 + tape/ramps $30 | $100 | $400 |
| Food / coffee / midnight snacks | Lean: 6 meal events $18 + $2 coffee = $20 per head × 70. Modest: $28 + $4 = $32 per head × 70 | $1,400 | $2,240 |
| Printing / signage / badges | Lean: 86 badges × $0.60 + $38 signage. Modest: 86 badges × $2.00 + $278 posters/banner/cards | $90 | $450 |
| Prizes / swag | Lean: 64 stickers × $1 + 4 gifts × $34. Modest: $600 prizes (1st $300, 2nd $150, 3rd $100, People's Choice $50) + 60 swag × $5 | $200 | $900 |
| **Subtotal** | | **$1,940** | **$5,140** |
| Contingency buffer | Lean 12% · Modest 15% | $233 | $771 |
| **Total estimate** | | **$2,173** | **$5,911** |
| Cost per expected attendee (60) | | $36 | $99 |

**Funding assumption:** Lean is covered by organizer/community funds plus in-kind donations. Modest requires ≥ $3,750 in sponsor cash or in-kind value (the difference between tiers) committed by T-15 (W1-17, W2-16); otherwise the Lean tier stays.

---

## 7. Day-Of Operational Checklists

### 7.1 Venue & Tech Kit
- [ ] 10 extension cords (5 m) and 22 surge-protected power strips (one per team plus spares)
- [ ] 3 rolls gaffer tape, cable ramps, zip ties
- [ ] 6 display dongles (HDMI, USB-C, DisplayPort) and 2 spare HDMI cables
- [ ] Projector, screen, 2 microphones, spare batteries
- [ ] 2 mobile hotspots (charged, ≥ 50 GB each) and 1 spare travel router
- [ ] Printed signage: check-in, food, nap zone, quiet zone, restrooms, expo zones A-C (+ D), finals stage, exits
- [ ] Visible countdown clock and timer for demos
- [ ] Table numbers for 18 teams; zone banners
- [ ] Trash bags, cleaning wipes, lost-and-found box
- [ ] Ops binder: run-of-show, contact sheet, incident log, venue agreement copy

### 7.2 Participant Welcome Packet
- [ ] Wi-Fi network name and password card plus backup SSID
- [ ] Schedule card with meal times, mentor rounds and the 11:00 Sunday freeze
- [ ] Emergency contacts: organizers, venue security, nearest hospital, local emergency number
- [ ] Rules summary: CoC, pre-built code policy, AI policy, tie-breaker
- [ ] Discord/Slack channel list and mentor booking QR
- [ ] Submission portal URL and checklist of required items
- [ ] Map: nap zone, quiet zone, food, restrooms, exits

### 7.3 Food & Overnight Safety
- [ ] Allergen labels on every dish; dietary table separated and labeled
- [ ] 3 water stations and a 24 h coffee/tea station
- [ ] Quiet/nap zone with ≥ 10 mats `[Assumption: allowed by venue]`, lights dimmed after 22:00
- [ ] Security contact posted at check-in and on the welcome card
- [ ] First-aid kit located, owner named
- [ ] Wristbands issued; re-entry log at the door
- [ ] Hourly sweep log (22:00-07:00): exits clear, doors secure, nap-zone headcount
- [ ] Ride-share/taxi info for departures; "do not drive if sleep-deprived" notice
- [ ] Fire exits unobstructed and verified at 22:00

---

## 8. Risk Register

| Risk | Likelihood | Impact | Trigger Signal | Preventive Action | Live Fallback & Owner |
|---|:-:|:-:|---|---|---|
| Wi-Fi saturation | High | High | < 1.5 Mbps per device in load test; > 5 pings in 10 min | Dedicated SSID, ≥ 3 APs, 25-device load test (W3-05) | Enable 2 hotspots + spare router; ask teams to batch large downloads. **TJ** |
| Tripped circuits / not enough outlets | Medium | High | Breaker trips in the dry run; outlets < 1 per 2 people | Circuit map (W1-05); 22 strips; spread across ≥ 3 circuits | Rotate charging stations; request venue electrician; reduce load. **LV** |
| Late catering or wrong dietary counts | Medium | High | No delivery confirmation at T-1; delivery > 30 min late | Written cutoff (W3-08); final count T-5; reconfirm call T-1 | Order backup pizza from a pre-selected local shop (budget from contingency). **LV** |
| Submission portal crash near deadline | Medium | High | Errors in the -1h test or rate-limit warnings | Two rehearsals (W3-04, W4-05); email route documented | Accept submissions by email to a shared mailbox timestamped before 11:00. **TJ** |
| Overnight venue lockout or security issue | Low | High | Security contact unreachable; doors locked at re-entry | Written clearance (W1-08); protocol and rehearsal (W2-13, W4-13) | Call venue emergency line; hold overnight door duty at the main entrance. **LV** |
| High no-show rate (> 40%) | Medium | Medium | Reconfirmed < 54 at T-6; < 45 check-ins at 10:00 | Overbook to 80; reconfirm + waitlist (W2-03, W4-01) | Standby list admitted; shrink to 3 zones; merge lone participants into teams. **CS** |
| Judge cancellation | Medium | Medium | Judge unresponsive at T-3 or drops out | 8 judges (6 + 2 reserve); briefing call (W4-07) | Promote a reserve; use a remote judge for finals via video. **TJ** |
| Mentor cancellation | Medium | Low | Slot grid has < 2 mentors in a round | 8 mentors across 3 rounds (W2-15) | Merge rounds; organizers cover basic unblocking; Discord help channel. **TJ** |
| Team dispute or CoC incident | Medium | High | Report via contact, visible conflict, complaint in Discord | CoC read at opening; reporting contact on card (W1-07) | Separate parties, follow the 3-step procedure, log incident, escalate to venue if needed. **LP** |
| AV failure during demos | Medium | Medium | Mic or projector fails in the dry run (W4-11) | Dry run; 6 dongles; spare mics/batteries | Teams demo from laptops at table; play the 2-min backup video. **TJ** |
| Organizer burnout or sleep gaps | High | High | Organizer misses a handover or makes errors after 03:00 | Shift schedule (W3-12); protected rest blocks | Pull in a volunteer; shorten the micro-session; reduce teardown tasks. **LP** |
| Sponsor drops out | Medium | Medium | Commitment unsigned at T-14 | Lean tier as default; trigger at T-15 (W2-16) | Cut modest line items in order: swag, prizes, AV; keep food. **CS** |
| Medical emergency | Low | High | Participant unwell or injured | First-aid kit; contacts card (W3-14) | Call local emergency number; assign one organizer to accompany; log. **LV** |

---

## 9. Post-Event Wrap-Up (T+1 to T+7)

| Task ID | Status | Task | Owner | Due | Priority | Dependency | Definition of Done |
|---|:-:|---|:-:|:-:|:-:|---|---|
| P-01 | [ ] | Send thank-you email and survey link to all check-ins and non-responders | CS | T+1 | P0 | W4-18 | Email sent; survey open for 4 days |
| P-02 | [ ] | Send winner certificates by email; deliver prizes (Modest: gift-card codes/transfer after verifying details) | LP | T+2 | P0 | W4-18 | Winners confirm receipt in writing |
| P-03 | [ ] | Publish the recap post and photo gallery (only people with photo consent) | CS | T+2 | P1 | P-01 | Post live; consent list checked against gallery |
| P-04 | [ ] | Send sponsor thank-you notes with logo placement photos | CS | T+3 | P1 | W3-01 | One note per sponsor with photos attached |
| P-05 | [ ] | Collect all receipts and loan returns; return borrowed gear and deposit | LV | T+3 | P1 | W4-18 | Receipts uploaded; items returned; deposit requested |
| P-06 | [ ] | Archive winning and finalist repos in a GitHub org gallery | TJ | T+4 | P2 | W4-18 | Gallery live; permissions confirmed with teams |
| P-07 | [ ] | Close the survey and compute NPS, show rate, submission rate and timing adherence | TJ | T+5 | P0 | P-01 | Metrics table filled against Section 1.3 |
| P-08 | [ ] | Reconcile the budget: actuals vs. tier plan | LP | T+5 | P0 | P-05 | Variance ≤ ±10%, or reasons logged |
| P-09 | [ ] | Send the sponsor metrics report (attendance, submissions, survey satisfaction, reach) | CS | T+6 | P1 | P-07, P-04 | Report sent to each sponsor |
| P-10 | [ ] | Close incident log items and notify affected parties of the outcome | LP | T+6 | P0 | W4-18 | All incidents closed or handed to venue/university |
| P-11 | [ ] | Hold a 60-min internal retrospective and update this plan with actuals | LP | T+7 | P0 | P-07, P-08, P-10 | 1-page lessons and 5 decisions for next time stored in the repo |
