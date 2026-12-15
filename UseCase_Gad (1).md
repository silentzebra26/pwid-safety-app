# Use Case: Profile & Support Management

**Project:** SafeCircle\
**Feature owner:** Gad\
**Primary user:** Person with Intellectual Disability (PWID)

## 1. Goal

Allow a PWID to create and manage their SafeCircle account and personal
profile, choose a support level that matches the help they want, and
control accessibility settings. The feature should be easy to
understand, respectful, and safe while supporting independence and
privacy.

## 2. Actors

-   **PWID (Primary Actor):** Creates an account, logs in, views and
    updates their profile, chooses their support level, and changes
    accessibility settings.
-   **Helper / Trusted Supporter (Secondary Actor):** Helps the PWID
    understand a proposed reduction in support and agrees before a lower
    support level is applied. A helper cannot independently change the
    PWID's preferences.
-   **SafeCircle App (Supporting Actor):** Validates account details,
    saves profile and settings, applies accessibility preferences
    throughout the app, and enforces safeguards for support-level
    changes.

## 3. Before it starts

-   The user can access SafeCircle.
-   To create an account, the user has a valid phone number.
-   To manage an existing profile, the user is logged in.
-   To lower a support level, a helper who can take part in the agreed
    confirmation process is available.

## 4. Main steps

### A. Create an account

1.  The user opens SafeCircle and taps **Create an Account**.
2.  The app asks **Who are you?** and offers **I'm using this app for
    myself** and **I'm helping someone**.
3.  The user chooses the relevant option. The app guides them through
    one short task at a time.
4.  The user enters **My name** and **My phone number**. The phone
    number must contain exactly 8 digits and start with 8 or 9.
5.  The app validates the details. If valid and not already registered,
    the app continues with setup and saves the account when the user
    confirms.
6.  The app guides the user to choose a support level and accessibility
    preferences.
7.  The app confirms that the account has been created and provides a
    clear way to continue to the home screen.

### B. Choose a support level

1.  During setup, the app asks **How much help do I want?**
2.  The user chooses one of three options:
    -   **I can do most things myself** --- short warnings and fewer
        pop-ups.
    -   **I like some help** --- clear warnings with simple reasons.
    -   **I need lots of help** --- step-by-step warnings and read-aloud
        support turned on.
3.  No option is pre-selected. **Next** stays unavailable until the user
    chooses.
4.  If unsure, the user can tap **Help me choose** and answer a few
    short guiding questions.
5.  The user can tap **Read aloud** to hear the information.
6.  The app saves the selected level and applies the matching guidance
    style.

### C. View and edit profile and settings

1.  The user opens **Me** or **My Profile** from the app navigation.
2.  The app displays the user's saved profile details and current
    support level.
3.  The user chooses **Edit** to update details that the app allows them
    to change.
4.  The user opens **Reading and Display Settings** to choose text size,
    contrast, and read-aloud preferences.
5.  When the user selects **Extra large text** or **High contrast**, the
    change is visibly applied across the app, not only shown as a saved
    selection on the settings page.
6.  The app confirms the change and keeps the user's choices when they
    move to another screen or return to the app.

### D. Safeguard when lowering support

1.  The user opens support-level settings and chooses a lower level.
2.  The app explains that the change will reduce some guidance and asks
    **Are you sure you want to lower your support level?**
3.  If the user chooses **No**, the change is cancelled and the current
    level remains.
4.  If the user chooses **Yes**, the app asks the user to enter their
    PIN.
5.  After the correct PIN is entered, the app asks the helper to review
    and agree to the proposed reduction.
6.  The lower support level is applied only after the PIN check and
    helper agreement are completed.
7.  The app confirms the change and lets the user review their current
    support level.

## 5. Other paths

-   **Unsure which level to choose:** The user taps **Help me choose**.
    The app asks simple guiding questions and explains the options. The
    user makes the final choice.
-   **Wants to hear the screen:** The user taps **Read aloud** and the
    app reads the relevant text aloud.
-   **Changes their mind before saving:** The user taps **Back** or
    **Cancel**. Unfinished changes are discarded.
-   **Wants more support:** The user chooses a higher level and
    confirms. The app updates the level and applies the corresponding
    guidance.
-   **Wants greater accessibility:** The user selects a larger text size
    or higher contrast. The app previews and applies the setting
    throughout the interface.
-   **Helper does not agree to a reduction:** The app does not lower the
    level. The current level stays active.
-   **No helper is available:** The current level remains. The app
    explains that the reduction cannot be completed until the required
    helper agreement is provided.

## 6. When things go wrong

-   **Wrong number of phone digits:** The app checks the length before
    checking whether the number already has an account. For example, for
    `9858382`, it says **A phone number has 8 numbers. You typed 7.** It
    must not show an account-already-exists message for an
    invalid-length number.
-   **Invalid starting digit:** If the number does not start with 8 or
    9, the app explains the expected format in simple language.
-   **Phone number already registered:** If the number is valid but
    already in use, the app explains that an account already exists and
    offers **Log in**.
-   **Required information missing:** The app highlights the missing
    field, gives a short instruction, and keeps information already
    entered.
-   **Incorrect PIN:** The app explains that the PIN is incorrect and
    allows another attempt without changing the current support level.
-   **Helper agreement not given:** The reduction is cancelled and the
    existing level remains.
-   **User cancels the reduction:** The existing level remains
    unchanged.
-   **Settings fail to save:** The app keeps the previous settings,
    explains that the change did not save, and offers **Try again**.
-   **Accessibility setting does not apply:** The app does not show a
    false success message. It keeps the previous setting or clearly
    shows that the change failed.
-   **Connection is lost:** The app avoids saving partial changes and
    gives the user a clear way to retry.

## 7. After it ends

-   **Account created:** The account and phone number are saved.
-   **Profile updated:** Changed profile details are saved and displayed
    on the profile page.
-   **Support level selected or changed:** The level is saved and used
    to determine the amount and style of guidance shown.
-   **Support reduction not fully approved:** The previous level remains
    unless the confirmation, PIN, and helper agreement steps are
    completed.
-   **Accessibility settings changed:** Text size, contrast, and
    read-aloud preferences are saved and visibly applied throughout the
    app.
-   **User cancels or an error occurs:** No incomplete change is saved.
    Previous profile details, support level, and settings remain
    unchanged.

## 8. CRUD

-   **Create:** The user creates a SafeCircle account by choosing how
    they will use the app and entering their name and valid 8-digit
    phone number. During setup, they choose a support level and
    accessibility preferences.
-   **Retrieve (View):** The user views their profile details, current
    support level, and saved accessibility settings from **Me / My
    Profile**.
-   **Update (Edit):** The user edits permitted profile details, changes
    their support level through the required confirmation process, and
    updates text size, contrast, and read-aloud preferences.
-   **Delete:** The user can request account deletion from profile or
    account settings. The app explains the effect, asks for explicit
    confirmation, and only then deletes the account. **If account
    deletion is not implemented in the current prototype, describe it as
    a requirement that is not yet demonstrated, not as a working
    feature.**

## 9. User Journey

### Step 1: Start creating an account

-   **How the user may feel:** Unsure where to begin or worried that
    sign-up will be difficult.
-   **How the app helps:** Shows two clear choices --- **I'm using this
    app for myself** and **I'm helping someone** --- with friendly
    illustrations and simple wording.

### Step 2: Enter personal details

-   **How the user may feel:** Overwhelmed by too many questions or
    unfamiliar words.
-   **How the app helps:** Shows one task at a time, uses first-person
    labels such as **My name** and **My phone number**, and accepts an
    8-digit phone number instead of requiring email.

### Step 3: Choose a support level

-   **How the user may feel:** Unsure how much help they need.
-   **How the app helps:** Uses **I can do most things myself**, **I
    like some help**, and **I need lots of help**, with clear
    descriptions, friendly illustrations, **Read aloud**, and **Help me
    choose**. Nothing is pre-selected.

### Step 4: Review my profile

-   **How the user may feel:** Wants to check that their details and
    choices are correct.
-   **How the app helps:** Shows saved information in a simple profile
    page with a clear **Edit** option.

### Step 5: Change how much help I get

-   **How the user may feel:** Wants more independence but may not fully
    understand what reducing support changes.
-   **How the app helps:** Explains the change, asks **Are you sure?**,
    checks the user's PIN, and requires helper agreement before lowering
    the level. The existing level stays in place if any step is
    incomplete.

### Step 6: Make the app easier to use

-   **How the user may feel:** May find text difficult to read or need
    clearer visual differences.
-   **How the app helps:** Provides text-size, contrast, and read-aloud
    settings that visibly affect the app.

## 10. Accessibility and design requirements

-   Use plain, respectful, first-person wording.
-   Aim for 18px body text and do not go below 16px for essential
    information.
-   Keep one main task on each setup screen.
-   Use large buttons with clear labels and enough space between them.
-   Use friendly illustrations to support understanding.
-   Do not rely on colour alone to show a selected option; include a
    clear tick or other visible indicator.
-   Provide **Read aloud** for important choices and instructions.
-   Keep the home screen uncluttered and use short, friendly messages.
-   Ensure text-size and contrast settings visibly apply across the app.
-   Keep the user in control and explain important changes before they
    happen.

## 11. Prototype scope and assumptions to verify

This use case records the intended behaviour from the SafeCircle design
discussions. Before submission, compare it with the current prototype: -
Confirm whether account deletion is implemented. If not, state that
Delete is documented but not demonstrated. - Confirm the PIN setup and
recovery process. This use case only specifies the PIN check before
lowering support. - Confirm how helper agreement is recorded. Do not
claim a real notification or approval service exists unless
implemented. - Confirm which profile fields can be edited after account
creation. - Confirm that accessibility settings persist and apply across
multiple screens, not only on the settings screen.
