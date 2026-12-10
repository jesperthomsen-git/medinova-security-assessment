# Flowchart för trustboundary Workshop 2 Vecka 1


## Patientens åtkomst till labbsvar
```mermaid
---
config:
  layout: elk
---

flowchart TB
    P(("Patient"))
    IT["IT-Leverantör <br> E-001"]
  
    subgraph TB ["MediNova – preliminär Trust Boundary"]
    PP["Patientportal <br> E-002, E-006"]
    JL["Journalsystem <br> E-002, E-005"]
    ID["Identitetstjänst"]
    ST[("Lagring?")]
    LB["Diagnostikutrustning <br> E-003"]
  
  ID --> |Autentisering?|PP

  JL --> |Lagring?|ST

  LB --> |Provresultat?|JL
  ST --> |Hämtning?|JL
  PP --> |Begäran om labbsvar|JL
  JL --> |Labbsvar|PP
    end
    P --> |Inloggning av patient|ID
    IT --> |Underhåll och drift A-001|JL
    P --> |Begäran om labbsvar|PP
    PP --> |Visning av labbsvar|P

%% Skapad av: Jesper Thomsen
%% Datum: 2026-12-10
%% Projekt: MediNova – Team Hästarna
%% Diagram: Patientens åtkomst till labbsvar
%% Version: 1.0
```


## Asset Diagram (SRIDE Analys)

```mermaid
---
config:
  layout: elk
---

flowchart TB

    subgraph Users["Users (Externt)"]
        P(("Patient"))
        IT["IT-Leverantör <br> E-001"]
    end

    subgraph DMZ["DMZ"]
        RP["Reverse Proxy/WAF"]
        PP["Patientportal <br> E-002, E-006"]
    end
    
    subgraph TRS["MediNova – preliminär Trust Boundary"]
        ID["Identitetskontroll"]
        MAIL["Email"]

        subgraph APP["Application services"]
            EHR["Electronic health records"]
            PDR["Patient data repository"]
            ACS["Appointment & care services"]
        end

        subgraph DATA["Data and infrastructure"]
            DB["Databas"]
            BS["Backup Storage"]
            KMS["Key Management"]
        end

        subgraph SEC["Security & Logging"]
            SIEM["Logging & Monitoring"]
        end

        subgraph ADM["Management network"]
            ADMIN["Admin System"]
        end
    end


    PP --> RP
    RP --> ID

    IT --> ADM
    ADM --> APP


    P --> Internet
    IT --> Internet


    ID <--> MAIL
    ID --> ACS
    ID --> PDR

    SEC --> DATA

    SEC <--> APP

    Internet["Internet"]

    %%Till DMZ
    Internet --> PP

    EHR <--> PDR
    PDR <--> ACS

    DB --> BS
    BS --> KMS

%% Skapad av: Jesper Thomsen
%% Datum: 2026-12-10
%% Projekt: MediNova – Team Hästarna
%% Diagram: Asset Diagram (SRIDE Analys)
%% Version: 1.0
```