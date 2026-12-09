# Taxonomies and routing structures

These files describe how student and teacher support needs were classified and routed during the mSchools pilots. They are plain CSV and Markdown, so you can load them into any chatbot platform, spreadsheet or survey tool.

| File | What it is |
|---|---|
| [`conversation-themes.csv`](conversation-themes.csv) | 13 top-level themes used to analyse student conversations, with the number of conversations per theme in the spring 2025 pilot (364 conversations, 5 schools). |
| [`student-support-categories.csv`](student-support-categories.csv) | 52 fine-grained student support categories. Each one maps to a theme and to a default support provider. These are the categories an AI agent logs or attaches to a support request. |
| [`teacher-support-topics.csv`](teacher-support-topics.csv) | Two-level topic list (A–F) used by the teacher support assistant, in English and Catalan. |

## How the levels fit together

```
Theme (13)                     e.g. Psychological well-being
 └─ Support category (52)      e.g. coping_stress — "Coping, stress and motivation"
     └─ Default provider       e.g. psychologist
```

- **Themes** are for reporting. Use them to see what students talk about across schools and campaigns.
- **Categories** are for action. The agent picks one when it logs a topic or opens a support request, and the category decides who receives the request.
- **Providers** are roles, not people. Map each role to the real person or team in your school (see below).

The `theme` and `default_provider` columns are a starting point drawn from the pilots. Adapt them to your own staff structure.

## Support providers

Roles that received support requests in the pilots:

| Role | Typical scope |
|---|---|
| `tutor` | The student's form tutor / *tutor/a*. The default for almost everything in lower secondary schools, where the tutor is usually the adult students trust most and decides whether to refer on. |
| `subject teacher` | Content of a specific subject. |
| `careers counsellor` | Further studies, vocational options, job seeking (*orientador/a*). |
| `counsellor` | Learning difficulties and specific needs. |
| `psychologist` | Emotional and psychological well-being, relationships, bullying. |
| `nurse` | Physical and sexual health (*infermeria*). |
| `social worker` | Money, housing, difficult life situations. |
| `administration` | Certificates, paperwork, grants. |
| `head of studies` | Complaints about a teacher or tutor (*cap d'estudis*). |

**Lesson from the pilots:** schools chose very different routing. The three lower secondary schools sent almost every request to the tutor, and one of them later added separate routes to the school psychologist and nurse. One adult education centre covered academic topics only and left emotional well-being out. Decide this with staff before you build anything (see [`../docs/intervention-model.md`](../docs/intervention-model.md)).

## Request modes

Each category or agent module also needs a rule for *how* a human gets involved:

| Mode | Behaviour | Used for |
|---|---|---|
| `ask_consent` | The agent offers to contact a staff member and creates the request only if the student agrees. | The default for most topics. |
| `create_directly` | The agent creates the request without asking (the student is told help is coming). | Explicit booking requests ("I want to see the careers counsellor"). |
| `escalate_without_asking` | The agent creates an urgent request for the designated staff member without asking for permission. | Violence, bullying, self-harm or suicidal ideation, hate speech, sexism, racism, risk situations. In these cases the agent also gives the emergency number (112 in Catalonia). |
| `no_request` | The agent only gives information or signposts and never creates a request. | Topics the school does not want routed through the bot. |

## Follow-up types

After a request is handled, the student can get a short automatic follow-up:

| Type | Message pattern |
|---|---|
| `likert` | "A few days ago you told me you needed help. How would you rate the help you received, from 1 to 5?" |
| `did_you_get_help_redirect` | "Did you get the help you needed?" If not, the request goes to another provider. |
| `did_you_get_help_reopen` | "Did you get the help you needed?" If not, the same request is reopened. |
| `none` | No follow-up. |

Templates for these messages are in [`../rule-based-flows/`](../rule-based-flows/).

## Teacher topics

The teacher assistant used the A–F list in `teacher-support-topics.csv`: work tasks and limits, wellbeing and health, safety, classroom management, administration, other. In practice, most teacher questions fell under **E. Administration** (timetables, regulations, calendars) and **D. Classroom management**.
