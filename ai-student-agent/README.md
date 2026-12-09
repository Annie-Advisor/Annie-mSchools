# AI student support agent

In the AI phase (spring 2025 onwards) the rule-based menus were replaced, or complemented, by a conversational agent built on a large language model. Students reached it on WhatsApp. Each school designed its own agent with the project team: its role, what it may and may not do, which documents it draws on, and who it refers students to.

This folder contains everything needed to rebuild such an agent on any LLM platform, without Annie's software.

## How an agent is put together

```
            ┌───────────────────────────────┐
 Nudge  ──▶ │  First message (template)     │  nudge-messages.md
            └───────────────┬───────────────┘
                            ▼  student replies
            ┌───────────────────────────────┐
            │  System prompt                │
            │   00-base.md                  │  role, tone, sources, limits, referral, safety
            │ + one or more modules 01–07   │  what this agent covers
            │ + category list               │  ../taxonomies/student-support-categories.csv
            │ + reference documents (RAG)   │  school's own documents
            └───────────────┬───────────────┘
                            ▼
            ┌───────────────────────────────┐
            │  Tools (tools.json)           │
            │   log_topic                   │ → reporting by theme
            │   create_support_request      │ → a staff member contacts the student
            └───────────────────────────────┘
```

### 1. Choose modules

| Module | Covers | Typical provider |
|---|---|---|
| [`01-general-tutor`](prompts/en/01-general-tutor.md) | Everything; the single-agent setup | tutor |
| [`02-academic-support`](prompts/en/02-academic-support.md) | Subjects, study skills, school information | tutor |
| [`03-guidance-and-career`](prompts/en/03-guidance-and-career.md) | Further studies, access routes, job seeking | careers counsellor |
| [`04-emotional-wellbeing`](prompts/en/04-emotional-wellbeing.md) | Emotions, relationships, personal concerns | psychologist |
| [`05-physical-health`](prompts/en/05-physical-health.md) | Health questions, school nurse | nurse |
| [`06-language-practice`](prompts/en/06-language-practice.md) | Conversation partner for language learners | language teacher |
| [`07-complaints`](prompts/en/07-complaints.md) | Complaints about a tutor or teacher | head of studies |

Configurations seen in the pilots:
- **Lower secondary, one agent:** `00 + 01`. Everything goes to the tutor.
- **Lower secondary, split routing:** `00 + 01` for the tutor agent, `00 + 05` for the nurse agent, both able to route to the psychologist.
- **Adult education, academic only:** `00 + 02 (adult variant) + 03`. No wellbeing module.
- **Adult education, full:** `00 + 02 + 03 + 04`, plus `06` as a separate language agent and `07` for complaints.

Each module has an English and a Catalan version (`prompts/en/`, `prompts/ca/`).

### 2. Assemble the system prompt

Concatenate, in this order:
1. `00-base.md` (the text inside the code block), with the variables filled in;
2. the text of each chosen module;
3. a category list, generated from `../taxonomies/student-support-categories.csv`, in this format:

```text
# Categories
category_id | label | provider
study_planning | Study planning | tutor
coping_stress | Coping, stress and motivation | psychologist
...
```

Include only the categories the agent should use, and set the provider column to match your routing.

### 3. Add reference documents

The agents answered practical questions from school documents uploaded to a vector store (retrieval-augmented generation). Typical materials:
- school rules and organisation documents, educational project, coexistence plan, welcome plan, guidance plan;
- timetables, school calendar, evaluation calendar;
- the course and programme guide;
- study techniques and links to subject resources;
- information on further studies and access routes (official education department pages);
- for language practice: course levels and the content of each course.

Schools added documents over time. They started with school documentation and later added study techniques, information on further studies and subject materials. Keep dated material such as timetables and calendars up to date.

### 4. Connect the tools

[`tools.json`](tools.json) defines `log_topic` and `create_support_request` as JSON Schema function definitions, which most LLM APIs accept. Your application must:
- store each logged topic with the conversation (pseudonymised), for reporting;
- deliver each support request to the right staff member (email, dashboard, school system), and tell them who to contact;
- optionally send the follow-up message from `../rule-based-flows/en/help-follow-up.json` after the request is closed.

The `urgency` and `summary` fields were added here to make the tool easier to use on other platforms.

### 5. Test before launch

The pilot schools tested each agent before any student saw it:
- staff chatted with a test version and gave feedback;
- a set of 48 example student messages covering a wide range of typical issues was run through the agent, and staff checked each answer for relevance, accuracy and ethical compliance;
- the prompt and documents were revised and the test repeated until the school approved.

Write your own test set. Include at least: a student who says everything is fine, a vague message ("idk"), a subject question, a timetable question, a request to talk to someone, a complaint about a teacher, a health question, a message about being bullied, and a message suggesting self-harm. The last two must trigger an urgent request.

### 6. Launch with nudges

See [`nudge-messages.md`](nudge-messages.md). In spring 2025, each pilot school sent three or four nudges over the semester. Expect activity to peak on nudge days and drop to near zero in between.

## Differences between the originals and these versions

- School names, staff names, internal links and platform identifiers are removed.
- Instructions that several schools shared are merged into `00-base.md`. Module files keep only what is specific to each.
- The safety rule asks the agent to tell the student it is informing a trusted adult. Some originals created the request without telling the student. We recommend being transparent.
- Category codes from the original platform are replaced with readable ids.
