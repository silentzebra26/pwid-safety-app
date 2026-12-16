# AI Collaboration Record — Week 9

**Student:** Dimas Noor Setyawan  
**Feature:** Link/Message Safety Check Management  
**Project partner:** MINDS  
**Status:** AI-assisted draft; student review and peer review pending.

## 1. Purpose and AI tools

The prototype supports persons with intellectual disabilities (PWIDs) in checking suspicious links or messages, viewing advice, managing saved checks and requesting assistance with consent. ChatGPT assisted with drafting the use case, generating prompts, evaluating screenshots and preparing this record. Figma AI was used to generate and refine the prototype. The prototype uses simulated assessments, not a verified scam-detection service.

## 2. Initial prompt (ChatGPT-assisted)

Design a low-fidelity, clickable web application prototype for MINDS, targeting persons with intellectual disabilities (PWIDs).

Feature: Link/Message Safety Check Management.

Objective: Help users identify potentially suspicious links and messages while maintaining their privacy and independence.

Design the following screens:

1. **Safety Check Home**
   - Check a Link or Message button.
   - View Check History button.
2. **New Safety Check**
   - Select Link or Message.
   - Large input field.
   - Check Now button.
   - Warning not to enter passwords or verification codes.
   - Input validation and understandable error messages.
3. **Safety Check Result**
   - Three possible result states: Low Risk Indicators, Unsure and Potential Scam.
   - Clear icons, simple explanations and recommended actions.
   - Save Result, Check Again and Ask for Help buttons.
   - Explain that the result does not guarantee safety.
4. **Check History**
   - Display previously saved checks with dates and risk indicators.
   - View, Edit and Delete buttons.
   - Empty history state.
5. **Edit Safety Check**
   - Display previously submitted content.
   - Allow users to modify and recheck content.
   - Confirm the updated result before saving.
6. **Delete Confirmation**
   - Simple confirmation message.
   - Delete and Cancel buttons.
7. **Request Help**
   - Display the trusted supporter and information to be shared.
   - Request user consent before sharing.
   - Confirm or cancel the request.
   - Show an appropriate message if no trusted supporter is available.

Accessibility requirements:
- Large, readable text.
- Large buttons.
- Simple English.
- Consistent navigation.
- Minimal visual clutter.
- High contrast.
- Pair icons and text with risk colours.
- Avoid unnecessary technical terminology.

Privacy requirements:
- Check history is private by default.
- Saving results is optional.
- No automatic message monitoring.
- No information is shared without consent.
- Do not open suspicious links.

Connect all screens into a clickable prototype demonstrating Create, Retrieve, Update and Delete operations.

Use simulated safety assessment results for demonstration purposes. Do not implement a functional backend.

## 3. Initial AI output (screenshots supplied by student)

### Home
![Initial home](assets/initial-home.png)

### New check
![Initial input](assets/initial-input.png)

### Result
![Initial result](assets/initial-result.png)

### History
![Initial history](assets/initial-history.png)

The initial screenshots show clear navigation, large controls, a privacy warning, three risk labels and history actions. The student confirmed that view, edit and delete work. Screenshots do not establish every interaction or accessibility requirement.

## 4. Critical evaluation and design decisions

| Initial observation | Proposed change or verification | Reason |
|---|---|---|
| Free money example shown as Unsure without a specific explanation | Explain that unexpected money offers are warning signs | Help users understand the risk |
| Save Result is visually dominant | Prioritise Ask for Help for uncertain or risky results | Make assistance easier to find |
| Low Risk Indicators is technical wording | Use No obvious warning signs | Improve comprehension without implying guaranteed safety |
| Delete confirmation not visible in supplied screenshots | Verify confirmation and Cancel | Prevent accidental deletion |
| Consent screen not visible | Verify explicit consent before sharing | Protect autonomy and privacy |
| Validation not visible | Verify simple errors for empty input and invalid links | Help users correct mistakes |
| Link shown in history | Verify suspicious links are non-clickable | Avoid accidental access |
| Safety disclaimer present but simulation status not shown | Identify simulated results | Avoid misleading users |

## 5. Refinement prompt (ChatGPT-assisted)

Refine the existing MINDS Safety Check prototype without changing its overall theme, colour scheme, layout or existing CRUD functionality.

Apply the following improvements:

1. Identify unexpected offers of free money as potential scam warning signs and explain the reason using simple English.
2. Make "Ask for Help" the primary action for Unsure and Potential Scam results.
3. Replace "Low Risk Indicators" with "No obvious warning signs", while retaining the safety disclaimer.
4. Ensure deletion requires confirmation and provides a Cancel option.
5. Ensure users provide consent before sharing messages with trusted supporters.
6. Display simple validation messages for empty inputs and invalid links.
7. Ensure suspicious links are displayed as non-clickable text.
8. Clearly identify safety assessment results as simulated for prototype demonstration purposes.

Maintain large buttons, readable text, high contrast and accessible navigation for persons with intellectual disabilities.

## 6. Refined output and student evaluation

The student supplied the following ten refined screenshots and reported that the prototype supports the requested functions. These demonstrate screen states, not independent end-to-end testing or actual backend security.

### 6.1 Home and privacy notice
![Home and privacy notice](assets/refined-home.png)

### 6.2 Message input and privacy warning
![Message input and privacy warning](assets/refined-input.png)

### 6.3 Uncertain result and primary help action
![Uncertain result and primary help action](assets/refined-unsure.png)

### 6.4 Supporter consent
![Supporter consent](assets/refined-consent.png)

### 6.5 Help request confirmation
![Help request confirmation](assets/refined-help-sent.png)

### 6.6 Private check history
![Private check history](assets/refined-history.png)

### 6.7 Delete confirmation
![Delete confirmation](assets/refined-delete.png)

### 6.8 Edit saved check
![Edit saved check](assets/refined-edit.png)

### 6.9 Updated result before saving
![Updated result before saving](assets/refined-updated-result.png)

### 6.10 Saved result confirmation
![Saved result confirmation](assets/refined-saved-result.png)

### Before-and-after evaluation

| Refinement | Evidence and status |
|---|---|
| Prioritise Ask for Help | Visible as the filled primary action on the Unsure screen. |
| Simplify risk label | No obvious warning signs is visible in history and result screens. |
| Simulated assessment disclaimer | Visible on both result states. |
| Consent and deletion | Consent checkbox, named supporter, sharing details, confirmation and cancellation controls are visible. Initial screenshots did not establish whether these already existed. |
| Privacy and saving | Privacy notices and saved-result confirmation are visible. |
| Explain unexpected money offers | Still missing from the supplied Unsure result for Free $1000; add a specific warning such as “Unexpected offers of free money may be scams.” |
| Input validation and non-clickable links | Student reported functionality; screenshots do not establish validation or link click behaviour. |

Figma prototype link: [insert shared link]

## 7. Self-check against use case

The following are checks to document individually. CRUD operation support and the refinement functions were reported by the student; detailed test outcomes have not been independently observed.

| Test | Expected result | Evidence / outcome |
|---|---|---|
| Create and save a check | Record appears in history | Student reported working; saved-result confirmation and history screens supplied |
| View a saved check | Correct content and assessment displayed | Student reported working |
| Edit and recheck | Updated assessment saved to same record | Student reported working; edit and updated-result screens supplied; verify persistence |
| Delete and cancel | Cancel preserves record; confirm removes it | Student reported working; confirmation screen supplied; verify both paths |
| Empty input / invalid link | Clear error and no assessment | Student reported refinements working; add evidence |
| Risky or uncertain result | Help action prominent; clear reason | Primary help action and simulation label visible; specific free-money explanation still missing |
| Request help / cancel consent | Share only after consent; cancellation does not share | Consent and sent confirmation screens supplied; verify cancellation and unchecked default |
| No supporter available | Clear alternative guidance | Pending specific verification |
| Empty history | Helpful empty state | Pending specific verification |
| Accessibility and privacy | Readable text, clear labels, optional saving, non-clickable suspicious links | Visual review and student report; user testing not conducted |

## 8. Student review and peer-review annotations

Student review: [Record personal evaluation, changes actually made, any rejected AI suggestions, and approval date.]

| Reviewer | Feedback | Response / change | Date |
|---|---|---|---|
| [Teammate name] | Pending | Pending | Pending |
| [Additional teammate, if applicable] | Pending | Pending | Pending |

## 9. Submission checklist

- [ ] Review this AI-assisted record and correct any inaccurate statements.
- [x] Add supplied refined screenshots.
- [ ] Record actual test observations and resolve remaining warning-text issue.
- [ ] Add genuine student and peer-review annotations.
- [ ] Confirm alignment with the latest use case and shared Figma flow.
- [ ] Commit this Markdown file and its assets folder to the team repository.

