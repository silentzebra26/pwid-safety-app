Student: Goh Yi Xuan
UC-05: Learning Content / Scam Awareness Management
Figma Make Prototype Build Specification — SafeSteps
Project partner: MINDS
Status: Updated working draft — aligned with the latest Figma Make prototype screenshots; interactions remain subject to final click-through testing
1. Use Case Description
Enable Persons with Intellectual Disabilities (PWIDs) to learn how to recognise and avoid online scams through short, visual and interactive learning materials.

The Anti-Scam Guidebook provides simple cartoon lessons, scam examples and interactive activities to help PWIDs understand common online threats. Bob, the friendly puppy mascot, acts as a recurring learning companion through cartoon illustrations, short speech bubbles and encouraging feedback. The Guidebook remains visually consistent with the shared SafeSteps website while making its own learning screens more engaging and visual. It connects with the other website features so users can learn more about suspicious messages, follow their accessibility preferences and request help from trusted supporters when needed.
2. Goal
- Help PWIDs recognise common online scams.
- Teach simple preventive actions through visual learning.
- Allow users to practise identifying scams through interactive activities.
- Provide an accessible learning experience based on each user's support level and preferences.
- Connect learning materials with the Safety Check and Help Request features.
- Allow authorised caregivers to manage which topics are visible to their linked PWID.
- Allow MINDS Admins to manage the master scam lessons and activities.
3. Actors
Actor	Responsibility
PWID (Primary Actor)	Views lessons, completes activities, checks learning progress and requests help.
Linked Caregiver / Trusted Supporter (Secondary Actor)	Manages topic visibility only if authorised; receives help requests according to the PWID's consent settings.
MINDS Admin (Supporting Actor)	Creates, views, edits, publishes, hides and deletes master scam lessons and activities.
System (Supporting Actor)	Displays lessons, records learning progress, applies accessibility preferences and enforces access permissions.
4. Trigger
- PWID opens the Anti-Scam Guidebook from the home page.
- PWID selects a learning link from a Safety Check result.
- PWID wants to learn how to recognise a particular type of scam.
- A linked caregiver opens Guidebook settings to manage topic visibility.
- A MINDS Admin opens the content management area to manage master lessons.
5. Preconditions
- PWID has an active account and is logged in.
- The Guidebook is available.
- The user's profile and support level have been set up through UC-04.
- Learning content is available for the selected topic.
- A caregiver must be authenticated and linked to the relevant PWID, with permission to manage topic visibility.
- A MINDS Admin must be authenticated and authorised to manage master lesson content.
- If the user requests help, supporter permissions and consent settings from UC-02 must be respected.
6. Main Flow – PWID Learns About a Scam
1. PWID opens the Anti-Scam Guidebook from the home page.
2. The system displays a welcome screen with Bob, the friendly guide character.
3. PWID selects Let's Learn!
4. The system displays available scam categories, such as:
   - Scam Messages
   - Scam Phone Calls
   - Online Shopping Scams
   - Job Scams
   - Relationship Scams
5. PWID selects an available scam category.
6. The system displays a short lesson introduction with the topic title, a simple explanation, Bob’s safety tip and a Start Lesson button.
7. The system displays a short cartoon lesson explaining how the scam works and how to recognise warning signs.
8. Bob explains simple preventive actions, such as not clicking suspicious links or sharing personal information.
9. PWID proceeds to an interactive activity with a simple question and selectable answer choices.
10. The system displays an activity question and large, clearly labelled answer choices.
11. PWID selects one answer. The system highlights the selected option but does not reveal whether it is correct or incorrect.
12. PWID may change the selected option before submitting.
13. PWID selects Check My Answer to submit the chosen answer. The button remains unavailable until an option is selected.
14. The system checks the submitted answer and displays feedback only after submission.
15. If the answer is incorrect, Bob provides a gentle explanation and a Try Again option. The PWID can make another selection and submit again without a limit on attempts.
16. If the answer is correct, Bob provides positive encouragement, a short explanation and a Continue option. A small, non-distracting celebration may be shown.
17. After reaching the final screen of the cartoon lesson and answering the activity correctly, the system marks the topic as Completed, saves the learning progress, awards stars and updates the progress indicator.
18. The system displays a lesson completion screen with Bob celebrating, an encouraging message, the completion indicator or stars earned, and options to choose the next topic or return to the Guidebook.
19. PWID can open the Learning Progress screen to review completed and not-started topics.
Lesson completion rule
A lesson is marked as Completed only when both conditions are met:
1. The PWID reaches the final screen of the cartoon lesson.
2. The PWID answers the interactive activity correctly.
Incorrect answers do not prevent the PWID from trying again. Attempts are unlimited. The system should not mark the lesson complete before both conditions are met.
7. Alternate Flows
A1 – Revisit a Completed Lesson (Retrieve)
1. PWID opens the Guidebook.
2. The system displays scam categories and indicates which lessons have been completed.
3. PWID selects a completed topic.
4. The system displays the lesson again.
5. PWID can repeat the activity.
6. The system retains the completed status.
A2 – Incorrect Activity Answer
1. PWID selects an answer and the system highlights it without showing feedback.
2. PWID selects Check My Answer.
3. The system identifies that the submitted answer is incorrect.
4. Bob displays a gentle, non-judgemental message, such as Good try! Let’s learn together, and explains the safer choice using simple words.
5. PWID selects Try Again.
6. PWID can choose a different answer and submit it again. Attempts are unlimited.
7. The system does not mark the lesson as completed until a correct answer is submitted and the final cartoon lesson screen has been reached.
A2a – Change an Answer Before Submission
1. PWID selects an answer.
2. The selected option is highlighted, but no correctness feedback appears.
3. PWID selects a different option before submission.
4. The system moves the highlight to the newly selected option.
5. The PWID submits the final selection using Check My Answer.
A3 – Learn From a Safety Check Result (UC-01 Integration)
1. PWID uses the Link/Message Safety Checker.
2. The system displays the assessment result.
3. PWID selects Learn How to Spot This Scam.
4. The system opens the relevant Guidebook lesson based on the scam category.
5. PWID follows the normal learning flow.
A4 – Request Help After Learning (UC-03 Integration)
1. PWID reaches the end of a lesson or activity.
2. PWID selects Still Unsure? Ask for Help.
3. The system opens the Help Request feature.
4. The system displays the available help request options.
5. PWID chooses what to share and confirms the request.
6. UC-03 handles the request and sends alerts according to UC-02 consent settings.
A5 – Accessibility Preferences Applied (UC-04 Integration)
1. PWID opens the Guidebook.
2. The system retrieves the accessibility preferences from the user's profile.
3. The system applies the selected settings, such as bigger text, simple words, read-aloud and icons with words.
4. The system organises recommended lessons according to the user's support level.
5. PWID can still choose other available topics.
A6 – Hide a Topic for a Linked PWID (Caregiver Management)
1. An authenticated caregiver opens the Guidebook's caregiver settings for a linked PWID.
2. The system displays the available topics and their current visibility.
3. The caregiver selects a topic and chooses Hide.
4. The system updates the topic's visibility for that PWID.
5. The hidden topic no longer appears in that PWID's topic selection.
6. The lesson content and the PWID's existing learning progress remain stored.
A7 – Restore a Hidden Topic (Caregiver Management)
1. An authenticated caregiver opens the Guidebook's caregiver settings for a linked PWID.
2. The caregiver views the hidden topics.
3. The caregiver selects a topic and chooses Restore.
4. The system makes the topic visible to that PWID again.
5. The system retains the topic's previous learning progress.
A8 – Create a Master Scam Lesson (MINDS Admin)
1. An authenticated MINDS Admin opens the content management area.
2. The Admin selects Create Lesson.
3. The system displays fields for the lesson title, scam category, cartoon lesson content, prevention tips and activity questions.
4. The Admin enters the content and saves it as a draft.
5. The system validates the required fields and stores the draft.
A9 – View and Edit a Master Scam Lesson (MINDS Admin)
1. An authenticated MINDS Admin opens the content management area.
2. The system displays existing lessons and their statuses.
3. The Admin selects a lesson to view its details.
4. The Admin selects Edit and changes the lesson content or activity questions.
5. The Admin saves the changes.
6. The system validates and stores the updated lesson.
A10 – Publish or Hide a Master Scam Lesson (MINDS Admin)
1. An authenticated MINDS Admin selects a draft or published lesson.
2. The Admin chooses Publish or Hide.
3. The system updates the lesson's publication status.
4. Published lessons become available to PWIDs; hidden lessons are removed from the learner-facing topic list.
5. Existing learner progress is retained.
A11 – Delete a Master Scam Lesson (MINDS Admin)
1. An authenticated MINDS Admin selects a master lesson.
2. The Admin chooses Delete.
3. The system displays a confirmation explaining that the lesson will be permanently removed from the active lesson library.
4. The Admin can cancel or confirm the deletion.
5. If the Admin cancels, the system returns to the lesson library without deleting the lesson.
6. If the Admin confirms, the system removes the lesson from the active lesson library and displays a success message. Historical learning records, if retained by the implemented data model, should be handled according to the team’s agreed data-retention policy.
A12 – Open a Lesson From an Old Link
1. PWID opens a saved or previously shared link to a lesson.
2. The system checks whether the lesson is still published and visible to that PWID.
3. If the lesson is hidden or unavailable, the system explains that it cannot currently be opened and returns the PWID to the topic list.
8. Exception Flows
- E1 – No available lessons: The system displays a message explaining that no lessons are currently available.
- E2 – Lesson fails to load: The system displays an error message and provides a Try Again option.
- E3 – Activity answer not selected: The Check My Answer button remains disabled until the PWID selects an option. If submission is attempted without a selection, the system gives a simple reminder to choose an answer first.
- E4 – Progress fails to save: The system informs the PWID that progress could not be saved and provides an option to retry. It must not falsely show the lesson as completed.
- E5 – Accessibility settings unavailable: The system uses its default accessible display settings and allows the user to continue.
- E6 – Help request unavailable: The system explains that help cannot be requested at the moment and provides an option to try again.
- E7 – Unauthorised caregiver access: The system prevents a caregiver who is not linked or authorised from changing a PWID's topic visibility.
- E8 – Unauthorised Admin access: The system prevents users without the MINDS Admin role from creating, editing, publishing, hiding or deleting master lessons.
- E9 – Required Admin content missing: The system identifies missing required lesson fields and asks the Admin to complete them before saving or publishing.
- E10 – Duplicate lesson: The system warns the Admin if a lesson with the same title or identifier already exists and allows the Admin to review the existing lesson.
- E11 – Admin cancels deletion: The system closes the confirmation dialog and keeps the lesson unchanged.
- E12 – Lesson has been deleted: If an Admin or learner opens an old link to a deleted lesson, the system explains that the lesson is no longer available and returns the user to the appropriate lesson list or topic screen.
- E13 – Hidden topic selected through an old link: The system explains that the lesson is currently unavailable to the PWID and returns them to the topic list.
- E14 – Connection or storage error: The system informs the user that the requested change could not be saved and provides a retry option. It must not show a success message unless the change is saved.
9. Postconditions
- The PWID can access published and visible scam lessons.
- Completed lessons are recorded in the user's learning progress after both completion conditions are met.
- Incorrect answers receive educational feedback without penalising the learner.
- Accessibility settings are applied according to UC-04.
- Help requests are handled by UC-03 and follow the consent rules in UC-02.
- Caregiver topic visibility changes apply only to the linked PWID and do not delete lesson content or learning progress.
- MINDS Admin changes to master lesson content are saved and reflected in the learner-facing Guidebook according to publication status.
- Existing learning progress is retained when a lesson is revisited or hidden and restored.
10. CRUD Summary
CRUD	Learner progress	Master lesson content	Per-PWID topic visibility
Create	System creates a progress record when a lesson is completed.	MINDS Admin creates a new lesson (A8).	System creates an initial visibility setting for a linked PWID/topic when required.
Retrieve	PWID views available lessons and learning progress.	MINDS Admin views existing lessons (A9).	Caregiver views topic visibility settings (A6–A7).
Update	System updates progress when lesson completion is recorded.	MINDS Admin edits lesson content and changes publication status (A9–A10).	Caregiver changes a topic between visible and hidden (A6–A7).
Delete	Deleting/resetting learner progress is not currently included and requires a separately agreed function.	MINDS Admin deletes a master lesson (A11).	Deleting a visibility setting is not a separate caregiver action; restoring visibility is an update.
CRUD clarification: Hiding a lesson is not the same as deleting it. Hiding a master lesson changes its publication status; hiding a topic for one PWID changes only that PWID's visibility setting. Permanent deletion of master content is a separate Admin action.
11. Integration With Other Use Cases
Use case	Integration with UC-05
UC-01: Link/Message Safety Check	Safety Check results can direct PWIDs to relevant scam lessons using a link such as Learn How to Spot This Scam.
UC-02: Trusted Supporter & Consent Management	Caregiver access to topic visibility settings must be restricted to authorised linked caregivers. Help requests from the Guidebook must follow the PWID's consent settings. Viewing learning progress by supporters is not included unless the team explicitly agrees on it and the PWID's consent rules allow it.
UC-03: Help Request / Alert Management	PWIDs can request assistance from the Guidebook through the existing Help Request feature. UC-03 handles the request and supporter alerts.
UC-04: Profile & Support Level Management	Accessibility preferences apply across the Guidebook. Support levels can influence recommended lesson order, but should not automatically prevent access to other available topics.
12. User Journey
Step 1: Enter the Anti-Scam Guidebook
- How the user feels: Unsure where to start or worried that learning will be difficult.
- How the app helps: Bob welcomes the learner with a friendly introduction and a clear Let's Learn! button.
Step 2: Choose a Scam Topic
- How the user feels: Overwhelmed by too many choices or unfamiliar words.
- How the app helps: Displays clear topic cards with simple labels and illustrations. Recommended topics can be prioritised using the support-level settings from UC-04.
Step 3: Learn Through Cartoon Stories
- How the user feels: Finds long explanations difficult to understand or follow.
- How the app helps: Uses short cartoon scenes, simple explanations and visual examples to show how scams happen.
Step 4: Try the Interactive Activity
- How the user feels: Unsure whether they underst
- ood the lesson.
- How the app helps: Provides simple picture-based questions, friendly feedback and unlimited retries.
Step 5: Complete the Lesson
- How the user feels: Wants encouragement and to know what they have achieved.
- How the app helps: Marks the lesson complete only after the learner reaches the final cartoon screen and answers the activity correctly. Bob displays a completion message and the system updates learning progress.
Step 6: Ask for Help if Needed
- How the user feels: Still uncertain about what to do in a real situation.
- How the app helps: Provides an Ask for Help option that connects to UC-03 and follows the consent settings in UC-02.
Step 7: Caregiver Manages Topic Visibility
- How the caregiver feels: Wants to manage which topics are shown to the linked PWID.
- How the app helps: Provides simple Hide and Restore controls. Changes affect only the linked PWID's topic list; lesson content and existing progress remain stored.
Step 8: MINDS Admin Manages Learning Content
- How the Admin feels: Needs to keep scam lessons accurate and relevant.
- How the app helps: Provides a content management area to create, view, edit, publish, hide and delete master lessons and activities.
13. Proposed Wireframe Screens
PWID screens
1. Guidebook Home — Bob's introduction and Let's Learn! button.
2. Scam Categories — displays available scam topics and completion indicators.
3. Cartoon Lesson — story screens and prevention tips.
4. Interactive Activity — picture-based questions and feedback.
5. Lesson Completion — completion message and updated progress.
6. Learning Progress — completed and unfinished topics.
7. Ask for Help — handoff to UC-03.
Caregiver screens
8. Account Access — role selection for PWID Learner, Authorised Caregiver and MINDS Administrator.
9. Caregiver Dashboard — displays the caregiver identity, linked PWID profile, authorisation status and Manage Learning Topics entry.
10. Caregiver Topic Settings — shows all topics for the linked PWID with Visible/Hidden statuses and Hide/Restore controls.
11. Learner Topic Preview — demonstrates how the linked PWID’s topic list changes after a topic is hidden or restored.
MINDS Admin screens
12. Admin Dashboard / Lesson Library — displays lesson totals, published and draft/hidden counts, and the master lesson list.
13. Lesson Details — displays the lesson overview, learning objective, safety tip, cartoon story and interactive activity.
14. Create Lesson — form for lesson title, category, description, objective, story content, safety tips, question, answer choices, correct answer, explanations and illustration.
15. Edit Lesson — allows the Admin to update existing lesson content and save changes.
16. Publish/Hide Lesson — changes publication status and updates the learner-facing topic list.
17. Delete Confirmation — asks the Admin to cancel or confirm permanent removal from the active lesson library.
14. Design Assumptions to Validate
- Bob is the recurring friendly puppy character throughout the Guidebook, appearing in different poses and expressions (for example, happy, thinking, surprised, pointing and celebrating).
- Each story screen should focus on one main idea, using a clear illustration, a short explanation and Bob's safety tip.
- Cartoon illustrations and short speech bubbles support the lesson content; they supplement rather than replace the simple written explanations.
- The Guidebook may use slightly richer visual storytelling than other SafeSteps components, but it retains the shared website branding, colour palette, typography, navigation and common component styles. These refinements apply only to the Guidebook screens and must not change other group members’ components or global website design.
- Lessons use short cartoon stories and interactive activities.
- PWIDs can choose topics in any order, subject to topic visibility and publication status.
- Selecting an answer does not immediately reveal whether it is correct. The learner must select Check My Answer before feedback is displayed.
- Learners can change their selected answer before submission.
- Wrong answers receive gentle, encouraging feedback and allow unlimited retries.
- Correct answers receive positive encouragement, a brief explanation and a small, non-distracting celebration.
- A lesson is completed only after the learner reaches the final cartoon screen and answers the activity correctly.
- Completed lessons can be revisited.
- Support level influences lesson recommendations, not necessarily access restrictions.
- Accessibility settings follow UC-04.
- Linked caregivers can hide or restore topics for the PWID they are authorised to support.
- MINDS Admins can create, view, edit, publish, hide and delete master lesson content. The prototype includes an Admin dashboard with lesson counts, a lesson library, lesson detail view, create/edit forms and status actions.
- Hiding a master lesson removes it from the learner-facing topic list but does not erase existing learner progress.
- Deleting a master lesson removes it from active use; historical progress records should be retained for record consistency unless the application has a separately defined data-deletion policy.
- Supporters do not automatically receive access to learning progress or quiz answers. Help requests are handled by UC-03 and follow UC-02 consent settings.
- The prototype may use simulated lesson content, role access, Admin actions, caregiver permissions and progress records.
- The Account Access screen is a role-selection demonstration; it does not by itself establish real authentication or verify a real caregiver identity.
- The caregiver dashboard and topic settings demonstrate per-linked-PWID visibility management. A hidden topic is removed from the learner-facing topic list while its lesson content and existing progress remain stored.
- The Admin dashboard displays lesson totals and publication states. Hiding a master lesson changes its publication status and removes it from the learner-facing topic list; publishing makes it eligible to appear again, subject to caregiver visibility settings.
- The Admin delete interaction displays a successful deletion state and removes the selected lesson from the active lesson library. A confirmation step should be included and tested before final submission.
- The prototype screenshots demonstrate the Scam Messages and Scam Phone Calls learning flows. The other three scam categories are represented in the topic list; their complete story and activity content should be checked before claiming all five lesson flows are fully implemented.
15. Latest Prototype Alignment and Testing Notes
The latest Figma Make prototype screenshots show the following screens and behaviours:
PWID learner interface
- Guidebook Home with Bob, a Let's Learn! action, Learning Progress access and a Message Safety Check entry point.
- Accessibility Settings with bigger text, high contrast and read-aloud controls. The screen indicates that preferences are synced with UC-04 in the prototype.
- Choose a Topic screen showing the five scam categories and a recommended-topic label.
- Scam Phone Calls lesson introduction and five story stages, with Bob used as a recurring guide and cartoon illustrations supporting the story.
- Quick Activity with three answer choices. The intended refined interaction is to highlight a selected answer first, then evaluate it only after Check My Answer is pressed.
- Correct-answer feedback should show Bob celebrating, positive encouragement and a short explanation. Incorrect-answer feedback should be gentle and provide unlimited retries.
- Lesson Complete screen with Bob celebrating and a clear next step.
- Learning Progress showing the number of completed topics, percentage and stars.
- Message Safety Check result with a Learn How to Spot This Scam action, representing the UC-01 handoff.
Caregiver interface
- Account Access role-selection screen.
- Caregiver Dashboard showing a linked PWID profile and authorisation status.
- Manage Learning Topics screen showing Visible/Hidden status and Hide/Restore actions.
- A learner topic preview demonstrating that a hidden topic is removed from the linked learner’s list.
- The caregiver interface states that hiding a topic does not delete the lesson or its learning progress.
MINDS Admin interface
- Admin Dashboard showing total lessons, published lessons and draft/hidden lessons.
- Lesson library with View, Edit, Hide/Publish and Delete actions.
- Lesson Details screen showing the overview, learning objective, safety tip, cartoon story and interactive activity.
- Create Lesson and Edit Lesson forms.
- Success states for hiding and deleting a lesson, with the lesson list and publication counts updated.
Guidebook-only refinement requirements
- Apply cartoon and Bob enhancements only within the Anti-Scam Guidebook component. Do not change the SafeSteps homepage, global navigation, shared branding or other group members’ features.
- Use Bob’s different expressions and small story illustrations to attract attention without adding excessive visual clutter or distracting animation.
- Confirm that selecting an answer only highlights it; no correctness feedback appears until Check My Answer is pressed.
- Confirm that learners can change their selection before submission.
- Confirm that correct and incorrect feedback appears only after submission, with encouraging language and unlimited retries for incorrect answers.
- Confirm that lesson completion occurs only after the final cartoon story screen has been reached and a correct answer has been submitted.
Remaining prototype checks
- Confirm that the Delete action displays a confirmation dialog with Cancel and Confirm Delete before removal.
- Confirm that a hidden Admin lesson can be published again and becomes available to learners, subject to caregiver visibility settings.
- Confirm that the caregiver can restore a hidden topic and that its previous learner progress remains intact.
- Confirm that lesson completion and progress values update consistently across the topic list and progress screen.
- Test that Ask for Help opens or hands off to the group’s UC-03 flow.
- Test that the UC-01 safety-check link opens the matching Guidebook topic.
- Test that UC-04 accessibility preferences affect the learner screens.
- Confirm that unauthorised caregivers cannot change topic visibility and that non-admin users cannot manage master lesson content.
- Check that the three additional scam categories have suitable story and activity content, not only topic cards.
Evidence Limitation: Prototype screenshots demonstrate the intended design and interactions but do not confirm that all functions work correctly. Only claim interactions and features that have been tested in Figma Make.

UC-05: AI Collaboration and Prompt-Refinement Record
Feature: Learning Content / Scam Awareness Management
Project partner: MINDS
Feature name: Anti-Scam Guidebook
Status: Updated working record — student evaluation and reflection completed; caregiver Hide/Restore testing remains pending.
1. AI Tools Used
- ChatGPT: Used to help structure and refine the UC-05 Use Case and User Journey, identify integration points with the group's other features, review prototype requirements and prepare targeted Figma Make prompts.
- Figma Make: Used to generate and refine the prototype based on text descriptions and prompts.
- Accuracy note: Only claim that an interaction was tested if it was personally tested. The prototype's screens and intended outcomes do not, by themselves, prove that every function works.
2. Feature Overview
UC-05 helps Persons with Intellectual Disabilities (PWIDs) recognise and avoid online scams through short, visual and interactive learning materials.

The feature includes:
- Short scam-awareness lessons and cartoon stories.
- A friendly puppy character named Bob.
- Interactive activities to check understanding.
- Encouraging feedback and unlimited retries for incorrect answers.
- Learning progress tracking.
- Caregiver management of topic visibility for a linked PWID, where authorised.
- MINDS Admin management of master lessons and activities.
- Connections to the group's UC-01, UC-02, UC-03 and UC-04 features.
The Guidebook is part of the shared SafeSteps group website. Its learning screens may use richer cartoon illustrations, but must retain the group's shared branding, colour palette, typography, navigation and common design system. Refinements are limited to the Guidebook component and must not redesign other group members' components or the whole website.
3. AI-Assisted Work
ChatGPT assisted with drafting and refining:
- Use Case Description and Goal.
- Actors, triggers and preconditions.
- Main flow, alternate flows and exception flows.
- Postconditions and CRUD summary.
- Integration with other group use cases.
- User Journey and proposed wireframe screens.
- Design assumptions and prototype alignment notes.
- Figma Make prompt wording for targeted Guidebook improvements.
The student remains responsible for checking the content against the group's requirements, project rubric and actual prototype.
4. Prompt and Refinement History
The following records the main stages of the collaboration. It is a summary, not a verbatim transcript of every prompt.
Iteration 1 — Develop the individual UC-05 feature
Task: Develop the Learning Content / Scam Awareness Management use case and user journey.

Starting point: The student already had an existing prototype to provide a rough idea of the intended design and functionality. The student described the existing prototype and desired features to Figma Make through text prompts rather than uploading screenshots.

AI assistance:
- Organised the Guidebook concept into a structured use case.
- Drafted actors, main flow, alternate flows, exceptions, postconditions, CRUD and user journey.
- Suggested a topic-based Guidebook with short cartoon lessons and interactive activities.
Student direction and decisions:
- Focus on preventive scam awareness for PWIDs.
- Use Bob as a friendly puppy guide.
- Use simple language and visual learning.
- Provide encouraging feedback and unlimited retries.
Iteration 2 — Connect UC-05 with the group features
Task: Review the other group use cases and identify how the Guidebook should connect to them.

AI assistance: Identified these integration points:
Group use case	Connection to UC-05
UC-01: Link/Message Safety Check	A Safety Check result can direct the learner to a relevant Guidebook lesson.
UC-02: Trusted Supporter & Consent Management	Caregiver access and supporter permissions must respect the PWID's consent settings.
UC-03: Help Request / Alert Management	A learner can use the existing Help Request feature when they need assistance.
UC-04: Profile & Support Level Management	Accessibility preferences apply to the Guidebook; support level can influence recommended lesson order.
Student decision: Keep the Guidebook as part of the shared group website and connect it to the other features instead of creating a separate, disconnected application.
Iteration 3 — Add caregiver and MINDS Admin management
Task: Clarify the additional management functions required for UC-05.

Student decisions:
- Allow authorised caregivers to hide and restore topics only for their linked PWID. Caregivers do not create, edit or delete lesson content.
- Include MINDS Admin management of master scam lessons and activities.
- Allow MINDS Admins to create, view, edit, publish, hide and delete master lesson content.
- Distinguish hiding a topic for one PWID from hiding or deleting a master lesson.
- Define lesson completion as requiring both the final cartoon lesson screen and a correct activity answer.
AI assistance: Added caregiver and Admin actors, flows, exception handling, CRUD mapping, screen descriptions and design assumptions.
Iteration 4 — Refine the learner activity interaction
Student's concern: In the earlier prototype, selecting an answer immediately displayed whether it was correct or incorrect. The student felt that this did not give PWIDs enough time to think about their choice before receiving feedback.

Student's requested change: Add a separate confirmation/submission button so the learner can select an answer, review the choice and submit only when ready.

AI assistance: Recommended a three-stage interaction:
1. Learner selects an answer; the selected option is highlighted.
2. Learner can change the selection and presses Check My Answer when ready.
3. The system evaluates the submitted answer and only then displays feedback.
Student decision: Adopt the separate Check My Answer interaction. This helps prevent accidental selections, gives PWIDs more time to think and allows them to change their selection before submitting. Correctness feedback must not appear immediately when an option is selected.
Iteration 5 — Make feedback more encouraging
Student's concern: Correct-answer feedback should be more encouraging so learners feel supported and motivated to continue.

AI assistance: Suggested:
- A happy Bob illustration after a correct answer.
- Positive wording such as “Amazing! You got it right!” or “Well done! You made a safe choice!”
- A short explanation of why the answer is correct.
- A small, non-distracting celebration.
- Gentle feedback after an incorrect answer, with a clear explanation and Try Again button.
Student decision: Accept the suggestions. Make feedback supportive and non-judgemental, allow unlimited retries and do not mark the lesson complete until a correct answer is submitted and the final story screen has been reached.
Iteration 6 — Limit changes to the Guidebook component
Student's concern: The prototype is part of a shared group website. The student did not want to redesign the whole website or change other group members' components. The Guidebook should be more visually engaging while remaining consistent with the group's design.

AI assistance: Prepared a targeted Figma Make refinement prompt with strict scope restrictions.

Student decisions:
- Preserve the SafeSteps homepage, global navigation, group branding, shared typography, colour palette and other group members' components.
- Apply cartoon illustrations and Bob's different puppy expressions only within the Anti-Scam Guidebook.
- Keep the Guidebook clean and consistent with the shared website, but make its learning screens more visual.
- Change the quiz so selection and submission are separate actions.
- Make correct-answer feedback more encouraging and incorrect-answer feedback gentle.
Targeted refinement requirements:
1. Bob remains the same friendly puppy character.
2. Bob can appear happy, thinking, surprised, pointing at warning signs and celebrating.
3. Cartoon illustrations support the story rather than overcrowding the screen.
4. Selecting an answer only highlights it.
5. The learner can change the selected answer before submission.
6. Check My Answer evaluates the selection.
7. Correct and incorrect feedback appears only after submission.
8. Incorrect answers allow unlimited retries.
9. The lesson completion rule remains unchanged.
10. The rest of the shared group website remains unchanged.
Evidence note: Add the exact prompts used in Figma Make to Section 8 if available. The descriptions in this section are summaries, not verbatim prompt transcripts.
5. Student Evaluation of AI Suggestions
The following table records the student's decisions and reasons after reviewing the suggestions.
AI suggestion / output	Student decision	Student's reason / evaluation
Use Bob as a friendly puppy guide.	Accepted	Puppies are friendly and approachable, making learning less intimidating and more enjoyable. Bob also provides a familiar character throughout the lessons.
Use short cartoon lessons and interactive activities.	Accepted	Visual stories make scam situations easier to understand, reduce reliance on long text explanations and allow PWIDs to practise what they have learned.
Link the Guidebook with the other group features.	Accepted	I wanted the Guidebook to work together with the other features, allowing users to access relevant learning materials, accessibility support and trusted assistance when needed.
Allow caregivers to hide or restore topics.	Accepted as a proposed design	Allows caregivers to manage which learning topics are suitable for their linked PWID. Caregivers can hide and restore topics only; they do not manage the lesson content itself.
Allow MINDS Admins to manage master lessons.	Accepted as a proposed design	Allows Admins to create, view, edit, publish, hide and delete learning materials to keep the Guidebook relevant and up to date.
Separate answer selection from answer submission.	Accepted	Prevents accidental selections, gives PWIDs more time to think and allows them to change their answers before submitting.
Provide encouraging feedback after correct and incorrect answers.	Accepted	Encouraging feedback helps PWIDs feel supported and motivated. Unlimited retries allow them to learn from mistakes without feeling discouraged.
Keep refinements limited to the Guidebook component.	Accepted	I wanted to improve my feature without changing the shared website design or affecting other group members' components.
Allow supporters to view learning progress.	Not included	I felt this function was not necessary for the main purpose of the Guidebook, which focuses on helping PWIDs learn about scam awareness.
6. Self-Check and Evaluation
This self-check records the student's review of the AI-assisted Use Case and prototype against the project requirements and the intended needs of PWIDs. It is separate from peer review; no teammate feedback is claimed here.
Self-check item	Student's review / evidence	Status
Use Case alignment	Reviewed the Guidebook functions and user flows against the UC-05 purpose of helping PWIDs recognise and avoid online scams.	Reviewed
User accessibility	Reviewed the use of simple language, short cartoon lessons, Bob, visual explanations, encouraging feedback and unlimited retries to support accessible learning.	Reviewed
Feature scope and group integration	Checked that the Guidebook connects with UC-01 to UC-04 while keeping refinements within the Guidebook component and preserving the shared website design.	Reviewed
Role permissions	Clarified that caregivers can hide and restore topics for their linked PWID only, while MINDS Admins manage master lesson and activity content.	Reviewed
Quiz interaction	Reviewed the selection-and-confirmation flow: learners select an answer, can change it before submission, and receive feedback only after pressing Check My Answer.	Reviewed and tested
Retry and progress behaviour	Tested unlimited retries after incorrect answers and learning progress updates after lesson completion.	Tested
Admin management	Tested Admin Create, Edit and Delete, as well as Publish and Hide interactions.	Tested
Caregiver Hide/Restore	This interaction has not yet been tested. It should be tested before claiming the caregiver management flow is fully working.	Further testing needed
AI-generated output	Reviewed and refined AI-generated suggestions rather than treating the initial output as a final submission. Exact Figma Make prompts should be added if available.	Reviewed; prompt evidence can be expanded
Self-check outcome: The main Guidebook design and the interactions listed as tested have been reviewed. Caregiver Hide/Restore remains outstanding, and any other untested permissions, integrations or controls should be verified before describing them as fully functional.
7. Figma / AI Prototype Collaboration Record
This section records the student's use of Figma Make. The initial prototype was based on an existing prototype that the student had created as a rough reference. The student described the design and desired features through text prompts rather than uploading screenshots as the prompt input.
Stage	Record
AI tool / platform used	Figma Make. Confirm the exact tool/version if required.
Existing starting point	The student already had an existing prototype to provide a rough idea of the intended design and functionality.
Initial prompt	Text descriptions of the existing prototype, intended features and desired Guidebook design were provided to Figma Make. Add the exact prompt if available.
Initial output	Figma Make generated the initial Guidebook screens based on the student's descriptions and requirements.
Evaluation	The student identified areas for improvement: adding Bob and more cartoon illustrations, introducing a separate answer confirmation button, and including caregiver and MINDS Admin management functions.
Refinement prompt	Additional text prompts were used to refine the Guidebook's visual design, quiz interaction and management functions. Add the exact prompt if available.
Caregiver management refinement	Added caregiver controls to hide and restore learning topics for their linked PWID. Caregivers do not create, edit or delete lesson content.
MINDS Admin management refinement	Added Admin functions to create, view, edit, publish, hide and delete master lessons and activities.
Quiz refinement	Added a separate Check My Answer button. The learner selects an answer, can change the selection before submission, and receives feedback only after submitting.
Changes made manually	Record any changes personally made directly in Figma, if applicable. Do not claim manual edits unless they were made.
Interactions personally tested	The student reports testing: (1) answer selection, confirmation and feedback; (2) unlimited retries after incorrect answers; (3) Admin Create, Edit and Delete; (4) Admin Publish and Hide; and (5) learning progress updates after completing a lesson.
Not yet tested	Caregiver Hide/Restore has not yet been tested.
Final evaluation	The student reviewed the generated prototype and tested most of the listed interactions. Caregiver Hide/Restore remains to be tested. Any other untested controls, permissions or integrations should not be described as fully working.
Evidence note: Add the exact initial and refinement prompts used in Figma Make if available. This record currently summarises the prompt history and does not reproduce the exact prompt wording.
8. Final Reflection
Throughout this project, I learned that AI can help organise my ideas and develop the Use Case, but its suggestions may not always fully match my project requirements. I also realised that creating a good prototype requires continuous testing and refinement rather than relying on the initial design. By reviewing the generated prototype, I was able to identify improvements such as adding Bob and cartoon illustrations, introducing a separate answer confirmation button and including caregiver management. This experience taught me the importance of reviewing AI-generated work and making improvements based on the project's needs.
