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
| E-001 | Klientbriefen anger outsourcad IT-drift. | MediNova card, avsnitt 1 | Edvin · 2026-12-07 | Medel | A-001 | Behöver kompletteras med ansvarsfördelning. |
| E-002 | Patientportal · elektroniska patientjournaler | MediNova | Ludvig · 2026-12-07 | Hög | A-002 | Verifierades av klienten |
| E-003 | Medinova behöver diagnostikutrustning för att genomföra undersökningar. | MediNova, Workshop 1 9/12 | Jesper 2026-12-09 | Medel | A-003 | Behöver klargöras vilka undersökningar som kan fortsätta utan nätverksanslutning. |
| E-004 | MediNova behöver anslutningar till betalsystemet och Försäkringskassan för administrativa flöden. | MediNova, Workshop 1 9/12 | Edvin 2026-12-09 | Medel | A-004 | Behöver klargöras vilka arbetsuppgifter som påverkas om respektive anslutning bryts. |
| E-005 | Vårdpersonalen behöver journalsystemet för att kunna läsa medicinska uppgifter, exempelvis om patienters allergier. | MediNova, Workshop 1 9/12 | Edvin 2026-12-09 | Medel | E-002/A-005 | Om allergiuppgifter saknas kan personalen fatta fel vårdbeslut. I ett allvarligt fall kan följden bli livshotande. |
| E-006 | Patientportalen används för bokning och för att patienter ska kunna kontakta mottagningen och få hjälp. | MediNova, Workshop 1 9/12 | Edvin 2026-12-09 | Medel | E-002/A-005/A-006 | Ett avbrott kan försvåra kontakten med mottagningen och försena medicinska bedömningar. |
| E-007 | Enligt diskussionen på Zoom kan ett avbrott i bokningssystemet hindra patienter från att boka tider. | MediNova, Workshop 1 9/12 | Edvin 2026-12-09 | Medel | E-006/A-006 | Behöver klargöras om mottagningen kan ta emot och hantera bokningar manuellt under ett avbrott. |
| | | | | | | |

*\*Första raden är ett exempel och kan tas bort.*

---

## 3. Assumptions

Dokumentera den tolkning teamet använder tills bättre information finns. Antagandet ska kunna verifieras, avfärdas eller revideras.

| Assumption ID | Antagande | Grund / relaterad evidens | Säkerhet | Konsekvens om fel | Verifieringsmetod | Ägare / status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| A-001 | IT-leverantören administrerar Entra ID. | E-001 och klientbrief | Låg | Fel ansvarig kontaktas vid incident. | Klientfråga och avtal/RACI. | Team Hästarna · Granskad |
| A-002 | MediNovas alla tjänster är kritiska | Patientportal/E-002 | Hög | Om fel kontaktas IT-leverantör | Avtal | Team Hästarna · Pågår |
| A-003 | Utan diagnostik kan inte MediNova utföra sitt arbete | E-003 | Medel | Feldiagnostik kan försvåra arbetet | Loggningar av diagnostik | Team Hästarna / Granskad |
| A-004 | Utan ett betalsystem kan inte MediNova ta emot betalningar | E-003/E-004 | Hög | Vid fel kontaktas IT-leverantör | Betalningar går igenom utan avbrott | Team Hästarna / Pågår |
| A-005 | Vårdpersonalen ska kunna läsa den medicinska journalen | E-003/E-005 | Medel | Personalen behöver fråga klienten vid fel och information samlas in långsammare | Både personal och klient ska kunna läsa sin journal | Team Hästarna / Granskad |
| A-006 | Det ska finnas en typ av portal för klienter ska kunna komma åt att boka sina tider | E-004/E-005/E-006/E-007 | Medel | Tider kan inte bokas lätt av klienten och måste ringa in för att boka tid | Kan klienten och kliniken logga in på portalen? | Team Hästarna / Granskad |
| | | | | | | Team Hästarna |

*\*Första raden är ett exempel och kan tas bort.*

---

## 4. Unknowns-logg

Formulera informationsluckan som en konkret fråga. Beskriv varför svaret behövs och hur teamet tänker få fram det.

| Unknown ID | Fråga / informationslucka | Varför svaret behövs | Prioritet | Informationsägare / källa | Deadline | Utfall / relaterad evidens |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| U-001 | Är MFA obligatorisk för administratörer? | Påverkar hotanalys och incidentbedömning. | Hög | MediNova / IT-leverantör | 2026-12-07 | Öppen |
| U-002 | Vem och hur ingriper vid avbrott? | Kritisk information vid larm | Hög | MediNova/IT-leverantör | 2026-12-07 | E-003 / Granskad |
| U-003 | Om betalsystemet påverkas av ett avbrott. Hur väljer kliniken att ta emot betalningar? | Kan inte kliniken ta emot betalningar så kan inga tider bokas och klienter missar att få hjälp | Hög | MediNova/Workshop 1 | 2026-12-11 | Öppen |
| U-004 | Ingen kund kommer åt att boka tider. Hur ska klienter kunna boka? | Utan en backup-plan för att ta emot bokningar missar kliniken viktiga kunder | Hög | MediNova/Workshop 1 | 2026-12-11 | Öppen |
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