# 💶 Money-Flow Digest — 2026-08-11

*Bürger-Watchdog für den Bundeshaushalt. Wo fließt Steuergeld hin — und wo geht es schief?*
Stand der Recherche: 2026-08-11. Quellen: Bundesrechnungshof (BRH), tagesschau, Handelsblatt, bundesrechnungshof.de.

---

## 🔴 Schwerpunkt: BRH „Bemerkungen 2025" (vorgelegt 10.12.2025)

Der Bundesrechnungshof wirft der Bundesregierung in 176 Seiten Verschwendung von
Steuergeldern und Fehlanreize vor. Zitat Präsident Kay Scheller: *"Deutschland
verschuldet sich in einer nie dagewesenen Dimension."*

### 1. Moselschleusen-Ausbau — 855 Mio. €, weder nötig noch wirtschaftlich
- **Was:** Geplanter Ausbau der Moselschleusen. Güterverkehr auf dem Fluss stark gesunken; defekte Schleusen ließen sich günstiger per Ersatzteile lösen.
- **Wie viel:** 855 Millionen €
- **Ressort:** Bundesministerium für Wohnen, Stadtentwicklung und Bauwesen (BMWSB) / Wasserstraßen
- **Warum es wichtig ist:** Steuergeld für ein Projekt ohne nachgewiesenen Nutzen.
- **Quelle:** https://www.tagesschau.de/wirtschaft/bundesrechnungshof-vorwuerfe-100.html · https://www.bundesrechnungshof.de/SharedDocs/Kurzmeldungen/DE/2025/bemerkungen-2025/kurzmeldung.html
- **pmm-mcp:** `lookup_brh_findings("Mosel")`, `get_budget(2025)` (Einzelplan 12 Verkehr)

### 2. Zoll-Smartphones — 35 Mio. € für 17.000 unbrauchbare Geräte
- **Was:** BMF beschaffte >17.000 Spezial-Smartphones für den Zoll, die für die vorgesehene verschlüsselte Kommunikation unbrauchbar waren; Großteil schon wieder ersetzt.
- **Wie viel:** 35 Millionen €
- **Ressort:** Bundesministerium der Finanzen (BMF, Klingbeil)
- **Warum es wichtig ist:** Beschaffungsversagen auf Kosten der Steuerzahler.
- **Quelle:** https://www.tagesschau.de/wirtschaft/bundesrechnungshof-vorwuerfe-100.html
- **pmm-mcp:** `lookup_brh_findings("Zoll")`, `detect_anomalies(2025)`

### 3. Fregatten-Modernisierung — mind. 20 Mio. € zu viel
- **Was:** Bei Modernisierung von vier Fregatten wurden mind. 20 Mio. € zu viel für Besatzungs-Unterbringung ausgegeben (Verzicht auf öffentliche Ausschreibung).
- **Wie viel:** ≥ 20 Millionen €
- **Ressort:** Bundesministerium der Verteidigung (Bundeswehr)
- **Quelle:** https://www.tagesschau.de/wirtschaft/bundesrechnungshof-vorwuerfe-100.html

### 4. Ärzte-Privatabrechnungen in Bundeswehrkrankenhäusern
- **Was:** Ausufernde Privatabrechnungen; Nebeneinkünfte teils das Vierfache des Jahresgehalts, während Soldaten schwer Facharzttermine bekommen.
- **Wie viel:** nicht beziffert
- **Ressort:** Verteidigung
- **Quelle:** https://www.tagesschau.de/wirtschaft/bundesrechnungshof-vorwuerfe-100.html

### 5. Handwerker-Steuerermäßigung — 2,4 Mrd. € Verzicht, Ziel verfehlt
- **Was:** BRH stuft die Steuerermäßigung für Handwerkerleistungen als "unwirksame Subvention" ein; Schwarzarbeit nicht eingedämmt.
- **Wie viel:** 2,4 Milliarden € (nur 2024 vom Fiskus verzichtet)
- **Ressort:** Finanzen
- **Quelle:** https://www.tagesschau.de/wirtschaft/bundesrechnungshof-vorwuerfe-100.html
- **pmm-mcp:** `lookup_brh_findings("Handwerker")`, `compare_years("Steuervergünstigungen", 2024, 2025)`

### 6. EU-Klimaschutzinitiative — 120 Mio. €, kaum Wirkung
- **Was:** Mit 120 Mio. € geförderte europäische Klimaschutzinitiative zeigt laut BRH kaum Wirkung.
- **Wie viel:** 120 Millionen €
- **Quelle:** https://www.tagesschau.de/wirtschaft/bundesrechnungshof-vorwuerfe-100.html

### 7. Luftfahrtforschung — 300 Mio. € / Jahr, Ziele unklar
- **Was:** Milliardenschwere Förderung; Ziele und Notwendigkeit unklar.
- **Wie viel:** 300 Millionen € jährlich
- **Ressort:** Forschung, Technologie und Raumfahrt (BMFTR)
- **Quelle:** https://www.tagesschau.de/wirtschaft/bundesrechnungshof-vorwuerfe-100.html

### 8. IT-Projekt „Netze des Bundes" — 1,3 Mrd. € im „Blindflug"
- **Was:** 1,3 Mrd. € teures IT-Projekt; BRH warnt vor Umsetzung im "Blindflug" wegen fehlender Grundplanung.
- **Wie viel:** 1,3 Milliarden €
- **Quelle:** https://www.tagesschau.de/wirtschaft/bundesrechnungshof-vorwuerfe-100.html

---

## 🟠 Schwerpunkt: Verteidigungsausgaben — BRH wirft „Tricks" vor
- **Was:** BRH kritisiert in deutlichen Worten „Tricks" bei Verteidigungsausgaben: aus „Whatever it takes!" darf kein verwaltungsseitiges „Geld spielt keine Rolle!" werden. Mis labeled spending (z. B. Straßensanierungen als Verteidigungsausgaben?) gefährdet den Kernauftrag.
- **Kontext:** Verteidigungsetat 2026 +32 % auf 83,7 Mrd. €, steigt auf 152,8 Mrd. € bis 2029 (NATO-Quote 3,5 % BIP). Klingbeil plant für 2025 Ausgaben i. H. v. 1,2 Mrd. € und weitere angesetzte Ausgaben.
- **Ressort:** Verteidigung / Finanzen
- **Quelle:** https://www.handelsblatt.com/politik/deutschland/haushalt-rechnungshof-wirft-regierung-tricks-bei-verteidigungsausgaben-vor/100140165.html · https://www.tagesschau.de/inland/innenpolitik/haushalt-2026-100.html
- **pmm-mcp:** `get_budget(2026)` (Einzelplan 14 Verteidigung), `compare_years("Verteidigung", 2025, 2026)`

---

## 🔵 Schwerpunkt: Bundeshaushalt 2026 & Schulden
### 9. Haushaltsentwurf 2026 — 520,5 Mrd. € Ausgaben, 174,3 Mrd. € neue Schulden
- **Was:** Klingbeil legt Entwurf vor. Größte Etats: Arbeitsministerium 197,4 Mrd. €, Verteidigung 83,7 Mrd. €.
- **Wie viel:** 520,5 Mrd. € Ausgaben · 174,3 Mrd. € neue Schulden (89,9 Mrd. € Kredite + 84,4 Mrd. € Sondervermögen)
- **Quelle:** https://www.tagesschau.de/inland/innenpolitik/haushalt-2026-100.html
- **pmm-mcp:** `get_budget(2026)`, `compute_distribution(2026)`

### 10. BRH-Einzelplananalyse 2026 — 630 Mrd. € gesamt, ~1/3 kreditfinanziert
- **Was:** Gesamtausgaben inkl. Sondervermögen ~630 Mrd. €; fast jeder 3. Euro kreditfinanziert. 2025–2029 neue Schulden ~850 Mrd. € (Verfassungsänderung Frühjahr 2025). Bundesschuld steigt bis 2029 auf 2,7 Billionen €. Zinsquote 2029 ~12 % = >66 Mrd. € Zinsen.
- **Wie viel:** 630 Mrd. € · 850 Mrd. € neue Schulden 2025–2029 · 2,7 Bio. € Schuldenstand 2029 · >66 Mrd. € Zinsen 2029
- **Quelle:** https://www.bundesrechnungshof.de/SharedDocs/Kurzmeldungen/DE/2025/einzelplananalyse_2026/epa-2026-kurzmeldung.html
- **pmm-mcp:** `get_budget(2026)`, `detect_anomalies(2026)`, `compose_sankey_data(2026)`

### 11. Haushaltslücke 2027–2029 — 172 Mrd. €
- **Was:** Durch Vorhaben der Bundesregierung klafft in der Finanzplanung 2027–2029 eine Lücke von rund 172 Mrd. €.
- **Wie viel:** 172 Milliarden €
- **Quelle:** https://www.tagesschau.de/inland/innenpolitik/haushaltsluecke-groesser-als-angeommen-100.html
- **pmm-mcp:** `compare_years` über Finanzplanungsjahre, `detect_anomalies`

---

## 📊 Zusammenfassung
- **Quantifizierbare Einzel-Vergeudung (einmalig):** ≈ 5,0 Mrd. € (Mosel 0,855 + Zoll 0,035 + Fregatten 0,020 + Handwerker 2,4 + Klima 0,120 + Netze 1,3 Mrd. €; zzgl. Luftfahrtforschung 0,3 Mrd. €/Jahr).
- **Schulden-Ausweitung (BRH-Warnung 2025–2029):** ≈ 850 Mrd. € neue Kredite; Bundesschuld → 2,7 Bio. €.
- **pmm-mcp:** Die meisten Befunde sind über `get_budget`, `detect_anomalies`, `compare_years` und `lookup_brh_findings` im Repo abrufbar — die kuratierten BRH-„Bemerkungen 2025" sollten ins `lookup_brh_findings`-Bundle aufgenommen werden.

*Watchdog ist read-only: dieser Digest ist ein Hinweis, kein Merge. Menschliche Prüfung erforderlich.*
