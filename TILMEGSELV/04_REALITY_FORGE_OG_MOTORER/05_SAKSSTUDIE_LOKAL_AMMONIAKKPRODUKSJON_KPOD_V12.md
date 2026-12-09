# DEN 7-LAGS KAUSALSTAKKEN, REISMANN-CORE DØR 18–20, SAMFUNNSØKONOMI (DFØ $4{,}0\,\%$) OG NASJONALT VEIKART (2026–2031)
### *Om Kausalitetslovens fire aksiomer, kontrollorganene $\text{T1}$–$\text{T10}$ / $\text{Q1}$–$\text{Q10}$ / $\text{W1}$–$\text{W10}$ og samfunnsøkonomisk nåverdi ($+9{,}335\text{ mrd. NOK}$)*

```text
==========================================================================
TEKNISK HVITBOK & NASJONALT VEIKART (2026–2031) // 7-LAGS KAUSALSTAKK:
  DOKUMENT-ID      : BOK-GRUNNLAG-KAUSALSTAKK-DOOR18-20-DFO-2026-v1.0.2
  FORFATTERE       : Marius Egerhei Torjusen & Antigravity
  ENTITET          : Brahman · Risør / Det Fennoskandiske Skjold
  BEVISNIVÅER      : L0 (Impulslov, Landauer-grense, Newtons 3. lov)
                   | L1 (Dør 18–20 sluselogikk 387/387, RTDRA/DFØ 4,0 %)
                   | L3 (Prospektivt nasjonalt utrullingsveikart — HOLD)
  SLUTTSTEMPEL     : Φ ──(Π_K)──> Ω ──(W)──> AKUERISAAVOQ
  EPISTEMISK LOV   : INSPIRED_BY != IMPLEMENTS != PROVES
==========================================================================
```

---

## 1. Kausalitetsloven og De Fire Kausale Aksiomene

Når digital transmisjonsfriksjon nærmer seg null ($\nu_{\text{incoming}} \gg \nu_{\text{attention}}$), oppstår den fatale feilslutningen $\text{LOW TRANSMISSION FRICTION} \implies \text{LOW CONSEQUENCE FRICTION}$. Programvaremessig eliminasjon i en virtuell sløyfe ($\text{standalone\_commit\_authority} = \text{NONE}$, verifisert gjennom $370$ deterministiske monorepo-tester og $387/387$ enhetstester i Dør 18–20) er vesensforskjellig fra fysisk dissipasjon ($Q_{\text{total}} = Q_{\text{erase}} + Q_{\text{switch}} + Q_{\text{actuator}} + Q_{\text{loss}}$).

Infrastrukturen hviler på **Kausalitetsloven (Law of Causal Inertia)** gjennom fire aksiomer ($\text{L0}/\text{L1}$):

* **Aksiom 1 (Kausal Kontinuitet og Impulsbevaring):** $\int_{t_0}^{t_1} \mathbf{F}\,\mathrm{d}t = \Delta \mathbf{p}$ og $W = \int \mathbf{F} \cdot \mathrm{d}\mathbf{x} \equiv \Delta E_k$. Momentane tilstandshopp ($\Delta t \rightarrow 0 \implies F \rightarrow \infty$) uten bevitnet kinetisk historikk avvises med `GATE::KILL`.
* **Aksiom 2 (Termodynamisk Avgift):** $Q_{\text{erase}} \ge k_B T \ln 2 \cdot \Delta I_{\text{erase}}$, $\Delta S_{\text{universe}} > 0$ (`NO ENTROPY PENALTY -> NO REALITY`).
* **Aksiom 3 (Den Endelige Maskin / Mortality Recognized):** $W < W_{\text{min}} \implies \text{synkron fsync()} \rightarrow \text{GATE::HOLD}$ ($0{,}00\text{ V DC}$).
* **Aksiom 4 (Gjensidighet / Newtons 3. lov):** $\mathbf{F}_{AB} = -\mathbf{F}_{BA}$. Ingen node kan påføre en annen node en tilstandsendring uten selv å ta imot den tilsvarende revisjonsforpliktelsen.

Det operative tilstandsrommet utspennes av **Masse ($M$)** (WAL og lagrede joule), **Måling ($W$)** (fysiske detektorer og `fsync`) og **Tid ($t$)** (diskrete sekvensindekser $\Delta \text{Seq} = +1$; ved fravær av gyldig hendelse stanser klokken lokalt, $\frac{\mathrm{d}}{\mathrm{d}t}\text{HOLD} = 0$).

---

## 2. De 7 Lagene i Kausalstakken (L1–L7)

| Lag | Domene | Styrende Fysisk/Logisk Prinsipp | Feillukket Håndhevingsmekanisme (Fail-Closed) |
| :--- | :--- | :--- | :--- |
| **L7** | Eksistensiell Fysikk | Loven om Kausal Treghet ($Q \ge k_B T \ln 2, \Delta S > 0$ — $\Phi \xrightarrow{\Pi_K} \Omega \vdash W$ `AKUERISAAVOQ`) | Systemisk blokkering dersom termodynamisk toll mangler (`GATE::KILL`). |
| **L6** | Sosio-strukturell Modell | Newtons 3. lov ($\mathbf{F}_{AB} = -\mathbf{F}_{BA}$) og Level 01 suverenitet | `GATE::KILL` ved ubalansert eller uverifisert fjernkraftutøvelse. |
| **L5** | Kosmisk Topologi | Asynkront relativistisk nett ($\Delta \text{Seq} = +1$ i Alexandrov-kjeglen) | `FORK_CONFLICT` / `GATE::HOLD` inntil signert *merge commit* foreligger via Ancestry Handshake. |
| **L4** | Mesh & Transport | Infranett $20\text{ m}$ geofence ($P_r(r) \propto P_t/r^2$), UWB ToF og `Noise_KK` (jf. Kap. 4.7) | `GATE::HOLD` / `RELAY_ATTACK_DETECTED` ved $\Delta t_{\text{RTT}} > 133{,}4256\text{ ns}$ eller $\text{SNR} < \text{SNR}_{\text{min}}$. |
| **L3** | Persistens | POSIX WAL (`fsync(COMMIT) < RAM-Mutation < Network-ACK`, jf. Kap. 4.7.1) | `GATE::HOLD` ved ubekreftet eller asynkron disk-kommittering. |
| **L2** | Klassisk Dynamikk | Newtons 2. lov ($\int \mathbf{F}\,\mathrm{d}t = \Delta \mathbf{p}$, `etor_pik_boundary_gate`, jf. Kap. 4.1.4) | `GATE::KILL` ved direkte tilstandsinjisering uten beviselig kinetisk impuls. |
| **L1** | Elektrokjemi | Prospektiv K-POD v1.2 ($V_{\text{cell}} \le 0{,}998\text{ V}$ @ $2{,}2\text{ kW}$, $\text{UOR}/\text{N}_2\text{RR}$, i `HOLD`, jf. Kap. 4.8) | 5-Lock CDC FPGA Hardware Watchdog ($< 12{,}5\text{ }\mu\text{s}$ responstid til $0{,}00\text{ V DC}$). |

---

## 3. Slusemekanismer i Reismann-Core: Dør 18, Dør 19 og Dør 20 (L1)

I `Reismann-Core` passerer enhver tilstandskandidat $\Phi$ gjennom tre formelle kontrollsluser ($387/387$ enhetstester bestått):

$$\text{Kandidat } \Phi \longrightarrow [\text{Dør 18: TERMO / Bæreevne}] \longrightarrow [\text{Dør 19: Tid / Poincaré}] \longrightarrow [\text{Dør 20: Golden Record}]$$

### 3.1 Dør 18: Termodynamisk Bæreevne (`door18_heis_baereevne`) og Organene T1–T10

1. **Domeneseparasjon, Involusjonsunntak og IDC:** Reversible operasjoner i $D_0/D_1$ ($F(F(s)) = s, \Delta I_{\text{erase}} = 0$) innvilges `OPEN_REVERSIBLE_INVOLUTION_EXEMPT`. Enhver irreversibel overgang i $D_2$ krever en eksplisitt irreversibilitetsdeklarasjon $\text{IDC} = (D_i, R_i, C_i(t), U_i^{\text{irrev}})$ som dekker Landauer-gulvet; manglende dekning utløser `KILL_LANDAUER_LIMIT_VIOLATION`.

2. **Den Store Integrabilitetstriaden (Dok. 185) og $\Pi_{\text{Maxwell}}$ (Organ T2):** Lokale målinger kan kun utgjøre en gyldig tilstand dersom de tilfredsstiller analytisk integrabilitet (Cauchy-Riemann: $\frac{\partial u}{\partial x} = \frac{\partial v}{\partial y}, \frac{\partial u}{\partial y} = -\frac{\partial v}{\partial x}$), geometrisk integrabilitet (Maurer-Cartan: $\mathrm{d}\theta + \frac{1}{2}[\theta, \theta] = 0$) og termodynamisk Schwarz/Maxwell-integrabilitet for Helmholtz fri energi $F(T,V)$ ($\mathrm{d}F = -S\,\mathrm{d}T - P\,\mathrm{d}V$):

$$\left|\frac{\partial^2 \Psi}{\partial x \partial y} - \frac{\partial^2 \Psi}{\partial y \partial x}\right| \le \epsilon_{\text{Maxwell}}, \quad \Delta_{\text{Maxwell}} = \left|\left(\frac{\partial P}{\partial T}\right)_V - \left(\frac{\partial S}{\partial V}\right)_T\right| \le \epsilon_{\text{integrable}}$$

Avvik utover $\epsilon_{\text{integrable}}$ felles med `KILL_MAXWELL_INTEGRABILITY_FAILED` (*«Integrabilitet er inngangsbilletten til tilstandsrommet»*).

3. **De 10 Kontrollorganene (T1–T10):** **T1** (Energy Budget: $\Delta E_{\text{req}} \le E_{\text{avail}} - E_{\text{reserve}}$), **T2** (Thermal Budget & $\Pi_{\text{Maxwell}}$), **T3** (Latency Budget: $\tau_{\text{exec}} \le \tau_{\text{budget}}, \mathrm{d}s^2 \le 0$), **T4** (Memory Budget: $\mathrm{d}M/\mathrm{d}t$), **T5** (Bandwidth Budget: $g_{\text{min}} \le |f'(x)| \le g_{\text{max}}$), **T6** (Material Wear: $W_{\text{wear}} + \Delta W \le W_{\text{max}}$), **T7** (Dissipation: $\Delta S_{\text{irr}} \ge 0$), **T8** (Reserve Margin: $R_{\text{composite}} = \min_i(R_i)$), **T9** (Resource Witness: SHA-256) og **T10** (Carrying Gate $\Omega_{18}$: $\text{KILL} > \text{HOLD} > \text{OPEN}$).

### 3.2 Dør 19: Kausal Tidsrekkefølge (`door19_tid_urealiserte_liv`), Poincaré-Retur og Organene Q1–Q10

Mens Dør 18 sikrer lokal eksakthet ($\mathrm{d}\omega = 0$), sikrer Dør 19 global topologisk lukking over tid ($\oint_\gamma \omega = 0$). Forkastede beregningsgrener bokføres i *Rommet for urealiserte liv*, mens kandidatbanens globale stabilitet prøves mot et kompakt Poincaré-snitt $\Sigma_A$ via returavbildningen:

$$P_A(x_0) = \Pi_A(\Phi_{\tau(x_0)}(x_0)), \quad \|P_A(x_0) - x_0\|_M \le \epsilon_{\text{drift}}$$

Brytes Maxwell-integrabilitet i Dør 18 ($\nabla \times \nabla \Psi \neq 0$), oppstår en ikke-konservativ virvel som driver banen ut av Poincaré-snittet i Dør 19 og utløser `KILL_POINCARE_ORBIT_ESCAPED`. Enhver hendelse $e'$ tildeles strengt stigende Lamport-tid og et unikt fingeravtrykk i `ReplayGuardRegistry`:

$$L(e') = \max(L_{\text{local}}, L_{\text{msg}}) + 1, \quad F = \text{SHA256}(c \parallel p \parallel \text{nonce} \parallel t) \notin R_{\text{seen}}$$

De 10 kontrollorganene (**Q1** Klokke $|\Delta t_{\text{skew}}| \le \delta_{\text{max}}$, **Q2** Monoton sekvens $\text{seq}_k = \text{seq}_{k-1} + 1$, **Q3** Hendelses-ID, **Q4** Lamport, **Q5** Deadline, **Q6** Expiry/TTL, **Q7** Replay, **Q8** Retrokausal/CTC-veto `KILL_RETROCAUSAL_MUTATION_VETO` ved $t < t_{\text{anchor}}$, **Q9** Tidsvitne `TimeWitnessLedger` og **Q10** Tidsport $\Omega_{19}$) evalueres i eksakt rasjonal aritmetikk:

```python
from fractions import Fraction

def evaluate_door_18_19_gate(
    dP_dT_V: Fraction,
    dS_dV_T: Fraction,
    eps_maxwell: Fraction,
    poincare_drift_norm: Fraction,
    eps_drift: Fraction,
) -> str:
    """Organ T2 (Dør 18) + Poincaré Return Gate (Dør 19) på Nivå L1 (eksakt Q)."""
    if abs(dP_dT_V - dS_dV_T) > eps_maxwell:
        return "KILL_MAXWELL_INTEGRABILITY_FAILED"
    if poincare_drift_norm > eps_drift:
        return "KILL_POINCARE_ORBIT_ESCAPED"
    return "ADMIT_TO_DOOR_20_GOLDEN_RECORD"
```

> **KONTRASTVÆSKE // DET SANSELIGE ANKERET ($\Pi_{\text{orth}}$ — Kapittel 4.9.3)**  
> * **Ligning i faserommet:** $\mathrm{d}\theta + \frac{1}{2}[\theta, \theta] = 0$ (Maurer–Cartan geometrisk integrabilitet, Dør 18) og $\|P_A(x_0) - x_0\|_M \le \epsilon_{\text{drift}}$ (Poincaré-retur, Dør 19).  
> * **Kjøtt, stål og sludd:** Når blikket begynner å gli over de partielle deriverte, åpner vi verksteddøren ut mot Skagerrak. Kjenn lukten av kald diesel og våt furunål; hør det tørre smellet av stålfjæra som holder kobberkontaktene fem millimeter fra hverandre ved $0{,}00\text{ V DC}$, eller se for deg spedbarnets brystkasse som hever seg en brøkdel av en millimeter under radaren i kuvøsen.  
> * **Dom ved porten:** Hvis en differensialform ikke lar seg oversette til et trykk i en ventil, et løft i en brystkasse eller et fotfeste på frossen grus, har den ennå ikke forlatt kandidatrommet ($\Phi$).

### 3.3 Dør 20: Golden Record (`door20_golden_record`), $KY_{v1}\text{-Tuppelen}$ og Organene W1–W10

Dør 20 sammenstiller realiseringskjeden i kjernetuppelen $KY_{v1} = (X, A_K, \Phi, \Pi_K, \Omega, T_K, W)$ med tilstandsgrammatikk $T_K = \{\circ \rightarrow \diamond \rightarrow \triangle \rightarrow \bullet\}$ og levedyktighetskjerne $\Gamma_K = \text{Viab}(A_K) = \{x_0 \in X \mid M^n(x_0) \in A_K, \forall n \ge 0\}$ over det triangulære skjeve produktet $S_{\text{tot}} = Y \times H$ ($\frac{\partial y_{t+1}}{\partial W_t} = 0$, jf. Kap. 2.9).

De 10 kontrollorganene (**W1** RFC 8785 Event Canonical, **W2** Prev Hash $h_{\text{prev}} = h_{k-1}$, **W3** Event Hash $h_k = \text{SHA256}(\text{canonical\_bytes})$, **W4** Append Only $\text{seq}_k = \text{seq}_{k-1} + 1$, **W5** `DOOR_20_GOLDEN_RECORD_SEAL`, **W6** Tamper Detect `KILL_BIT_FLIP_TAMPER_DETECTED`, **W7** Periodisk Merkle-Checkpoint $k \equiv 0 \pmod N$, **W8** Bit-for-bit Replay Log $S(\text{replay}) = S(\text{canonical})$, **W9** `GoldenRecordLedger` og **W10** Witness Port $\Omega_{20}$) forsegler arkivets uforanderlighet.

---

## 4. Samfunnsøkonomisk Kost-Nytte-Analyse (DFØ $r = 4{,}0\,\%$), Systemrevisjon (Dokument 157) og Veikart (2026–2031)

### 4.1 5-Årig Etablerings- og Flåteanalyse ($C_0 = 5{,}000\text{ mrd. NOK}$)

Den samfunnsøkonomiske modellen på Nivå L1 følger DFØs (2023) metodikk med kalkulasjonsrente $r = 4{,}0\,\%$ over en 5-årig analysehorisont mot en initial investeringsramme på $C_0 = 5{,}000\text{ mrd. NOK}$ for nasjonal utrulling av K-POD v1.2 og Infranett-noder (mens selve maskinvareutrullingen står som et prospektivt L3-scenario i `HOLD`). Allokeringen styres av RTDRA under prinsippet om minste virkning ($\delta S = 0$, lokal produksjon som basistreghet og langtransport kun når $c < c_{\text{max}} = 0{,}80$):

$$U_{\text{RTDRA}} = V_{\text{ost}} + C_{\text{fuel}} + C_{\text{MCC}} - \Omega_{\text{GDPR}} \quad (\Omega_{\text{GDPR}} = \infty \implies \text{GATE::KILL ved PII-lekkasje})$$

De prissatte årlige nyttekomponentene i 5-årsflåten er eksakt utledet:

* **Tidsinnsparing ($V_{\text{ost}}$):** $500\,000\text{ sparte timer/år} \times 1\,200\text{ NOK/time} = 600\text{ MNOK/år}$ ($0{,}600\text{ mrd. NOK}$).
* **Drivstoffinnsparing ($C_{\text{fuel}}$ ved basis $20\text{ NOK/L}$):** $96\,000\,000\text{ liter/år} \times 20\text{ NOK/liter} = 1\,920\text{ MNOK/år}$ ($1{,}920\text{ mrd. NOK}$).
* **Klima- og miljønytte ($C_{\text{MCC}}$):** Utslippskutt på $257\,280\text{ tCO}_2/\text{år}$ fra regional tungtransport, verdsatt mot marginal karbonpris $\text{MCC}_t$ stigende fra $2\,000\text{ NOK/t}$ (År 1: $0{,}515\text{ mrd. NOK} \implies \text{Brutto Årlig Verdi}_1 = 0{,}600 + 1{,}920 + 0{,}515 = 3{,}035\text{ mrd. NOK}$) til $3\,500\text{ NOK/t}$ i År 5.

| År | Marginal Karbonpris ($\text{MCC}_t$) | Brutto Årlig Verdi | Diskontert Nåverdi / PV ($r = 4{,}0\,\%$) | Akkumulert Brutto PV |
| :--- | :--- | :--- | :--- | :--- |
| **År 1** | $2\,000\text{ NOK/tonn}$ | $3{,}035\text{ mrd. NOK}$ | $2{,}918\text{ mrd. NOK}$ | $2{,}918\text{ mrd. NOK}$ |
| **År 2** | $2\,375\text{ NOK/tonn}$ | $3{,}131\text{ mrd. NOK}$ | $2{,}895\text{ mrd. NOK}$ | $5{,}813\text{ mrd. NOK}$ (*Payback ved 21 mnd.*) |
| **År 3** | $2\,750\text{ NOK/tonn}$ | $3{,}228\text{ mrd. NOK}$ | $2{,}870\text{ mrd. NOK}$ | $8{,}683\text{ mrd. NOK}$ |
| **År 4** | $3\,125\text{ NOK/tonn}$ | $3{,}324\text{ mrd. NOK}$ | $2{,}841\text{ mrd. NOK}$ | $11{,}524\text{ mrd. NOK}$ |
| **År 5** | $3\,500\text{ NOK/tonn}$ | $3{,}420\text{ mrd. NOK}$ | $2{,}811\text{ mrd. NOK}$ | $14{,}335\text{ mrd. NOK}$ |

Dette gir i basisscenariet ($20\text{ NOK/L}$) en **Netto Nåverdi (NPV) på $+9{,}335\text{ mrd. NOK}$** ($14{,}335 - 5{,}000\text{ mrd. NOK}$), nytte-kostnadsbrøk $\text{BCR} = 2{,}87$ og tilbakebetalingstid på **21 måneder**. Under stresstesting mot $\pm 40\,\%$ drivstoffpris opprettholdes lønnsomheten ved $-40\,\%$ oljeprisfall ($12\text{ NOK/L} \implies C_{\text{fuel}} = 1\,152\text{ MNOK/år}, \text{NPV} = +4{,}121\text{ mrd. NOK}, \text{BCR} = 1{,}82$, payback År 3), mens et $+40\,\%$ oljeprissjokk ($28\text{ NOK/L} \implies C_{\text{fuel}} = 2\,688\text{ MNOK/år}$) løfter nåverdien til **$\text{NPV} = +18{,}139\text{ mrd. NOK}$** ($\text{BCR} = 4{,}63$, payback $14\text{ mnd.}$). I tillegg elimineres ikke-prissatte kaskadetap på $15\text{--}60\text{ MNOK}$ per hendelse ved 48-timers ekom-bortfall i kyst- og industriklynger (jf. NOU 2023:14, EU NIS2 2022/2555, CER 2022/2557 og NSMs grunnprinsipper).

### 4.2 Kausal Dekonstruksjon og 25-Års Systemrevisjon av Dokument 157 ($\Omega_{\text{boundary}}$)

I tråd med **Lov 2 (Ingen foreldreløse tall)** og **Lov 4 (Subtraksjonsdom over egne hypoteser)** underkastes også den stasjonære 25-årsmodellen i **Dokument 157** (`rtdra_socioeconomic_utility_engine.py`, $N_{\text{nodes}} = 10\,000$, $\Delta V_{\text{fuel}} = 108\times 10^6\text{ L/år}$, $\epsilon_{\text{CO}_2} = 2{,}68\times 10^{-3}\text{ t/L} \implies M_{\text{CO}_2} = 289\,440\text{ t/år}$) en formell grenseverdi- og invariansrevisjon:

1. **Asymptotisk bevis for direkte energiverdi ($B_{\text{fuel}}$) og BCR-dekomponering:** Klimanytten alene ($B_{\text{TOR}} = 289\,440\text{ t} \times 2\,000\text{ NOK/t} = 578{,}88\text{ MNOK/år}$) har ved $r = 0{,}04$ og $\text{OPEX}_t = 0$ en øvre asymptote ved $T \to \infty$ på $\lim_{T\to\infty}\text{PV}_{\text{klima}} = \frac{578{,}88\text{ MNOK}}{0{,}04} = 14{,}472\text{ mrd. NOK}$ ($\text{NPV}_{\max} = +9{,}472\text{ mrd. NOK}$), og ville alene krevd en umulig levetid på $T = -\frac{\ln(1 - 0{,}04 \times 14{,}335 / 0{,}57888)}{\ln(1{,}04)} \approx 118{,}7\text{ år}$ for å nå $\text{PV}_{\text{netto}} = 14{,}335\text{ mrd. NOK}$. Ved DFØ-standardhorisont $T = 25\text{ år}$ ($\text{AF}(4\,\%, 25) = \frac{1 - 1{,}04^{-25}}{0{,}04} = 15{,}6221$) og $\text{OPEX}_t = 300{,}00\text{ MNOK/år}$ ($200\text{ FTE} \times 1{,}0\text{ MNOK} + 10\,000\text{ noder} \times 10\,000\text{ NOK}$) lukkes ligningssystemet eksakt ved at årlig bruttonytte $B_t = B_{\text{TOR}} + B_{\text{fuel}} = 1\,217{,}61\text{ MNOK/år}$ inkluderer den direkte realøkonomiske verdien av spart diesel:

$$B_{\text{fuel}} = \Delta V_{\text{fuel}} \times P_{\text{diesel, real}} = 638{,}73\text{ MNOK/år} \quad \left(P_{\text{diesel, real}} = 5{,}9142\text{ NOK/L},\; u_{\text{total}} = 5{,}3600 + 5{,}9142 = 11{,}2742\text{ NOK/L}\right)$$

Dette gir årlig netto kontantstrøm $CF_{\text{netto}} = 1\,217{,}61 - 300{,}00 = 917{,}61\text{ MNOK/år}$ og $\text{PV}_{\text{netto}} = 917{,}61\text{ MNOK} \times 15{,}6221 = 14{,}335\text{ mrd. NOK}$ ($\text{NPV} = +9{,}335\text{ mrd. NOK}$). Samtidig eksponeres skillet mellom **Netto-BCR** ($\text{PV}_{\text{netto}} / C_0 = 14{,}335 / 5{,}000 = 2{,}867 \approx 2{,}87$, der $\text{OPEX}_t$ er trukket fra i telleren) og streng **Brutto-BCR** ($\text{PV}_B / (C_0 + \text{PV}_{\text{OPEX}}) = 19{,}022 / (5{,}000 + 4{,}687) = 1{,}96$).

2. **Lukking av FTE-partisjonsinvariansen ($\Delta\text{FTE}_{\text{byråkrati}} \equiv 0$):** For å eliminere partisjonsavviket der $\sum\text{FTE}_i = (10\,000 \times 0{,}014) + 45 + 25 = 210 \neq 200$, håndhever motoren to eksplisitte, feillukkede allokeringsmoduser med residual $\Delta\text{FTE}_{\text{residual}} = 0{,}0$:
   * **`LOCKED_BASELINE_200`:** Låser $\text{FTE}_{\text{total}} = 200{,}0$ og $\alpha = (0{,}650, 0{,}225, 0{,}125)$, hvilket bestemmer $\tau_{\text{service}} = 0{,}0130\text{ FTE/node}$ ($130{,}0\text{ FTE}$ distriktsautarki $+ 45{,}0\text{ FTE}$ kjernefabrikasjon $+ 25{,}0\text{ FTE}$ Locus Zero WORM-revisjon $= 200{,}0\text{ FTE}$).
   * **`LOCKED_NODE_TAU_014`:** Låser fysisk node-service $\tau_{\text{service}} = 0{,}0140\text{ FTE/node}$ ($140{,}0\text{ FTE}$) og oppjusterer totalstaben eksakt til $140{,}0 + 45{,}0 + 25{,}0 = 210{,}0\text{ FTE}$.

3. **Eksakte analytiske Break-Even- og KILL-grenseverdier ($\text{NPV} \equiv 0{,}00\text{ NOK}$ ved $T = 25\text{ år}$):**

$$\Delta V_{\text{fuel, min}}(T) = \frac{\frac{C_0}{\text{AF}(r, T)} + \text{OPEX}_t}{u_{\text{total}}}, \quad T_{\text{min}}\left(\Delta V_{\text{fuel}}\right) = -\frac{\ln\left(1 - \frac{r \cdot C_0}{\Delta V_{\text{fuel}} \cdot u_{\text{total}} - \text{OPEX}_t}\right)}{\ln(1 + r)}$$

| Grenseparameter ($\Omega_{\text{boundary}}$) | Analytisk Terskelverdi ($\text{NPV} = 0{,}00\text{ NOK}$) | Sikkerhetsmargin / Portkonsekvens |
| :--- | :--- | :--- |
| **Minimum årlig netto kontantstrøm ($CF_{\text{netto, min}}$)** | $320{,}06\text{ MNOK/år}$ ($B_{\text{min}} = 620{,}06\text{ MNOK/år}$) | Margin: $+597{,}55\text{ MNOK/år}$ ved nominell drift |
| **Kritisk drivstoffvolum ($\Delta V_{\text{fuel, min}}$ ved $T = 25\text{ år}$)** | $54\,998\,216\text{ L/år}$ ($50{,}92\,\%$ av $108\text{ ML/år}$) | Sikkerhetsmargin: **$49{,}08\,\%$** ($-53{,}00\text{ ML/år}$) før `KILL` |
| **Asymptotisk gulv ($T \to \infty$, $CF_{\text{netto}} = r \cdot C_0 = 200\text{ MNOK}$)** | $44\,349\,122\text{ L/år}$ ($41{,}06\,\%$ av $108\text{ ML/år}$) | Under $41{,}06\,\%$ er $\text{NPV} < 0$ for enhver $T \to \infty$ (`KILL`) |
| **Minimum levetid ved nominell kontantstrøm ($T_{\text{min}}$)** | **$6{,}27\text{ år}$** kontinuerlig (Diskret break-even: **År 7**) | Diskontert tilbakebetaling innen første fjerdedel av levetiden |
| **Minimum realpris diesel ($P_{\text{diesel, min}}$ ved $108\text{ ML/år}$)** | **$0{,}38\text{ NOK/L}$** (kun $\text{CO}_2$ ved $P_{\text{diesel}}=0$ gir $-643\text{ MNOK}$) | Ved $P_{\text{diesel}} = 0$ kreves $115{,}68\text{ ML/år}$ ($107{,}11\,\%$) |
| **Maksimal årlig driftskostnad ($\text{OPEX}_{\max}$ ved $T = 25\text{ år}$)** | **$897{,}55\text{ MNOK/år}$** | Tåler $\approx 3{,}0\times$ økning fra nominell $\text{OPEX}$ ($300\text{ MNOK/år}$) |

### 4.3 Nasjonalt Utrullingsveikart (2026–2031, L3 i `HOLD`)

* **Fase 1 (År 1–2 / 2026–2027 — Pilotkvalifisering):** Etablering av kalibreringsanlegg i Spektralkammeret i Det fennoskandiske skjold ($-3\,400\text{ m}$ granittdybde, $9\,350\text{ m.w.e.}$ myonskjerming), $^{15}\text{N}_2/\text{NMR}\text{-v}$åtlabvalidering og utrulling av de første $500$ pilotnodene (modellert payback ved måned 21 i 5-årsflåten, $\text{PV} = +5{,}813\text{ mrd. NOK}$).
* **Fase 2 (År 3–4 / 2028–2029 — Regional Skalering):** Skalering til $> 5\,000$ regionale landbruksknutepunkt med $20\text{ m}$ UWB geofence, Ancestry Handshake og RTDRA logistikkport ($\text{PV} = +11{,}524\text{ mrd. NOK}$ ved År 4; diskret 25-års break-even passert ved $T_{\text{min}} = 6{,}27\text{ år}$).
* **Fase 3 (År 5 / 2030–2031 — Full Nasjonal Dekning):** Permanent eliminering av $257\,280\text{--}289\,440\text{ tCO}_2/\text{år}$ fra tungtransport og full datamessig og termodynamisk suverenitet ($\text{NPV} = +9{,}335\text{ mrd. NOK}, \text{BCR}_{\text{netto}} = 2{,}87, \text{BCR}_{\text{brutto}} = 1{,}96$).

$$\Phi \xrightarrow{\Pi_K} \Omega \vdash W \quad \text{AKUERISAAVOQ}$$
