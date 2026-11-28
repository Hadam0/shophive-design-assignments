# LearnHive: Education Creator Marketplace Experience

**UI/UX Design capstone · FIP AI Native EdTech**
**Author:** Adam Hamzat
**Pathway:** UI/UX Design · Project: Education Creator Marketplace Experience

> Teaching resources, shared safely.

LearnHive is a mobile marketplace where verified teachers publish courses and resources with clear licensing and transparent review, and learners find trusted content through recommendations that explain themselves.

---

## Quick links

| Deliverable | Link |
|---|---|
| Editable Figma project | https://www.figma.com/design/UwaeIAxZWKL9vcxBfsEGLA/FLEXISAF?node-id=2414-2&t=WbtzGTghJ6udq50Q-1
| Clickable Figma prototype | https://www.figma.com/proto/UwaeIAxZWKL9vcxBfsEGLA/FLEXISAF?node-id=2414-2&t=WbtzGTghJ6udq50Q-1
| Portfolio case study (Behance) | https://www.behance.net/gallery/259177097/LearnHive-Education-Creator-Marketplace-Experience
| PDF presentation | https://app.slidespeak.co/presentation/cmx0sjvqv000q0dqjuwbxjz4o/share

> Figma sharing is set to **viewable**. Every link above opens without special access.

---

## 1. The problem

Teachers create valuable teaching material but share it through chat groups and social posts. As a result:

- **Creators** lose control of reuse and credit.
- **Learners** cannot tell what is trustworthy or what they are allowed to do with a resource.
- **Moderators** have no shared criteria, so decisions are inconsistent and feedback is vague.

**Main challenge:** balance the needs of creators, learners and moderation responsibilities.

## 2. The solution

One marketplace with three connected experiences:

| Experience | What it does |
|---|---|
| **Creator Studio** | Short, saved upload steps; three plain-language licences with a live learner preview; review status timeline; earnings at a glance |
| **Trusted Discovery** | Verified and Reviewed badges on every card; filters by level and prerequisite; licence summary before download; "why this was recommended" explanation |
| **Fair Review** | Priority queue with waiting time; review checklist; reason templates for feedback; every outcome notifies the creator |

## 3. Features designed

- Discover home with recommendations and a visible reason for each
- Search results with level and "Verified only" filters
- Resource detail with trust badges, plain-language licence and explanation above the **Get resource** button
- Creator studio dashboard with status for each resource
- Upload step: choose a licence
- Moderator review queue
- Moderator decision screen with checklist and reason templates
- Learner library with progress and a suggested next step

## 4. How to view the project

1. Open the Figma file linked above and go to the **FINAL PROJECT** page.
2. The case study boards run top to bottom:

| # | Board | What it shows |
|---|---|---|
| 01 | Case Study Overview | Problem, solution, role, brief |
| 02 | Research & Insights | Five insights, how-might-we questions, design principles |
| 03 | Personas | Creator, learner and moderator |
| 04 | User Journey Maps | Creator and learner journeys with emotion scores |
| 05 | User Flows & IA | Three flows and the app structure |
| 06 | Style Guide & Components | Colour tokens, typography, spacing, components, accessibility checks |
| 07 | Wireframes | Five low-fidelity screens |
| 08 | High-Fidelity Screens & Prototype | Eight screens, clickable |
| 09 | AI Feature | Rule-based "why this result" |
| 10 | Testing Plan & Findings | Tasks, success measures and results |
| 11 | Design Rationale & Submission | Key decisions, trade-offs, checklist |

3. To try the prototype, open board **08**, select a starting screen and press **Play (▶)**. Three flows are set up:
   - **Learner:** Discover → Search results → Resource detail → Get resource → Library
   - **Creator:** Studio → Upload new resource → Choose licence → Continue
   - **Moderator:** Review queue → Open submission → Approve or request changes

## 5. Tools and design system

- **Figma** for design, components, variables and prototyping
- **Inter** typeface
- **ShopHive design system** (my earlier project), extended with education-specific components: buttons, chips, trust badges, licence labels, review status badges, resource card, explanation panel and role-based navigation (20 components in total)
- **Claude** (Anthropic) for AI-assisted drafting and building. All decisions, content and edits were reviewed by me.

**Accessibility checks:** white text on the primary green has a contrast ratio of about 6.3:1; secondary grey text on white is about 4.8:1; tap targets are 44 px or larger; review and licence status always have a text label, never colour alone.

## 6. Research approach

The research is a synthesis of desk research on creator marketplaces and education platforms, a gap analysis, and assumption mapping. The five insights are treated as hypotheses and checked in the testing plan below.

1. Creators fear misuse, so licence choice must be simple and visible.
2. Trust is judged in seconds, so show trust signals on every card.
3. Reviewers need shared rules, so use checklist-based review with reasons.
4. Discovery overwhelms learners, so recommend by level and explain why.
5. Many users are mobile and data-conscious, so keep flows short and light.

The personas (Amaka, Tunde and Ngozi) are fictional and based on these insights.

## 7. Optional AI feature: "why this result"

A **rule-based** recommendation concept. It uses no personal data and no API keys.

**How it works:** only resources with the *Reviewed* status are eligible. Four rules then score them, and every rule that fires adds one plain-language reason to the explanation panel.

| Rule | Condition | Score | Reason shown to the learner |
|---|---|---|---|
| R1 Level match | Resource level equals learner level | +40 | Matches your level |
| R2 Prerequisite | All prerequisite tags completed | +30 | Covers the prerequisite you finished |
| R3 Subject preference | Subject is in the learner's subjects | +20 | Matches your subject |
| R4 Past results | Related topic score below 70% | +10 | Helps with a topic you scored low on |

**Sample input (synthetic):** learner level SS2, subjects Biology and Maths, finished "Cells and Tissues" (82%).

| Candidate resource | Rules that fired | Total |
|---|---|---|
| Photosynthesis Made Simple | R1, R2, R3 | 90 |
| Ecology Revision Notes | R1, R3 | 60 |
| Genetics Worked Examples (SS3) | R3 | 20 |

**Sample output for the top result:** *Reviewed · Matches your level · Covers the prerequisite you finished · Matches your subject.*

**Testing:** I calculated the scores for the three sample resources by hand and checked that each displayed reason matches a rule that fired.

**Limitations:**
- Weights are chosen by me and not validated at scale.
- New learners have no history, so only level and subject apply.
- Rules cannot judge content accuracy; moderators still do that.

**AI assistance:** Claude helped draft the rule table and wording. I reviewed every rule, recalculated the example scores and edited the explanations to fit the design system. [Edit this paragraph so it is accurate for what you did.]

## 8. Usability testing

**Plan:** moderated tests of about 15 minutes with five participants (two teachers, two students, one reviewer) on the clickable prototype, using think-aloud.

| Task | What I expect | Result |
|---|---|---|
| 1. Learner: find an SS2 Biology resource and say if you trust it | Participants point to badges and reviews within 10 seconds | [add result] |
| 2. Learner: say what you may do with the resource | Participants read the licence box without help | [add result] |
| 3. Creator: upload a resource and choose a licence | Participants pick a licence and explain it correctly | [add result] |
| 4. Moderator: request changes on a submission | Participants use the checklist and a reason template | [add result] |

**Success measures:** task success of 80% or more, no critical errors, and a rating of 4 out of 5 or higher on "I understood why this was recommended" and "I understood what I may do with this resource".

**Findings and changes made:** [add after testing]

## 9. Privacy and data

- All names, resources, prices and student records in the designs are **mock or synthetic**.
- No real learner personal data is used or uploaded.
- No API keys or secrets are included in this project.

## 10. What I learned

- Trust has to be designed into every screen, not added at the end.
- Designing for three user groups exposes trade-offs early.
- Explaining a recommendation builds user confidence.

[Edit this section so it reflects your own reflections.]

## 11. Next steps

- Run the usability tests and refine the screens.
- Validate the rule weights with real learners.
- Add creator analytics and dispute handling.

## 12. Submission checklist

- [x] Editable Figma project link
- [x] Style guide, personas, journey maps and wireframes
- [x] Clickable Figma prototype
- [x] AI feature documented (rule-based)
- [ ] Portfolio case study link (Behance)
- [ ] PDF presentation link with 3–4 JPEG/JPG mockups
- [ ] User testing results added
- [ ] Figma sharing set to viewable and all links opened in a private window

## Author

**Adam Hamzat**
UI/UX Design capstone, FIP AI Native EdTech
