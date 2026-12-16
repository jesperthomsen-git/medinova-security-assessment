# Threat Analysis v1 – STRIDE

**Scope:** Flow 1 (Patient login) och Flow 2 (Patient views laboratory results). Se `diagrams/data-flows/`.
**Källor:** Gruppens systemdiagram (System Context), Data flows.pdf, STRIDE.pdf, Threat record template.pdf, MediNova Asset Diagram (A-ID och F-nummer inom parentes), gruppens A/E/U-logg.
**Komponentnamn** följer gruppens systemdiagram. Trust boundary *"MediNova – preliminär Trust Boundary"* kallas nedan **TB MediNova**.
**Status:** Utkast inför workshop 16/12. Allt markerat *assumption* eller *unknown* är inte verifierat.

## Översikt

| ID | STRIDE | Flow | Kort beskrivning | Prioriterad |
|---|---|---|---|---|
| T-001 | Spoofing | Flow 1 | Angripare loggar in med stulet patientlösenord | Topp 3 |
| T-002 | Elevation of Privilege (+ Information Disclosure) | Flow 2 | Patient ändrar patient-ID och ser annans labbsvar (IDOR) | Topp 3 |
| T-003 | Tampering | Flow 2 | Labbsvar ändras obehörigt | |
| T-004 | Repudiation | Flow 2 | Åtkomst till labbsvar kan inte bevisas | |
| T-005 | Denial of Service | Flow 1 | Identity provider otillgänglig, ingen kan logga in | |
| T-006 | Elevation of Privilege | Flow 2 | Komprometterad portal hämtar valfri patients data | Topp 3 |
| T-007 | Information Disclosure | Flow 2 | Labbsvar avlyssnas på vägen till patienten | |

---

## T-001 – Inloggning med stulet patientlösenord

| Fält | Innehåll |
|---|---|
| Komponent / flow | Patient → Internet → Patientportal (E-002, E-006) → Reverse Proxy/WAF → Identitetskontroll (A06); F1, F10 (Flow 1 steg 1–5) |
| STRIDE + motivering | **Spoofing.** Angriparen utger sig för att vara en legitim patient. |
| Scenario | En angripare som fått tag på en patients användarnamn och lösenord (t.ex. via phishing eller återanvänt lösenord) loggar in i patientportalen som patienten. |
| Attack path / prerequisites | 1. Angriparen har patientens credentials. 2. Portalen nås från internet (F1). 3. Inloggning kräver bara lösenord (unknown om MFA finns för patienter). |
| Konsekvens | **Confidentiality.** Angriparen ser patientens journal och labbsvar. Patientens integritet bryts och förtroendet för MediNova skadas. |
| Föreslagen control + varför | *Förebygga:* MFA för patientinloggning. *Varför:* lösenordet ensamt räcker inte längre, så prerequisite 3 försvinner. |
| Assumptions / unknowns | *Unknown:* gäller MFA i A06 även patienter? *Unknown:* används A06 för patienter eller bara personal? |

## T-002 – Patient ser annan patients labbsvar

| Fält | Innehåll |
|---|---|
| Komponent / flow | Patientportal (A04) → Identitetskontroll → Electronic health records (A08) / Patient data repository (A09); F2, F5 (Flow 2 steg 2–5) |
| STRIDE + motivering | **Elevation of Privilege (+ Information Disclosure).** Detta är IDOR (Insecure Direct Object Reference), som STRIDE.pdf placerar under Elevation of Privilege: patienten får åtkomst utöver sin behörighet genom att ändra ett ID. Konsekvensen är Information Disclosure. |
| Scenario | En inloggad patient ändrar patient-ID i sin request för labbsvar och får tillbaka en annan patients labbsvar. |
| Attack path / prerequisites | 1. Har ett giltigt patientkonto. 2. Kan ändra patient-ID i requesten. 3. Backend kontrollerar inte att ID:t tillhör den inloggade patienten. |
| Konsekvens | **Confidentiality.** Andra patienters hälsodata röjs. Kan drabba många patienter om det upprepas. Möjlig rapporteringspliktig incident. |
| Föreslagen control + varför | *Förebygga:* A08 kontrollerar vid varje request att patient-ID matchar identiteten i token. *Varför:* tar bort prerequisite 3, så ändrat ID ger inget svar. |
| Assumptions / unknowns | *Assumption:* patient-ID skickas i requesten. *Unknown:* var authorisation sker idag (Data flows.pdf säger bara "assuming the request is authorised"). |

## T-003 – Labbsvar ändras obehörigt

| Fält | Innehåll |
|---|---|
| Komponent / flow | Electronic health records (A08), Patient data repository (A09), Databas (A12); F5 (Flow 2 steg 3–4) |
| STRIDE + motivering | **Tampering.** Data ändras av någon som inte har rätt att ändra den. |
| Scenario | En person med åtkomst till EHR eller databasen (t.ex. ett komprometterat personalkonto) ändrar ett labbvärde, så att patienten och vården ser fel resultat. |
| Attack path / prerequisites | 1. Tillgång till ett konto med skrivrätt i A08 eller A12. 2. Ändringen upptäcks inte. |
| Konsekvens | **Integrity, patienter.** Felaktig vård eller fel beslut. Kan påverka patientsäkerheten direkt. |
| Föreslagen control + varför | *Förebygga:* begränsa skrivrätt till labbsvar. *Upptäcka:* logga alla ändringar till SIEM (A15). *Varför:* färre kan ändra, och ändringar går att upptäcka. |
| Assumptions / unknowns | *Unknown:* vem som har skrivrätt till labbsvar idag. |

## T-004 – Åtkomst till labbsvar kan inte bevisas

| Fält | Innehåll |
|---|---|
| Komponent / flow | Electronic health records (A08) → Logging & Monitoring (A15); F7 |
| STRIDE + motivering | **Repudiation.** En handling kan förnekas eftersom tillförlitlig evidens saknas. |
| Scenario | Någon tittar på en patients labbsvar utan anledning och förnekar det senare. Det finns ingen logg som visar vem som gjorde vad. |
| Attack path / prerequisites | 1. Personen har åtkomst. 2. Åtkomst till labbsvar loggas inte, eller loggarna kan ändras. |
| Konsekvens | **Accountability (spårbarhet).** MediNova kan inte utreda incidenter eller visa vem som läst journalen. |
| Föreslagen control + varför | *Upptäcka:* logga varje läsning av labbsvar med användar-ID och tid till A15, och skydda loggarna mot ändring. *Varför:* skapar evidens som inte går att förneka. |
| Assumptions / unknowns | *Assumption:* F7 finns men vi vet inte vad som loggas. |

## T-005 – Identity provider otillgänglig

| Fält | Innehåll |
|---|---|
| Komponent / flow | Identitetskontroll (A06); F10 (Flow 1 steg 2–5) |
| STRIDE + motivering | **Denial of Service.** Legitima användare hindras från att använda tjänsten. |
| Scenario | A06 blir otillgänglig (överbelastning, fel eller avbrott hos leverantör) och inga patienter kan logga in i portalen. |
| Attack path / prerequisites | 1. Identitetskontroll är en enda punkt som alla inloggningar beror på (i gruppens diagram går all trafik från DMZ via den). 2. Ingen reservlösning finns. |
| Konsekvens | **Availability, verksamhet.** Patienter kommer inte åt bokningar och svar. Ökat tryck på telefon och vårdpersonal. |
| Föreslagen control + varför | *Upptäcka:* övervakning av A06. *Förebygga:* redundans. *Återhämta:* plan för avbrott. *Varför:* minskar hur länge ett avbrott varar. |
| Assumptions / unknowns | *Unknown:* är A06 lokal AD eller Entra ID i molnet? Det ändrar vem som äger risken. |

## T-006 – Komprometterad portal hämtar valfri patients data

| Fält | Innehåll |
|---|---|
| Komponent / flow | Patientportal (DMZ) → Identitetskontroll → Electronic health records / Patient data repository; F2, korsar TB MediNova |
| STRIDE + motivering | **Elevation of Privilege.** Angriparen går från kontroll över en DMZ-komponent till åtkomst i det betrodda interna nätet. |
| Scenario | En angripare som tagit kontroll över patientportalen skickar egna requests till EHR och hämtar data om valfria patienter, eftersom EHR litar på allt som kommer från portalen. |
| Attack path / prerequisites | 1. Portalen är exponerad mot internet och komprometteras. 2. A08 kontrollerar inte patientens token själv utan litar på portalen. |
| Konsekvens | **Confidentiality.** Omfattande läckage av hälsodata om många patienter. |
| Föreslagen control + varför | *Förebygga:* A08 verifierar patientens token mot A06 vid varje request, i stället för att lita på portalen. *Varför:* en komprometterad portal kan inte förfalska en giltig patientidentitet. |
| Assumptions / unknowns | *Unknown:* gruppens diagram visar Identitetskontroll → Patient data repository, men inte om EHR själv verifierar token eller bara litar på trafiken. |

## T-007 – Labbsvar avlyssnas på vägen till patienten

| Fält | Innehåll |
|---|---|
| Komponent / flow | Patientportal → Internet → Patient; F1 (Flow 2 steg 6). Flödet bär känslig data (PU, hälsodata). |
| STRIDE + motivering | **Information Disclosure.** Känslig information blir tillgänglig för obehöriga när den överförs. |
| Scenario | En obehörig person avlyssnar trafiken mellan portalen och patienten och läser patientens labbsvar. Frågan ställs i Data flows.pdf ("What if an unauthorised person intercepts the results?"). |
| Attack path / prerequisites | 1. Angriparen kan se trafiken, t.ex. på ett osäkert publikt wifi. 2. Flödet är inte krypterat eller krypteringen är felaktig. |
| Konsekvens | **Confidentiality.** Patientens hälsodata röjs. |
| Föreslagen control + varför | *Förebygga:* all trafik på F1 och F2 krypteras (HTTPS/TLS). *Varför:* avlyssnad trafik går inte att läsa, så prerequisite 2 försvinner. |
| Assumptions / unknowns | *Unknown:* underlaget anger inte vilket protokoll som används på F1 och F2. Vi gissar inte, utan lägger det i A/E/U. |

---

## Varför dessa tre är prioriterade

- **T-002:** kräver bara ett vanligt patientkonto och kan drabba många patienter.
- **T-001:** stulna lösenord är vanligt, och portalen nås från hela internet.
- **T-006:** korsar den viktigaste trust boundaryn och kan ge störst läckage.

T-003 har hög konsekvens (patientsäkerhet) men kräver redan åtkomst internt, och bör tas upp vid riskbedömningen 17/12.

## Nya unknowns till A/E/U-loggen

- Gäller MFA i A06 även patienter?
- Var sker authorisation för labbsvar?
- Hur verifierar A08 patientens token?
- Vem har skrivrätt till labbsvar?
- Vad loggas via F7?
- Vilket protokoll används på F1 och F2 (HTTPS/TLS)?
- Ska Management network (IT-leverantör E-001) analyseras i nästa iteration? Utanför nuvarande scope.


# Peer review – Alladinarnas tre prioriterade threats

**Granskande grupp:** Team Hästarna
**Granskad grupp:** Alladinarna
**Datum:** 2026-12-16
**Underlag:** Alladinarna, "Peer review – tre prioriterade hot" (P-1, P-2, P-3)

## Lärarens frågor

| Threat | Begriplig? | Trovärdig? | Rätt STRIDE-kategori? |
|---|---|---|---|
| P-1 Spoofing | Ja | Ja | Ja |
| P-2 Information Disclosure | Ja | Ja | Delvis (se feedback) |
| P-3 Tampering | Delvis (se feedback) | Ja | Ja |

## Checklista (studieguiden)

| Kontrollfråga | P-1 | P-2 | P-3 |
|---|---|---|---|
| Beskriver scenariot vad en angripare eller obehörig gör? | Klart | Klart | Klart |
| Är hotet rimligt utifrån MediNova-fakta? | Klart | KLart | Klart |
| Går det att peka ut i flödet/diagrammet? | Klart | Klart | Klart |
| Är förutsättningarna begripliga? | Klart | Klart | Delvis |
| Framgår konsekvensen för patient, information eller verksamhet? | Klart | Klart | Klart |
| Passar STRIDE-kategorin och går den att försvara? | Klart | Delvis | Klart |
| Har gruppen undvikit påhittade tekniska detaljer? | Klart | Klart | Klart |
| Minskar skyddet just detta scenario? | Klart | Klart | Klart |

## Feedback per threat

### P-1 – Angripare loggar in som patient (Spoofing)
- **Styrka:** Tydligt och väl motiverat att personnummer inte är hemligt, vilket gör sannolikhet 4 rimlig.
- **Förslag:** En spärr efter felaktiga försök kan missbrukas för att låsa ute riktiga patienter (Denial of Service). Tidsbegränsad spärr, som ni skriver, är bättre än permanent spärr.
- **Förslag:** Att token gäller längre med "kom ihåg mig" skulle kunna bli ett eget hot (stulen eller kvarlämnad token).

### P-2 – Patient byter patient-ID och ser andras labbsvar (Information Disclosure)
- **Styrka:** Mycket bra att ni påpekar att en WAF inte stoppar detta, eftersom förfrågan ser normal ut. Skyddet (patient-ID hämtas från token) adresserar exakt scenariot.
- **Kategori:** Information Disclosure går att försvara, men STRIDE.pdf placerar IDOR under Elevation of Privilege. Överväg "Elevation of Privilege (+ Information Disclosure)", eller motivera varför ni valt I.
- **Förslag:** Uppgiften att en patient ska ha sett en annan patients journal är obekräftad. Lägg den som unknown i A/E/U så att den inte påverkar poängsättningen.

### P-3 – Admin eller kapat konto ändrar ett labbsvar (Tampering)
- **Styrka:** Bra koppling till patientsäkerhet, och versionshistorik är ett bra återställningsskydd.
- **Förslag:** Scenariot blandar tre aktörer (leverantörens admin, insider och kapat personalkonto). Välj en aktör, eller dela upp i flera threats, så blir attack path och förutsättningar tydligare.

## Övrig feedback
- Analysen är tydlig och följer threat record-mallen. Flödestabellerna med "vad skickas" och trust boundary per steg gör det lätt att följa.
- Bra att okänt är markerat per threat i stället för att fyllas i med antaganden.  

### Feedback från granskande grupp

| Hot | Feedback |
|---|---|
| T-001 | Tydligt. Ny fakta från IT-driftschefen 16/12: patienter loggar in med **personnummer + lösenord, inget BankID**, och "kom ihåg mig" gäller i 30 dagar. Det höjer sannolikheten, och unknown om MFA blir delvis besvarad. |
| T-002 | Bra scenario och skydd. Kategorin går att försvara: IDOR kallas ofta *horisontell* privilege escalation, och ni hänvisar till STRIDE.pdf. Var tydliga med att patienten inte får högre *roll*, bara andras data. |
| T-005 | Unknown om AD eller Entra ID är besvarad enligt IT-driftschefen: patienter går via **Entra ID i molnet**, personal via AD internt, och de synkas. Då ligger avbrottsrisken delvis hos Microsoft. |
| T-006 | Starkt. Förutsättning 1 ("portalen komprometteras") saknar *hur*, till exempel via en sårbarhet i webbapplikationen. Att portalen ligger före WAF och möter internet ofiltrerat stärker sannolikheten. |
| Topp 3 | Motiveringen är kvalitativ. Lägg gärna till sannolikhet × konsekvens (1–5), så att prioriteringen går att jämföra. Det kommer på torsdag ändå. |
| T-003 | Kan hänvisa till incidenten på MediNova-kortet (komprometterat personalkonto) som stöd för förutsättning 1. |

