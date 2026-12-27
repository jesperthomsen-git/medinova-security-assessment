# Regulatory Reconnaissance – preliminary applicability

**Status:** Utkast, ska godkännas av gruppen. Detta är en preliminär bedömning, inte juridisk rådgivning.
**Antagande:** GDPR och NIS2 är valda av oss, eftersom vi inte har bekräftat vilka instrument gruppen tilldelats (A-016).
**MediNova-fakta** kommer från MediNova Fact Sheet. Källorna lästes 2026-12-27.

| Instrument | Preliminary status |
|---|---|
| GDPR | **Likely relevant** |
| NIS2 / cybersäkerhetslagen | **Potentially / conditionally relevant** |

## 1. GDPR

| Fråga | Svar |
|---|---|
| **Instrument** | Dataskyddsförordningen, Regulation (EU) 2016/679 |
| **Type** | EU Regulation. Gäller direkt i Sverige. Kompletteras för vården av bland annat patientdatalagen (2008:355). |
| **Purpose** | Skyddar människor när deras personuppgifter behandlas. |
| **Scope conditions** | Personuppgifter behandlas helt eller delvis automatiserat (art. 2.1), inom verksamheten på ett etableringsställe i EU (art. 3.1). Hälsouppgifter har extra skydd (art. 9). |
| **Known MediNova facts** | Svenskt vårdföretag med klinik i Sverige. Hanterar patientnamn, identitetsuppgifter, journaler och labbsvar i digitala system. |
| **Missing information** | Vem är personuppgiftsansvarig och vem är biträde när leverantörer sköter system? (U-023) Sker behandlingen i stor omfattning, så att konsekvensbedömning (art. 35) och dataskyddsombud (art. 37) krävs? (U-024) Finns en rutin för incidenter? (U-015) |
| **Preliminary status** | **Likely relevant.** Båda scope-villkoren stöds av fakta. Vilka skyldigheter som gäller i detalj är inte fastställt. |
| **Official source** | [GDPR på EUR-Lex](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX%3A02016R0679-20160504), [IMY: frågor och svar för vårdgivare](https://www.imy.se/verksamhet/dataskydd/dataskydd-pa-olika-omraden/vard/fragor-och-svar-om-personuppgifter-i-halso--och-sjukvarden--for-vardgivare/) |
| **Next step** | Kartlägg ansvarig och biträden för portal, EHR och Entra ID. Bedöm om händelsen 16/12 (E-020, E-021) är en incident som ska anmälas till IMY. Fristen är som huvudregel 72 timmar från att MediNova fick kännedom (art. 33). |

**Quality test**
- *Vilket villkor stödjer slutsatsen?* Art. 2.1 och 3.1.
- *Vilken MediNova-fakta?* Digitala patientjournaler och en klinik i Sverige.
- *Vad saknas?* Ansvarsfördelningen med leverantörerna.

## 2. NIS2 / cybersäkerhetslagen

| Fråga | Svar |
|---|---|
| **Instrument** | NIS2, Directive (EU) 2022/2555. I Sverige cybersäkerhetslagen (2025:1506), i kraft sedan 15 januari 2026. |
| **Type** | EU Directive med nationell lag. Det är den svenska lagen som MediNova prövas mot. |
| **Purpose** | Hög cybersäkerhet i verksamheter som är viktiga för samhället. |
| **Scope conditions** | Tre villkor i 1 kap. 4 §: verksamheten finns i bilaga 1 eller 2 till NIS2, är etablerad i Sverige och är minst ett medelstort företag. Mindre företag kan omfattas ändå, till exempel om en störning kan ha betydande påverkan på liv och hälsa (1 kap. 5 §). |
| **Known MediNova facts** | Driver specialistklinik i Sverige. Cirka 60 anställda. Omsättning och balansomslutning är okända. |
| **Missing information** | Hur många är de anställda när storleken räknas enligt EU:s definition, där deltid räknas som del av heltid? Ingår MediNova i en koncern? (U-022) Har MediNova själv bedömt om de omfattas och anmält sig? (U-025) |
| **Preliminary status** | **Potentially / conditionally relevant.** Hälso- och sjukvård är en sektor i bilaga 1, och cirka 60 anställda ligger över gränsen på 50. Men "cirka 60" är inte en fastställd storlek, så vi säger inte att lagen gäller. |
| **Official source** | [Cybersäkerhetslagen](https://data.riksdagen.se/dokument/sfs-2025-1506.html), [cybersäkerhetsförordningen](https://data.riksdagen.se/dokument/sfs-2025-1507.html) (7 §, IVO är tillsynsmyndighet för vårdgivare), [NCSC: omfattas verksamheten?](https://www.ncsc.se/sv/radgivning-och-stod/cybersakerhetslagen-nis2/omfattas-verksamheten-av-cybersakerhetslagen), [NIS2 på EUR-Lex](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX%3A32022L2555) (bilaga 1, hälso- och sjukvård), [EU:s storleksdefinition 2003/361/EG](https://eur-lex.europa.eu/eli/reco/2003/361/oj), [MCF om 50-gränsen](https://www.mcf.se/contentassets/454a6128837946fe9e4d735e56964b84/konsekvensutredning-mcffs-2026-11.pdf) |
| **Next step** | Be MediNova om antal årsarbetskrafter och ägarförhållanden. Gör sedan NCSC:s bedömning. Om lagen gäller ska MediNova anmäla sig så snart det kan ske (2 kap. 2 §). |

**Quality test**
- *Vilket villkor stödjer slutsatsen?* Sektor, etablering och storlek i 1 kap. 4 §.
- *Vilken MediNova-fakta?* Klinik i Sverige med cirka 60 anställda.
- *Vad saknas?* Fastställd storlek och ägarförhållanden.

