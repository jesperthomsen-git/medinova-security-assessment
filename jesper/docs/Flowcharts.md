# Flowchart för trustboundary Workshop 2 Vecka 1


## Patientens åtkomst till labbsvar
Övningsdiagram – ej verifierat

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


## Asset Diagram (STRIDE Analys) - E-008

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


    PP <--> RP
    DMZ <--> |F2| TRS

    IT --> ADM
    ADM <--> |F4| APP


    P <--> Internet
    IT <--> Internet


    ID <--> |F3| MAIL
    ID --> ACS
    ID --> PDR

    SEC --> DATA

    SEC <--> |F7| APP
    APP <--> |F8| BS
    BS <--> |F9| KMS
    DB <--> |F9| KMS
    P <--> |F10| ID
    IT <--> |F10| ID

    Internet["Internet"]

    %%Till DMZ
    Internet <--> |F1| DMZ

    EHR <--> |F5| PDR
    PDR <--> |F6| ACS

    DB --> BS


    subgraph DF["Data flows – Evidence E-008"]
        FLOWS["F1: Internet ↔ Patient portal<br>
        F2: DMZ ↔ Internal network<br>
        F3: Identity provider ↔ Email<br>
        F4: Supplier/Admin ↔ Internal network<br>
        F5: EHR ↔ Patient data repository<br>
        F6: Repository ↔ Appointment services<br>
        F7: Internal systems ↔ Logging & monitoring<br>
        F8: Internal systems ↔ Backup storage<br>
        F9: Key management ↔ Databases/Backups<br>
        F10: Users ↔ Identity provider"]
    end

    subgraph UNK["Unknowns"]
        PAYMENT["U-006: Externt betalsystem <br>
        Integration och data flows(DF) ligger under unknown U-006 i living documents.<br>
        Informationsluckan U-006 identifierades eftersom betaltjänsten inte finns representerad i E-008 (lärarens systemdiagram)."]
    end


%% Skapad av: Jesper Thomsen
%% Datum: 2026-12-10
%% Projekt: MediNova – Team Hästarna
%% Diagram: Asset Diagram (SRIDE Analys)
%% Version: 1.0
```