Use Case: Trusted Supporter & Consent Management
1. Goal
Allow a Person with Intellectual Disability (PWID) to add, manage, and remove trusted supporters while choosing exactly what online safety alerts can be shared, protecting their privacy, personal space, and independence. 
2. Actors
•	PWID (Primary Actor): Adds or removes trusted supporters, chooses and updates what alerts can be shared, pauses alerts when needing personal space, and checks who has access. 
•	Trusted Supporter (Secondary Actor): A family member, caregiver, or trusted contact who receives an invite, reviews the exact permissions granted, accepts or declines the role, and receives alerts only within the PWID's chosen boundaries. 
•	MINDS Admin (Supporting Actor): Supports PWIDs with higher cognitive support needs during setup or changing support arrangements, without overriding the PWID's consent choices. 
3. Before it starts
•	The PWID is logged into the app with an active profile and support level. 
•	To respond to an invite, the Trusted Supporter has received an active invitation link or code.
4. Main steps
1.	PWID taps My Trusted Helpers on the home screen → App displays cards for all current supporters showing their name, relationship, status (Active, Pending, Paused), and simple icons of what they can see.
2.	PWID taps Add a Helper → App opens a guided 3-step form starting at Step 1: Helper Details.
3.	PWID enters the supporter's Name, Relationship (e.g., Parent, Sibling, Social Worker), and Contact Info (phone number or email), then taps Next → App checks the inputs and moves to Step 2: Choose What They Can See.
4.	PWID turns on simple, plain-language switches (e.g., Alert them when I tap "Ask for Help", Alert them when I see a dangerous link or unusual payment, Share short warning summary only — never private chats) and taps Review → App moves to Step 3: Review & Confirm and displays a simple, non-judgemental summary of what is shared and what stays private. 
5.	PWID reviews the summary (with optional audio read-aloud) and taps Confirm & Send Invite → App saves the supporter as Pending, logs the consent settings, sends the invitation, and returns to My Trusted Helpers with a confirmation banner.
6.	Trusted Supporter opens the invitation link → App shows the PWID's name and a read-only list of the exact alerts they will receive and what remains private. 
7.	Trusted Supporter taps Accept → App changes the supporter's status from Pending to Active and notifies the PWID.
5. Other paths
•	Supporter declines the invite: On the invitation screen, the Trusted Supporter taps Decline → App sets the status to Declined and shows a gentle notice to the PWID with options to remove the card or invite someone else.
•	PWID pauses automatic alerts for personal space: The PWID opens a helper's card and toggles Pause Automatic Alerts (e.g., for 24 hours) → App temporarily stops automated scam alerts while keeping the manual "Ask for Help" button active. 
•	PWID updates permissions as independence changes: The PWID taps Change What They Can See on a helper's card, adjusts the switches, checks a simple "Before and After" summary, and taps Save Changes → App applies the new rules right away and notifies the supporter. 
•	Guided setup with a MINDS Admin or caregiver: A PWID with higher cognitive accessibility needs completes setup alongside a MINDS Admin or caregiver → App still requires an explicit PWID confirmation tap (large icon button with optional read-aloud) before saving consent. 
6. When things go wrong
•	Empty field: PWID leaves Name, Relationship, or Contact Info blank (or turns off all consent switches) and taps Next / Review → App stays on the screen, keeps already typed details, highlights the missing box, and displays a simple reminder (e.g., "Please enter your helper's name"). 
•	Wrong input: PWID enters a malformed email or invalid phone number → App stops progression and shows a plain-language example of the right format. 
•	Duplicate helper: PWID enters a contact that is already Active or Pending → App blocks the duplicate entry and displays a direct button to view or edit the existing helper instead.
•	User cancels mid-way: PWID taps Cancel or Back while adding or editing a helper → App shows a calm confirmation box ("Leave without saving?" with Stay and Leave buttons); tapping Leave discards unsaved changes and keeps all previous settings untouched. 
•	Expired or invalid invite link: Trusted Supporter opens an expired or already-used invite link → App shows a clear expiry message and gives the PWID a Resend Invite button on the helper's card.
•	Unauthorized edit attempt: Trusted Supporter tries to modify their own permissions → App blocks the action and reminds them that only the PWID can change consent and privacy settings. 
•	System / connection error: Internet drops or saving fails → App prevents partial changes from being saved, keeps the user's selections on screen, and shows a reassuring Try Again button. 
7. After it ends
•	When saved or accepted: The supporter's details, status (Pending, Active, Paused, or Declined), and chosen consent rules are saved; a timestamped record is added to the consent history; and alert features (like Help Request / Alert Management) immediately follow the updated rules. 
•	When removed: All permissions for that supporter are revoked right away, the card is removed from the active list, the removal is logged, and the supporter is notified that alerts have stopped. 
•	When cancelled or on error: No data is changed and all previous supporter settings remain intact. 
8. CRUD
•	Create: PWID adds a new trusted supporter with their name, relationship, contact details, and selected consent rules. 
•	Retrieve (View): PWID views all supporters as accessible cards, searches by name or filters by status, and opens a helper's details to check active permissions and consent history. 
•	Update (Edit): PWID edits a helper's contact details or consent switches, pauses/unpauses automatic alerts, or resends an invite; Trusted Supporter updates their status to Active or Declined. 
•	Delete: PWID removes a supporter (after a calm, reassuring confirmation prompt), immediately revoking access and removing them from the active list.
## 9. User Journey

### Step 1: Open "My Trusted Helpers"
* **How the user feels:** Unsure who can see their online activity or worried about losing their privacy.
* **How our app helps:** Shows large, high-contrast helper cards with clear status tags (`Active`, `Pending`, `Paused`) and simple permission icons so the PWID can see their full support circle at a glance.

### Step 2: Enter Helper Details
* **How the user feels:** Easily overwhelmed or frustrated by long, cluttered forms.
* **How our app helps:** Breaks setup into 3 short steps (`Step 1 of 3`) with large text fields, simple labels, and friendly error hints that keep already typed details intact.

### Step 3: Choose Consent Rules
* **How the user feels:** Worried that a helper might read their private chats or judge their online choices.
* **How our app helps:** Uses plain-language, non-judgemental toggle switches with icons and displays a highlighted privacy assurance box confirming that private messages and browsing history are never shared.

### Step 4: Review & Send Invite
* **How the user feels:** Uncertain whether they tapped the right options and wants reassurance before sending.
* **How our app helps:** Displays a short, plain-language summary of what will and will not be shared, offers an optional audio read-aloud button, and provides clear **Edit** and **Confirm & Send Invite** buttons.

### Step 5: Supporter Responds to Invite
* **How the user feels:** Wants to support the PWID safely without overstepping their personal space.
* **How our app helps:** Shows the supporter a read-only summary of the exact alert boundaries before they tap **Accept** or **Decline**, ensuring both sides agree on the rules.

### Step 6: Edit, Pause, or Remove Helper
* **How the user feels:** Wants more independence over time, needs temporary personal space, or feels uncomfortable keeping a helper connected.
* **How our app helps:** Provides a one-tap **Pause Automatic Alerts** toggle, a simple Before/After preview when editing permissions, and a calm, reassuring confirmation prompt when removing a helper. 

This is part of a app with other features.
The app is meant to operate on the phone screen
Make the declined tag purple
 
