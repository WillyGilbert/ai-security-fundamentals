# AI Security Fundamentals

A standalone, offline study and reference app for securing, governing, risk-managing and auditing AI. It covers:

- **ISACA AAISM** (Advanced in AI Security Management)
- **ISACA AAIR** (Advanced in AI Risk)
- **ISACA AAIA** (Advanced in AI Audit)
- **ISACA AAIG** (Advanced in AI Governance; launches 2 February 2027)
- **IAPP AIGP** (AI Governance Professional)
- **ISC2 AI Security certification** (pilot exam; final name and launch to be announced)
- **CompTIA SecAI+** (exam CY0-001, live since 17 February 2026)
- **OWASP Top 10 for Agentic Applications (2026)** and **OWASP Top 10 for LLM Applications (2025 and 2026)**

All facts were checked against primary sources on **19 December 2026**. AAIG, ISC2 and SecAI+ details were checked on **20 December 2026**. Each framework page and case study links to its source.

> This is an independent study aid. ISACA, IAPP, ISC2, CompTIA and OWASP have not endorsed it and it has no affiliation with them. All quiz questions are original practice items, not real exam questions. The tools are learning aids, not legal advice.

## Fork and attribution

This public repository is a fork of [darrylmacleod/ai-security-fundamentals](https://github.com/darrylmacleod/ai-security-fundamentals). Credit to **Darryl MacLeod** for the original application, project structure, existing content, and AIGov data flow builder. The original `LICENSE` and `NOTICE` are retained.

The HTML application has been modified in this fork to expand the ISC2 AI Security study course, glossary, and study experience. The added lessons, examples, and practice questions are original explanatory material contributed for this fork by **Willy Gilbert with AI assistance**, based on cited public sources; they are not official ISC2 content and are not copied verbatim from those sources. The additions are distributed under the repository's Apache License 2.0.

The course maps to the [ISC2 AI Security Pilot Exam Outline](https://edge.sitecorecloud.io/internationf173-xmc4e73-prodbc0f-9660/media/Project/ISC2/Main/Media/certifications/Certs/ai/EXAMS_AI_Security_Pilot_Exam_Outline.pdf) and links to public learning references, including [IBM AI governance](https://www.ibm.com/think/topics/ai-governance), [IBM AI security](https://www.ibm.com/think/topics/ai-security), [Google SAIF controls](https://saif.google/secure-ai-framework/controls), [Google SAIF for agents](https://saif.google/secure-ai-framework/focus-on-agents), and [Google's ML Crash Course](https://developers.google.com/machine-learning/crash-course).

---

## Quick start

1. Open `ai-security-fundamentals.html` in any modern browser (Chrome, Edge, Safari or Firefox).
2. That's it. There is no install and no server, and it makes no network calls.

Your progress is saved only in that browser, in local storage. To move it to another device, use **About & sources → Export progress**, then **Import progress** on the other device.

---

## What's inside

| Area | Contents |
|---|---|
| **Dashboard** | Your progress, all seven exam outlines with domain weights and subdomains, exam facts and exam-day tips |
| **Learning modules** | 16 shared modules filterable by certification, plus an English ISC2 AI study course covering all 197 detailed outline objectives across six domains and 41 subtopics. Each domain has expanded lessons that can be opened individually, a “study next unstudied objective” flow, original objective notes and examples, saved progress, and an in-app glossary with matching flashcards. External ISC2, IBM, and Google reading is optional |
| **OWASP Agentic Top 10** | ASI01–ASI10 with scenarios, mitigations, LLM Top 10 mapping and a least-agency control checklist |
| **OWASP LLM Top 10** | 2026 edition side by side with 2025 |
| **Threats & controls** | Attack classes (NIST AI 100-2 E2025 taxonomy) with the matching controls |
| **MITRE ATLAS matrix** | The full ATLAS knowledge base (release 2026.11): 16 tactics, 137 techniques, 98 sub-techniques, 44 mitigations and 85 case studies. Search and filter by platform and maturity, then click through to descriptions, how each mitigation applies, and step-by-step attack procedures. ATLAS IDs anywhere in the app link into it |
| **Framework library** | 28 source-linked pages covering laws, risk frameworks, ISO standards and security frameworks. Each page has its issuer, status, structure, the certs that use it and the date it was checked |
| **Cert crosswalk** | Where each theme appears in AAISM, AAIR, AAIA, AAIG, AIGP and ISC2 AI Security, plus a NIST AI RMF / ISO 42001 / EU AI Act mapping |
| **Case studies** | 10 verified real-world incidents, each mapped to OWASP, ATLAS and framework items |
| **Architecture diagrams** | An LLM app that retrieves documents and calls tools, and a multi-agent system. Both mark trust boundaries and number each threat point |
| **Data flow builder** | The AIGov AI governance data flow builder. Draw an AI system's components, flows and zones (personal data, trust boundary, high-risk, human oversight), or start from a template. The Review tab flags gaps with citations to the EU AI Act, GDPR, ISO/IEC 42001 and 27001, NIST AI RMF, OWASP and Canadian privacy law. Saves, opens and exports (governance report, SVG, PNG, JSON). Desktop and tablet; on phones, use Open full screen |
| **Interactive tools** | EU AI Act classifier, AI risk scenario builder (heat map plus a register with CSV export), and a checklist for new AI uses |
| **Flashcards** | 231 glossary terms with spaced repetition (1, 3, 7, 14 and 30-day intervals) |
| **Practice quiz & mock exams** | 307 original scenario questions. Practice mode and exam mode, plus **timed mock exams for each cert, weighted by domain**, with a score per domain; the ISC2 full mock contains 160 weighted items |
| **Scenario drills** | 8 hands-on drills on prompt injection and tool abuse: indirect injection with image exfiltration, refund-tool abuse, MCP tool poisoning, a confused-deputy HR bot, a coding agent running a shell command, memory poisoning, a multi-agent payment fraud and system-prompt leakage. Find where the attack enters and where harm happens in a simulated agent trace, pick up to three controls, then replay the attack. The debrief scores you out of 5, labels each control as deterministic, probabilistic or detective, and maps the drill to OWASP and MITRE ATLAS |
| **Study plans & cheat sheets** | A six-week plan and a printable one-page cheat sheet for each cert |
| **Glossary** | A searchable version of the 231 terms |

### Frameworks covered

- **Laws and regulation:**
  - EU AI Act, as amended by the Digital Omnibus, Reg. (EU) 2026/1744
  - GDPR
  - EU Product Liability Directive 2024/2853
  - Council of Europe AI Convention
  - Canada, including OSFI E-23 and Québec Law 25
  - US federal and state, including Colorado SB 26-189
  - Asia: Korea, China and Japan
- **Risk and governance:**
  - NIST AI RMF, all 19 categories
  - NIST AI 600-1
  - OECD AI Principles
  - Model risk management
  - IIA AI Auditing Framework
  - Singapore Model AI Governance Framework for Agentic AI
- **Standards:** ISO/IEC 42001 (including all 38 Annex A controls), 22989, 23894, 42005, 42006 and 27090.
- **Security:**
  - NIST AI 100-2
  - MITRE ATLAS (release 2026.11; full interactive matrix)
  - OWASP LLM and Agentic Top 10s
  - NIST Cyber AI Profile and SP 800-53 overlays
  - NIST SP 800-218A
  - CSA AI Controls Matrix v1.1
  - CSA MAESTRO
  - Google SAIF
  - NCSC/CISA secure AI guidelines
  - ETSI TS 104 223
  - AI Data Security guidance (May 2025)

---

## Keyboard shortcuts

| Where | Keys |
|---|---|
| Flashcards | `Space` flip · `←` / `→` move · `K` know it · `L` still learning |
| Quiz and mock exams | `1`–`4` answer · `Enter` next |

---

## Notes and limitations

- **AAIG** launches on 2 February 2027. ISACA has not yet published its exam content outline, question count, domain weights or scoring. The app uses its three named practice areas: AI Enterprise Governance; Data and AI Architecture Principles; and AI Enterprise Integration and Performance Monitoring. Mock exams assume 90 questions in 150 minutes (the beta exam's time) and split them evenly across the three areas. The topics listed under each area come from ISACA's area descriptions and published training outlines, not an official outline.
- **ISC2 AI Security** uses the Pilot Exam Outline effective 26 October 2026: 6 domains (10/17/19/18/19/17%), 160 items in 3 hours, linear. ISC2 will announce the name, pricing and launch after the pilot.
- **AIGP domain weights** are approximate. They are derived from the question ranges in Body of Knowledge v2.1 (effective 2 February 2026).
- **AAISM question count and timing** come from training-provider summaries, because ISACA's public pages don't state them. Confirm with ISACA, IAPP or ISC2 before booking.
- **Mock exam length:** half-length mocks are fully weighted by domain for all seven certs. Full-length mocks for the ISACA and IAPP certifications remain shorter than their real exams because the question bank is smaller (78–88 items). The ISC2 mock contains 160 weighted items, matching the pilot format. The SecAI+ full mock contains 59 multiple-choice questions in 59 minutes; the real exam also includes performance-based tasks. The app reports when a domain is short.
- **Regulatory dates change.** Check the "checked" date on each framework page against the linked source.

---

### Updating the data flow builder

Edit `src/AIGov.html` and test it on its own. Then regenerate `07d-aigov.js`, which wraps the HTML as a JavaScript string, and rebuild. Any `</` in the HTML must be written as `<\/` inside the string, or the page breaks. The generator below does this:

```bash
python3 -c "import json;h=open('AIGov.html').read();t=open('07d-aigov.js').read();i=t.index('const AIGOV_HTML=');j=t.index(';\nfunction builder');open('07d-aigov.js','w').write(t[:i]+'const AIGOV_HTML='+json.dumps(h,ensure_ascii=False).replace('</','<\\/')+t[j:])"
```

### Updating MITRE ATLAS

When MITRE publishes a new release, download `dist/v6/ATLAS-<version>.yaml` from [mitre-atlas/atlas-data](https://github.com/mitre-atlas/atlas-data). Then regenerate the data file and rebuild:

```bash
python3 -I atlas-gen.py ATLAS-<version>.yaml 03d-atlas-data.js
```

The script stops if MITRE changes the set of tactics. If that happens, update the tactic order at the top of `atlas-gen.py`.

---

## Third-party content

- **AIGov data flow builder** is the repository author's own work. It is included unmodified and covered by this repository's licence.
- **MITRE ATLAS** data is © 2021–2026 MITRE and is used under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). The data is unmodified apart from format conversion. Each ATLAS page in the app links back to atlas.mitre.org.
- OWASP Top 10 lists are © OWASP Foundation (CC BY-SA 4.0). Names of laws, standards and frameworks belong to their issuers.

---

## Licence

Licensed under the [Apache License, Version 2.0](LICENSE). See [NOTICE](NOTICE) for attributions.

---

## Privacy

All data stays in your browser: completed modules, flashcard schedule, quiz history, scenario drill scores, risk register and theme. Nothing is sent anywhere. **Reset all progress** on the About page clears it.

---

## Editing and rebuilding

The app is built from source parts in `src/`. Edit those, then rebuild:

```bash
cd src
cat 01-head.html 03-reference.js 03b-frameworks.js 03c-frameworks2.js 03d-atlas-data.js 02-certs-modules.js 02b-newcerts.js 02c-secai.js \
    04-glossary.js 05-quiz.js 05b-quiz2.js 05c-quizfix.js 05d-quiz3.js 05e-quiz4.js 05f-quiz5.js \
    07-features.js 07b-newcerts.js 07c-atlas.js 07d-aigov.js 07e-drills.js 07f-secai.js 06-app.js \
    > ../ai-security-fundamentals.html
```

| File | Holds |
|---|---|
| `01-head.html` | HTML shell, CSS (dark and light themes, mobile and print styles), sidebar navigation |
| `03-reference.js` | OWASP Agentic and LLM lists, threats, EU AI Act tiers and timeline, crosswalk |
| `03d-atlas-data.js` | MITRE ATLAS data, generated from MITRE's official release by `atlas-gen.py` |
| `03b-frameworks.js`, `03c-frameworks2.js` | Framework library pages, NIST AI RMF categories, ISO 42001 Annex A, ATLAS tactics |
| `02-certs-modules.js` | Cert outlines and exam facts, the 16 learning modules |
| `02b-newcerts.js` | AAIG and ISC2 AI Security outlines, module lenses and crosswalk columns |
| `02c-secai.js` | CompTIA SecAI+ (CY0-001) outline, module lenses and crosswalk column |
| `04-glossary.js` | Glossary and flashcard terms |
| `05-quiz.js`, `05b-quiz2.js`, `05d-quiz3.js`, `05e-quiz4.js`, `05f-quiz5.js` | Question bank (`{q, o[4], a, e, c[], t}`) |
| `05c-quizfix.js` | Revised options that keep the correct answer from standing out by length |
| `07-features.js` | Case studies, mock exam logic, tools, diagrams, study plans, spaced repetition |
| `07e-drills.js` | Scenario drills: the control catalog, the 8 drills (trace, entry and harm lines, attack chain, ideal controls, OWASP and ATLAS mappings) and the drill player. Each attack step lists the controls that `stop` it, those that `maybe` catch it, and those that `detect` it |
| `07d-aigov.js` | The AIGov data flow builder, embedded unmodified and run in its own frame. Regenerate it from `AIGov.html` if you change the tool |
| `07c-atlas.js` | ATLAS matrix explorer and the auto-linking of ATLAS IDs |
| `07b-newcerts.js` | Mock exam mapping, study plans and cheat sheets for AAIG and ISC2 AI Security |
| `07f-secai.js` | Mock exam mapping, study plan and cheat sheet for SecAI+ |
| `06-app.js` | Helpers, state, router and views. **Must be last**, because it starts the app |

Load order matters:
- `03b` and `03c` must come before `02`, which reads `FRAMEWORKS` when it loads.
- `02b` must come after `02`, and `07b` after `07`.
- `06-app.js` must come last.

When you add questions, give each one a `t` (module id) and a `c` (certs) value. This puts it in the right exam domain for mock exams; `05e-quiz4.js` adds `AAIG` and `ISC2AI` tags to existing questions by rule, and `05f-quiz5.js` adds `SECAI`. Keep the four options similar in length.
