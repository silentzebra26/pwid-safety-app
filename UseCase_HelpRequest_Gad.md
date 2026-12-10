# UC-03: Help Request / Alert Management

**Student:** [Your name]
**Project partner:** MINDS
**Status:** AI-assisted first draft — pending student and peer review

**Problems addressed:**
- P1: Asking for help feels hard or embarrassing, so PWIDs often ask too late or not at all
- P3: After asking, PWIDs don't know if anyone is coming, so they may act alone (e.g. pay the scammer)

## 1. Goal
Let a PWID ask a trusted supporter for help in one or two simple taps when something feels wrong online, and clearly show them that help is on the way, while only sharing what the PWID has agreed to share.

## 2. Actors
- **PWID (Primary Actor):** Sends help requests, sees the status of each request, adds a short note, cancels or clears requests.
- **Trusted Supporter (Secondary Actor):** Receives alerts only within the PWID's consent settings, marks requests as Seen / Helping / Resolved, and sends a short reply.
- **System (Supporting):** Creates alerts automatically when the Safety Check finds a Potential Scam, if the PWID has allowed this.

## 3. Trigger
- The PWID taps **"I need help"** from the home screen, OR
- The PWID taps **"Ask for Help"** on a Safety Check result (handoff from **UC-01 Link/Message Safety Check**), OR
- The Safety Check finds a Potential Scam and the PWID's consent settings allow an automatic alert.

## 4. Preconditions
- The PWID is logged in with an active profile and support level.
- The PWID has at least one **Active** trusted supporter with permission to receive help requests (set up in **UC-02 Trusted Supporter & Consent Management**).
- For the supporter flows: the supporter is logged in and has an Active link to the PWID.

## 5. Main Flow (Send a help request — Create)
1. PWID taps **"I need help"** on the home screen → App opens the Ask for Help screen.
2. App shows large picture buttons for common problems: *"Strange message"*, *"Someone wants money"*, *"Suspicious link"*, *"Something else"*.
3. PWID taps one button → App shows an optional short note box with a voice-input option (PWID can skip this).
4. App shows which helpers will receive the request and exactly what will be shared (e.g. "Mum will see: the problem type and your note. Mum will NOT see: your messages.") — based on UC-02 consent settings.
5. PWID taps **"Send to my helpers"** → App saves the request with status **Sent**, sends alerts to the allowed supporters, and shows a calm confirmation: *"Your helpers have been told. Please don't reply to the message or pay anyone yet."*
6. App opens the request's status page, showing a simple progress tracker: **Sent → Seen → Helping → Resolved**.

## 6. Alternate Flows
### A1 — Request from a Safety Check result (Create, linked to UC-01)
1. PWID taps **"Ask for Help"** on a Safety Check result.
2. App fills in the problem type and attaches the short risk summary (not the full message, unless the PWID agrees).
3. Flow continues from Main Flow step 4.

### A2 — Automatic alert from a Potential Scam (Create, linked to UC-01 and UC-02)
1. Safety Check marks content as **Potential Scam**.
2. If the PWID's consent settings allow automatic alerts, and alerts are not paused, App creates an alert with status **Sent**.
3. App tells the PWID in simple words: *"We told [Name] that this might be a scam."*

### A3 — View my help requests (Retrieve)
1. PWID opens **My Help Requests**.
2. App shows request cards with the problem type, date, helper name and current status (with icon + text, not colour alone).
3. PWID taps a card → App shows the status tracker and any reply from the supporter.

### A4 — Supporter responds to a request (Retrieve / Update)
1. Supporter opens the alert → App shows only what the PWID agreed to share; status changes to **Seen**, and the PWID's tracker updates.
2. Supporter taps **"I'm helping"** and can send a short reply (e.g. "Don't click it, I'll call you") → status changes to **Helping**.
3. Supporter taps **"Resolved"** when done → status changes to **Resolved**, and the PWID is told.

### A5 — PWID adds more information (Update)
1. On an open request (Sent / Seen / Helping), PWID taps **"Add a note"**.
2. PWID types or records a short note → App saves it and lets the supporter know.

### A6 — PWID cancels a request (Update / Delete)
1. On an open request, PWID taps **"I'm OK now"**.
2. App asks: *"Cancel this request? Your helpers will be told you're OK."*
3. PWID confirms → status changes to **Cancelled**, and supporters are told. If the PWID taps "Keep it", nothing changes.

### A7 — PWID clears old requests (Delete)
1. On a Resolved or Cancelled request, PWID taps **"Remove from my list"**.
2. App asks for confirmation in simple language.
3. PWID confirms → App removes the request from the PWID's list. If cancelled, nothing changes.

## 7. Exception Flows
- **E1 — No active helper:** PWID tries to send a request but has no Active supporter with help-request permission → App explains simply and shows a button to **Add a helper** (UC-02). It also shows MINDS contact information as a backup.
- **E2 — Nothing selected:** PWID taps Send without choosing a problem type → App highlights the buttons with "Please choose what's wrong".
- **E3 — Note too long or not allowed:** Note is over the character limit, or looks like it contains a password / OTP → App asks the PWID to shorten it and reminds them never to share passwords or codes.
- **E4 — No response after a set time:** No supporter has opened the request (e.g. after 15 minutes) → App tells the PWID gently and offers to **send to another helper** or shows MINDS contact information.
- **E5 — Alerts paused:** Automatic alerts are paused in UC-02 → no automatic alert is sent, but the manual "I need help" button still works.
- **E6 — Supporter lost permission:** Supporter was removed or their permission was turned off (UC-02) → they can no longer open the request; App shows "You no longer have access".
- **E7 — Connection or saving error:** App keeps the PWID's choices on screen, does not show "Sent" falsely, and offers **Try Again**.
- **E8 — Unauthorised access:** A user tries to view or change another PWID's requests → App blocks the action.

## 8. Postconditions
- **When sent:** A help request is saved with problem type, optional note, date/time and status **Sent**, and only allowed supporters are alerted.
- **When responded to:** Status is updated (Seen / Helping / Resolved), and the PWID can see it straight away.
- **When cancelled:** Status is **Cancelled**, and supporters are told the PWID is OK.
- **When cleared:** The request no longer shows in the PWID's list.
- **On error or cancel:** No data is changed, and no alert is sent falsely.
- No supporter receives more information than the PWID's consent settings allow.

## 9. CRUD Summary
- **Create:** PWID sends a help request (Main Flow, A1); system creates an automatic alert (A2).
- **Retrieve:** PWID views their requests and statuses (A3); supporter views alerts (A4).
- **Update:** Supporter changes status and replies (A4); PWID adds a note (A5) or cancels (A6).
- **Delete:** PWID removes resolved or cancelled requests from their list (A7).

## 10. Links to Other Features
- **UC-01 Link/Message Safety Check (Dimas):** "Ask for Help" on a result starts A1; a Potential Scam result can start A2.
- **UC-02 Trusted Supporter & Consent Management (Gad):** decides who receives each request, what they can see, and whether automatic alerts are paused.
- **Profile & Support Level Management:** support level can decide whether automatic alerts are on by default and how soon E4 triggers.

## 11. User Journey
### Step 1: Something feels wrong
- **How the user feels:** Scared, confused or rushed ("They said my account will be closed!").
- **How our app helps:** One big **"I need help"** button on the home screen, always easy to find.

### Step 2: Say what's wrong
- **How the user feels:** Doesn't know how to explain, worried about being judged.
- **How our app helps:** Picture buttons instead of typing; the note is optional, and voice input is available.

### Step 3: Check what will be shared
- **How the user feels:** Worried helpers will see private chats.
- **How our app helps:** A short "will see / will NOT see" summary before sending.

### Step 4: Wait for help
- **How the user feels:** Anxious, tempted to just reply or pay to make it stop.
- **How our app helps:** A calm message ("Don't reply or pay anyone yet") and a live tracker: Sent → Seen → Helping → Resolved.

### Step 5: Get help and close it
- **How the user feels:** Relieved, wants to move on and keep things private.
- **How our app helps:** Supporter's reply appears on the request; PWID can mark "I'm OK now" and clear it from their list.

## 12. Proposed Wireframe Screens
1. **Home** with the "I need help" button (shared team screen)
2. **Ask for Help:** problem-type buttons, optional note, "will see / will NOT see" summary, Send button
3. **Request Status:** tracker, supporter reply, "Add a note" and "I'm OK now" buttons
4. **My Help Requests:** list of request cards (with empty state "No help requests yet")
5. **Supporter Alert view:** what the PWID shared, "I'm helping" / "Resolved" buttons, reply box
6. Pop-ups: Cancel confirmation, Remove confirmation, No helper (E1), No response yet (E4)

*Minimum for the Week 9 prototype: screens 2, 3 and 4, with pop-ups. Screen 5 is nice to have.*

## 13. Design Assumptions to Validate
- The Week 9 prototype uses simulated alerts and statuses; no real SMS/email is sent.
- The no-response time in E4 (e.g. 15 minutes) is a placeholder to agree with the team.
- Problem-type buttons and wording should be checked with the team (and MINDS if possible) for clarity.
- Handoffs from UC-01 and consent rules from UC-02 must be agreed with Dimas and Gad.

## 14. AI Collaboration Record
- **AI tool:** Claude
- **Prompt summary:** Draft a use case for Help Request / Alert Management linked to the team's Safety Check and Trusted Supporter use cases.
- **AI-assisted sections:** Initial draft of all sections above.
- **Student evaluation and refinements:** [Fill in: what you kept, changed or removed, and why]
- **Self-check:** [Fill in]
- **Peer review and annotations:** [Fill in after team review]
- **Wireframe prompts and refinement records:** [Add after the Figma exercise]
