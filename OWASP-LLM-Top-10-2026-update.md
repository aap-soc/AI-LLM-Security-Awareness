# OWASP LLM Top 10: 2026 edition update

This update moves the AI/LLM Security Awareness project from the OWASP Top 10 for LLM Applications **2025** edition to the **2026** edition (v2026, published 4 August 2026). 
The four entries previously documented are renumbered and re-checked against the 2026 text below. Page references are to the official PDF.

> Source: OWASP GenAI Security Project, *OWASP Top 10 for LLM Applications 2026*, licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
> Summaries below are my own paraphrase; changes from the original are noted. This file is shared under the same licence.

## What changed for the entries I cover

|           Entry                 | 2025 ID    |   2026 ID      |                                              Change in 2026                                                                              |
| --------------------------------|------------|----------------|------------------------------------------------------------------------------------------------------------------------------------------|
| Prompt Injection                | LLM01:2025 | **LLM01:2026** | Still #1. Scope now includes retrieved content, tool output, image, audio and video, intermediate reasoning and persistent memory (p.10).|
| Sensitive Information Disclosure| LLM02:2025 | **LLM02:2026** | Still #2. Disclosure surfaces now include tool-call arguments, reasoning traces, retrieved chunks, logs, telemetry and embeddings (p.18).|
| Excessive Agency                | LLM06:2025 | **LLM03:2026** | Climbed from 6th to 3rd, which the project leads call the most consequential move on the list (p.7).                                     |
| Misinformation                  | LLM09:2025 | **LLM07:2026** | Moved up from 9th to 7th (p.6). Hallucinated-package registration is now covered under LLM04 Supply Chain, not here (p.43).              |

## Full 2026 list (rank movement from 2025)

| 2026  |                       Risk                                   | 2025 rank |
|-------|--------------------------------------------------------------|-----------|
| LLM01 | Prompt Injection                                             |     1     |
| LLM02 | Sensitive Information Disclosure                             |     2     |
| LLM03 | Excessive Agency                                             |     6     |
| LLM04 | Supply Chain                                                 |     3     |
| LLM05 | Data and Model Poisoning                                     |     4     |
| LLM06 | Unbounded Consumption                                        |     10    |
| LLM07 | Misinformation                                               |     9     |
| LLM08 | Hidden Context Exposure (renamed from System Prompt Leakage) |     7     |
| LLM09 | Vector and Embedding Weaknesses                              |     8     |
| LLM10 | Improper Output Handling                                     |     5     |

Source: rank migration chart, p.6.

## Entry notes

### LLM01:2026 Prompt Injection
Input to the model, whether typed by a user or arriving through retrieved content, tool output, media or memory, changes the model's behaviour in ways the developer did not intend. The model makes no architectural distinction between instructions and data (p.10).

- **ATLAS tactics (OWASP Appendix A, p.68-69):** primary: Initial Access (AML.TA0004), Execution (AML.TA0005), Persistence (AML.TA0006), Defense Evasion (AML.TA0007), Exfiltration (AML.TA0010). Supporting: AI Attack Staging (AML.TA0001), Impact (AML.TA0011), Privilege Escalation (AML.TA0012).
- **SOC angle (my analyst notes, not OWASP text):** alert on agent-initiated API calls with no matching user action, and on outbound data transfers originating from agent activity.

### LLM02:2026 Sensitive Information Disclosure
Confidential or regulated data leaves through a channel nobody authorised. The channel is not only the final answer: tool-call arguments, reasoning traces, retrieved chunks, logs and embeddings all count (p.18).

- **ATLAS tactics (p.69-70):** primary: Exfiltration (AML.TA0010). Supporting: Credential Access (AML.TA0013), AI Model Access (AML.TA0000), Defense Evasion (AML.TA0007).
- **SOC angle (my notes):** DLP and regex detections on model output for PII and credential patterns; watch for high-volume, similar queries from one user.

### LLM03:2026 Excessive Agency
An LLM-based system takes damaging actions in response to unexpected, ambiguous or manipulated output. The root cause is excessive functionality, permissions or autonomy (p.23). Mitigation starts with minimising the tools the agent can call (p.24).

- **ATLAS tactics (p.70):** primary: Execution (AML.TA0005), Impact (AML.TA0011). Supporting: Exfiltration (AML.TA0010), Privilege Escalation (AML.TA0012).
- **SOC angle (my notes):** audit downstream logs for bulk or irreversible operations (mass deletes, bulk sends) with no corresponding user action.

### LLM07:2026 Misinformation
Incorrect, unsupported or misleading output is credible enough to drive a human decision, an automated workflow or an agent action (p.43). Listed mitigations include grounding claims before action, claim-check-act patterns, validating tool calls and runtime verification for high-impact actions (p.44).

- **ATLAS tactics (p.72):** primary: Impact (AML.TA0011). Supporting: Resource Development (AML.TA0003), Initial Access (AML.TA0004), AI Attack Staging (AML.TA0001).
- **SOC angle (my notes):** log claims, evidence and outcomes for AI-driven decisions; require independent verification for security-sensitive outputs.

## A note on ATLAS identifiers

OWASP's Appendix A maps each risk to ATLAS **tactics** (`AML.TA…`, content v2026.06). The technique IDs documented earlier in this project (`AML.T0051`, `AML.T0052`, `AML.T0015`, `AML.T0011`) are a different identifier set. Check each against the current ATLAS matrix at atlas.mitre.org before relying on it, as IDs and names can change between releases.
