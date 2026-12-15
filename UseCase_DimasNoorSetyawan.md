# Use Case: Link/Message Safety Check Management

**Student:** Dimas Noor Setyawan  
**Project partner:** MINDS  
**Status:** Updated AI-assisted draft — aligned with refined Week 9 prototype; final student and peer review pending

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
6. The prototype simulates an assessment of common scam warning signs, such as unexpected offers of money, urgent requests and suspicious links.
7. The system displays a result: No Obvious Warning Signs, Unsure, or Potential Scam, with simple explanations and recommended actions.
8. For Unsure and Potential Scam results, Ask for Help is the primary action. The user can also check again, return home or optionally save the result to their private check history.
9. If saved, the system creates a safety check record and confirms success.

## 6. Alternate Flows (Retrieve, Update, Delete and Help)
### A1 — View previous checks (Retrieve)
1. The user opens Check History.
2. The system displays the user's saved checks.
3. The user selects View to see the submitted content, date, risk result, explanation and safety advice.
4. The user can return to history, edit, delete or request help.

### A2 — Edit a previous check (Update)
1. The user selects a saved record and chooses Edit.
2. The user changes the message or link.
3. The system validates and reassesses the edited content.
4. The user reviews the new result and confirms the update.
5. The system updates the existing record with the new content and assessment, without creating a duplicate.
6. If the user cancels, the original record remains unchanged.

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
4. The application checks the trusted helper’s permissions and simulates sending the authorised information through the Help Request & Alert feature.
5. A Help Request Sent confirmation is displayed for the simulated successful request.
6. If the user declines, no information is shared through this flow.

## 7. Exception Flows
- Empty input: Display a simple error and ask the user to enter a message or link.
- Invalid link: Explain the formatting issue and allow correction without opening the link.
- Assessment unavailable: Explain that the check could not be completed; offer retry or help. Do not display a misleading low-risk result.
- No saved records: Display an empty history message and a button to start a new check.
- No trusted supporter or valid consent: Explain that sharing is unavailable and provide a link to the relevant support settings.
- Storage failure (planned for the functional application): Inform the user that the save, update or deletion failed and allow retry; do not falsely report success.
- Unauthorized access (planned for the functional application): Prevent users from viewing or modifying another user's private records.

## 8. Postconditions
- The user receives an understandable assessment and safety advice if the check succeeds.
- A record is created, retrieved, updated or deleted according to the selected action.
- No supporter receives information through this feature without appropriate consent.
- An assessment is not a guarantee that a message or link is safe. Week 9 results and help requests are simulated; no real alerts are sent.

## 9. Accessibility and Privacy Requirements
- Use simple language, large readable text, clear buttons and consistent navigation.
- Pair risk colours with icons and text labels; do not rely on colour alone.
- Provide clear confirmation before destructive actions or sharing.
- Minimize collection of sensitive information and advise users not to paste passwords or verification codes.
- Restrict access to private check records and respect consent and support settings.
- Display suspicious links as non-clickable text.
- Do not monitor private messages automatically.
- Use clear, supportive wording and allow users to cancel actions.

## 10. Refined Wireframe Screens
1. Safety Check home — Check Before You Act.
2. New Safety Check — Link or Message input and validation.
3. Safety Check Result — three risk states, advice and simulation disclaimer.
4. Check History — saved records with View, Edit and Delete actions.
5. Saved Safety Check Details.
6. Edit Safety Check — recheck and confirm updates.
7. Delete Confirmation — confirm or cancel.
8. Ask for Help — preview information and request consent.
9. Help Request Sent — simulated confirmation.
10. Error and empty states.

## Risk Result Rules
| Result | Explanation and action |
|---|---|
| No Obvious Warning Signs | No common warning signs identified; remain cautious. |
| Unsure | Not enough information for a confident assessment; ask for help. |
| Potential Scam | Warning signs identified; avoid clicking links, sending money or sharing sensitive information. Ask for help. |

Unexpected offers of free money should be explained as a possible scam warning sign. The student should verify that the final prototype shows this specific explanation. All results must be labelled as simulated.

## 11. Design Assumptions to Validate
- Users manually submit content; no automatic monitoring is proposed.
- History saving is optional and private by default.
- The refined risk labels are proposed for the prototype; the production assessment method and accessibility must still be validated with the team and project partner.
- Integration with consent, profile and help features must be agreed with teammates.
- The Week 9 prototype demonstrates the workflow with simulated results; production detection accuracy is not claimed.

## 12. AI Collaboration Record
- AI tools: ChatGPT (use case, prompts and suggested refinements); Figma AI (wireframe generation and refinement).
- Prompt summary: Draft a use case for Link/Message Safety Check Management based on the project requirements and Week 9 rubric.
- AI-assisted sections: Initial draft of all sections above.
- Student-reported refinements: simplified risk labels, prioritised Ask for Help, consent and deletion confirmation, validation, non-clickable links and simulated result disclaimer. Confirm exact implementation against the final shared prototype.
- Self-check: Student reported that CRUD and requested amendments work. Screenshots were supplied for the refined design; complete final review and record any remaining issues.
- Peer review and annotations: Pending team review.
- Wireframe prompts and refinement records: Refer to AI_Collaboration_DimasNoorSetyawan.md and its accompanying screenshots.
- Figma prototype link: [Insert final shared Figma link].
- Final student approval: Pending.

## 13. CRUD Traceability
| Operation | User action | Expected outcome |
|---|---|---|
| Create | Submit, check and save | New private history record |
| Retrieve | Open history and select View | Existing record displayed |
| Update | Edit, recheck and confirm | Existing record updated |
| Delete | Select Delete and confirm | Selected record removed |

Note: Week 9 demonstrates these interactions in Figma only. Persistent storage, authentication, production scam detection and actual notification delivery are future implementation requirements, not claims of completed functionality.
