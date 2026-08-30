# 💶 Money-Flow Watch — 2026-08-30

Autonomer Bürger-Watchdog für den deutschen Bundeshaushalt (pmm-mcp).
Diese Datei fasst aktuelle Befunde von Bundesrechnungshof (BRH) und Bundeshaushalt
bürgerlesbar zusammen. Jeder Fund ist zweisprachig (DE + EN).

> **Wichtig:** Ein Fund ist kein Beweis für strafbares Handeln. Der BRH benennt
> Misswirtschaft, Fehlplanung und unwirksame Ausgaben — der Bundestag entscheidet
> über Konsequenzen. pmm-mcp-Tool-Zuordnung steht jeweils am Ende des deutschen Blocks.

---

## 🔭 Kurzübersicht für Bürgerinnen und Bürger

- **Bundeshaushalt 2026:** ~520,5 Mrd € Ausgaben, davon **174,3 Mrd € neue Schulden** — fast jeder 3. Euro "auf Pump".
- **2025–2029:** geplant **850 Mrd € neue Schulden**; Bundesschuld steigt bis 2029 auf **2,7 Billionen €**; Zinslast 2029 über **66 Mrd €** (~12 % des Haushalts).
- **BRH "Bemerkungen 2025":** konkrete Verschwendung in Milliardenhöhe (u. a. 855 Mio € Moselschleusen, 35 Mio € unbrauchbare Zoll-Smartphones, 2,4 Mrd € unwirksame Handwerker-Steuerermäßigung).
- **BRH Ergänzungsband (Mai 2026):** 6 weitere Prüfungsergebnisse zu Bundespolizei, Rentenversicherung, Arbeitsagentur, Bundeswehrkrankenhäusern und Kapitalertragsteuer.

---

## Fund 1 — Bundeshaushalt 2026: Rekord-Neuverschuldung

- **Was:** Der vom Kabinett beschlossene und vom Bundestag verabschiedete Haushalt 2026 sieht Gesamtausgaben von rund **520,5 Mrd €** vor, finanziert durch **174,3 Mrd € neue Schulden** (89,9 Mrd € Kredite im Kernhaushalt + 84,4 Mrd € aus Sondertöpfen für Bundeswehr/Infrastruktur). Der BRH kritisiert: "Wer plant, im Jahr 2026 fast jeden dritten Euro 'auf Pump' zu finanzieren, ist von einer soliden Finanzwirtschaft weit entfernt."
- **Wie viel Geld:** 174,3 Mrd € neue Schulden im Jahr 2026; 520,5 Mrd € Gesamtausgaben.
- **Welches Ministerium:** Bundesministerium der Finanzen (BMF), Finanzminister Lars Klingbeil (SPD).
- **Warum das wichtig ist:** Steigende Zinslasten binden künftig Mittel, die für reale Aufgaben fehlen. Der BRH warnt vor einer Schuldenspirale und schrumpfenden Investitionen bei wachsenden laufenden Ausgaben.
- **Quelle:** tagesschau (Klingbeil stellt Entwurf vor): https://www.tagesschau.de/inland/innenpolitik/haushalt-2026-100.html — BRH Einzelplananalyse 2026: https://www.bundesrechnungshof.de/SharedDocs/Kurzmeldungen/DE/2025/einzelplananalyse_2026/epa-2026-kurzmeldung.html
- **pmm-mcp-Zuordnung:** `get_budget(2026)` zeigt die Einzelplan-Verteilung; `detect_anomalies(2026)` würde die kreditfinanzierte Lücke als Heuristik-Flag markieren.

### EN
- **Headline:** 2026 federal budget: record new borrowing of €174.3bn
- **What changed:** The 2026 budget totals ~€520.5bn in spending, financed by €174.3bn of new debt (€89.9bn core credits + €84.4bn from special funds). The audit court says almost every third euro is debt-funded.
- **Why:** Rising interest costs will crowd out real spending; the court warns of a debt spiral and shrinking investment versus growing current spending.
- **Effective:** Budget adopted for fiscal year 2026 (in execution).
- **Deadline:** N/A (structural, ongoing).
- **Who's affected:** All federal taxpayers; future taxpayers via interest burden.
- **How:** Covered by tagesschau and the Federal Court of Audit's 2026 single-plan analysis.
- **Citizen tip:** Ask your representative how the €66bn+ projected 2029 interest bill compares to spending on schools or rail.

---

## Fund 2 — Strukturelle Schulden: 850 Mrd € (2025–2029), Zinsen >66 Mrd €

- **Was:** Ermöglicht durch die Verfassungsänderung im Frühjahr 2025 plant der Bund für 2025–2029 neue Schulden von rund **850 Mrd €**. Die Bundesschuld soll bis 2029 auf **2,7 Billionen €** steigen. Die Zinsquote im Haushalt läge 2029 bei fast **12 %** — das wären Zinsausgaben von über **66 Mrd €**.
- **Wie viel Geld:** 850 Mrd € neue Schulden (2025–2029); 2,7 Billionen € Gesamtschuld bis 2029; >66 Mrd € Zinsen im Jahr 2029.
- **Welches Ministerium:** BMF (Finanzplanung); betrifft alle Ressorts.
- **Warum das wichtig ist:** Jeder zusätzliche Euro Schulden erhöht die künftige Zinslast dauerhaft. Der BRH: "Der Bund darf nicht länger über seine Verhältnisse leben."
- **Quelle:** BRH Einzelplananalyse 2026: https://www.bundesrechnungshof.de/SharedDocs/Kurzmeldungen/DE/2025/einzelplananalyse_2026/epa-2026-kurzmeldung.html
- **pmm-mcp-Zuordnung:** `compare_years(...)` und `get_budget(2025)` vs `get_budget(2026)` verdeutlichen den Anstieg; `detect_anomalies` flaggt die Schuldenquote.

### EN
- **Headline:** Structural debt: €850bn (2025–2029), interest exceeds €66bn
- **What changed:** Enabled by the 2025 constitutional reform, the federal government plans ~€850bn of new debt for 2025–2029; total debt rises to €2.7tn by 2029; the 2029 interest share reaches ~12% (>€66bn).
- **Why:** Every extra euro of debt permanently raises future interest costs and reduces fiscal room.
- **Effective:** 2025–2029 planning period.
- **Deadline:** N/A.
- **Who's affected:** Current and future taxpayers.
- **How:** Federal Court of Audit 2026 single-plan analysis.
- **Citizen tip:** Track the debt path at bundeshaushalt.de and compare interest vs. investment each year.

---

## Fund 3 — Moselschleusen: 855 Mio € unnötig (BRH Nr. 9)

- **Was:** Der geplante Ausbau von sieben Moselschleusen ist laut BRH weder notwendig noch wirtschaftlich, da der Güterverkehr auf dem Fluss stark gesunken ist. Ausfallrisiken ließen sich auch günstiger (Ersatzteile) abfedern.
- **Wie viel Geld:** 855 Mio € veranschlagt.
- **Welches Ministerium:** Bundesministerium für Verkehr (BMV).
- **Warum das wichtig ist:** Steuergeld würde in ein Projekt mit negativem Nutzen-Kosten-Verhältnis fließen, statt in wirksame Infrastruktur.
- **Quelle:** BRH Bemerkungen 2025, Nr. 9: https://www.bundesrechnungshof.de/SharedDocs/Downloads/DE/Berichte/2025/hauptband-2025/09-volltext.html?nn=23102 — tagesschau: https://www.tagesschau.de/wirtschaft/bundesrechnungshof-vorwuerfe-100.html
- **pmm-mcp-Zuordnung:** `lookup_brh_findings("Mosel")` — aktuell NICHT im kuratierten Datensatz; Ergänzung sinnvoll.

### EN
- **Headline:** Moselle locks: €855m unjustified (Audit Nr. 9)
- **What changed:** Planned upgrade of seven Moselle locks is neither necessary nor economical as freight traffic has fallen sharply; risks could be mitigated more cheaply.
- **Why:** Tax money would go into a project with a negative cost-benefit ratio.
- **Effective:** Planning stage.
- **Deadline:** N/A.
- **Who's affected:** Federal taxpayers; inland-shipping stakeholders.
- **How:** Federal Court of Audit "Bemerkungen 2025", item 9.
- **Citizen tip:** Support the audit's call to stop the project and redirect funds to effective infrastructure.

---

## Fund 4 — Zoll-Smartphones: 35 Mio € Fehlinvestition (BRH Nr. 3)

- **Was:** Das BMF beschaffte für den Zoll mehr als 17.000 "sichere" Spezial-Smartphones für ~35 Mio €, mit denen sich aber nicht verschlüsselt kommunizieren ließ. Der Großteil wurde schon wieder ersetzt.
- **Wie viel Geld:** 35 Mio €.
- **Welches Ministerium:** Bundesministerium der Finanzen (BMF), Zollverwaltung.
- **Warum das wichtig ist:** Beschaffung praxisuntauglicher Hardware verschwendet Steuergeld und schwächt die Sicherheit der Kommunikation.
- **Quelle:** BRH Bemerkungen 2025, Nr. 3: https://www.bundesrechnungshof.de/SharedDocs/Downloads/DE/Berichte/2025/hauptband-2025/03-volltext.html?nn=23102 — tagesschau: https://www.tagesschau.de/wirtschaft/bundesrechnungshof-vorwuerfe-100.html
- **pmm-mcp-Zuordnung:** `lookup_brh_findings("Smartphone")` — aktuell NICHT im kuratierten Datensatz.

### EN
- **Headline:** Customs smartphones: €35m wasted (Audit Nr. 3)
- **What changed:** The finance ministry bought 17,000+ "secure" special smartphones (~€35m) that could not encrypt communications; most were already replaced.
- **Why:** Buying unusable hardware wastes tax money and weakens secure communications.
- **Effective:** Already occurred; devices replaced.
- **Deadline:** N/A.
- **Who's affected:** Federal taxpayers; customs operations.
- **How:** Federal Court of Audit "Bemerkungen 2025", item 3.
- **Citizen tip:** Demand procurement reviews so failed buys are not repeated.

---

## Fund 5 — Fregatten-Unterbringung: ≥20 Mio € zu teuer (BRH Nr. 13)

- **Was:** Bei der Modernisierung von vier Fregatten wurden die Besatzungen viel zu teuer untergebracht (Verzicht auf öffentliche Ausschreibung). Mehrkosten von mindestens 20 Mio €.
- **Wie viel Geld:** mindestens 20 Mio € Mehrkosten.
- **Welches Ministerium:** Bundesministerium der Verteidigung (BMVg).
- **Warum das wichtig ist:** Verpasste Ausschreibung erhöht Kosten bei ohnehin stark wachsendem Verteidigungsetat.
- **Quelle:** BRH Bemerkungen 2025, Nr. 13: https://www.bundesrechnungshof.de/SharedDocs/Downloads/DE/Berichte/2025/hauptband-2025/13-volltext.html?nn=23102 — tagesschau: https://www.tagesschau.de/wirtschaft/bundesrechnungshof-vorwuerfe-100.html
- **pmm-mcp-Zuordnung:** `lookup_brh_findings("Fregatte")` — aktuell NICHT im kuratierten Datensatz.

### EN
- **Headline:** Frigate crew lodging: ≥€20m overpaid (Audit Nr. 13)
- **What changed:** During modernization of four frigates, crews were housed far too expensively without a public tender; at least €20m extra cost.
- **Why:** Skipping tenders inflates costs in an already fast-growing defense budget.
- **Effective:** During modernization.
- **Deadline:** N/A.
- **Who's affected:** Federal taxpayers; Bundeswehr.
- **How:** Federal Court of Audit "Bemerkungen 2025", item 13.
- **Citizen tip:** Push for mandatory tenders on defense ancillary contracts.

---

## Fund 6 — Handwerker-Steuerermäßigung: 2,4 Mrd € Verzicht, unwirksam (BRH Nr. 22)

- **Was:** Die milliardenschwere Steuerermäßigung für Handwerkerleistungen erreicht weder ihr Ziel (Handwerk/Mittelstand stärken) noch dämmt sie Schwarzarbeit ein. 2024 verzichtete der Fiskus auf 2,4 Mrd €.
- **Wie viel Geld:** 2,4 Mrd € Steuerausfall allein 2024; jährliche Subvention in Milliardenhöhe.
- **Welches Ministerium:** BMF (Steuervergünstigung).
- **Warum das wichtig ist:** Eine "unwirksame Subvention", deren Fortführung der BRH für nicht mehr vertretbar hält — Geld, das anders wirken würde.
- **Quelle:** BRH Bemerkungen 2025, Nr. 22: https://www.bundesrechnungshof.de/SharedDocs/Downloads/DE/Berichte/2025/hauptband-2025/22-volltext.html?nn=23102 — tagesschau: https://www.tagesschau.de/wirtschaft/bundesrechnungshof-vorwuerfe-100.html
- **pmm-mcp-Zuordnung:** `lookup_brh_findings("Handwerker")` — aktuell NICHT im kuratierten Datensatz.

### EN
- **Headline:** Handyman tax relief: €2.4bn foregone, ineffective (Audit Nr. 22)
- **What changed:** The large tax relief for handyman services fails both goals (supporting crafts/SMEs and curbing illicit work); the treasury forewent €2.4bn in 2024.
- **Why:** An "ineffective subsidy" the audit court says is no longer justifiable.
- **Effective:** Annual; 2024 figure cited.
- **Deadline:** N/A.
- **Who's affected:** All taxpayers (opportunity cost).
- **How:** Federal Court of Audit "Bemerkungen 2025", item 22.
- **Citizen tip:** Ask MPs to justify or repeal ineffective tax reliefs.

---

## Fund 7 — Europäische Klimaschutzinitiative (EUKI): 120 Mio € kaum wirksam (BRH Nr. 5)

- **Was:** Die mit 120 Mio € geförderte EUKI zeigt laut BRH kaum Wirkung; eine Evaluation aus 2021 zeigte bereits keinen nachhaltigen Nutzen.
- **Wie viel Geld:** 120 Mio € Fördervolumen.
- **Welches Ministerium:** BMF / BMUk (Klimaschutz).
- **Warum das wichtig ist:** Fördermittel fließen ohne nachgewiesene Wirkung.
- **Quelle:** BRH Bemerkungen 2025, Nr. 5: https://www.bundesrechnungshof.de/SharedDocs/Downloads/DE/Berichte/2025/hauptband-2025/05-volltext.html?nn=23102
- **pmm-mcp-Zuordnung:** `lookup_brh_findings("Klima")` — dies ist der EINZIGE oben genannte Fund, der bereits im kuratierten brh_findings.json des Repos vorkommt (Treffer auf "Klima").

### EN
- **Headline:** European climate initiative (EUKI): €120m barely effective (Audit Nr. 5)
- **What changed:** The €120m-funded EUKI shows little effect; a 2021 evaluation already found no sustainable benefit.
- **Why:** Grants flow without demonstrated impact.
- **Effective:** Ongoing program.
- **Deadline:** N/A.
- **Who's affected:** Federal taxpayers; climate-policy credibility.
- **How:** Federal Court of Audit "Bemerkungen 2025", item 5.
- **Citizen tip:** Demand impact evidence before renewing such programs.

---

## Fund 8 — Luftfahrtforschung: 300 Mio €/Jahr, Ziele unklar (BRH Nr. 4)

- **Was:** Das 30 Jahre alte Luftfahrtforschungsprogramm wird jährlich mit 300 Mio € gefördert, ohne dass Ziele, Wirkung und Notwendigkeit klar sind.
- **Wie viel Geld:** 300 Mio € pro Jahr.
- **Welches Ministerium:** Bundesministerium für Forschung, Technologie und Raumfahrt (BMFTR).
- **Warum das wichtig ist:** Langlaufende Förderung ohne klare Zielsteuerung bindet erhebliche Mittel.
- **Quelle:** BRH Bemerkungen 2025, Nr. 4: https://www.bundesrechnungshof.de/SharedDocs/Downloads/DE/Berichte/2025/hauptband-2025/04-volltext.html?nn=23102
- **pmm-mcp-Zuordnung:** `lookup_brh_findings("Luftfahrt")` — aktuell NICHT im kuratierten Datensatz.

### EN
- **Headline:** Aviation research: €300m/year, unclear goals (Audit Nr. 4)
- **What changed:** The 30-year aviation research program gets €300m/year with unclear goals, impact and necessity.
- **Why:** Long-running funding lacks clear target control.
- **Effective:** Annual program.
- **Deadline:** N/A.
- **Who's affected:** Federal taxpayers.
- **How:** Federal Court of Audit "Bemerkungen 2025", item 4.
- **Citizen tip:** Request periodic goal reviews for decade-old subsidy programs.

---

## Fund 9 — "Netze des Bundes": 1,3 Mrd € IT-Projekt im "Blindflug" (BRH Nr. 16)

- **Was:** Dem 1,3 Mrd € teuren IT-Projekt "Netze des Bundes" fehlt laut BRH eine grundlegende Planung/Architekturmanagement — Umsetzung im "Blindflug", Konsolidierung gefährdet.
- **Wie viel Geld:** 1,3 Mrd €.
- **Welches Ministerium:** Bundesministerium der Finanzen (BMF) / Digitales.
- **Warum das wichtig ist:** Großes IT-Vorhaben ohne Architektursteuerung wiederholt bekannte Behörden-IT-Debakel.
- **Quelle:** BRH Bemerkungen 2025, Nr. 16: https://www.bundesrechnungshof.de/SharedDocs/Downloads/DE/Berichte/2025/hauptband-2025/16-volltext.html?nn=23102
- **pmm-mcp-Zuordnung:** `lookup_brh_findings("Netze")` — aktuell NICHT im kuratierten Datensatz.

### EN
- **Headline:** "Netze des Bundes": €1.3bn IT project flying blind (Audit Nr. 16)
- **What changed:** The €1.3bn IT project lacks basic planning/architecture management, risking consolidation.
- **Why:** A large IT scheme without architecture control repeats known public-IT failures.
- **Effective:** Ongoing.
- **Deadline:** N/A.
- **Who's affected:** Federal taxpayers; digital administration.
- **How:** Federal Court of Audit "Bemerkungen 2025", item 16.
- **Citizen tip:** Ask for independent architecture review gates on major IT projects.

---

## Fund 10 — Bundeswehrkrankenhaus: ausufernde Privatabrechnungen (BRH Nr. 14)

- **Was:** Ärzte in Bundeswehrkrankenhäusern rechneten privat in Einzelfällen das Vierfache des Jahresgehalts ab, während Soldaten schwer Facharzttermine bekamen.
- **Wie viel Geld:** Einzelfälle im Vierfachen des Jahresgehalts (konkreter Gesamtbetrag im Bericht beziffert auf Fallbasis).
- **Welches Ministerium:** Bundesministerium der Verteidigung (BMVg).
- **Warum das wichtig ist:** Fehlanreize belasten das System und verschlechtern die Versorgung von Soldatinnen und Soldaten.
- **Quelle:** BRH Bemerkungen 2025, Nr. 14: https://www.bundesrechnungshof.de/SharedDocs/Downloads/DE/Berichte/2025/hauptband-2025/14-volltext.html?nn=23102 — tagesschau: https://www.tagesschau.de/wirtschaft/bundesrechnungshof-vorwuerfe-100.html
- **pmm-mcp-Zuordnung:** `lookup_brh_findings("Bundeswehrkrankenhaus")` — aktuell NICHT im kuratierten Datensatz.

### EN
- **Headline:** Military hospital: runaway private billing (Audit Nr. 14)
- **What changed:** In individual cases, doctors at military hospitals billed privately up to four times their annual salary while soldiers struggled to get specialist appointments.
- **Why:** Perverse incentives strain the system and worsen care for service members.
- **Effective:** Ongoing.
- **Deadline:** N/A.
- **Who's affected:** Soldiers; defense healthcare budget.
- **How:** Federal Court of Audit "Bemerkungen 2025", item 14.
- **Citizen tip:** Support audit calls for billing controls in public hospitals.

---

## Fund 11 — BRH Ergänzungsband 2026: 6 weitere Prüfungsergebnisse

- **Was:** Am 11.05.2026 legte der BRH den Ergänzungsband zu den "Bemerkungen 2025" vor (Bundestag-Drucksache 21/5600) mit sechs weiteren einzelfallbezogenen Prüfungsergebnissen:
  - **Nr. 23 — Bundespolizei-Werkstätten:** 26 Werkstätten, seit 18 Jahren nicht bedarfsgerecht (BMI).
  - **Nr. 24 — DRV Selbstständige:** Versicherungspflichtige Selbstständige werden seit Jahrzehnten nur lückenhaft erfasst → Einnahmeausfälle + Altersarmutsrisiko (BMAS/DRV Bund).
  - **Nr. 25 — Bundesagentur für Arbeit:** IT-Systeme fehlerhaft geplant.
  - **Nr. 26 — Bundeswehrkrankenhäuser:** Fehlendes WLAN bremst Digitalisierung/Versorgung (BMVg).
  - **Nr. 27 —** (weiteres Einzelergebnis im Band; Titel siehe PDF).
  - **Nr. 28 — Kapitalertragsteuer:** Überlange Erstattungsverfahren bergen Risiken in Millionenhöhe (BMF).
- **Wie viel Geld:** Nr. 28 nennt Risiken "in Millionenhöhe"; andere Beträge einzelfallbezogen im Band.
- **Welches Ministerium:** BMI, BMAS, BMVg, BMF (je nach Nr.).
- **Warum das wichtig ist:** Auch 2026 zeigt der BRH deutlichen Handlungsbedarf in Kernaufgaben (Medizin, innere Sicherheit, Alterssicherung).
- **Quelle:** BRH Ergänzungsband 2026: https://www.bundesrechnungshof.de/SharedDocs/Kurzmeldungen/DE/2026/ergaenzungsband-2025/kurzmeldung.html — Bundestag hib 390/2026: https://www.bundestag.de/presse/hib/kurzmeldungen-1175054 — Volltext-PDF: https://www.bundesrechnungshof.de/SharedDocs/Downloads/DE/Berichte/2026/ergaenzungsband-2025/ergaenzungsband-volltext.pdf?__blob=publicationFile&v=2
- **pmm-mcp-Zuordnung:** `lookup_brh_findings(...)` — keiner dieser Ergänzungsband-Befunde ist bisher im kuratierten Datensatz; ideale Kandidaten zur Ergänzung.

### EN
- **Headline:** 2026 supplementary report: 6 more audit findings
- **What changed:** On 11 May 2026 the audit court published the supplementary volume to "Bemerkungen 2025" (Bundestag paper 21/5600) with six more case-based findings (federal police workshops, incomplete capture of mandatory self-employed pension insurance, flawed labour-agency IT planning, missing WLAN in military hospitals, capital-gains-tax refund delays with million-euro risks, plus one further item).
- **Why:** Even in 2026 the court sees clear need for action in core tasks (healthcare, internal security, old-age provision).
- **Effective:** Published 11.05.2026; under Bundestag review.
- **Deadline:** Rechnungsprüfungsausschuss beriet vor Sommerpause 2026.
- **Who's affected:** Taxpayers; self-employed; soldiers; police.
- **How:** Federal Court of Audit supplementary volume 2026.
- **Citizen tip:** Follow the Bundestag review and ask your MP to demand implementation of the recommendations.

---

## 🧭 Hinweis zu pmm-mcp

Die meisten hier genannten BRH-Befunde (Mosel, Smartphone, Fregatte, Handwerker, Luftfahrt,
Netze, Ergänzungsband) sind **noch nicht** im kuratierten Datensatz `pmm_mcp/data/brh_findings.json`
enthalten. Sie eignen sich als Ergänzungen für `lookup_brh_findings(keyword)`. Die
Schulden-/Ausgabenbefunde lassen sich über `get_budget(2026)`, `compare_years(...)` und
`detect_anomalies(2026)` im Tool abbilden.
