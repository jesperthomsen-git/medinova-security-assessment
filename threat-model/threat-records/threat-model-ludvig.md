# Threat Analysis – MediNova

## T-01 – Kapning av inloggningsuppgifter vid överföring

### Översikt

| Fält | Beskrivning |
| --- | --- |
| Threat ID | T-01 |
| STRIDE | Information Disclosure (I) *(samt möjliggör efterföljande Spoofing)* |
| Berört flöde | 1\. Username and password (`Patient` → `Patient Portal`) |
| Berörda komponenter | Patient, Patient Portal |
| Prioritet | Hög utredningsprioritet – preliminär |

### Hotbeskrivning

En extern angripare avlyssnar nätverkstrafiken mellan patienten och portalen, fångar upp användarnamn och lösenord i dataflöde `1. Username and password`, och använder dessa för att logga in som patienten och få obehörig åtkomst till patientens konto och vårduppgifter.

Känsliga autentiseringsuppgifter röjs därmed för en obehörig part under överföringen.

### Attackväg / förutsättningar

1. Patienten befinner sig på ett nätverk där kommunikationen kan avlyssnas (t.ex. ett osäkrat nätverk).
2. Dataflöde `1. Username and password` mellan `Patient` och `Patient Portal` saknar tillräckligt skydd mot avlyssning.
3. En extern angripare avlyssnar nätverkstrafiken och fångar upp användarnamn och lösenord.
4. Angriparen använder de stulna uppgifterna för att logga in i `Patient Portal` som patienten.

### Evidens

* Dataflödesdiagrammet visar att användarnamn och lösenord skickas från `Patient` till `Patient Portal` i flöde 1.
* Det framgår inte av diagrammet vilka protokoll eller kryptering som används i flödet (t.ex. TLS).

### Möjliga konsekvenser

* Obehörig åtkomst till patientens konto och känsliga vårduppgifter.
* Identitetsstöld / kontokapning (möjliggör efterföljande Spoofing).
* Minskad tillit till MediNova.

### Föreslagna kontroller

* Kryptering av kommunikationskanalen mellan `Patient` och `Patient Portal` (förhindrar att användarnamn och lösenord kan läsas vid avlyssning i flöde 1).
* Införande av flerfaktorsautentisering (MFA) (gör att stulna lösenord ensamma inte räcker för att slutföra inloggningen).

### Antaganden och okända uppgifter

* **Unknown (U1):** Det framgår inte av diagrammet vilka protokoll eller kryptering som används i flöde 1–6 (t.ex. TLS, OIDC/OAuth2/SAML).
* **Unknown (U3):** Det är okänt om MFA används.
* **Assumption (A1):** Vi antar att `Patient` ansluter externt via internet till `Patient Portal`.

---

## T-02 – Manipulation av autentiseringstoken eller verifieringsresultat

### Översikt

| Fält | Beskrivning |
| --- | --- |
| Threat ID | T-02 |
| STRIDE | Tampering (T) *(och Elevation of Privilege)* |
| Berört flöde | 5\. Authentication token (`Identity Provider` → `Patient Portal`) alternativt 4. Verification result (`User Account Database` → `Identity Provider`) |
| Berörda komponenter | Identity Provider, Patient Portal, User Account Database |
| Prioritet | Hög utredningsprioritet – preliminär |

### Hotbeskrivning

En angripare med åtkomst till kommunikationen mellan `Identity Provider` och `Patient Portal` manipulerar innehållet i `5. Authentication token` (t.ex. ändrar användaridentifierare eller behörighetsnivå), vilket leder till att `Patient Portal` utfärdar en `6. Login confirmation` för en annan patients eller administratörs konto.

Data i transit modifieras så att systemet felaktigt godkänner en inloggning eller ger åtkomst till fel konto.

### Attackväg / förutsättningar

1. Angriparen har möjlighet att injicera eller ändra meddelanden i det interna eller externa flödet mellan tjänsterna.
2. `Patient Portal` verifierar inte autentiseringstokenets äkthet och integritet i flöde 5 (alternativt att flöde 4 manipuleras).
3. Angriparen ändrar användaridentifierare eller behörighetsnivå i `5. Authentication token`.
4. `Patient Portal` accepterar det manipulerade tokenet och utfärdar en `6. Login confirmation` för fel konto.

### Evidens

* Dataflödesdiagrammet visar att `Identity Provider` skickar ett `5. Authentication token` till `Patient Portal`, baserat på `4. Verification result` från `User Account Database`.
* Diagrammet visar inte hur tokenets integritet eller äkthet verifieras.

### Möjliga konsekvenser

* Obehörig åtkomst till en annan patients konto.
* Risk för behörighetshöjning (Elevation of Privilege) om en angripare manipulerar behörighetsnivån till t.ex. administratör.
* Förlorad integritet i autentiseringsprocessen.

### Föreslagna kontroller

* Kryptografisk signering av autentiseringstoken hos `Identity Provider`.
* Strikt signatur- och integritetsvalidering i `Patient Portal` innan session skapas (så att all manipulation i flöde 5 upptäcks omedelbart och inloggningen avvisas).

### Antaganden och okända uppgifter

* **Unknown (U1):** Det framgår inte av diagrammet vilka protokoll eller kryptering som används i flöde 1–6 (t.ex. TLS, OIDC/OAuth2/SAML).
* **Unknown (U2):** Det framgår inte var trust boundaries (förtroendegränser) går – om `Patient Portal`, `Identity Provider` och `User Account Database` ligger i samma interna nätverk eller kommunicerar över öppna nät.

---

## T-03 – Utmattningsattack (Brute force / Credential stuffing) mot inloggningen

### Översikt

| Fält | Beskrivning |
| --- | --- |
| Threat ID | T-03 |
| STRIDE | Spoofing (S) *(samt risk för Denial of Service)* |
| Berört flöde | `Patient Portal` → 1. Username and password → 2. Authentication request → `Identity Provider` → 3. Verify credentials → `User Account Database` |
| Berörda komponenter | Patient Portal, Identity Provider, User Account Database |
| Prioritet | Utredningsprioritet – preliminär |

### Hotbeskrivning

En automatiserad angripare skickar ett stort antal inloggningsförsök med läckta lösenordslistor mot `Patient Portal` (flöde 1), vilket vidarebefordras som `2. Authentication request` till `Identity Provider` och `3. Verify credentials` mot `User Account Database`.

En angripare försöker därmed utge sig för att vara en legitim patient genom systematiska inloggningsförsök, samtidigt som inloggningstjänsten och databasen riskerar att överbelastas.

### Attackväg / förutsättningar

1. `Patient Portal` och `Identity Provider` saknar hastighetsbegränsning (rate limiting) eller kontospärrar.
2. Patienter använder svaga eller återanvända lösenord.
3. En automatiserad angripare skickar ett stort antal inloggningsförsök i flöde 1.
4. Förfrågningarna vidarebefordras i flöde 2 och 3, vilket leder till gissade inloggningar och/eller överbelastning av databasen och inloggningstjänsten.

### Evidens

* Dataflödesdiagrammet visar en direkt kedja från användarens inmatning i flöde 1 till verifiering mot `User Account Database` i flöde 3.
* Inga kontroller för hastighetsbegränsning eller kontolåsning är utritade i modellen.

### Möjliga konsekvenser

* Obehöriga lyckas logga in på konton med svaga eller återanvända lösenord.
* `User Account Database` och inloggningstjänsten (`Identity Provider`) överbelastas, vilket gör systemet otillgängligt för legitima patienter (Denial of Service).

### Föreslagna kontroller

* Införa rate limiting per IP/konto i `Patient Portal` och `Identity Provider`.
* Införa mekanismer för att upptäcka och blockera upprepade misslyckade verifieringar mot `User Account Database`.

### Antaganden och okända uppgifter

* **Unknown (U3):** Det är okänt hur lösenord lagras i `User Account Database` (t.ex. hash-algoritm och salt) samt om MFA används.
* **Assumption (A1):** Vi antar att `User Account Database` är en intern databas som endast `Identity Provider` har direkt åtkomst till, men som ändå påverkas av belastningen från flöde 1–3.

---

## T-04 – Avsaknad av spårbarhet vid obehörig inloggning

### Översikt

| Fält | Beskrivning |
| --- | --- |
| Threat ID | T-04 |
| STRIDE | Repudiation (R) |
| Berört flöde | 4\. Verification result, 5. Authentication token, 6. Login confirmation |
| Berörda komponenter | Identity Provider, Patient Portal |
| Prioritet | Utredningsprioritet – preliminär |

### Hotbeskrivning

En obehörig aktör loggar in på ett patientkonto (eller en användare förnekar att en inloggning ägt rum). Eftersom varken lyckade eller misslyckade autentiseringsbeslut loggas tillräckligt i `Identity Provider` eller `Patient Portal`, kan MediNova inte spåra händelseförloppet eller avgöra vilka konton som påverkats vid en incident.

Varken systemet eller användaren kan i efterhand bevisa vem som utförde en inloggning eller när den skedde.

### Attackväg / förutsättningar

1. Systemet saknar centraliserad och manipulationsskyddad säkerhetsloggning för autentiseringshändelser.
2. En obehörig aktör loggar in (eller en legitim användare förnekar att en inloggning skett).
3. Vid utredning saknas tillräckliga loggar från flöde 4 (`Verification result`), 5 (`Authentication token`) och 6 (`Login confirmation`) för att styrka vad som hänt.

### Evidens

* Dataflödesdiagrammet visar inga loggningskomponenter eller revisionsspår kopplade till `Identity Provider` eller `Patient Portal`.

### Möjliga konsekvenser

* MediNova kan inte spåra händelseförloppet eller avgöra vilka konton som påverkats vid en säkerhetsincident.
* Omöjligt att motbevisa felaktiga påståenden om åtkomst.
* Försvårad incidentutredning och uppföljning.

### Föreslagna kontroller

* Införa strukturerad säkerhetsloggning med tidsstämpel, användar-ID, resultat (`Verification result`) och källa i `Identity Provider` och `Patient Portal`.
* Lagra loggarna i en skrivskyddad / manipulationsskyddad loggmiljö för att skapa ett spårbart revisionsspår.

### Antaganden och okända uppgifter

* Det är okänt vilken typ av säkerhetsloggning (om någon) som finns i `Identity Provider` och `Patient Portal` idag.
* **Unknown (U2):** Det framgår inte var trust boundaries går mellan komponenterna, vilket kan påverka var loggning bör ske.