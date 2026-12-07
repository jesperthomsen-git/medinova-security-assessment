# Assumptions, Evidence & Unknowns Log

*Mall för ett spårbart och evidensbaserat säkerhetsarbete i MediNova-fallet*

> **Syfte:** Mallen hjälper teamet att hålla isär vad ni vet, vad ni antar och vad ni ännu behöver ta reda på. Den ska uppdateras genom hela kursen och användas som underlag för analys, beslut och rekommendationer.

| Metadata | Värde | Metadata | Värde |
| :--- | :--- | :--- | :--- |
| **Team** | | **Week / sprint** | |
| **Date** | | **Case owner** | |
| **Review status** | Draft / Reviewed / Closed | **Reviewed by** | |

---

## Arbetsprincip

* **Evidence:** Något som kan granskas: klientunderlag, diagram, logg, intervjuanteckning, skärmbild, systemdokumentation eller annan namngiven källa.
* **Assumption:** En tillfällig tolkning som behövs för att arbetet ska kunna gå vidare, men som ännu inte är verifierad.
* **Unknown:** En informationslucka som kan påverka analysen, riskbedömningen eller beslutet och därför behöver hanteras öppet.

### Grundregler
* Skriv en post när ett antagande eller en informationslucka kan påverka ett senare resultat.
* Ange källan så precist att en annan person kan hitta och granska den.
* Blanda inte observation och tolkning. Dokumentera dem separat.
* Ange säkerhetsgrad och förklara vad som skulle kunna ändra bedömningen.
* Koppla poster till relevanta tillgångar, dataflöden, risker, beslut eller åtgärder med ID.
* Stäng inte en post genom att radera den. Uppdatera status och dokumentera vad som verifierade eller avfärdade den.

> **Viktig gräns:** Evidence stödjer en tolkning, men innebär inte automatiskt att teamet har tillräckligt underlag eller mandat för ett beslut eller en åtgärd.

---

## 1. Masterlogg

Använd masterloggen som teamets gemensamma index. Varje post ska ha ett unikt ID: `E-001`, `A-001` eller `U-001`. Samlad vy för uppföljning och prioritering.

| ID | Typ | Påstående / fråga | Källa eller grund | Koppling | Säkerhet | Påverkan om fel / obesvarad | Ägare | Nästa steg | Status / datum |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| *A-001* | *Assumption* | *MFA används för alla administrativa konton.* | *Klientbriefen nämner Microsoft 365 men inte MFA.* | *A06 / IAM* | *Låg* | *Komprometterade konton kan underskattas.* | *Namn* | *Fråga klienten och kontrollera konfiguration.* | *Open · ÅÅÅÅ-MM-DD* |
| | | | | | | | | | |
| | | | | | | | | | |
| | | | | | | | | | |
| | | | | | | | | | |
| | | | | | | | | | |

*\*Första raden är ett exempel och kan tas bort.*

> **Prioritera:** Hantera först poster med hög möjlig påverkan och låg säkerhetsgrad. De utgör ofta de största analysriskerna.

---

## 2. Evidence

Registrera material som faktiskt stödjer en observation. Bedöm källans tillförlitlighet och bevarandet av spårbarhet.

| Evidence ID | Observation | Källa / plats | Insamlad av / datum | Tillförlitlighet | Relaterade ID | Kommentar |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| E-001 | Klientbriefen anger outsourcad IT-drift. | MediNova card, avsnitt 1 | Team Hästarna · 2026-12-07 | Medel | A02, U-003 | Behöver kompletteras med ansvarsfördelning. |
| E-002 | Patientportal · elektroniska patientjournaler | MediNova | Ludvig · 2026-12-07 | Hög | A-002 | Verifierades av klienten |
| | | | | | | |
| | | | | | | |

*\*Första raden är ett exempel och kan tas bort.*

---

## 3. Assumptions

Dokumentera den tolkning teamet använder tills bättre information finns. Antagandet ska kunna verifieras, avfärdas eller revideras.

| Assumption ID | Antagande | Grund / relaterad evidens | Säkerhet | Konsekvens om fel | Verifieringsmetod | Ägare / status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| A-001 | IT-leverantören administrerar Entra ID. | E-001 och klientbrief | Låg | Fel ansvarig kontaktas vid incident. | Klientfråga och avtal/RACI. | Team Hästarna · Open |
| A-002 | MediNovas alla tjänster är kritiska | Patientportal/E-002 | Hög | Om fel kontaktas IT-leverantör | Avtal | Team Hästarna · Open |
| | | | | | | |
| | | | | | | |

*\*Första raden är ett exempel och kan tas bort.*

---

## 4. Unknowns-logg

Formulera informationsluckan som en konkret fråga. Beskriv varför svaret behövs och hur teamet tänker få fram det.

| Unknown ID | Fråga / informationslucka | Varför svaret behövs | Prioritet | Informationsägare / källa | Deadline | Utfall / relaterad evidens |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| U-001 | Är MFA obligatorisk för administratörer? | Påverkar hotanalys och incidentbedömning. | Hög | MediNova / IT-leverantör | 2026-12-07 | Open |
| U-002 | Vem och hur ingriper vid avbrott? | Kritisk information vid larm | Hög | MediNova/IT-leverantör | 2026-12-07 | Open |
| | | | | | | |
| | | | | | | |
| | | | | | | |

*\*Första raden är ett exempel och kan tas bort.*

---

## 5. Veckovis review

- [ ] Vilka nya evidensposter har tillkommit och vilka tidigare slutsatser påverkas?
- [ ] Vilka antaganden har verifierats, avfärdats eller behöver revideras?
- [ ] Vilka unknowns blockerar analys eller beslut?
- [ ] Vilken post har högst kombination av påverkan och osäkerhet?
- [ ] Vilka risker, beslut eller åtgärder behöver uppdateras i det levande dokumentet?
- [ ] Kan en utomstående följa kedjan från källa till slutsats?

### Statusvärden

| Open | In progress | Verified | Rejected | Closed |
| :--- | :--- | :--- | :--- | :--- |
| Obehandlad | Aktiv kontroll | Bekräftad | Avfärdad | Hanterad och spårad |

### Säkerhetsgrad
* **Hög:** Direkt och verifierbar källa.
* **Medel:** Rimligt stöd men viss osäkerhet.
* **Låg:** Indirekt stöd eller väsentliga luckor.

> **Definition of Done:** En post får stängas först när utfallet är dokumenterat, relaterade artefakter har uppdaterats och källa eller beslut kan följas i efterhand.