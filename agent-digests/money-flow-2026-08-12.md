# 💶 Money-Flow Watch — 2026-08-12

*Bürger-Watchdog für den Bundeshaushalt. Wo fließt Steuergeld hin — und wo geht es schief?*
Quellen: Bundesrechnungshof (BRH), Bundeshaushalt, Tagesschau/ARD. Alle Beträge in Euro.

---

## 🔴 Schlagzeilen (was Bürger jetzt wissen müssen)

- **Deutschland verschuldet sich "in einer nie dagewesenen Dimension"** (BRH-Präsident Kay Scheller).
- Neue Schulden **2027: 203,7 Mrd €** (Klingbeil-Entwurf) — jeder **8. Euro** im Kernhaushalt ist auf Pump.
- BRH listet in den **"Bemerkungen 2025"** (176 Seiten) konkrete Steuergeld-Vergeudung: **Moselschleusen 855 Mio €**, **Zoll-Smartphones 35 Mio €**, **Fregatten 20 Mio €**, **Klimaschutz-Initiative 120 Mio €**, **Luftfahrtforschung 300 Mio €/Jahr**, **IT "Netze des Bundes" 1,3 Mrd €**.

---

## 📋 Einzelfunde

### 1. BRH "Bemerkungen 2025" — Systemische Verschwendung (10.12.2025)
- **Was:** Der Bundesrechnungshof legt 176 Seiten kostspieliger Fehlplanungen, unwirksamer Programme und Managementfehler vor. Präsident Kay Scheller: *"Politik und Verwaltung nehmen immer mehr Geld in die Hand … Die Folge: Deutschland verschuldet sich in einer nie dagewesenen Dimension."*
- **Wie viel:** Nicht eine Summe, sondern strukturell — siehe Einzelfunde 2–7.
- **Welches Ministerium:** Übergreifend (Kanzleramt/Finanzministerium).
- **Warum es wichtig ist:** Signalisiert, dass der Bund "über seine Verhältnisse lebt" — strukturelle Schieflage wächst.
- **Quelle:** https://www.tagesschau.de/wirtschaft/bundesrechnungshof-vorwuerfe-100.html
- **pmm-mcp:** `lookup_brh_findings("bemerkungen")` — *noch nicht im gebündelten `brh_findings.json`; sollte nachgepflegt werden.*

### 2. Moselschleusen-Ausbau — 855 Mio € (Verkehr/Wasserstraßen)
- **Was:** Geplanter Ausbau der Moselschleusen sei weder notwendig noch wirtschaftlich, da der Güterverkehr auf dem Fluss stark gesunken ist. Ersatzteile-Vorhaltung würde reichen.
- **Wie viel:** **855.000.000 €**
- **Welches Ministerium:** Bundesministerium für Verkehr (Wasserstraßen- und Schifffahrtsverwaltung).
- **Warum es wichtig ist:** Steuergeld für Infrastruktur, die der BRH als unnötig einstuft.
- **Quelle:** https://www.tagesschau.de/wirtschaft/bundesrechnungshof-vorwuerfe-100.html
- **pmm-mcp:** `lookup_brh_findings("verkehr")` / `lookup_brh_findings("mosel")` — *noch nicht im Bundle.*

### 3. Spezial-Smartphones für den Zoll — 35 Mio € (Finanzministerium/Zoll)
- **Was:** BMF (Klingbeil) beschaffte für 35 Mio € über 17.000 Spezial-Smartphones für den Zoll, die für die vorgesehene verschlüsselte Kommunikation unbrauchbar waren. Großteil schon wieder ersetzt.
- **Wie viel:** **35.000.000 €**
- **Welches Ministerium:** Bundesministerium der Finanzen (Zoll).
- **Warum es wichtig ist:** Direkte, verschwendete Beschaffung ohne Funktion.
- **Quelle:** https://www.tagesschau.de/wirtschaft/bundesrechnungshof-vorwuerfe-100.html
- **pmm-mcp:** `lookup_brh_findings("zoll")` / `lookup_brh_findings("smartphone")`.

### 4. Fregatten-Modernisierung — ≥20 Mio € zu viel (Verteidigung)
- **Was:** Bei der Modernisierung von vier Fregatten wurden mindestens 20 Mio € zu viel für die Besatzungs-Unterbringung ausgegeben, weil auf eine öffentliche Ausschreibung verzichtet wurde.
- **Wie viel:** **≥ 20.000.000 €**
- **Welches Ministerium:** Bundesministerium der Verteidigung.
- **Warum es wichtig ist:** Fehlende Ausschreibung = Wettbewerbsverzicht = Mehrkosten.
- **Quelle:** https://www.tagesschau.de/wirtschaft/bundesrechnungshof-vorwuerfe-100.html
- **pmm-mcp:** `lookup_brh_findings("verteidigung")`.

### 5. Europäische Klimaschutzinitiative — 120 Mio €, kaum Wirkung
- **Was:** Mit 120 Mio € geförderte Klimaschutzinitiative zeige kaum Wirkung.
- **Wie viel:** **120.000.000 €**
- **Welches Ministerium:** Bundesministerium für Wirtschaft und Klimaschutz.
- **Warum es wichtig ist:** Fördermittel ohne erkennbaren Effekt.
- **Quelle:** https://www.tagesschau.de/wirtschaft/bundesrechnungshof-vorwuerfe-100.html
- **pmm-mcp:** `lookup_brh_findings("klima")`.

### 6. Luftfahrtforschung — 300 Mio €/Jahr, Ziele unklar
- **Was:** Milliardenschwere Luftfahrtforschung wird jährlich mit 300 Mio € gefördert, obwohl Ziele und Notwendigkeit unklar seien.
- **Wie viel:** **300.000.000 € pro Jahr**
- **Welches Ministerium:** (Forschung/Wirtschaft).
- **Warum es wichtig ist:** Dauerförderung ohne klare Zielvorgabe.
- **Quelle:** https://www.tagesschau.de/wirtschaft/bundesrechnungshof-vorwuerfe-100.html
- **pmm-mcp:** `lookup_brh_findings("forschung")`.

### 7. IT-Projekt "Netze des Bundes" — 1,3 Mrd € im Blindflug
- **Was:** Beim 1,3 Mrd € teuren IT-Projekt "Netze des Bundes" riskiere die Regierung eine Umsetzung im "Blindflug", da grundlegende Planung fehle.
- **Wie viel:** **1.300.000.000 €**
- **Welches Ministerium:** Bundesministerium für Digitalisierung und Staatsmodernisierung.
- **Warum es wichtig ist:** Groß-IT-Projekt ohne Planung — bekanntes Misserfolgsmuster.
- **Quelle:** https://www.tagesschau.de/wirtschaft/bundesrechnungshof-vorwuerfe-100.html
- **pmm-mcp:** `lookup_brh_findings("it")` / `lookup_brh_findings("netze")`.

### 8. BRH Einzelplananalyse Bundeshaushalt 2026 (14.11.2025)
- **Was:** Gesamtausgaben 2026 inkl. Sondervermögen rund 630 Mrd € — fast jeder 3. Euro kreditfinanziert. Neue Schulden 2025–2029 rund 850 Mrd €; Verschuldung steigt bis 2029 auf 2,7 Billionen €. Investitionen insgesamt rückläufig.
- **Wie viel:** **630 Mrd €** Gesamtausgaben (2026, inkl. SV) · **850 Mrd €** neue Schulden 2025–2029 · **Zinsen > 66 Mrd €** (2029, Zinsquote fast 12 %).
- **Welches Ministerium:** Bundesministerium der Finanzen.
- **Warum es wichtig ist:** Strukturelle Schieflage — laufende Kosten steigen, Investitionen sinken.
- **Quelle:** https://www.bundesrechnungshof.de/SharedDocs/Kurzmeldungen/DE/2025/einzelplananalyse_2026/epa-2026-kurzmeldung.html
- **pmm-mcp:** `get_budget(2026)` / `compare_years(...)` / `detect_anomalies(2026)` — *Bundle hat aktuell nur 2024/2025; 2026/2027-Daten nachpflegen.*

### 9. Haushaltsentwurf 2027 — 203,7 Mrd € neue Schulden (06.07.2026)
- **Was:** Finanzminister Klingbeil stellt Entwurf für 2027 vor: 203,7 Mrd € neue Schulden (118,7 Mrd Kernhaushalt, 54,9 Mrd Infrastruktur-SV, 30 Mrd Bundeswehr-SV). Jeder 8. Euro im Kernhaushalt auf Pump. Etat Arbeit & Soziales erstmals >200 Mrd €. BA braucht +5,2 Mrd €.
- **Wie viel:** **203.700.000.000 €** neue Schulden 2027 · Etat Arbeit/Soziales **201,5 Mrd €** · BA-Mehrbedarf **5,2 Mrd €**.
- **Welches Ministerium:** Bundesministerium der Finanzen; BMAS (Arbeit & Soziales); BA.
- **Warum es wichtig ist:** Schuldenpfad wächst weiter; 2028 droht nächste Lücke.
- **Quelle:** https://www.tagesschau.de/inland/innenpolitik/haushaltsentwurf-ausschuss-klingbeil-100.html
- **pmm-mcp:** `get_budget(2027)` / `compare_years("Arbeit und Soziales", 2026, 2027)` — *Daten nachpflegen.*

---

## 🧭 Tool-Mapping (pmm-mcp)

| Fund | Tool, das es zeigen könnte | Status |
|---|---|---|
| BRH-Einzelbefunde 2–7 | `lookup_brh_findings("<keyword>")` | Noch **nicht** im Bundle `data/brh_findings.json` — Nachpflege nötig |
| Schulden 2026/2027, Etat-Arbeit | `get_budget(2026/2027)`, `compare_years`, `detect_anomalies` | Bundle hat nur 2024/2025 — Nachpflege nötig |
| Gesamtbild Verschuldung | `compute_distribution`, `compose_sankey_data` | Nutzbar sobald Daten aktuell |

*Hinweis: Dieser Agent schreibt nur in `agent-digests/` und `agent-logs/`. Die Datennachpflege in `pmm_mcp/data/` erfordert einen separaten Human-PR.*

---

## 📎 Quellen
- https://www.tagesschau.de/wirtschaft/bundesrechnungshof-vorwuerfe-100.html (Bemerkungen 2025, 10.12.2025)
- https://www.bundesrechnungshof.de/SharedDocs/Kurzmeldungen/DE/2025/bemerkungen-2025/kurzmeldung.html (offizielle BRH-Meldung)
- https://www.bundesrechnungshof.de/SharedDocs/Kurzmeldungen/DE/2025/einzelplananalyse_2026/epa-2026-kurzmeldung.html (Einzelplananalyse 2026)
- https://www.tagesschau.de/inland/innenpolitik/haushaltsentwurf-ausschuss-klingbeil-100.html (Haushaltsentwurf 2027, 06.07.2026)
- https://www.bundeshaushalt.de/ (amtliches Dashboard)
