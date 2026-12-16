# Threat Analysis – MediNova

## T-01 – Informationsläckage genom bristande auktorisering

### Översikt

| Fält | Beskrivning |
|---|---|
| Threat ID | T-01 |
| STRIDE | Information Disclosure (I) |
| Berört flöde | Patientportal → EHR / Journalsystem |
| Berörda komponenter | Patientportal, auktoriseringskontroll och EHR |
| Prioritet | Hög utredningsprioritet – preliminär |

### Hotbeskrivning

Patient #1 loggar in i MediNovas vanliga patientportal med sitt eget personnummer och lösenord. Trots att patienten är autentiserad som sig själv får patienten åtkomst till Patient #2:s journal.

EHR-applikationens loggar visar att Patient #1 kom åt Patient #2:s specifika journal under den aktuella tidsperioden, cirka 08:00–09:00.

Auktoriseringskontrollen har därmed inte förhindrat åtkomst till information som tillhör en annan patient.

### Attackväg / förutsättningar

1. Patient #1 har ett aktivt konto i MediNovas patientportal.
2. Patienten autentiserar sig med sina egna inloggningsuppgifter.
3. Patienten använder patientportalen för att komma åt information som tillhör Patient #2.
4. Auktoriseringskontrollen förhindrar inte åtkomsten.
5. Patient #1 får tillgång till Patient #2:s journalinformation.

Den exakta tekniska orsaken till att auktoriseringen misslyckades är okänd. Det finns inget bekräftat belägg för att Patient #1 manipulerade ett patient-ID eller journal-ID.

### Evidens

- Patient #1 rapporterade händelsen till MediNovas kundtjänst.
- EHR-applikationens loggar visar aktivitet under cirka 08:00–09:00.
- Loggarna visar att Patient #1 loggade in med sitt eget konto.
- Loggarna visar specifik åtkomst till Patient #2:s journal.
- Åtkomsten skedde genom MediNovas vanliga patientportal.

### Möjliga konsekvenser

- Exponering av känsliga personuppgifter och patientinformation.
- Förlust av patientens kontroll över vem som kan ta del av journalinformationen.
- Minskad tillit till MediNova.
- Möjliga skyldigheter att utreda och hantera en personuppgiftsincident enligt GDPR, beroende på omständigheterna.

### Föreslagna kontroller

- Utreda varför auktoriseringskontrollen misslyckades.
- Säkerställa att serverbaserad auktorisering utförs vid varje begäran om åtkomst till en patientjournal.
- Kontrollera att den autentiserade patientens identitet matchar den journal som begärs.
- Testa att patienter inte kan komma åt andra patienters journaler.

### Antaganden och okända uppgifter

- Den tekniska grundorsaken till auktoriseringsfelet.
- Om IT-leverantören har identifierat grundorsaken.
- Om felet har åtgärdats.
- Vilka delar av journalen Patient #1 kunde se.
- Om Patient #1 faktiskt läste hela journalinnehållet.
- Om Patient #1 hade någon legitim relation till Patient #2.
- Om felet kan återskapas.

---

## T-02 – Potentiellt informationsläckage till flera patienter

### Översikt

| Fält | Beskrivning |
|---|---|
| Threat ID | T-02 |
| STRIDE | Information Disclosure (I) |
| Berört flöde | Patientportal → EHR / Journalsystem |
| Berörda komponenter | Patientportal, auktoriseringskontroll och EHR |
| Prioritet | Hög utredningsprioritet – preliminär |

### Hotbeskrivning

Den observerade auktoriseringsbristen kan potentiellt påverka fler patientkonton än det som hittills har identifierats.

Om samma brist förekommer vid åtkomst till andra patientjournaler kan en patient få tillgång till känslig information som tillhör flera andra patienter.

Det finns för närvarande belägg för att Patient #1 kom åt Patient #2:s journal. Det är däremot inte bekräftat att fler patienter har påverkats.

### Attackväg / förutsättningar

1. En patient autentiserar sig med sitt eget konto.
2. Patienten använder MediNovas patientportal.
3. Auktoriseringskontrollen misslyckas vid en begäran om åtkomst till en annan patients journal.
4. Patienten får åtkomst till information som inte tillhör det egna patientkontot.
5. Om samma fel finns för andra journaler kan ytterligare patientinformation exponeras.

### Evidens

- EHR-loggar visar att Patient #1 kom åt Patient #2:s journal.
- Aktivitet har identifierats under cirka 08:00–09:00.
- Det finns ännu ingen bekräftad sammanställning över det totala antalet berörda patienter.

### Möjliga konsekvenser

- Flera patienters känsliga personuppgifter kan exponeras.
- Omfattningen av en eventuell personuppgiftsincident kan vara större än vad som först identifierades.
- Ökad risk för förtroendeskada och organisatoriska konsekvenser för MediNova.
- Eventuella ytterligare skyldigheter enligt GDPR beroende på incidentens omfattning och omständigheter.

### Föreslagna kontroller

- Granska EHR-loggar för den aktuella tidsperioden.
- Identifiera vilka patientkonton som har fått åtkomst till andra patienters journaler.
- Kartlägga vilka journaler och vilken information som har varit åtkomlig.
- Kontrollera om samma auktoriseringsfel förekommer för fler patientkonton.
- Åtgärda den bakomliggande auktoriseringsbristen när grundorsaken har fastställts.

### Antaganden och okända uppgifter

- Om fler patienter har påverkats.
- Hur många journaler som har exponerats.
- Om problemet förekom under hela tidsperioden eller endast vid enstaka tillfällen.
- Om andra patienter har rapporterat liknande händelser.
- Om samma tekniska fel ligger bakom eventuell ytterligare åtkomst.

---

## T-03 – Potentiell obehörig manipulation av patientjournaler

### Översikt

| Fält | Beskrivning |
|---|---|
| Threat ID | T-03 |
| STRIDE | Tampering (T) |
| Berört flöde | Patientportal → EHR / Journalsystem |
| Berörda komponenter | Patientportal, auktoriseringskontroll och EHR |
| Prioritet | Utredningsprioritet – preliminär |

### Hotbeskrivning

Den konstaterade bristen i auktoriseringskontrollen visar att en patient har kunnat komma åt en annan patients journal.

Det är ännu inte fastställt om samma brist även kan möjliggöra obehöriga ändringar av journalinformation.

Om patienter kan utföra ändringar utan korrekt behörighet finns en risk att medicinsk information manipuleras, exempelvis diagnoser, läkemedelsuppgifter eller behandlingsinformation.

Detta är ett separat potentiellt hot. Det finns för närvarande inga bekräftade uppgifter om att journalinformation faktiskt har ändrats.

### Attackväg / förutsättningar

1. En patient autentiserar sig med sitt eget konto.
2. Patienten får åtkomst till en annan patients journal genom den bristande auktoriseringskontrollen.
3. Om systemet även tillåter ändringsoperationer utan korrekt behörighetskontroll kan patienten potentiellt försöka ändra information.
4. Om ändringen accepteras och sparas kan journalens integritet påverkas.

Det är okänt om patientportalen över huvud taget exponerar funktioner för att ändra journalinformation eller om EHR har separata kontroller som förhindrar detta.

### Evidens

- EHR-loggar visar att Patient #1 kom åt Patient #2:s journal.
- Auktoriseringskontrollen förhindrade inte den observerade åtkomsten.
- Det finns inga bekräftade uppgifter om obehöriga ändringar av journalinformation.

### Möjliga konsekvenser

- Felaktig medicinsk information i patientjournaler.
- Risk för felaktiga beslut om diagnos eller behandling om manipulerad information används i vården.
- Försämrad tillförlitlighet och integritet i MediNovas journalsystem.
- Försvårad uppföljning och återställning om ändringar inte kan spåras.

### Föreslagna kontroller

- Utreda om patientportalen tillåter ändring av journalinformation.
- Säkerställa att ändringsoperationer har separata och korrekta behörighetskontroller.
- Granska loggar för att identifiera eventuella obehöriga ändringar.
- Säkerställa spårbarhet för journaländringar, inklusive vem som utförde ändringen och när.
- Verifiera att återställningsrutiner och säkerhetskopior fungerar om journalinformation har manipulerats.

### Antaganden och okända uppgifter

- Om Patient #1 eller andra patienter kan ändra journalinformation.
- Om auktoriseringsbristen även omfattar skrivbehörigheter.
- Om några journaluppgifter faktiskt har manipulerats.
- Om ändringar kan spåras i befintliga loggar.
- Om säkerhetskopior och återställningsrutiner finns och fungerar.
