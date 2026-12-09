# Nudge messages for AI student agents (EN / CA)

In the pilots, students almost never started conversations on their own. Use clustered heavily around the days a nudge was sent. **The nudge calendar is part of the intervention design, not an afterthought.**

All messages are anonymised. Placeholders: `{{first_name}}`, `{{agent_name}}`, `{{school_name}}`.

> **Privacy wording:** some schools told students "nobody will read our conversations" or "our conversations are private". Only say what is true for your setup. If staff can read conversations, or if a safety situation triggers a referral, say so honestly, e.g. "Our conversations are confidential. I only share something with a teacher if you ask me to, or if I think you could be in danger."

---

## 1. One reusable template

Most schools used one approved WhatsApp template and changed only two variables per campaign. Doing it this way means you need only one template approval from Meta.

**EN**
```
Hi {{first_name}}!
I'm {{agent_name}}, the support bot of {{school_name}} 🤖. {{contact_reason}}.
Would you like to talk, or is there anything I can help you with?
{{support_topics}}
You can also tell me in your own words what you'd like to talk about. 😊
```

**CA**
```
Hola, {{first_name}}!
Soc {{agent_name}}, el bot de suport de {{school_name}} 🤖. {{contact_reason}}.
Vols que parlem o hi ha res en què pugui ajudar-te?
{{support_topics}}
També pots dir-me amb les teves pròpies paraules de què t'agradaria parlar. 😊
```

### `{{contact_reason}}` and `{{support_topics}}` by moment of the year

| Moment | `contact_reason` (EN / CA) | `support_topics` (EN / CA) |
|---|---|---|
| **Welcome** (first contact) | From now on, you can talk to me and ask me anything you need / A partir d'ara, pots parlar amb mi i preguntar-me tot el que necessitis | Our conversations are confidential and my mission is to help you with whatever you need. / Les nostres converses són confidencials i la meva missió és ajudar-te amb tot el que necessitis. |
| **Welcome with options** | (same) | Please reply with one option: A. Studies. B. Work and careers. C. Emotional wellbeing. D. Everything is fine, or I already get the support I need. / Si us plau, respon una opció: A. Estudis. B. Món laboral. C. Benestar emocional. D. Tot va bé o ja rebo el suport que necessito. |
| **Before evaluations** | How's the course going? Do you need help with the evaluation exams? / Com va el curs? Necessites ajuda amb els exàmens d'avaluació? | I can help you study, get organised, improve your results or sort out admin questions. / Puc ajudar-te a estudiar, a organitzar-te, a millorar els resultats o a resoldre dubtes administratius. |
| **Pre-evaluation** | How are you? / Com estàs? | I'd like to know how the pre-evaluation is going and whether you'd like help getting organised or with any questions. / M'agradaria saber com portes la preavaluació i si vols que t'ajudi a organitzar-te o a resoldre dubtes. |
| **End-of-term review** | I'd like to know how this term went for you. How did it go? / M'agradaria saber com valores aquest trimestre. Com t'ha anat? | My mission is to support you with whatever you need. / La meva missió és donar-te suport en tot el que necessitis. |
| **After a holiday** | I hope you had a good holiday / Espero que hagis passat unes bones vacances | I can help you with your subjects, improving your results, questions or your wellbeing. / Puc ajudar-te amb les assignatures, a millorar resultats, a resoldre dubtes o amb el teu benestar. |
| **Start of a new term** | Now that the term is starting, it's important to sort out any questions you have / Ara que comença el trimestre, és important que resolguis els dubtes que tinguis | (as above) |
| **Emotional wellbeing check** | I'd like to know how you're feeling emotionally / M'agradaria saber com estàs emocionalment | It's really important to me that you're well, and to support you with whatever you need. / Per mi és molt important que estiguis bé, i donar-te suport en tot el que necessitis. |
| **Guidance (final year)** | I'd like to know how you see your future. Have you decided what you'll do when you finish this stage? / M'agradaria saber com veus el teu futur. Ja has decidit què faràs quan acabis aquesta etapa? | I'm here to guide you and help you find the option that fits you best and motivates you most. / Estic aquí per orientar-te i ajudar-te a trobar l'opció que millor encaixa amb tu i la que més et motiva. |
| **General follow-up** | How's everything going? / Com va tot? | Remember you can write to me whenever you need. / Recorda que em pots escriure sempre que ho necessitis. |
| **End of year** | There's very little time left until the end of the year / Ja falta molt poc perquè acabi el curs | I hope you have a great final stretch! / Espero que tinguis una molt bona recta final! |
| **Language practice** | My mission is to help students learn {{languages}} / La meva missió és ajudar l'alumnat a aprendre {{languages}} | Which language would you like to improve? Shall we practise? / Quin idioma vols millorar? Vols que practiquem? |
| **Survey link** | Please click this link and answer the survey about {{topic}}: {{link}}. When you're done, tell me how you are! / Si us plau, fes clic en aquest enllaç i respon l'enquesta sobre {{topic}}: {{link}}. Quan hagis acabat, explica'm com estàs! | Remember to answer before {{date}}. / Recorda respondre l'enquesta abans del dia {{date}}. |

---

## 2. Introduction message for adult education

Explains what the agent is for before the first conversation.

**EN**
```
Hi {{first_name}}!

I'm {{agent_name}}, the support bot of your centre. I'm here to help you with any questions about academic guidance, and to find information about the different courses and programmes {{school_name}} takes part in.

I can also help you find local services that might be useful to you, and help you choose what to study after your course at {{school_name}}. Is there anything you'd like to know?
```

**CA**
```
Hola {{first_name}}!

Soc {{agent_name}}, el bot de suport del teu centre. Estic aquí per ajudar-te a resoldre els dubtes que puguis tenir pel que fa a orientació acadèmica i a trobar la informació dels diversos estudis i programes en què participa {{school_name}}.

També et puc ajudar a trobar alguns serveis del municipi que et poden ser d'utilitat, així com ajudar-te en la tria d'estudis posteriors als que hagis cursat a {{school_name}}. Hi ha alguna cosa que necessitis saber?
```

---

## 3. Nudges written in the school's voice

One lower secondary school wrote nudges as "we, the school" rather than as the bot. They read as an invitation from staff. Three-message series for the last term:

**EN**
```
(1) 👋 Hi! We're {{school_name}}, and this is {{agent_name}}, our support bot for students. 🤖
We know the Easter holidays are nearly over, and this can be a good moment to stop for a second and think about how you're doing.
Fancy chatting with the bot? It helps us know more so we can support you better in the last part of the year.
It's quick, confidential and it might help you!

(2) 👋 Hey! It's {{school_name}}, reminding you that {{agent_name}} is active! 🤖
We're in the final stretch and we know questions, nerves or just wanting to switch off can come up.
If you want to talk about how it's going, how you feel, or if you need a hand, {{agent_name}} is here to listen.
And it helps us help you better. 😉

(3) 👋 Hi! Last reminder from {{agent_name}} before the end of the year! 🤖
We know these last weeks can be intense, so if you want to share how you're doing or you need a resource, you can talk to the bot.
It only takes two minutes and helps us improve the support we offer now and next year.
Thanks for being part of {{school_name}}! 💙
```

**CA**
```
(1) 👋 Hola! Som {{school_name}} i aquest és el bot {{agent_name}}, pensat per donar suport a l'alumnat. 🤖
Sabem que les vacances de Setmana Santa estan a punt d'acabar, i pot ser un bon moment per parar un moment i pensar com estàs.
T'animes a parlar amb el bot? Ens ajuda a tenir més informació per acompanyar-te millor en el tram final del curs.
És ràpid, confidencial i pot ajudar-te!

(2) 👋 Ei! Som {{school_name}} i et recordem que tens el bot {{agent_name}} actiu! 🤖
Estem en plena recta final i sabem que poden aparèixer dubtes, nervis, o simplement ganes de desconnectar.
Si vols parlar de com et va, de com et sents o si necessites un cop de mà, {{agent_name}} és aquí per escoltar-te.
I ens ajuda a nosaltres a ajudar-te millor. 😉

(3) 👋 Hola! Últim recordatori del bot {{agent_name}} abans d'acabar el curs! 🤖
Sabem que aquestes últimes setmanes poden ser intenses, així que si vols compartir com estàs o necessites algun recurs, pots parlar amb el bot.
Només són dos minuts i ens serveix per millorar el suport que t'oferim ara i també de cara al curs vinent.
Gràcies per formar part de {{school_name}}! 💙
```

---

## 4. Information reminder (key dates)

Used by an adult education centre to remind students about pre-registration and access-exam deadlines. The template has a header and up to eight lines, so a list of dates fits in one approved template.

**EN**
```
Hi {{first_name}}!
I'm {{agent_name}}, the support bot 🤖!
My mission is to help you with whatever you need.
{{contact_reason}}

{{line_1}}
{{line_2}}
...
{{line_8}}

We can also talk about anything you like. 😊
```

**CA**
```
Hola, {{first_name}}!
Soc {{agent_name}}, el bot de suport 🤖!
La meva missió és ajudar-te en tot el que necessitis.
{{contact_reason}}

{{line_1}}
{{line_2}}
...
{{line_8}}

També podem parlar del que vulguis. 😊
```

Example filling (EN): `contact_reason` = "Here's the calendar for the access exams to higher-level vocational training. Registration is online." Lines = registration period, fee deadline, provisional list date, documentation period, final list date, exam dates, provisional results, final results, link to the official information page.

---

## 5. Example annual calendar

Based on a lower secondary school in 2025–26, which ran 10 campaigns mixing AI nudges and rule-based check-ins. Campaigns 4–10 follow the school's actual sequence. Campaigns 1–3 are a suggested start for the year.

| # | When | Type |
|---|---|---|
| 1 | Start of year | Rule-based term check-in |
| 2 | First pre-evaluation | AI nudge, "Pre-evaluation" |
| 3 | End of term 1 | Rule-based check-in |
| 4 | Second pre-evaluation | AI nudge, "Pre-evaluation" |
| 5 | End of term 2 | AI nudge, "End-of-term review" |
| 6 | Spring, 3rd year only | AI nudge, "Emotional wellbeing check" |
| 7 | Spring, 4th year only | AI nudge, "Guidance (final year)" |
| 8 | Late spring | AI nudge, "General follow-up" |
| 9 | End of term 3 | AI nudge, "End-of-term review" |
| 10 | Last week | AI nudge, "End of year" + feedback survey |

Target nudges at specific year groups when the topic is specific (wellbeing for one year, guidance for the final year). Space them at least two weeks apart.
