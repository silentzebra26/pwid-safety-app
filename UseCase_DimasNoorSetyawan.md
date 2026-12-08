# Use Case: Link/Message Safety Check Management

**Student:** Dimas Noor Setyawan  
**Project partner:** MINDS  
**Status:** AI-assisted first draft — pending student and peer review

## 1. Use Case Description
Enable persons with intellectual disabilities (PWIDs) to check suspicious links and messages, understand potential scam risks through accessible guidance, and seek help from trusted supporters when needed while maintaining privacy and independence.

## 2. Actors
- Primary actor: PWID (application user).
- Secondary actor: Trusted supporter, when the user requests assistance and consents to sharing.
- Supporting system: Safety assessment service within the application.

## 3. Trigger
The user receives a message or link and is unsure whether it is trustworthy.

## 4. Preconditions
- The user can access their account and the Safety Check feature.
- The user has a message or link to check.
- A trusted supporter is required only for the supporter-sharing flow.

## 5. Main Flow (Create)
1. The user opens the Safety Check page.
2. The user chooses to check a link or message.
3. The user pastes the content into the input field.
4. The user selects Check Now.
5. The system validates the input without opening the suspicious link.
6. The system assesses available scam indicators.
7. The system displays a result: Low Risk Indicators, Unsure, or Potential Scam, with simple explanations and recommended actions.
8. The user chooses whether to save the result to their private check history.
9. If saved, the system creates a safety check record and confirms success.

## 6. Alternate Flows (Retrieve, Update, Delete and Help)
### A1 — View previous checks (Retrieve)
1. The user opens Check History.
2. The system displays the user's saved checks.
3. The user selects a record to view its result and advice.

### A2 — Edit a previous check (Update)
1. The user selects a saved record and chooses Edit.
2. The user changes the message or link.
3. The system validates and reassesses the edited content.
4. The user reviews the new result and confirms the update.
5. The system saves the updated content and assessment together.

### A3 — Delete a previous check (Delete)
1. The user selects a saved record and chooses Delete.
2. The system requests confirmation in simple language.
3. The user confirms deletion.
4. The system removes the record from the user's history and confirms success.
5. If the user cancels, the record remains unchanged.

### A4 — Request help
1. The user selects Ask for Help from the result page.
2. The application displays what information would be shared and with whom.
3. The user confirms consent to share the selected information.
4. The application passes the request to the Help Request & Alert feature, subject to valid supporter permissions.
5. If the user declines, no information is shared through this flow.

## 7. Exception Flows
- Empty input: Display a simple error and ask the user to enter a message or link.
- Invalid link: Explain the formatting issue and allow correction without opening the link.
- Assessment unavailable: Explain that the check could not be completed; offer retry or help. Do not display a misleading low-risk result.
- No saved records: Display an empty history message and a button to start a new check.
- No trusted supporter or valid consent: Explain that sharing is unavailable and provide a link to the relevant support settings.
- Storage failure: Inform the user that the save, update or deletion failed and allow retry; do not falsely report success.
- Unauthorized access: Prevent users from viewing or modifying another user's private records.

## 8. Postconditions
- The user receives an understandable assessment and safety advice if the check succeeds.
- A record is created, retrieved, updated or deleted according to the selected action.
- No supporter receives information through this feature without appropriate consent.
- An assessment is not a guarantee that a message or link is safe.

## 9. Accessibility and Privacy Requirements
- Use simple language, large readable text, clear buttons and consistent navigation.
- Pair risk colours with icons and text labels; do not rely on colour alone.
- Provide clear confirmation before destructive actions or sharing.
- Minimize collection of sensitive information and advise users not to paste passwords or verification codes.
- Restrict access to private check records and respect consent and support settings.

## 10. Proposed Wireframe Screens
1. Safety Check home and input form.
2. Assessment result (including uncertain and potential scam states).
3. Check History listing and record details.
4. Edit Check form and updated result.
5. Delete confirmation.
6. Ask for Help and consent confirmation (handoff to teammate's feature).
7. Error and empty states.

## 11. Design Assumptions to Validate
- Users manually submit content; no automatic monitoring is proposed.
- History saving is optional and private by default.
- Risk labels and the assessment method are provisional; verify feasibility and accessibility with the team and project partner.
- Integration with consent, profile and help features must be agreed with teammates.
- The Week 9 prototype demonstrates the workflow with simulated results; production detection accuracy is not claimed.

## 12. AI Collaboration Record
- AI tool: ChatGPT.
- Prompt summary: Draft a use case for Link/Message Safety Check Management based on the project requirements and Week 9 rubric.
- AI-assisted sections: Initial draft of all sections above.
- Student evaluation and refinements: Pending — record actual accepted, modified or rejected suggestions here.
- Self-check: Pending student review.
- Peer review and annotations: Pending team review.
- Wireframe prompts and refinement records: To be added after the wireframe exercise.
