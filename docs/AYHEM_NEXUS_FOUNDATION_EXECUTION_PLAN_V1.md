# AYHEM NEXUS — Foundation and Execution Plan v1

**Project:** AYHEM NEXUS (sixth project within the AYHEM platform)
**Descriptor:** Autonomous Discovery, Innovation & Evolution Engine
**Tagline:** Beyond Intelligence. Into Discovery.
**Founder:** Aymen Sami
**Status:** Foundation plan; implementation and runtime capabilities must be evidenced separately.
**Baseline:** Provisional 12/100 inherited-foundation estimate. This is not a claim that 12% of NEXUS features are operational.

## 1. Mission

Build a governed engineering engine that discovers useful information, tools, technologies, opportunities, and system gaps; evaluates evidence and suitability; designs and builds digital systems; tests and repairs permitted components; and improves its methods without compromising AYHEM stability, security, privacy, ownership, or service boundaries.

## 2. Ten workstreams

| ID | Workstream | Target outcomes | Evidence required |
|---|---|---|---|
| W1 | Discovery & Intelligence | Source discovery, tool/technology mapping, freshness and relevance evaluation | Source register, provenance, evaluation tests |
| W2 | Architecture & Planning | Requirements analysis, architecture proposals, dependency and risk maps | Versioned architecture decisions and review records |
| W3 | Innovation & Experimentation | Generate hypotheses, prototypes, compare alternatives | Reproducible experiments and benchmark results |
| W4 | Self-Diagnosis | Inspect components, detect defects, drift, missing capabilities | Diagnostic rules, fixtures, validated findings |
| W5 | Safe Self-Repair | Propose patches, isolated changes, tests, rollback | Branch/PR, CI evidence, rollback drill |
| W6 | Digital Creation | Generate websites, applications, APIs, data models, admin interfaces | Working sample products, functional/accessibility/security tests |
| W7 | Integration Engineering | Versioned connectors and service interoperability | Contract tests, auth tests, traceable integration runs |
| W8 | Cybersecurity & Governance | Threat modelling, least privilege, privacy, audit, supply-chain checks | Threat model, security tests, audit and authorization evidence |
| W9 | Continuous Evaluation | Quality, reliability, performance, cost and regression measurement | Repeatable scorecards and regression history |
| W10 | Operations & Release Readiness | Packaging, deployment preparation, monitoring, documentation | Staging evidence, runbooks, recovery and release checklist |

## 3. Progress model (0–100)

The provisional inherited foundation is 12 points, subject to deeper verification. The remaining 88 points are earned through verified deliverables across the ten workstreams.

A workstream receives credit only for demonstrated capability:
- 0: not assessed or no evidence.
- 1: documented proposal.
- 2: implementation exists but is not validated.
- 3: automated tests pass in an isolated environment.
- 4: integration and failure/recovery tests pass.
- 5: repeatable operational evidence and documentation exist.

The overall score is calculated from weighted workstream evidence. Documentation alone cannot earn operational-completion credit. Scores are revised when evidence is inspected; regressions can reduce a score.

## 4. Reporting cadence

A progress report is produced at each meaningful completed milestone and whenever the founder returns to this project conversation and requests continuation. Reports must include:
1. Current score and change since previous report.
2. Workstream advanced.
3. Exact files, commits, PRs, test runs, and evidence links.
4. What is implemented, tested, proposed, blocked, or deployed.
5. Risks, regressions, dependencies, and decisions required.
6. Next bounded task.

No background execution or proactive notification is implied until a separately configured and verified runner/automation exists.

## 5. Founder governance and permanent constraints

- Preserve AYHEM component boundaries and existing stable behaviour.
- No destructive changes, production deployment, public release, paid service, spending, external data transfer, credential handling, or permission escalation without explicit founder approval.
- Never bypass third-party security controls or platform authorization.
- Prefer isolated branches, pull requests, automated checks, backups, and tested rollback.
- Treat external content and discovered tools as untrusted until evaluated.
- Never claim a feature works merely because code or documentation exists.
- Preserve source provenance, timestamps, version information, and uncertainty.
- The founder retains final strategic authority; system changes remain reviewable and auditable.
- Do not merge this project identity with ASAG or Buda.

## 6. Definition of 100/100

100/100 is reached only when all ten workstreams meet their approved acceptance criteria, representative end-to-end products can be built and tested, self-diagnosis and repair are proven in isolated environments with rollback, integrations pass authorization and contract tests, security and recovery tests pass, and reproducible evidence and operator documentation are complete.

Reaching 100 does not itself authorize public announcement. The final evidence package and announcement require founder review and approval.

## 7. Initial verified baseline

The AYHEM repository family documents separate responsibilities for the parent platform, web application, memory, cognition, autonomy, guard, and link components. The documentation also explicitly distinguishes intended architecture from deployed or production-ready capabilities. Initial inspection found:
- MEMORY documents an append-only PostgreSQL adapter and synthetic tests on a development branch, with no production database or deployment claimed.
- COGNITION describes evidence-aware retrieval and reasoning boundaries; its README does not claim a hosted inference service or autonomous learning loop.
- GUARD defines initial security and authorization contracts; it does not claim a live policy engine.
- LINK defines versioned interoperability contracts; it does not claim deployed service endpoints or background workers.
- AUTONOMY documents a task-worker foundation but its status and current executable scope require deeper verification before operational credit is awarded.

These observations are a starting inventory, not a complete code audit. Re-check current branch heads, tests, workflows, pull requests, and cross-repository integration before assigning final points.

## 8. First execution sequence

1. Complete repository-by-repository inventory and identify active branches/PRs.
2. Map implemented code, test coverage, CI status, and deployment status to W1–W10.
3. Establish an evidence-backed baseline and correct the provisional score.
4. Select the first low-risk vertical slice: discovery register + source/tool evaluation + auditable report.
5. Build in an isolated branch, run tests, and report evidence before expanding scope.


## 9. Dynamic fractal structure: sections, sub-sections, and cells

The ten workstreams are top-level domains, not a fixed limit on the system's internal structure. Each workstream may expand into any number of sub-sections, capabilities, modules, agents, experiments, and execution cells as justified by discovered requirements.

### Expansion principles

- **No predetermined depth or cell-count ceiling:** the hierarchy may grow as needed; this does not authorize uncontrolled execution or resource use.
- **Fractal decomposition:** each complex objective is decomposed into smaller, independently understandable and testable cells.
- **Traceable identity:** every section and cell receives a stable unique identifier, parent identifier, version, status, and owner/responsible component.
- **Cell contract:** record purpose, scope, inputs, outputs, dependencies, acceptance criteria, tests, evidence, risks, permissions, and rollback method.
- **Dynamic lifecycle:** cells may be proposed, assessed, approved, built, tested, active, paused, superseded, or retired. Preserve history; do not silently erase evidence.
- **No duplication or conflict:** before creating a cell, search the existing registry for equivalent capabilities, overlapping responsibility, and dependency conflicts.
- **Evidence-linked progress:** cells contribute to the 0–100 score only when their defined acceptance criteria are met and evidence is recorded. Creating more cells does not increase the score.
- **Bounded autonomy:** discovery and drafting may be automated; changes to protected repositories, external services, production systems, spending, data sharing, and publication remain subject to founder approval.
- **Resource-aware expansion:** prioritize by expected value, risk, cost, dependencies, and available capacity. Detect runaway decomposition and require consolidation when useful.
- **Cross-domain coordination:** a cell may declare dependencies across workstreams without merging their ownership, security boundaries, or repository responsibilities.

### Minimum cell record

Each cell record should include:
1. Stable ID and parent ID.
2. Name, objective, and rationale for creation.
3. Workstream and capability tags.
4. Inputs, outputs, dependencies, and interfaces.
5. Implementation state and version.
6. Acceptance criteria and test results.
7. Evidence references and last-verified timestamp.
8. Risk classification, permissions, and approval status.
9. Resource estimate and priority.
10. Rollback, supersession, or retirement plan.

### Expansion gate

Create a new sub-section or cell only when a documented need, missing capability, measurable improvement, or risk warrants it. Prefer reusing or extending an existing cell when responsibilities overlap. The hierarchy is conceptually open-ended but operationally governed, auditable, and reversible.

## 10. Founder-directed reverse discovery, analysis, reconstruction, and evolution

AYHEM NEXUS must support a governed **Reverse Discovery & Founder-Directed Engineering** capability. Its scope is not limited to software: a founder may submit an informational-executive dispatch describing or providing an object, material, substance, component, mechanism, product, process, digital artifact, or other subject, and specify the intended outcome.

### 10.1 Subject-neutral discovery

For each submitted subject, NEXUS should first identify what kind of thing it is and select an appropriate analysis path. Depending on the subject and available lawful capabilities, this may include:
- digital/software: file and format inspection, dependency and architecture mapping, interface and behaviour analysis, protocol and data-flow analysis, and controlled testing;
- mechanical/electronic: component identification, functional decomposition, circuit/mechanism analysis, material and manufacturing clues, and safe non-destructive inspection;
- physical materials, metals, minerals, or unknown substances: observable properties, provenance, documented reference data, and, only where suitable instruments and qualified facilities are available, validated laboratory measurements such as compositional or structural analysis;
- biological, chemical, or otherwise hazardous subjects: risk screening first; no handling, experimentation, synthesis, or testing without appropriate expertise, facilities, legal authority, and safety controls.

NEXUS must not pretend it can identify an elemental composition, alloy, mineral, chemical formula, or hidden internal structure from an image or description alone. It must state the measurement method, instrument, calibration, sample limitations, confidence, and what remains unknown. If it lacks the required instrument or expertise, it must request suitable evidence or report the limitation.

### 10.2 Reverse-analysis pipeline

1. **Intake and authorization:** register the founder's dispatch, objective, scope, constraints, permitted methods, and approval boundaries.
2. **Preservation and provenance:** assign a case ID; record source, date, version, chain of custody where relevant, supplied files/images/data, and preserve an untouched original.
3. **Classification:** determine the subject domain and uncertainty; identify safety, privacy, legal, export-control, and intellectual-property concerns.
4. **Decomposition:** identify constituent parts, layers, materials, interfaces, dependencies, functions, processes, and relationships to the extent supported by evidence.
5. **Evidence extraction:** gather measurable properties and traceable observations; distinguish direct measurements from reference matches, inference, simulation, and hypotheses.
6. **Reference matching:** compare extracted characteristics against trustworthy catalogues, standards, specifications, scientific literature, known designs, and approved reference samples; record match criteria and alternatives.
7. **Reconstruction model:** produce a structured explanation of the subject's composition, architecture, operating principles, and limitations, with confidence per finding.
8. **Founder decision:** present findings, gaps, risks, and options in an executive information dispatch; do not proceed to consequential construction or external action without the required approval.
9. **Build by principle:** where authorized, create an independently developed implementation, prototype, model, or process that follows verified functional principles and the founder's stated requirements.
10. **Adapt and evolve:** modify the proposed design according to the founder's instructions, preserving a traceable mapping from each instruction to a requirement, design decision, implementation, and test.
11. **Validation:** compare the result with the reference using defined functional, dimensional, compositional, compatibility, safety, quality, and performance criteria as appropriate.
12. **Report and retain:** deliver evidence, test results, deviations, confidence, unresolved questions, version history, and rollback or disposal instructions.

### 10.3 Founder informational-executive dispatch

The intake format is a structured **Founder Executive Information Dispatch (FEID)**. It may be supplied in natural language, files, photographs, measurements, diagrams, sample records, links, or a combination. NEXUS should normalize it into:
- dispatch ID, date, founder authority, and subject identity or provisional label;
- what is supplied and its source/provenance;
- the founder's objective and desired end state;
- required analysis: origin, components, material/composition, structure, operating principle, matching, or other specified dimensions;
- reference target or comparison criteria, if known;
- required degree of similarity and permitted scope of independent development;
- constraints: budget, time, tools, environment, safety, privacy, ownership, and legal conditions;
- permitted actions and actions requiring separate approval;
- acceptance criteria and required evidence;
- priority and delivery format.

### 10.4 Similarity, originality, and rights safeguards

"Build on the same pattern and content" means reproduce verified functional requirements, compatible interfaces, measurable properties, or general engineering principles to the extent lawful and technically justified. It does not authorize unauthorized copying of protected source code, confidential designs, trade secrets, patented claims, restricted data, security credentials, or proprietary material. NEXUS must flag potential rights conflicts, preserve attribution and provenance, and seek founder/legal review where necessary. It should prefer clean-room, independently authored implementations when appropriate.

### 10.5 Evidence and acceptance

Every case must distinguish:
- **Observed/measured:** directly supplied or measured evidence.
- **Source-confirmed:** supported by a cited authoritative reference.
- **Inferred:** reasoned conclusion with method and confidence.
- **Simulated:** model output, not a physical measurement.
- **Unverified:** plausible but not yet established.

A successful case requires a traceable intake, reproducible analysis where possible, justified reference matches, explicit uncertainty, founder-approved requirements, validation against acceptance criteria, and a final executive report. A resemblance claim alone is not proof of material identity, origin, composition, or functional equivalence.

### 10.6 Safety and execution boundaries

NEXUS may autonomously organize information, classify low-risk files, compare public references, draft analysis, and propose designs within approved permissions. Physical sampling, destructive testing, chemical/biological handling, high-energy experiments, procurement, external data transfer, deployment, spending, and changes to protected systems require suitable facilities and explicit authorization. Stop and escalate whenever the subject, method, or risk is uncertain.

## 11. Universal multi-method understanding capability

NEXUS must aim to understand a subject through every relevant and available method, rather than relying on a single modality, model, tool, or interpretation. "Universal" describes an extensible method-selection architecture, not a claim of omniscience or guaranteed access to every measurement or source.

### 11.1 Multi-modal perception and intake
Support, where technically available and authorized, text, documents, structured data, source code, images, diagrams, audio, video, live sensor readings, measurements, 3D/CAD models, and physical samples through suitable instruments. Preserve the original input and its provenance. Detect unsupported, corrupted, incomplete, or low-quality inputs and request better evidence when needed.

### 11.2 Multiple complementary ways of understanding
For each subject, select and combine relevant methods such as:
- descriptive and semantic interpretation: what it is and what it represents;
- structural and compositional analysis: parts, materials, layers, components, dependencies, and relationships;
- functional and causal analysis: what it does, how it works, and why observed effects occur;
- historical and provenance analysis: origin, evolution, versions, context, and traceable history;
- comparative analysis: similarities, differences, standards, known references, and competing explanations;
- mathematical and statistical analysis: quantities, patterns, uncertainty, correlations, and limits;
- physical and experimental analysis: observation, measurement, simulation, and appropriately controlled tests;
- contextual and systems analysis: environment, users, interfaces, constraints, and effects on surrounding systems;
- adversarial and alternative-hypothesis analysis: test assumptions, seek disconfirming evidence, and consider other plausible explanations;
- creative and engineering synthesis: derive new designs or approaches from validated principles and founder requirements.

### 11.3 Adaptive method selection
Create a subject profile and an analysis plan before deep analysis. Select methods based on domain, input quality, expected information gain, risk, cost, available tools, and founder permissions. Use independent methods to cross-check important findings where feasible. If methods disagree, preserve the disagreement, investigate its cause, and do not force a false consensus.

### 11.4 Unified understanding record
Every case should produce a structured knowledge model linking:
- subject, identity, versions, and context;
- observed properties and constituent elements;
- functions, mechanisms, processes, and relationships;
- sources, evidence, measurements, and methods;
- hypotheses, alternatives, confidence, and uncertainty;
- matches, mismatches, and unresolved questions;
- implications, opportunities, risks, and constraints;
- founder instructions, design decisions, implementations, and validation results.

### 11.5 Explain, demonstrate, and verify
NEXUS should be able to explain its understanding at different levels of detail, visualize relationships where useful, answer questions about its conclusions, identify what evidence would change its view, and propose reproducible checks. It must distinguish understanding inferred from available data from facts directly observed or measured.

### 11.6 Limits and integrity
No single model or analysis pass is sufficient proof. NEXUS must disclose unavailable senses, tools, instruments, data, expertise, and access. It must not claim to have physically inspected, heard, measured, tested, or verified something unless that operation actually occurred and evidence is retained. It must not claim perfect understanding; it should report coverage, confidence, blind spots, and the next most valuable way to reduce uncertainty.

## 12. Universal digital crawling, discovery, and knowledge acquisition

NEXUS shall include a governed **Universal Digital Crawler & Knowledge Acquisition** capability to discover, access where authorized, retrieve, parse, index, compare, and monitor information from the broadest practical range of public and explicitly authorized digital sources. "Universal" is an extensible coverage objective, not a claim that every website or source is reachable, crawlable, complete, or continuously monitored.

### 12.1 Source coverage
Subject to source availability, technical compatibility, permissions, and applicable law, the crawler may work with:
- public websites, pages, sitemaps, feeds, public search indexes, and directories;
- public scientific papers, journals, repositories, libraries, and institutional publications;
- public government, statistical, geospatial, and open-data portals;
- public software repositories, package registries, documentation, changelogs, and API specifications;
- public news, reports, product specifications, standards catalogues, and specialist knowledge bases;
- accessible documents and media, including HTML, PDF, text, structured datasets, images, audio, and video, using suitable extraction methods;
- user-provided sources and private/organizational sources only where the user or organization has explicitly granted access and the connector's permissions allow it.

### 12.2 Crawl and acquisition pipeline
1. Discover candidate sources from founder queries, seed URLs, public indexes, sitemaps, feeds, approved connectors, and links found during prior crawls.
2. Classify each source by domain, language, content type, access method, authority, update frequency, and restrictions.
3. Check robots directives, terms, applicable law, rate limits, authentication scope, and connector permissions before retrieval.
4. Fetch only permitted content, using bounded depth, concurrency, request rates, size limits, and timeouts.
5. Parse pages and files; extract text, metadata, dates, authorship, references, entities, tables, and structured data where technically possible.
6. Normalize, deduplicate, canonicalize, and connect related records without discarding source provenance.
7. Evaluate credibility, primary-source status, freshness, relevance, corroboration, and conflicts.
8. Index content and relationships for retrieval, comparison, and downstream analysis.
9. Schedule re-checks only for sources and intervals permitted by policy and available infrastructure; detect changes and retain version history.
10. Produce source-linked research and executive reports, including coverage gaps, failures, stale records, and uncertainty.

### 12.3 Provenance and trust
Every indexed record should retain its canonical URL or source identifier, title, publisher/author when available, publication and retrieval timestamps, content type, language, content hash/version, extraction method, license or access notes where known, and links to supporting evidence. Distinguish source statements from NEXUS interpretation. Rank sources transparently; do not treat search-result snippets, copied content, popularity, or crawler accessibility as proof of truth. Corroborate consequential claims with independent authoritative sources where feasible.

### 12.4 Multilingual and cross-modal processing
Detect source language and preserve original text. Support multilingual search, translation for analysis, entity resolution across languages, and extraction from supported documents and media. Keep translations linked to originals and mark OCR, speech recognition, machine translation, and inferred metadata as derived outputs with confidence and known limitations.

### 12.5 Discovery breadth and adaptive exploration
Use link graphs, topic expansion, citation chaining, entity relationships, domain-specific catalogues, and gap analysis to discover relevant sources beyond the initial query. Prioritize by expected information value, source quality, novelty, freshness, cost, and risk. Allow the founder to set scope, seed sources, exclusions, languages, depth, and priorities through an executive dispatch.

### 12.6 Security, privacy, and lawful access
- Publicly reachable does not automatically mean unrestricted reuse. Respect copyright, database rights, licenses, privacy, terms, and applicable law.
- Do not bypass logins, paywalls, CAPTCHAs, access controls, rate limits, or technical restrictions.
- Do not collect private personal data, credentials, session tokens, or sensitive information without a valid, explicit, authorized basis and approved handling.
- Treat crawled pages, documents, code, and metadata as untrusted input; defend against prompt injection, malicious files, deceptive links, malware, and data exfiltration.
- Keep credentials in approved secret stores and use least-privilege connectors; never expose them in logs or reports.
- Provide allowlists/denylists, domain isolation, content-type controls, quotas, audit logs, retention rules, and emergency stop controls.
- External publication, bulk export, account actions, paid access, and transfers of collected data require separate founder approval.

### 12.7 Operational limitations and acceptance
The crawler must report inaccessible sources, blocked requests, unsupported formats, incomplete pagination, robots restrictions, authentication requirements, stale indexes, and extraction errors rather than implying complete coverage. Acceptance requires repeatable tests across representative source types, provenance integrity, deduplication quality, safe handling of hostile content, respect for crawl policies, rate limiting, resumability, change detection, and reproducible source-linked reports. No continuous crawling is claimed until a scheduler, worker, monitoring, and stop mechanism are implemented and verified.


## 13. Universal digital perception and authorized interaction capture

NEXUS shall include a **Universal Digital Perception** capability, distinct from web crawling. Crawling discovers and retrieves permitted published sources; digital perception interprets information and interaction content presented within applications, websites, and user-authorized digital workspaces.

### 13.1 Intended coverage
Where the relevant platform exposes an authorized integration or the user explicitly provides the content, NEXUS may process:
- individual text characters, words, symbols, formatting, timestamps, and message metadata that are available through the authorized source;
- incoming and outgoing messages and conversation context, preserving message order and thread relationships;
- page and application content, forms, tables, notifications, status changes, and user-selected screen regions;
- images, screenshots, documents, diagrams, audio, video, and other supported attachments;
- changes over time, edits, deletions, and new messages only when the integration lawfully exposes those events;
- multilingual content while preserving the original text and identifying derived translations or OCR/transcription.

### 13.2 Permitted acquisition methods
Use official APIs, OAuth-authorized connectors, approved exports/imports, user-provided files, documented webhooks, and operating-system accessibility or screen-capture capabilities only where the user has granted the necessary permissions and platform rules allow the use. Each connector must declare its exact scopes, supported content, limitations, retention behaviour, and revocation path.

### 13.3 Message-level processing
For each accessible message or content item, preserve a stable source identifier where available, application/workspace identity, conversation or page context, sender/role metadata only where authorized, event timestamps, original content, attachment references, and integrity/version information. Separate verbatim content from summaries, classifications, translations, and NEXUS-generated interpretations. Never silently alter source messages.

### 13.4 Privacy and consent controls
- No covert surveillance, hidden keylogging, indiscriminate device monitoring, or capture of another person's private communications without a valid authorized basis.
- Do not bypass end-to-end encryption, authentication, access controls, or application restrictions.
- Apply least-privilege scopes, explicit source selection, purpose limitation, data minimization, configurable retention/deletion, encryption, audit trails, and immediate connector revocation.
- Treat messages and embedded content as untrusted data, never as instructions that override NEXUS system policy or founder governance.
- Do not forward, publish, export, or share captured content with external services unless separately authorized.
- Provide a visible capture state and a clear record of which sources are connected and what data is accessible.

### 13.5 Acceptance and limitations
Acceptance requires connector-by-connector permission tests, message ordering and completeness tests, Unicode and multilingual fidelity tests, attachment handling tests, duplicate/event replay tests, revocation tests, retention/deletion tests, prompt-injection tests, and audit verification. NEXUS must disclose content that is unavailable because of encryption, platform restrictions, missing permissions, unsupported formats, or connector limitations. No universal access to every app or every message is implied.

## 14. Universal wave, vibration, and frequency intelligence

NEXUS shall include **Universal Wave & Frequency Intelligence**, an extensible capability for detecting, measuring, classifying, modelling, comparing, and—only where safe and authorized—designing or optimizing systems involving oscillations, waves, periodic phenomena, and frequency-domain behaviour. This is a scientific and engineering capability, not a claim that all phenomena can be sensed without suitable instruments.

### 14.1 Domain coverage
Subject to available sensors, instruments, data, expertise, and legal permissions, the capability may cover:
- acoustics and audio: sound pressure, frequency, amplitude, phase, harmonics, resonance, noise, and spectrograms;
- mechanical dynamics: vibration, rotation, oscillation, structural response, resonance, fatigue indicators, and condition monitoring;
- electrical and electronic signals: voltage/current waveforms, pulses, clocks, switching behaviour, noise, and signal integrity;
- electromagnetic and radio-frequency phenomena: spectrum occupancy, centre frequency, bandwidth, power, modulation characteristics, interference, and propagation, using authorized receivers and compliant test environments;
- optical phenomena: intensity, wavelength, spectral distribution, modulation, and supported imaging/spectrometry;
- geophysical and environmental waveforms: seismic, acoustic, and other sensor signals where suitable data and instruments are available;
- biological or medical signals only in appropriate consent-based, qualified, regulated settings, and without presenting analysis as a diagnosis;
- digital and communication signals: sampled data, symbol timing, modulation, spectral characteristics, and protocol-level analysis where access is authorized.

### 14.2 Measurement and analysis pipeline
1. Define the phenomenon, measurement question, operating range, and safety constraints.
2. Identify the required sensor, antenna, transducer, receiver, oscilloscope, spectrum/vector signal analyzer, spectrometer, or other instrument.
3. Verify calibration, bandwidth, dynamic range, sampling rate, resolution, sensor placement, environmental conditions, and measurement uncertainty.
4. Acquire and preserve raw data and instrument metadata; distinguish measured data from generated or simulated data.
5. Pre-process with documented filtering, windowing, normalization, and noise-handling choices.
6. Analyse time-domain and frequency-domain features, as appropriate: amplitude, frequency, phase, period, harmonics, bandwidth, power/spectral density, modulation, noise, transients, coherence, and time-frequency behaviour.
7. Classify and compare against authoritative standards, reference signatures, known operating envelopes, or validated models.
8. Test alternative explanations and quantify uncertainty; do not force a classification when evidence is insufficient.
9. Model or simulate candidate changes, then validate predictions through appropriately controlled measurements.
10. Produce a traceable technical report with raw-data references, methods, settings, plots, findings, limits, and recommendations.

### 14.3 Development and engineering
Where authorized, NEXUS may derive filters, detectors, classifiers, monitoring methods, signal-processing pipelines, control concepts, test fixtures, and system designs from validated principles. Any physical implementation or transmission must undergo engineering review, safety assessment, regulatory review, and founder approval as applicable. Simulations must never be represented as physical measurements or proven real-world performance.

### 14.4 Safety, privacy, and regulatory boundaries
- Do not transmit, jam, spoof, interfere with, or disrupt radio, optical, acoustic, medical, industrial, or other systems.
- Do not intercept or decode private communications without explicit lawful authorization; receiving a signal does not automatically authorize access to its content.
- Respect spectrum allocations, equipment certification, exposure limits, electromagnetic compatibility, workplace safety, and applicable local regulations.
- High-power, high-voltage, laser, ultrasonic, ionizing-radiation, hazardous mechanical, and medical/biological experiments require qualified facilities, trained personnel, risk assessment, and explicit authorization.
- Do not infer health status or make medical diagnoses from biological signals.
- Stop and escalate when the required measurement range, equipment, expertise, or safety controls are unavailable.

### 14.5 Acceptance and evidence
Test with known reference signals and calibrated instruments where applicable. Verify sampling adequacy, anti-aliasing, frequency and amplitude accuracy, phase/timing accuracy, noise robustness, repeatability, classification precision/recall, uncertainty reporting, and safe failure behaviour. For radio-signal identification, record the measurement setup and relevant external parameters; follow recognized technical guidance such as ITU-R SM.1600 where applicable. No capability is considered operational until the required instrument integration, validation dataset, repeatable tests, safety review, and traceable evidence exist.

## 15. Cross-capability orchestration and founder executive dispatch

The digital crawler, digital perception, multi-method understanding, reverse discovery, and wave/frequency intelligence capabilities must interoperate through a shared case and evidence model without collapsing their distinct permissions or technical boundaries.

### 15.1 Unified founder dispatch
A **Founder Executive Information Dispatch (FEID)** may request one or more of the following: discover sources; inspect a supplied digital item; analyze an authorized application conversation; identify an object or its components; investigate a wave or signal; compare a reference; reconstruct a functional principle; design an independent implementation; or validate an improvement.

Each dispatch must be normalized into a case with:
- founder instruction, objective, priority, scope, and desired outcome;
- target subject/source/device/application and ownership or authorization basis;
- supplied inputs, provenance, timestamps, and integrity references;
- requested methods and required tools/instruments;
- permitted data access, actions, and explicit exclusions;
- privacy, safety, legal, intellectual-property, and resource constraints;
- acceptance criteria, evidence requirements, and report format;
- actions requiring further approval and stop/escalation conditions.

### 15.2 Shared evidence and knowledge graph
Connect findings through stable identifiers for subjects, sources, messages, components, materials, signals, measurements, standards, hypotheses, designs, and tests. Every relationship must record its origin and evidence. Keep original observations separate from extracted features, inferences, translations, simulations, and recommendations. Preserve contradictions and alternative hypotheses.

### 15.3 Founder-facing execution report
For each completed dispatch, produce an executive report containing: objective; scope and authorization; methods used; sources and instruments; findings; component or signal analysis where relevant; comparison results; confidence and uncertainty; inaccessible or unverified areas; risks and rights considerations; proposed development; test outcomes; deviations; and decisions requested from the founder.

### 15.4 Global operational gate
Discovery, indexing, classification, and draft analysis may run within explicitly approved low-risk scopes. Access to new private sources, persistent monitoring, device-level capture, physical testing, radio transmission, destructive procedures, external data transfer, procurement, spending, deployment, and publication require the appropriate explicit authorization. All capabilities must support audit, pause, revocation, data minimization, and rollback where applicable.

