---
title: REVALIDDA Knowledge Base Specification
version: 2.0.0-RC1
source: REVALIDDA_Knowledge_Base_Specification_v2.0_RC1.pdf
pages: 83
status: baseline-for-chapter-11-integration
---

> Extraído automaticamente do PDF RC1 consolidado (83 páginas).
> Fonte de verdade para integração preservando Caps. 1–10 e apêndices.
> Ponto de inserção do Capítulo 11: imediatamente após `— End of Chapter 10 —`
> e antes de `Engineering Appendices`.



<!-- PAGE 1 -->

REVALIDDA Knowledge Base Specification
v2.0
Complete Consolidated Specification
Chapters 1–10 and Engineering Appendices A–O
Version: 2.0.0 — Release Candidate 1 (RC1)
Status: Release Candidate
Governing platform: iMedFlow


<!-- PAGE 2 -->

Document Control
Campo Valor
Título REVALIDDA Knowledge Base Specification (RKBS)
Versão 2.0.0 — Release Candidate 1 (RC1)
Status Release Candidate (pré-produção, aguardando aprovação formal de 
Governança)
Proprietário do documento Governance Custodian (Capítulo 10, Seção 10.3)
Plataforma governada iMedFlow — módulo de banco de questões REVALIDDA
Classificação Documentação interna de engenharia; ver RKBS-10.12 (Legal Scope)
Documentos relacionados Não há especificações adicionais nesta versão; ver Chapter 1, Section 1.8 
quanto ao escopo em relação a outras bases de conhecimento do 
iMedFlow
Esta é a primeira Release Candidate da RKBS v2.0. Uma RC indica que o conteúdo normativo está completo e 
passou por uma auditoria de consistência (ver relatório de auditoria entregue junto a esta versão), mas ainda não 
recebeu a aprovação formal exigida por RKBS-10.4 (Change-Control Process) para o status Production.


<!-- PAGE 3 -->

Normative Language (Recap)
The canonical definition of normative language is Chapter 1, Section 1.3. It is repeated here for convenience 
only; Chapter 1 remains authoritative in case of any discrepancy.
Termo Definição
SHALL / MUST Absolute requirement.
MUST NOT / SHALL NOT Absolute prohibition.
SHOULD Strong recommendation; deviation requires documented justification.
SHOULD NOT Strong recommendation against; same justification requirement.
MAY Optional.


<!-- PAGE 4 -->

Revision History
Versão Descrição Compatibilidade
1.x (Stages 1–3) Rascunhos iniciais de fundação, arquitetura e apêndices 
preliminares.
N/A — pré-produção
2.0.0 — Stage 4 Draft de engenharia integrado (Capítulos 1–10 como 
placeholders + Apêndices F–J iniciais).
N/A — pré-produção
2.0.0 — Consolidado Capítulos 1–10 e Apêndices A–O escritos por completo, 
nesta consolidação.
Baseline; sem versão 
anterior totalmente 
normativa a comparar
2.0.0 — RC1 Auditoria de consistência executada (referências cruzadas, 
IDs de regra duplicados, apêndices órfãos, exemplos 
conflitantes); inconsistências corrigidas; ver relatório de 
auditoria.
Totalmente compatível 
— apenas correções de 
referência e de exemplo, 
nenhuma regra 
normativa alterada em 
substância
Toda futura alteração a esta especificação SHALL ser registrada nesta tabela, incluindo a declaração de 
compatibilidade exigida por RKBS-10.7.3.


<!-- PAGE 5 -->

Table of Contents
Este sumário é um campo automático do Word. Ao abrir o documento, clique com o botão direito sobre ele e 
selecione "Atualizar campo" (ou pressione F9) para gerar a lista completa de capítulos e seções.


<!-- PAGE 6 -->

Chapter 1 — Project Foundation
1.1 Purpose and Mission
This chapter establishes the foundational purpose, scope, normative language, definitions, guiding principles, 
stakeholder roles, and governance model that underlie the entire RKBS. All subsequent chapters and 
Engineering Appendices are subordinate to the principles defined here; where a conflict is found between this 
chapter and any other section of the RKBS, this chapter prevails until formally amended per the change-control 
process defined in Chapter 10.
RKBS-1.1.1 — The RKBS SHALL serve as the single normative source governing the creation, editorial 
review, scientific validation, quality assurance, audit, and release of Educational Objects (EOs) aligned to 
the REVALIDDA examination, as used within the iMedFlow platform.
RKBS-1.1.2 — Every Educational Object generated, reviewed, or released SHALL be traceable to the 
specific RKBS version in effect at the time of its production. The version identifier SHALL be recorded in 
the audit object defined in Chapter 8.
RKBS-1.1.3 — The overarching objective of the RKBS is to guarantee that every question delivered to a 
candidate is clinically accurate, pedagogically sound, editorially clear, and fully traceable to an official 
source (INEP answer key and/or Master Database record).
RKBS-1.1.4 — The RKBS SHALL NOT be treated as a static document. It is a living specification, subject 
to the versioning and governance rules of Chapter 10, and SHALL evolve as production experience, 
scientific literature, and INEP criteria change.
1.2 Scope
This section defines what is, and is not, governed by the RKBS.
RKBS-1.2.1 — The RKBS applies to all Educational Objects produced for the REVALIDDA question 
bank, regardless of origin — human-authored, AI-generated, or hybrid (AI-drafted, human-reviewed).
RKBS-1.2.2 — The RKBS applies to every role involved in the lifecycle of an Educational Object: content 
generation, editorial review, scientific validation, quality assurance, audit, and operational release, as 
detailed in Section 1.6.
RKBS-1.2.3 — The RKBS governs the JSON representation, storage schema, and validation rules of 
Educational Objects, as detailed in Engineering Appendices C and F, but does not govern the underlying 
application infrastructure (databases, APIs, frontend) except where explicitly cross-referenced.
RKBS-1.2.4 — Content unrelated to the REVALIDDA question bank (for example, the obstetrics clinical 
decision-support knowledge base) is out of scope for the RKBS and is governed by its own specification, 
unless a future addendum explicitly extends RKBS coverage.
1.3 Normative Language
The RKBS adopts RFC 2119–style normative keywords, adapted for an editorial and scientific-review context, 
to remove ambiguity about which statements are mandatory and which are advisory.
Termo Definição
SHALL / MUST An absolute requirement. Non-compliance blocks release per Engineering 
Appendix H (Batch Release Policy).
MUST NOT / SHALL NOT An absolute prohibition. Presence of the prohibited condition constitutes a 
defect.
SHOULD A strong recommendation. Deviation is permitted only with documented 
justification recorded in the audit trail (Chapter 8).
SHOULD NOT A strong recommendation against. Same justification requirement as 
SHOULD.
MAY Optional. Implementers and reviewers are free to choose without justification.


<!-- PAGE 7 -->

1.4 Definitions and Glossary
The following terms recur throughout the RKBS and are defined here to establish a single shared vocabulary 
across Chapters 1–10 and Engineering Appendices A–O. The consolidated, cumulative version of this glossary, 
including terms introduced in later chapters, is maintained in Engineering Appendix O.
Termo Definição
Educational Object (EO) The atomic unit of content in the RKBS: a single REVALIDDA-style question 
together with its alternatives, official answer, clinical rationale, references, and 
metadata.
Master Database The authoritative repository of officially released REVALIDDA/INEP exam 
questions and answer keys, against which every EO's questionId and 
officialAnswer are validated.
INEP Instituto Nacional de Estudos e Pesquisas Educacionais Anísio Teixeira, the 
Brazilian federal body responsible for administering REVALIDDA and 
publishing official answer keys.
questionId The unique identifier linking an Educational Object to its corresponding record 
in the Master Database.
reviewStatus A required field on every EO indicating its current position in the 
editorial/scientific/QA pipeline (e.g., draft, in-review, approved, needs-review, 
rejected).
Audit Object A structured record, defined in Chapter 8, capturing who did what to an EO, 
when, under which RKBS version, and with what outcome.
Batch A defined set of Educational Objects submitted together for production 
release, governed by Engineering Appendix H.
Critical Scientific Defect Any error in an EO's clinical content that could mislead a candidate about 
accepted clinical practice or contradict the official INEP answer key, as 
defined further in Chapter 5.
Editorial Score A quantitative score assigned during editorial review per the rubric in 
Engineering Appendix G.
1.5 Guiding Principles
Every rule elsewhere in the RKBS is an application of one or more of the following six principles. When a new 
situation arises that the existing rule catalogue does not explicitly cover, reviewers SHALL resolve it by appeal 
to these principles, and SHOULD propose a new rule via the change-control process in Chapter 10.
RKBS-1.5.1 (Traceability) — Every claim, answer, and classification within an Educational Object 
SHALL be traceable to an identifiable source: the Master Database, the official INEP answer key, or a 
citable item in the scientific reference library defined in Chapter 5.
RKBS-1.5.2 (Scientific Primacy) — Where clinical literature and stylistic or editorial preference conflict, 
scientific accuracy SHALL take precedence. No EO SHALL be released on the basis of writing quality 
alone if a scientific accuracy concern remains open.
RKBS-1.5.3 (Reproducibility) — The process that produced or validated an EO SHALL be documented 
well enough that an independent reviewer, given the same inputs and the same RKBS version, would reach 
the same reviewStatus.
RKBS-1.5.4 (Auditability) — No EO SHALL bypass the audit trail defined in Chapter 8. Every state 
transition (draft → review → approved/rejected) SHALL be recorded.
RKBS-1.5.5 (Offline-First Compatibility) — Educational Objects and their associated media SHALL be 
structured so that the candidate-facing application can render and grade them without requiring a live 
network connection, per Engineering Appendix J.
RKBS-1.5.6 (Non-Regression) — A new RKBS version SHALL NOT invalidate previously released, 
compliant batches retroactively. Rule changes apply prospectively unless explicitly declared retroactive 
under the governance process in Chapter 10.


<!-- PAGE 8 -->

1.6 Stakeholders and Roles
The RKBS defines the following roles. A single individual MAY hold more than one role in a small team, but 
the responsibilities and required sign-offs of each role remain distinct and SHALL each be recorded separately 
in the audit object.
● Content Generator — authors or generates (via AI, per Chapter 6) the initial draft of an Educational 
Object.
● Editorial Reviewer — applies the Editorial Review Rubric (Appendix G) and assigns an Editorial 
Score.
● Scientific Validator — verifies clinical accuracy and alternative-by-alternative reasoning per Chapter 5.
● QA Analyst — performs the schema, consistency, and regression checks defined in Chapter 7.
● Auditor — independently re-verifies a sample of released EOs and the completeness of their audit 
objects, per Chapter 8.
● Release Manager — confirms all Batch Release Policy conditions (Appendix H) are met before 
authorizing production release.
● End Candidate — the REVALIDDA examinee; a non-authoring stakeholder whose learning outcomes 
are the ultimate measure of RKBS success.
1.7 Governance and Versioning
RKBS-1.7.1 — The RKBS SHALL follow semantic versioning: MAJOR.MINOR.PATCH. A MAJOR 
increment indicates a breaking change to rule numbering, JSON schema, or role definitions. A MINOR 
increment adds rules or chapters without breaking existing ones. A PATCH increment corrects wording, 
typos, or clarifies existing rules without changing their normative effect.
RKBS-1.7.2 — All changes to the RKBS SHALL follow the change-control and governance process 
defined in Chapter 10, including a documented rationale and, where applicable, a migration note for 
previously released Batches.
RKBS-1.7.3 — The document header of the RKBS SHALL always state the current version number and 
status (e.g., Draft, Pre-Production Draft, Production).
1.8 Relationship to Other iMedFlow Specifications
The RKBS is scoped specifically to REVALIDDA question generation, review, and audit. It is deliberately 
independent from, and does not govern, other iMedFlow knowledge bases such as the obstetrics clinical 
decision-support knowledge base ("Vital Line") or the ISEA internship scheduling tools. Where future 
integration is desired — for example, sharing a common citation-validation engine — it SHALL be introduced 
via an explicit cross-reference addendum rather than by implicit assumption.
— End of Chapter 1 —


<!-- PAGE 9 -->

Chapter 2 — Architecture Specification
2.1 Architectural Overview
This chapter defines the reference architecture through which every Educational Object (EO) moves from initial 
generation to production release. It establishes the pipeline stages, the environments in which they run, the data 
architecture that stores EOs and their audit trail, the integration points with the wider iMedFlow platform, and 
the access-control model that governs who may act on an EO at each stage. Chapter 1's guiding principles — 
Traceability, Scientific Primacy, Reproducibility, Auditability, Offline-First Compatibility, and Non-Regression 
— are the design constraints behind every decision recorded here.
RKBS-2.1.1 — The RKBS architecture SHALL be pipeline-based: every EO progresses through a fixed, 
ordered sequence of stages, and SHALL NOT skip a stage regardless of its origin (human-authored, AI-
generated, or hybrid).
RKBS-2.1.2 — The architecture SHALL be storage-agnostic at the specification level: RKBS defines the 
required data structures, states, and transitions, not a specific vendor or database engine. Concrete 
technology choices are recorded as implementation notes, not normative rules.
2.2 Pipeline Architecture
The production pipeline SHALL consist of the following six ordered stages. Each stage corresponds to one 
stakeholder role defined in Chapter 1, Section 1.6, and each transition between stages SHALL be recorded in the 
Audit Object defined in Chapter 8.
Stage Responsible Role Primary Output
1. Generation Content Generator Draft EO (reviewStatus: draft)
2. Editorial Review Editorial Reviewer Editorial Score + annotated draft (Appendix 
G)
3. Scientific Validation Scientific Validator Validated clinical rationale, alternative-by-
alternative analysis (Chapter 5)
4. Quality Assurance QA Analyst Schema-validated, consistency-checked EO 
(Chapter 7)
5. Audit Auditor Independent audit record, sampling 
outcome (Chapter 8)
6. Release Release Manager Production Batch (Appendix H)
RKBS-2.2.1 — An EO SHALL NOT advance to a subsequent stage while reviewStatus reflects an 
unresolved rejection or an open Critical Scientific Defect from a prior stage.
RKBS-2.2.2 — Stages 2 through 5 SHALL be performed by a different individual than the Content 
Generator of the same EO, to preserve independence of review. A single individual MAY hold multiple 
roles across different EOs, but not for the same EO.
RKBS-2.2.3 — Rework loops are permitted: an EO MAY return from Stage 3, 4, or 5 to Stage 1 or 2 with 
documented findings. Each loop iteration SHALL be recorded as a distinct entry in the Audit Object.
2.3 Data Architecture
The RKBS defines three logical data layers. Implementers MAY combine or separate these physically, but the 
logical separation SHALL be preserved so that each layer can be validated independently.
● Master Database Layer — the authoritative, read-mostly repository of officially released 
REVALIDDA/INEP questions and answer keys (Chapter 1, Section 1.4). EOs reference this layer by 
questionId; they do not duplicate it.
● Educational Object Layer — the working set of EOs in any pipeline stage, including drafts, in-review 
items, and released content, structured per the JSON schema in Engineering Appendix C.
● Audit Layer — the append-only log of Audit Objects (Chapter 8), state transitions, editorial scores, and 
scientific validation findings.
RKBS-2.3.1 — The Educational Object Layer SHALL treat the Master Database Layer as read-only. No 
pipeline stage SHALL write to or modify Master Database records.


<!-- PAGE 10 -->

RKBS-2.3.2 — The Audit Layer SHALL be append-only. Corrections to a prior audit entry SHALL be 
recorded as a new entry referencing the original, never as an edit or deletion of the original entry.
RKBS-2.3.3 — Every EO SHALL carry a foreign-key-style reference (questionId) into the Master 
Database Layer once it reaches Stage 3 (Scientific Validation) or later. An EO without a resolvable 
questionId SHALL NOT progress beyond Stage 3.
RKBS-2.3.4 — A reference implementation of the three logical layers above SHALL follow the repository 
structure and directory tree defined in Engineering Appendices A and B; a conforming implementation 
MAY diverge physically provided the logical separation of RKBS-2.3.1–2.3.3 is preserved.
2.4 Environment Separation
To protect the integrity of released content and the Master Database, the architecture SHALL maintain at least 
three separated environments.
Environment Purpose Write Access
Development Authoring and early drafts (Stage 1–2) Content Generators, 
Editorial Reviewers
Staging Scientific Validation, QA, Audit (Stage 3–5) Scientific Validators, QA 
Analysts, Auditors
Production Released Batches consumed by the candidate-
facing application
Release Manager only, via 
the Batch Release Policy 
(Appendix H)
RKBS-2.4.1 — No EO SHALL be written directly to the Production environment. Promotion to Production 
SHALL occur exclusively through a Batch release governed by Engineering Appendix H.
RKBS-2.4.2 — Staging SHALL mirror the Production schema (Appendix C) so that QA validation 
performed in Staging is representative of Production behavior.
2.5 Integration Points
The RKBS pipeline is a bounded subsystem within the broader iMedFlow platform. Integration with other 
iMedFlow components SHALL occur only through the following defined interfaces, to preserve the 
independence stated in Chapter 1, Section 1.8.
● Candidate-Facing Application — consumes released Batches (read-only) for exam simulation and 
grading; SHALL support offline rendering per Engineering Appendix J.
● Authentication and Role Management — supplies the identity and role assignments referenced by the 
Access Control model in Section 2.6; RKBS does not define its own identity provider.
● Analytics and Reporting — consumes Production Metrics (Appendix I) for dashboards; SHALL be 
read-only against the Audit Layer.
RKBS-2.5.1 — Any new integration point not listed in this section SHALL be introduced via the change-
control process defined in Chapter 10 before being implemented.
2.6 Access Control and Role-Based Permissions
Access control SHALL be enforced per role, per stage, per environment, combining the stakeholder roles of 
Chapter 1, the pipeline stages of Section 2.2, and the environments of Section 2.4.
RKBS-2.6.1 — A role SHALL only be granted write access to the pipeline stage(s) and environment(s) it is 
responsible for, as mapped in Section 2.2 and Section 2.4. Read access to prior-stage outputs MAY be 
broader, to support traceability.
RKBS-2.6.2 — The Release Manager role SHALL be the only role with write access to the Production 
environment, and SHALL NOT simultaneously hold the Content Generator role for any EO in the same 
Batch being released.
RKBS-2.6.3 — All access grants and role assignments SHALL themselves be auditable, though the 
identity/authentication mechanism is out of RKBS scope per Section 2.5.


<!-- PAGE 11 -->

2.7 Schema and Architecture Versioning
RKBS-2.7.1 — Changes to the JSON schema (Appendix C) or to the pipeline stage sequence (Section 2.2) 
SHALL be treated as MAJOR or MINOR RKBS version changes per the versioning policy in Chapter 1, 
Section 1.7, and SHALL NOT be introduced as PATCH changes.
RKBS-2.7.2 — Any architectural change that would alter which environment a role writes to (Section 2.4, 
2.6) SHALL include a migration note describing the effect on EOs already in flight.
2.8 Offline-First Architecture
Consistent with the Offline-First Compatibility principle (RKBS-1.5.5), the architecture SHALL support release 
Batches that function without a live network connection on the candidate-facing application.
RKBS-2.8.1 — A released Batch SHALL be a self-contained, versioned package: all EOs, referenced 
media, and the schema version needed to render and grade them SHALL travel together.
RKBS-2.8.2 — The candidate-facing application SHALL be able to validate a Batch's integrity (e.g., 
completeness, schema conformance) without contacting the Master Database or Audit Layer directly.
— End of Chapter 2 —


<!-- PAGE 12 -->

Chapter 3 — Educational Object Model
3.1 Introduction and Objective
This chapter defines the Educational Object (EO) in full: its conceptual model, its complete JSON structure, 
every field's type and obligation level, the relationships between an EO and the Master Database, the 
reviewStatus state machine that governs its lifecycle across the pipeline defined in Chapter 2, and the structure 
of the two objects that accompany every EO — the Audit Object and the Quality Object. Chapters 4 through 9 
each govern the content of specific fields defined here (writing standard, scientific validation, QA scoring, audit 
entries, and operational handling); this chapter is the structural contract they all build upon.
RKBS-3.1.1 — Every Educational Object SHALL conform in full to the structure defined in this chapter. A 
JSON object missing a required field, or containing a field of the wrong type, SHALL be treated as a 
schema-validation failure per Engineering Appendices C and F and SHALL NOT progress past Stage 1 
(Generation).
RKBS-3.1.2 — This chapter defines the canonical field names. Implementations MAY use a different 
physical storage representation (e.g., relational columns) but SHALL preserve a lossless, field-for-field 
mapping to the structure defined here.
3.2 Conceptual Model
An Educational Object represents one REVALIDDA-style clinical question together with everything required to 
trace, validate, score, audit, and render it. Conceptually, an EO is composed of five sub-structures, each defined 
in a dedicated section below: Identification, Content, Clinical Rationale, Metadata, and Lifecycle (reviewStatus, 
Quality Object, Audit Object).
● Identification — uniquely locates the EO and links it to the Master Database (Section 3.3).
● Content — the stem, alternatives, and official answer presented to the candidate (Section 3.4).
● Clinical Rationale — the scientific justification for the correct answer and for the rejection of each 
distractor (Section 3.5).
● Metadata — classification data used for filtering, analytics, and exam-blueprint balancing (Section 
3.6).
● Lifecycle — reviewStatus, the Quality Object, and the Audit Object, which together record where the 
EO is in the pipeline and its full history (Sections 3.7–3.9).
3.3 Field Group: Identification
RKBS-3.3.1 — Every EO SHALL contain the fields listed in Table 3.3-A. Fields marked Required SHALL 
be present and non-null at every pipeline stage from Generation onward.
Campo Tipo Obrigatório Descrição
schemaVersion string Sim Versão do schema RKBS ao qual este 
objeto adere (Apêndice C).
rkbsVersion string Sim Versão da RKBS em vigor no momento 
da geração do EO (Capítulo 1, 1.7).
objectId string (UUID) Sim Identificador único e imutável do 
Educational Object, atribuído na criação.
questionId string Condicional* Referência ao registro correspondente na 
Master Database. Obrigatório a partir do 
Estágio 3 (RKBS-2.3.3).
source.exam string Sim Identificador do exame de origem (ex.: 
"REVALIDA-2024-2").
source.officialQuestionNu
mber
integer Não Número da questão na prova oficial, 
quando aplicável.
* "Condicional" indica um campo cuja obrigatoriedade depende do reviewStatus atual, conforme definido na 
Seção 3.7.


<!-- PAGE 13 -->

3.4 Field Group: Content
RKBS-3.4.1 — The stem field SHALL contain the full clinical vignette presented to the candidate, as a 
single string, and SHALL NOT embed the alternatives or the answer.
RKBS-3.4.2 — The alternatives field SHALL be an array of exactly five objects, each with an id (one of 
"A", "B", "C", "D", "E") and a text field. IDs SHALL be unique within the array and SHALL appear in 
alphabetical order.
RKBS-3.4.3 — The officialAnswer field SHALL contain exactly one of the five alternative IDs and 
SHALL match the corresponding entry in the Master Database (Chapter 1, Section 1.4; RKBS-2.3.3).
RKBS-3.4.4 — An EO SHALL NOT be advanced past Stage 1 if the alternatives array contains fewer or 
more than five entries, or if officialAnswer does not correspond to one of the provided IDs.
Campo Tipo Obrigatório Descrição
stem string Sim Enunciado clínico completo apresentado 
ao candidato.
alternatives array[5] Sim Cinco objetos { id, text }, com id único 
em A–E.
officialAnswer string (enum A–E) Sim Alternativa correta, validada contra a 
Master Database.
3.5 Field Group: Clinical Rationale
The clinicalRationale object is the scientific backbone of the EO and is populated during Stage 3 (Scientific 
Validation, Chapter 5). It SHALL NOT be empty for any EO with reviewStatus beyond in-scientific-validation.
RKBS-3.5.1 — clinicalRationale.correctRationale SHALL explain, in prose, why the officialAnswer is 
correct, citing at least one reference from clinicalRationale.references (Section 3.5, Chapter 5).
RKBS-3.5.2 — clinicalRationale.alternativeRationales SHALL contain exactly one entry per non-correct 
alternative (four entries), each with an alternativeId, a verdict of "incorrect", and an explanation of why that 
alternative is not the best answer.
RKBS-3.5.3 — clinicalRationale.references SHALL be a non-empty array of reference objects, each with 
citation, sourceType, and confidenceLevel fields, populated according to the scientific hierarchy defined in 
Chapter 5.
RKBS-3.5.4 — An EO SHALL NOT progress to Stage 4 (Quality Assurance) while any 
alternativeRationales entry is missing or while correctRationale contains no resolvable reference.
3.6 Field Group: Metadata
Metadata supports filtering, exam-blueprint balancing, and analytics. It does not affect scientific correctness but 
SHALL be present and internally consistent.
Campo Tipo Obrigatório Descrição
metadata.specialty string (enum) Sim Grande área clínica (ex.: Obstetrícia, 
Clínica Médica, Cirurgia, Pediatria, 
Medicina de Família).
metadata.subspecialty string Não Subárea específica dentro da grande 
área.
metadata.difficultyLevel string (enum: low, 
medium, high)
Sim Dificuldade estimada, atribuída na 
revisão editorial (Capítulo 4).
metadata.cognitiveLevel string (enum: recall, 
application, analysis)
Sim Nível cognitivo exigido do candidato.
metadata.tags array[string] Não Palavras-chave livres para busca e 
agrupamento.
RKBS-3.6.1 — metadata.specialty SHALL be one of the values in the controlled vocabulary maintained in 
Engineering Appendix D. A value outside this vocabulary SHALL be treated as a schema-validation failure.


<!-- PAGE 14 -->

RKBS-3.6.2 — metadata.difficultyLevel and metadata.cognitiveLevel SHALL be assigned no earlier than 
Stage 2 (Editorial Review) and MAY be revised during Stage 3 if scientific validation reveals a mismatch.
3.7 Lifecycle: reviewStatus State Machine
reviewStatus SHALL take exactly one of the values defined in Table 3.7-A at any given time, and SHALL only 
transition according to the state machine defined below.
Estado Significado Estágio do Pipeline
draft EO recém-criado, ainda não revisado 1 — Generation
in-editorial-review Em revisão editorial 2 — Editorial Review
in-scientific-validation Em validação científica 3 — Scientific Validation
in-qa Em verificação de qualidade 4 — Quality Assurance
in-audit Em auditoria independente 5 — Audit
needs-review Retornado com pendências Retorno a 1 ou 2
rejected Rejeitado definitivamente Encerrado
approved Aprovado, aguardando lote Pronto para 6 — Release
released Publicado em produção 6 — Release (concluído)
RKBS-3.7.1 — A state transition SHALL only occur in the forward direction (draft → in-editorial-review 
→ in-scientific-validation → in-qa → in-audit → approved → released) or via an explicit backward 
transition to needs-review, as permitted by RKBS-2.2.3.
RKBS-3.7.2 — An EO SHALL NOT transition directly from draft to in-qa, in-audit, or approved, skipping 
intermediate stages, under any circumstance.
RKBS-3.7.3 — Every transition SHALL generate a corresponding entry in the Audit Object (Section 3.9) 
recording the previous state, the new state, the responsible role, and a timestamp.
RKBS-3.7.4 — An EO with reviewStatus of rejected SHALL be considered terminal. Reintroducing its 
content SHALL require creating a new objectId, not reactivating the rejected one.
3.8 Quality Object
The qualityObject field aggregates the outputs of Editorial Review (Chapter 4) and Quality Assurance (Chapter 
7) into a single structured record attached to the EO.
Campo Tipo Obrigatório Descrição
qualityObject.editorialScore number (0–100) A partir do Estágio 2 Pontuação atribuída pela 
Rubrica Editorial 
(Apêndice G).
qualityObject.qaChecklist array[object] A partir do Estágio 4 Lista de itens de checklist 
do Capítulo 7, cada um 
com status pass/fail.
qualityObject.defects array[object] Não Defeitos identificados, 
cada um com severidade 
(minor, major, critical).
qualityObject.criticalDefectC
ount
integer Sim (derivado) Contagem derivada de 
defects com severidade 
critical; SHALL be 0 for 
release.
RKBS-3.8.1 — qualityObject.criticalDefectCount SHALL be computed, not manually entered, and 
SHALL be recalculated whenever the defects array changes.
RKBS-3.8.2 — An EO with qualityObject.criticalDefectCount greater than zero SHALL NOT reach 
reviewStatus approved or released, per the Batch Release Policy (Appendix H).
3.9 Audit Object
The auditObject field is an append-only array of audit entries, one per lifecycle event, fully detailed in Chapter 
8. This section defines only its structural contract within the EO.


<!-- PAGE 15 -->

Campo Tipo Obrigatório Descrição
auditObject[].entryId string (UUID) Sim Identificador único da entrada 
de auditoria.
auditObject[].timestamp string (ISO 8601) Sim Momento do evento.
auditObject[].actorRole string (enum) Sim Papel responsável (Capítulo 
1, 1.6).
auditObject[].fromStatus / toStatus string (enum) Sim Transição de reviewStatus 
registrada.
auditObject[].rkbsVersion string Sim Versão da RKBS vigente no 
momento do evento.
auditObject[].notes string Não Justificativa, especialmente 
obrigatória para desvios 
SHOULD (Capítulo 1, 1.3).
RKBS-3.9.1 — auditObject SHALL be append-only, per RKBS-2.3.2. No entry SHALL be edited or 
removed once written.
RKBS-3.9.2 — Every entry SHALL reference the rkbsVersion in effect at the time, enabling 
reproducibility checks (RKBS-1.5.3) across RKBS versions.
3.10 Relationships and References
RKBS-3.10.1 — The relationship between an EO and the Master Database SHALL be by reference 
(questionId), never by duplication of Master Database content into the EO.
RKBS-3.10.2 — Where an EO is derived from or supersedes a previous EO (e.g., after a rejected version is 
corrected into a new objectId per RKBS-3.7.4), it SHALL carry a supersedes field containing the prior 
objectId, preserving lineage without reactivating the terminal record.
RKBS-3.10.3 — References inside clinicalRationale.references SHALL resolve to entries in the scientific 
reference library governed by Chapter 5, and SHALL NOT be free-text citations without a corresponding 
library entry.
3.11 Complete Example
The following abbreviated example illustrates a conforming Educational Object at reviewStatus in-qa. Field 
values are illustrative only and do not represent a real REVALIDDA question. A second, fully populated 
example at reviewStatus released is provided in Engineering Appendix K.
{
  "schemaVersion": "1.0",
  "rkbsVersion": "2.0.0",
  "objectId": "6f2c...e91a",
  "questionId": "REVALIDA-2024-2-Q087",
  "source": { "exam": "REVALIDA-2024-2", "officialQuestionNumber": 87 },
  "stem": "Gestante, 32 semanas, apresenta pressão arterial de 160/110 
mmHg...",
  "alternatives": [
    { "id": "A", "text": "..." },
    { "id": "B", "text": "..." },
    { "id": "C", "text": "..." },
    { "id": "D", "text": "..." },
    { "id": "E", "text": "..." }
  ],
  "officialAnswer": "C",
  "clinicalRationale": {
    "correctRationale": "...",
    "alternativeRationales": [
      { "alternativeId": "A", "verdict": "incorrect", "explanation": "..." },
      { "alternativeId": "B", "verdict": "incorrect", "explanation": "..." },
      { "alternativeId": "D", "verdict": "incorrect", "explanation": "..." },
      { "alternativeId": "E", "verdict": "incorrect", "explanation": "..." }
    ],
    "references": [
      { "citation": "FEBRASGO, Manual de Pré-eclâmpsia, 2022", "sourceType":


<!-- PAGE 16 -->

"guideline", "confidenceLevel": "high" }
    ]
  },
  "metadata": {
    "specialty": "Obstetrícia",
    "subspecialty": "Síndromes hipertensivas",
    "difficultyLevel": "medium",
    "cognitiveLevel": "application",
    "tags": ["pré-eclâmpsia", "emergência obstétrica"]
  },
  "reviewStatus": "in-qa",
  "qualityObject": {
    "editorialScore": 92,
    "qaChecklist": [ { "item": "schema-valid", "status": "pass" } ],
    "defects": [],
    "criticalDefectCount": 0
  },
  "auditObject": [
    { "entryId": "a1...", "timestamp": "2026-06-01T10:00:00Z", "actorRole": 
"Content Generator", "fromStatus": null, "toStatus": "draft", "rkbsVersion": 
"2.0.0" }
  ]
}
— End of Chapter 3 —


<!-- PAGE 17 -->

Chapter 4 — Educational Writing Standard
4.1 Introduction and Objective
This chapter defines the editorial writing standard that every field populated during Stages 1–3 (Generation, 
Editorial Review, Scientific Validation) SHALL follow. Where Chapter 3 defines what a field is and what type 
it holds, this chapter defines how its textual content SHALL be written: voice, structure, terminology, and 
prohibited practices. The objective is that any two Content Generators, working independently from the same 
clinical source, produce EOs that are stylistically indistinguishable — a direct application of the Reproducibility 
principle (RKBS-1.5.3).
RKBS-4.1.1 — All free-text fields defined in Chapter 3 — stem, alternatives[].text, 
clinicalRationale.correctRationale, clinicalRationale.alternativeRationales[].explanation — SHALL 
conform to this chapter.
RKBS-4.1.2 — Enforcement of this chapter is the primary responsibility of the Editorial Reviewer role 
(Chapter 1, Section 1.6) during Stage 2, and is scored via the Editorial Review Rubric (Engineering 
Appendix G).
4.2 Editorial Voice and Register
The RKBS mandates a single, consistent editorial voice across all Educational Objects, regardless of which 
Content Generator or which AI system produced the initial draft.
RKBS-4.2.1 — All EO text SHALL be written in the third person, in formal clinical Portuguese, consistent 
with the register used in official REVALIDDA and INEP materials.
RKBS-4.2.2 — EO text SHALL NOT use first-person singular or plural constructions ("eu", "nós", 
"acredito que"), rhetorical questions directed at the candidate, or conversational filler.
RKBS-4.2.3 — EO text SHALL NOT use humor, idiomatic expressions, regionalisms, or colloquial 
abbreviations.
Aspecto Aceitável Proibido
Pessoa gramatical Terceira pessoa ("O médico deve 
solicitar...")
Primeira pessoa ("Você deve pensar 
em...")
Registro Formal, técnico, direto Coloquial, humorístico, especulativo
Certeza clínica Qualificada por evidência ("é 
recomendado por...")
Absoluta sem base ("sempre", 
"nunca", sem citação)
4.3 Stem (Enunciado) Writing Standard
The stem is the highest-stakes field in the EO: ambiguity or missing information here invalidates the entire 
question regardless of how well the rationale is written.
RKBS-4.3.1 — A stem SHALL present information in a fixed logical order: patient demographics, 
presenting complaint, relevant history, physical/laboratory findings, and finally the question prompt.
RKBS-4.3.2 — A stem SHALL contain exactly the clinical information necessary to determine the 
officialAnswer — no less (information gap) and no more (distracting, irrelevant detail that does not change 
the correct answer).
RKBS-4.3.3 — Units of measurement SHALL follow the standard used in Brazilian clinical practice (e.g., 
mmHg, mg/dL, semanas de gestação) and SHALL be applied consistently across all EOs (Section 4.6).
RKBS-4.3.4 — A stem SHALL NOT contain language that hints at or leads toward the officialAnswer 
(e.g., over-emphasizing a single finding associated with only one alternative) beyond what the clinical 
picture itself justifies.
RKBS-4.3.5 — A stem SHALL support exactly one defensible correct alternative. If Scientific Validation 
(Chapter 5) identifies that more than one alternative is defensible given the stem as written, the EO SHALL 
return to reviewStatus needs-review (RKBS-3.7.1).


<!-- PAGE 18 -->

4.4 Alternatives Writing Standard
RKBS-4.4.1 — The five alternatives SHALL be grammatically parallel: comparable in structure, length, 
and level of detail, so that no alternative is identifiable as correct or incorrect by form alone.
RKBS-4.4.2 — Distractors (incorrect alternatives) SHALL represent plausible clinical reasoning errors or 
genuine differential-diagnosis considerations, not implausible or absurd options included merely to fill the 
array.
RKBS-4.4.3 — Alternatives SHALL NOT use constructs such as "todas as anteriores" or "nenhuma das 
anteriores" unless such a construct is present in the original official question being represented (Chapter 3, 
Section 3.10).
RKBS-4.4.4 — Where alternative text is transcribed from an official exam (linked via questionId), it 
SHALL be reproduced with fidelity to the official source; where an EO is an authored practice variant not 
tied to a specific official question, alternative text SHALL still follow RKBS-4.4.1–4.4.3.
4.5 Clinical Rationale Writing Standard
RKBS-4.5.1 — clinicalRationale.correctRationale SHALL explain the underlying clinical mechanism or 
guideline basis for the officialAnswer, not merely restate the stem or the alternative text.
RKBS-4.5.2 — Each entry in clinicalRationale.alternativeRationales SHALL state the specific clinical 
reason that alternative is not the best answer (e.g., wrong indication, wrong stage of disease, 
contraindication) rather than a generic statement such as "não é a melhor opção".
RKBS-4.5.3 — Rationale text SHALL avoid redundancy: the clinical reasoning distinguishing each 
distractor SHOULD be distinct from the reasoning given for the others, reflecting genuinely different 
reasons for exclusion where clinically applicable.
RKBS-4.5.4 — Where source material (textbooks, guidelines) informs the rationale, its content SHALL be 
paraphrased in the RKBS editorial voice, not reproduced verbatim, both for stylistic consistency and to 
respect the copyright of the original source.
4.6 Terminology and Standardization
RKBS-4.6.1 — Medication names SHALL use the Denominação Comum Brasileira (DCB) or International 
Nonproprietary Name, never a commercial brand name, unless the brand name is itself the subject of the 
clinical point being tested.
RKBS-4.6.2 — Disease and condition names SHALL align with the terminology used in current Brazilian 
clinical guidelines (e.g., FEBRASGO, Ministério da Saúde) as maintained in the scientific reference library 
(Chapter 5).
RKBS-4.6.3 — Abbreviations SHALL be limited to the controlled list maintained in Engineering Appendix 
D. An abbreviation outside this list SHALL be spelled out in full on first use within the EO.
4.7 Prohibited Practices
The following practices are prohibited across all free-text fields, regardless of pipeline stage:
● Absolute claims ("sempre", "nunca", "100% dos casos") without a supporting reference of high 
confidenceLevel (Chapter 5).
● Identifiable real-patient information of any kind, even if described as anonymized.
● Verbatim reproduction of copyrighted textbook or article passages, per RKBS-4.5.4.
● Stems or rationales that assume information not stated and not derivable from standard clinical 
practice.
● Editorializing about the difficulty of the question, the exam, or the candidate ("esta é uma questão 
simples").


<!-- PAGE 19 -->

4.8 Correct vs. Incorrect Examples
Elemento Exemplo Incorreto Exemplo Correto
Enunciado "Você acha que essa gestante está bem?" "Gestante, 28 anos, 32 semanas, apresenta 
PA de 160/110 mmHg em duas aferições..."
Alternativa rejeitada "Errada." "Incorreta, pois o sulfato de magnésio é 
indicado para profilaxia de eclâmpsia, não 
para controle pressórico agudo isolado."
Terminologia "Pressão alta" "Hipertensão arterial sistêmica"
4.9 Consistency Checks Across an EO
RKBS-4.9.1 — Terminology used in the stem SHALL match terminology used in clinicalRationale for the 
same clinical concept; synonyms that could confuse a candidate about whether two terms refer to the same 
entity SHALL be resolved before Stage 2 sign-off.
RKBS-4.9.2 — The Editorial Reviewer SHALL verify, as part of Stage 2, that no rule in this chapter is 
violated before assigning an editorialScore (Chapter 3, Section 3.8; Engineering Appendix G).
— End of Chapter 4 —


<!-- PAGE 20 -->

Chapter 5 — Scientific Validation Standard
5.1 Introduction and Objective
This chapter governs Stage 3 of the pipeline (Scientific Validation, Chapter 2, Section 2.2) and defines every 
rule the Scientific Validator role SHALL apply before an Educational Object may advance to Stage 4 (Quality 
Assurance). It gives full technical substance to the Scientific Primacy principle (RKBS-1.5.2): where any other 
consideration conflicts with scientific accuracy, this chapter's rules control. Sections 5.2–5.16 cover, in order, 
how evidence is ranked, how the Reference Library is structured and versioned, how conflicts and genuine 
scientific disagreement are handled, how each clinical domain (diagnosis, medication, therapy) is validated, and 
how validation outcomes are reported, classified, and escalated for approval.
RKBS-5.1.1 — No Educational Object SHALL be assigned reviewStatus in-qa (Chapter 3, Section 3.7) 
until it has satisfied every applicable rule in this chapter.
RKBS-5.1.2 — The Scientific Validator role SHALL hold documented clinical qualification in the 
specialty of the EO under review, or SHALL escalate to a qualified peer per RKBS-5.6.2.
5.2 Hierarchy of Evidence
The RKBS adopts a five-level evidence hierarchy. Higher levels SHALL take precedence over lower levels 
wherever they address the same clinical question, per the conflict-resolution rules of Section 5.4.
Nível Tipo de Fonte Exemplo
1 Revisões sistemáticas e metanálises de ensaios clínicos 
randomizados
Cochrane Reviews
2 Ensaios clínicos randomizados individuais RCT publicado em periódico indexado
3 Estudos observacionais (coorte, caso-controle) Estudo de coorte multicêntrico
4 Diretrizes clínicas oficiais brasileiras FEBRASGO, Ministério da Saúde, 
SBP, SBC
5 Consenso de especialistas e livros-texto Manuais e tratados de referência
RKBS-5.2.1 — clinicalRationale.correctRationale (Chapter 3, Section 3.5) SHALL cite at least one 
reference of Evidence Level 1 through 4. A citation of Level 5 alone SHALL NOT be sufficient to validate 
an officialAnswer.
RKBS-5.2.2 — Where a Level 4 Brazilian guideline conflicts with a Level 1–3 international source, the EO 
SHALL follow the Level 4 Brazilian guideline for content intended to reflect Brazilian clinical practice, and 
SHALL document the divergence per RKBS-5.4.2.
5.3 Reference Library and Confidence Levels
Every citation used across the RKBS SHALL resolve to an entry in the Reference Library (Engineering 
Appendix E), a controlled, versioned repository independent of any single EO.
Campo Tipo Descrição
referenceId string Identificador único e estável do item na biblioteca.
citation string Referência bibliográfica completa e paraphraseada, nunca 
um trecho literal extenso da fonte.
sourceType string (enum) Corresponde ao nível da hierarquia de evidências (Seção 
5.2).
publicationYear integer Ano de publicação ou última revisão.
confidenceLevel string (enum: high, 
medium, low)
Confiança atribuída, derivada do sourceType e da 
atualidade.
supersededBy string (referenceId) Aponta para uma entrada mais recente, quando aplicável 
(Seção 5.5).
RKBS-5.3.1 — A reference cited in any EO SHALL exist as a resolvable entry in the Reference Library. A 
citation without a corresponding entry SHALL be treated as a schema-validation failure (RKBS-3.10.3).


<!-- PAGE 21 -->

RKBS-5.3.2 — confidenceLevel SHALL be assigned as high for Evidence Levels 1–2, medium for Levels 
3–4, and low for Level 5, unless a documented Scientific Exception (Section 5.6) justifies a different 
assignment.
RKBS-5.3.3 — The Reference Library SHALL NOT contain duplicate entries for the same underlying 
source. Duplicate detection SHALL be performed before assigning a new referenceId.
5.4 Conflict Resolution
This section governs the procedure applied whenever two or more references relevant to the same clinical claim 
disagree.
Cenário de Conflito Regra de Resolução
Fontes de níveis diferentes A fonte de nível de evidência mais alto (Seção 5.2) prevalece.
Fontes do mesmo nível, uma nacional 
e uma internacional
A diretriz brasileira mais recente prevalece para contexto de prática 
nacional (RKBS-5.2.2).
Fontes do mesmo nível e mesma 
origem geográfica
A publicação mais recente (maior publicationYear) prevalece, sujeito a 
RKBS-5.5.1.
Conflito sem resolução objetiva 
possível
Escalar para Scientific Exception (Seção 5.6); a EO SHALL NOT be 
resolved unilaterally by a single Scientific Validator.
RKBS-5.4.1 — Every conflict resolution applied to an EO SHALL be recorded in the Validation Report 
(Section 5.14), citing both conflicting references and the rule applied.
RKBS-5.4.2 — A documented divergence between a Brazilian guideline and an international source 
(RKBS-5.2.2) SHALL be recorded even when resolved, to preserve traceability for future guideline 
updates.
5.5 Guideline Versioning
RKBS-5.5.1 — Each Reference Library entry SHALL carry a publicationYear and, where a newer edition 
exists, a supersededBy pointer to the newer entry's referenceId.
RKBS-5.5.2 — When a Reference Library entry is superseded, every EO whose clinicalRationale cites it 
SHALL be flagged for re-validation and enqueued for Scientific Validator review, regardless of current 
reviewStatus.
RKBS-5.5.3 — Per the Non-Regression principle (RKBS-1.5.6), flagging an EO for re-validation under 
RKBS-5.5.2 SHALL NOT automatically revoke a previously released Batch. Revocation, if warranted, 
SHALL follow the governance process of Chapter 10.
5.6 Scientific Exceptions
A Scientific Exception is a formally logged departure from the default hierarchy or resolution rules, used only 
where genuine, unresolved scientific disagreement exists.
RKBS-5.6.1 — An EO MAY be marked with a scientificException flag only where Section 5.4's resolution 
rules do not yield a single defensible position among qualified specialists.
RKBS-5.6.2 — Any EO marked with a scientificException flag SHALL require sign-off from two 
independent Scientific Validators, not one, before proceeding to Stage 4.
RKBS-5.6.3 — The rationale for every scientificException SHALL be recorded in the Audit Object 
(Chapter 3, Section 3.9) with actorRole for both validators and a notes field explaining the disagreement.
5.7 Evidence Mapping
RKBS-5.7.1 — Every discrete clinical claim within clinicalRationale.correctRationale SHALL map to at 
least one referenceId in an explicit, machine-checkable way (e.g., an inline reference marker), not merely 
by general association.
RKBS-5.7.2 — Evidence mapping SHALL be verifiable independently: a Scientific Validator other than 
the one who authored the mapping SHALL be able to confirm each claim-to-reference link without needing 
additional unstated context.


<!-- PAGE 22 -->

5.8 Clinical Consistency Rules
RKBS-5.8.1 — An EO SHALL NOT assert a clinical fact that contradicts a fact asserted in another 
released EO on the same topic, unless the contradiction is explained by a guideline change captured in the 
Reference Library (Section 5.5).
RKBS-5.8.2 — Cross-EO clinical consistency checks SHALL be performed during Stage 4 (Quality 
Assurance, Chapter 7) using the Reference Library as the shared source of truth, not by direct EO-to-EO 
comparison of prose.
5.9 Medication Validation
RKBS-5.9.1 — Any dosage, route of administration, or contraindication referenced in an EO SHALL be 
validated against the current Brazilian formulary or the guideline cited in clinicalRationale.references.
RKBS-5.9.2 — Where the officialAnswer or its rationale depends on an off-label use, the EO SHALL 
explicitly flag this as off-label within clinicalRationale.correctRationale, rather than presenting it as 
standard indication.
5.10 Diagnostic Validation
RKBS-5.10.1 — Diagnostic criteria and classification thresholds cited in an EO SHALL match the current 
version of the relevant classification system (e.g., obstetric hypertensive-disorder criteria per FEBRASGO, 
ICD coding conventions) as recorded in the Reference Library.
RKBS-5.10.2 — An EO relying on a diagnostic threshold known to be superseded (Section 5.5) SHALL be 
blocked from Stage 4 until re-validated against the current threshold.
5.11 Therapeutic Validation
RKBS-5.11.1 — A therapeutic recommendation presented as the officialAnswer SHALL match the first-
line recommendation of the governing guideline for the population described in the stem, unless the EO's 
explicit pedagogical objective (recorded in metadata.tags, Chapter 3, Section 3.6) is to test knowledge of an 
exception.
RKBS-5.11.2 — Therapeutic validation SHALL account for population-specific protocols: adult, pediatric, 
and obstetric recommendations SHALL NOT be cross-applied unless the source guideline explicitly 
extends the recommendation across populations.
5.12 Reference Validation
RKBS-5.12.1 — Every reference citation SHALL follow the format standard defined in Engineering 
Appendix E.
RKBS-5.12.2 — A reference that cannot be resolved to a Reference Library entry, or whose entry is 
marked supersededBy without an updated citation being substituted, SHALL block the EO from 
progressing to Stage 4.
5.13 Validation Workflow
The following diagram summarizes the Stage 3 workflow applied to every EO entering Scientific Validation.
[in-scientific-validation]
        |
        v
  (1) Verify officialAnswer plausibility
        |
        v
  (2) Evidence Mapping (5.7) ---- fails ----> [needs-review]
        |  passes
        v
  (3) Conflict Check (5.4) ---- unresolved ----> Scientific Exception (5.6)
        |  resolved / none found                        |


<!-- PAGE 23 -->

        v                                                v
  (4) Domain Validation (5.9-5.11)                 (5.6.2) dual sign-off
        |  passes                                        |
        v                                                 |
  (5) Scientific Defect Classification (5.15) <-----------+
        |
        +-- critical defect --> [needs-review] or [rejected] (RKBS-3.7.4)
        |
        +-- no critical defect --> Validation Report emitted (5.14)
                                          |
                                          v
                                 reviewStatus -> in-qa
5.14 Validation Reports
Every completed Stage 3 review SHALL emit a Validation Report, attached to the EO's Audit Object entry for 
that transition.
Campo Tipo Descrição
reportId string (UUID) Identificador único do relatório de validação.
validatorRole string / array Um ou dois validadores (RKBS-5.6.2 quando 
aplicável).
evidenceMap array[object] Lista de claim → referenceId (Seção 5.7).
conflictsResolved array[object] Conflitos identificados e a regra aplicada (Seção 5.4).
scientificExceptionFlag boolean Indica se a EO foi tratada como exceção científica 
(Seção 5.6).
defectsFound array[object] Defeitos classificados por severidade (Seção 5.15).
outcome string (enum: approved, 
needs-review, rejected)
Resultado do Estágio 3.
RKBS-5.14.1 — A Validation Report SHALL be generated for every Stage 3 pass, including passes that 
result in needs-review or rejected outcomes.
RKBS-5.14.2 — Validation Reports SHALL be retained in the Audit Layer (RKBS-2.3) for the lifetime of 
the EO, including across re-validations triggered by RKBS-5.5.2.
5.15 Scientific Defect Classification
Severidade Definição Exemplo
Minor Imprecisão que não altera a resposta correta nem 
induz o candidato a erro clínico relevante.
Terminologia levemente 
desatualizada em um distrator.
Major Erro que compromete a qualidade científica mas 
não inverte a resposta oficial.
Referência de nível de evidência 
insuficiente para a alegação.
Critical Erro que contradiz a officialAnswer, a diretriz 
vigente, ou poderia induzir prática clínica perigosa.
Justificativa clínica que apoia uma 
alternativa diferente da 
officialAnswer.
RKBS-5.15.1 — Every defect identified during Stage 3 SHALL be recorded in qualityObject.defects 
(Chapter 3, Section 3.8) with the severity levels defined in this section.
RKBS-5.15.2 — An EO with at least one Critical scientific defect SHALL NOT proceed to Stage 4 and 
SHALL be returned to needs-review or rejected per RKBS-2.2.1 and RKBS-3.7.4.
5.16 Scientific Review Criteria and Approval Matrix
The following matrix SHALL be applied by the Scientific Validator to determine the Stage 3 outcome recorded 
in the Validation Report.
Condição Resultado
Evidence mapping completa, sem conflitos, sem 
defeitos críticos
approved → reviewStatus in-qa
Evidence mapping incompleta ou conflito não 
resolvido sem exceção declarada
needs-review → retorno ao Estágio 1 ou 2 (RKBS-
2.2.3)


<!-- PAGE 24 -->

Condição Resultado
Scientific Exception declarada com dupla assinatura e 
sem defeito crítico
approved → reviewStatus in-qa, com 
scientificExceptionFlag true
Pelo menos um defeito científico crítico (Seção 5.15) rejected ou needs-review, conforme gravidade e 
possibilidade de correção (RKBS-3.7.4)
RKBS-5.16.1 — The Approval Matrix in this section SHALL be the exclusive basis for the Stage 3 
outcome. A Scientific Validator SHALL NOT approve an EO on grounds outside this matrix.
RKBS-5.16.2 — Any change to this matrix SHALL follow the change-control process of Chapter 10 and 
SHALL be treated as a MINOR or MAJOR RKBS version change per RKBS-1.7.1.
— End of Chapter 5 —


<!-- PAGE 25 -->

Chapter 6 — Educational Content Generation Workflow
6.1 Introduction and Objective
This chapter defines the operational workflow of Stages 1 and 2 of the pipeline (Generation and Editorial 
Review, Chapter 2, Section 2.2) at the level of individual inputs, outputs, error conditions, retries, rollbacks, and 
state transitions. Where Chapter 2 establishes that Generation and Editorial Review exist as stages, and Chapter 
3 defines the reviewStatus values they produce, this chapter defines exactly how a Content Generator and an 
Editorial Reviewer SHALL operate, step by step, including every documented failure mode and its recovery 
path.
RKBS-6.1.1 — Every EO SHALL be produced through the workflow defined in this chapter. A Batch 
(Engineering Appendix H) containing an EO that bypassed this workflow SHALL fail the Batch Release 
Policy's completeness check.
RKBS-6.1.2 — This chapter applies equally to human-authored, AI-generated, and hybrid EOs (RKBS-
1.2.1). Section 6.5 defines additional requirements specific to AI-assisted generation.
6.2 Workflow Overview
The Generation-to-Editorial-Review workflow consists of six operational steps, mapped onto the two pipeline 
stages defined in Chapter 2.
Passo Estágio Entrada Saída
1. Source Selection 1 — 
Generation
Item da Master Database ou tema 
clínico alvo
questionId ou tema 
confirmado
2. Drafting 1 — 
Generation
Fonte confirmada + Capítulos 3–4 
(modelo/estilo)
EO em reviewStatus 
draft
3. Self-Check 1 — 
Generation
EO draft EO draft anotado ou 
reenviado para Passo 
2
4. Submission 1 → 2 EO draft aprovado no self-check EO em reviewStatus 
in-editorial-review
5. Editorial Pass 2 — Editorial 
Review
EO in-editorial-review + Rubrica 
(Apêndice G)
Editorial Score + 
anotações
6. Handoff 2 → 3 EO aprovado na revisão editorial EO em reviewStatus 
in-scientific-
validation (Capítulo 
5)
RKBS-6.2.1 — Steps SHALL execute in the order listed in Table 6.2-A. A step SHALL NOT be skipped, 
though Steps 1–3 MAY iterate internally before Submission (Step 4).
6.3 Generation Inputs
RKBS-6.3.1 — Every Generation attempt SHALL declare an explicit source: either a questionId 
referencing an existing Master Database record (transcription/adaptation) or a declared clinical theme with 
target metadata (specialty, difficultyLevel) for an original practice item.
RKBS-6.3.2 — The Content Generator SHALL have read access to the current rkbsVersion's Chapters 3 
and 4 and to the controlled vocabulary of Engineering Appendix D before beginning Drafting (Step 2).
RKBS-6.3.3 — Where the source is an existing official question (questionId present), the Content 
Generator SHALL NOT alter the officialAnswer or the substantive clinical content of the stem beyond 
formatting normalization.
6.4 Generation Methods
Three generation methods are recognized. All three SHALL converge on the same EO structure (Chapter 3) and 
SHALL be subject to the same downstream stages.


<!-- PAGE 26 -->

Método Descrição Requisito Adicional
Human-authored Elaborado integralmente por um Content Generator 
humano.
Nenhum requisito adicional além 
das Seções 6.2–6.3.
AI-generated Rascunho produzido por um sistema de IA a partir 
de fontes aprovadas.
Seção 6.5 aplica-se integralmente.
Hybrid Rascunho de IA revisado e ajustado por um Content 
Generator humano antes da Submissão.
Seção 6.5 aplica-se; o humano 
assume a responsabilidade de 
autoria no Audit Object.
6.5 AI-Assisted Generation Requirements
RKBS-6.5.1 — An AI system used for Generation SHALL be provided only with source material already 
present in the Reference Library (Chapter 5, Section 5.3) or the Master Database; it SHALL NOT be 
permitted to introduce clinical claims from unverified general knowledge without a resolvable reference.
RKBS-6.5.2 — Every AI-generated or hybrid EO SHALL record, in its Audit Object entry for draft 
creation, the generation method and, where applicable, the model or system identifier used.
RKBS-6.5.3 — AI-generated drafts SHALL pass the same Self-Check (Section 6.6) as human-authored 
drafts before Submission; no AI-generated draft SHALL bypass Self-Check on the basis of perceived 
reliability.
RKBS-6.5.4 — AI-generated content SHALL NOT reproduce source material verbatim from copyrighted 
textbooks or guidelines; it SHALL paraphrase per RKBS-4.5.4, consistent with the Educational Writing 
Standard.
6.6 Self-Check and Generation Outputs
Before Submission, the Content Generator (human or, for AI-generated drafts, the reviewing human in a hybrid 
flow) SHALL perform a Self-Check covering the items in Table 6.6-A.
Item de Self-Check Critério de Aprovação
Estrutura do JSON Conforme Capítulo 3 (todos os campos obrigatórios presentes).
Cinco alternativas válidas Conforme RKBS-3.4.2 e RKBS-3.4.4.
officialAnswer resolvido Corresponde a uma das cinco alternativas (RKBS-3.4.3).
Aderência ao Capítulo 4 Voz editorial, estrutura do enunciado, terminologia (RKBS-4.x).
Ausência de dados de paciente real Nenhuma informação identificável (RKBS-4.7).
RKBS-6.6.1 — A draft that fails any Self-Check item SHALL be returned to Step 2 (Drafting) and SHALL 
NOT be submitted.
RKBS-6.6.2 — A draft that passes Self-Check SHALL transition reviewStatus from a pre-submission 
working state to draft and generate the corresponding Audit Object entry (RKBS-3.7.3) only at the moment 
of Submission (Step 4), not before.
6.7 Editorial Review Workflow
Editorial Review (Step 5) SHALL apply the Educational Writing Standard (Chapter 4) and the Editorial Review 
Rubric (Engineering Appendix G) to every submitted draft.
RKBS-6.7.1 — The Editorial Reviewer SHALL be a different individual than the Content Generator of the 
same EO, per RKBS-2.2.2.
RKBS-6.7.2 — The Editorial Reviewer SHALL assign an editorialScore (Chapter 3, Section 3.8) and 
SHALL annotate any rule violation found under Chapter 4 with a reference to the specific RKBS-4.x.x rule 
breached.
RKBS-6.7.3 — An EO with an editorialScore below the minimum threshold defined in Engineering 
Appendix G SHALL transition to needs-review and return to Step 2 (Drafting), per RKBS-3.7.1.
6.8 Error Conditions and Handling
This section enumerates the error conditions recognized at Stages 1–2 and the mandatory handling for each.


<!-- PAGE 27 -->

Condição de Erro Detecção Tratamento Obrigatório
Falha de schema (campo 
ausente/tipo errado)
Self-Check (6.6) ou 
validação automática
Bloquear Submissão; retornar ao Passo 2.
questionId não resolvível na Master 
Database
Self-Check ou validação 
automática
Bloquear Submissão; Content Generator 
SHALL corrigir a referência.
Conteúdo de origem não rastreável a 
uma fonte aprovada
Self-Check ou Editorial 
Review
Retornar ao Passo 2 com anotação 
obrigatória.
Editorial Score abaixo do mínimo 
(Apêndice G)
Editorial Review (6.7) reviewStatus → needs-review; retorno ao 
Passo 2.
Timeout de geração por IA sem draft 
utilizável
Monitoramento operacional 
(Capítulo 9)
Descartar tentativa; SHALL NOT gerar 
um objectId até que um draft válido 
exista.
RKBS-6.8.1 — Every error condition in Table 6.8-A SHALL be logged, and where the EO already has an 
objectId, the log entry SHALL be appended to its Audit Object.
RKBS-6.8.2 — An error condition SHALL NOT be silently corrected without recording the correction; 
silent correction violates the Auditability principle (RKBS-1.5.4).
6.9 Retry and Regeneration Policy
RKBS-6.9.1 — An EO returned to Step 2 (Drafting) following needs-review MAY be revised in place 
(same objectId) provided it has not yet reached reviewStatus rejected (RKBS-3.7.4).
RKBS-6.9.2 — There SHALL be no fixed limit on the number of Drafting iterations for a given objectId, 
but each iteration SHALL be recorded as a distinct Audit Object entry (RKBS-2.2.3).
RKBS-6.9.3 — Where regeneration via AI is used following a needs-review outcome, the regeneration 
prompt or instructions SHALL incorporate the specific rule violations recorded in RKBS-6.7.2, not a 
generic "try again" instruction, to ensure convergence.
6.10 Rollback Procedures
RKBS-6.10.1 — Rolling back an EO to a prior reviewStatus (e.g., from in-editorial-review back to draft) 
SHALL be performed only via the needs-review transition defined in Chapter 3, Section 3.7, never by 
direct manual reassignment of reviewStatus.
RKBS-6.10.2 — A rollback SHALL preserve all prior Audit Object entries; it SHALL NOT delete or 
overwrite the record of the stage that was rolled back from.
RKBS-6.10.3 — Where a rollback is triggered by a Reference Library update (RKBS-5.5.2) rather than a 
Stage 1–2 defect, it SHALL be tagged in the Audit Object as reference-triggered, distinguishing it from an 
ordinary editorial rollback.
6.11 State Transition Diagram
The following diagram consolidates the reviewStatus transitions governed by this chapter, in relation to the 
broader state machine of Chapter 3, Section 3.7.
(new) --Source Selection--> [pre-submission draft]
                                        |
                              Self-Check (6.6)
                          fail |            | pass
                                v            v
                       [Step 2: revise]   [draft] --Submission--> [in-
editorial-review]
                                                                          |
                                                                Editorial 
Review (6.7)
                                                          fail | 
| pass
                                                                v 
v
                                                        [needs-review]


<!-- PAGE 28 -->

[in-scientific-validation]
                                                                | 
(Chapter 5)
                                                        return to draft
                                                        (Step 2, RKBS-6.9.1)
6.12 Exception Handling
RKBS-6.12.1 — An EO that remains in reviewStatus in-editorial-review beyond the operational SLA 
defined in Chapter 9 SHALL be flagged for escalation, not silently left pending.
RKBS-6.12.2 — An EO that fails Self-Check (Section 6.6) repeatedly for the same rule across three or 
more iterations SHOULD be escalated to a second Content Generator or Editorial Reviewer for a fresh 
attempt, with justification recorded per RKBS-1.3.
6.13 Handoff to Scientific Validation
RKBS-6.13.1 — Handoff from Stage 2 to Stage 3 SHALL occur only when reviewStatus transitions to in-
scientific-validation, and SHALL carry forward the complete EO, including all Stage 1–2 Audit Object 
entries, to the Scientific Validator (Chapter 5).
RKBS-6.13.2 — No field populated during Stages 1–2 SHALL be modified during Stage 3 except 
clinicalRationale and its sub-fields, which are the exclusive output of Scientific Validation (Chapter 5, 
Section 5.1).
6.14 Workflow Metrics and Logging
Operational metrics for this workflow feed into the Production Metrics defined in Engineering Appendix I and 
the monitoring practices of Chapter 9.
● Average number of Drafting iterations per EO before Submission.
● Self-Check failure rate, broken down by failure category (Table 6.6-A).
● Editorial Review pass rate on first submission.
● Mean time in reviewStatus in-editorial-review before transition.
RKBS-6.14.1 — Workflow metrics SHALL be computed from the Audit Layer (RKBS-2.3) and SHALL 
NOT require any data outside the Audit Object and reviewStatus history already mandated by this chapter 
and Chapter 3.
— End of Chapter 6 —


<!-- PAGE 29 -->

Chapter 7 — Quality Assurance Standard
7.1 Introduction and Objective
This chapter governs Stage 4 of the pipeline (Quality Assurance, Chapter 2, Section 2.2), performed by the QA 
Analyst role. Where Chapter 5 validates scientific content and Chapter 4 governs writing style at the point of 
authorship, this chapter defines the independent, structural and cross-cutting verification that SHALL occur after 
both have been completed: schema conformance, quality-gate scoring, defect classification, regression detection 
against previously released content, cross-EO consistency, and Batch-level validation. This chapter is the last 
checkpoint before Audit (Chapter 8) and Release (Chapter 9).
RKBS-7.1.1 — No EO SHALL be assigned reviewStatus in-audit until it has passed every Quality Gate 
defined in Section 7.5.
RKBS-7.1.2 — The QA Analyst SHALL be a different individual from both the Content Generator and the 
Scientific Validator of the same EO (extending RKBS-2.2.2 to Stage 4).
7.2 QA Scope and Inputs
Stage 4 SHALL take as input a complete EO that has passed Stage 3, including its populated clinicalRationale, 
Validation Report (Chapter 5, Section 5.14), and full Audit Object history to date.
RKBS-7.2.1 — QA SHALL NOT re-adjudicate scientific correctness already settled in Stage 3; QA's scope 
is structural, editorial-consistency, and regression verification, not a re-run of Scientific Validation.
RKBS-7.2.2 — Where QA identifies a plausible scientific concern outside its scope, it SHALL return the 
EO to needs-review with a note directing re-entry at Stage 3, not attempt to resolve the concern itself.
7.3 Editorial Rubric and Scoring
The Editorial Review Rubric (Engineering Appendix G), first applied at Stage 2 (Chapter 6, Section 6.7), 
SHALL be re-verified at Stage 4 to confirm the editorialScore remains valid after Stage 3 changes to 
clinicalRationale.
Dimensão Peso Critério de Pontuação Máxima
Clareza do enunciado 25% Enunciado inequívoco, sem informação faltante ou 
supérflua (RKBS-4.3).
Qualidade das alternativas 20% Paralelismo gramatical, distratores plausíveis (RKBS-
4.4).
Qualidade da justificativa clínica 30% Rationale completo, sem redundância, evidence-mapped 
(RKBS-4.5, RKBS-5.7).
Terminologia e padronização 15% Conformidade com Apêndice D (RKBS-4.6).
Metadados 10% Classificação consistente (RKBS-3.6).
RKBS-7.3.1 — If Stage 3 modified clinicalRationale in a way that changes its Editorial Score by more than 
the tolerance defined in Engineering Appendix G, the EO SHALL be re-scored at Stage 4 rather than 
carrying forward the Stage 2 score unchanged.
7.4 Schema and Structural Validation
RKBS-7.4.1 — Every field defined in Chapter 3 SHALL be validated against Engineering Appendix F at 
Stage 4, independent of any validation already performed at Stages 1–3, to catch drift introduced during 
rework loops (RKBS-2.2.3).
RKBS-7.4.2 — Structural validation SHALL include: field presence, type conformance, enum-value 
conformance (e.g., metadata.specialty per Appendix D), and array-length constraints (e.g., exactly five 
alternatives, RKBS-3.4.2).
RKBS-7.4.3 — A structural validation failure SHALL block progression to Stage 5 regardless of 
editorialScore or Scientific Validation outcome.


<!-- PAGE 30 -->

7.5 Quality Gates
An EO SHALL pass all four Quality Gates, in order, to advance to reviewStatus in-audit.
Gate Critério de Aprovação Consequência da Reprovação
Gate 1 — Structural Zero falhas de schema (Seção 7.4) Retorno ao Estágio 1/2 conforme 
origem do defeito
Gate 2 — Editorial editorialScore ≥ limiar mínimo 
(Apêndice G)
Retorno ao Estágio 2 (Capítulo 6)
Gate 3 — Scientific Carry-
Forward
Validation Report presente, sem defeito 
crítico aberto (RKBS-5.15.2)
Retorno ao Estágio 3 (Capítulo 5)
Gate 4 — Consistency Sem conflito detectado na análise cross-
EO (Seção 7.8)
needs-review com anotação de conflito
RKBS-7.5.1 — Gates SHALL be evaluated in the order listed. A failure at an earlier Gate SHALL halt 
evaluation of later Gates until the earlier failure is resolved and the EO is resubmitted to Stage 4.
7.6 Failure Classification
Classe de Falha Definição Rota de Retorno
Structural Failure Violação de schema (Apêndice F). Estágio 1 (Geração) ou 2, conforme 
o campo afetado.
Editorial Failure editorialScore abaixo do limiar (Seção 
7.3).
Estágio 2 (Capítulo 6, Seção 6.7).
Scientific Carry-Forward 
Failure
Defeito científico crítico não resolvido 
antes do Estágio 4.
Estágio 3 (Capítulo 5).
Consistency Failure Conflito com outra EO liberada (RKBS-
5.8.1).
needs-review com investigação 
(Seção 7.8).
Regression Failure Divergência não justificada frente a uma 
versão anteriormente aprovada (Seção 
7.7).
needs-review; requer justificativa 
documentada.
RKBS-7.6.1 — Each failure SHALL be recorded with its class, per Table 7.6-A, in the EO's 
qualityObject.defects (Chapter 3, Section 3.8), including severity per RKBS-5.15.
7.7 Regression Detection
Regression detection guards against a rework loop (RKBS-2.2.3) unintentionally reintroducing a defect that had 
already been corrected in an earlier iteration of the same EO.
RKBS-7.7.1 — QA SHALL compare the current EO revision against its immediately prior reviewStatus-
approved revision (where one exists in the Audit Object) and SHALL flag any reintroduced defect 
previously recorded as resolved.
RKBS-7.7.2 — A detected regression SHALL be classified as a Regression Failure (Section 7.6) and 
SHALL require the responsible role's explicit justification if the reintroduced element is deliberate rather 
than accidental.
7.8 Cross-EO Consistency Analysis
This section operationalizes the Clinical Consistency Rules of Chapter 5, Section 5.8, at the QA stage.
RKBS-7.8.1 — QA SHALL check the EO's clinical assertions against the Reference Library's current state 
(Chapter 5, Section 5.3) and against other released EOs sharing the same metadata.tags or clinical topic, 
using the Reference Library as the point of comparison rather than free-text similarity.
RKBS-7.8.2 — An unexplained contradiction found under RKBS-7.8.1 SHALL be classified as a 
Consistency Failure (Section 7.6) and SHALL route to needs-review with both conflicting EOs referenced 
in the audit note.


<!-- PAGE 31 -->

7.9 Batch-Level Validation
In addition to per-EO validation, QA SHALL validate the aggregate properties of the Batch (Engineering 
Appendix H) an EO is intended to join.
RKBS-7.9.1 — QA SHALL verify that the Batch's aggregate composition (distribution across 
metadata.specialty, metadata.difficultyLevel) matches the exam-blueprint targets referenced in Engineering 
Appendix D.
RKBS-7.9.2 — QA SHALL verify that no two EOs within the same Batch share a questionId, and that no 
EO within the Batch has an unresolved supersedes reference (Chapter 3, Section 3.10) to another EO in the 
same Batch.
7.10 QA Checklist
The qualityObject.qaChecklist field (Chapter 3, Section 3.8) SHALL record the outcome of each item below for 
every EO processed at Stage 4.
● schema-valid — Gate 1 outcome (Section 7.4).
● editorial-score-valid — Gate 2 outcome (Section 7.3).
● scientific-carry-forward-valid — Gate 3 outcome.
● consistency-valid — Gate 4 outcome (Section 7.8).
● regression-check-passed — Section 7.7 outcome.
● batch-composition-compatible — Section 7.9 outcome, evaluated at Batch assembly time.
RKBS-7.10.1 — Every checklist item SHALL record a status of pass or fail; a status SHALL NOT be 
omitted or left pending once Stage 4 processing begins.
7.11 QA Report Structure
Campo Tipo Descrição
reportId string (UUID) Identificador único do relatório de QA.
qaAnalystRole string QA Analyst responsável (Capítulo 1, 1.6).
gatesResult array[object] Resultado de cada Quality Gate (Seção 7.5), na 
ordem avaliada.
failuresFound array[object] Falhas classificadas por classe e severidade (Seção 
7.6).
regressionFlags array[object] Regressões detectadas (Seção 7.7), se houver.
consistencyFlags array[object] Conflitos cross-EO detectados (Seção 7.8), se houver.
outcome string (enum: approved, 
needs-review)
Resultado do Estágio 4.
RKBS-7.11.1 — A QA Report SHALL be generated for every Stage 4 pass and attached to the 
corresponding Audit Object entry, regardless of outcome.
RKBS-7.11.2 — A worked example of a conforming QA Report is provided in Engineering Appendix M.
7.12 Release Criteria
This section defines the EO-level preconditions for eligibility toward release; Batch-level release conditions are 
governed separately by Engineering Appendix H.
RKBS-7.12.1 — An EO SHALL be eligible for reviewStatus approved only if all four Quality Gates 
(Section 7.5) passed, qualityObject.criticalDefectCount equals zero (RKBS-3.8.2), and no open 
regressionFlags or consistencyFlags remain in its QA Report.
RKBS-7.12.2 — An EO meeting RKBS-7.12.1 SHALL still require a successful Audit (Chapter 8) before 
reviewStatus may become approved; Stage 4 approval alone is necessary but not sufficient.


<!-- PAGE 32 -->

7.13 Quality Metrics
QA-derived metrics feed the Production Metrics of Engineering Appendix I.
● Quality Gate pass rate, per gate, across all EOs processed in a given period.
● Average number of Stage 4 rework loops per EO before approval.
● Regression rate: proportion of EOs with at least one flagged regression.
● Consistency conflict rate, broken down by metadata.specialty.
RKBS-7.13.1 — Quality Metrics SHALL be computed exclusively from QA Reports and the Audit Layer 
(RKBS-2.3), ensuring they are reproducible independent of the underlying storage implementation.
— End of Chapter 7 —


<!-- PAGE 33 -->

Chapter 8 — Audit Protocol
8.1 Introduction and Objective
This chapter governs Stage 5 of the pipeline (Audit, Chapter 2, Section 2.2), performed by the Auditor role. 
Audit is the final independent verification before an EO may reach reviewStatus approved and, subsequently, be 
included in a released Batch (Chapter 9). Where Stage 4 (Chapter 7) verifies structural and cross-cutting quality, 
Audit verifies that the entire pipeline — Generation, Editorial Review, Scientific Validation, and QA — was 
itself correctly executed and correctly recorded. Audit is therefore a check on the process as much as on the 
artifact, giving full technical substance to the Auditability principle (RKBS-1.5.4).
RKBS-8.1.1 — No EO SHALL reach reviewStatus approved without having passed an Audit as defined in 
this chapter, regardless of how strong its Stage 2–4 outcomes were.
RKBS-8.1.2 — The Auditor role SHALL be independent of the Content Generator, Editorial Reviewer, 
Scientific Validator, and QA Analyst who worked on the same EO (extending RKBS-2.2.2 and RKBS-7.1.2 
to Stage 5).
8.2 Audit Scope and Independence
RKBS-8.2.1 — Audit SHALL verify two distinct things for every sampled EO: (a) that the EO itself 
conforms to Chapters 3–7, and (b) that its Audit Object accurately and completely reflects the process that 
produced it.
RKBS-8.2.2 — The Auditor SHALL have read access to the full Audit Object, Validation Report (Chapter 
5, Section 5.14), and QA Report (Chapter 7, Section 7.11) of every EO under audit, and SHALL NOT rely 
on summaries alone.
RKBS-8.2.3 — Audit findings SHALL be recorded independently of the roles being audited; an Auditor 
SHALL NOT allow a Content Generator, Editorial Reviewer, Scientific Validator, or QA Analyst to alter 
an audit finding once recorded.
8.3 Audit Levels
The RKBS defines three levels of audit intensity, applied according to the sampling methodology of Section 8.5.
Nível Escopo Quando Aplicado
Level 1 — Structural Audit Confere presença e integridade do Audit Object, 
Validation Report e QA Report; não reavalia 
conteúdo clínico.
Aplicado a 100% das EOs antes da 
Release.
Level 2 — Standard Audit Reexecuta amostralmente as verificações de 
Capítulos 4, 5 e 7 sobre o conteúdo da EO.
Aplicado à amostra definida em 8.5.
Level 3 — Deep Audit Auditoria completa incluindo re-validação 
científica independente e revisão editorial 
completa.
Aplicado a EOs com 
scientificExceptionFlag (RKBS-5.6) 
ou histórico de regressão (RKBS-
7.7).
RKBS-8.3.1 — Every EO SHALL undergo at least a Level 1 Audit before reviewStatus may become 
approved.
RKBS-8.3.2 — An EO flagged with scientificExceptionFlag (RKBS-5.6.1) or with any recorded regression 
(RKBS-7.7.1) SHALL be escalated automatically to Level 3, regardless of sampling outcome.
8.4 Audit Categories
Within each Audit Level, findings SHALL be classified into one of four categories.
Categoria Descrição
Process Compliance O pipeline foi seguido na ordem correta, com os papéis corretos (Capítulo 2, 
Seção 2.2).
Content Compliance A EO em si conforma aos Capítulos 3–5 (estrutura, escrita, ciência).
Documentation Compliance Audit Object, Validation Report e QA Report estão completos e consistentes


<!-- PAGE 34 -->

Categoria Descrição
entre si.
Governance Compliance A versão da RKBS declarada (rkbsVersion) corresponde à vigente no momento 
de cada evento (RKBS-3.9.2).
RKBS-8.4.1 — Every audit finding SHALL be tagged with exactly one category from Table 8.4-A. A 
finding that spans multiple categories SHALL be recorded as separate findings, one per category.
8.5 Sampling Methodology
RKBS-8.5.1 — Level 2 Standard Audits SHALL sample a minimum percentage of each production Batch, 
as defined in Engineering Appendix H, stratified by metadata.specialty (Chapter 3, Section 3.6) to avoid 
systematic blind spots.
RKBS-8.5.2 — Sampling SHALL be randomized within each stratum, using a documented, reproducible 
method; the Auditor SHALL NOT hand-pick which EOs to audit within a stratum.
RKBS-8.5.3 — Any EO that previously failed an audit (Section 8.7) within the same Batch cycle SHALL 
be included in the sample for re-audit, regardless of the random draw.
8.6 Audit Execution Workflow
[in-audit]
     |
     v
Level 1 — Structural Audit (8.3) --- fail ---> Finding logged (8.4) --> 
Corrective Action (8.8)
     | pass
     v
Sampling Decision (8.5) --- not sampled ---> proceed to reviewStatus approved
     | sampled
     v
Level 2 — Standard Audit --- fail ---> Finding logged --> Corrective Action --> 
Revalidation (8.9)
     | pass
     v
Escalation Check (8.3.2) --- triggers ---> Level 3 — Deep Audit
     | no trigger / Level 3 pass
     v
reviewStatus -> approved
RKBS-8.6.1 — Every step in the workflow above SHALL generate an Audit Object entry, including steps 
that result in no finding.
8.7 Findings, Severity, and Revalidation
Severidade do Achado Definição Ação Obrigatória
Observation Desvio menor sem impacto em corretude ou 
processo (ex.: formatação de metadado).
Registrado; não bloqueia approved.
Non-Conformity Violação de uma regra RKBS-x.x.x sem 
comprometer a resposta oficial.
Bloqueia approved até Corrective 
Action (8.8).
Critical Finding Violação que compromete a corretude científica, 
a integridade do processo, ou a rastreabilidade.
Bloqueia approved; requer 
Revalidação completa (8.9).
RKBS-8.7.1 — A Critical Finding SHALL trigger mandatory Revalidation: the EO SHALL return to the 
earliest pipeline stage implicated by the finding (Stage 1–4), not merely to Stage 5 re-audit.
RKBS-8.7.2 — Revalidation following a Critical Finding SHALL be performed by roles independent of 
those responsible for the original finding, where feasible.
8.8 Corrective Actions
RKBS-8.8.1 — Every Non-Conformity or Critical Finding SHALL have an associated Corrective Action 
recorded, specifying the responsible role, the stage to which the EO returns, and the expected remediation.


<!-- PAGE 35 -->

RKBS-8.8.2 — A Corrective Action SHALL be verified by the Auditor upon the EO's return to Stage 5, 
closing the finding only when the original condition is confirmed resolved, not merely reported as resolved.
RKBS-8.8.3 — Corrective Actions affecting more than one EO (a systemic issue, e.g., a Reference Library 
error, RKBS-5.5) SHALL be logged once as a systemic finding and linked to every affected EO, rather than 
duplicated per EO.
8.9 Revalidation
RKBS-8.9.1 — Revalidation SHALL repeat, in full, every stage between the point of return (RKBS-8.7.1) 
and Stage 5, including generating new Audit Object entries; it SHALL NOT reuse prior-stage sign-offs 
from before the finding.
RKBS-8.9.2 — An EO undergoing Revalidation SHALL retain its objectId (distinct from the rejected-and-
recreated case of RKBS-3.7.4); Revalidation is a rework loop, not a termination.
8.10 Traceability Requirements
RKBS-8.10.1 — Every audit finding SHALL reference the specific RKBS-x.x.x rule(s) violated, the Audit 
Object entries examined, and the identity (role) of every actor involved in the audited stages.
RKBS-8.10.2 — An Auditor SHALL be able to reconstruct, from the Audit Object alone, the complete 
lifecycle of any EO from Generation to the current audit, without needing to consult any system outside the 
Audit Layer (RKBS-2.3).
8.11 Historical Records and Retention
RKBS-8.11.1 — Audit records, Validation Reports, and QA Reports SHALL be retained for the full 
production lifetime of the EO, including after release, and SHALL NOT be purged by routine data-retention 
processes.
RKBS-8.11.2 — Where an EO is superseded (RKBS-3.10.2) or a Batch is rolled back (Chapter 9), the 
historical audit record of the superseded or rolled-back version SHALL be preserved, not deleted, per the 
append-only requirement of RKBS-2.3.2.
8.12 Audit Reports
Campo Tipo Descrição
reportId string (UUID) Identificador único do relatório de auditoria.
auditLevel string (enum: 1, 2, 3) Nível aplicado (Seção 8.3).
auditorRole string Auditor responsável (Capítulo 1, 1.6).
findings array[object] Achados, cada um com categoria (8.4) e severidade 
(8.7).
correctiveActions array[object] Ações corretivas associadas (Seção 8.8).
revalidationRequired boolean Indica se Revalidação (Seção 8.9) foi acionada.
outcome string (enum: approved, 
needs-review, rejected)
Resultado do Estágio 5.
RKBS-8.12.1 — An Audit Report SHALL be generated for every EO passing through Stage 5, at every 
Audit Level applied, and SHALL be attached to the corresponding Audit Object entry.
RKBS-8.12.2 — A worked example of a conforming Audit Report is provided in Engineering Appendix L.
8.13 Audit Metrics
● Finding rate by category (Table 8.4-A) and by severity (Table 8.7-A).
● Proportion of sampled EOs escalated from Level 2 to Level 3.
● Mean time from in-audit to approved, including Revalidation cycles.
● Systemic Corrective Action count (RKBS-8.8.3), as a signal of upstream process issues rather than 
isolated EO defects.


<!-- PAGE 36 -->

RKBS-8.13.1 — Audit Metrics SHALL feed the Production Metrics of Engineering Appendix I and 
SHALL be computed exclusively from Audit Reports and the Audit Layer.
— End of Chapter 8 —


<!-- PAGE 37 -->

Chapter 9 — Operational Specification
9.1 Introduction and Objective
This chapter governs Stage 6 of the pipeline (Release, Chapter 2, Section 2.2) and the ongoing operational 
management of Batches once assembled: how EOs are grouped into Batches and processed as production jobs, 
how interrupted jobs are resumed, how a released Batch is rolled back if necessary, how work hands off 
between environments, how released and superseded content is archived, and how the system is monitored in 
production. Where Chapters 6–8 govern the lifecycle of a single EO, this chapter governs the lifecycle of the 
Batch and of the production system as a whole.
RKBS-9.1.1 — The Release Manager role (Chapter 1, Section 1.6) SHALL be the sole owner of the 
procedures defined in this chapter, though execution MAY be automated under the Release Manager's 
authorization.
RKBS-9.1.2 — No procedure in this chapter SHALL bypass the environment separation defined in Chapter 
2, Section 2.4.
9.2 Batch Definition and Lifecycle
A Batch (Chapter 1, Section 1.4) is the unit of production release. Its lifecycle SHALL follow the states defined 
in Table 9.2-A.
Estado do Batch Significado
assembling EOs aprovadas (reviewStatus approved) sendo agrupadas conforme Apêndice H.
validating Verificação agregada da Batch Release Policy (Apêndice H) em andamento.
ready Todas as condições da Batch Release Policy satisfeitas; aguardando autorização do 
Release Manager.
released Publicada em Produção; consumida pela aplicação candidate-facing (RKBS-2.5).
rolled-back Removida de Produção após liberação, per Seção 9.5.
archived Retirada de circulação ativa, preservada per Seção 9.7.
RKBS-9.2.1 — A Batch SHALL only include EOs with reviewStatus approved (Chapter 3, Section 3.7); an 
EO in any other reviewStatus SHALL NOT be added to an assembling Batch.
RKBS-9.2.2 — A Batch SHALL transition through the states of Table 9.2-A in order; it SHALL NOT 
move from assembling directly to released, skipping validating and ready.
9.3 Production Jobs
A Production Job is the automated or semi-automated execution unit that performs Batch assembly, validation, 
or release.
RKBS-9.3.1 — Every Production Job SHALL be idempotent: re-running the same job against the same 
input state SHALL NOT produce a different outcome or duplicate Audit Object entries.
RKBS-9.3.2 — Every Production Job SHALL emit a job log entry containing a jobId, start and end 
timestamps, the rkbsVersion in effect, and a status of success, failure, or partial.
RKBS-9.3.3 — A Production Job SHALL NOT modify EOs outside the Batch it was invoked for.
9.4 Resume Procedures
This section governs recovery when a Production Job is interrupted before completion (e.g., infrastructure 
failure).
RKBS-9.4.1 — An interrupted Production Job SHALL be resumable from its last successfully committed 
step, as determined by its job log (RKBS-9.3.2), and SHALL NOT restart from the beginning by default.
RKBS-9.4.2 — Resume SHALL re-verify the state of every EO in scope before continuing, in case another 
process altered an EO's reviewStatus during the interruption.


<!-- PAGE 38 -->

RKBS-9.4.3 — If a resumed job detects a state inconsistent with its last known checkpoint, it SHALL halt 
and escalate per Section 9.11, rather than proceeding on stale assumptions.
9.5 Rollback
Batch-level rollback is distinct from the EO-level rollback of Chapter 6, Section 6.10; it governs removing an 
already-released Batch from Production.
RKBS-9.5.1 — A released Batch MAY be rolled back only by explicit Release Manager authorization, 
recorded with a documented reason (e.g., a Critical Finding discovered post-release, Chapter 8, Section 
8.7).
RKBS-9.5.2 — Rollback SHALL transition the Batch to rolled-back and SHALL NOT delete the Batch's 
historical record; the released Batch's content and audit trail SHALL be preserved per RKBS-8.11.2.
RKBS-9.5.3 — Rollback of a Batch SHALL NOT automatically revert the reviewStatus of its constituent 
EOs to a pre-approved state; each affected EO SHALL be individually re-routed to Revalidation (Chapter 8, 
Section 8.9) if the rollback reason implicates it specifically.
9.6 Handoff
Handoff governs the controlled transfer of a Batch or EO set between environments (Chapter 2, Section 2.4) or 
between operational teams.
RKBS-9.6.1 — A handoff from Staging to Production SHALL occur only as part of the Release Workflow 
(Section 9.8) and SHALL be logged with the identities of the handing-off and receiving roles.
RKBS-9.6.2 — A handoff package SHALL include the complete Batch content, its aggregate QA and 
Audit Reports (Chapters 7–8), and the rkbsVersion under which it was produced.
RKBS-9.6.3 — An incomplete handoff (missing any element of RKBS-9.6.2) SHALL be rejected by the 
receiving environment's validation and SHALL NOT be partially accepted.
9.7 Archiving
RKBS-9.7.1 — A Batch or EO removed from active circulation (superseded, rolled back, or retired due to 
exam-cycle obsolescence) SHALL be archived, not deleted, preserving full traceability per RKBS-1.5.1.
RKBS-9.7.2 — Archived content SHALL remain queryable by Auditors and Governance reviewers 
(Chapter 10) but SHALL NOT be included in active Batch assembly (Section 9.2) or served to the 
candidate-facing application.
RKBS-9.7.3 — Archiving SHALL record a reason code (e.g., superseded, rolled-back, exam-cycle-retired) 
and a timestamp, as a distinct Audit Object entry.
9.8 Release Workflow
[ready]
   |
   v
Release Manager Authorization (9.1.1)
   |
   v
Handoff Staging -> Production (9.6) --- incomplete ---> Reject, return to 
[assembling]
   |  complete
   v
Batch Release Policy final check (Appendix H)
   |  pass                              | fail
   v                                    v
[released]                    Return to [validating] with findings logged
   |
   v
Production Monitoring begins (9.9)


<!-- PAGE 39 -->

RKBS-9.8.1 — The Release Workflow SHALL be the only path by which a Batch reaches state released; 
no direct write to Production (RKBS-2.4.1) SHALL bypass this workflow.
9.9 Operational SLAs and Production Monitoring
Métrica de SLA Alvo Operacional
Tempo médio em reviewStatus in-editorial-
review
Definido por acordo operacional; monitorado per RKBS-
6.12.1.
Tempo médio de assembling a released Monitorado por Batch; desvios acionam revisão do Release 
Manager.
Disponibilidade da aplicação candidate-facing 
(Batches released)
Monitorada continuamente per RKBS-2.8.
Tempo de resposta a um incidente crítico (Seção 
9.11)
Conforme política de governança (Capítulo 10).
RKBS-9.9.1 — Production Monitoring SHALL track the state of every released Batch continuously and 
SHALL alert the Release Manager if a released Batch becomes unreadable or fails an integrity check 
(RKBS-2.8.2).
9.10 Operational Metrics
● Batch throughput: number of Batches reaching released per operational period.
● Rollback frequency and root-cause distribution (Section 9.5).
● Resume frequency and mean recovery time (Section 9.4).
● Archive volume by reason code (Section 9.7).
RKBS-9.10.1 — Operational Metrics SHALL be aggregated into the Production Metrics defined in 
Engineering Appendix I, alongside the Workflow Metrics (Chapter 6, Section 6.14), Quality Metrics 
(Chapter 7, Section 7.13), and Audit Metrics (Chapter 8, Section 8.13).
9.11 Incident Response
RKBS-9.11.1 — Any operational anomaly that could compromise the integrity of a released Batch (data 
corruption, unresolvable state inconsistency per RKBS-9.4.3, unauthorized modification) SHALL be treated 
as an incident and SHALL trigger the escalation path defined in Chapter 10's governance model.
RKBS-9.11.2 — An incident SHALL be logged with its detection time, affected Batches/EOs, root cause 
once determined, and the corrective or rollback action taken (Section 9.5).
RKBS-9.11.3 — Incident records SHALL be retained under the same historical-record requirements as 
Audit Reports (RKBS-8.11.1) and SHALL be reviewable by Governance (Chapter 10).
— End of Chapter 9 —


<!-- PAGE 40 -->

Chapter 10 — Governance and Final Provisions
10.1 Introduction and Constitutional Status
This chapter is the constitutional foundation of the RKBS: it defines who has authority to change the 
specification, how that authority is exercised, how rules are proposed, adopted, deprecated, and retired, how 
compliance is enforced, and how the document itself is published and retired. Every rule in Chapters 1–9 derives 
its binding force from the process defined here. Where any procedural question arises that is not explicitly 
answered elsewhere in the RKBS, this chapter governs by default.
RKBS-10.1.1 — This chapter SHALL take precedence over all other chapters on any matter of process, 
authority, or versioning. On matters of technical or scientific substance, Chapters 1–9 remain authoritative.
RKBS-10.1.2 — No provision of this chapter SHALL be waived informally. Any deviation SHALL follow 
the change-control process defined in Section 10.5.
10.2 Authority and Precedence
This section establishes the order of precedence among sources of authority governing the RKBS and the EOs it 
produces.
Ordem Fonte de Autoridade Escopo
1 Gabarito oficial do INEP (Capítulo 1, 1.4) Corretude da officialAnswer; nunca 
sobreposta pela RKBS.
2 Este documento (RKBS v2.0, versão vigente) Toda a estrutura, processo e padrão 
editorial/científico.
3 Diretrizes clínicas brasileiras vigentes (Capítulo 5) Conteúdo clínico, sujeito à hierarquia 
de evidências.
4 Decisões operacionais do Release Manager (Capítulo 9) Execução tática dentro dos limites 
definidos pela RKBS.
RKBS-10.2.1 — No internal decision, tool configuration, or individual preference SHALL override the 
order of precedence in Table 10.2-A.
RKBS-10.2.2 — Where INEP's official answer key and the RKBS's scientific validation genuinely conflict, 
the official answer key SHALL prevail for officialAnswer, and the conflict SHALL be documented as a 
Scientific Exception (Chapter 5, Section 5.6), not silently resolved in favor of either side.
10.3 Governance Body and Responsibilities
The RKBS is governed collectively by the stakeholder roles defined in Chapter 1, Section 1.6, acting within the 
authorities defined below. No single role SHALL unilaterally amend the RKBS.
Papel Responsabilidade de Governança
Release Manager Propõe e prioriza mudanças operacionais (Capítulo 9); solicita revisões de 
versão.
Scientific Validator(s) Propõe e revisa mudanças a Capítulo 5 e à Reference Library (Apêndice E).
Editorial Reviewer(s) Propõe e revisa mudanças a Capítulo 4 e ao vocabulário controlado (Apêndice 
D).
Auditor Propõe mudanças decorrentes de achados sistêmicos (Capítulo 8, Seção 8.8); 
guardião da conformidade histórica.
Governance Custodian Papel responsável por consolidar propostas, manter o Rule Index e publicar 
novas versões (Seção 10.15).
RKBS-10.3.1 — A Governance Custodian role SHALL exist, distinct from the pipeline roles of Chapter 1, 
responsible for maintaining the RKBS document itself, independent of any single EO's production.
RKBS-10.3.2 — The Governance Custodian MAY be held by the same individual who holds another role 
(RKBS-1.6), but decisions under this chapter SHALL be recorded under the Governance Custodian 
capacity specifically.


<!-- PAGE 41 -->

10.4 Change-Control Process
Every change to the RKBS — a new rule, a rule amendment, a rule deprecation, or a structural change — 
SHALL follow the same five-step process.
Etapa Descrição
1. Proposta Qualquer papel de governança (Seção 10.3) submete uma proposta com racional e 
regra(s) afetada(s).
2. Revisão Revisão pelos papéis afetados pela mudança (ex.: mudança de Capítulo 5 revisada 
por Scientific Validators).
3. Classificação de 
Impacto
Classificada como PATCH, MINOR ou MAJOR (RKBS-1.7.1).
4. Aprovação Aprovada pelo Governance Custodian; mudanças MAJOR requerem aprovação 
explícita registrada de todos os papéis de governança.
5. Publicação Nova versão publicada per Seção 10.15; Rule Index e Compliance Matrix 
atualizados.
RKBS-10.4.1 — No change SHALL skip the Review step (Step 2), even for changes proposed by the 
Governance Custodian.
RKBS-10.4.2 — Every proposal, whether adopted or rejected, SHALL be logged permanently in the 
Revision History (front matter of the consolidated RKBS document).
10.5 Rule Lifecycle
Every RKBS-x.x.x rule SHALL progress through the lifecycle states defined in Table 10.5-A.
Estado da Regra Significado
Proposed Submetida per Seção 10.4, ainda não aprovada.
Active Em vigor; aplicável a toda produção sob a rkbsVersion corrente.
Deprecated Marcada para remoção futura; ainda aplicável, mas não SHALL be relied upon in 
new implementations.
Retired Não mais aplicável; preservada apenas para referência histórica (Seção 10.7).
RKBS-10.5.1 — A rule SHALL spend at least one MINOR version cycle in Deprecated status before being 
Retired, except where a Critical Finding (Chapter 8, Section 8.7) necessitates immediate retirement.
RKBS-10.5.2 — Retired rules SHALL remain listed in the Rule Index (consolidated document back 
matter) with their retirement version and reason, and SHALL NOT be renumbered or reused for a different 
rule.
10.6 Deprecation Policy
RKBS-10.6.1 — Deprecating a rule SHALL require identifying every EO, Batch, or process currently 
relying on it, and providing a documented migration path before or concurrent with deprecation.
RKBS-10.6.2 — A Deprecated rule SHALL continue to be enforced during audits (Chapter 8) until it 
reaches Retired status; deprecation SHALL NOT be treated as immediate suspension of enforcement.
RKBS-10.6.3 — Deprecation of a rule underlying a released Batch SHALL NOT itself trigger rollback 
(Chapter 9, Section 9.5); rollback requires an independent finding under Chapter 8.
10.7 Backward Compatibility and Non-Regression
This section formalizes, at the governance level, the Non-Regression principle first stated in Chapter 1, Section 
1.5 (RKBS-1.5.6).
RKBS-10.7.1 — A MINOR or PATCH version change SHALL NOT alter the meaning of any Active rule 
in a way that would change the compliance outcome of a previously approved EO.
RKBS-10.7.2 — A MAJOR version change MAY alter compliance outcomes prospectively but SHALL 
NOT be applied retroactively to Batches already in state released (Chapter 9, Section 9.2) without an 
explicit, separately governed migration decision under Section 10.8.


<!-- PAGE 42 -->

RKBS-10.7.3 — Every version change SHALL include a stated compatibility declaration: full backward 
compatibility, compatible with migration, or breaking, as part of its Revision History entry.
10.8 Migration Requirements
RKBS-10.8.1 — A MAJOR version change SHALL be accompanied by a Migration Guide (Engineering 
Appendix N) detailing every structural or rule change affecting existing EOs, Batches, or Reference Library 
entries.
RKBS-10.8.2 — Migration of released Batches to a new MAJOR version SHALL be optional unless a 
Critical Finding (Chapter 8, Section 8.7) specifically requires it; unmigrated Batches SHALL remain valid 
under the rkbsVersion they were released against.
RKBS-10.8.3 — All newly generated EOs SHALL be produced under the current Active rkbsVersion; 
migration requirements apply to existing content, not to new production.
10.9 Future Revisions
RKBS-10.9.1 — Any stakeholder role (Section 10.3) MAY propose a future revision at any time via the 
Change-Control Process (Section 10.4); there SHALL be no fixed revision schedule that precludes ad hoc 
proposals.
RKBS-10.9.2 — The Governance Custodian SHALL maintain a public Roadmap section, distinct from the 
normative chapters, recording proposed but not-yet-adopted future work (e.g., the Stage 5 roadmap items 
referenced in the original project draft).
10.10 Compliance and Enforcement
RKBS-10.10.1 — Compliance with the RKBS SHALL be enforced primarily through the Quality Gates 
(Chapter 7, Section 7.5) and the Audit Protocol (Chapter 8), not through ad hoc manual review outside 
those mechanisms.
RKBS-10.10.2 — The Compliance Matrix (consolidated document back matter) SHALL map every 
chapter to its corresponding enforcement mechanism, and SHALL be kept current with every version 
change.
10.11 Non-Compliance Consequences
Tipo de Não Conformidade Consequência
EO individual não conforme Bloqueio de progressão no pipeline (Capítulos 6–8); não afeta outras 
EOs.
Falha sistêmica (múltiplas EOs) Corrective Action sistêmica (RKBS-8.8.3); pode pausar assembling 
de novas Batches (Capítulo 9) até resolução.
Violação do processo de governança 
(Seção 10.4)
Mudança revertida; proponente notificado; registrado na Revision 
History.
RKBS-10.11.1 — No non-compliance SHALL be resolved by silently lowering a threshold (e.g., the 
Editorial Score minimum, Appendix G) without following the Change-Control Process (Section 10.4).
10.12 Legal Scope and Limitations
RKBS-10.12.1 — The RKBS is an internal engineering and editorial specification for the iMedFlow 
platform. It does not constitute, and SHALL NOT be represented as, an official publication of INEP or any 
governmental body responsible for the REVALIDDA examination.
RKBS-10.12.2 — Nothing in the RKBS SHALL be construed as guaranteeing a candidate's performance 
on the official REVALIDDA examination; the RKBS governs the quality of practice content, not 
examination outcomes.
RKBS-10.12.3 — Clinical content produced under the RKBS is for educational purposes within the 
iMedFlow platform and SHALL NOT be represented as individualized clinical guidance for any real 
patient.


<!-- PAGE 43 -->

10.13 Publication Policy
RKBS-10.13.1 — Every Active version of the RKBS SHALL be published as a single consolidated 
document (front matter, Chapters 1–10, Engineering Appendices, back matter) per Section 10.16, 
superseding the previous consolidated document.
RKBS-10.13.2 — Draft or in-progress chapters MAY circulate individually during authoring, per the 
process already used to produce Chapters 1–10 of this version, but SHALL NOT be treated as authoritative 
until incorporated into a published consolidated version.
RKBS-10.13.3 — The document header (Chapter 1 cover, Section 1.1) SHALL always reflect the true 
status of the document: Draft, Pre-Production Draft, or Production.
10.14 Document Lifecycle and Retirement
RKBS-10.14.1 — An entire RKBS version SHALL be retired only when superseded by a new MAJOR 
version whose Migration Guide (Section 10.8) explicitly supersedes it; a version SHALL NOT be silently 
abandoned.
RKBS-10.14.2 — Retired versions SHALL remain archived and accessible for as long as any Batch 
produced under them remains in state released or archived (Chapter 9, Section 9.7).
10.15 Rule Index and Compliance Matrix Maintenance
RKBS-10.15.1 — The Governance Custodian SHALL maintain a complete Rule Index (every RKBS-x.x.x 
rule, its chapter, its lifecycle state per Section 10.5) as part of the consolidated document's back matter.
RKBS-10.15.2 — The Compliance Matrix and Rule Index SHALL be regenerated, not hand-edited 
independently of the chapters, whenever a new version is published, to prevent drift between the normative 
text and its index.
10.16 Dispute Resolution
RKBS-10.16.1 — A disagreement between two stakeholder roles about the correct application of a rule 
SHALL first be resolved by appeal to the Guiding Principles of Chapter 1, Section 1.5, as the interpretive 
foundation of the entire RKBS.
RKBS-10.16.2 — If no resolution is reached under RKBS-10.16.1, the matter SHALL be escalated to the 
Governance Custodian for a binding interpretation, which SHALL itself be logged and, if it reveals a 
genuine gap, SHALL trigger a proposal under Section 10.4.
10.17 Final Provisions
RKBS-10.17.1 — This RKBS v2.0, comprising Chapters 1 through 10 and Engineering Appendices A 
through O, constitutes the complete and binding specification for the generation, review, validation, quality 
assurance, audit, and operational release of REVALIDDA Educational Objects within the iMedFlow 
platform, effective upon publication per Section 10.13.
RKBS-10.17.2 — Where a future situation arises that no chapter or appendix addresses, it SHALL be 
resolved by appeal to the Guiding Principles (Chapter 1, Section 1.5) and SHALL be proposed as a new 
rule under Section 10.4 rather than left as an undocumented exception.
RKBS-10.17.3 — This chapter, and the RKBS as a whole, SHALL be reviewed no less than once per 
MAJOR version cycle to confirm it still reflects actual governance practice, per RKBS-10.9.1.
— End of Chapter 10 —


<!-- PAGE 44 -->

Engineering Appendices
The following appendices provide the reference-level artifacts referenced throughout Chapters 1–10: schemas, 
controlled vocabularies, rubrics, policies, and worked examples. Appendices are reference material, not 
narrative chapters; each SHALL be kept in sync with the chapter(s) that reference it per the Change-Control 
Process (Chapter 10, Section 10.4).


<!-- PAGE 45 -->

Appendix A — Repository Structure
This appendix defines the logical repository structure used to implement the RKBS Educational Object Layer, 
Master Database Layer, and Audit Layer (Chapter 2, Section 2.3). It is descriptive of the reference 
implementation; concrete storage technology remains an implementation choice per RKBS-2.1.2.
Diretório / Coleção Conteúdo
/eo/drafts EOs em reviewStatus draft ou in-editorial-review (Estágios 1–2).
/eo/validation EOs em in-scientific-validation (Estágio 3).
/eo/qa EOs em in-qa (Estágio 4).
/eo/audit EOs em in-audit (Estágio 5).
/eo/approved EOs approved, aguardando composição de Batch.
/batches/{batchId} Batches em qualquer estado (Capítulo 9, Seção 9.2).
/master-database Réplica somente leitura da Master Database (Capítulo 1, 1.4).
/reference-library Entradas da Scientific Reference Library (Apêndice E).
/audit-log Audit Layer append-only (RKBS-2.3.2).
/archive Conteúdo arquivado (Capítulo 9, Seção 9.7).
RKBS-A.1 — Each top-level path in Table A-1 SHALL correspond to exactly one logical layer or lifecycle 
stage defined in Chapters 2–3; no path SHALL mix EOs from more than one reviewStatus category.
— End of Appendix A —


<!-- PAGE 46 -->

Appendix B — Repository Tree
Illustrative directory tree for a reference implementation, consistent with Appendix A.
repository-root/
├── eo/
│   ├── drafts/
│   ├── validation/
│   ├── qa/
│   ├── audit/
│   └── approved/
├── batches/
│   └── {batchId}/
│       ├── manifest.json
│       └── eo/
├── master-database/
├── reference-library/
│   ├── entries/
│   └── index.json
├── audit-log/
│   └── {objectId}/
└── archive/
    ├── batches/
    └── eo/
RKBS-B.1 — The manifest.json file at the root of each Batch directory SHALL enumerate every EO 
objectId included, its questionId, and the Batch's current lifecycle state (Chapter 9, Table 9.2-A).
— End of Appendix B —


<!-- PAGE 47 -->

Appendix C — EO JSON Schema
This appendix provides the formal JSON Schema (draft-07 style, abbreviated) corresponding to the Educational 
Object structure defined narratively in Chapter 3. In case of any discrepancy, Chapter 3 is authoritative and this 
schema SHALL be corrected to match it, per RKBS-3.1.2.
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "EducationalObject",
  "type": "object",
  "required": ["schemaVersion", "rkbsVersion", "objectId", "source",
               "stem", "alternatives", "officialAnswer",
               "metadata", "reviewStatus", "qualityObject", "auditObject"],
  "properties": {
    "schemaVersion": { "type": "string" },
    "rkbsVersion": { "type": "string" },
    "objectId": { "type": "string", "format": "uuid" },
    "questionId": { "type": "string" },
    "supersedes": { "type": "string" },
    "source": {
      "type": "object",
      "required": ["exam"],
      "properties": {
        "exam": { "type": "string" },
        "officialQuestionNumber": { "type": "integer" }
      }
    },
    "stem": { "type": "string", "minLength": 1 },
    "alternatives": {
      "type": "array", "minItems": 5, "maxItems": 5,
      "items": {
        "type": "object",
        "required": ["id", "text"],
        "properties": {
          "id": { "type": "string", "enum": ["A","B","C","D","E"] },
          "text": { "type": "string" }
        }
      }
    },
    "officialAnswer": { "type": "string", "enum": ["A","B","C","D","E"] },
    "clinicalRationale": { "type": "object" },
    "metadata": {
      "type": "object",
      "required": ["specialty", "difficultyLevel", "cognitiveLevel"],
      "properties": {
        "specialty": { "type": "string" },
        "subspecialty": { "type": "string" },
        "difficultyLevel": { "type": "string", "enum": 
["low","medium","high"] },
        "cognitiveLevel": { "type": "string", "enum": 
["recall","application","analysis"] },
        "tags": { "type": "array", "items": { "type": "string" } }
      }
    },
    "reviewStatus": {
      "type": "string",
      "enum": ["draft","in-editorial-review","in-scientific-validation",
               "in-qa","in-audit","needs-
review","rejected","approved","released"]
    },
    "qualityObject": { "type": "object" },
    "auditObject": { "type": "array" }
  }
}


<!-- PAGE 48 -->

RKBS-C.1 — Any field present in an EO but not declared in this schema SHALL be treated as a schema-
validation failure (Chapter 3, Section 3.1) unless the schema itself is amended per the Change-Control 
Process (Chapter 10).
— End of Appendix C —


<!-- PAGE 49 -->

Appendix D — Controlled Vocabulary
This appendix maintains the controlled vocabularies referenced by Chapter 3 (metadata.specialty) and Chapter 4 
(approved abbreviations).
metadata.specialty (valores válidos)
Clínica Médica
Cirurgia Geral
Pediatria
Obstetrícia
Ginecologia
Medicina de Família e Comunidade
Medicina Preventiva e Social
Abreviação Aprovada Expansão
PA Pressão arterial
IG Idade gestacional
DCB Denominação Comum Brasileira
FC Frequência cardíaca
FR Frequência respiratória
RKBS-D.1 — A value not listed in this appendix's specialty list SHALL fail Structural Validation (Chapter 
7, Section 7.4) until added via the Change-Control Process.
RKBS-D.2 — An abbreviation not listed here SHALL be spelled out in full per RKBS-4.6.3, rather than 
added ad hoc by a Content Generator.
— End of Appendix D —


<!-- PAGE 50 -->

Appendix E — Scientific Reference Library
This appendix defines the storage format and citation-format standard for the Reference Library introduced in 
Chapter 5, Section 5.3.
Campo Formato
referenceId REF-{ano}-{sequencial}, ex.: REF-2022-0143
citation Autor/Instituição, Título, Edição/Ano — paraphraseado, nunca trecho literal extenso
sourceType systematic-review | rct | cohort | guideline | textbook (Capítulo 5, Seção 5.2)
confidenceLevel high | medium | low (RKBS-5.3.2)
supersededBy referenceId de uma entrada mais recente, quando aplicável
RKBS-E.1 — Every referenceId SHALL be globally unique and SHALL NOT be reused after an entry is 
superseded (Chapter 5, Section 5.5).
— End of Appendix E —


<!-- PAGE 51 -->

Appendix F — Validation Schema (JSON Validation Rules)
This appendix consolidates the mandatory automated validations referenced throughout Chapters 3 and 7.
● questionId, when present, SHALL exist and match a Master Database record (RKBS-2.3.3).
● officialAnswer SHALL match the official INEP answer key for the referenced questionId.
● reviewStatus SHALL be present and SHALL be one of the enumerated values (Appendix C).
● auditObject SHALL be present and structurally complete for every recorded transition (Chapter 3, 
Section 3.9).
● Fields not declared in Appendix C ("prohibited fields") SHALL be absent.
● The EO SHALL be valid JSON conforming to Appendix C in full.
RKBS-F.1 — These validations SHALL execute at every Structural Validation checkpoint (Chapter 7, 
Section 7.4), not only once at Generation.
— End of Appendix F —


<!-- PAGE 52 -->

Appendix G — Editorial Rubric
This appendix provides the scoring rubric referenced in Chapter 4 and Chapter 7, Section 7.3.
Critério Pass Fail
Raciocínio clínico Completo e coerente Superficial ou contraditório
Análise das alternativas Todas as alternativas explicadas Explicações ausentes
Precisão científica Evidência consistente (Capítulo 5) Alegações sem suporte
Escrita Clara e objetiva (Capítulo 4) Ambígua ou repetitiva
RKBS-G.1 — The minimum editorialScore threshold for Gate 2 (Chapter 7, Section 7.5) SHALL be 70 out 
of 100, weighted per Chapter 7, Table 7.3-A.
RKBS-G.2 — A single Fail on "Precisão científica" SHALL cap the overall editorialScore below the Gate 
2 threshold, regardless of scores on other criteria, reflecting Scientific Primacy (RKBS-1.5.2).
— End of Appendix G —


<!-- PAGE 53 -->

Appendix H — Batch Release Policy
A production Batch (Chapter 9, Section 9.2) MAY be released only if all of the following hold.
● 100% schema validation passed (Appendix F).
● 100% of officialAnswers validated against the Master Database.
● No open Critical scientific defect (RKBS-5.15.2) among constituent EOs.
● QA completed for every EO (Chapter 7) with all Quality Gates passed.
● Audit completed for every EO (Chapter 8), including any required Level 3 Deep Audit.
● Handoff package generated and validated (Chapter 9, Section 9.6).
Parâmetro Valor
Amostragem mínima para Level 2 Audit (Capítulo 8, Seção 8.5) 20% de cada Batch, estratificado por 
metadata.specialty
Tolerância de recomposição de score entre Estágio 2 e Estágio 4 
(RKBS-7.3.1)
±5 pontos
RKBS-H.1 — All six conditions above SHALL be satisfied simultaneously; partial release of a Batch 
missing any condition SHALL NOT occur.
— End of Appendix H —


<!-- PAGE 54 -->

Appendix I — Production Metrics
Required metrics, aggregating Sections 6.14, 7.13, 8.13, and 9.10.
● Total Questions (por Batch e acumulado).
● Approved / Needs Review / Rejected (contagens e taxas).
● Critical Findings (Capítulo 8).
● Average Editorial Score (Apêndice G).
● Scientific Accuracy Rate (ausência de defeito crítico científico, Capítulo 5).
● Overall Compliance Rate (EOs aprovadas sem Corrective Action, Capítulo 8).
RKBS-I.1 — All metrics in this appendix SHALL be computed from the Audit Layer and associated 
Reports (Validation, QA, Audit), never from ad hoc queries against draft content.
— End of Appendix I —


<!-- PAGE 55 -->

Appendix J — Offline Package Specification
This appendix defines the self-contained package format referenced by the Offline-First Compatibility principle 
(RKBS-1.5.5) and Chapter 2, Section 2.8.
Componente do Pacote Obrigatório Descrição
manifest.json Sim batchId, rkbsVersion, schemaVersion, contagem de EOs, 
checksum.
eo/*.json Sim Um arquivo por EO, conforme Apêndice C.
media/* Condicional Imagens ou outros ativos referenciados pelas EOs, se houver.
reference-index.json Sim Subconjunto da Reference Library citado pelas EOs do pacote.
RKBS-J.1 — A candidate-facing application SHALL validate manifest.json's checksum before rendering 
any EO from an offline package, per RKBS-2.8.2.
RKBS-J.2 — An offline package SHALL NOT reference the Master Database or Audit Layer live; all data 
required to render and grade SHALL be contained within the package itself.
— End of Appendix J —


<!-- PAGE 56 -->

Appendix K — Example Educational Object
A complete, fully populated example, expanding on the abbreviated example in Chapter 3, Section 3.11. Values 
are illustrative only.
{
  "schemaVersion": "1.0",
  "rkbsVersion": "2.0.0",
  "objectId": "b7e1a9d4-....",
  "questionId": "REVALIDA-2024-2-Q112",
  "source": { "exam": "REVALIDA-2024-2", "officialQuestionNumber": 112 },
  "stem": "Gestante, 28 anos, 32 semanas, PA 160/110 mmHg em duas aferições com 
15 minutos de intervalo, sem proteinúria prévia conhecida. Nega cefaleia, 
escotomas ou dor epigástrica.",
  "alternatives": [
    { "id": "A", "text": "Iniciar sulfato de magnésio profilático 
imediatamente." },
    { "id": "B", "text": "Solicitar proteinúria de 24h e exames laboratoriais, 
iniciar anti-hipertensivo oral." },
    { "id": "C", "text": "Tranquilizar a paciente e reavaliar em 4 semanas." },
    { "id": "D", "text": "Indicar interrupção imediata da gestação." },
    { "id": "E", "text": "Prescrever diurético tiazídico para controle 
pressórico." }
  ],
  "officialAnswer": "B",
  "clinicalRationale": {
    "correctRationale": "O quadro é compatível com hipertensão gestacional/pré-
eclâmpsia sem sinais de gravidade; a conduta inicial recomendada é investigação 
laboratorial e controle pressórico ambulatorial [REF-2022-0143].",
    "alternativeRationales": [
      { "alternativeId": "A", "verdict": "incorrect", "explanation": "Sulfato 
de magnésio é indicado para profilaxia/tratamento de eclâmpsia ou pré-eclâmpsia 
grave, não neste estágio." },
      { "alternativeId": "C", "verdict": "incorrect", "explanation": "Conduta 
expectante sem investigação atrasa o diagnóstico de possível pré-eclâmpsia." },
      { "alternativeId": "D", "verdict": "incorrect", "explanation": 
"Interrupção imediata não é indicada sem sinais de gravidade materna ou fetal." 
},
      { "alternativeId": "E", "verdict": "incorrect", "explanation": 
"Diuréticos não são primeira linha na hipertensão gestacional e podem reduzir a 
perfusão placentária." }
    ],
    "references": [ { "citation": "FEBRASGO, Manual de Pré-eclâmpsia, 2022", 
"sourceType": "guideline", "confidenceLevel": "high" } ]
  },
  "metadata": {
    "specialty": "Obstetrícia", "subspecialty": "Síndromes hipertensivas",
    "difficultyLevel": "medium", "cognitiveLevel": "application",
    "tags": ["hipertensão gestacional", "pré-natal de alto risco"]
  },
  "reviewStatus": "released",
  "qualityObject": {
    "editorialScore": 94,
    "qaChecklist": [ { "item": "schema-valid", "status": "pass" }, { "item": 
"consistency-valid", "status": "pass" } ],
    "defects": [], "criticalDefectCount": 0
  },
  "auditObject": [
    { "entryId": "e1", "timestamp": "2026-05-01T09:00:00Z", "actorRole": 
"Content Generator", "fromStatus": null, "toStatus": "draft", "rkbsVersion": 
"2.0.0" },
    { "entryId": "e2", "timestamp": "2026-05-02T11:00:00Z", "actorRole": 
"Editorial Reviewer", "fromStatus": "draft", "toStatus": "in-scientific-
validation", "rkbsVersion": "2.0.0" },
    { "entryId": "e3", "timestamp": "2026-05-05T10:00:00Z", "actorRole": 
"Release Manager", "fromStatus": "in-audit", "toStatus": "released", 
"rkbsVersion": "2.0.0" }


<!-- PAGE 57 -->

  ]
}
— End of Appendix K —


<!-- PAGE 58 -->

Appendix L — Example Audit Report
{
  "reportId": "AR-2026-00042",
  "auditLevel": "2",
  "auditorRole": "Auditor",
  "findings": [
    { "category": "Documentation Compliance", "severity": "Observation",
      "detail": "metadata.tags poderia incluir termo adicional para busca." }
  ],
  "correctiveActions": [],
  "revalidationRequired": false,
  "outcome": "approved"
}
— End of Appendix L —


<!-- PAGE 59 -->

Appendix M — Example QA Report
{
  "reportId": "QA-2026-00871",
  "qaAnalystRole": "QA Analyst",
  "gatesResult": [
    { "gate": "Structural", "result": "pass" },
    { "gate": "Editorial", "result": "pass" },
    { "gate": "Scientific Carry-Forward", "result": "pass" },
    { "gate": "Consistency", "result": "pass" }
  ],
  "failuresFound": [],
  "regressionFlags": [],
  "consistencyFlags": [],
  "outcome": "approved"
}
— End of Appendix M —


<!-- PAGE 60 -->

Appendix N — Migration Guide (Template)
Template structure required for every MAJOR version change, per Chapter 10, Section 10.8.
Seção do Migration Guide Conteúdo Obrigatório
Resumo da mudança Descrição da mudança MAJOR e motivação.
Regras afetadas Lista de RKBS-x.x.x adicionadas, alteradas ou retiradas.
Impacto em EOs existentes Quais reviewStatus/campos são afetados.
Impacto em Batches liberados Confirma que RKBS-10.7.2 é respeitado (sem retroatividade não 
governada).
Passos de migração Sequência recomendada para migrar conteúdo existente, se optado (RKBS-
10.8.2).
— End of Appendix N —


<!-- PAGE 61 -->

Appendix O — Glossary
Consolidated glossary. Terms introduced in Chapter 1, Section 1.4 are repeated here for reference; additional 
terms introduced in later chapters are added below.
Termo Definição
Educational Object (EO) Unidade atômica de conteúdo da RKBS (Capítulo 3).
Master Database Repositório oficial de questões e gabaritos REVALIDDA/INEP (Capítulo 1).
Batch Conjunto de EOs liberado em conjunto para produção (Capítulo 9).
Reference Library Biblioteca controlada de referências científicas (Capítulo 5, Apêndice E).
Quality Gate Portão de aprovação estrutural/editorial/científico/consistência no Estágio 4 
(Capítulo 7).
Scientific Exception Divergência científica formalmente registrada sem resolução unívoca 
(Capítulo 5).
Corrective Action Ação de remediação vinculada a um achado de auditoria (Capítulo 8).
Governance Custodian Papel responsável pela manutenção formal do documento RKBS (Capítulo 
10).
— End of Appendix O —
Document 1 — Master Database 
Specification (MDS)
A normative companion document to the RKBS, governing the authoritative repository of official 
REVALIDDA/INEP exam content.


<!-- PAGE 62 -->

MDS.1 Introduction and Objective
The Master Database (Chapter 1, Section 1.4; Chapter 2, Section 2.3) is the authoritative, read-mostly repository 
of officially released REVALIDDA/INEP exam questions and answer keys. Every Educational Object 
references it by questionId (RKBS-2.3.3, RKBS-3.10.1), but until now the RKBS did not itself specify the 
Master Database's internal structure, integrity guarantees, or lifecycle. This document closes that gap: it is a 
normative companion to the RKBS, at the same binding level as Chapters 1–10, and is subject to the same 
governance process (Chapter 10).
MDS.1.1 — This document SHALL govern every record in the Master Database Layer (Chapter 2, Section 
2.3). Any field, process, or integrity rule concerning the Master Database not stated in Chapters 1–10 
SHALL be governed by this document.
MDS.1.2 — Where this document and Chapters 1–10 overlap (e.g., the questionId reference contract of 
RKBS-3.10.1), this document SHALL be read as elaborating, not superseding, the chapter rule.
MDS.2 Scope
MDS.2.1 — This document covers: the Question object model, official media, exam metadata, 
identification and integrity fields, versioning and lifecycle, import/update/audit pipelines, offline 
compatibility, migration, backup, naming, repository structure, and release rules for the Master Database.
MDS.2.2 — This document does NOT cover the Educational Object (governed by Chapter 3) or AI-
assisted content generation (governed by Document 2, AIPS); it governs only the official source-of-truth 
content imported from INEP/REVALIDDA materials.
MDS.3 Question Object Model
The Question is the atomic record of the Master Database, distinct from but referenced by the Educational 
Object (Chapter 3).
Campo Tipo Obrigatório Descrição
question object Sim Objeto raiz contendo o enunciado oficial e 
seus componentes.
question.stem string Sim Texto oficial do enunciado, transcrito com 
fidelidade ao PDF original.
alternatives array[5] Sim Alternativas oficiais { id, text }, conforme 
publicadas.
officialAnswer string (enum A–E) Sim Gabarito oficial publicado pelo INEP.
officialComment string Não Comentário oficial de gabarito, quando 
publicado pelo INEP.
MDS.3.1 — question.stem and alternatives SHALL be transcribed verbatim from the official source PDF 
(MDS.6), with no editorial rewriting; any correction of an OCR or transcription error SHALL be logged per 
MDS.8 (Correction History), not silently applied.
MDS.3.2 — officialAnswer SHALL be imported directly from the official INEP answer key and SHALL 
NOT be inferred, guessed, or clinically re-derived at import time.
MDS.3.3 — officialComment, when INEP publishes one, SHALL be stored verbatim and SHALL be 
distinguished from the RKBS's own clinicalRationale (Chapter 3, Section 3.5), which is authored separately 
and MAY reference officialComment as one of its sources.
MDS.4 Official Media
MDS.4.1 — Official images or media embedded in the original question (e.g., ECG strips, radiographs, 
clinical photographs) SHALL be stored as officialImages/officialMedia entries, each with a stable mediaId, 
and SHALL be governed structurally by Document 3 (Media Specification).
MDS.4.2 — A Question record referencing official media SHALL NOT be considered complete for import 
(MDS.13) until every referenced mediaId resolves to a stored media asset.


<!-- PAGE 63 -->

MDS.5 Exam Metadata
Campo Tipo Descrição
exam.edition string Edição do exame (ex.: "2024", "2024.2").
exam.year integer Ano de aplicação.
exam.questionNumber integer Número da questão na prova oficial.
MDS.5.1 — The tuple (exam.edition, exam.questionNumber) SHALL be unique within the Master 
Database; no two Question records SHALL share both values.
MDS.6 Identification and Integrity Fields
Every Question record SHALL carry the identification and integrity fields in Table MDS.6-A, used to guarantee 
provenance and detect tampering or corruption.
Campo Tipo Descrição
questionUUID string (UUID) Identificador único e imutável do registro na Master 
Database.
originalPDF string (path/URI) Referência ao arquivo PDF oficial de origem.
originalPage integer Número da página no PDF original onde a questão 
aparece.
originalSource string Descrição da fonte oficial (ex.: "INEP — Edital 
REVALIDA 2024.2").
pdfSHA256 string (hex) Hash SHA-256 do arquivo PDF original completo.
importHash string (hex) Hash do processo de importação (parâmetros + versão do 
importador).
questionHash string (hex) Hash do conteúdo transcrito da questão (stem + 
alternatives + officialAnswer).
checksum string (hex) Checksum de integridade do registro completo, 
recalculado a cada leitura crítica.
MDS.6.1 — questionUUID SHALL be assigned once, at first import, and SHALL NOT be regenerated on 
subsequent updates to the same record (MDS.14).
MDS.6.2 — pdfSHA256 SHALL be verified against the stored original PDF at every Audit Pipeline run 
(MDS.15); a mismatch SHALL be treated as a Critical integrity finding.
MDS.6.3 — questionHash SHALL be recomputed whenever question.stem, alternatives, or officialAnswer 
changes, and the previous value SHALL be preserved in Correction History (MDS.8), not overwritten 
silently.
MDS.7 Versioning and Lifecycle
Estado Significado
imported Registro recém-importado, aguardando validação inicial.
validated Passou pela Import Pipeline (MDS.13) sem falha.
active Disponível para referência por Educational Objects (Chapter 3).
under-correction Correção em andamento (MDS.8); temporariamente não citável para novos EOs.
deprecated Substituído por uma versão corrigida; preservado por rastreabilidade.
MDS.7.1 — A Question record SHALL only be referenced by a new EO's questionId (RKBS-3.10.1) while 
in state active.
MDS.7.2 — Transitioning a record to under-correction SHALL NOT invalidate EOs that already reference 
it; those EOs SHALL be flagged for review per RKBS-5.5.2's re-validation mechanism, extended here to 
Master Database corrections.
MDS.8 Import Status and Correction History
MDS.8.1 — Every Question record SHALL carry an importStatus (pending, success, failed) and a 
correctionHistory array, append-only, recording every change to question.stem, alternatives, 
officialAnswer, or officialComment after initial import.


<!-- PAGE 64 -->

MDS.8.2 — Each correctionHistory entry SHALL record the previous value, the new value, the responsible 
actor, a timestamp, and a reason; it SHALL NOT record only the new value.
MDS.9 Relationships
MDS.9.1 — The relationship between a Master Database Question and one or more Educational Objects 
SHALL be one-to-many: a single official question MAY have multiple EOs derived from it (e.g., original 
transcription plus practice variants), but every EO SHALL reference exactly one questionUUID via its 
questionId field (Chapter 3, Section 3.3).
MDS.9.2 — The Master Database SHALL NOT reference an Educational Object; the reference direction is 
strictly EO → Master Database, preserving the read-only guarantee of RKBS-2.3.1.
MDS.10 Constraints and Validation Rules
● questionUUID SHALL be globally unique and immutable (MDS.6.1).
● (exam.edition, exam.questionNumber) SHALL be unique (MDS.5.1).
● alternatives SHALL contain exactly five entries, ids A–E, matching the structural constraint of RKBS-
3.4.2.
● officialAnswer SHALL be one of the five alternative ids.
● pdfSHA256, importHash, and questionHash SHALL be present and well-formed (64-character hex) 
before importStatus may be set to success.
MDS.10.1 — A Question record failing any constraint above SHALL remain in importStatus failed and 
SHALL NOT be promoted to state validated or active.
MDS.11 JSON Schema
Abbreviated schema for the Master Database Question record.
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "MasterDatabaseQuestion",
  "type": "object",
  "required": ["questionUUID", "exam", "question", "alternatives",
               "officialAnswer", "originalPDF", "originalPage",
               "originalSource", "pdfSHA256", "importHash",
               "questionHash", "checksum", "lifecycleState", "importStatus"],
  "properties": {
    "questionUUID": { "type": "string", "format": "uuid" },
    "exam": {
      "type": "object",
      "required": ["edition", "year", "questionNumber"],
      "properties": {
        "edition": { "type": "string" },
        "year": { "type": "integer" },
        "questionNumber": { "type": "integer" }
      }
    },
    "question": {
      "type": "object", "required": ["stem"],
      "properties": { "stem": { "type": "string" } }
    },
    "alternatives": {
      "type": "array", "minItems": 5, "maxItems": 5,
      "items": {
        "type": "object", "required": ["id","text"],
        "properties": {
          "id": { "type": "string", "enum": ["A","B","C","D","E"] },
          "text": { "type": "string" }
        }
      }
    },


<!-- PAGE 65 -->

    "officialAnswer": { "type": "string", "enum": ["A","B","C","D","E"] },
    "officialComment": { "type": "string" },
    "officialImages": { "type": "array", "items": { "type": "string" } },
    "originalPDF": { "type": "string" },
    "originalPage": { "type": "integer" },
    "originalSource": { "type": "string" },
    "pdfSHA256": { "type": "string" },
    "importHash": { "type": "string" },
    "questionHash": { "type": "string" },
    "checksum": { "type": "string" },
    "lifecycleState": {
      "type": "string",
      "enum": ["imported","validated","active","under-correction","deprecated"]
    },
    "importStatus": { "type": "string", "enum": 
["pending","success","failed"] },
    "correctionHistory": { "type": "array" }
  }
}
MDS.12 Example
{
  "questionUUID": "9c1e2a3b-....",
  "exam": { "edition": "REVALIDA-2024-2", "year": 2024, "questionNumber": 87 },
  "question": { "stem": "Gestante, 32 semanas, apresenta pressão arterial de 
160/110 mmHg..." },
  "alternatives": [
    { "id": "A", "text": "..." }, { "id": "B", "text": "..." },
    { "id": "C", "text": "..." }, { "id": "D", "text": "..." }, { "id": "E", 
"text": "..." }
  ],
  "officialAnswer": "C",
  "officialComment": null,
  "originalPDF": "revalida-2024-2-prova.pdf",
  "originalPage": 14,
  "originalSource": "INEP — Edital REVALIDA 2024.2",
  "pdfSHA256": "a3f5...c9",
  "importHash": "e71b...02",
  "questionHash": "44dd...1f",
  "checksum": "0091...ab",
  "lifecycleState": "active",
  "importStatus": "success",
  "correctionHistory": []
}
MDS.13 Import Pipeline
[Original PDF received]
     |
     v
Compute pdfSHA256 --- duplicate hash found ---> Reject (already imported)
     | unique
     v
OCR / Transcription --- low confidence ---> Manual transcription review
     | 
     v
Populate Question fields (MDS.3) + Exam Metadata (MDS.5)
     |
     v
Compute importHash, questionHash, checksum (MDS.6)
     |
     v
Validate constraints (MDS.10) --- fail ---> importStatus: failed
     | pass
     v
importStatus: success, lifecycleState: validated -> active


<!-- PAGE 66 -->

MDS.13.1 — The Import Pipeline SHALL be idempotent with respect to pdfSHA256: re-importing an 
already-imported PDF SHALL be rejected, not silently duplicated.
MDS.14 Update Pipeline
MDS.14.1 — Updating an existing Question record SHALL transition it to under-correction (MDS.7), 
append a correctionHistory entry (MDS.8.2), recompute questionHash, and only then transition back to 
active.
MDS.14.2 — The Update Pipeline SHALL NOT alter questionUUID, originalPDF, originalPage, or 
pdfSHA256 under any circumstance; these fields are immutable per MDS.6.1 and MDS.6.2.
MDS.15 Audit Pipeline
MDS.15.1 — The Master Database SHALL undergo a periodic Audit Pipeline run, independent of and 
complementary to the RKBS Audit Protocol (Chapter 8), verifying pdfSHA256 and questionHash integrity 
for every active record.
MDS.15.2 — A pdfSHA256 or questionHash mismatch detected during the Audit Pipeline SHALL be 
treated as a Critical integrity finding and SHALL block the affected record from being referenced by any 
new EO until resolved.
MDS.16 Offline Compatibility
MDS.16.1 — Master Database records referenced by EOs included in an offline package (RKBS 
Engineering Appendix J) SHALL be embedded in the package in a read-only, verifiable form (including 
questionHash), consistent with RKBS-2.8.1.
MDS.17 Migration Rules
MDS.17.1 — A structural change to this document's schema (MDS.11) SHALL follow the same 
MAJOR/MINOR/PATCH classification and Migration Guide requirement as the RKBS itself (Chapter 10, 
Sections 10.7–10.8).
MDS.18 Backup and Integrity Rules
MDS.18.1 — The Master Database SHALL be backed up on a schedule at least as frequent as the Batch 
release cadence (Chapter 9), and every backup SHALL itself be checksum-verified.
MDS.18.2 — Restoring from backup SHALL NOT overwrite any record with lifecycleState active whose 
current checksum already validates correctly, to avoid regressing a subsequently corrected record.
MDS.19 Naming Rules
MDS.19.1 — Original PDF filenames SHALL follow the pattern {exam.edition}-prova.pdf or 
{exam.edition}-gabarito.pdf (for answer-key-only documents), lowercase, hyphen-separated.
MDS.20 Repository Structure
Diretório Conteúdo
/master-database/records Registros de Question ativos e históricos.
/master-database/originals PDFs originais, indexados por pdfSHA256.
/master-database/media Mídia oficial referenciada (ver Document 3).
/master-database/correction-log Histórico de correções, append-only (MDS.8).
MDS.20.1 — This structure extends, and SHALL remain consistent with, Engineering Appendix A of the 
RKBS.


<!-- PAGE 67 -->

MDS.21 Release Rules
MDS.21.1 — A Question record SHALL be eligible for reference by a new production Batch (Chapter 9) 
only while lifecycleState is active and importStatus is success.
MDS.22 Compliance Matrix
Área Mecanismo de Enforcement
Integridade de arquivo (MDS.6, MDS.15) Verificação de pdfSHA256/questionHash no Audit Pipeline.
Unicidade (MDS.5.1, MDS.6.1) Constraints de importação (MDS.10).
Rastreabilidade de correções (MDS.8) correctionHistory append-only.
Compatibilidade offline (MDS.16) Empacotamento per RKBS Appendix J.
— End of Appendix MDS —
Document 2 — AI Production 
Specification (AIPS)
A normative companion document to the RKBS, governing the use of AI systems in Educational Object 
generation, review, validation, and correction.


<!-- PAGE 68 -->

AIPS.1 Introduction and Objective
Chapter 6, Section 6.5 establishes baseline requirements for AI-assisted generation, but does not itself specify 
which models may be used, how prompts are versioned and traced, how AI-derived confidence is scored, or 
how AI-specific failure modes (notably hallucination) are detected and corrected. This document is a normative 
companion to the RKBS, at the same binding level as Chapters 1–10 and Document 1 (MDS), and governs 
every point in the pipeline where an AI system acts on an Educational Object.
AIPS.1.1 — This document SHALL govern every use of an AI system in the Generation, Review, 
Validation, Correction, or Audit of an Educational Object. Chapter 6, Section 6.5 remains the baseline; this 
document elaborates it in full.
AIPS.1.2 — Where this document and Chapter 6 conflict, this document SHALL prevail on AI-specific 
matters, and Chapter 6 SHALL prevail on matters of the general Stage 1–2 workflow.
AIPS.2 Scope
AIPS.2.1 — This document covers: model registry and versioning, prompt repository and traceability, the 
AI-specific stages of the pipeline (generation, review, validation, correction, audit), confidence scoring, 
hallucination detection, logging and token usage, AI-assisted batch production, recovery/resume/rollback of 
AI jobs, and the division of responsibility between AI systems and human roles.
AIPS.2.2 — This document does NOT authorize any AI system to assign reviewStatus approved or 
released (Chapter 3, Section 3.7); those transitions SHALL always require the human roles defined in 
Chapter 1, Section 1.6, per AIPS.16.
AIPS.3 Supported Models and Model Registry
Every AI system used in production SHALL be a registered entry in the Model Registry, not an ad hoc, 
unrecorded invocation.
Campo Tipo Descrição
modelId string Identificador estável do modelo/sistema (ex.: "claude-
sonnet-5").
modelVersion string Versão específica utilizada.
approvedUseCases array[string] Estágios do pipeline em que o modelo está autorizado a 
atuar (ex.: generation, review-assist).
registeredAt string (ISO 8601) Data de registro do modelo.
deregisteredAt string (ISO 8601) Data de descontinuação, se aplicável.
AIPS.3.1 — An AI system SHALL NOT be invoked for any pipeline stage unless its (modelId, 
modelVersion) pair is present in the Model Registry with that stage listed in approvedUseCases.
AIPS.3.2 — Deregistering a model SHALL NOT retroactively invalidate EOs it previously helped 
produce; it SHALL only prevent new invocations, consistent with the Non-Regression principle (RKBS-
1.5.6).
AIPS.4 Prompt Repository and Versioning
AIPS.4.1 — Every prompt template used in Generation, Review-assist, or Correction SHALL be stored in a 
versioned Prompt Repository, identified by a promptId and promptVersion, distinct from ad hoc, 
unversioned prompt text.
AIPS.4.2 — A change to a prompt template's substance (not formatting) SHALL increment promptVersion 
and SHALL be logged with a rationale, mirroring the Change-Control Process of Chapter 10, Section 10.4, 
scoped to prompts rather than RKBS rules.
AIPS.5 Prompt Traceability
AIPS.5.1 — Every AI-generated or AI-assisted draft SHALL record, in its Audit Object entry (Chapter 3, 
Section 3.9), the modelId, modelVersion, promptId, and promptVersion used to produce it (extending 
RKBS-6.5.2).


<!-- PAGE 69 -->

AIPS.5.2 — It SHALL be possible, for any EO, to reconstruct exactly which model and which prompt 
version produced any AI-authored content, without relying on external, unversioned logs.
AIPS.6 Generation Pipeline
[Source Selection, RKBS-6.3]
     |
     v
Select registered model + approved prompt (AIPS.3, AIPS.4)
     |
     v
Invoke AI system --- source material outside Reference Library/Master DB ---> 
Reject (RKBS-6.5.1)
     |  within bounds
     v
Draft produced --- Confidence Scoring (AIPS.11) ---
     |
     v
Hallucination Detection (AIPS.12) --- flagged ---> route to Correction Pipeline 
(AIPS.10)
     |  clear
     v
Self-Check (RKBS-6.6) --- unchanged from human-authored flow ---
     |
     v
[draft] (Chapter 3, Section 3.7)
AIPS.6.1 — The Generation Pipeline SHALL NOT bypass the Self-Check defined in Chapter 6, Section 
6.6, regardless of Confidence Score (AIPS.11).
AIPS.7 Review Pipeline (AI-Assisted)
AIPS.7.1 — An AI system MAY assist the Editorial Reviewer (Chapter 6, Section 6.7) by proposing 
annotations or a draft editorialScore, but the recorded editorialScore and any Chapter 4 rule-violation 
annotation SHALL be confirmed by the human Editorial Reviewer before being written to qualityObject 
(Chapter 3, Section 3.8).
AIPS.7.2 — AI-proposed review output SHALL be tagged aiAssisted: true in the Audit Object entry, 
distinguishing it from a fully human review.
AIPS.8 Validation Pipeline (AI-Assisted)
AIPS.8.1 — An AI system MAY propose an evidence map (Chapter 5, Section 5.7) or a candidate 
reference citation, but SHALL NOT itself set reviewStatus to in-qa; the Scientific Validator (Chapter 1, 
Section 1.6) SHALL confirm every AI-proposed evidence mapping before the Validation Report (Chapter 
5, Section 5.14) is finalized.
AIPS.8.2 — An AI-proposed reference citation SHALL resolve to an existing Reference Library entry 
(RKBS-5.3.1) or SHALL be rejected; an AI system SHALL NOT create new Reference Library entries 
unilaterally.
AIPS.9 Audit Pipeline (AI-Specific Findings)
AIPS.9.1 — The Audit Protocol (Chapter 8) SHALL treat an unresolved Hallucination Detection flag 
(AIPS.12) on a released EO as a Critical Finding (RKBS-8.7), triggering mandatory Revalidation (RKBS-
8.9).
AIPS.9.2 — Audit Reports (Chapter 8, Section 8.12) for AI-generated or AI-assisted EOs SHALL include 
the modelId, modelVersion, promptId, and promptVersion (AIPS.5.1) as part of the Documentation 
Compliance category (RKBS-8.4).


<!-- PAGE 70 -->

AIPS.10 Correction Pipeline
AIPS.10.1 — An EO flagged by Hallucination Detection (AIPS.12) or a low Confidence Score (AIPS.11) 
SHALL be routed to a Correction Pipeline: re-generation with the specific flagged claim excluded or re-
grounded, followed by re-scoring, before Self-Check (RKBS-6.6) is reattempted.
AIPS.10.2 — The Correction Pipeline SHALL NOT simply resubmit the same prompt and source 
unchanged; it SHALL incorporate the specific defect identified, consistent with RKBS-6.9.3.
AIPS.11 Confidence Scoring
Every AI-generated draft SHALL carry two distinct confidence scores, neither of which substitutes for human 
sign-off (Chapter 1, Section 1.6).
Score Definição Uso
scientificConfidence Confiança do sistema de IA de que o conteúdo 
clínico é factualmente correto e rastreável a uma 
fonte aprovada.
Informa priorização de 
revisão; NÃO substitui a 
Validação Científica 
(Capítulo 5).
editorialConfidence Confiança do sistema de IA de que o texto segue o 
Padrão de Escrita Educacional (Capítulo 4).
Informa priorização da 
Revisão Editorial (Capítulo 
6, Seção 6.7); NÃO substitui 
o editorialScore humano.
AIPS.11.1 — scientificConfidence and editorialConfidence SHALL each be a number between 0 and 1 and 
SHALL be recorded in the Audit Object entry for the draft, alongside the fields of AIPS.5.1.
AIPS.11.2 — A scientificConfidence below the threshold defined in the Model Registry entry (AIPS.3) 
SHALL trigger mandatory routing through the Correction Pipeline (AIPS.10) before Submission (RKBS-
6.2, Step 4).
AIPS.12 Hallucination Detection
AIPS.12.1 — Every AI-generated clinicalRationale SHALL be checked for unsupported claims: any 
assertion not traceable to the Reference Library (Chapter 5, Section 5.3) or the Master Database (Document 
1) SHALL be flagged as a potential hallucination.
AIPS.12.2 — A flagged potential hallucination SHALL block Submission (RKBS-6.2, Step 4) until 
resolved via the Correction Pipeline (AIPS.10); it SHALL NOT be waived on the basis of a high 
Confidence Score alone.
AIPS.12.3 — Hallucination Detection findings SHALL be logged even when resolved, to support the 
Regression Detection mechanism of Chapter 7, Section 7.7 across future drafts from the same model.
AIPS.13 Generation Logs, Prompt Metadata, and Token Usage
Campo Tipo Descrição
generationLogId string (UUID) Identificador do log de geração.
modelId / modelVersion string Ver Model Registry (AIPS.3).
promptId / promptVersion string Ver Prompt Repository (AIPS.4).
tokenUsage.input / 
tokenUsage.output
integer Consumo de tokens da chamada, para fins de métrica 
operacional (Chapter 9, Section 9.10).
scientificConfidence / 
editorialConfidence
number Ver AIPS.11.
hallucinationFlags array[object] Ver AIPS.12.
AIPS.13.1 — Generation Logs SHALL be retained under the same historical-record requirements as Audit 
Reports (RKBS-8.11.1).


<!-- PAGE 71 -->

AIPS.14 Batch Production
AIPS.14.1 — AI-assisted Batch production (Chapter 9) SHALL respect the same idempotency requirement 
as any Production Job (RKBS-9.3.1); re-running an AI generation job against the same source and prompt 
version SHALL NOT produce inconsistent objectIds for the same logical draft.
AIPS.14.2 — An AI Production Job SHALL log its modelId, modelVersion, and aggregate token usage per 
RKBS-9.3.2's job log requirement.
AIPS.15 Recovery, Resume, and Rollback
AIPS.15.1 — An interrupted AI generation job SHALL be resumable per RKBS-9.4.1, re-verifying that no 
partial or malformed draft was left in a state resembling draft (Chapter 3, Section 3.7) without completing 
Self-Check.
AIPS.15.2 — Rolling back an AI-assisted correction (AIPS.10) SHALL follow the EO-level rollback 
procedure of Chapter 6, Section 6.10, tagged as AI-correction-triggered.
AIPS.16 AI and Human Responsibilities
Responsabilidade IA Humano
Gerar rascunho inicial Pode executar (Chapter 6, Seção 6.4) Supervisiona (fluxo híbrido)
Atribuir editorialScore final Pode propor (AIPS.7.1) SHALL confirmar (Chapter 1, 1.6)
Validar evidência científica final Pode propor mapeamento (AIPS.8.1) SHALL confirmar (Scientific 
Validator)
Transicionar reviewStatus para 
approved/released
Nunca Exclusivo dos papéis humanos 
(Capítulo 1, 1.6)
Detectar alucinação Executa triagem automática 
(AIPS.12)
Confirma e corrige via Correction 
Pipeline
AIPS.16.1 — No AI system SHALL be granted the authority to finalize any reviewStatus transition defined 
in Chapter 3, Section 3.7; all such transitions SHALL require a human role per Chapter 1, Section 1.6.
AIPS.17 Quality Gates (AI-Specific)
Gate Critério
AI Gate 1 — Model Authorization modelId/modelVersion registrados e aprovados para o estágio (AIPS.3.1).
AI Gate 2 — Confidence scientificConfidence e editorialConfidence acima do limiar do Model 
Registry (AIPS.11.2).
AI Gate 3 — Hallucination-Free Nenhuma hallucinationFlag aberta (AIPS.12.2).
AIPS.17.1 — AI Gates 1–3 SHALL be evaluated before Submission (RKBS-6.2, Step 4) and SHALL be 
recorded in the Audit Object entry alongside the Chapter 7 Quality Gates, which remain independently 
applicable at Stage 4.
AIPS.18 JSON Schema (AI Generation Metadata)
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "AIGenerationMetadata",
  "type": "object",
  "required": ["generationLogId","modelId","modelVersion","promptId",
               "promptVersion","scientificConfidence","editorialConfidence",
               "hallucinationFlags","tokenUsage"],
  "properties": {
    "generationLogId": { "type": "string", "format": "uuid" },
    "modelId": { "type": "string" },
    "modelVersion": { "type": "string" },
    "promptId": { "type": "string" },
    "promptVersion": { "type": "string" },
    "scientificConfidence": { "type": "number", "minimum": 0, "maximum": 1 },
    "editorialConfidence": { "type": "number", "minimum": 0, "maximum": 1 },
    "hallucinationFlags": { "type": "array", "items": { "type": "object" } },


<!-- PAGE 72 -->

    "tokenUsage": {
      "type": "object",
      "required": ["input","output"],
      "properties": {
        "input": { "type": "integer" },
        "output": { "type": "integer" }
      }
    }
  }
}
AIPS.19 Example
{
  "generationLogId": "f1a0...77",
  "modelId": "claude-sonnet-5",
  "modelVersion": "2026-06",
  "promptId": "gen-obstetricia-v3",
  "promptVersion": "3.2",
  "scientificConfidence": 0.91,
  "editorialConfidence": 0.95,
  "hallucinationFlags": [],
  "tokenUsage": { "input": 1840, "output": 620 }
}
AIPS.20 Reports
AIPS.20.1 — An AI Production Report, aggregating Generation Logs (AIPS.13) across a Batch, SHALL 
be produced alongside the QA Report (Chapter 7, Section 7.11) and SHALL feed the Production Metrics of 
Engineering Appendix I.
AIPS.21 Compliance Matrix
Área Mecanismo de Enforcement
Autorização de modelo (AIPS.3) Model Registry lookup antes de qualquer invocação.
Rastreabilidade de prompt (AIPS.4–5) Campos obrigatórios no Audit Object.
Alucinação (AIPS.12) AI Gate 3, bloqueio de Submissão até correção.
Separação IA/humano (AIPS.16) Papéis exclusivos para transições de reviewStatus (Capítulo 
1, 1.6).
— End of Appendix AIPS —
Document 3 — Media Specification 
(MS)
A normative companion document to the RKBS, governing images, diagrams, and clinical media referenced by 
Educational Objects and Master Database records.


<!-- PAGE 73 -->

MS.1 Introduction and Objective
Educational Objects and Master Database records may reference official or supporting media — ECGs, imaging 
studies, clinical photographs, and diagrams — but neither Chapter 3 nor Document 1 (MDS) fully specifies the 
structure, rights management, accessibility, or integrity requirements for that media. This document is a 
normative companion to the RKBS, at the same binding level as Chapters 1–10 and Documents 1–2, governing 
every media asset used within the platform.
MS.1.1 — This document SHALL govern every Media Object referenced by an Educational Object 
(Chapter 3) or a Master Database Question record (Document 1, MDS.4).
MS.1.2 — Where an EO or Question record references media without a corresponding conforming Media 
Object, it SHALL be treated as an incomplete record per MDS.4.2 and SHALL NOT progress in its 
respective pipeline.
MS.2 Scope
MS.2.1 — This document covers: the Media Object model and its type taxonomy, copyright and usage 
rights, accessibility (alt text), technical requirements (resolution, compression), integrity (checksum), 
metadata, file naming, validation, repository structure, relationships, offline cache compatibility, audit, 
quality, versioning, and release rules.
MS.2.2 — This document does NOT govern the clinical accuracy of what is depicted in a media asset (e.g., 
whether an ECG strip correctly illustrates the arrhythmia it is cited for); that remains governed by Scientific 
Validation (Chapter 5) at the EO level.
MS.3 Media Object Model
Every media asset in the platform SHALL be represented as a Media Object with the base fields in Table MS.3-
A, regardless of type.
Campo Tipo Obrigatório Descrição
mediaId string (UUID) Sim Identificador único e imutável do Media 
Object.
mediaType string (enum) Sim Ver taxonomia MS.4.
fileName string Sim Nome do arquivo, conforme regras de 
MS.10.
checksum string (hex) Sim Hash SHA-256 do arquivo binário (MS.8).
altText string Sim Descrição textual para acessibilidade 
(MS.6).
copyrightStatus string (enum) Sim Ver MS.5.
resolution string Condicional* Resolução em pixels, obrigatória para 
imagens/diagramas (MS.7).
* Campos marcados "Condicional" são obrigatórios conforme o mediaType, per Seção MS.4.
MS.3.1 — mediaId SHALL be assigned once, at first ingestion, and SHALL NOT be regenerated on 
subsequent metadata updates to the same asset.
MS.4 Media Type Taxonomy
mediaType Descrição Requisitos Adicionais
image Imagem clínica genérica não coberta por um tipo 
mais específico.
Resolução mínima per MS.7.
diagram Diagrama ilustrativo (não fotográfico). SHALL ser vetorial ou de alta resolução; 
ver MS.7.
ecg Traçado eletrocardiográfico. SHALL incluir metadata.leadConfiguration 
(MS.9).
ct Imagem de tomografia computadorizada. SHALL incluir metadata.plane 
(axial/coronal/sagittal).
mri Imagem de ressonância magnética. SHALL incluir metadata.sequence (ex.: T1,


<!-- PAGE 74 -->

mediaType Descrição Requisitos Adicionais
T2).
ultrasound Imagem de ultrassonografia. SHALL incluir metadata.probeType, 
quando disponível.
clinical-photo Fotografia clínica (ex.: lesão de pele). SHALL passar por revisão de 
consentimento/anonimização antes da 
ingestão (MS.5.3).
illustration Ilustração médica original (não fotográfica, não 
diagramática).
 SHALL declarar autoria em 
copyrightStatus (MS.5).
MS.4.1 — mediaType SHALL be one of the values in Table MS.4-A. A Media Object with an undeclared 
or unrecognized mediaType SHALL fail Media Validation (MS.11).
MS.5 Copyright and Usage Rights
copyrightStatus Significado
original-institutional Produzido pela própria instituição/projeto; direitos plenos.
licensed Licenciado de terceiros; SHALL ter licenseReference associado.
public-domain Domínio público, com fonte declarada.
official-inep Extraído de material oficial INEP/REVALIDDA (ver Document 1, MDS.4).
MS.5.1 — A Media Object SHALL NOT be ingested without a declared copyrightStatus. Media of 
unknown or unverifiable origin SHALL be rejected at ingestion, not ingested with a placeholder status.
MS.5.2 — For copyrightStatus licensed, a licenseReference field (license terms, source, expiration if any) 
SHALL be present and SHALL be verified before the media is used in any released Batch (Chapter 9).
MS.5.3 — Clinical photographs (mediaType clinical-photo) SHALL undergo a documented consent/de-
identification review before ingestion; a photograph without this review on record SHALL NOT be 
ingested, regardless of copyrightStatus.
MS.6 Accessibility (Alt Text)
MS.6.1 — Every Media Object SHALL carry a non-empty altText field describing the clinically relevant 
content of the asset in prose, sufficient for a screen-reader user to understand what the image conveys 
without seeing it.
MS.6.2 — altText SHALL follow the same Educational Writing Standard voice as EO text (Chapter 4, 
Section 4.2): third person, formal clinical register, no editorializing.
MS.6.3 — altText SHALL NOT itself reveal the officialAnswer of any EO referencing the media, to avoid 
giving away the answer through the accessibility description.
MS.7 Technical Requirements: Resolution and Compression
mediaType Resolução Mínima Compressão
image / diagram / illustration 1200×800 px Lossless ou lossy de alta 
qualidade (≥ 90% 
qualidade JPEG 
equivalente).
ecg / ct / mri / ultrasound Conforme padrão DICOM de origem, 
ou 1600×1200 px se exportado como 
imagem estática
Lossless obrigatório para 
preservar detalhe 
diagnóstico.
clinical-photo 1600×1200 px Lossy de alta qualidade 
permitido após de-
identificação (MS.5.3).
MS.7.1 — A Media Object below the minimum resolution for its mediaType SHALL fail Media Validation 
(MS.11) and SHALL NOT be referenced by any EO or Question record.


<!-- PAGE 75 -->

MS.8 Integrity (Checksum)
MS.8.1 — checksum SHALL be the SHA-256 hash of the binary media file and SHALL be recomputed 
and verified at every Audit Pipeline run (MS.15), mirroring MDS.6.2's treatment of pdfSHA256.
MS.8.2 — A checksum mismatch SHALL be treated as a Critical integrity finding and SHALL block the 
affected Media Object from being referenced by any new EO until resolved.
MS.9 Metadata
In addition to the base fields of MS.3, each mediaType carries the type-specific metadata fields listed in Table 
MS.4-A's "Requisitos Adicionais" column. All such fields SHALL be namespaced under a metadata object, per 
Table MS.9-A.
Campo Aplica-se a Descrição
metadata.leadConfiguration ecg Configuração de derivações do traçado (ex.: "12-lead").
metadata.plane ct Plano de corte (axial, coronal, sagittal).
metadata.sequence mri Sequência de pulso (ex.: T1, T2, FLAIR).
metadata.probeType ultrasound Tipo de transdutor utilizado, quando disponível.
MS.10 File Naming Rules
MS.10.1 — Media files SHALL be named {mediaId}.{ext}, where ext reflects the actual file format (e.g., 
png, jpg, dcm); no human-readable or descriptive filenames SHALL be used as the canonical storage name, 
to avoid inadvertent disclosure of clinical content via filename.
MS.11 Media Validation
● mediaType SHALL be a recognized value (MS.4.1).
● copyrightStatus SHALL be declared and, where licensed, SHALL have a valid licenseReference 
(MS.5).
● altText SHALL be non-empty and SHALL NOT reveal the officialAnswer (MS.6).
● Resolution SHALL meet the minimum for its mediaType (MS.7).
● checksum SHALL be present and well-formed (MS.8).
MS.11.1 — A Media Object failing any check above SHALL be rejected at ingestion and SHALL NOT be 
assigned a stable mediaId until corrected and re-submitted.
MS.12 Media Repository
Diretório Conteúdo
/media/originals Arquivos binários originais, indexados por mediaId.
/media/derived Versões derivadas (miniaturas, versões comprimidas para offline).
/media/metadata Registros JSON de Media Object (MS.19).
MS.12.1 — This structure extends, and SHALL remain consistent with, Engineering Appendix A of the 
RKBS and the /master-database/media path of Document 1, Section MDS.20.
MS.13 Relationships
MS.13.1 — A Media Object MAY be referenced by more than one Educational Object or Master Database 
record (e.g., the same ECG strip used in two different practice variants), but each reference SHALL be by 
mediaId, never by duplicating the binary asset.
MS.13.2 — A Media Object SHALL NOT be deleted while any active EO (Chapter 3, Section 3.7) or 
active Question record (Document 1, MDS.7) references its mediaId; removal SHALL follow the archiving 
rules of Chapter 9, Section 9.7 instead.


<!-- PAGE 76 -->

MS.14 Offline Cache Compatibility
MS.14.1 — Every Media Object referenced by an EO included in an offline package (RKBS Engineering 
Appendix J) SHALL be embedded in the package's media/ directory (Appendix J, Table J-1), in a 
resolution-appropriate but size-optimized derived form (MS.12, /media/derived).
MS.14.2 — The offline candidate-facing application SHALL validate each embedded media asset's 
checksum before rendering it, consistent with RKBS-2.8.2.
MS.15 Audit
MS.15.1 — The Media Repository SHALL undergo a periodic Audit Pipeline run, verifying checksum 
integrity and copyrightStatus/licenseReference validity for every active Media Object, independent of and 
complementary to the RKBS Audit Protocol (Chapter 8) and the MDS Audit Pipeline (MDS.15).
MS.15.2 — An expired licenseReference (MS.5.2) discovered during audit SHALL be treated as a Non-
Conformity (RKBS-8.7) and SHALL block the affected media from new Batch inclusion until renewed or 
replaced.
MS.16 Quality
MS.16.1 — Media quality (resolution, compression artifacts, diagnostic legibility for clinical imaging 
types) SHALL be assessed as part of the Quality Gates of Chapter 7 whenever the associated EO is 
processed at Stage 4, extending Gate 1 (Structural) to include Media Validation (MS.11).
MS.17 Versioning
MS.17.1 — Replacing a Media Object's binary content (e.g., a higher-resolution rescan) SHALL create a 
new mediaId and SHALL record a supersedes reference to the prior mediaId, rather than overwriting the 
existing asset in place.
MS.18 Release Rules
MS.18.1 — A Media Object SHALL be eligible for inclusion in a released Batch (Chapter 9) only if it has 
passed Media Validation (MS.11) and, where applicable, carries a currently valid licenseReference 
(MS.5.2).
MS.19 JSON Schema
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "MediaObject",
  "type": "object",
  "required": 
["mediaId","mediaType","fileName","checksum","altText","copyrightStatus"],
  "properties": {
    "mediaId": { "type": "string", "format": "uuid" },
    "mediaType": {
      "type": "string",
      "enum": ["image","diagram","ecg","ct","mri","ultrasound","clinical-
photo","illustration"]
    },
    "fileName": { "type": "string" },
    "checksum": { "type": "string" },
    "altText": { "type": "string", "minLength": 1 },
    "copyrightStatus": {
      "type": "string",
      "enum": ["original-institutional","licensed","public-domain","official-
inep"]
    },
    "licenseReference": { "type": "string" },
    "resolution": { "type": "string" },
    "metadata": { "type": "object" },


<!-- PAGE 77 -->

    "supersedes": { "type": "string" }
  }
}
MS.20 Example
{
  "mediaId": "d4a1...29",
  "mediaType": "ecg",
  "fileName": "d4a1...29.png",
  "checksum": "7fbe...c1",
  "altText": "Traçado eletrocardiográfico de 12 derivações mostrando 
taquicardia de complexo estreito, ritmo regular, sem alterações do segmento 
ST.",
  "copyrightStatus": "original-institutional",
  "resolution": "1800x1200",
  "metadata": { "leadConfiguration": "12-lead" }
}
MS.21 Compliance Matrix
Área Mecanismo de Enforcement
Direitos autorais (MS.5) Bloqueio de ingestão sem copyrightStatus declarado.
Acessibilidade (MS.6) Media Validation (MS.11), item altText.
Integridade (MS.8, MS.15) Verificação de checksum no Audit Pipeline.
Compatibilidade offline (MS.14) Empacotamento per RKBS Appendix J.
— End of Appendix MS —
Compliance Matrix
Maps each normative chapter to its primary enforcement mechanism, per RKBS-10.10.2.
Capítulo Mecanismo de Enforcement Primário
1 — Project Foundation Interpretativo; base para todos os demais mecanismos.
2 — Architecture Specification Controle de acesso e separação de ambientes (implementação de 
plataforma).
3 — Educational Object Model Validação de schema (Apêndice F) em todo Gate 1 (Capítulo 7).
4 — Educational Writing Standard Rubrica Editorial (Apêndice G), Gate 2 (Capítulo 7).
5 — Scientific Validation Standard Validation Report + Approval Matrix (Seção 5.16), Gate 3 (Capítulo 
7).
6 — Educational Content Generation 
Workflow
Self-Check (6.6) e Audit Object (Capítulo 3, 3.9).
7 — Quality Assurance Standard Quatro Quality Gates (Seção 7.5).
8 — Audit Protocol Audit Levels 1–3 e Audit Reports (Seção 8.12).
9 — Operational Specification Batch Release Policy (Apêndice H) e Production Monitoring (9.9).
10 — Governance and Final Provisions Change-Control Process (Seção 10.4) e Governance Custodian 
(Seção 10.3).
Document 1 — Master Database 
Specification (MDS)
Import/Update/Audit Pipelines (MDS.13–MDS.15) e verificação de 
integridade (pdfSHA256/questionHash).
Document 2 — AI Production 
Specification (AIPS)
AI Gates 1–3 (AIPS.17), Model Registry (AIPS.3) e Hallucination 
Detection (AIPS.12).
Document 3 — Media Specification (MS) Media Validation (MS.11) e verificação de 
checksum/licenseReference no Audit Pipeline (MS.15).


<!-- PAGE 78 -->

Rule Index
Summary of RKBS-x.x.x rules by chapter and appendix. Every rule listed is in lifecycle state Active as of this 
consolidated version (RKBS-10.5), except where otherwise noted in the Revision History.
Capítulo / Apêndice Faixa de Numeração Quantidade 
de Regras
Capítulo 1 — Project Foundation RKBS-1.1.1 – RKBS-1.7.3 17
Capítulo 2 — Architecture Specification RKBS-2.1.1 – RKBS-2.8.2 
(+RKBS-2.3.4)
19
Capítulo 3 — Educational Object Model RKBS-3.1.1 – RKBS-3.10.3 24
Capítulo 4 — Educational Writing Standard RKBS-4.1.1 – RKBS-4.9.2 23
Capítulo 5 — Scientific Validation Standard RKBS-5.1.1 – RKBS-5.16.2 33
Capítulo 6 — Educational Content Generation 
Workflow
RKBS-6.1.1 – RKBS-6.14.1 28
Capítulo 7 — Quality Assurance Standard RKBS-7.1.1 – RKBS-7.13.1 
(+RKBS-7.11.2)
22
Capítulo 8 — Audit Protocol RKBS-8.1.1 – RKBS-8.13.1 
(+RKBS-8.12.2)
26
Capítulo 9 — Operational Specification RKBS-9.1.1 – RKBS-9.11.3 25
Capítulo 10 — Governance and Final Provisions RKBS-10.1.1 – RKBS-10.17.3 39
Apêndices A–O (regras suplementares) RKBS-A.1 – RKBS-J.2 13
Document 1 — Master Database Specification (MDS) MDS.1.1 – MDS.21.1 32
Document 2 — AI Production Specification (AIPS) AIPS.1.1 – AIPS.17.1 32
Document 3 — Media Specification (MS) MS.1.1 – MS.18.1 27
Total de regras normativas na especificação (RC1 + Documents 1–3): 360. Com a publicação do Document 3, a 
RKBS v2.0 RC1 está agora completa: 10 capítulos, 15 apêndices (A–O) e 3 documentos normativos 
complementares (MDS, AIPS, MS).


<!-- PAGE 79 -->

List of Tables
Tables are numbered by chapter/appendix and appear inline at point of use. Total tables in this specification: 65, 
distributed as follows.
Capítulo / Apêndice / Documento Nº de Tabelas
Capítulo 1 2
Capítulo 2 3
Capítulo 3 6
Capítulo 4 2
Capítulo 5 6
Capítulo 6 4
Capítulo 7 5
Capítulo 8 5
Capítulo 9 3
Capítulo 10 6
Apêndices A–O 4
Document 1 — MDS 6
Document 2 — AIPS 6
Document 3 — MS 7


<!-- PAGE 80 -->

List of Figures
ASCII-format workflow diagrams embedded in the normative text. Total: 7.
Figura Localização
Fig. 5.13-1 — Validation Workflow Capítulo 5, Seção 5.13
Fig. 6.11-1 — State Transition Diagram Capítulo 6, Seção 6.11
Fig. 8.6-1 — Audit Execution Workflow Capítulo 8, Seção 8.6
Fig. 9.8-1 — Release Workflow Capítulo 9, Seção 9.8
Fig. B-1 — Repository Tree Apêndice B
Fig. MDS.13-1 — Import Pipeline Document 1 (MDS), Seção MDS.13
Fig. AIPS.6-1 — Generation Pipeline Document 2 (AIPS), Seção AIPS.6
Additional code listings (JSON schemas and worked examples, not diagrams) appear in Chapter 3 (Section 
3.11), Appendices C, K, L, and M, Document 1 (MDS.11–MDS.12), Document 2 (AIPS.18–AIPS.19), and 
Document 3 (MS.19–MS.20) — 11 listings in total.


<!-- PAGE 81 -->

List of Appendices
Apêndice Título
A Repository Structure
B Repository Tree
C EO JSON Schema
D Controlled Vocabulary
E Scientific Reference Library
F Validation Schema
G Editorial Rubric
H Batch Release Policy
I Production Metrics
J Offline Package Specification
K Example Educational Object
L Example Audit Report
M Example QA Report
N Migration Guide
O Glossary


<!-- PAGE 82 -->

List of Normative Documents
Companion documents at the same binding level as Chapters 1–10, per each document's own Section 1 
(Introduction and Objective).
Documento Título Regras
1 Master Database Specification (MDS) 32
2 AI Production Specification (AIPS) 32
3 Media Specification (MS) 27


<!-- PAGE 83 -->

Document Statistics
Métrica Valor
Capítulos normativos 10
Engineering Appendices 15 (A–O)
Documentos normativos complementares 3 de 3 publicados (MDS, AIPS e MS 
completos)
Total de regras RKBS-x.x.x / MDS.x.x / AIPS.x.x / MS.x.x 360
Total de tabelas 65
Total de figuras (diagramas ASCII) 7
Total de listagens de código (JSON) 11
Páginas estimadas (documento consolidado) ≈ 85–90
Versão 2.0.0 — Release Candidate 1 (RC1)
Status Release Candidate
Estas estatísticas SHALL ser regeneradas a cada nova versão publicada, per RKBS-10.15.2, e não editadas 
manualmente de forma independente do conteúdo normativo.
