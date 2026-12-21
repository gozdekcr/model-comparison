# 4-Week Plan: Solo-Run 24-Hour Beginner Mini Hackathon

## 1. Snapshot

| Item | Detail |
|---|---|
| Format | In-person, 24-hour continuous hackathon (hacking Sat 12:00 → Sun 12:00, demos/awards after) |
| Participant cap | 50 attendees (open 60 registrations + waitlist, see assumptions) |
| Target teams | 12–16 teams of 3–4 |
| Audience | Beginners / first-time hackers |
| Themes | Social Impact · Sustainability · Health |
| Budget tier | Small fixed budget, no corporate sponsors (proportional split in Section 2) |
| Organizers | 1 (solo); day-of helpers optional only |
| Total solo prep effort | ~43 hrs over 4 weeks (about 9–12 hrs/week) |

---

## 2. Core Assumptions & Lean Tool Stack

### Assumptions
- Event runs **Saturday → Sunday**. Doors 09:30, kickoff 11:00, hacking 12:00 Sat → submissions close 12:00 Sun, demos 12:30–14:30, awards 15:00, tear-down by 17:00. "T-0" = Saturday.
- Participants are 18+ (state this on the form; if younger participants are allowed, add a guardian-consent step).
- **Registration buffer:** open **60 registrations**, then a **waitlist of up to 15**. Expect 20–30% no-shows. A reconfirm step at T-12 and T-5 releases unconfirmed spots to the waitlist. Target **~42–50 people actually present**.
- No corporate sponsors. Venue is free or low-cost (university space, library, community center, or coworking in-kind). Judges and mentors are volunteers.
- Participants bring their own laptops, chargers, and sleeping gear.
- Health track = **no real personal or medical data, no clinical claims**. Prototypes use synthetic or public aggregate data only.
- Hours below count **[MUST] + [SHOULD]** tasks. **[NICE-TO-HAVE]** tasks are bonus and are cut first.

### Budget split (proportional, currency-neutral)
| Category | Share |
|---|---|
| Snacks, water, hot drinks (24h rhythm) | **High** (~40–45%) |
| Prizes (3 track winners + 1 "Best Beginner Spirit") | **Moderate** (~25%) |
| Swag (stickers, lanyards, printed certificates) | **Low–Moderate** (~15%) |
| Supplies (power strips if not borrowed, signage, first aid, printing) | **Low–Moderate** (~10%) |
| Contingency | **Low** (~5–10%) |

### Lean tool stack (all free tiers)
| Need | Tool |
|---|---|
| Event page + registration | Google Form (or Tally) + one-page Notion/Google Site |
| Automation (confirmations, tagging) | Google Sheets + Apps Script or Form "email receipt" + Sheet formulas |
| Team chat + announcements | Discord (or a WhatsApp Community if your audience prefers it) |
| Submissions | Google Form + shared Drive folder (or Devpost free tier) |
| Judging scores | Google Form or printed rubric sheets → Sheet |
| Budget | Google Sheet (category, estimate, actual, receipt link) |
| Run-of-show + living FAQ | One Google Doc each (single link, pinned in Discord) |
| Certificates / signage | Canva free |

---

## 3. 4-Week High-Level Overview

| Week | Focus | Solo hours | Milestone gate | Biggest risk |
|---|---|---|---|---|
| 1 (T-28→T-22) | Venue, scope lock, form + page ready | 10–12 | Venue confirmed in writing (24h access) and event spec frozen | Venue refuses overnight access |
| 2 (T-21→T-15) | Registration launch, beginner content, orders | 10–12 | Registration live, 3 judges + 2 mentors confirmed, swag/food supplier chosen | Low sign-ups or late judge commitments |
| 3 (T-14→T-8) | Confirmations, logistics, safety, team matching | 9–11 | Headcount ≥ 40 confirmed, Wi-Fi tested, teams drafted, prizes ordered | No-show spike / weak Wi-Fi |
| 4 (T-7→T-1) | Rehearsal, supplies, go-live | 9–11 | Dry run done, kit packed, all participants messaged | Organizer fatigue before the event |

---

## 4. Week-by-Week Actionable Checklists

**Task format:** `[PRIORITY]` Action — `Day window` · time · **Done when:** condition

---

### Week 1 (T-28 to T-22): Foundation, Venue & Scope Lock

**Week Goal:** Lock the venue with written 24-hour access, fix the budget, and freeze a one-page event spec so every later task has a stable target.
**Estimated Solo Effort:** 10–12 hrs
**Go/No-Go Milestone Gate:** Venue confirmed in writing (access hours, rules, deposit) · budget cap set · event spec + code of conduct drafted · registration form tested. If no venue is confirmed by Day 5, switch to your backup venue or shift the date by one week now.

#### Venue & Safety
- [ ] **[MUST]** Shortlist and email 3 venues (university lab/library, community center, coworking) asking for date availability and overnight access — `Day 1–2` · ~1.5 hrs · **Done when:** 3 emails sent and a reply tracker lists each venue's status.
- [ ] **[MUST]** Tour (or video-walk) the top venue using a checklist: outlet count, restrooms, emergency exits, lighting, temperature control, quiet rest area, loading access — `Day 2–3` · ~1 hr · **Done when:** checklist filled with photos, outlets ≥ 1 per 2 participants (or a plan to add strips).
- [ ] **[MUST]** Get written confirmation of 24-hour access (Sat 08:00 → Sun 17:00), after-hours security contact, and food/sleep/noise rules — `Day 3–4` · ~45 min · **Done when:** one email/PDF states access hours, rules, and an emergency contact number.
- [ ] **[SHOULD]** Ask venue IT for Wi-Fi details: guest access method, device limit, bandwidth, any blocked ports — `Day 3–4` · ~30 min · **Done when:** IT replies with a device limit ≥ 100 (50 people × 2 devices) or you've logged a backup need.
- [ ] **[MUST]** Sign or confirm the booking and deposit terms — `Day 4–5` · ~45 min · **Done when:** signed/confirmed booking saved in your event folder with the deposit terms noted.

#### Budget & Scope
- [ ] **[MUST]** Set the total budget cap, allocate it across the five tiers in Section 2, and create the tracker sheet (category, estimate, actual, receipt link) — `Day 1` · ~45 min · **Done when:** sheet exists, each category has an estimate, and total ≤ cap.
- [ ] **[MUST]** Write a one-page event spec: timeline, cap/waitlist rules, tracks, judging approach, prize list, and "what's out of scope" — `Day 4–5` · ~1 hr · **Done when:** a 1-page doc exists; changes after this need a written reason.
- [ ] **[MUST]** Adapt a free open-source hackathon code of conduct, adding a privacy rule for Health projects — `Day 5` · ~45 min · **Done when:** a one-page CoC with a contact method for reports is ready to link.

#### Participants & Comms
- [ ] **[MUST]** Build the registration form with: name, email, experience level, skills, track interest, "have a team / need a team", dietary needs, accessibility needs, 18+ confirmation, CoC + photo consent — `Day 5–6` · ~1 hr · **Done when:** a test submission lands in the Sheet with every field populated.
- [ ] **[MUST]** Create the Discord server (channels: #announcements, #faq, #find-a-team, #help, #submissions) — `Day 6` · ~45 min · **Done when:** invite link works and #announcements is locked to organizer posts.
- [ ] **[MUST]** Publish a one-page event page (what, when, where, who it's for, tracks, FAQ link, register button) — `Day 6–7` · ~1 hr · **Done when:** the page loads on mobile and the form link works.
- [ ] **[SHOULD]** Start the living FAQ doc with 10 expected questions (cost, what to bring, beginner-friendly?, team rules, overnight sleeping) — `Day 7` · ~30 min · **Done when:** FAQ link is pinned on the event page and in Discord.
- [ ] **[SHOULD]** Shortlist 6 potential judges/mentors and write one reusable invitation message — `Day 6–7` · ~45 min · **Done when:** 6 names are listed and the invite template is saved.

---

### Week 2 (T-21 to T-15): Registration Launch, Beginner Onboarding & Budget Orders

**Week Goal:** Open registration, fill the cap, and produce the beginner-facing content (tracks, rubric, starter guide) while securing judges and ordering lead-time items.
**Estimated Solo Effort:** 10–12 hrs
**Go/No-Go Milestone Gate:** Registration live with automated confirmations · ≥ 3 judges and ≥ 2 mentors confirmed · tracks, health guardrails, and rubric written · food supplier chosen and swag ordered. If registrations are under 30 by Day 7, trigger the extra promotion tasks in the scope-cut playbook.

#### Participants & Comms
- [ ] **[MUST]** Set up the automated confirmation email and Sheet status column (Confirmed / Waitlist after 60) — `Day 1` · ~1 hr · **Done when:** a test sign-up auto-receives the email and is tagged correctly.
- [ ] **[MUST]** Open registration and run 2 test sign-ups with a friend, including one on a phone — `Day 1` · ~30 min · **Done when:** both entries appear and the confirmation arrives within minutes.
- [ ] **[MUST]** Batch-write and schedule 3 launch posts (campus groups, local tech/student communities, LinkedIn/Instagram) — `Day 1–2` · ~1 hr · **Done when:** 3 posts are published or scheduled with the registration link.
- [ ] **[SHOULD]** Message 5 student clubs/instructors asking them to forward the event — `Day 2–3` · ~30 min · **Done when:** 5 messages sent and logged.
- [ ] **[SHOULD]** Schedule reminder posts for T-14 and T-10 — `Day 3` · ~20 min · **Done when:** both are scheduled.
- [ ] **[MUST]** Check registration count and waitlist, and answer new questions by updating the FAQ (not by DM) — `Day 4, 7` · ~40 min total · **Done when:** FAQ updated and count recorded in the tracker.

#### Beginner Support & Tracks
- [ ] **[MUST]** Write 3 track prompts × 3 "How might we…" problem statements each (Social Impact, Sustainability, Health) that need only a laptop and public/synthetic data — `Day 2–3` · ~1 hr · **Done when:** 9 statements are in one doc, each solvable with a web or no-code prototype.
- [ ] **[MUST]** Write the Health guardrails: no real personal or medical data, no diagnosis/treatment claims, synthetic or public aggregate data only, disclaimer slide in the demo — `Day 3` · ~30 min · **Done when:** a 5-line rule block is in the track doc, the FAQ, and the CoC.
- [ ] **[MUST]** Define beginner-friendly judging criteria (4 criteria, 1–5 scale: Idea & impact, Working demo, Effort & learning, Clarity of presentation) — `Day 3–4` · ~45 min · **Done when:** a one-page rubric with scoring examples exists.
- [ ] **[SHOULD]** Write the Beginner Starter Guide (1 page: what to install, free tools, how to scope an MVP in 24h, how to ask for help, sleep/hydration tips) — `Day 4–5` · ~1 hr · **Done when:** guide is a shareable link/PDF.
- [ ] **[MUST]** Confirm ≥ 3 judges and ≥ 2 mentors (remote mentors are fine) — `Day 4–5` · ~45 min · **Done when:** 5 replies saying "yes" are saved with their availability windows.

#### Snacks, Swag & Prizes
- [ ] **[MUST]** Get 2 quotes (or price checks) for bulk snacks, water, tea/coffee; choose the supplier — `Day 5` · ~45 min · **Done when:** supplier chosen and the estimate logged against the budget.
- [ ] **[SHOULD]** Order stickers and lanyards (or name badges) with delivery by T-5 — `Day 5–6` · ~45 min · **Done when:** order confirmation shows a delivery date ≤ T-5.
- [ ] **[MUST]** Finalize the prize list (3 track winners + 1 "Best Beginner Spirit") with a spend cap per prize — `Day 6` · ~30 min · **Done when:** list is in the budget sheet and under the Moderate share.

#### Venue & Safety
- [ ] **[MUST]** Borrow or collect extension cords and power strips (target: 1 six-way strip per 3 participants, about 17) — `Day 5–6` · ~45 min · **Done when:** inventory sheet lists owner, quantity, and pickup date.

#### Tech & Submissions
- [ ] **[MUST]** Build the submission form (team name, members, track, repo/demo link, 3-line description, optional 2-min video link) and a shared Drive folder — `Day 6–7` · ~45 min · **Done when:** a test submission appears in the Sheet.

---

### Week 3 (T-14 to T-8): Confirmation, Logistics & Content Readiness

**Week Goal:** Convert registrations into confirmed attendees, test the venue's tech and safety basics, and prepare food, prizes, and teams.
**Estimated Solo Effort:** 9–11 hrs
**Go/No-Go Milestone Gate:** ≥ 40 attendees confirmed · Wi-Fi tested with a backup plan · first-aid kit and emergency sheet ready · draft teams formed · prizes ordered · food quantities final. If confirmed headcount is under 35, run the waitlist promotion and a last promotion post before moving on.

#### Participants & Comms
- [ ] **[MUST]** Send the "Confirm your spot" message with a 48-hour deadline (reply or click-to-confirm) — `Day 1` · ~45 min · **Done when:** message sent to all registrants and the Sheet has a Confirmed column.
- [ ] **[MUST]** Promote waitlist people to open spots after the deadline and update headcount — `Day 3–4` · ~30 min · **Done when:** confirmed + promoted total is recorded, with the waitlist order kept.
- [ ] **[MUST]** Send one email to confirmed attendees: Starter Guide, track prompts, Discord invite, address and transport tips, and what to bring (laptop, charger, ID, sleeping bag, toiletries) — `Day 2` · ~45 min · **Done when:** email sent and the link set is identical to the FAQ.
- [ ] **[MUST]** Run team matching: post a #find-a-team thread, then use the form's skills/track data to draft teams of 3–4 (solo registrants matched by complementary skills, same track interest, and beginner/experienced mix) — `Day 4–5` · ~1.5 hrs · **Done when:** a draft team sheet covers every registrant and no one is alone; unmatched people are marked "match at kickoff".

#### Venue & Safety
- [ ] **[MUST]** Run an onsite Wi-Fi test (speed test from 3 spots, ideally with several devices) and record results — `Day 2–3` · ~1 hr · **Done when:** results are saved; if download speed is below ~2 Mbps per expected active person, a backup is chosen (second network, spare router, or phone hotspots).
- [ ] **[MUST]** Reconfirm venue details: access hours, security contact, rest area location, restroom access after midnight, thermostat control — `Day 3` · ~30 min · **Done when:** a written reply from the venue contact is saved.
- [ ] **[MUST]** Assemble a basic first-aid kit and a one-page emergency sheet (venue address, nearest hospital/pharmacy, exit map, your phone, venue security number) — `Day 3–4` · ~45 min · **Done when:** kit is packed and the sheet is printed or ready to print.
- [ ] **[MUST]** Design the sign-in/sign-out flow: wristband or badge on arrival, tick-sheet check-in, overnight sign-out log for anyone leaving the building — `Day 4` · ~45 min · **Done when:** a printable sheet and a step-by-step flow exist.
- [ ] **[NICE-TO-HAVE]** Sketch a floor plan with team tables, snack table, mentor desk, quiet rest zone — `Day 4` · ~30 min · **Done when:** sketch is saved and used for signage.

#### Snacks, Swag & Prizes
- [ ] **[MUST]** Finalize the snack/hydration plan from confirmed headcount (see rhythm below) and the dietary field export — `Day 3` · ~1 hr · **Done when:** a shopping list with quantities and allergen labels is approved against the budget.
  - Rhythm: 09:30 coffee/light breakfast items · 13:00 · 17:00 · 20:00 · 23:00 · 02:00 (low-sugar, protein-forward) · 05:00 · 08:00 breakfast · 11:00 pre-demo snack.
  - High-protein, low-mess picks: nut-free and nut-containing options labeled separately, cheese sticks, hummus + pita, boiled eggs, protein bars, bananas. Water always available (about 1 L per person per 12 hrs).
  - Caffeine: coffee/tea until about 02:00, then decaf/herbal only.
- [ ] **[MUST]** Order or buy prizes (modest: books, small gadgets, gift vouchers) — `Day 4` · ~30 min · **Done when:** all 4 prizes purchased or confirmed with a delivery date before T-3.
- [ ] **[SHOULD]** Create the certificate template in Canva (participation + winner variants) — `Day 5–6` · ~45 min · **Done when:** template is exportable with a name merge list ready.

#### Beginner Support & Tracks
- [ ] **[MUST]** Brief judges and mentors by email: schedule, rubric, "be kind to beginners" guidance, help-desk shift times — `Day 6` · ~30 min · **Done when:** all 5 acknowledge and shifts are assigned.
- [ ] **[NICE-TO-HAVE]** Compile a "tool menu" page (no-code builders, simple web stack options, free hosting, free APIs) for beginners — `Day 5–6` · ~1 hr · **Done when:** page is linked in #help.

#### Solo Survival
- [ ] **[MUST]** Write a one-page failure-mode plan: Wi-Fi drops (hotspot + offline-first tips), no-show spike (waitlist call at T-3 and walk-in rule), organizer fatigue (nap shifts, optional volunteer cover), medical or conflict issue (who to call) — `Day 6–7` · ~45 min · **Done when:** plan is one page with specific actions and phone numbers.
- [ ] **[SHOULD]** Ask 1–2 friends or past participants to volunteer for optional 2–3 hr shifts (check-in, overnight watch) — `Day 6` · ~30 min · **Done when:** two "yes" replies with shift times, or a decision to run fully solo.
- [ ] **[MUST]** Update the FAQ with every new question since Week 2 — `Day 7` · ~20 min · **Done when:** no repeated question remains answered only in DMs.

---

### Week 4 (T-7 to T-1): Final Rehearsal, Supplies & Go-Live Prep

**Week Goal:** Rehearse the full 24 hours, finish supplies and printing, and protect your own energy so you can run the event.
**Estimated Solo Effort:** 9–11 hrs
**Go/No-Go Milestone Gate:** Dry run completed · kit packed · food and prizes in hand or scheduled · all participants have the final arrival message · you have a sleep and shift plan. If any [MUST] remains open on T-2, drop all [SHOULD] tasks and finish only the [MUST] ones.

#### Participants & Comms
- [ ] **[MUST]** Send the final reconfirmation ("reply to keep your spot") — `Day 2` · ~30 min · **Done when:** message sent and a reply deadline set for T-3.
- [ ] **[MUST]** Release unconfirmed spots to the waitlist and update the final headcount — `Day 4` · ~30 min · **Done when:** final headcount and team sheet are updated; the waitlist is emptied or ordered.
- [ ] **[MUST]** Send the "arrival" email: address, doors time, parking/transport, check-in process, what to bring, CoC reminder, Health data rule — `Day 5` · ~30 min · **Done when:** email sent and the info matches the FAQ.
- [ ] **[SHOULD]** Post a short "see you tomorrow" message in Discord — `Day 7` · ~10 min · **Done when:** posted and pinned.

#### Snacks, Swag & Prizes
- [ ] **[MUST]** Confirm supplier delivery/pickup times and complete the batched shopping run — `Day 3–6` · ~1.5 hrs · **Done when:** all non-perishables are bought and perishable pickup is scheduled; receipts are in the budget sheet.
- [ ] **[NICE-TO-HAVE]** Print certificates and name badges — `Day 6` · ~45 min · **Done when:** printed and sorted by team.

#### Venue & Safety
- [ ] **[MUST]** Confirm key/security handover time for Saturday and the post-event lock-up process — `Day 5` · ~20 min · **Done when:** you have a written time and a named contact.
- [ ] **[MUST]** Print signage (check-in, snacks, quiet room, restrooms, help desk, emergency exits), schedule, rubric sheets, check-in list, and the emergency sheet — `Day 5–6` · ~1 hr · **Done when:** printed pack is in a folder by the door.
- [ ] **[MUST]** Pack the event kit: tape, markers, scissors, trash bags, cleaning wipes, first-aid kit, power strips, spare chargers/adapters, HDMI/USB-C adapters, timer, printed sheets, wristbands — `Day 6` · ~1 hr · **Done when:** a packing list is fully ticked.

#### Tech & Submissions
- [ ] **[MUST]** Re-test submission form, Discord announcements, and the Wi-Fi backup (charge the hotspot) — `Day 3` · ~45 min · **Done when:** one end-to-end test submission appears in the Sheet and the backup connects.
- [ ] **[MUST]** Draft the run-of-show Doc with exact times, owner for each block, and the 24h checkpoints — `Day 1–2` · ~1 hr · **Done when:** timeline covers Sat 09:30 → Sun 17:00.
- [ ] **[MUST]** Do a solo dry run (check-in flow, kickoff script timing, announcement posts, demo timer) — `Day 4–5` · ~1 hr · **Done when:** kickoff script timed to ≤ 25 min and gaps noted and fixed.
- [ ] **[NICE-TO-HAVE]** Build ≤ 8 kickoff slides (welcome, rules, tracks, schedule, judging, help) — `Day 2–3` · ~1 hr · **Done when:** deck exported to PDF as a backup.

#### Beginner Support, Judges & Solo Survival
- [ ] **[SHOULD]** Send judges a final reminder with a link/printed score sheet — `Day 5` · ~30 min · **Done when:** all judges reply with the confirmed arrival time.
- [ ] **[SHOULD]** Run a 30-minute briefing with any volunteers (shifts, who to call, escalation) — `Day 5` · ~30 min · **Done when:** shifts are written down.
- [ ] **[MUST]** Make your own energy plan: sleep Friday night, two 90-min naps during the event if cover exists, meals, a caffeine cutoff — `Day 5` · ~30 min · **Done when:** a written schedule is in the run-of-show.

---

## 5. Event-Weekend Checklist (24-Hour Operational Sheet)

#### Pre-Doors Setup (Sat 08:00–09:30)
- [ ] Collect keys, walk the space, confirm exits are clear and the emergency sheet is posted
- [ ] Place signage, set the snack/water station, set the quiet rest zone
- [ ] Lay out power strips and test several outlets
- [ ] Connect to Wi-Fi, test speed, charge the hotspot and put it on the desk
- [ ] Set up the check-in table with the list, wristbands/badges, and a pen
- [ ] Pin the Discord announcement with the schedule and the FAQ link

#### Check-In & Kickoff (Sat 09:30–12:00)
- [ ] Check people in, give badges, and share the Wi-Fi details and emergency info
- [ ] Run 20-min speed-matching for anyone without a team; confirm every team has 3–4
- [ ] Kickoff: welcome, CoC, Health data rule, tracks, rubric, help desk, submission deadline
- [ ] Start the timer at 12:00 and announce hacking is open

#### Overnight Checkpoints (Sat 12:00–Sun 08:00)
- [ ] 13:00, 17:00, 20:00 snack drops; replenish water and hot drinks
- [ ] 18:00 team check-in: ask each team to confirm their scope is realistic
- [ ] 21:00 mentor/help-desk shift handover
- [ ] 23:00 snack drop; walk the room and check on the quiet zone
- [ ] 00:00 headcount, sign-out log check, and a venue security check-in
- [ ] 02:00 final caffeine call; low-sugar protein snacks
- [ ] 03:00–04:30 nap window (volunteer cover if available; set an alarm)
- [ ] 05:00 snack drop; check Wi-Fi and restrooms; open windows/adjust temperature if needed
- [ ] 08:00 breakfast items; remind teams about the 12:00 deadline

#### Submission & Judging (Sun 08:00–15:00)
- [ ] 10:00 remind all teams of the deadline, the submission form link, and the demo format (3 min demo + 2 min Q&A)
- [ ] 12:00 close the submission form; export the Sheet
- [ ] 12:30–14:30 demos; judges score on the rubric; keep to the timer
- [ ] 14:30 total scores; confirm winners and "Best Beginner Spirit"
- [ ] 15:00 awards, thank-yous, certificates, and the feedback form link

#### Tear-Down (Sun 15:00–17:00)
- [ ] Collect trash, wipe tables, return the room layout
- [ ] Return the borrowed power strips and chairs; pack the kit
- [ ] Do a lost-and-found sweep and a final room walk-through with the venue contact
- [ ] Return keys; take photos of the clean space for the deposit

---

## 6. Quick Post-Event Wrap-Up Checklist (T+1 to T+3)

- [ ] **T+1:** Sleep first; then send a thank-you message to participants, judges, mentors, volunteers, and the venue contact
- [ ] **T+1:** Send the feedback form (5 questions max: overall, what to keep, what to change, would you come again, one quote with permission)
- [ ] **T+1–2:** Distribute prizes and certificates (hand over, ship, or voucher email) and post the winners list
- [ ] **T+2:** Reconcile expenses: update the budget sheet's actuals, attach receipts, and note the remaining amount
- [ ] **T+2:** Confirm the venue deposit return/inspection and return any borrowed gear
- [ ] **T+3:** Write a 10-line retrospective (what worked, what to cut, hours actually spent) and save it with the templates for next time

---

## 7. Solo Scope-Cut Playbook

If you are behind in Week 2 or Week 3, cut in this order. Never cut safety (exits, first aid, 24h access confirmation, emergency sheet, CoC, Health data rule).

1. **Drop all [NICE-TO-HAVE] tasks** (floor plan, tool menu, kickoff slides, printed badges).
2. **Simplify swag:** use stickers only and skip lanyards; certificates go digital (PDF by email after the event).
3. **Simplify prizes:** reduce to 2 track winners + 1 "Best Beginner Spirit", or use vouchers instead of items.
4. **Reduce promotion:** stop at the 3 launch posts and the club forwarding; skip the extra reminder posts.
5. **Freeze scope early:** lock tracks, the rubric, and the schedule at the end of Week 2 and refuse changes after that.
6. **Shrink the starter content:** replace the Beginner Starter Guide with the FAQ plus the track doc.
7. **Simplify team matching:** skip the pre-event draft teams and run the 20-min speed-matching at kickoff only.
8. **Reduce food complexity:** one supplier, fewer variations, and 6 snack drops instead of 9 (never drop water, an overnight snack, or dietary labels).
9. **Reduce judging load:** 3 judges, with 2-minute demos and one-page scoring.
10. **Lower the cap:** reduce to 40 participants if the venue, budget, or your capacity is tight.
11. **Last resort:** postpone by one week and announce it clearly (before anything safety-related is cut).
