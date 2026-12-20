# Use Case: Help Request

**Project:** SafeCircle  
**Feature owner:** Preston  
**Primary user:** Person with Intellectual Disability (PWID)

## 1. Goal

Allow a PWID to quickly and safely ask for help from a trusted helper when they feel confused, unsafe, or stuck while using SafeCircle or in daily life. The feature should be easy to find, reassuring, and simple to complete without overwhelming the user.

## 2. Actors

- **PWID (Primary Actor):** Starts a help request, chooses what kind of help they need, confirms sending the request, and views updates or cancels if needed.
- **Helper / Trusted Supporter (Secondary Actor):** Receives the help request, reviews the details (type of help, optional message or context), and responds to support the PWID.
- **SafeCircle App (Supporting Actor):** Provides clear one-tap access to help, guides the user through short steps, validates required choices, saves/tracks request status, and handles errors safely.

## 3. Before it starts

- The user can access SafeCircle and is logged in (or can reach the help button from the main screen).
- At least one trusted helper is linked to the user's account.
- The user's device has a working connection if sending a live request (for prototype purposes, simulated confirmation may be used).

## 4. Main steps

### A. Start a help request

1. The user taps the clearly labelled **Ask for Help** / **Help Request** button from the home screen or navigation bar.
2. The app opens a calm, uncluttered screen asking **What do you need help with?**
3. The user can tap **Read aloud** at any time to hear the instructions and options.

### B. Choose the type of help

1. The user chooses one simple option using large, icon-supported buttons (for example: **I am confused**, **I need to talk to someone**, **I feel unsafe**, or **Other help**).
2. No option is pre-selected. **Next** or **Send** stays unavailable until the user chooses an option.
3. If applicable, the user can add a short optional note or choose a quick reply (e.g., **Call me**, **Message me**, **Come help me**).

### C. Review and send the request

1. The app shows a simple summary of who will be contacted and what help was requested.
2. The user taps **Send Help Request** (or **Ask for Help Now**).
3. The app confirms that the request has been sent, shows who was notified, and displays a calm reassurance message with clear next steps (e.g., **Your helper has been told. Stay on this screen or wait for a call.**).

### D. View status, update, or cancel a request

1. The user can open **My Help Requests** (or stay on the status screen) to see whether the request is **Waiting**, **Seen**, or **Done**.
2. If the user no longer needs help, they can tap **Cancel Request** and confirm **Yes, cancel**.
3. Once resolved, the user or helper can mark the request as **Done / I'm okay now**.

## 5. Other paths

- **Wants to hear the screen:** The user taps **Read aloud** and the app reads the options and confirmation details aloud.
- **Changes their mind before sending:** The user taps **Back** or **Cancel**. No request is sent.
- **Urgent safety situation:** If the user selects an urgent option (e.g., **I feel unsafe**), the app prioritizes clear, immediate contact options (such as calling a trusted helper or emergency number).
- **Wants to pick a specific helper:** If more than one helper is linked, the user can choose who to ask before sending.

## 6. When things go wrong

- **No helper linked:** The app explains in plain language that no trusted helper is set up yet and guides the user to add one in **Profile & Support Management** or call an emergency contact.
- **No option selected:** The app keeps **Next / Send** disabled or highlights the choices with a short reminder: **Please tap one option first.**
- **Request fails to send / connection lost:** The app does not show a false success message. It clearly says **We could not send your request** and offers a large **Try again** button (plus a direct call option if urgent).
- **Accidental tap:** The review/confirmation step prevents accidental requests from being sent immediately, and **Cancel Request** lets the user stop an active request easily.

## 7. After it ends

- **Request sent:** The help request is saved with its status and timestamp, and the helper is shown the user's selected need.
- **Request cancelled:** The status updates to cancelled, and no further action is requested from the helper.
- **Request resolved:** The request is marked as completed and saved in the user's history (if history is included in the prototype).
- **Send error:** No false confirmation is shown; the user can retry or choose another way to get help.

## 8. CRUD

- **Create:** The user creates a new help request by choosing the type of help, optionally adding a short note or preferred contact method, and confirming to send it.
- **Retrieve (View):** The user views their active help request status, confirmation details, and (if included) past requests.
- **Update (Edit):** Before sending, the user can edit their chosen help type or note. After sending, the user can update the status (e.g., mark **I'm okay now** / **Done**).
- **Delete / Cancel:** The user can cancel or remove an active request with clear confirmation so helpers are not left waiting. **If full deletion or history management is not implemented in the current prototype, describe it as a requirement rather than a working feature.**

## 9. User Journey

### Step 1: Realise I need help
- **How the user may feel:** Worried, confused, or overwhelmed.
- **How the app helps:** Shows a large, easy-to-spot **Ask for Help** button with calm wording and friendly icons.

### Step 2: Say what kind of help I need
- **How the user may feel:** Unsure how to explain the problem in long sentences.
- **How the app helps:** Uses short, first-person choices with icons, **Read aloud**, and optional quick messages—one main task per screen.

### Step 3: Check and send
- **How the user may feel:** Anxious about tapping the wrong thing or bothering someone.
- **How the app helps:** Displays a simple summary before sending and reassures the user that asking for help is okay.

### Step 4: Wait for support
- **How the user may feel:** Nervous while waiting for a response.
- **How the app helps:** Shows a clear confirmation message, who is being contacted, and a simple status update—plus an easy **Cancel** button if they no longer need help.

## 10. Accessibility and design requirements

- Use plain, calm, respectful, first-person wording.
- Aim for 18px body text and do not go below 16px for essential information.
- Keep one main task on each screen to reduce cognitive load.
- Use large buttons with clear labels and generous spacing.
- Do not rely on colour alone to show urgent states or selected options; pair with icons and text labels.
- Provide **Read aloud** for important choices, instructions, and confirmations.
- Respect app-wide accessibility preferences (extra-large text and high contrast) set in **Profile & Support Management**.

## 11. Prototype scope and assumptions to verify

Before submission, compare this document against your actual **Help Request** screens in the team Figma file:
- Update the exact button labels and help-category options to match your Figma prototype.
- Confirm whether live helper notifications are simulated (mocked) or functional.
- Confirm whether **Request History**, **Edit**, and **Delete/Cancel** are demonstrated in the prototype.
- Confirm that **Read aloud**, **High contrast**, and **Extra-large text** states are represented accurately.
- Do not describe a backend or real-time emergency calling service as implemented unless it actually works in the prototype.
