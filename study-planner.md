# AI Study Planner — Client Proposal Package

*(In simple, client-ready language throughout)*

---

## 1. Proposal

### The problem
Students often forget assignment deadlines, exam dates, and study
schedules. They need one simple place to plan their studying and stay on
track, instead of relying on memory, sticky notes, or scattered apps.

### The solution
AI Study Planner — a website where students create a study schedule,
manage assignments, get reminders before deadlines, and see their
progress, all in one place.

### What's included in this phase (scope)
- Creating an account and logging in
- Building a study schedule
- Adding, editing, and removing assignments
- Reminders for assignments and exams
- Marking tasks as done and tracking progress

### What's *not* included in this phase
- Video calling or group chat
- A separate mobile app
- Working without internet
- The app automatically writing study plans for you (planned for later)

### Timeline (rough, see assumptions below)
| Phase | What happens | Estimate |
|---|---|---|
| Setup & account system | Sign-up, login | 1 week |
| Study schedule & assignments | Core planning features | 2 weeks |
| Reminders & progress tracking | Notifications, progress view | 1.5 weeks |
| Testing & polish | Bug fixes, review with client | 1 week |
| **Total** | | **~5.5 weeks** |

### Assumptions this estimate depends on
- The client provides feedback within 2 business days at each review point
- No major new features are added mid-phase
- Reminders are in-app/email only (not SMS) for this phase
- One round of design revisions is included; more may extend the timeline

---

## 2. Client-friendly PRD
Already delivered separately: `AI_Study_Planner_PRD_Client_Friendly.docx`

---

## 3. Rough effort estimate, with assumptions stated clearly

| Feature | Rough effort | Assumption behind the number |
|---|---|---|
| Account creation & login | 3-4 days | Standard email/password, no social login |
| Study schedule builder | 5-6 days | Manual entry by student, not AI-generated yet |
| Assignment management (add/edit/remove) | 4-5 days | Simple list view, no file attachments yet |
| Reminders | 4-5 days | In-app + email, not SMS/push notifications |
| Progress tracking | 3-4 days | Simple percentage/checklist view, not detailed analytics |

**Why this is a "rough" estimate, stated plainly:** software estimates
are rarely exact — unexpected issues, design changes, or new requirements
can shift these numbers. This estimate assumes no major scope changes
once work begins.

---

## 4. Demo script — walking the client through the value

**Goal:** show the client the student's actual experience, not a list of
features.

1. **Open with the problem** (30 sec): *"Let's start where the student
   starts — juggling deadlines with no single place to track them."*
2. **Show account creation** (30 sec): Create a demo account live —
   *"This is how fast a student gets started."*
3. **Build a study schedule** (1 min): Add a sample schedule —
   *"Here's where they lay out their week."*
4. **Add an assignment with a deadline** (1 min): *"Now watch what
   happens as the deadline approaches"* — show the reminder.
5. **Mark a task complete, show progress view** (1 min): *"And here's
   the payoff — they can see they're actually making progress, not just
   guessing."*
6. **Close on the value, not the feature list** (30 sec): *"This turns
   'I hope I remember' into 'I know exactly where I stand.'"*

**Tip:** rehearse this once end-to-end before the real demo so nothing
surprises you live.

---

## 5. Responses to likely objections and change requests

| Likely objection | Suggested response |
|---|---|
| "Can you also add AI-generated study plans now?" | "That's on our roadmap for the next phase — adding it now would extend this timeline by roughly [X] weeks. Want me to scope that as a fast-follow instead?" |
| "This is taking longer than I expected." | "Here's exactly what's done and what's left [show checklist] — happy to walk through where the time is going." |
| "Can we change the reminder system to SMS instead of email?" | "That's doable, but it's a different service and a different cost — let's scope it separately so it doesn't blur the current timeline." |
| "The design doesn't match what I imagined." | "Let's pin down specifically what feels off — is it layout, colors, or how something behaves? That helps me fix the right thing." |
| "Why does this cost/take this long?" | Walk through the effort estimate table above — showing the reasoning, not just the number, tends to defuse this. |

---

## 6. Sign-off checklist — what "approved" means

A phase is considered **approved and complete** when:
- [ ] All listed features in scope are demonstrated working
- [ ] The client has tested it themselves (not just watched a demo)
- [ ] Any bugs found during testing are either fixed or explicitly
      logged as known issues with a plan
- [ ] The client confirms in writing (email is fine) that this phase is
      accepted
- [ ] Anything requested that's *outside* this phase's scope is written
      down as a future item, not silently added

**What happens next after sign-off:** the next phase begins, or the
project is considered delivered if this was the final phase.

---

## 7. Follow-up / summary email (draft)

**Subject:** AI Study Planner — Demo Recap & Next Steps

Hi [Client name],

Thanks for the time today — here's a quick recap.

**What we covered:**
- Walked through the student experience end-to-end: account creation,
  building a study schedule, adding assignments, reminders, and progress
  tracking.
- Confirmed the current scope covers [list confirmed features].
- Discussed [any objections/requests raised] — noted as [decision made:
  included now / deferred to next phase].

**Next steps:**
- [Client] to review and confirm sign-off on this phase by [date].
- We'll begin [next phase name] once confirmed.
- Any new requests will be scoped separately so they don't affect this
  timeline.

Let me know if anything above doesn't match your understanding of today's
conversation — happy to adjust before we move forward.

Best,
[Amruta Patil]

---

## Commit checklist (once all sections above are finalized)

```bash
git add AI_Study_Planner_Proposal_Package.md AI_Study_Planner_PRD_Client_Friendly.docx
git commit -m "Add client proposal, effort estimate, demo script, and sign-off docs"
git push origin main
```
