# UC-04: Profile & Support Level Management (PWID/Supporter)

**Student:** [Your name]
**Project partner:** MINDS
**Status:** AI-assisted first draft — pending student and peer review

**Problems addressed:**
- P1: One-size-fits-all apps don't fit PWIDs, so the app is too restrictive for some and not protective enough for others
- P3: Support needs change over time, but most apps don't change with them
- (Also covers P2: accessibility preferences such as bigger text, simpler words and read-aloud)

## 1. Goal
Let a user register as a PWID or a Supporter, and let a PWID choose a support level and accessibility settings that match how independent they are, so the rest of the app gives the right amount of help, and can be changed as their needs change.

## 2. Actors
- **PWID (Primary Actor):** Registers, chooses a support level and accessibility settings, views and updates their profile, deletes their profile.
- **Trusted Supporter (Secondary Actor):** Registers a supporter profile (needed before accepting an invite in UC-02), views and updates their own profile, and can *suggest* a support level change, which the PWID must approve.
- **System (Supporting):** Applies the support level and accessibility settings across the other features.

## 3. Trigger
- A new user opens the app for the first time and taps **"Create account"**, OR
- A supporter opens an invite link from UC-02 and has no account yet, OR
- An existing user opens **My Profile** to view or change their details.

## 4. Preconditions
- The user has the app open and an internet connection.
- For Update / Delete: the user is logged in.
- For a supporter suggestion: the supporter is an Active helper of that PWID (UC-02).

## 5. Support Levels (shown in plain language)
| Level | What the PWID sees | What it means for the app |
|---|---|---|
| **"I can do most things myself"** (Independent) | Short warnings, fewer pop-ups | Light friction in Safety Check; automatic alerts off by default |
| **"I like some help"** (Some support) | Clear warnings with simple reasons | Medium friction; automatic alerts for Potential Scam on by default (PWID can change) |
| **"I need lots of help"** (More support) | Step-by-step warnings, read-aloud on | Strong friction (extra "Are you sure?" step); automatic alerts on; faster "no response" reminder in UC-03 |

*The exact effects are placeholders for the team to agree on.*

## 6. Main Flow (Create a PWID profile and choose a support level — Create)
1. User taps **"Create account"** → App asks **"Who are you?"** with two large picture buttons: **"I'm using this app for myself"** (PWID) and **"I'm helping someone"** (Supporter).
2. User taps **"I'm using this app for myself"** → App opens a short 3-step setup (**Step 1 of 3**).
3. **Step 1 — About me:** PWID enters a display name, mobile number or email, and a password (or simple PIN) → App checks the inputs and moves to Step 2.
4. **Step 2 — How much help do I want?:** App shows the 3 support levels as large cards with icons and one-line explanations (optional read-aloud). PWID taps one → App moves to Step 3.
5. **Step 3 — Make it easy to read:** PWID chooses accessibility settings with simple switches and a live preview: **Bigger text**, **Simple words**, **Read aloud**, **Show icons with words** → App updates the preview straight away.
6. App shows a short summary: *"You chose: I like some help. Text: Big. Read aloud: On. You can change this anytime in My Profile."*
7. PWID taps **"Finish"** → App saves the profile, support level and settings, and opens the Home screen using the chosen settings.

## 7. Alternate Flows
### A1 — Register as a Supporter (Create, linked to UC-02)
1. User taps **"I'm helping someone"** (or opens an invite link from UC-02).
2. User enters name, relationship type (e.g. Parent, Caregiver, MINDS staff), contact and password.
3. App saves the supporter profile. If they came from an invite, App returns them to the invite screen in UC-02 to Accept or Decline.

### A2 — PWID unsure which level to pick
1. On Step 2, PWID taps **"Help me choose"**.
2. App asks 2–3 simple yes/no questions (e.g. "Do you sometimes feel unsure if a message is real?").
3. App suggests a level; PWID can accept it or pick another.

### A3 — Guided setup with a supporter or MINDS staff
1. PWID sets up the app with a caregiver or MINDS staff beside them.
2. The helper can explain the options, but the **PWID must tap to confirm** their own support level and settings.

### A4 — View my profile (Retrieve)
1. User opens **My Profile**.
2. App shows name, contact, role (PWID / Supporter), support level (with icon and plain words) and accessibility settings.
3. For PWIDs, App also shows a link to **My Trusted Helpers** (UC-02).

### A5 — Change my support level (Update)
1. PWID taps **"Change how much help I get"**.
2. App shows the 3 levels with the current one highlighted, plus a simple **"Before → After"** summary of what will change (e.g. "Warnings will be shorter. Mum will no longer get automatic alerts.").
3. PWID taps **"Save"** → App applies the new level right away, and active supporters are told the level changed (not why).

### A6 — Supporter suggests a support level change (Update, linked to UC-02)
1. Supporter opens the PWID's card and taps **"Suggest a change"**, then picks a level and adds an optional short reason.
2. PWID gets a gentle notice: *"Mum suggests: I like some help. Do you agree?"*
3. PWID taps **"Yes, change it"** or **"No, keep mine"**. **Nothing changes without the PWID's tap.**

### A7 — Edit my details or accessibility settings (Update)
1. User taps **"Edit"** on My Profile.
2. User changes name, contact or accessibility switches (with live preview).
3. User taps **"Save"** → App saves and applies the changes straight away.

### A8 — Delete my profile (Delete)
1. User taps **"Delete my account"** at the bottom of My Profile.
2. App explains in simple words what will happen: *"Your account, your helpers list and your help requests will be removed. Your helpers will stop getting alerts."*
3. App asks the user to type their PIN/password and tap **"Delete"** (protective friction).
4. App removes the profile, removes all supporter links (UC-02), stops all alerts (UC-03) and shows a goodbye message. If the user taps **"Keep my account"**, nothing changes.

## 8. Exception Flows
- **E1 — Empty field:** Name, contact or password is blank → App stays on the step, keeps typed details, highlights the box and shows a simple reminder (e.g. "Please enter your name").
- **E2 — Wrong format:** Invalid phone number or email → App shows a plain-language example of the right format.
- **E3 — Account already exists:** Contact is already registered → App shows "You already have an account" with a **Log in** button.
- **E4 — Weak password / PIN:** Too short or too simple → App explains simply and shows an example of a stronger one.
- **E5 — No support level chosen:** PWID taps Next on Step 2 without choosing → App highlights the cards and suggests **"Help me choose"** (A2).
- **E6 — Leave mid-way:** User taps Back or Cancel during setup or edit → App asks "Leave without saving?" (Stay / Leave); nothing is saved if they leave.
- **E7 — Supporter tries to change the level directly:** App blocks it and reminds them only the PWID can change it; they can use **"Suggest a change"** (A6).
- **E8 — Wrong PIN when deleting:** App does not delete and lets the user try again.
- **E9 — Connection or saving error:** App keeps the user's choices on screen, does not show "Saved" falsely, and offers **Try Again**.
- **E10 — Unauthorised access:** A user tries to view or edit someone else's profile → App blocks the action.

## 9. Postconditions
- **When created:** A PWID or Supporter profile is saved with role, contact, and (for PWIDs) support level and accessibility settings; Home opens with those settings.
- **When updated:** New support level or settings are saved and applied straight away across Safety Check (UC-01), Trusted Supporters (UC-02), Help Requests (UC-03) and Learning Content.
- **When a suggestion is declined:** Nothing changes.
- **When deleted:** The profile, its supporter links and its help requests are removed, and no more alerts are sent.
- **On cancel or error:** No data is changed.

## 10. CRUD Summary
- **Create:** PWID registers and chooses a support level (Main Flow); Supporter registers (A1).
- **Retrieve:** User views their profile, support level and settings (A4).
- **Update:** PWID changes support level (A5) or details/accessibility (A7); supporter suggests a change that the PWID approves (A6).
- **Delete:** User deletes their profile, with linked data removed (A8).

## 11. Links to Other Features
- **UC-01 Link/Message Safety Check (Dimas):** support level sets how strong the warning and friction are on a risky result.
- **UC-02 Trusted Supporter & Consent Management (Gad):** supporters need a profile (A1) to accept invites; support level can set the default "safe settings"; supporters can only *suggest* level changes (A6); deleting a profile removes all helper links.
- **UC-03 Help Request / Alert Management:** support level sets whether automatic alerts are on by default and how fast the "no response yet" reminder triggers; deleting a profile stops all alerts.
- **Learning Content / Scam Awareness:** support level can decide which lessons are shown first (e.g. simpler picture-based lessons for "I need lots of help").
- **All features:** accessibility settings (bigger text, simple words, read-aloud, icons) apply on every screen.

## 12. User Journey
### Step 1: First time opening the app
- **How the user feels:** Unsure what the app is for, worried it will be complicated.
- **How our app helps:** Just two big picture buttons: "I'm using this app for myself" or "I'm helping someone".

### Step 2: Choosing how much help
- **How the user feels:** Doesn't want to feel "babysat", but also doesn't want to be scammed.
- **How our app helps:** Three friendly, non-judgemental choices in their own words, with "Help me choose" if unsure.

### Step 3: Making it easy to read
- **How the user feels:** Frustrated by small text and long sentences.
- **How our app helps:** Simple switches with a live preview, so they see the change before saving.

### Step 4: Life changes
- **How the user feels:** More confident now, or more careful after a scare.
- **How our app helps:** "Change how much help I get" with a clear Before → After summary; supporters can only suggest, never force.

### Step 5: Leaving the app
- **How the user feels:** Wants to be sure nothing is left behind.
- **How our app helps:** A clear explanation of what will be removed, plus a PIN check to stop accidental deletion.

## 13. Proposed Wireframe Screens
1. **Welcome / "Who are you?"** — two large role buttons
2. **Setup Step 1: About me** — name, contact, password/PIN
3. **Setup Step 2: How much help do I want?** — 3 support level cards + "Help me choose"
4. **Setup Step 3: Make it easy to read** — accessibility switches + live preview + summary + Finish
5. **My Profile** — details, support level, settings, Edit, "Change how much help I get", Delete
6. Pop-ups: Before → After level change, supporter suggestion notice, Delete confirmation with PIN, Leave without saving

*Minimum for the Week 9 prototype: screens 1, 3, 4 and 5, with pop-ups. Screen 2 can be simple.*

## 14. Design Assumptions to Validate
- The three support levels and their effects on other features are placeholders to agree with the team.
- The Week 9 prototype uses simulated data; settings are shown changing, but full cross-feature effects may be demonstrated only partly.
- Level names and wording should be checked for clarity and respect (ideally with MINDS input).
- Whether supporters are notified of level changes must be agreed with the UC-02 owner.

## 15. AI Collaboration Record
- **AI tool:** Claude
- **Prompt summary:** Draft a use case for Profile & Support Level Management linked to the team's Safety Check, Trusted Supporter and Help Request use cases.
- **AI-assisted sections:** Initial draft of all sections above.
- **Student evaluation and refinements:** [Fill in: what you kept, changed or removed, and why]
- **Self-check:** [Fill in]
- **Peer review and annotations:** [Fill in after team review]
- **Wireframe prompts and refinement records:** [Add after the Figma exercise]
