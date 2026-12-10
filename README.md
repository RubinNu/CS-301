# CS301 delivery — University AI-integrated data platform

English artefacts produced from `original/a1.pdf` (EPA-IS-1 security risk assessment) and `original/a2.xlsx` (US-1.1 asset register). Asset identifiers, scores and treatments are the ones in those two files. Weaknesses are assumptions to verify at the Week 4 review. Nothing here is a result from scanning or a penetration test.

Epic owner in the source assessment: Yamac.

## EPA-IS-1 — Assess security risks and threats

| File | What it is |
| --- | --- |
| `A1-1_Risk_Concept_Map.docx` | Chain from actor to impact for R-01 to R-10, with the worked drawing for R-02. |
| `A1-1_cm_R2.png` | Concept-map figure for R-02 (grade alteration, Critical, score 15). |
| `A1-2_Asset_Register.xlsx` | The supplied US-1.1 workbook (six main assets, nineteen supporting assets), copied unchanged from `a2.xlsx`. |
| `A1-3_Risk_Register.xlsx` | R-01 to R-10 with likelihood, impact, score, priority, rationale and initial treatment. |
| `A1-3_risk_heat_map.png` | 5×5 heat map of those scores. |
| `A1-4_Threat_Model.docx` | Actors, entry points, trust boundaries TB-1 to TB-6, and attack paths AP-01 to AP-07. |
| `A1-4_cm_R1.png` | Attack-path figure for R-01 (prompt injection, Critical, score 20). |
| `A1-4_cm_R3.png` | Attack-path figure for R-03 (ransomware, Critical, score 15). |

## EPA-IS-2 — Design response to the priority risks

| File | What it is |
| --- | --- |
| `A2-1_Secure_API_Authentication.docx` | Per-user tokens, mutual TLS, short-lived vault tokens and caller binding. Responds to R-01 and R-04. |
| `A2-2_Trust_Architecture.docx` | Zones and the rule that trust follows the data flow, including why MCP does not inherit the trusted network. |
| `A2-2_trust_architecture.png` | Diagram of TB-1 to TB-6. |
| `A2-3_Control_Matrix.xlsx` | Controls C-01 to C-21, each tied to a risk, an attack path, assets and an owner role. |
| `A2-4_Secure_Metadata_Transfer.docx` | Proposed allow-list and response filtering so that only metadata crosses the gateway (assumption A1). |

## EPA-IS-3

No source for the logging and investigation epic was in `a1.pdf` or `a2.xlsx`. The folder is reserved. R-07 and control C-18 record the constraint that audit logs must be append-only, which is the hand-off into that epic.

## Priority order

Critical: R-01 (20), R-02 (15), R-03 (15). High: R-04 (12), R-05 (12), R-06 (10). Medium: R-07, R-08, R-09, R-10. No risk is in the Low band. R-10 is accepted, with disk encryption still to be verified.

## Sprint 2 review evidence

| Artefact | Story and task | Jira task owner |
|---|---|---|
| [A2-1_Secure_API_Authentication.docx](EPA-IS-2/A2-1_Secure_API_Authentication.docx) | SCRUM-6 / SCRUM-9 | Abdessamad Khairate |
| [A2-4_Secure_Metadata_Transfer.docx](EPA-IS-2/A2-4_Secure_Metadata_Transfer.docx) | SCRUM-7 / SCRUM-10 | Yamaç |
| [A2-2_Trust_Architecture.docx](EPA-IS-2/A2-2_Trust_Architecture.docx) | SCRUM-8 / SCRUM-11 | Selin Ekinci |
| [A2-2_trust_architecture.png](EPA-IS-2/A2-2_trust_architecture.png) | SCRUM-8 / SCRUM-11 | Selin Ekinci |
| [A2-3_Control_Matrix.xlsx](EPA-IS-2/A2-3_Control_Matrix.xlsx) | SCRUM-8 / SCRUM-12 | Rubin-Mehmet |

Workbook owners are proposed operational roles. Test methods and expected outcomes are design evidence. Execution and team review are pending.
