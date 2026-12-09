# Underlag för systemdiagram – MediNova

Källa: Mötessammanfattning MediNova 2026-12-09 och gruppens A/E/U-logg.

## Rutor

| Ruta | Inom eller utanför MediNova |
|---|---|
| Patient | Utanför |
| Patientportal | Inom |
| Journalsystem | Inom (okänt var det lagras, se U-005) |
| Labb och diagnosutrustning | Inom |
| Betalsystem | Utanför (extern betaltjänst) |
| Microsoft 365 | Utanför (molntjänst) |
| IT-leverantör | Utanför |
| 1177, primärvården och Försäkringskassan | Utanför |

## Pilar (dataflöden)

| Nr | Från | Till | Vad flödar |
|---|---|---|---|
| 1 | Patient | Patientportal | Inloggning, bokning, remissförfrågan, chatt |
| 2 | Patientportal | Journalsystem | Patienten ser sin journal |
| 3 | Labb och diagnosutrustning | Journalsystem | Provsvar |
| 4 | Patientportal | Betalsystem | Betalning för besök |
| 5 | Journalsystem | 1177, primärvården och Försäkringskassan | Remisser, sjukintyg, journaluppgifter |
| 6 | Personal | Microsoft 365 | Mejl, samarbete, dokument |
| 7 | IT-leverantör | Alla system | Drift och fjärråtkomst (se A-001) |

## Trust boundaries (förslag)

- Mellan **patienten** och **patientportalen** (internet)
- Mellan **MediNova** och **IT-leverantören**
- Mellan **MediNova** och **betaltjänsten**
- Mellan **MediNova** och **1177, primärvården och Försäkringskassan**

## Okänt att markera i diagrammet

- Var journalen lagras (U-005)
- Hur patienten loggar in i portalen
- Hur labbutrustningen är kopplad till nätet