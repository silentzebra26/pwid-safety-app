Student: Goh Yi Xuan
UC-05: Learning Content / Scam Awareness Management
Figma Make Prototype Build Specification — SafeSteps
Project partner: MINDS
Use case: UC-05 — Learning Content / Scam Awareness Management
Document purpose: Use this Markdown as the direct build prompt for the UC-05 Figma Make prototype.
Prototype status: Design and interaction specification. All data may be simulated; do not claim real authentication, notifications, AI scam detection or database integration.
PART A — IMPORTANT BUILD INSTRUCTIONS
Build a polished, clickable, mobile-first application prototype called SafeSteps. This document is the source of truth for the screens, visual design and interactions.

Do not create only a written explanation, wireframe description or static landing page. Build the actual screens and connect the buttons so the main journeys can be clicked through.
A1. Non-negotiable character requirement: Bob is a puppy
Bob must be a cute, friendly puppy/dog mascot. Bob is NOT a human, adult, teacher, boy or man.
- Use the same puppy character consistently throughout the learner experience.
- Bob should look warm, gentle, cheerful and non-threatening.
- Give Bob a simple, recognisable appearance, such as a small golden/cream puppy with floppy ears, a friendly face and a teal collar.
- Bob may appear waving, pointing to a safety tip, celebrating a correct answer or comforting the learner after an incorrect answer.
- Keep Bob's appearance consistent from screen to screen. Do not replace Bob with a human character.
- If a suitable illustration cannot be generated, use a consistent simple puppy illustration or puppy icon as a temporary visual. Do not use a human mascot.
A2. Main audience and experience
The primary user is a Person with Intellectual Disabilities (PWID), including autistic learners. The experience must be:
- Simple, calm, friendly and predictable.
- Visual-first, with short sentences and familiar words.
- Easy to navigate, with large buttons and clear labels.
- Encouraging rather than frightening, blaming or shaming.
- Designed around one main task per screen.
- Consistent in layout, button placement, colours and navigation.
- Suitable for a learner who may find long paragraphs or complicated choices difficult.
Use short sentences. Avoid dense paragraphs, technical cybersecurity terms and unnecessary decorative information. Explain unfamiliar terms in plain language.
A3. Mobile-first layout
Design the learner experience for a mobile viewport of approximately 390 × 844 px.
- Use a single-column layout on mobile.
- Keep important content and actions visible without horizontal scrolling.
- Use large touch targets and comfortable spacing.
- Use responsive layouts for wider screens, but do not design the main learner journey as a desktop-only website.
- Caregiver and Admin screens must also work on mobile. They may use a wider dashboard layout on desktop, but retain clear responsive behaviour.
- Keep navigation consistent and do not let fixed navigation cover buttons or lesson content.
A4. Brand and visual direction
App name: SafeSteps
Tagline: Learn. Check. Stay Safe.

Use a friendly, modern and calm visual style:
- Deep forest/teal green for primary navigation, headings and important panels.
- Warm coral/orange for primary action buttons and progress highlights.
- Soft cream/off-white backgrounds.
- Pale mint or sage for cards and supportive feedback.
- Soft yellow for safety tips and highlights.
- Rounded cards, gentle shadows and clear spacing.
- Friendly illustrations and simple line icons.
- Strong text contrast and readable typography.
The design should feel welcoming and polished, not childish or cluttered. Use a consistent visual system across learner, caregiver and Admin screens.
A5. Navigation and roles
Provide a clear way to access the three prototype roles:
1. PWID Learner — completes lessons and checks personal learning progress.
2. Authorised Caregiver — manages topic visibility for a linked PWID only.
3. MINDS Administrator — manages the master lesson library.
For prototype demonstration, a role-selection or demo account switcher may simulate access. Clearly treat this as a prototype demonstration, not real identity verification.

Do not show caregiver or Admin controls inside the normal PWID learner journey. Keep role-specific screens separate.
A6. Clickable prototype requirement
Connect the primary buttons and navigation elements. At minimum, the following must work in the prototype:
- Home → Learn → topic list → lesson introduction → story pages → activity → feedback → completion → progress.
- Wrong activity answer → gentle explanation → try again.
- Completed topic → reopen lesson.
- Caregiver role → linked learner topic settings → Hide/Restore → learner preview updates.
- Admin role → lesson library → view/edit/create → publish/hide → delete confirmation → updated lesson library.
- Ask for Help → a clearly labelled UC-03 handoff or simulated Help Request screen.
- Safety Check learning link → matching Guidebook topic, representing UC-01.
Where the real group feature is not yet connected, use a clearly labelled simulated handoff. Do not imply that a real notification or external service has been triggered.
PART B — UC-05 FUNCTIONAL REQUIREMENTS
B1. Use case description
Enable PWIDs to learn how to recognise and avoid online scams through short, visual and interactive learning materials.

The Anti-Scam Guidebook provides simple cartoon stories, scam examples, prevention tips and interactive activities. It connects with the group's Safety Check, Trusted Supporter, Help Request and Profile & Support Level features.
B2. Actors
Actor	Responsibility
PWID Learner	Views lessons, completes activities and checks learning progress.
Linked Authorised Caregiver	Manages topic visibility only for a linked PWID when authorised.
MINDS Administrator	Creates, views, edits, publishes, hides and deletes master lessons and activities.
System	Displays content, records learning progress, applies accessibility preferences and enforces role permissions.


B3. Scam topics
Display these five topics in the learner topic list:
1. Scam Messages
2. Scam Phone Calls
3. Online Shopping Scams
4. Job Scams
5. Relationship Scams
Learners may choose any topic that is published and visible to them. Recommended topics may be prioritised using the learner's UC-04 support level, but the recommendation must not unnecessarily block access to other available topics.
B4. Lesson completion rule
A lesson is marked Completed only when BOTH conditions are met:
1. The learner reaches the final screen of the cartoon story.
2. The learner answers the interactive activity correctly.
Incorrect answers must not mark the lesson complete. Give friendly feedback and allow unlimited retries. Completed lessons can be revisited, and their completed status must remain.
B5. Learning progress
Show:
- Overall completion percentage.
- Number of completed lessons.
- Stars earned.
- Each topic's status: Completed or Not started.
- A way to revisit completed lessons.
Use progress information as encouragement, not as a penalty or competition.
B6. Caregiver topic visibility
An authenticated caregiver who is linked to and authorised for a PWID may:
- View the linked learner's topics.
- See whether each topic is Visible or Hidden.
- Hide a topic for that linked learner.
- Restore a previously hidden topic.
- Preview the topic list as the learner sees it.
Hiding a topic changes only its visibility for that PWID. It does not delete the master lesson or erase the learner's existing progress. The caregiver cannot edit the master lesson content.
B7. MINDS Admin content management
An authorised MINDS Admin may:
- View the master lesson library.
- Create a lesson.
- View lesson details.
- Edit lesson content and activities.
- Save a lesson as Draft.
- Publish a lesson.
- Hide a published lesson.
- Delete a lesson after a confirmation step.
Distinguish clearly between:
- Draft: not available to learners.
- Published: eligible to appear in the learner topic list, subject to caregiver visibility.
- Hidden: removed from learner access without deleting the master content.
- Deleted: removed from the active lesson library after Admin confirmation.
PART C — LEARNER EXPERIENCE: SCREENS AND INTERACTIONS
Screen 1 — SafeSteps Home
Purpose: Welcome the learner and make the next step obvious.

Include:
- SafeSteps logo and tagline.
- Friendly greeting, such as “Hello! Ready to learn something new?”
- Large puppy Bob illustration. Bob must be a puppy.
- Short introduction: “Learn how to spot scams with short stories and simple activities.”
- Main button: Let's Learn
- Secondary button: My Progress
- Small reassurance statements:
  - Simple words
  - Learn at your own pace
  - Try as many times as you like
Interactions:
- Let's Learn → Screen 2: Choose a Topic.
- My Progress → Screen 8: Learning Progress.
- Settings → Screen 9: Accessibility Settings.
- Provide a clearly identifiable demo role switcher for caregiver/Admin access without placing those controls in the learner's main task area.
Screen 2 — Choose a Topic
Purpose: Let the learner choose a scam topic.

Heading: What would you like to learn?
Supporting text: “Pick any topic. You can stop and come back whenever you like.”

Display five large topic cards:
- Scam Messages — “Spot strange links and urgent messages.”
- Scam Phone Calls — “Know what to do when a caller pressures you.”
- Online Shopping Scams — “Shop safely and spot fake deals.”
- Job Scams — “Check job offers before sharing information.”
- Relationship Scams — “Stay safe when talking to people online.”
Each card should include:
- A simple, recognisable icon or illustration.
- Topic title.
- One short description.
- Lesson duration, if useful.
- Completed status when applicable.
- Start Lesson or Learn Again action.
Interactions:
- Selecting a topic → its lesson introduction.
- Completed topics remain selectable.
- Hidden or unpublished topics must not appear in the learner's list.
- Show a small “Recommended” label only when a topic is recommended by the learner's support-level settings.
Screen 3 — Lesson Introduction
Create a topic-specific introduction before the story begins.

For the example lesson Scam Phone Calls:

Heading: Stop. Hang up. Check.
Short description: “Learn what to do when a caller asks for private information.”

Include:
- Bob the puppy giving a short welcome.
- A clear lesson illustration.
- One short learning goal.
- Large Start Lesson button.
- Back to Topics action.
Interaction:
- Start Lesson → Screen 4: Cartoon Story, Story 1 of 5.
Screen 4 — Cartoon Story Lesson
Purpose: Teach the learner through a short, visual story.

Use a recurring fictional character named Mei as the person in the story. Bob is the puppy guide who helps explain what is happening. Do not confuse Mei with Bob.

For the Scam Phone Calls example, create five story stages:
Story	Title	Simple story text	Visual direction
1 of 5	A surprise call	“Mei gets a call from someone she does not know. The caller says he is from her bank.”	Mei receives a phone call. Bob appears as a small guide.
2 of 5	The caller creates worry	“He says, ‘Your account is in danger. You must act now!’ Mei starts to feel worried.”	Show Mei looking unsure while the caller's urgent words appear in a speech bubble.
3 of 5	He asks for a secret	“The caller asks Mei to read out the one-time code sent to her phone.”	Show a phone with a one-time code symbol. Never display a real code. Bob gives a safety tip.
4 of 5	Mei stops and checks	“Mei hangs up. She calls her bank using the number on the back of her card.”	Show Mei ending the call and checking a trusted bank contact method.
5 of 5	Mei stays safe	“The bank confirms the call was a scam. Mei did the right thing by stopping and checking.”	Show Mei feeling relieved. Bob celebrates gently.


Story layout:
- Story title and topic label at the top.
- Story progress indicator, such as Story 2 of 5.
- Large cartoon illustration or scene.
- Short text in large, readable type.
- Optional short safety-tip panel.
- Back and Next buttons.
- Keep the same story layout on all five pages.
Bob's role:
- Bob appears as a puppy guide, not as the human character in the story.
- Bob gives brief explanations and safety tips.
- Bob should not dominate the story illustration or obscure the lesson text.
Interactions:
- Next moves to the next story page.
- Back returns to the previous story page.
- On the final story page, show Try the Activity.
- Reaching the final story page satisfies the story part of the lesson completion rule, but does not complete the lesson by itself.
Screen 5 — Interactive Activity
Heading: What should Mei do?

Question text:
“The caller says her bank account is in danger and asks for her one-time code.”

Show a clear speech bubble:
“Tell me the code now, or your account will be locked!”

Provide three large answer choices:

A. Read the code to the caller.
B. Hang up and call the bank yourself.
C. Keep the caller on the line and ask a friend.

Add a clear Check My Answer button.
Correct answer behaviour
Correct answer: B. Hang up and call the bank yourself.

When the learner chooses B and presses Check My Answer:
- Highlight B with a clear success state.
- Show friendly feedback: “That's right!”
- Explanation: “Mei should hang up and call the bank using a trusted number.”
- Bob the puppy celebrates.
- Show Finish Lesson.
Incorrect answer behaviour
When the learner chooses A or C and presses Check My Answer:
- Do not shame or frighten the learner.
- Show Bob the puppy with a gentle expression.
- Feedback example: “Good try! A one-time code is private. Do not share it with callers.”
- Explain the safer action in one short sentence.
- Show Try Again.
- Allow unlimited attempts.
- Do not mark the lesson complete.
Screen 6 — Lesson Completion
Show a positive completion screen.

Suggested content:
- Bob the puppy celebrating.
- Heading: You spotted the scam!
- Text: “You finished the story and answered the activity correctly. Bob is proud of you.”
- Stars earned for the lesson.
- Number of completed lessons.
- Button: Choose Next Topic
- Button: Return Home
- Link: Still unsure? Ask for Help
Interactions:
- Choose Next Topic → Screen 2.
- Return Home → Screen 1.
- Still unsure? Ask for Help → Screen 10: Help Request handoff.
- Save the completed status and update the progress screen.
Only show this completion screen after the learner has reached the final story page AND answered the activity correctly.
Screen 7 — Revisit a Completed Lesson
When a learner selects a completed topic:
- Show its Completed status.
- Provide Learn Again.
- Allow the learner to replay the story and activity.
- Retain the Completed status even if the learner gets an answer wrong during a replay.
- Do not award duplicate completion status in a confusing way.
Screen 8 — My Progress
Heading: Small steps, real progress.

Show:
- Overall progress percentage.
- Number of completed lessons.
- Total stars earned.
- List of all five topics.
- Completed labels for completed lessons.
- Not started labels for unfinished lessons.
- Learn Again or Start action.
Use simple progress bars and friendly visual feedback. Do not use complex charts.
Screen 9 — Accessibility Settings
Provide simple, easy-to-understand controls:
- Bigger Text.
- High Contrast.
- Read Aloud.
- Simple Words / Easy Language.
Include clear on/off states and a short explanation for each setting. The screen should indicate that these preferences are connected to the learner profile in UC-04. In the prototype, settings may be simulated.
PART D — CAREGIVER EXPERIENCE
Screen 10 — Demo Role Selection / Access
Provide a simple prototype role-selection screen or account switcher with:
- PWID Learner
- Authorised Caregiver
- MINDS Administrator
For the caregiver demo, show a linked learner profile named Alex or another clearly fictional demo learner. Display an Authorised indicator.

Important:
- This is a prototype demonstration only.
- Do not claim that the screen performs real identity verification.
- A caregiver may manage topic visibility only for a linked learner for whom they are authorised.
Screen 11 — Caregiver Dashboard
Heading: Caregiver View

Show:
- Linked learner name and profile.
- Authorisation status.
- A short explanation: “You can manage which learning topics are visible to this learner.”
- Main action: Manage Learning Topics.
Do not show private quiz answers or detailed learner activity history. Supporter access to learning progress is not included unless separately agreed by the group and permitted by the learner's consent settings.
Screen 12 — Manage Learning Topics
Heading: Manage learning topics

Show a list of the five scam topics with:
- Topic icon.
- Topic title.
- Current status: Visible to [Learner] or Hidden.
- Hide button for visible topics.
- Restore button for hidden topics.
Include a learner preview panel titled What [Learner] can see. The preview updates immediately when a topic is hidden or restored.

Add this clear explanation:
“Hiding a topic does not delete its lesson or learning progress.”

Interactions:
- Hide → change that topic to Hidden and remove it from the learner preview.
- Restore → change that topic to Visible and add it back to the learner preview.
- Preserve existing lesson completion and progress.
- Changes affect only the linked learner.
- Show a brief confirmation message after a successful change.
- If the caregiver is unauthorised, disable the controls and show an access-denied explanation.
Do not add master lesson editing controls to the caregiver screen.
PART E — MINDS ADMIN EXPERIENCE
Screen 13 — MINDS Admin Lesson Library
Heading: Lesson Library
Supporting text: “Create and manage the master learning content.”

Show summary cards:
- Total Lessons.
- Published.
- Draft or Hidden.
Show a lesson table or mobile-friendly list with:
- Lesson title.
- Category.
- Status.
- Last updated.
- View action.
- Edit action.
- Publish/Hide action.
- Delete action.
Add a prominent Create Lesson button.

Include the five scam categories in the library. Demo lesson content may be brief, but each topic should have a suitable title, story and activity rather than only an empty category card.
Screen 14 — Lesson Details
Show:
- Lesson title and category.
- Publication status.
- Learning objective.
- Short description.
- Cartoon story content.
- Safety tips.
- Interactive activity question.
- Answer choices.
- Correct answer and explanation.
Actions:
- Edit Lesson.
- Publish or Hide, depending on current status.
- Back to Lesson Library.
Screen 15 — Create Lesson
Provide a clear form with:
- Lesson title.
- Scam category.
- Short description.
- Learning objective.
- Cartoon story pages.
- Safety tips.
- Activity question.
- Answer choices.
- Correct answer.
- Correct-answer explanation.
- Incorrect-answer explanation.
- Illustration or image placeholder.
- Save as Draft.
- Publish.
Validation:
- Highlight required fields that are missing.
- Do not allow an incomplete lesson to be published.
- Show a clear success message after saving.
Screen 16 — Edit Lesson
Use the same fields as Create Lesson, pre-filled with the selected lesson's existing information.

Actions:
- Save Changes.
- Cancel / Back to Lesson Library.
After saving, update the lesson details and library list.
Screen 17 — Publish / Hide Lesson
Allow an Admin to change the master lesson publication state.
- Publish makes the lesson eligible to appear to learners, subject to caregiver visibility settings.
- Hide removes the lesson from learner access but does not delete the master lesson.
- Preserve existing learner progress when a lesson is hidden and later republished.
- Show the updated status in the lesson library.
Screen 18 — Delete Confirmation
When the Admin selects Delete, show a confirmation dialog:

Heading: Delete this lesson?

Text: “This removes the lesson from the active library. This action cannot be undone.”

Buttons:
- Cancel — closes the dialog and keeps the lesson unchanged.
- Confirm Delete — removes the lesson from the active lesson library and updates the lesson count.
Do not delete a lesson immediately when the trash icon is clicked. The confirmation step is required.
PART F — INTEGRATION WITH THE GROUP'S OTHER USE CASES
UC-01: Link/Message Safety Check
When a learner sees a Safety Check result, provide a link such as Learn How to Spot This Scam. Selecting it opens the relevant Guidebook topic.

For the prototype, demonstrate this as a simulated handoff. Do not claim that the Guidebook itself performs the scam assessment.
UC-02: Trusted Supporter & Consent Management
- Caregiver topic management is available only to an authorised linked caregiver.
- Do not automatically share quiz answers or learning progress with supporters.
- Any help request must follow the learner's consent settings.
UC-03: Help Request / Alert Management
The Still unsure? Ask for Help action should open or simulate the group's Help Request flow.

Show a clear handoff screen or message. State that UC-03 handles the request and any supporter alerts. Do not claim that a real alert was sent in this prototype.
UC-04: Profile & Support Level Management
Apply the learner's accessibility preferences to the Guidebook where possible:
- Bigger text.
- High contrast.
- Read aloud.
- Simple words.
Support level may influence recommended topic order, but should not automatically prevent the learner from choosing other available topics.
PART G — ERROR, EMPTY AND ACCESS STATES
Include simple states for the important exceptions:
1. No available lessons: “There are no lessons available right now. Please check again later.”
2. Lesson fails to load: “This lesson did not load. Please try again.”
3. No activity answer selected: “Choose one answer before you continue.”
4. Progress cannot be saved: “Your progress could not be saved. Please try again.” Do not show a completed state until saved.
5. Accessibility settings unavailable: Use the default accessible layout and allow the learner to continue.
6. Help request unavailable: “Help is not available right now. Please try again later.”
7. Unauthorised caregiver: Prevent topic visibility changes and explain that access is not authorised.
8. Unauthorised Admin: Prevent master lesson management.
9. Missing Admin fields: Identify required fields before saving or publishing.
10. Admin cancels deletion: Close the dialog and leave the lesson unchanged.
11. Hidden topic opened from an old link: Explain that the topic is not currently available to this learner and return to the topic list.
12. Save or connection error: Do not show a success message unless the action has succeeded in the prototype state.
PART H — CONTENT AND ACCESSIBILITY RULES
Apply these rules to every learner screen:
- Use short sentences and familiar words.
- Keep one main idea on each story screen.
- Use pictures to support the text, not as decoration only.
- Pair icons with words; do not rely on icons alone.
- Use large, clearly labelled buttons.
- Keep Back and Next controls in consistent positions.
- Use clear progress indicators, such as Story 2 of 5.
- Use calm colours and sufficient contrast.
- Give positive, non-judgemental feedback.
- Never frighten or blame the learner.
- Allow unlimited activity retries.
- Keep the learner in control of topic selection.
- Ensure Bob remains the same puppy throughout the app.
