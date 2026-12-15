# From Evidence-First Industrial AI to Expert Digital Counterparts: A Technical Evolution Supplement to ASNS v1.4

**Supplement 1.0 | December 2026 technical positioning | Publication date: December 15, 2026**

Author: CHUEH POHSUN (闕伯勲)  
Publisher: Embodied Worker Co., Ltd. (具象職人股份有限公司)  
Technical architecture: Kangaroo TEC Corporation (肯革陸科技有限公司)  
DOI: https://doi.org/10.5281/zenodo.25220126

> Evidence before inference. Replay before trust.

## Abstract

ASNS v1.4, published in August 2026, established a physical evidence foundation for industrial AI: stable equipment and channel identity, explicit time semantics, acquisition state, source lineage, preservation of original evidence, recalculable derivatives, and human-reviewed knowledge. In December 2026, EDC's product positioning evolved from the historical EdgeAI Data Core to Expert Digital Counterpart. This supplement neither revises nor replaces ASNS v1.4. It builds on its original evidence governance to describe the responsibilities of AI Mapper, the Embodied Tag model, Golden Baselines, governed MCP knowledge services, Hermes Agent, and Mattermost chat collaboration. A01–A10 establish additional publicly verifiable Agentic AI requirements; these are inspectable specifications, not deployment acceptance results. EDC is the tool experts use to build their digital counterparts; an Embodied Digital Craftsman is the outcome experts create with that tool. Industrial applications use ASNS to protect physical evidence; non-industrial applications can use knowledge, tasks, and collaboration without sensors.

**Keywords:** ASNS, Evidence-First AI, Expert Digital Counterpart, Embodied Tag, Golden Baseline, MCP, Hermes, Mattermost, Agentic AI, data lineage, human review.

## 1. Publication scope and terminology evolution

ASNS (AI Sensory Neural System) remains an architecture and methodology for physical-world sensing, evidence governance, and knowledge formation. It is neither a single product nor an international standard; ASNS, vCAN, EDC, Tagger, UID, and CID are author-defined technical terms. The historical EDC (EdgeAI Data Core) is the edge time-series data core of ASNS. It receives data with explicit lineage and supplies read-only L1 queries. This historical name remains unchanged in v1.4.

The current EDC (Expert Digital Counterpart) is the product and tool with which experts establish, manage, and apply their knowledge and judgment digitally. It combines physical sensing (where applicable to industry), evidence governance, professional knowledge, Agentic AI, task execution, and chat collaboration. The former data-core capability remains a necessary evidence subsystem in industrial deployments, not the full definition of the current product. Readers must therefore distinguish the two expansions of EDC by publication context and must not retroactively apply the current name to historical documents. Embodied Digital Craftsman describes the outcome achieved when an expert uses EDC to make their experience, knowledge, and judgment digitally accessible and transferable. It is not a product name, nor a claim that AI is the human expert.

![Figure 1. Technical evolution and terminology scope](figures/01-evolution.svg)

## 2. ASNS evidence governance: the academic foundation must not be weakened

Physical evidence is not a guarantee that sensors are always correct. The minimum record comprises UID, CID, Timestamp, Time Semantics, Value, Acquisition State, Source Type, and Configuration Version. A UID stably identifies an equipment unit within a defined plant or deployment scope. A CID stably identifies a physical channel under that UID; a CID is not assumed to be globally unique. UID + CID establishes verifiable identity. Tags are readable names and semantic mappings: renaming a tag does not change physical channel identity. Mappings, units, scaling, purpose, and location information should retain versions.

Event time, reception time, gateway polling time, and insertion time must be explicitly distinguished. If a polled observation lacks a source event timestamp, a reception timestamp must never be labeled as native event time. Acquisition state is preserved alongside the value; timeout, disconnection, parsing error, stale data, and out-of-range states are not equivalent to a physical zero or equipment failure. Source protocol, device address, configuration version, scale, unit, polling interval, and transformation lineage must remain traceable. Sampling rate, time accuracy, observation scope, and synchronization error depend on deployment verification; nominal values cannot substitute for measurements.

L1 original acquisition evidence is append-only through supported user interfaces and APIs. This is an engineering interface and permission boundary, not a claim that physical storage cannot be destroyed. L2 holds recalculable time alignment, transformations, behavior features, baselines, and deviation results; rules, parameters, versions, source intervals, and granularity remain traceable, without overwriting L1. L3 retains human-reviewed professional knowledge, applicability and invalidation conditions, reviewers, versions, and evidence references. AI judgments must identify UID + CID, time interval, granularity, L2 version, and knowledge sources. If evidence is insufficient, limitations and uncertainty should be stated rather than fabricating evidence.

Routine analysis in the current architecture prioritizes L2 features and reviewed L3 knowledge, returning to original L1 through read-only replay for verification. L1-V is native vCAN evidence. Under the standard implementation admission scope stated in v1.4, L1-S comprises approved read-only Modbus TCP mirrors and Modbus RTU data through approved gateways with explicit lineage. These source types must not be treated as homogeneous evidence. MQTT, OPC UA, BACnet, and other sources do not acquire L1 status merely through connectivity.

![Figure 2. ASNS evidence architecture and current EDC public logical architecture](figures/02-architecture.svg)

## 3. AI Mapper and the Embodied Tag model

vCAN (Volapük CANBUS) is an identity-aware communication protocol built on CAN 2.0B. Embodied Tag is a unified, readable, governable semantic mapping model. It may associate UID, CID, name, physical quantity, unit, scale, original address, acquisition interval, time semantics, and source lineage, but does not alter the original protocol or turn different sources into evidence of equal standing.

After an expert submits an equipment communication protocol manual, AI Mapper parses candidate points and channel types, addresses, read functions, byte order, scales, units, intervals, and source permissions. A candidate file is not an official configuration. Read-only trial acquisition checks plausibility, equipment identity, semantics, acquisition states, and time source; ambiguity, error, or mismatch requires correction. Only after authorized human approval and creation of a version may an Embodied Tag and its stable physical channel mapping be registered. A new source requires separate evidence of its adapter specification, acquisition-state mapping, configuration version, provenance boundary, and deployment verification. If L1 admission requirements are not satisfied, the source may be retained or used separately at its original evidentiary standing. Translation does not increase data purity, erase lineage, or authorize filling unknown fields by AI inference.

![Figure 3. AI Mapper candidate mapping, approval, and evidence admission](figures/03-mapper.svg)

## 4. Golden Baselines: from expert annotation to continuous deviation monitoring

Tagger supports evidence replay and feature annotation. Point annotations denote events such as operation transitions or transient abnormalities. Interval annotations denote behavior such as startup, steady operation, standby, or process cycles. Experts review replayable evidence to confirm normal operating conditions, events, and behavior characteristics, documenting applicable equipment, load, recipe, environment, operating regime, and exclusions. They establish behavior categories, stable identifiers, and versioned Golden Baselines. A baseline is not one fixed curve for every operating condition; incompatible regimes require separate classification or abstention.

Comparison may cover amplitude, slope, duration, event sequence, cycle length, and multivariate relationships. Deterministic programs monitor continuously under a specified baseline version, comparison rules, parameters, and applicability conditions, without requiring an LLM to process individual L1 records. Missing observations or unacceptable acquisition states must be flagged as insufficient for comparison rather than interpreted as anomalies. A baseline deviation is a signal for investigation, not a confirmed fault. For example, under fixed furnace loading and comparable process conditions, excessive full-load duration can trigger a deviation prompt before the process ends, asking an engineer to investigate overheating, operating errors, or other causes. This is a methodological illustration, not a measured case. Experts should confirm causes, actions, and verification results only when observation coverage and causal hypotheses are adequate.

L2 holds recalculable features, baselines, comparison results, and source intervals; L3 holds expert-reviewed judgment methods, applicability and invalidation conditions, and evidence links. Monitoring outcomes may trigger an EDC BOT to prepare investigation tasks, recommendations, and draft reports. Humans replay L1, check L2 versions and L3 knowledge, and act within their authority; subsequent physical evidence supports verification. The illustration shows the method, not measured data or an accepted accuracy result.

![Figure 4. Golden Baseline formation and behavior deviation handling](figures/04-baseline.svg)

![Figure 4b. Schematic: annotated event, steady interval, amplitude and duration deviation (not measured data)](figures/04b-baseline-profile.svg)

## 5. Governed MCP knowledge services and expert knowledge forging

EDC adopts the Model Context Protocol (MCP) as its main professional knowledge and tool/service interface, rather than relying on ungoverned Retrieval-Augmented Generation (RAG) document chunks as its primary knowledge architecture. MCP defines interactions between models and external services, not the correctness of knowledge; it is not mutually exclusive with RAG. Governed retrieval may be implemented within MCP services where needed, but does not waive source, version, applicability, review-state, or access-permission requirements.

Knowledge forging starts with original documents and expert experience. AI structures candidate knowledge as JSON, then data-contract validation checks format, versions, required fields, and source references. Qualified humans review factual content, reasoning, scope, and risk. Passing contract validation does not prove truth. Unapproved entries remain candidates or are returned for revision. Official knowledge carries a stable identifier, source references, version, reviewer and review time, conditions, and access rights, and is published to MCP only after approval. Knowledge is versioned, revocable, and revisable with historical records retained; obsolete information must not silently overwrite its original version. Physical judgments link to original evidence and L2 versions. Non-physical professional knowledge cites documents, experience records, and review rather than impersonating L1.

![Figure 5. Governed knowledge forging and release](figures/05-knowledge.svg)

## 6. Hermes Agent and Mattermost chat collaboration

Hermes is the current EDC agent architecture direction, replacing the earlier OpenClaw approach. Hermes organizes LLMs, MCP, tools, and workflows so role-specific EDC BOTs can query knowledge and data, plan analysis, execute permitted tools and deterministic programs, deliver outcomes, and record success, failure, timeout, or incomplete states. Hermes does not replace ASNS and is not responsible for physical sensing or high-speed deterministic control. LLM inference does not grant permissions or prove a tool actually succeeded.

Mattermost chat collaboration enables human experts, enterprise staff, and different role-specific BOTs to assign tasks, conduct professional dialogue, communicate cross-functional needs, deliver results, and follow up on problems within a workspace. Each BOT may have its own identity, role, distributed MCP knowledge services, and tool permissions. Cross-BOT delegation should preserve initiator, receiving role, parent and child tasks, necessary context, deliverables, and state. Permissions are bounded by the receiving BOT's effective scope; cross-service queries must not automatically expand access. Chat history and task records are auditable work records, not physical L1 evidence; AI-generated content remains a candidate until it meets the rules for formal L3 publication.

![Figure 6. Role-specific BOTs, distributed MCP, and chat collaboration](figures/06-collaboration.svg)

## 7. Cross-industry product positioning and expert rights

EDC is the tool with which experts create their digital counterparts. AI Power Doctor is the first professional role for EDC entering enterprises: it uses physical electrical evidence, L2 anomaly features, and professional knowledge to support monitoring, deviation alerts, verifiable diagnostic recommendations, and improvement tasks. It does not define the entire EDC product. As sensor types, professional knowledge and tool capabilities expand, different engineering and office roles can be designed, including process, equipment, quality, procurement, and knowledge management.

EDC is equally applicable to education, consulting, local culture, tourism, and other professional knowledge services. Non-industrial deployments require no physical sensors and need not manufacture an L1 layer; they can use source documents, expert experience, reviewed knowledge, tools, and human collaboration. Experts should control management, sharing, usage rights, and approval policies for their own knowledge. Roles should not have unrestricted access to another role's knowledge. Becoming an Embodied Digital Craftsman means preserving human professional methods, conditions, and traceable context, not allowing AI to impersonate an expert or claim all their wisdom under their name.

## 8. Engineering and safety responsibility boundaries

ASNS and EDC do not replace PLCs, SCADA, SIS, emergency stops, safety interlocks, or other high-speed deterministic control. AI does not directly participate in millisecond-scale high-speed closed loops; LLM inference, chat, and agent tasks do not directly grant physical-control authorization. Equipment control remains independent and constrained by site engineering, permissions, and safety systems. Unauthorized physical output must be refused. Even an authorized task cannot bypass independent control and safety interlocks. This document neither authorizes deployment nor execution of physical output. Physical-control capabilities without deployment verification must not be described as implemented and accepted.

Distinguish (1) L1 original acquisition evidence, (2) L2 recalculable results, (3) L3 reviewed knowledge, and (4) agent, chat, and tool work records. AI may recommend actions but not certify its own correctness, and may not directly transform text, tool responses, or chat into L1 or official L3. Responsibility for equipment, personnel, quality release, power-grid and other important operations remains with authorized people and verified deterministic systems.

![Figure 7. AI recommendations and independent safety-control responsibility boundary](figures/07-safety.svg)

## 9. Public verification requirements

The following preserves the ten original ASNS public verification conditions listed in the repository root README; section 12.4 of the v1.4 white paper groups corresponding requirements into eight items. This supplement modifies neither historical formulation and does not present A01–A10 as v1.4 requirements. Original and additional requirements must be evidenced for deployments claiming alignment, within the declared scope. Physical-evidence conditions in non-physical deployments may be explicitly identified as not applicable with justification, not marked as passed.

1. Stable UID for every equipment unit within the defined deployment scope.
2. Stable CID for every physical data channel under its UID.
3. UID and CID stored or deterministically recoverable with every L1 record.
4. Explicit timestamp semantics.
5. Acquisition state stored together with the observed value.
6. Traceable source type and configuration version.
7. No supported user path capable of overwriting historical L1 evidence.
8. Recalculable and versioned L2 outputs.
9. Human-reviewed L3 knowledge linked back to identifiable evidence.
10. AI conclusions linked to UID, CID, time range, data granularity, transformation version, and knowledge source.

**Additional Agentic AI verification requirements (A01–A10):**

| ID | Verification condition and minimum evidence |
|---|---|
| A01 | Agent identity and role permissions: inspect BOT identity, role and effective authorization; reject out-of-scope tasks. |
| A02 | Tool calls and execution-result traceability: retain task association, tool, call state and verifiable result; generated text is not proof of success. |
| A03 | MCP knowledge origin, version and approval state: inspect released knowledge, source, version, applicability, review and permissions. |
| A04 | Physical evidence references: locate actual sources by UID + CID, time range, granularity and L2 version; disclose insufficiency. |
| A05 | Golden Baseline version and comparison rules: recalculate from specified source intervals; check the baseline, operating regime, comparison rules and parameter version. |
| A06 | Human review and authorization records: identify reviewer, permissions, time, scope, decision and reason. |
| A07 | Cross-BOT task delegation and deliverable traceability: inspect parent and child tasks, delegating and receiving roles, deliverables, effective permissions and completion state. |
| A08 | Separation of candidate and official knowledge: unapproved content cannot be treated as official; verify release gates and rejection cases. |
| A09 | Unauthorized physical-control rejection: test an out-of-scope request in a safe test environment, verifying denial, no physical effect and recorded evidence. |
| A10 | Verifiable task failure, timeout and incomplete states: exercise tool error, no response and partial completion; never falsely report success. |

This document contains no deployment test evidence for A01–A10. All are additional requirements pending deployment verification, not claims of compliance. See [VERIFICATION.md](VERIFICATION.md) for test methods and acceptance evidence.

## 10. Conclusion, disclosure scope, and citation

ASNS addresses how AI can use replayable evidence to understand the physical world. Current EDC addresses how experts use evidence, knowledge, and agent tools to transform their judgment capabilities into collaborative, verifiable digital counterparts. EDC is the tool; Embodied Digital Craftsman is the outcome. New roles and industries should not compromise ASNS evidence quality or human experts' rights, nor mistake descriptions of capabilities for deployment acceptance evidence.

This document discloses architectural roles, governance workflows, boundaries, and verification requirements, not proprietary frames, firmware, source code, algorithms, security configurations, or customer data. It is not a complete product specification, performance warranty, safety-control design, or implementation permission. Citations should identify the author, title, version, actual publication date, and DOI: https://doi.org/10.5281/zenodo.25220126. This is an independent supplement to ASNS v1.4; do not cite it under the original DOI.

**References**

- CHUEH, P. (2026). *Before AI Enters the Physical World: How ASNS Turns Industrial Data into Replayable Time-Series Evidence* (Version 1.4). Embodied Worker Co., Ltd. https://doi.org/10.5281/zenodo.22064492
- ASNS historical Concept DOI: https://doi.org/10.5281/zenodo.21989553
- ASNS public repository: https://github.com/pohsuntw-lab/asns-public-definition
- CHUEH, P. (2026). *Data Purity: Industrial AI Must Take Data Lineage Seriously* (Version 2.2). https://github.com/pohsuntw-lab/asns-public-definition/tree/main/data-purity
- Embodied Worker: https://www.embodiedworker.com; EDC: https://edc.kangarootec.com.tw

© 2026 Embodied Worker Co., Ltd. All rights reserved. Public access permits reading, discussion, academic or technical citation, and a dated public record; it does not grant reproduction, adaptation, redistribution, implementation, sublicensing, or commercial exploitation rights except as allowed by applicable law or prior written authorization from the rights holder.
