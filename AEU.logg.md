# A/E/U logg  

## 2. Evidence

Registrera material som faktiskt stödjer en observation. Bedöm källans tillförlitlighet och bevarandet av spårbarhet.

| Evidence ID | Observation | Källa / plats | Insamlad av / datum | Tillförlitlighet | Relaterade ID | Kommentar |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| E-001 | Klientbriefen anger outsourcad IT-drift. | MediNova card, avsnitt 1 | Edvin · 2026-12-07 | Medel | A02, U-003 | Behöver kompletteras med ansvarsfördelning. |
| E-002 | Patientportal · elektroniska patientjournaler | MediNova | Ludvig · 2026-12-07 | Hög | A-002 | Verifierades av klienten |
| | | | | | | |
| | | | | | | |

*\*Första raden är ett exempel och kan tas bort.*

## 3. Assumptions

Dokumentera den tolkning teamet använder tills bättre information finns. Antagandet ska kunna verifieras, avfärdas eller revideras.

| Assumption ID | Antagande | Grund / relaterad evidens | Säkerhet | Konsekvens om fel | Verifieringsmetod | Ägare / status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| A-001 | IT-leverantören administrerar Entra ID. | E-001 och klientbrief | Låg | Fel ansvarig kontaktas vid incident. | Klientfråga och avtal/RACI. | Team Hästarna · Open |
| A-002 | MediNovas alla tjänster är kritiska | Patientportal/E-002 | Hög | Om fel kontaktas IT-leverantör | Avtal | Team Hästarna · Open |
| | | | | | | |
| | | | | | | |  

## 4. Unknowns-logg

Formulera informationsluckan som en konkret fråga. Beskriv varför svaret behövs och hur teamet tänker få fram det.

| Unknown ID | Fråga / informationslucka | Varför svaret behövs | Prioritet | Informationsägare / källa | Deadline | Utfall / relaterad evidens |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| U-001 | Är MFA obligatorisk för administratörer? | Påverkar hotanalys och incidentbedömning. | Hög | MediNova / IT-leverantör | 2026-12-07 | Open |
| U-002 | Vem och hur ingriper vid avbrott? | Kritisk information vid larm | Hög | MediNova/IT-leverantör | 2026-12-07 | Open |  