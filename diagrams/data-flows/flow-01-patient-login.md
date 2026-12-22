# Flow 1 – Patient login

**Källa:** Data flows.pdf (flöde 1), MediNova Asset Diagram (A01–A16, F1–F10), klientens uppgifter (E-016–E-018). Ordningen Internet → Patientportal → WAF → internt nät följer referensmodellen.
**Syfte:** Analysbart dataflöde för STRIDE (16/12). Komponentnamn följer gruppens systemdiagram. [PU] = personuppgifter/hälsodata (känslig data).

```mermaid
flowchart LR
    subgraph EXT["Users (external) – ej betrodd"]
        A01["A01 Patient"]
    end

    subgraph NET["Internet A03 – opålitligt"]
        I["A03 Internet"]
    end

    subgraph DMZ["DMZ – lägre tillit"]
        A04["A04 Patientportal"]
        A05["A05 Reverse proxy / WAF"]
    end

    subgraph INT["Internal network – betrott"]
        A06["A06 Identitetskontroll<br/>(Entra ID för patienter, enligt klienten)"]
        DB[("Patientkonton<br/>(antagande: i Entra ID)")]
        A15["A15 Logging & Monitoring"]
    end

    A01 -- "1. Personnummer + lösenord (F1)" --> I
    I --> A04
    A04 -- "2. Authentication request" --> A05
    A05 -- "(F2 / F10)" --> A06
    A06 -- "3. Kontroll av credentials" --> DB
    DB -- "4. Verifieringsresultat" --> A06
    A06 -- "5. Authentication token (F10)" --> A05
    A05 --> A04
    A04 -- "6. Login confirmation (F1)" --> A01
    A06 -. "Inloggningshändelse (F7, antagande)" .-> A15

    classDef boundary stroke-dasharray: 6 4,stroke-width:2px;
    class EXT,NET,DMZ,INT boundary;
```

## Trust boundaries

| ID | Gräns | Korsas av | Varför tilliten ändras |
|---|---|---|---|
| TB-1 | Internet → DMZ | Steg 1 och 6 (F1) | Trafik från okända användare möter MediNovas första försvar. |
| TB-2 | DMZ → Internt nät | Steg 2 och 5 (F2/F10) | Portalen är exponerad mot internet, internt nät får inte lita blint på den. |
| TB-3 | Identitet ändras | Steg 5 | Patienten går från okänd till autentiserad (token skapas). |

## Fact / Assumption / Unknown

| Typ | Innehåll |
|---|---|
| Fact | Flödet och stegen 1–6 enligt Data flows.pdf. A06 hanterar login, MFA och tokens (F10). |
| Fact (klientens uppgift, inte kontrollerad) | Patienter loggar in med personnummer och lösenord, inget BankID (E-016). "Kom ihåg mig" gäller i 30 dagar (E-017). Patienter loggar in via Entra ID i molnet (E-018). |
| Assumption | Patientkontona ligger i Entra ID (A-012). A06 ritas i internt nät som i lärarens diagram, men Entra ID ligger i molnet enligt klienten. Inloggningar loggas till SIEM (F7). |
| Unknown | Finns någon annan MFA än BankID för patienter? Var lagras token? |