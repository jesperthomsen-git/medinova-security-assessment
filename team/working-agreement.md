# Teamöverenskommelse – Team Hästarna

## Ambitionsnivå

Ha kul, utvecklas tillsammans och lära oss under arbetets gång. Alla ska få möjlighet att bidra och utveckla sin individuella förståelse.

## Kommunikation

- Slack och Discord används för kommunikation.
- Vi meddelar gruppen vid frånvaro eller förhinder.
- Problem och blockerare lyfts tidigt.

## Beslutsfattande

Vi fattar beslut demokratiskt och respekterar varandras åsikter.

## Ansvar och granskning

- Varje större arbetsuppgift ska ha en namngiven ansvarig och granskare.
- Vi använder en gemensam task board.
- Arbetet ska vara granskat, källbelagt där det behövs och spårbart innan det betraktas som färdigt.


### Scrum Team

```mermaid
---
config:
  layout: elk
---

flowchart TB
    SM["Scrum Master <br> Hästarna"]
    SR["Scrum Researcher <br> Edvin, Stefan & Ludvig"]
    SD["Scrum DevOps <br> Ludvig & Stefan"]
    SQ["Scrum QA <br> Jesper"]
    
    %%Researcher
    R["Research <br> Ludvig & Edvin"]
    A["Analysis <br> Stefan & Edvin"]
  
    %%Devops
    O["Development <br> Ludvig"]
    P["Planner <br> Stefan"]
    
    %%QA
    TW["Technical Writing"]
    RW["Quality review"]
    T["Testing"]

    SM --> SR
    SM --> SD
    SM --> SQ
    SR --> R
    SR --> A
    SD --> O
    SD --> P
    SQ --> TW
    SQ --> T
    SQ --> RW
```
--- 

## GitHub och branchstrategi

- Varje gruppmedlem arbetar på sin egen branch.
- Ingen push direkt till `main` under projektarbetet.
- Projektmaterial mergas genom pull requests med minst en annan gruppmedlem som granskare.
- Gruppen informeras när en pull request är redo för granskning.
- Varje pull request beskriver vad som ändrats och varför.
- Individuella övningar och arbetsanteckningar stannar på respektive branch, om de inte behövs för projektet eller examinationen.

## AI-användning

Relevant AI-användning dokumenteras i `ai/ai-use-log.md`. Varje gruppmedlem ansvarar för att verifiera AI:s förslag och kunna motivera sina egna slutsatser.

## Konflikthantering

Vi hanterar meningsskiljaktigheter genom respektfull dialog och gemensamma beslut.

## Vår gemensamma regel

Respektera varandra och låt allas röster höras.
