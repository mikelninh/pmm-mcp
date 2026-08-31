# Money-Flow Watch — 31.08.2026

Wohin fließt das Steuergeld? Drei Funde aus Bundeshaushalt und Bundesrechnungshof.

---

## Fund 1: Zinsen fressen 43,6 Milliarden — fast 10 Milliarden mehr als 2026

- **Was:** Im Regierungsentwurf für den Bundeshaushalt 2027 (Einzelplan 32 „Bundesschuld") sind Ausgaben von rund **43,61 Mrd. €** vorgesehen, davon rund **41,77 Mrd. €** reiner Schuldendienst.
- **Wie viel Geld:** +9,96 Mrd. € gegenüber 2026 (33,65 Mrd. €). Nettokreditaufnahme 2027: **118,73 Mrd. €** (2026: 97,96 Mrd. €). Zinsprognose: 55,2 Mrd. € (2028), 68,1 Mrd. € (2029), **80,7 Mrd. € (2030)**.
- **Welches Ministerium:** Bundesfinanzministerium (Einzelplan 32).
- **Warum es zählt:** Zinsen sind Geld, das keine Schule, keine Brücke und kein Krankenhaus baut. Bis 2030 verdoppeln sich die Zinsausgaben nahezu — jeder Euro davon ist im Haushalt blockiert. Erstmals sichtbar: 2,31 Mrd. € Zinsen allein für das Sondervermögen Infrastruktur und Klimaneutralität (2026: 673 Mio. €).
- **pmm-mcp-Bezug:** `get_budget` sollte Einzelplan 32 separat ausweisen; Anomalie-Heuristik: Warnung, wenn ein Einzelplan im Jahresvergleich > 25 % wächst (hier +29,6 %).

### EN
- **Headline:** Interest payments swallow €43.6 billion — almost €10 billion more than in 2026
- **What changed:** The 2027 federal budget draft (section 32, "Federal Debt") plans spending of about **€43.61bn**, of which about **€41.77bn** is pure debt service.
- **Why:** Higher debt levels and rising yields on federal securities, which the government attributes to the Iran war and the resulting inflation expectations.
- **Effective:** Budget year 2027 (government draft of 06.07.2026, parliamentary report of 21.08.2026).
- **Deadline:** Parliamentary budget deliberations in autumn 2026; final vote before the end of the year.
- **Who's affected:** All taxpayers — €43.61bn is unavailable for investment. Net new borrowing 2027: **€118.73bn** (2026: €97.96bn). Interest forecast: €55.2bn (2028), €68.1bn (2029), **€80.7bn (2030)**.
- **How:** Section 32 covers borrowing, debt service, guarantees. For the first time it shows €2.31bn of interest for the Infrastructure and Climate Neutrality special fund (2026: €673m).
- **Citizen tip:** Read section 32 in the budget document (Bundestag paper 21/7300) — it shows how much of your taxes is already spoken for before any policy is funded.

---

## Fund 2: Bundesrechnungshof — „Der Bund lebt über seine Verhältnisse"

- **Was:** Der Bundesrechnungshof wirft Finanzminister Lars Klingbeil vor, den Bund in eine Schuldenspirale zu treiben: „Wer plant, im Jahr 2026 fast jeden dritten Euro ‚auf Pump' zu finanzieren, ist von einer soliden Finanzwirtschaft weit entfernt."
- **Wie viel Geld:** Ausgaben 2026 rund **520 Mrd. €**, davon nahezu jeder dritte Euro kreditfinanziert.
- **Welches Ministerium:** Bundesfinanzministerium.
- **Warum es zählt:** Der Rechnungshof ist die unabhängige Kontrollinstanz der Steuerzahler. Wenn er von „Scheinsicherheit" und fehlender Konsolidierungsstrategie spricht, ist das eine Warnung, dass künftige Haushalte durch Kürzungen bei Förderprogrammen und Subventionen ausgeglichen werden müssen — was der Minister selbst nicht ausschließt.
- **pmm-mcp-Bezug:** Kennzahl „Kreditfinanzierungsquote" (Nettokreditaufnahme / Gesamtausgaben) als eigenes Feld in `get_budget`; Anomalie-Flag ab > 20 %.

### EN
- **Headline:** Federal Court of Audit: "The federal government is living beyond its means"
- **What changed:** The Bundesrechnungshof accuses Finance Minister Lars Klingbeil of driving the federal government into a debt spiral: "Anyone planning to finance almost every third euro in 2026 on credit is far from sound financial management."
- **Why:** No credible consolidation strategy; the auditors call balanced-looking budgets "false security".
- **Effective:** Assessment on the 2026 budget, published ahead of its introduction in the Bundestag.
- **Deadline:** Autumn 2026 budget deliberations — this is when cuts would be decided.
- **Who's affected:** Recipients of subsidies and funding programmes; spending 2026 is about **€520bn**, with nearly every third euro credit-financed. The minister does not rule out cutting or scrapping funding programmes, subsidies or other entitlements.
- **How:** The audit office demands consolidation, investment and debt reduction at the same time.
- **Citizen tip:** If you depend on a federal funding programme, plan for it being cut — apply early rather than late.

---

## Fund 3: Subventionen — 21 Milliarden Mindereinnahmen, nur 3 Milliarden Abbau

- **Was:** Der Bundesrechnungshof kritisiert die Subventionspolitik deutlich; die Steuervergünstigungen steigen 2026 auf rund **21 Mrd. € Mindereinnahmen**. Die Bundesregierung beziffert den Subventionsabbau für 2027 dagegen auf knapp **3 Mrd. €**.
- **Wie viel Geld:** 21 Mrd. € entgangene Einnahmen vs. 3 Mrd. € Einsparung — eine Lücke von rund 18 Mrd. €.
- **Welches Ministerium:** Bundesfinanzministerium (Subventionsbericht), betroffen sind mehrere Ressorts.
- **Warum es zählt:** Subventionen sind Geld, das nie in der Kasse ankommt und deshalb in keiner Ausgabenspalte auffällt. Der Rechnungshof ist erkennbar verärgert, weil Vergünstigungen wachsen, während gleichzeitig Rekordschulden aufgenommen werden.
- **pmm-mcp-Bezug:** neue Datenquelle „Subventionsbericht" neben dem Haushaltsplan; Heuristik: Steuervergünstigung wächst, obwohl Ressortausgaben gekürzt werden → Flag.

### EN
- **Headline:** Subsidies: €21 billion in forgone revenue, only €3 billion cut
- **What changed:** The Federal Court of Audit sharply criticises subsidy policy; tax breaks rise in 2026 to around **€21bn in forgone revenue**. The federal government, by contrast, puts subsidy reduction for 2027 at just under **€3bn**.
- **Why:** Subsidies grow while record borrowing continues; the auditors are visibly annoyed.
- **Effective:** 2026 (forgone revenue) and 2027 (planned reduction).
- **Deadline:** Budget 2027 deliberations, autumn 2026.
- **Who's affected:** Taxpayers in general — €21bn forgone versus €3bn saved leaves a gap of about €18bn. Several ministries are involved; the Federal Ministry of Finance compiles the subsidy report.
- **How:** Tax breaks never appear as spending, so they escape the usual budget scrutiny.
- **Citizen tip:** Check the federal subsidy report ("Subventionsbericht") to see which tax breaks you could legally claim — and which ones your taxes are funding.

---

## Quellen

- https://www.bundestag.de/presse/hib/kurzmeldungen-1205514 (Bundestag, hib 656/2026, 21.08.2026 — Zinsausgaben, Einzelplan 32)
- https://dserver.bundestag.de/btd/21/073/2107300.pdf (Regierungsentwurf Bundeshaushalt 2027, Drucksache 21/7300)
- https://dserver.bundestag.de/btd/21/073/2107301.pdf (Finanzplan bis 2030, Drucksache 21/7301)
- https://www.tagesschau.de/inland/innenpolitik/bundesrechnungshof-gutachten-etat-2026-100.html (tagesschau — BRH-Kritik am Etat 2026)
- https://www.zeit.de/politik/deutschland/2026-07/bundeshaushalt-2027-lars-klingbeil-regierungsentwurf-neuverschuldung-investitionen (ZEIT — Neuverschuldung 2027)
- https://table.media/berlin/news/subventionen-deutliche-kritik-des-bundesrechnungshofes (Table.Media — BRH-Kritik an Subventionen)
- https://www.bundesregierung.de/breg-de/aktuelles/bundeshaushalt-2027-beschlossen-2446026 (Bundesregierung — Subventionsabbau 2027)
- https://www.bundesrechnungshof.de (Bundesrechnungshof, Startseite)

*Automatisch erstellt vom Money-Flow-Watch-Agent. Keine Rechtsberatung. Zahlen bitte an der Primärquelle prüfen.*
