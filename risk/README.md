# Risk

# Risk Register v1 – Team Hästarna

**Status:** Utkast, ska godkännas av gruppen · **Skala:** kursens Risk Scoring Rubric (likelihood × impact, 1–5)

| Prio | Risk | Threat | L | I | Score | Treatment | Owner (förslag) | Residual (preliminär) |
|---|---|---|---|---|---|---|---|---|
| 1 | [R-001](R-001.md) Patient ser annan patients labbsvar | T-002 | 4 | 4 | 16 High | EHR kontrollerar varje fråga, larm | Klinikchefen | 2 × 3 = 6 Moderate |
| 2 | [R-003](R-003.md) Övertagen portal, många patienters data | T-006 | 3 | 5 | 15 High | EHR kontrollerar token, larm och stopp | Klinikchefen | 2 × 4 = 8 Moderate |
| 3 | [R-002](R-002.md) Inloggning med stulet lösenord | T-001 | 4 | 3 | 12 High | MFA, meddelande, kortare inloggning | Klinikchefen | 2 × 3 = 6 Moderate |

## Varför den här ordningen?

- **R-001 först:** en patient har redan sett en annans journal, så vi har ett tecken på att skyddet kan brista.
- **R-003 tvåa:** värst konsekvens, men fler saker måste stämma. Skillnaden 16 mot 15 är liten och ska inte övertolkas. Bekräftas en svaghet i portalen blir R-003 etta (4 × 5 = 20, Critical).
- **R-002 trea:** lätt att genomföra, men drabbar en patient per lösenord.
- **Börja med kontrollen i EHR.** Den minskar både R-001 och R-003.

## Så hänger det ihop (PASTA)

| PASTA-steg | Var det finns hos oss |
|---|---|
| 1. Business objectives | Skydda patienternas hälsodata och hålla portalen igång |
| 2–3. Scope och decomposition | Asset Diagram, Flow 1 och Flow 2 |
| 4. Threat analysis | T-001, T-002, T-006 |
| 5. Weakness analysis | "Weakness" i varje risk |
| 6. Attack modelling | Förutsättningarna (P1–P5) i varje threat |
| 7. Risk and impact | Det här registret |
