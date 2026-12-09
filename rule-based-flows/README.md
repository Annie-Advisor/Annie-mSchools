# Rule-based (deterministic) support flows

Rule-based flows were the first phase of the project (school year 2024–25) and stayed in use alongside the AI agents. The bot sends a WhatsApp message with numbered or lettered options. The student's answer selects the next message. Some answers open a support request to a named staff role.

They work well when you want:
- a high response rate to a simple "how are you doing?" check-in,
- predictable wording that staff have approved word for word,
- a clean count of how many students need help, and with what.

## Files

| Flow | English | Catalan | Purpose |
|---|---|---|---|
| Term check-in | [`en/term-check-in.json`](en/term-check-in.json) | [`ca/term-check-in.json`](ca/term-check-in.json) | Start of year or term. Studies / health and wellbeing / something else / all fine, with a second level of detail and routing. |
| Academic results check | [`en/academic-results-check.json`](en/academic-results-check.json) | [`ca/academic-results-check.json`](ca/academic-results-check.json) | After an evaluation period. Asks how results are going and routes students who are struggling. |
| End of year and graduation plans | [`en/end-of-year-plans.json`](en/end-of-year-plans.json) | [`ca/end-of-year-plans.json`](ca/end-of-year-plans.json) | Last weeks of the course. Further studies, job seeking, uncertainty about the future. |
| Help follow-up | [`en/help-follow-up.json`](en/help-follow-up.json) | [`ca/help-follow-up.json`](ca/help-follow-up.json) | Sent some days after a support request: rate the help from 1 to 5. Also includes the "message received" acknowledgement. |
| Feedback survey | [`en/feedback-survey.json`](en/feedback-survey.json) | [`ca/feedback-survey.json`](ca/feedback-survey.json) | End of pilot: satisfaction 1–4, rule-based or AI preference, continue next year, open suggestions. |
| Opening messages | [`message-templates.md`](message-templates.md) | (CA / ES / EN in one file) | Every opening message used in the pilots, anonymised, in all three languages. |

Each flow merges the versions used by different schools into one generic flow. Where schools differed, the difference is described in the flow's `notes` field.

## Flow format

The JSON files use a simple, platform-neutral tree format. It is not tied to Annie or to any vendor, so you can convert it into whatever your chatbot platform, WhatsApp provider or survey tool expects.

```jsonc
{
  "id": "term-check-in",
  "title": "Term check-in",
  "language": "en",
  "variables": ["first_name", "agent_name", "school_name"],
  "reminders": [ { "after_hours": 48, "message": "..." } ],   // sent if the student does not reply
  "notes": "...",
  "start": {                                                   // a node
    "message": "Hi {{first_name}} ... 1. ... 2. ... 3. ...",
    "fallback": "Sorry, I didn't understand. Please reply 1, 2 or 3.",
    "save_answer_as": "check_in",                              // optional: store the answer under this key
    "options": [
      {
        "match": "1",                                          // what the student types (case-insensitive, start of reply)
        "label": "I need help with my studies",
        "next": { /* another node */ }
      }
    ]
  }
}
```

A node can also have:

| Key | Meaning |
|---|---|
| `options` with `"match": "*"` | Accepts any reply. Use it for open questions such as "Please describe what you need help with", together with `save_answer_as`. |
| `support_request` | Opens a request to a human: `{ "category": "<id from taxonomies/student-support-categories.csv>", "provider": "<role>", "follow_up": "likert" }`. |
| `end` | `true` means this node closes the conversation. |

In the original platform, options were matched with regular expressions such as `^A\b`. Matching on the first character of the reply, ignoring case, is enough in practice.

## Design tips from the pilots

- **Always offer an "everything is fine" option and ask students to reply even if they don't need help.** In the AI pilot, most conversations (58%) were students saying things were fine. That is still useful data for the school, and it keeps the channel active.
- **Keep the first message short and send it on behalf of the school.** Students knew the school was behind it.
- **Send one reminder after 24–48 hours.** More than that rarely helped.
- **Write a clear fallback for each node.** Students often reply with free text instead of a letter.
- **Tell the student who will contact them** (tutor, counsellor, nurse) and that they can add details by replying.
- **If you use WhatsApp, business-initiated messages need pre-approved templates.** Only the opening message of each flow has to be a template. Once the student replies, everything after it is a normal session message. The pilots used one generic approved template with variables (`{{first_name}}`, `{{school_name}}`, `{{contact_reason}}`, `{{support_topics}}`) so that new campaigns did not need new approvals.

## Flow diagram: term check-in

```mermaid
flowchart TD
    S["Hi {{first_name}}! Can I help you with something?<br/>1 Studies · 2 Health/wellbeing · 3 Something else · 4 All fine"]
    S -->|1| ST["Studies: A Planning · B Learning difficulties · C Assignments/homework · D Other"]
    S -->|2| WB["Wellbeing: A Motivation/stress/low mood · B Bullying/loneliness/relationships · C Routines/social media/sleep · D Physical health · E Other"]
    S -->|3| OT["Describe what you need (free text)"]
    S -->|4| OK["Great, have a good week!"]
    ST --> R1["Support request → tutor / counsellor"]
    WB --> R2["Support request → counsellor / psychologist / nurse"]
    OT --> R3["Support request → tutor"]
```
