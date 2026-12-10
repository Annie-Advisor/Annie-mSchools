# The intervention model

This document describes the whole support intervention as it ran in the mSchools pilots. Technology is only one part of it. Use it as a template for planning your own.

## Who took part

| Phase | Period | Participants | Channel |
|---|---|---|---|
| Rule-based check-ins | School year 2024–25 | Lower secondary schools (ESO), a vocational school and adult education centres in Catalonia | WhatsApp, menus with options |
| AI student agents | Spring 2025 (research pilot), continued 2025–26 | 5 schools, 363 students in the research pilot: 2 adult education centres, 3 lower secondary schools | WhatsApp, open conversation |
| AI teacher assistant | 2026 | Teaching staff of 2 schools | WhatsApp, open conversation |

## The cycle

```
 1. Prepare        2. Build & test      3. Launch           4. Run campaigns          5. Respond           6. Evaluate
 ───────────       ──────────────       ─────────           ────────────────          ──────────           ───────────
 Define role,  →   Prompt + docs,   →   Inform students, →  Nudge every 2–6 weeks →   Staff handle     →   Feedback survey,
 limits,           staff testing,       first message       (rule-based or AI)        support requests,    themes report,
 referral          48 test queries,     from the school                               follow-up rating     adjust design
 pathways          iterate
```

### 1. Prepare: the school worksheet

Each school filled in a structured preparation task before anything was built. Use these questions with your staff:

**Purpose and audience**
- Which students (year groups, ages, programme)? How many?
- What do we most want to find out or improve: early signs of disengagement, wellbeing, guidance at transition points, practical questions?

**Scope: what the agent may and may not do**
- Which areas will it cover: studies, guidance, emotional wellbeing, physical health, practical information, language practice?
- Which areas are explicitly out of scope? (One small adult education centre left emotional wellbeing out because no one could respond to those requests.)
- What may it answer directly, and what must always go to a person?

**Referral pathways**
- For each area, who receives requests: tutor, careers counsellor, psychologist, nurse, social worker, head of studies?
- In lower secondary, does everything go to the tutor first? (All three ESO schools in the pilot chose this.)
- Who receives urgent safety alerts, and how fast can they act? Who covers holidays?
- Which external services (municipal youth services, health, NGOs) could be added later? (One centre considered them and decided to start without them.)

**Sources**
- Which documents may the agent use: rules, calendars, timetables, course guide, guidance materials, study techniques?
- Who keeps them up to date?

**Data and consent**
- Legal basis, data protection impact assessment, information for students and families, retention period.
- What exactly will students be told about confidentiality? Make sure it is true.
- Who can see conversations, and who can see only aggregated themes?

**Campaign plan**
- How many nudges, when, and to which groups? Who writes and approves the wording?

### 2. Build and test
**Run student co-creation workshops (strongly recommended)**
- Methodology: Students work in small teams. They received an introduction to AI and LLMs, including best practices and important safety considerations. They identified their everyday needs and challenges as students. Based on these needs, they built their own Annie modules, writing prompts and testing the conversations. Finally, they shared their findings and learnings.
- Purpose and outcomes: Familiarise students with AI technology, Annie and how it works, promoting responsible and safe use. Help school staff and the Annie team better understand students’ needs, academic concerns, when and where they need the most support throughout the school year, and other areas where additional support could be valuable. Use these insights to inform the design and refinement of the bots (see next steps).

**Iteratively build and test the bot**
- Build the agent from `../ai-student-agent/` (or the flows from `../rule-based-flows/`).
- Staff test a version and give feedback.
- Run a fixed test set (the pilot used 48 example student messages) and have staff check every answer for relevance, accuracy and ethics.
- Iterate until the school approves.

### 3. Launch
- Tell students (and families, for minors) about the bot in class first. The project team made a short introduction video for students and parents, in Catalan.
- The first message comes from the school, explains the purpose and invites a reply.

### 4. Run campaigns
- Nudge at meaningful moments: start of term, before evaluations, after holidays, transition and enrolment deadlines, end of year. See the calendar in `../ai-student-agent/nudge-messages.md`.
- Mix formats: a quick rule-based check-in gives a clear count; an AI nudge invites an open conversation.
- Target specific year groups when the topic is specific.

### 5. Respond
- Staff receive support requests with a category and a short summary, contact the student, and close the request.
- Send a "message received" acknowledgement when a request is opened, and a follow-up rating some days after it is closed.
- Urgent safety alerts follow the school's existing protocol. The bot does not replace it.

### 6. Evaluate
- Track per campaign: students reached, students who engaged, support requests.
- Report conversation themes using `../taxonomies/conversation-themes.csv`.
- Run the feedback survey at the end of the year (satisfaction 1–4, continue next year, suggestions).

## What the spring 2025 research pilot found

From the published article (see `../articles/`):

- **Engagement** per campaign ranged from 3% to 56%, mostly 15–40%. Per school, between about one in five and one in two students engaged at least once.
- **Activity was driven by nudges.** Messages clustered on nudge days and dropped to almost nothing in between. Spontaneous use was rare.
- **Most conversations (58%) were "everything is OK".** Among specific needs, the most common were life plans, career and identity (8.0%), study planning (5.8%), teaching and learning arrangements (4.9%) and psychological well-being (4.1%).
- **Support requests were rare.** On average 3.6% of students asked for a human, and several campaigns produced none. The agents did identify a small number of students who needed professional follow-up.
- **Fewer requests than with rule-based bots.** Students escalated less often than with the earlier menu-based bots. The authors suggest two possible reasons: a short conversation may already have been enough, or an open conversation may bring back the barriers of asking for help that a multiple-choice "form" avoids.
- **Satisfaction varied between schools.** Slightly over half (52.5%) of students wanted to continue using the agent. The school with the most satisfied students also had among the highest engagement and the widest range of topics. The study design cannot say what caused the differences between schools.
- **Implications.** School staff are essential in designing and framing the agent. Support should offer layered options, from highly structured to open conversation, so students can choose how deeply to engage. Combining rule-based check-ins with an AI agent is one way to do this.

## Design principles we would keep

1. **Co-design with each school.** Same base, different scope and routing.
2. **The bot complements staff and does not replace them.** It is a low-threshold extra channel that routes to people.
3. **Consent for referrals, with a clear exception for safety.**
4. **Only answer from approved sources.** No invented links.
5. **Be honest about confidentiality.**
6. **Plan the nudges.** Without them, there is little use.
7. **Measure "everything is fine" too.** It shows how students are doing, and it keeps the channel open.
8. **Offer both structured and open formats.** Some students prefer to pick an option, others prefer to talk.
