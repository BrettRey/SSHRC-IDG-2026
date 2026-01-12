# SSHRC IDG 2026 – Concept Note (Pre-meeting, archived)

Status (Jan 9, 2026): Meeting completed. This version is retained for record-keeping.

**PI:** Brett Reynolds (Humber Polytechnic & University of Toronto)
**Project working title:** LLMs as “virtual informants” for grammaticality judgments
**Competition:** SSHRC Insight Development Grant (IDG) 2026
**Deadline:** Feb 2, 2026 (8:00 p.m. ET)
**Duration:** 2 years (flexible to 1 year if needed)
**Funding envelope:** $10k–$100k

## 1. Research focus and questions
Goal: Test whether large language models (LLMs) can serve as reliable, bias-aware substitutes for rapid grammaticality judgments in linguistics and psycholinguistics, and map where they diverge from human intuitions.

Primary questions:
1) How closely do LLM acceptability ratings track human judgments across a range of constructions (starting with independent relative *whose*)?
2) Which discourse/pragmatic cues improve or degrade LLM–human alignment?
3) Can LLM-derived priors speed up experiment design without importing systematic biases?

## 2. Rationale and fit to IDG
- **Early-stage, high-risk/high-reward:** Builds foundational evidence on a new methodological tool for the language sciences.
- **Innovative methods:** Couples human judgment experiments with model-based “virtual informants” to prototype mixed human-AI workflows.
- **Pilot in hand:** Cross-LLM simulation (Claude/Codex/Gemini; 3,672 trials) shows Claude detects a discourse-licensing effect (+0.66 on 7-point scale) that others miss, motivating human validation.
- **Strategic alignment:** Supports SSHRC priorities on digital scholarship, open science, and responsible AI.

## 3. Approach (phased, 2-year window)
**Phase 1 (Months 1–8):**
- Finalize and preregister materials for two human rating tasks (acceptability; follow-up cloze) on Prolific/CloudResearch.
- Collect human data (n≈200–300 for acceptability; Latin-square lists already built).
- Run parallel LLM evaluations (Claude 3.5, GPT-5 class, Gemini 2.5, open models) with matched prompts.
- Analyze alignment patterns and bias signatures; adjust prompts and context windows.

**Phase 2 (Months 9–18):**
- Follow-up cloze task to probe lexical recovery and discourse anchoring.
- Build open “Virtual Informant” toolkit: scripts + reproducible notebooks for running LLM judgment baselines.
- Comparative modeling: mixed-effects models, calibration curves, and error typology across constructions (extend beyond *whose* to 2–3 additional phenomena).

**Phase 3 (Months 19–24):**
- Knowledge mobilization: preprint + journal submission; methods tutorial for linguistics/psychology audiences; workshop/webinar for SSHRC community.
- Data/package release under CC-BY / MIT.

## 4. Deliverables
- Human datasets (ratings + cloze) with codebook and analysis scripts.
- LLM benchmark set with prompts, outputs, and evaluation code.
- “Virtual Informant” starter toolkit (Python/R) for rapid pilot screening.
- 1–2 journal submissions; 1 workshop/webinar; conference presentations (LLC, AMLaP/psycholing venue).

## 5. Team and roles
- **PI (Reynolds):** design, analysis, supervision, dissemination.
- **RAs (MA/UG):** data collection/cleaning, stimulus management, reproducible reports.
- **Consultation:** Internal stats/AI advisor (as needed, small contract); possible co-op student for engineering tasks.

## 6. Ethics and data management
- Minimal risk; online judgments with standard consent/attention checks.
- Institutional ethics submission in Month 1; data de-identified; storage on Humber/UT secure drives; public release stripped of identifiers.

## 7. Alignment with SSHRC adjudication criteria
- **Challenge (40%):** Addresses an open theoretical question (LLM vs human grammaticality) with clear scholarly significance and concrete test cases.
- **Feasibility (20%):** Materials, scripts, and preregistration templates already exist; pilot simulations complete; modest sample sizes; low logistical risk.
- **Capability (20%):** PI has existing corpus/experimental infrastructure; prior LLM simulation work; small, trainable RA tasks.
- **Impact (20%):** Produces reusable methods for SSHRC researchers, open datasets, and guidance on responsible AI use in language research.

## 8. What I need from Humber ROI
- Confirmation of internal IDG submission steps and timelines.
- Budget framing (student rates, allowable expenses, platform procurement, indirect cost rules).
- Advice on knowledge mobilization earmarks and any institutional matching expectations.

(Prepared for pre-meeting circulation; numbers/details adjustable after feedback. Feedback received Jan 2026.)
