# AI-use log

Dokumentera relevant AI-stöd med egna ord, input scope, verifiering och beslut. AI-svar är inte evidens. Publicera inte personuppgifter, autentiseringsuppgifter eller skyddsvärd information.

| Tillfälle/datum | Ansvarig | AI-verktyg | Fråga/syfte | Input scope | Sammanfattning av AI-svar | Vad kontrollerade du själv? | Vad ändrade eller valde du bort? | Slutsats med egna ord |
|---|---|---|---|---|---|---|---|---|
| 2026-12-07 | Jesper | ChatGPT | Konfigurera GitHub Projects och spårbarhet | Projektinställningar och skärmbilder | Föreslog automatiska statusändringar och import av Issues och PR:er. | Testade automatisk import och statusändringar genom Issue #12 och PR #11. | Behöll GitHubs inbyggda workflows istället för ytterligare kod. | Händelsehistoriken visar vem eller vad som utfört respektive åtgärd. |
| 2026-12-07 | Jesper | ChatGPT | Automatisera tilldelning av ansvariga och granskare | YAML-kod och GitHub-inställningar | Föreslog två workflows med begränsade behörigheter. | Verifierade automatisk tilldelning av Edvin i Issue #12 och Stefan i PR #11. | Ersatte pull_request_target med pull_request efter att GitHubs säkerhetspolicy blockerade körningen. | AI-genererad kod behöver granskas och funktionstestas innan den kan betraktas som tillförlitlig. |
| 2026-12-07 | Jesper | ChatGPT | Separera personligt arbete från gemensamt projektarbete | Branchstruktur och PR-jämförelser | Föreslog tillfälliga uppgiftsbranches från main. | Kontrollerade att PR #11 endast innehöll avsedd kodändring. | Behöll personliga anteckningar på min egen branch. | Tillfälliga branches möjliggör avgränsade ändringar och tydligare granskning. Förslaget inväntar gruppens beslut. |
