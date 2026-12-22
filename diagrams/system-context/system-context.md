```mermaid
---
config:
  layout: elk
---

flowchart TB

    subgraph Users["Users (Externt)"]
        P(("Patient <br> A01"))
        IT["IT-Leverantör <br> A02, E-001"]
    end

    Internet["Internet <br> A03"]

    subgraph DMZ["DMZ (lägre tillit)"]
        PP["Patientportal <br> A04, E-002, E-006"]
        RP["Reverse Proxy/WAF <br> A05"]
    end

    subgraph ADM["Management network (begränsad åtkomst)"]
        ADMIN["Admin System <br> A11"]
    end

    subgraph TRS["MediNova – preliminär Trust Boundary"]
        ID["Identitetskontroll <br> A06 (AD/Entra ID, E-018)"]
        MAIL["Email <br> A07"]

        subgraph APP["Application services"]
            EHR["Electronic health records <br> A08"]
            PDR["Patient data repository <br> A09"]
            ACS["Appointment & care services <br> A10"]
        end

        subgraph DATA["Data and infrastructure"]
            DB["Databas <br> A12"]
            BS["Backup Storage <br> A13"]
            KMS["Key Management <br> A14"]
        end

        subgraph SEC["Security & Logging"]
            SIEM["Logging & Monitoring <br> A15"]
        end
    end

    %% Från internet till DMZ och vidare in
    P <--> Internet
    IT <--> Internet
    Internet <--> |F1 / TB-1| PP
    PP <--> RP
    RP <--> |F2 / TB-2| TRS

    %% Leverantör och admin
    IT <--> ADM
    ADM <--> |F4| APP

    %% Identitet
    P <--> |F10| ID
    IT <--> |F10| ID
    ID <--> |F3| MAIL
    ID --> ACS
    ID --> PDR

    %% Applikationer och data
    EHR <--> |F5| PDR
    PDR <--> |F6| ACS
    APP <--> |Läser och skriver data| DATA
    APP <--> |F8| BS
    DB --> BS
    BS <--> |F9| KMS
    DB <--> |F9| KMS

    %% Loggning
    SEC <--> |F7| APP
    SEC --> DATA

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
        Integration och data flows (DF) ligger under unknown U-006 i living documents.<br>
        Informationsluckan U-006 identifierades eftersom betaltjänsten inte finns representerad i E-008 (lärarens systemdiagram)."]
        TOKEN["U-010: Hur kontrollerar EHR (A08) att patientens token är äkta? <br>
        Inget flöde mellan A08 och Identitetskontroll (A06) visas i E-008."]
    end


%% Skapad av: Jesper Thomsen
%% Datum: 2026-12-10
%% Uppdaterad: 2026-12-22 (Sprint A, efter threat-analysen)
%% Projekt: MediNova – Team Hästarna
%% Diagram: Asset Diagram (STRIDE Analys)
%% Version: 1.1
```