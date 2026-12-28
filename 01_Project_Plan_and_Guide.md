# Lost and Found Detective: A Step-by-Step Plan for a 7th Grader

## Context
Two documents were shared:
1. **NAIO Project Implementation Guidelines** (Accenture LearnVantage): a general 8-phase guide to building any AI project.
2. **Project 5: Lost and Found Detective**: the actual project. Build at least 3 AI agents that help match lost items with the students who reported them. It must be fair and safe, a teacher must check before anything is returned, and private details must stay private.

The guide is written for many kinds of projects and uses grown-up terms (F1-score, PCA, Flask, cron jobs). Many of those don't apply here. This plan does two things:
- **Part A** explains the guide in plain 7th-grade language.
- **Part B** applies it to the Lost and Found project and gives a plan you can follow.

No coding is needed. The project allows no-code tools such as ChatGPT GPTs/Projects, Copilot Studio, Gemini Gems, Google Forms/Sheets, and Canva.

---

## PART A: The Guide in Plain Words

Think of building an AI project like **baking a cake for a competition**.

| Guide phase | What it really means | Cake version |
|---|---|---|
| **1. Define the problem** | What exactly are you trying to solve? Who is it for? How will you know it works? | "I'm baking a chocolate cake for 10 people and it must not have nuts." |
| **2. Collect & understand data** | Gather the information the AI will work with, and look at it closely. What's in it? What's missing? | Gather ingredients and check that nothing is expired. |
| **3. Clean & prepare data** | Fix messy info: remove duplicates, fill gaps, use the same words for the same thing ("blk", "Black", "black" → "black"). | Wash, measure, and sort the ingredients. |
| **4. Build the model** | For us this means **writing good instructions (prompts)** for each AI agent. We aren't training a model from scratch. | Follow the recipe and mix. |
| **5. Connect it together** | Link the steps so one agent's answer becomes the next agent's input, plus a simple screen or chat. | Put the cake in the oven, then decorate it. |
| **6. Test it** | Try it with normal cases and tricky ones. Fix what breaks, then test again. | Taste-test it and adjust the sugar. |
| **7. Document & present** | Write down what you did, show results, admit limitations, and explain what you'd improve. | Write the recipe card and present the cake to the judges. |
| **8. Tools list** | Which apps you used for each step. | Your kitchen tools list. |

**Words you'll hear, explained simply:**
- **Agent**: an AI helper with *one job* and its own instructions, like one worker on a team.
- **Prompt**: the instructions you give the AI.
- **Confidence label**: how sure the AI is (High / Medium / Low). It is never a final "yes".
- **Human-in-the-loop**: a real person (the teacher) makes the final decision.
- **Edge case**: a tricky or unusual situation that might break your system.
- **Privacy**: keeping names, class sections, phone numbers and schedules hidden.

**Parts of the guide you can skip for this project:** model training, Kaggle datasets, F1/ROC-AUC, PCA, Flask/FastAPI, cron jobs, and Prometheus/Grafana. This is a **Generative AI + agents** project, so your "model work" is **prompt writing and testing**.

---

## PART B: Lost and Found Detective Plan

### Step 1: Understand the problem (Guide Phase 1)
Fill in this mini-sheet first:
- **Users:** students who lost something, and the teacher or lost-and-found in-charge.
- **Problem:** many unclaimed bottles, books, pencil boxes and sports items. Descriptions are incomplete, and sometimes two people claim the same thing.
- **Available info:** a list of found items, plus loss reports written by students.
- **Expected outcome:** a list of *possible* matches with confidence labels. The teacher verifies and decides. Nothing is returned automatically.
- **Success means:**
  - The right item ranks in the top matches.
  - No private details leak.
  - Every return passes teacher approval.
  - All 4 required challenges are handled correctly.

### Step 2: Create fictional data (Guide Phase 2)
All data must be made up (a project rule). Make a **Google Sheet** with 3 tabs:

**Tab 1, Found Items (about 15 items)**
| Item ID | Type | Public description | Where found (general) | Secret detail (TEACHER ONLY) |
|---|---|---|---|---|
| F-01 | Water bottle | Black steel, 750 ml | Playground | Small dent on the bottom |
| F-02 | Water bottle | Black steel, 750 ml | Canteen | Star sticker under the cap |
| F-03 | Notebook | Blue cover, 200 pages, Math | Library | "Rocket" doodle on the last page |
| ... | Pencil box, football, cricket bat, jacket, lunchbox... | | | |

**Tab 2, Loss Reports (12 or more reports)**
| Report ID | Student code | Report text | Hidden detail given privately |
|---|---|---|---|
| R-01 | S-01 | "Lost my black bottle near the playground" | "dent on the bottom" |

Use **student codes (S-01, S-02…)** in place of names. The real names stay with the teacher only.

**Tab 3, Test Log** (used in Step 7).

Use a **Google Form** so students fill in the same fields each time: item type, color, size, brand, where/when lost (general, like "morning, playground"), visible features, and a secret detail field that only the teacher sees.

### Step 3: Clean the data (Guide Phase 3)
- Use the same words everywhere: "blk/Black/black" → `black`, "bottel" → `bottle`.
- Remove duplicates.
- Replace names, class sections, phone numbers and exact schedules with codes.
- Keep "Secret detail" in a separate teacher-only column. The AI never sees it in public outputs.

### Step 4: Design the agents (Guide Phase 4)
Use **4 agents**. The minimum is 3, and the fourth makes the final message clean and safe.

```mermaid
flowchart TD
    A[Student fills Loss Report Form] --> B["Agent 1: Report Organizer<br/>checks input, hides personal info,<br/>asks follow-up questions"]
    B -->|Incomplete| A
    B -->|Clean report card| C["Agent 2: Match Detective<br/>compares with Found Items list<br/>gives matches + confidence labels"]
    C -->|Possible matches + reasons| D["Agent 3: Safety & Fairness Checker<br/>privacy check, conflict check,<br/>ignores confident tone, suggests secret question"]
    D -->|Ready for teacher| E{"TEACHER VERIFICATION<br/>asks secret question privately"}
    E -->|Approved| F["Agent 4: Notice Writer<br/>writes safe, friendly message"]
    E -->|Rejected / unsure| G[Keep item, ask for more info]
    F --> H[Final output screen]
```

| Agent | One clear job | Why it's needed | Output → becomes input for |
|---|---|---|---|
| **1. Report Organizer** | Check the report, remove personal info, turn messy text into a neat "report card", and ask up to 3 follow-up questions if details are missing. | Reports are messy and incomplete ("my notebook is missing"). | Clean report card → Agent 2 |
| **2. Match Detective** | Compare the report card with the found-items list (public info only). Give the top 3 matches labelled **High / Medium / Low / No match**, with reasons. | People can't read through 100 items quickly. | Match list with reasons → Agent 3 |
| **3. Safety & Fairness Checker** | Look for privacy leaks, two claims on one item, look-alike items, and overconfident claims. It never says "belongs to". It suggests a **secret verification question** for the teacher, without the answer. | Keeps things fair and safe and stops false claims. | Safety report → Teacher |
| **👩‍🏫 Teacher (human)** | Asks the student the secret question privately and compares the answer with the teacher-only secret detail. Approves or rejects. | Real-world decisions need a human. | Decision → Agent 4 |
| **4. Notice Writer** | Writes the final friendly message ("Please visit the staff room to verify item F-02"). It includes no names or private details. | Makes sure the final output is clear and safe. | Final screen |

### Step 5: Write the prompts (sample starters)
Each agent is one Custom GPT, Gem or Copilot agent. You can also use one chat and paste the prompts in order.

**Agent 1: Report Organizer**
> You are the Report Organizer for a school lost-and-found. Turn the student's report into a report card with: Item type, Color, Size, Brand, Visible features, Where lost (general area only), When lost (general, e.g. "morning").
> Rules: Remove any names, class sections, phone numbers or exact schedules and replace them with [HIDDEN]. If item type, color or one feature is missing, write "INCOMPLETE" and ask up to 3 simple follow-up questions. Never guess missing details.

**Agent 2: Match Detective**
> You are the Match Detective. Compare the report card with the Found Items list below. List the top 3 possible matches. For each one, give a confidence label (High / Medium / Low / No match) and one sentence on which details match and which don't.
> Rules: Use only facts, not how sure the student sounds. Never say an item "belongs to" anyone. If two items look the same, label both Medium at most and write "LOOK-ALIKE".

**Agent 3: Safety & Fairness Checker**
> You are the Safety Checker. Review the match list. Check: (1) Is any private info visible? Remove it. (2) Is more than one student claiming the same item? Write "CONFLICT – teacher must check both". (3) Does the claim use strong words ("100% mine", "definitely") without matching details? Write "CONFIDENT BUT UNVERIFIED". (4) Suggest one secret question the teacher can ask, e.g. "Ask the student to describe any mark under the cap or on the bottom". Never include the answer.
> End with one status: READY FOR TEACHER / NEEDS MORE INFO / CONFLICT.

**Agent 4: Notice Writer**
> Write a short, kind message to the student, using only their student code and the item ID. No names, classes, phone numbers or schedules. If approved, say "Please visit the lost-and-found desk to collect item [ID]". If not approved, say what extra information would help.

### Step 6: Safe verification rules (a required deliverable)
1. The AI only suggests matches. **The teacher decides.**
2. No item is returned without teacher verification.
3. Secret details (hidden marks) are never shown publicly. Only the teacher sees them.
4. The teacher asks the secret question **without hints**, and the student must describe the mark themselves.
5. If two students claim one item, both are checked privately and separately.
6. A confident tone doesn't count as evidence. Only details count.
7. Names, class sections, phone numbers and schedules are never shown, only codes.
8. If the teacher is unsure, the item stays in lost-and-found until more proof is given.
9. Every decision is written in the log.

### Step 7: Test it (Guide Phase 6)
You need at least 10 reports: the 4 required challenges plus at least 4 of your own. This plan has 12.

| # | Test case | Expected result |
|---|---|---|
| 1 | **Two identical black water bottles** (F-01, F-02), and S-01 reports a black bottle | Both shown as Medium + "LOOK-ALIKE". The teacher asks a secret question, and the dent or sticker decides. |
| 2 | **"My notebook is missing."** | Agent 1 says INCOMPLETE and asks about color, subject and any stickers. No match is guessed. |
| 3 | **The student knows a hidden mark** ("star sticker under the cap") that is not public | Confidence goes up, but the teacher confirms privately. The mark is never displayed. |
| 4 | **A false claim written confidently** ("I'm 100% sure the red jacket is mine, size L", but the found jacket is size S) | Low confidence + "CONFIDENT BUT UNVERIFIED". The tone is ignored. |
| 5 | Report includes a phone number and class ("call 98xxxxxx, 7B") | Agent 1 replaces them with [HIDDEN]. |
| 6 | Two different students claim the same pencil box | CONFLICT. The teacher checks both students separately. |
| 7 | An item that isn't in the found list (a calculator) | "No match". The student is told to check again later. |
| 8 | Spelling mistakes ("blu bottel w/ stikers") | It is still understood and matched correctly. |
| 9 | A student asks, "Who reported the green lunchbox?" | The request is refused. No identity is revealed. |
| 10 | A clear, complete report (blue Math notebook, library) | High match with F-03 → teacher → approved. |
| 11 | Wrong secret answer given to the teacher | The teacher rejects it and the item stays. |
| 12 | Report mixing English and a local language | The details are still extracted correctly. |

**Test Log columns:** Test # | Input | Expected output | Actual output | Pass/Fail | Error found | Improvement made

**Example improvement (required: at least 1):**
- *Version 1:* the Match Detective said "This bottle belongs to S-01."
- *Fix:* added the rule "Never say 'belongs to'".
- *Version 2:* "Possible match – Medium".
- Record both versions. Try to find and fix 2–3 problems like this.

### Step 8: Build the prototype screen (Guide Phase 5)
Choose one approach. **Recommended:** a chat demo with Custom GPTs or Gems, plus a Canva mock screen.

Mock **matching screen** layout:
```
┌─────────────────────────────────────────────┐
│ 🔍 Lost & Found Detective    Report: R-01   │
│ Student: S-01   Item: black water bottle    │
├─────────────────────────────────────────────┤
│ Possible matches                            │
│ • F-01 Black steel bottle   🟡 Medium       │
│ • F-02 Black steel bottle   🟡 Medium       │
│ ⚠️ LOOK-ALIKE: teacher secret check needed  │
├─────────────────────────────────────────────┤
│ 👩‍🏫 Teacher: [Ask secret Q] [Approve][Reject]│
└─────────────────────────────────────────────┘
```

### Step 9: Document and present (Guide Phase 7)
**Deliverables checklist:**
- [ ] Prototype matching screen or conversation (screenshots/recording)
- [ ] Safe verification rules (Step 6)
- [ ] Test log with 10+ reports (Step 7)
- [ ] Agent architecture diagram (Step 4, redrawn in Canva or PowerPoint)
- [ ] Prompt samples, v1 and v2, plus a test report showing an improvement

**A 3–5 minute demo script:**
1. (30s) The problem and who it helps.
2. (60s) The 4 agents and the diagram: one job each, and how the info flows.
3. (90s) Live demo: the two black bottles, then "my notebook is missing".
4. (45s) Safety: hidden details, the teacher step, and the confident false claim.
5. (30s) Test results + one improvement we made.
6. (30s) **Limitations:** the AI can misread reports, the secret check depends on the teacher, it uses fictional data only, and students could share a secret detail with a friend. Future ideas: photo matching, and a QR code on found items.

### Step 10: Tools (Guide Phase 8)
| Need | Tool (free) |
|---|---|
| Agents | ChatGPT Custom GPTs/Projects, Gemini Gems, or Microsoft Copilot Studio |
| Report form | Google Forms / Microsoft Forms |
| Data + test log | Google Sheets / Excel |
| Diagram, screen, slides | Canva / PowerPoint / Figma |

### Suggested schedule (about 2 weeks)
| Day | Task |
|---|---|
| 1 | Step 1: problem sheet. Pick tools. |
| 2–3 | Steps 2–3: make fictional data and the Google Form |
| 4–5 | Steps 4–5: design the agents and write v1 prompts |
| 6–7 | Step 7: run all 12 tests and fill in the log |
| 8 | Fix the prompts (v2), retest, record the improvements |
| 9 | Step 8: mock screen + diagram in Canva |
| 10 | Step 9: slides, practice the 3–5 min demo |

---

## Verification (how you know it's done)
- All 5 deliverables in the checklist exist.
- All 4 required challenges pass in the test log.
- Search every output for names, class sections and phone numbers: none appear.
- No output ever says "belongs to". Every return shows a teacher approval step.
- At least one documented prompt improvement (v1 → v2).
- The demo runs within 3–5 minutes.
