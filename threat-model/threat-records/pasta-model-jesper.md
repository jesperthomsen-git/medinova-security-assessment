# PASTA – Threat Analysis: MediNova

**Analysens omfattning:** Obehörig åtkomst till patientjournaler genom MediNovas patientportal.

**Underlag:** Incidentuppgifter från kundtjänst, EHR-applikationsloggar och genomförd STRIDE-analys.

**Status:** Preliminär analys. Tekniska antaganden och okända förutsättningar behöver verifieras.

---

## Steg 1 – Definiera verksamhetens mål (Business Objectives)

MediNova hanterar känslig patientinformation genom sina digitala tjänster och journalsystem.

Verksamhetens säkerhetsmål är bland annat att:

- Skydda patienters personuppgifter och medicinska information.
- Säkerställa att endast behöriga personer kan komma åt patientjournaler.
- Upprätthålla patientinformationens konfidentialitet och integritet.
- Säkerställa att vårdpersonal har tillgång till korrekt information för att kunna utföra sitt arbete.
- Upprätthålla patienternas förtroende för MediNova.
- Hantera personuppgiftsincidenter enligt tillämpliga krav och rutiner.

**Identifierad verksamhetsrisk:**

Om patienter kan komma åt andra patienters journaler riskerar MediNova att exponera känslig information och förlora patienternas förtroende.

## Steg 2 – Definiera den tekniska omfattningen (Technical Scope)

Analysen omfattar följande delar av systemet:

- MediNovas patientportal.
- Patienternas autentisering med personnummer och lösenord.
- Funktionen "Kom ihåg mig", som kan behålla ett konto i 30 dagar.
- Auktoriseringskontrollen.
- EHR-applikationen och journalsystemet.
- EHR-applikationens loggning.

**Bekräftad information:**

- Patienter använder personnummer och eget lösenord för att logga in.
- Patientportalen har en funktion för att komma ihåg kontot i 30 dagar.
- Patient #1 kunde komma åt Patient #2:s journal genom den vanliga patientportalen.
- EHR-loggar finns och visar åtkomst till den specifika journalen.

**Okända tekniska förutsättningar:**

- Var auktoriseringskontrollen faktiskt utförs.
- Hur patientportalen kommunicerar med EHR.
- Hur Entra ID är integrerat i arkitekturen.
- Om autentisering använder tokens och hur dessa valideras.
- Om funktionen "Kom ihåg mig" har någon koppling till incidenten.

## Steg 3 – Dekomponera applikationen (Application Decomposition)

För att förstå angreppsvägen behöver vi identifiera systemets komponenter och hur informationen rör sig mellan dem.

Preliminärt berörda komponenter:

1. **Patientportal:** Gränssnittet där patienten loggar in och begär åtkomst till journalinformation.
2. **Autentisering:** Kontrollerar patientens identitet genom inloggningsuppgifter.
3. **Auktorisering:** Kontrollerar vilka patientjournaler den autentiserade användaren får komma åt.
4. **EHR:** Hanterar och tillhandahåller journalinformation.
5. **Loggning:** Registrerar händelser och åtkomst i EHR-applikationen.

**Viktig trust boundary:**

Det behöver säkerställas att patientens identitet och behörighet kontrolleras när en journal begärs från EHR. En korrekt inloggning innebär inte automatiskt att patienten har rätt att läsa alla journaler.

Den exakta arkitekturen och kommunikationsvägarna behöver verifieras mot MediNovas systemmodell och IT-leverantörens information.

## Steg 4 – Identifiera hot (Threat Analysis)

Utifrån STRIDE-analysen har tre scenarion identifierats.

### T-01 – Informationsläckage genom bristande auktorisering

Patient #1 loggar in med sitt eget konto men får åtkomst till Patient #2:s journal.

- STRIDE: Information Disclosure.
- Evidens: EHR-loggar visar åtkomst till Patient #2:s specifika journal.
- Hot: Känslig patientinformation exponeras för en obehörig person.

### T-02 – Potentiellt informationsläckage till flera patienter

Samma auktoriseringsbrist kan potentiellt påverka fler patientkonton och journaler.

- STRIDE: Information Disclosure.
- Evidens: En patients åtkomst till en annan patients journal har dokumenterats.
- Hot: Fler patienters känsliga information kan exponeras om samma brist förekommer på andra ställen.

### T-03 – Potentiell manipulation av patientjournaler

Om auktoriseringsbristen även omfattar ändringsfunktioner kan en patient potentiellt manipulera en annan patients journal.

- STRIDE: Tampering.
- Evidens: Obehörig läsåtkomst har dokumenterats, men ingen obehörig ändring är bekräftad.
- Hot: Felaktig medicinsk information kan påverka vårdbeslut och patientsäkerhet.

## Steg 5 – Identifiera sårbarheter (Vulnerability Analysis)

Följande möjliga sårbarheter och brister behöver undersökas:

| Möjlig sårbarhet | Status |
|---|---|
| Bristande kontroll av patientens behörighet vid journalåtkomst | Starkt misstänkt utifrån incidenten |
| Felaktig eller saknad objektbaserad auktorisering | Hypotes – behöver tekniskt verifieras |
| Otillräcklig kontroll av behörighet vid ändringsoperationer | Okänt |
| Felaktig hantering av sessioner eller "Kom ihåg mig" | Hypotes – inget samband bekräftat |
| Otillräcklig loggning av journalåtkomst | Loggar finns, men deras fullständighet och innehåll behöver granskas |

**Viktigt:** Den exakta grundorsaken är inte fastställd. Det går därför inte att slå fast att exempelvis IDOR eller ett specifikt programmeringsfel ligger bakom incidenten.

## Steg 6 – Modellera angrepp och angreppsvägar (Attack Modeling)

### Angreppsväg A – Obehörig läsåtkomst

1. Patienten loggar in med sitt eget konto.
2. Patienten använder patientportalen.
3. Patienten begär åtkomst till en annan patients journal.
4. Auktoriseringskontrollen förhindrar inte åtkomsten.
5. Patienten får tillgång till journalinformation som tillhör någon annan.

**Status:** Det observerade förloppet har stöd i EHR-loggarna. Den tekniska mekanismen bakom åtkomsten är ännu okänd.

### Angreppsväg B – Åtkomst till flera patientjournaler

1. Patienten loggar in med sitt eget konto.
2. Patienten begär åtkomst till andra patienters journaler.
3. Samma auktoriseringsbrist förekommer för flera journaler.
4. Ytterligare patientinformation blir tillgänglig.

**Status:** Hypotetisk angreppsväg. Behöver undersökas genom logganalys och teknisk verifiering.

### Angreppsväg C – Obehörig änd
