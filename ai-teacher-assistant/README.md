# AI teacher support assistant

In 2026 the project was extended from students to teachers. Two schools, an adult education centre and a vocational school, gave their teaching staff an AI assistant on WhatsApp. It answered day-to-day questions from the school's own documents: timetables, regulations, calendars, procedures, exemptions and who is responsible for what.

## Files

| File | Content |
|---|---|
| [`prompts/teacher-assistant-en.md`](prompts/teacher-assistant-en.md) | System prompt (English) with variables |
| [`prompts/teacher-assistant-ca.md`](prompts/teacher-assistant-ca.md) | System prompt (Catalan) |
| [`../taxonomies/teacher-support-topics.csv`](../taxonomies/teacher-support-topics.csv) | Topic list A–F (EN/CA) for logging and reporting |

## First messages

The teacher assistants used the same reusable template as the student agents (see [`../ai-student-agent/nudge-messages.md`](../ai-student-agent/nudge-messages.md)), with `{{school_name}}` set to "the teaching staff of …".

| Moment | `contact_reason` (EN / CA) | `support_topics` (EN / CA) |
|---|---|---|
| Launch | How's it going? / Com va? | From now on, you can count on me to help you plan your lessons, answer questions about regulations, look up administrative information or support you with anything you need. / Des d'ara, pots comptar amb mi per ajudar-te a planificar les teves classes, resoldre dubtes de normativa, consultar informació administrativa o donar-te suport amb tot allò que necessitis. |
| Launch (alternative) | My mission is to help you with whatever you need to make your day-to-day easier / La meva missió és ajudar-te en tot el que necessitis per fer el teu dia a dia més còmode | I can answer questions about timetables, procedures, regulations or how the school works, and help you get organised or prepare your lessons. / Puc resoldre dubtes sobre horaris, gestions, normativa o funcionament del centre, així com ajudar-te a organitzar-te o a preparar les teves classes. |
| Follow-up | How's everything going? / Com va tot? | My mission is to support you with whatever you need. / La meva missió és donar-te suport en tot el que necessitis. |

## Knowledge base checklist

These are the kinds of documents the two schools uploaded. Names and personal data are removed. Your list will differ.

**School-wide**
- [ ] School organisation and operating rules (in Catalonia: *NOFC*)
- [ ] Educational project, language project, coexistence plan, welcome plan, guidance plan, communication plan, relations with families
- [ ] Department rules
- [ ] Emergency, evacuation and lockdown procedures
- [ ] Floor plan

**Calendars and timetables**
- [ ] School calendar, evaluation calendar, final evaluation calendar
- [ ] Timetables per programme or group
- [ ] Timetables per teacher, and the duty (cover) rota, as plain text, one file per person or group, so the model finds the right one
- [ ] Welcome document listing which group is in which room

**Procedures**
- [ ] Assessment instructions for each management system used
- [ ] Recognition / exemption tables per programme
- [ ] Subject allocation and staff roles
- [ ] New-staff welcome presentation
- [ ] Staff instructions and a list of useful links (official portals for leave, absences, licences)

**Practical tips from the pilots**
- Add plain-text copies of PDFs that contain tables (timetables, exemption grids). One school uploaded text versions alongside the PDFs because retrieval from tables in PDFs is unreliable.
- Name files clearly by what they contain, and list them in the prompt with one line each (`{{reference_materials}}`), so the model knows which document answers which kind of question.
- Staff timetables are personal data. Agree with staff and the school's data protection officer before uploading them, and do not publish them.
