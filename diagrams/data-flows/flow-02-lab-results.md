# Flow 2 – Patient views laboratory results

**Källa:** Data flows.pdf (flöde 2), MediNova Asset Diagram (A01–A16, F1–F10). Ordningen Internet → Patientportal → WAF → internt nät följer referensmodellen.
**Syfte:** Analysbart dataflöde för STRIDE (16/12). Komponentnamn följer gruppens systemdiagram. [PU] = personuppgifter/hälsodata (känslig data).

```mermaid
flowchart LR
    subgraph EXT["Users (external) – ej betrodd"]
        A01["A01 Patient<br/>(inloggad, har token)"]
    end

    subgraph NET["Internet A03 – opålitligt"]
        I["A03 Internet"]
    end

    subgraph DMZ["DMZ – lägre tillit"]
        A04["A04 Patientportal"]
        A05["A05 Reverse proxy / WAF"]
    end

    subgraph INT["Internal network – betrott"]
        A08["A08 Electronic health records"]
        AUTHZ{"Authorisation:<br/>får patienten se<br/>just dessa svar?<br/>(UNKNOWN var)"}
        A12[("A12 Databas")]
        A15["A15 Logging & Monitoring"]
    end

    A01 -- "1. Request labbsvar + token (F1)" --> I
    I --> A04
    A04 -- "2. Request till EHR" --> A05
    A05 -- "(F2)" --> A08
    A08 --> AUTHZ
    AUTHZ -- "3. Hämta labbinfo" --> A12
    A12 -- "4. Labbsvar [PU]" --> A08
    A08 -- "5. Labbsvar [PU] (F2)" --> A05
    A05 --> A04
    A04 -- "6. Visar labbsvar [PU] (F1)" --> A01
    A08 -. "Åtkomsthändelse (F7, antagande)" .-> A15

    classDef boundary stroke-dasharray: 6 4,stroke-width:2px;
    classDef unknown fill:#fff3cd,stroke:#d39e00;
    class EXT,NET,DMZ,INT boundary;
    class AUTHZ unknown;
```

## Trust boundaries

| ID | Gräns | Korsas av | Varför tilliten ändras |
|---|---|---|---|
| TB-1 | Internet → DMZ | Steg 1 och 6 (F1) | Request från internet, svaret innehåller känslig hälsodata. |
| TB-2 | DMZ → Internt nät | Steg 2 och 5 (F2) | Portalen skickar en request med patientens identitet in till EHR. |
| TB-4 | Authorisation | Mellan steg 2 och 3 | Här ska det avgöras om patienten får se just denna post. |

## Fact / Assumption / Unknown

| Typ | Innehåll |
|---|---|
| Fact | Stegen 1–6 enligt Data flows.pdf. Labbsvar hämtas via EHR (A08) från en databas. |
| Assumption | Databasen är A12. Åtkomst loggas till SIEM (F7). Patient-ID skickas med i requesten. |
| Unknown | Var sker authorisation (portal, A08 eller annat)? Hur verifierar A08 att token är äkta (inget flöde till A06 visas)? |