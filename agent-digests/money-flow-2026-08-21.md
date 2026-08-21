# 🤖 Money-Flow Watch — 2026-08-21

**Wofür das steht:** Wachhund für die Steuergelder des Bundes. Jeder Fund ist zweisprachig
(Deutsch + Englisch) und hat eine echte Quellen-URL. Summe der konkret bezifferten
Fehl-/Misswirtschaft-Fälle in diesem Bericht: **ca. 5,03 Mrd. €** (ohne Haushalts- und
Schuldengesamtsummen sowie Fälle ohne konkreten Euro-Betrag).

**pmm-mcp Tools, die solche Fälle hätten sichtbar machen können:**
- `get_budget(year)` — Bundeshaushalt-Gesamt/ Einzelpläne (2024/2025 gebündelt).
- `compare_years(category, 2026, 2027)` — flaggt `rapid_increase` (>20 %).
- `detect_anomalies(year)` — weicht Einzelplan vom EU-Benchmark ab?
- `lookup_brh_findings(keyword)` — sucht im kuratierten BRH-Bestand (Hinweis: die
  gebündelten BRH-Daten sollten um die "Bemerkungen 2025" ergänzt werden).

---

## F1 — Moselschleusen: 855 Mio. € für unnötigen Ausbau

- **Was:** Der geplante Ausbau von sieben Moselschleusen ist laut BRH weder notwendig noch
  wirtschaftlich, weil der Güterverkehr auf dem Fluss stark gesunken ist. Defekte Schleusen
  ließen sich auch mit Ersatzteilen anders lösen.
- **Wie viel Geld:** 855.000.000 € (geplante Kosten)
- **Welches Ministerium:** BMV (Bundesministerium für Verkehr)
- **Warum das wichtig ist:** Steuergeld würde für Infrastruktur gebunden, die keinen
  Gegenwert schafft — bei gleichzeitig Rekord-Neuverschuldung.
- **Quelle:** [BRH Bemerkungen 2025, Nr. 9](https://www.bundesrechnungshof.de/SharedDocs/Downloads/DE/Berichte/2025/hauptband-2025/09-volltext.html?nn=23102)
- **pmm-mcp Tool:** `lookup_brh_findings("verkehr")` / `detect_anomalies`

### EN
- **Headline:** Mosel lock gates: €855 million for an unnecessary expansion
- **What changed:** The planned expansion of seven Mosel locks is neither necessary nor economical per the BRH, as freight traffic on the river has fallen sharply.
- **Why:** Tax money would be tied up in infrastructure with no value, while the federal government is taking on record new debt.
- **Effective:** Bemerkungen 2025 (published 10.12.2025)
- **Deadline:** To be addressed in the parliamentary discharge procedure
- **Who's affected:** Federal Ministry of Transport (BMV); ultimately all taxpayers
- **How:** Searchable via `lookup_brh_findings("verkehr")` / anomaly heuristics
- **Citizen tip:** Ask your representative why €855m is planned for a falling-traffic waterway.

---

## F2 — Zoll-Smartphones: 35 Mio. € für unbrauchbare Geräte

- **Was:** Das BMF beschaffte für 35 Mio. € mehr als 17.000 Spezial-Smartphones für den Zoll,
  die für die vorgesehene verschlüsselte Kommunikation unbrauchbar waren. Der Großteil wurde
  schon wieder ersetzt.
- **Wie viel Geld:** 35.000.000 €
- **Welches Ministerium:** BMF (Bundesministerium der Finanzen)
- **Warum das wichtig ist:** Doppelte Beschaffung verschwendet Steuergeld und zeigt
  Fehlplanung in der IT-Beschaffung.
- **Quelle:** [BRH Bemerkungen 2025, Nr. 3](https://www.bundesrechnungshof.de/SharedDocs/Downloads/DE/Berichte/2025/hauptband-2025/03-volltext.html?nn=23102)
- **pmm-mcp Tool:** `lookup_brh_findings("zoll")` / `lookup_brh_findings("finanz")`

### EN
- **Headline:** Customs smartphones: €35 million for unusable devices
- **What changed:** The Finance Ministry bought 17,000+ special smartphones for customs at €35m that could not be used for the intended encrypted communication; most were already replaced.
- **Why:** Duplicate procurement wastes tax money and shows poor IT purchasing planning.
- **Effective:** Bemerkungen 2025 (published 10.12.2025)
- **Deadline:** To be addressed in the parliamentary discharge procedure
- **Who's affected:** Federal Ministry of Finance (BMF); taxpayers
- **How:** Searchable via `lookup_brh_findings("finanz")`
- **Citizen tip:** Procurement failures like this are repeated yearly — demand binding IT sign-off.

---

## F3 — Fregatten-Unterbringung: mind. 20 Mio. € zu viel

- **Was:** Bei der Modernisierung von vier Fregatten wurden mindestens 20 Mio. € zu viel für
  die Unterbringung der Besatzung ausgegeben, weil auf eine öffentliche Ausschreibung
  verzichtet wurde.
- **Wie viel Geld:** ≥ 20.000.000 €
- **Welches Ministerium:** BMVg (Bundesministerium der Verteidigung)
- **Warum das wichtig ist:** Verteidigungsetat wächst rasant (siehe F12/F13) — jedes
  Einsparpotenzial zählt.
- **Quelle:** [BRH Bemerkungen 2025, Nr. 13](https://www.bundesrechnungshof.de/SharedDocs/Downloads/DE/Berichte/2025/hauptband-2025/13-volltext.html?nn=23102)
- **pmm-mcp Tool:** `lookup_brh_findings("verteidigung")`

### EN
- **Headline:** Frigate accommodation: at least €20 million overspent
- **What changed:** Modernising four frigates cost at least €20m too much for crew accommodation because a public tender was skipped.
- **Why:** The defence budget is growing fast; every saving matters.
- **Effective:** Bemerkungen 2025 (published 10.12.2025)
- **Deadline:** To be addressed in the parliamentary discharge procedure
- **Who's affected:** Federal Ministry of Defence (BMVg); taxpayers
- **How:** Searchable via `lookup_brh_findings("verteidigung")`
- **Citizen tip:** Mandatory competitive tenders protect public money — enforce them.

---

## F4 — Handwerker-Steuerermäßigung: 2,4 Mrd. € Wirkungslosigkeit (2024)

- **Was:** Die Steuerermäßigung für Handwerkerleistungen erreicht ihr Ziel (Schwarzarbeit
  senken, Handwerk stärken) nicht. Der Fiskus verzichtete 2024 auf 2,4 Mrd. €.
- **Wie viel Geld:** 2.400.000.000 € (Steuerausfall 2024)
- **Welches Ministerium:** BMF (Bundesministerium der Finanzen)
- **Warum das wichtig ist:** "Unwirksame Subvention" — Mitnahmeeffekte erheblich, Fortführung
  laut BRH nicht mehr vertretbar.
- **Quelle:** [BRH Bemerkungen 2025, Nr. 22](https://www.bundesrechnungshof.de/SharedDocs/Downloads/DE/Berichte/2025/hauptband-2025/22-volltext.html?nn=23102)
- **pmm-mcp Tool:** `lookup_brh_findings("subvention")` / `detect_anomalies`

### EN
- **Headline:** Handyman tax relief: €2.4 billion ineffective (2024)
- **What changed:** The tax relief for craftsmen services fails to meet its goals (cut shadow economy, support trades). The state forwent €2.4bn in 2024.
- **Why:** An "ineffective subsidy" with major windfall effects; the BRH says continuation is no longer justifiable.
- **Effective:** Bemerkungen 2025 (published 10.12.2025); 2024 tax year
- **Deadline:** To be addressed in the parliamentary discharge procedure
- **Who's affected:** Federal Ministry of Finance (BMF); all taxpayers
- **How:** Searchable via `lookup_brh_findings("subvention")`
- **Citizen tip:** Subsidies need sunset clauses and effectiveness proof — this one has neither.

---

## F5 — Europäische Klimaschutzinitiative: 120 Mio. € mit kaum Wirkung

- **Was:** Die mit 120 Mio. € geförderte europäische Klimaschutzinitiative zeigt laut BRH
  kaum Wirkung.
- **Wie viel Geld:** 120.000.000 €
- **Welches Ministerium:** BMWK / BMU (Klimaschutz)
- **Warum das wichtig ist:** Fördergelder fließen ohne nachweisbare Wirkung.
- **Quelle:** [BRH Bemerkungen 2025, Nr. 5](https://www.bundesrechnungshof.de/SharedDocs/Downloads/DE/Berichte/2025/hauptband-2025/05-volltext.html?nn=23102)
- **pmm-mcp Tool:** `lookup_brh_findings("klima")`

### EN
- **Headline:** European climate initiative: €120 million with little effect
- **What changed:** The €120m European climate protection initiative shows little effect per the BRH.
- **Why:** Funding flows without demonstrable impact.
- **Effective:** Bemerkungen 2025 (published 10.12.2025)
- **Deadline:** To be addressed in the parliamentary discharge procedure
- **Who's affected:** Climate/Energy ministry; taxpayers
- **How:** Searchable via `lookup_brh_findings("klima")`
- **Citizen tip:** Demand published impact evaluations before programmes are renewed.

---

## F6 — Luftfahrtforschung: 300 Mio. € pro Jahr, Ziele unklar

- **Was:** Die milliardenschwere Luftfahrtforschung wird jährlich mit 300 Mio. € gefördert,
  obwohl Ziele und Notwendigkeit unklar sind.
- **Wie viel Geld:** 300.000.000 € / Jahr
- **Welches Ministerium:** BMDV / BMWK (Forschung)
- **Warum das wichtig ist:** Dauerförderung ohne klares Zielprofil.
- **Quelle:** [tagesschau — BRH "Bemerkungen 2025"](https://www.tagesschau.de/wirtschaft/bundesrechnungshof-vorwuerfe-100.html)
- **pmm-mcp Tool:** `lookup_brh_findings("forschung")`

### EN
- **Headline:** Aviation research: €300 million/year, goals unclear
- **What changed:** Aviation research is funded at €300m/year although its goals and necessity are unclear.
- **Why:** Permanent funding without a clear objective profile.
- **Effective:** Bemerkungen 2025 (published 10.12.2025)
- **Deadline:** To be addressed in the parliamentary discharge procedure
- **Who's affected:** Transport/Economy ministries; taxpayers
- **How:** Searchable via `lookup_brh_findings("forschung")`
- **Citizen tip:** Annual R&D lines need a defined outcome and review date.

---

## F7 — "Netze des Bundes" IT: 1,3 Mrd. € im "Blindflug"

- **Was:** Beim 1,3 Mrd. € teuren IT-Projekt "Netze des Bundes" fehlt laut BRH eine
  grundlegende Planung — Umsetzung im "Blindflug".
- **Wie viel Geld:** 1.300.000.000 €
- **Welches Ministerium:** BMI (Bundesministerium des Innern)
- **Warum das wichtig ist:** Großes IT-Projekt ohne Architekturmanagement gefährdet
  Konsolidierung.
- **Quelle:** [BRH Bemerkungen 2025, Nr. 16](https://www.bundesrechnungshof.de/SharedDocs/Downloads/DE/Berichte/2025/hauptband-2025/16-volltext.html?nn=23102)
- **pmm-mcp Tool:** `lookup_brh_findings("digital")` / `detect_anomalies`

### EN
- **Headline:** "Netze des Bundes" IT: €1.3 billion flying blind
- **What changed:** The €1.3bn IT project "Netze des Bundes" lacks fundamental planning per the BRH — implementation "flying blind".
- **Why:** A large IT project without architecture management endangers consolidation.
- **Effective:** Bemerkungen 2025 (published 10.12.2025)
- **Deadline:** To be addressed in the parliamentary discharge procedure
- **Who's affected:** Federal Ministry of the Interior (BMI); taxpayers
- **How:** Searchable via `lookup_brh_findings("digital")`
- **Citizen tip:** Big IT projects must publish architecture and milestone plans.

---

## F8 — Bundespolizei-Werkstätten: 18 Jahre nicht bedarfsgerecht

- **Was:** Die Bundespolizei schaffte es in 18 Jahren nicht, ihre 26 Fahrzeug-/Waffen-/Funk-
  Werkstätten wirtschaftlich auszurichten; Struktur folgt nicht den Einsatzschwerpunkten.
- **Wie viel Geld:** nicht beziffert (strukturelle Ineffizienz)
- **Welches Ministerium:** BMI (Bundesministerium des Innern)
- **Warum das wichtig ist:** Krisenfeste Bundespolizei scheitert an veralteter Werkstattstruktur.
- **Quelle:** [BRH Ergänzungsband 2025, Nr. 23](https://www.bundesrechnungshof.de/SharedDocs/Downloads/DE/Berichte/2026/ergaenzungsband-2025/23-volltext.html?nn=23102)
- **pmm-mcp Tool:** `lookup_brh_findings("inneres")`

### EN
- **Headline:** Federal Police workshops: 18 years not fit for purpose
- **What changed:** In 18 years the Federal Police failed to make its 26 vehicle/weapon/radio workshops economical; structure ignores operational focus.
- **Why:** A crisis-resilient Federal Police is undermined by outdated workshop structures.
- **Effective:** Bemerkungen 2025 — Supplementary Volume (2026)
- **Deadline:** To be addressed in the parliamentary discharge procedure
- **Who's affected:** Federal Ministry of the Interior (BMI); public safety
- **How:** Searchable via `lookup_brh_findings("inneres")`
- **Citizen tip:** Structural inefficiencies compound — ask for a consolidation timeline.

---

## F9 — DRV erfasst Selbstständige nur lückenhaft

- **Was:** Die Deutsche Rentenversicherung (DRV) Bund erfasst versicherungspflichtige
  Selbstständige seit Jahrzehnten nur lückenhaft → Einnahmeausfälle und fehlende
  Altersvorsorge.
- **Wie viel Geld:** nicht beziffert (Einnahmeausfälle)
- **Welches Ministerium:** BMAS (Arbeit und Soziales) / DRV Bund
- **Warum das wichtig ist:** Selbstständige laufen Gefahr, im Alter auf staatliche Hilfe
  angewiesen zu sein.
- **Quelle:** [BRH Ergänzungsband 2025, Nr. 24](https://www.bundesrechnungshof.de/SharedDocs/Downloads/DE/Berichte/2026/ergaenzungsband-2025/24-volltext.html?nn=23102)
- **pmm-mcp Tool:** `lookup_brh_findings("soziales")`

### EN
- **Headline:** Pension insurance misses compulsory self-employed
- **What changed:** The German Pension Insurance (DRV) has for decades only patchily captured compulsory self-employed people → revenue shortfalls and missing retirement provision.
- **Why:** Self-employed risk relying on state support in old age.
- **Effective:** Bemerkungen 2025 — Supplementary Volume (2026)
- **Deadline:** To be addressed in the parliamentary discharge procedure
- **Who's affected:** BMAS / DRV Bund; self-employed workers
- **How:** Searchable via `lookup_brh_findings("soziales")`
- **Citizen tip:** If you're self-employed, check your DRV registration status.

---

## F10 — Kein WLAN in Bundeswehrkrankenhäusern

- **Was:** Seit über 10 Jahren kein flächendeckendes WLAN in Bundeswehrkrankenhäusern —
  moderne Medizingeräte/Tablets nicht effizient nutzbar, Versorgungsqualität leidet.
- **Wie viel Geld:** nicht beziffert
- **Welches Ministerium:** BMVg (Bundesministerium der Verteidigung)
- **Warum das wichtig ist:** Digitalisierung der medizinischen Versorgung stockt jahrelang.
- **Quelle:** [BRH Ergänzungsband 2025, Nr. 26](https://www.bundesrechnungshof.de/SharedDocs/Downloads/DE/Berichte/2026/ergaenzungsband-2025/26-volltext.html?nn=23102)
- **pmm-mcp Tool:** `lookup_brh_findings("verteidigung")`

### EN
- **Headline:** No WiFi in military hospitals
- **What changed:** For over 10 years no comprehensive WiFi in Bundeswehr hospitals — modern medical devices/tablets cannot be used efficiently, care quality suffers.
- **Why:** Digitisation of medical care has stalled for years.
- **Effective:** Bemerkungen 2025 — Supplementary Volume (2026)
- **Deadline:** To be addressed in the parliamentary discharge procedure
- **Who's affected:** Federal Ministry of Defence (BMVg); soldiers/patients
- **How:** Searchable via `lookup_brh_findings("verteidigung")`
- **Citizen tip:** Basic digital infrastructure is cheap — hold the ministry to a date.

---

## F11 — Kapitalertragsteuer: Risiken in Millionenhöhe

- **Was:** Überlange Verfahren bei der Erstattung von Kapitalertragsteuer bergen Risiken in
  Millionenhöhe.
- **Wie viel Geld:** Millionen (keine exakte Summe genannt)
- **Welches Ministerium:** BMF (Bundesministerium der Finanzen)
- **Warum das wichtig ist:** Zins- und Haftungsrisiken für den Bund.
- **Quelle:** [BRH Ergänzungsband 2025, Nr. 28](https://www.bundesrechnungshof.de/SharedDocs/Downloads/DE/Berichte/2026/ergaenzungsband-2025/28-volltext.html?nn=23102)
- **pmm-mcp Tool:** `lookup_brh_findings("finanz")`

### EN
- **Headline:** Capital gains tax: million-euro risks from slow procedures
- **What changed:** Excessively long procedures for reimbursing capital gains tax create million-euro risks.
- **Why:** Interest and liability risks for the federal government.
- **Effective:** Bemerkungen 2025 — Supplementary Volume (2026)
- **Deadline:** To be addressed in the parliamentary discharge procedure
- **Who's affected:** Federal Ministry of Finance (BMF); taxpayers
- **How:** Searchable via `lookup_brh_findings("finanz")`
- **Citizen tip:** Long refund delays cost the public — track processing times.

---

## F12 — Bundeshaushalt 2026: 520,5 Mrd. € Ausgaben, 174,3 Mrd. € neue Schulden

- **Was:** Der Regierungsentwurf 2026 sieht Ausgaben von 520,5 Mrd. € vor, davon 174,3 Mrd. €
  neue Schulden (89,9 Mrd. Kredite + 84,4 Mrd. Sondervermögen). Verteidigung +32 % auf
  83,7 Mrd. €.
- **Wie viel Geld:** 520.500.000.000 € Ausgaben / 174.300.000.000 € neue Schulden
- **Welches Ministerium:** BMF (gesamt) / BMVg (Verteidigung)
- **Warum das wichtig ist:** Rekordverschuldung; Finanzplanungslücke 2027–2029 ca. 172 Mrd. €.
- **Quelle:** [tagesschau Haushalt 2026](https://www.tagesschau.de/inland/innenpolitik/haushalt-2026-100.html) · [BMF](https://www.bundesfinanzministerium.de/Content/DE/Pressemitteilungen/Finanzpolitik/2025/07/2025-07-30-regierungsentwurf-bundeshaushalt-2026.html)
- **pmm-mcp Tool:** `get_budget(2026)` / `compare_years("Verteidigung", 2025, 2026)`

### EN
- **Headline:** 2026 federal budget: €520.5bn spending, €174.3bn new debt
- **What changed:** The 2026 draft budgets €520.5bn in spending, incl. €174.3bn new debt (€89.9bn credit + €84.4bn special funds). Defence +32% to €83.7bn.
- **Why:** Record borrowing; 2027–2029 financing gap ~€172bn.
- **Effective:** Budget year 2026 (passed end of 2025)
- **Deadline:** Annual budget cycle
- **Who's affected:** All taxpayers; future generations
- **How:** Queryable via `get_budget(2026)` / `compare_years`
- **Citizen tip:** Track the debt trajectory — interest crowds out other spending.

---

## F13 — Bundeshaushalt 2027: Rekordschulden ~200 Mrd. €, Verteidigung +33 %

- **Was:** Kabinett beschloss Regierungsentwurf 2027: Ausgaben ~555 Mrd. €; Neuverschuldung
  ~200 Mrd. € (118,7 Mrd. Kernhaushalt + 54,9 Mrd. Sondervermögen + weitere), steigend auf
  219,5 Mrd. € bis 2030. Verteidigung im Kernhaushalt 2027 ~109,7 Mrd. € (+33 % ggü. 2026),
  plus ~30 Mrd. € aus Sondervermögen Bundeswehr.
- **Wie viel Geld:** ~555.000.000.000 € Ausgaben / ~200.000.000.000 € neue Schulden
- **Welches Ministerium:** BMF / BMVg
- **Warum das wichtig ist:** Verteidigungsausgaben wachsen weit über die
  RED_FLAGS-`rapid_increase`-Schwelle (>20 %) des pmm-mcp — automatisch flaggbar.
- **Quelle:** [tagesschau Haushalt 2027](https://www.tagesschau.de/inland/innenpolitik/haushalt-2027-ueberblick-100.html) · [BMF](https://www.bundesfinanzministerium.de/Content/DE/Pressemitteilungen/Finanzpolitik/2026/07/2026-07-06-regierungsentwurf-bundeshaushalt-2027.html) · [BR24](https://www.br.de/nachrichten/deutschland-welt/bundeshaushalt-2027-kriege-treiben-schulden-hoch,VOc5tXp)
- **pmm-mcp Tool:** `compare_years("Verteidigung", 2026, 2027)` → Flag `rapid_increase`

### EN
- **Headline:** 2027 federal budget: record ~€200bn new debt, defence +33%
- **What changed:** Cabinet adopted the 2027 draft: ~€555bn spending; ~€200bn new debt (rising to €219.5bn by 2030). Core defence budget 2027 ~€109.7bn (+33% vs 2026), plus ~€30bn from the Bundeswehr special fund.
- **Why:** Defence spending grows far above the pmm-mcp RED_FLAGS `rapid_increase` threshold (>20%) — automatically flaggable.
- **Effective:** Budget year 2027 (draft, July 2026)
- **Deadline:** Bundestag passage expected late 2026
- **Who's affected:** All taxpayers; future generations
- **How:** `compare_years("Verteidigung", 2026, 2027)` would flag `rapid_increase`
- **Citizen tip:** A +33% single-year jump in one ministry deserves scrutiny.

---

## Geteilte Quellen (alle Funde)

- Bundesrechnungshof — Bemerkungen 2025 (Hauptband): https://www.bundesrechnungshof.de/SharedDocs/Kurzmeldungen/DE/2025/bemerkungen-2025/kurzmeldung.html
- Bundesrechnungshof — Bemerkungen 2025 Ergänzungsband: https://www.bundesrechnungshof.de/SharedDocs/Kurzmeldungen/DE/2026/ergaenzungsband-2025/kurzmeldung.html
- BRH Einzelberichte Nr. 3 / 5 / 9 / 13 / 16 / 22 / 23 / 24 / 26 / 28 (siehe je Fund)
- tagesschau — BRH Vorwürfe: https://www.tagesschau.de/wirtschaft/bundesrechnungshof-vorwuerfe-100.html
- tagesschau — Haushalt 2026: https://www.tagesschau.de/inland/innenpolitik/haushalt-2026-100.html
- tagesschau — Haushalt 2027: https://www.tagesschau.de/inland/innenpolitik/haushalt-2027-ueberblick-100.html
- BMF — Haushalt 2026: https://www.bundesfinanzministerium.de/Content/DE/Pressemitteilungen/Finanzpolitik/2025/07/2025-07-30-regierungsentwurf-bundeshaushalt-2026.html
- BMF — Haushalt 2027: https://www.bundesfinanzministerium.de/Content/DE/Pressemitteilungen/Finanzpolitik/2026/07/2026-07-06-regierungsentwurf-bundeshaushalt-2027.html
