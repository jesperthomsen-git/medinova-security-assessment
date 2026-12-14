# Aktivitet 1 – Från jobbannons till ansvar

**Vald annons:** Job 1 – Fujitsu Information Security Officer, sida 1–2 i *Workshop 1 – Job postings.pdf*.

## Markeringar i annonsen

| Typ | Formulering i annonsen | Vad det betyder |
|---|---|---|
| Responsibility (arbetsuppgift) | “Coordinate internal and external security audits” (s. 1) | Samordna säkerhetsrevisioner och följa upp att bristerna som hittas åtgärdas. |
| Skill (kompetens) | “Good knowledge of information security frameworks” (s. 2) | Kunna använda ramverk som ISO/IEC 27001 för att strukturera informationssäkerhetsarbetet. |
| Recurring term (återkommande begrepp) | “Risk management” (s. 1–2) | Riskhantering nämns både som en arbetsuppgift och som en kompetens. Det återkommer även i Job 3 på sida 7. |

## HR to Human – två exempel

### 1. Göra säkerhetsstrategin konkret

**Annonsen:** “Translate regional and global information security strategy into practical local implementation.”

**Med egna ord:** När huvudkontoret inför ett nytt säkerhetskrav tar personen reda på vad det innebär för den svenska verksamheten, vem som behöver göra vad och hur man följer upp att det är gjort.

### 2. Samordna säkerhetsrevisioner

**Annonsen:** “Coordinate internal and external security audits, ensuring effective remediation of identified findings.”

**Med egna ord:** Inför en granskning samlar personen in underlag och bokar in rätt kollegor. Efteråt följer personen upp vem som ska åtgärda varje brist och ber om underlag som visar att den är åtgärdad.

## Ett oväntat ansvar

Jag trodde att rollen skulle vara mest teknisk. Det som förvånade mig var att personen också ska rapportera risker till ledningen och ge råd inför beslut.

## Role & Responsibility Matrix

Rollfördelningen är ett förslag för MediNova. Beslutsmandaten behöver bekräftas.

| Situation | Lead och motivering | Support och motivering | Evidence (underlag) | Decision owner (beslutsägare) |
|---|---|---|---|---|
| Misstänkt inloggning | **SOC-analytiker** leder utredningen eftersom första frågan är om kontot kan vara kapat. | **IT-drift** har tillgång till loggar och kan genomföra en spärr. | Inloggningstid, IP-adress, enhet, MFA-resultat och vad kontot gjorde efter inloggningen. | Den som enligt incidentrutinen har mandat att besluta om kontot ska spärras. |
| En myndighet frågar om åtkomstrisker | **GRC-specialist** samordnar svaret eftersom MediNova behöver visa vilka rutiner som finns och hur de följs. | **Informationssäkerhetsansvarig** bedömer risken och vad eventuella brister innebär för verksamheten. | Behörighetslistor, åtkomstrutiner och resultat från den senaste behörighetsgranskningen. | Den som har mandat att godkänna MediNovas svar till myndigheten. |
| Leverantören kan inte visa återställningstester | **Informationssäkerhetsansvarig** leder bedömningen eftersom MediNova behöver förstå hur vården påverkas om systemen inte går att återställa. | **IT-drift** bedömer vad som faktiskt har testats. **GRC** kontrollerar vad avtalet kräver av leverantören. | Testprotokoll, vilka system som omfattades, resultat och hur lång tid återställningen tog. | MediNovas riskägare bedömer om risken kan accepteras eller behöver åtgärdas. |

## Individuell exit ticket

**Exempel att anpassa:** Vid en misstänkt inloggning leder SOC-analytikern den tekniska utredningen. IT-drift hjälper till att ta fram loggar och kan spärra kontot. Den som har mandat enligt incidentrutinen beslutar om spärren. För att fatta beslut behöver vi bland annat se om MFA godkändes och vad kontot gjorde efter inloggningen.