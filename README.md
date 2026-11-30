# ⚖️ NyaySaathi 2.0
### An AI-powered legal companion — from your first conversation to a lawyer-ready case.

## ▶️ [WATCH THE DEMO VIDEO](https://youtu.be/5yU9Otp08-U)

### [🌐 Live Demo](https://nyay-saathi-wine.vercel.app/) · [📊 Pitch Deck / PPT](https://drive.google.com/file/d/1Nf-NY2Aee4ufAikEvt-I5TT_yC6j59Fb/view?usp=drivesdk) · [💻 Source Code](https://github.com/itsZaid05/NYAYSAATHI-2.0)

[![Watch the NyaySaathi demonstration](https://img.youtube.com/vi/5yU9Otp08-U/hqdefault.jpg)](https://youtu.be/5yU9Otp08-U)

> **People should not have to understand the legal system before they can ask for help.**
>
> NyaySaathi brings supportive AI intake, legal-intelligence workflows, evidence preparation, document drafting, and consent-based lawyer handoff into one connected experience.

---

## Why we built NyaySaathi

The inspiration came from real situations around us.

A classmate stayed silent after being bullied. A family member faced threats from someone impersonating a police officer. A neighbour ordered a phone online and received an empty box, without knowing which evidence to collect. People experiencing harassment or abuse hesitated to report it because they feared the process or did not understand their options.

Within families, even a basic legal question often means searching for someone who knows what to do. When people travel, study, or work abroad, an unfamiliar legal system can make that uncertainty even greater.

These experiences revealed a recurring problem:

**People often do not know where to begin.**

NyaySaathi was created to help them explain their situation, organise what matters, and approach the next step with greater clarity.

## What is NyaySaathi?

**NyaySaathi is an AI-powered legal assistance platform designed to turn an unstructured account of a legal problem into an organised, understandable, and actionable preparation workflow.**

Its broader product design combines:

- Empathetic, multilingual AI intake.
- Issue identification and jurisdiction-aware legal retrieval.
- Risk-level assessment and preparation readiness.
- Evidence analysis and document organisation.
- Story-mode explanations and case comparison.
- Automatic case summaries and lawyer-ready handouts.
- Intake-based document generation, including a broader proposed FIR and bail-drafting workflow.
- Consent-controlled lawyer connection and case handoff.

**The current implementation focuses on Indian consumer disputes.** FIR and bail drafting, broader legal-risk assessment, verified lawyer matching, and international legal coverage belong to the wider project scope and require further implementation and validation.

## The user journey

```text
Describe the problem in everyday language
                    ↓
AI intake and personalised follow-up questions
                    ↓
Identify issues, facts, dates, and missing information
                    ↓
Retrieve approved legal sources
                    ↓
Review explanations, evidence gaps, and readiness
                    ↓
Prepare documents and an automatic case handout
                    ↓
Download a structured PDF case packet
                    ↓
Share with a lawyer account through explicit consent
```

## Product features

### 💬 1. Empathetic AI intake

NyaySaathi starts with a conversation.

Users can explain what happened in everyday English or Hindi. The intake workflow helps identify relevant parties, events, concerns, and missing details without requiring legal terminology.

Gemini-assisted understanding supports multiple issues within one narrative and generates follow-up questions based on the information provided.

### 🧠 2. Legal issue identification

The platform structures the conversation into:

- User-reported facts.
- Relevant parties and their roles.
- Dates and events.
- Potentially related issues.
- Supporting evidence.
- Unresolved questions.

Missing information remains unknown rather than being filled with invented facts.

### ⚠️ 3. Risk-level assessment and readiness

The broader project includes **qualitative risk-level assessment**: helping users recognise urgency, evidentiary weaknesses, contradictions, and procedural concerns that may need professional attention.

The current implementation provides **preparation readiness**:

| Indicator | Meaning |
|---|---|
| **Strong** | The available preparation material is comparatively complete. |
| **Partial** | Useful information exists, with important gaps remaining. |
| **Needs information** | Further facts or supporting material are needed. |

Readiness measures preparation completeness. It is not a prediction of success, a legal-merits score, or a substitute for professional risk assessment.

### 📚 4. Hybrid RAG and legal intelligence

NyaySaathi’s retrieval architecture combines lexical search and optional semantic embeddings to find relevant passages from an approved knowledge base.

The legal-intelligence workflow is designed to connect explanations to:

- Identifiable legal sources.
- Relevant provisions and quotations.
- Jurisdiction and version information.
- Supporting facts from the user’s account.

**Source integration status:** the retrieval pipeline and offline importer exist, but the Indian legal corpus still requires approved provenance, version, and reuse review. Authentic-source-grounded analysis remains gated until reviewed material is admitted.

### 🔍 5. Case comparison

The project design supports comparison between a user’s circumstances and relevant legal material.

The current demonstration uses **clearly labelled fictional scenarios**. Authentic precedent comparison requires independently validated, appropriately reusable judgments with genuine citations and source URLs.

Fictional scenarios are never presented as real court decisions.

### 📖 6. Story-mode guidance

Story mode explains complex concepts through realistic fictional narratives.

Instead of presenting only technical terminology, it helps users understand the questions, evidence, and possible preparation steps that arise in a comparable situation.

These stories explain concepts; they do not predict the user’s outcome or create an exemption from legal and professional obligations.

### 📎 7. Evidence guidance and document analysis

NyaySaathi helps users identify and organise material such as:

- Invoices and payment records.
- Order confirmations.
- Screenshots and advertisements.
- Warranty documents.
- Support conversations.
- Complaint correspondence.
- Service or inspection records.

The implementation supports PDF and text extraction, with image OCR when Tesseract is installed. It also provides missing-information prompts and limited consistency checks.

Document extraction does not authenticate the uploaded material.

### 🗓️ 8. Automatic timelines and case summaries

Long conversations are converted into a structured account of:

- What happened.
- When events occurred.
- Who was involved.
- What the user has already tried.
- What evidence is available.
- Which questions remain unanswered.

Users can review and correct the information before using it in documents or sharing it.

### 📋 9. Automatic lawyer-ready handout

NyaySaathi automatically assembles available case information into a structured handout and case packet.

The preparation material can include:

- Case summary.
- Chronological timeline.
- User-reported facts.
- Evidence inventory.
- Missing-information checklist.
- Draft representations.
- Available references and disclosed source gaps.

This gives a lawyer a clearer starting point and reduces the need for the user to reconstruct the entire narrative during handoff.

### 📝 10. AI intake–based document generation

The document workflow uses structured intake information to prepare editable drafts.

**Implemented consumer-preparation documents include:**

- Seller representations.
- Refund requests.
- Grievance summaries.
- Event chronologies.
- Evidence inventories.
- Lawyer briefs.

**The broader project scope includes automatic preparation of complaint/FIR drafts, bail-application drafts, and other legal documents based on AI intake.** Those criminal-law drafting workflows are not implemented in the current consumer-focused build.

Draft generation is separate from official filing. FIR-related material requires appropriate police procedures, and bail applications require jurisdiction-specific legal review and court procedures.

### 📄 11. PDF case-preparation packet

Users can download an organised PDF containing their available preparation material.

The packet brings the narrative, timeline, evidence information, and documents together in a format suitable for review and consent-based sharing.

### 🤝 12. Lawyer connection and handoff

The current demonstration includes:

- A separate demo lawyer role.
- Explicit user consent before sharing.
- A lawyer inbox.
- Receipt acknowledgement.
- Revocation of shared access.

Automatic preparation of a handout does not mean automatic disclosure of private information.

The wider product vision includes verified professional onboarding and matching by relevant factors such as case type, location, language, and affordability. Demo accounts are not represented as verified practising advocates.

### 🌐 13. Jurisdiction-aware assistance

The initial implementation focuses on India and consumer disputes.

The architecture maintains provider interfaces for future jurisdiction-specific retrieval. Expansion to the UK, US, Europe, and other regions requires separate source permissions, legal review, and evaluation.

### 🔐 14. Privacy-conscious case handling

The current demonstration includes consent controls, persistent case ownership, role checks, protected downloads, sharing records, bounded uploads, retention controls, and deletion.

Use fictional identities and synthetic documents for demonstrations. Real confidential-user processing remains disabled pending appropriate privacy, security, and provider-terms review.

## Architecture

```text
EXISTING NYAYSAATHI INTERFACE
              │
              ▼
     FASTAPI ORCHESTRATOR
              │
              ▼
 CONSENT + JURISDICTION CONTROLS
              │
              ▼
 GEMINI-ASSISTED STRUCTURED INTAKE
              │
              ▼
 FACTS + TIMELINE + CASE STATE
              │
              ▼
     APPROVED-SOURCE RETRIEVAL
       │                  │
       ▼                  ▼
 LEXICAL SEARCH     SEMANTIC SEARCH
       │                  │
       └────────┬─────────┘
                ▼
       SOURCE AND CLAIM CHECKS
                │
                ▼
     STRUCTURED CASE PREPARATION
                │
      ┌─────────┼──────────┐
      ▼         ▼          ▼
  CASE UI    DOCUMENTS   PDF PACKET
                           │
                           ▼
                 CONSENT-BASED HANDOFF
```

## Technology stack

| Layer | Technology |
|---|---|
| Frontend | Existing HTML, CSS, and JavaScript interface |
| Backend | FastAPI and Python |
| AI understanding | Gemini API |
| Structured validation | Pydantic |
| Case persistence | SQLite |
| Lexical retrieval | SQLite FTS5 |
| Semantic retrieval | Optional Gemini embeddings |
| OCR | Tesseract, when installed |
| PDF generation | HTML templates and WeasyPrint |
| Handoff | Role-controlled demo lawyer workflow |

Retrieval supplies context to the model; it does not mean that Gemini was trained or fine-tuned on the retrieved documents.

## Legal sources and responsible data use

Official starting points include:

- [India Code](https://www.indiacode.gov.in/)
- [National Consumer Helpline](https://consumerhelpline.gov.in/)
- [e-Jagriti](https://e-jagriti.gov.in/)
- [NALSA](https://nalsa.gov.in/)
- [The National Archives — Find Case Law](https://caselaw.nationalarchives.gov.uk/)

Source admission requires authentic provenance, exact text, version and applicability information, reviewer details, and documented permissions for the intended uses.

The offline import workflow allows reviewed documents to be added without rebuilding the RAG pipeline.

The legacy 306-record dataset is quarantined under `synthetic_demo/` and is not treated as verified precedent.

## UK case-law licence and relevant experience

### The National Archives licence

**The project author has obtained a licence from The National Archives for UK case-law use.**

This supports the project’s work towards licensed, jurisdiction-aware legal retrieval. The UK provider remains disabled while the applicable licence conditions and integration requirements are documented and reviewed.

The UK licence does not establish permission to use Indian legal materials or imply government endorsement of NyaySaathi.

### Legal AI benchmarking experience

**The project author is also working with a San Francisco–based startup in the legal AI benchmarking domain.**

This provides relevant experience with legal AI evaluation and the importance of testing accuracy, grounding, and reliability. It is author background rather than a claim of institutional endorsement of this application.

## Explore the demonstration

### [▶️ Watch the video](https://youtu.be/5yU9Otp08-U)

### [🌐 Open the deployed demo](https://nyay-saathi-wine.vercel.app/)

Use a fictional consumer dispute, for example:

> “I bought a laptop online. It keeps freezing, the advertised warranty differs from what support now says, and the seller closed my refund request. I have the invoice, listing screenshots, and support emails. What should I organise before escalating this?”

Explore:

1. AI intake and follow-up questions.
2. Extracted facts and timeline.
3. Multiple concerns within the same dispute.
4. Missing information and evidence guidance.
5. Fictional story mode.
6. Preparation readiness.
7. Editable consumer documents.
8. The PDF case-preparation packet.
9. Explicitly consented demo lawyer handoff.

Live AI depends on backend credentials, model availability, and provider access. Official-source limitations must remain visible when approved material is unavailable.

## Setup and documentation

The development implementation is available on:

[`feature/generalized-consumer-analysis`](https://github.com/itsZaid05/NYAYSAATHI-2.0/tree/feature/generalized-consumer-analysis)

| Guide | Link |
|---|---|
| Windows / PyCharm | [Setup instructions](https://github.com/itsZaid05/NYAYSAATHI-2.0/blob/feature/generalized-consumer-analysis/docs/WINDOWS_PYCHARM.md) |
| macOS / Safari | [Setup instructions](https://github.com/itsZaid05/NYAYSAATHI-2.0/blob/feature/generalized-consumer-analysis/docs/MAC_SAFARI.md) |
| Architecture | [Solution explained](https://github.com/itsZaid05/NYAYSAATHI-2.0/blob/feature/generalized-consumer-analysis/docs/SOLUTION_EXPLAINED.md) |
| Demonstration | [Demo script](https://github.com/itsZaid05/NYAYSAATHI-2.0/blob/feature/generalized-consumer-analysis/docs/DEMO_SCRIPT.md) |
| Feature status | [Feature matrix](https://github.com/itsZaid05/NYAYSAATHI-2.0/blob/feature/generalized-consumer-analysis/docs/FEATURE_MATRIX.md) |
| Testing | [Recorded test report](https://github.com/itsZaid05/NYAYSAATHI-2.0/blob/feature/generalized-consumer-analysis/docs/TEST_REPORT.md) |
| Legal data | [Sources and rights](https://github.com/itsZaid05/NYAYSAATHI-2.0/blob/feature/generalized-consumer-analysis/docs/SOURCES_AND_RIGHTS.md) |
| Source ingestion | [Offline ingestion workflow](https://github.com/itsZaid05/NYAYSAATHI-2.0/blob/feature/generalized-consumer-analysis/docs/OFFLINE_INGESTION.md) |

## What’s next?

The wider roadmap includes:

- Reviewed Indian legal-source integration and independent legal evaluation.
- Broader risk and urgency assessment.
- Intake-based FIR and bail-document drafting with professional review.
- Verified advocate onboarding and matching.
- Additional languages and voice-based intake.
- Licensed UK and other jurisdiction-specific providers.
- Partnerships with legal institutions and NGOs.
- Authorised filing assistance and court-system integrations.
- Mobile applications.
- Bias analysis and validated predictive methods.
- Privacy-preserving and federated learning research.
- Stronger encryption and exploration of tamper-evident audit designs.
- Emotion-aware multimodal intake.
- Personalised legal digital twins.
- Multilingual legal translation.
- Ethical legal-AI evaluation and predictive compliance coaching.

These are development and research directions. Outcome prediction, blockchain audit logs, federated learning, autonomous legal reasoning, and global coverage are not claimed as working capabilities of the current build.

## Our vision

**No one — anywhere — should feel alone or confused when facing a legal problem.**

NyaySaathi aims to stand beside people from their first uncertain conversation: helping them explain their story, preserve useful evidence, prepare their documents, and reach appropriate human support.

---

### [▶️ Watch Demo](https://youtu.be/5yU9Otp08-U) · [🌐 Live Demo](https://nyay-saathi-wine.vercel.app/) · [📊 Pitch Deck](https://drive.google.com/file/d/1Nf-NY2Aee4ufAikEvt-I5TT_yC6j59Fb/view?usp=drivesdk) · [💻 Source Code](https://github.com/itsZaid05/NYAYSAATHI-2.0)
