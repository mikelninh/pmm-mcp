# Geldstrom-Watch: Bundeshaushalt 2026 — Was der Rechnungshof als „Leben über die Verhältnisse" kritisiert

**Datum:** 2026-09-03 | **Quelle für Bürger:** Bundesrechnungshof, Tagesschau, ZEIT, BR24

---

## 1. Bundeshaushalt 2026: „Fast jeder dritte Euro auf Pump"

**Was:** Der Bundesrechnungshof (BRH) warnt im Juni 2026 öffentlich davor, dass Deutschland sich strukturell über seine Verhältnisse lebe. Im Bundeshaushalt 2026 und den Sondervermögen seien insgesamt fast 33 % aller Ausgaben kreditfinanziert. Das Kabinett plant laut BRH 850 Milliarden Euro neue Schulden von 2025 bis 2029.

**Wie viel Geld:** 
- Gesamtausgaben (inkl. Sondervermögen): ~ 630 Mrd. EUR 2026
- Davon kreditfinanziert: ~ 174 Mrd. EUR (knapp jeder dritte Euro)
- Geplante Neuverschuldung 2025–2029: > 800 – 850 Mrd. EUR
- Gesamtverschuldung des Bundes bis 2029 (Prognose): 2,7 Billionen EUR
- Zinsausgaben 2029 voraussichtlich: > 66 Mrd. EUR (Vervierfachung gegenüber 2025)

**Welches Ministerium:** Finanzministerium (Finanztag), zuständig: Bundesminister Lars Klingbeil (SPD)

**Warum das wichtig ist:** Jeder Euro, der auf Kredit läuft, muss später mit Zinsen zurückgezahlt werden — das schränkt den Spielraum für Schulen, Pflege, Infrastruktur und Verteidigung ein. Der Rechnungshof warnt vor einer „gefährlichen Verschuldungsdynamik".

**Quellen:**
- [Bundesrechnungshof: Bundeshaushalt 2026 unter der Lupe (14.11.2025)](https://www.bundesrechnungshof.de/SharedDocs/Kurzmeldungen/DE/2025/einzelplananalyse_2026/epa-2026-kurzmeldung.html)
- [ZEIT: Bundeshaushalt — Bundesrechnungshof warnt vor gefährlicher Verschuldungsdynamik (April 2026)](https://www.zeit.de/wirtschaft/2026-04/bundesrechnungshof-schulden-kay-scheller-bundeshaushalt)
- [BR24: Bundesrechnungshof: Deutschland lebt über seine Verhältnisse](https://www.br.de/nachrichten/deutschland-welt/bundesrechnungshof-deutschland-lebt-ueber-seine-verhaeltnisse,Ux4dddJ)

**Tool-Mapping (pmm-mcp):** `get_budget(year=2026, item="total_debt")` / `anomaly_detection(side_effect="debt_spiral")`

---

## 2. Zinsausgaben explodieren: 30 Mrd. → 66 Mrd. EUR bis 2029

**Was:** Die Zinszahlungen für den Staatsverschuldeten Berg steigen rapide an. 2025 betragen die Zinsausgaben im Bundeshaushalt 30,24 Mrd. EUR. Nach Plan des Finanzministeriums werden sie bis 2029 auf über 66 Mrd. EUR ansteigen — eine Verdopplung in vier Jahren.

**Wie viel Geld:** +35 Mrd. EUR Mehr ausgaben für Zinsen bis 2029 im Vergleich zu 2025. Das ist mehr als die gesamten jährlichen Ausgaben des Bundes für einen Bereich wie z.B. Umweltschutz (Einzelplan 16) oder den Bundesrat (Einzelplan 03).

**Welches Ministerium:** Finanzministerium / Bundesschuld (Einzelplan 32)

**Warum das wichtig ist:** Zinsen sind Ausgaben, die keine Gegenleistung bringen — sie verschlingt Geld, das sonst für bildung, infra, gesundheit, verteidigung könnte. Der BRH sagt explizit: „in der mittleren Frist wird ein ganz erheblicher Anteil des Haushalts für Zinslasten gebunden sein".

**Quellen:**
- [Bundesrechnungshof: Einzelplananalyse 2026 (14.11.2025)](https://www.bundesrechnungshof.de/SharedDocs/Kurzmeldungen/DE/2025/einzelplananalyse_2026/epa-2026-kurzmeldung.html)
- [ZEIT: Scheller warnt vor Verschuldungsdynamik (April 2026)](https://www.zeit.de/wirtschaft/2026-04/bundesrechnungshof-schulden-kay-scheller-bundeshaushalt)
- [Tagesschau: Kritik des Rechnungshofs — „Der Bund lebt über seine Verhältnisse" (17.09.2025)](https://www.tagesschau.de/inland/innenpolitik/bundesrechnungshof-gutachten-etat-2026-100.html)

**Tool-Mapping (pmm-mcp):** `get_budget(year=2026, item="interest_payments")` / `anomaly_detection(pattern="interest_rate_trap")`

---

## 3. Strukturelle Schieflage: Steigende Personalausgaben, sinkende Investitionen

**Was:** Der BRH stellt in seiner Analyse des Haushaltsentwurfs 2026 fest: In fast allen Ressorts steigen die Personalausgaben, während die Investitionen im Vergleich zu 2025 insgesamt zurückgehen. Das führt zu einer wachsenden strukturellen Schieflage — der Bund zahlt mehr für laufende Kosten und weniger für Zukunftsinvestitionen.

**Wie viel Geld:** Investitionen 2026: 58,3 Mrd. EUR (Laut ZDF — https://www.zdfheute.de/politik/deutschland/haushalt-2026-einigung-deutschland-100.html). Das sind zwar Rekordinvestitionen im Kernhaushalt, aber der Anteil an den Gesamtausgaben sinkt. Personalausgaben steigen in „nahezu allen Ressorts".

**Welche Ministerien:** Alle Ressorts betroffen — insbesondere BMAS (Soziales — Einzelplan 11), BMI (Innern — Einzelplan 06), BMVg (Verteidigung — Einzelplan 14)

**Warum das wichtig ist:** Wenn der Staat nur die Rechnung für heute bezahlt, aber kaum in die Zukunft investiert, wird das Land auf Dauer ärmer und anfälliger. Der BRH fordert explizit: „Vorrang von Investitionen gegenüber konsumtiven Ausgaben".

**Quellen:**
- [Bundesrechnungshof: Einzelplananalyse 2026 (14.11.2025) — Analyse zur Lage der Bundesfinanzen](https://www.bundesrechnungshof.de/SharedDocs/Kurzmeldungen/DE/2025/einzelplananalyse_2026/epa-2026-kurzmeldung.html)
- [ZDFheute: Haushalt 2026 steht — mit noch mehr Schulden](https://www.zdfheute.de/politik/deutschland/haushalt-2026-einigung-deutschland-100.html)

**Tool-Mapping (pmm-mcp):** `get_budget(year=2026, ministry="BMAS", item="personnel")` / `anomaly_detection(pattern="investment_decline")`

---

## 4. Sondervermögen: 200-Milliarden-Paket und Verteidigungs-Sondervermögen laufen „neben" dem Haushalt

**Was:** Der BRH kritisiert bereits 2024/2025 scharf, dass mit dem 200-Milliarden-Paket (Mobilisierung) und dem Verteidigungs-Sondervermögen (Sondervermögen Bundeswehr) neue Sondervermögen neben dem Bundeshaushalt entstehen — ohne die gleiche demokratische Kontrolle wie im Kernhaushalt. Die Haushaltsplanung werde dadurch weniger transparent.

**Wie viel Geld:** 
- Sondervermögen für Verteidigung: 100 Mrd. EUR (aufgebaut über Jahre)
- 200-Milliarden-Paket (Wirtschaftlichkeits- und Investitionsoffensive): 200 Mrd. EUR
- Zusammen sind das zusätzliche Ausgabenkanäle jenseits des Kernhaushalts

**Welches Ministerium:** BMVg (Verteidigung — Einzelplan 14), BMWK (Wirtschaft — Einzelplan 09)

**Warum das wichtig ist:** Wenn Milliarden parallele Haushaltskanäle existieren, ist es für Bürger schwerer nachzuvollziehen, wo ihr Geld wirklich hingelegt wird. Der BRH forderte bereits 2024 „Kritik ohne Konsequenz" — die Praxis setzt sich fort.

**Quellen:**
- [Tagesschau: Rechnungshof zu 200-Milliarden-Paket: Kritik ohne Konsequenz](https://www.tagesschau.de/inland/innenpolitik/bundesrechnungshof-abwehrschirm-103.html)
- [ZEIT: Sondervermögen zur Modernisierung der Infrastruktur sowie für Verteidigung laufen außerhalb des Kernhaushalts (April 2026)](https://www.zeit.de/wirtschaft/2026-04/bundesrechnungshof-schulden-kay-scheller-bundeshaushalt)

**Tool-Mapping (pmm-mcp):** `get_budget(year=2026, item="sonderevmoegen_total")` / `anomaly_detection(pattern="off_budget_funding")`

---

## 5. Lückenvorhersage 2027: 34-Milliarden-Lücke schon jetzt offen

**Was:** Der Tagesschau berichtet (Dez 2025), dass Union und SPD bereits jetzt große Sorgen für das Haushaltsjahr 2027 haben. In der Planung klafft eine Lücke von rund 34 Milliarden Euro. Klingbeil hat alle Ministerien zum Sparen aufgerufen.

**Wie viel Geld:** 34 Mrd. EUR Haushaltslücke 2027 (geplant, noch nicht geschlossen)

**Welche Ministerien:** Alle — Ministerien sollen Einsparungen einreichen; SPD und Union sorgen sich

**Warum das wichtig ist:** Wenn schon im Voraus eine Milliardenlücke für 2027 offen ist, deutet das darauf hin, dass der Haushalt 2026 weiter auf Krediten und Schulden aufbaut und die strukturelle Problematik ungelöst bleibt.

**Quellen:**
- [Tagesschau: Kritik des Rechnungshofs — „Der Bund lebt über seine Verhältnisse" (17.09.2025)](https://www.tagesschau.de/inland/innenpolitik/bundesrechnungshof-gutachten-etat-2026-100.html) — Abschnitt „Beratungen für 2026 stehen bevor"

---

## Zusammenfassung

| Kennzahl | Wert |
|-----------|------|
| Gesamtausgaben Bundeshaushalt 2026 (in Kern + SV) | ~ 630 Mrd. EUR |
| Kreditfinanzierter Anteil | ~ 33 % (knapp jeder 3. Euro) |
| Neuverschuldung 2025–2029 (geplant) | > 800–850 Mrd. EUR |
| Gesamtverschuldung Bund bis 2029 (Prognose) | 2,7 Bio. EUR |
| Zinsausgaben 2025 | 30,24 Mrd. EUR |
| Zinsausgaben 2029 (Plan) | > 66 Mrd. EUR |
| Investitionen 2026 (Kernetat) | 58,3 Mrd. EUR |
| Lücke 2027 (schon jetzt bekannt) | ca. 34 Mrd. EUR |

---

### EN

**Headline:** Bundesrechnungshof warns: Germany living beyond its means — 1 in 3 euros financed by debt in 2026 budget

- **What changed:** The Federal Court of Audit publicly warned that the federal budget for 2026 and associated special funds is financing nearly one-third of all spending through debt — a structural departure from sustainable fiscal policy. The Court projects total federal debt rising to 2.7 trillion EUR by 2029, with interest payments alone reaching over 66 billion EUR annually. Existing special funds (defense, infrastructure) operate outside the core budget, reducing transparency.

- **Why:** The government is funding ongoing expenditure (especially personnel costs) through new borrowing rather than current revenues, creating a debt spiral. Every euro borrowed today costs interest tomorrow — interest payments will double within four years — reducing fiscal space for schools, healthcare, infrastructure, and defense. The Court of Audit explicitly warns of a „dangerous debt dynamics."

- **Effective:** The 2026 budget has been approved by the Bundestag. The debt trajectory is baked into the financial plan covering 2025–2029. The structural gap for 2027 (estimated 34 billion EUR shortfall) is already known.

- **Deadline:** Immediate — the debt spiral is an ongoing structural problem. The Court of Audit urged the government to act now on expenditure consolidation and subsidy review.

- **Who's affected:** All German taxpayers; future generations who will bear the debt service burden; budget oversight bodies that lose transparency due to off-budget special funds.

- **How:** New borrowing 2026: ~174 billion EUR (core budget + special funds). Planned new debt 2025–2029: >800–850 billion EUR. Interest payments rising from 30.2 billion EUR (2025) to over 66 billion EUR (2029). Personnel spending rising in nearly all ministries; investment spending share decreasing.

- **Citizen tip:** Watch how your Bundestag representatives vote on debt-financed budgets. The Court of Audit publishes annual reports with concrete examples of where public money is wasted — read them or ask your representative. Demand transparency on special funds (Sondervermögen) that operate outside the normal budget process.

**Shared sources (same as DE section above):**
- Bundesrechnungshof: Einzelplananalyse 2026 — https://www.bundesrechnungshof.de/SharedDocs/Kurzmeldungen/DE/2025/einzelplananalyse_2026/epa-2026-kurzmeldung.html  
- ZEIT: Scheller warning — https://www.zeit.de/wirtschaft/2026-04/bundesrechnungshof-schulden-kay-scheller-bundeshaushalt  
- BR24: Deutschland lebt über seine Verhältnisse — https://www.br.de/nachrichten/deutschland-welt/bundesrechnungshof-deutschland-lebt-ueber-seine-verhaeltnisse,Ux4dddJ  
- Tagesschau: Kritik des Rechnungshofs — https://www.tagesschau.de/inland/innenpolitik/bundesrechnungshof-gutachten-etat-2026-100.html  
- ZDFheute: Haushalt 2026 — https://www.zdfheute.de/politik/deutschland/haushalt-2026-einigung-deutschland-100.html
