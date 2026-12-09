# mSchools: Chatbot and AI agent student support (open materials)

This project was developed to create a low-threshold support channel for students in secondary schools, with the aim of addressing preventable issues that lead to dropout.
This project includes open templates, prompts, taxonomies and research findings from the 2024–2026 project that offered secondary school students, adult learners and teachers in Catalonia low-threshold support through WhatsApp.

The project was carried out by [Annie Advisor](https://annieadvisor.com) as part of the [mSchools Lab](https://mschools.com/challenge/mschools-lab) challenge, a programme of the **Mobile World Capital Barcelona Foundation**, and several participating schools who graciously gave their time to the project.

This repository is meant for anyone who wants to reuse the findings of the project to run a similar intervention, even on a different technolical stack. The intended use is for schools, education authorities, researchers and edtech teams.

All templates and prompts have been anonymised to protect the privacy of the participants. Where several schools used similar interventions, they have been merged into a generic template that you can reuse and remix.

---

## What's in the repository

```
.
├── README.md                     ← you are here
├── LICENSE                       CC BY-NC-SA 4.0
│
├── docs/
│   └── intervention-model.md     The intervention step by step: preparation worksheet,
│                                 testing, nudge campaigns, follow-up, evaluation, findings
│
├── rule-based-flows/             Phase 1: deterministic WhatsApp check-ins
│   ├── README.md                 Flow format, design tips, diagram
│   ├── message-templates.md      All opening messages (CA / ES / EN)
│   ├── en/                       Flows in English (JSON)
│   │   ├── term-check-in.json
│   │   ├── academic-results-check.json
│   │   ├── end-of-year-plans.json
│   │   ├── help-follow-up.json
│   │   └── feedback-survey.json
│   └── ca/                       The same flows in Catalan
│
├── ai-student-agent/             Phase 2: LLM-based student support agent
│   ├── README.md                 Architecture, how to assemble, testing
│   ├── nudge-messages.md         First messages, contact reasons by moment, annual calendar (EN / CA)
│   ├── tools.json                Function definitions: log_topic, create_support_request
│   └── prompts/
│       ├── en/                   00-base + modules 01–07 (English)
│       └── ca/                   The same in Catalan
│
├── ai-teacher-assistant/         Phase 3: LLM-based assistant for teaching staff
│   ├── README.md                 First messages, knowledge base checklist
│   └── prompts/                  teacher-assistant-en.md, teacher-assistant-ca.md
│
├── taxonomies/                   Classification and routing structures
│   ├── README.md                 Providers, request modes, follow-up types
│   ├── conversation-themes.csv   13 themes (with spring 2025 pilot counts)
│   ├── student-support-categories.csv   52 categories → theme → default provider
│   └── teacher-support-topics.csv       Teacher topics A–F
│
└── articles/
    └── README.md                 Published article: citation, link, summary
```

## Where to start

| If you want to… | Read |
|---|---|
| Understand the whole intervention and plan your own | [`docs/intervention-model.md`](docs/intervention-model.md) |
| Run simple WhatsApp check-ins without AI | [`rule-based-flows/`](rule-based-flows/) |
| Build an AI support agent for students | [`ai-student-agent/`](ai-student-agent/) |
| Build an AI assistant for teachers | [`ai-teacher-assistant/`](ai-teacher-assistant/) |
| Classify and route support needs | [`taxonomies/`](taxonomies/) |
| Read the research results | [`articles/`](articles/) |

## The project in brief

| Phase | When | Who | What |
|---|---|---|---|
| 1. Rule-based check-ins | 2024–25 | Students in lower secondary (ESO), vocational and adult education | WhatsApp messages with numbered options. Answers that showed a need opened a request to a tutor, counsellor, psychologist or nurse. |
| 2. AI student agents | Spring 2025 pilot (5 schools, 363 students), continued 2025–26 | Students aged 14+ and adult learners | Each school co-designed a GPT-4o-based agent: its scope, limits, documents and referral pathways. Students were invited through 3–4 nudge messages per semester. |
| 3. AI teacher assistant | 2026 | Teaching staff of 2 schools | An assistant that answers questions about timetables, regulations, calendars and procedures from school documents. |

Key findings from the spring 2025 pilot ([full article](articles/)):
- Between about one in five and one in two students per school engaged with the agent. Activity peaked on the days nudges were sent.
- 58% of conversations were "everything is OK". The most common specific needs were life plans and career (8.0%), study planning (5.8%), and psychological well-being (4.1%).
- 3.6% of students asked for human support on average. That is fewer than with rule-based bots.
- 52.5% of students wanted to continue using the agent. Satisfaction varied between schools.

## Languages

Templates and prompts are in **English** and **Catalan**, the language used in the pilots. Spanish versions are included for the messages that existed in Spanish. Placeholders use `{{double_braces}}`: `{{first_name}}`, `{{agent_name}}` (the bot was called "Annie" in the pilots), `{{school_name}}`, etc.

## Using these materials responsibly

- **Run a data protection impact assessment** before processing student data. Inform students and, for minors, families.
- **Keep humans in the loop.** The agent refers students to staff and does not replace them. Make sure someone receives and acts on every request, including during holidays.
- **Test with your staff and students** before launch, including safety scenarios (bullying, self-harm). See the testing section in [`ai-student-agent/README.md`](ai-student-agent/README.md).
- **Be honest about confidentiality** in every message to students.
- Follow your school's existing child protection and emergency protocols. A bot does not replace them.

## License

Except where otherwise noted, this repository is licensed under the
**[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/)**. See [`LICENSE`](LICENSE).

You are free to **share** and **adapt** these materials under the following terms:
- **Attribution:** give appropriate credit (see below), link to the license, and indicate if changes were made.
- **NonCommercial:** you may not use the material for commercial purposes.
- **ShareAlike:** if you remix, transform or build upon the material, you must distribute your contributions under the same license.

The published article linked in [`articles/`](articles/) is licensed separately by the journal under CC BY-NC-ND 4.0.

### Suggested attribution

> mSchools Lab by the Mobile World Capital Barcelona Foundation. Licensed under CC BY-NC-SA 4.0.

To cite the research, see [`articles/README.md`](articles/README.md).

## Acknowledgements

We thank the teachers, counsellors, school leaders and students of the participating schools in Catalonia, who co-designed and tested every part of this work, and the mSchools team at Mobile World Capital Barcelona Foundation.

## Contact

Annie Advisor: annie@annieadvisor.com
