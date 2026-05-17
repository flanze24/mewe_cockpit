# Recherche-Workflow: Reg-Reporting-Cockpit

**Internes Arbeitsmittel · S Rating und Risikosysteme GmbH**  
**Version 1.1 · Stand: 2026-05-16**

Dieser Workflow beschreibt, welche Quellen in welcher Reihenfolge geprüft werden, um neue regulatorische Inhalte zu identifizieren und als `vorschlaege.json` bereitzustellen. Der Workflow ist datumssensitiv: Jeder Lauf prüft ausschließlich Inhalte, die seit dem letzten Ausführungsdatum (`letzte_recherche`) neu veröffentlicht wurden.

---

## Grundprinzip

```
letzte_recherche = Datum des letzten Workflow-Laufs (aus _meta der vorherigen vorschlaege.json)
neue Inhalte = alles mit Datum > letzte_recherche
Ausgabe = vorschlaege.json (zur manuellen Freigabe über update_tool.html)
```

Jeder Eintrag in `vorschlaege.json` erhält:
- `fundort`: die URL, unter der der Inhalt gefunden wurde
- `gefunden_am`: das Datum des Recherche-Laufs (ISO 8601)
- `id` mit Präfix `vorschlag-` (z. B. `vorschlag-pub-001`)

---

## Schritt 1: EBA – Publikationen & Fristen

### Quelle
**EBA Publications-Seite** mit thematischer Filterung per URL-Parameter

### URLs (je Topic-ID ein separater Aufruf)

```
https://www.eba.europa.eu/publications-and-media/publications?document_type=All&media_topics=XXX
```

| Topic | ID |
|---|---|
| Supervisory reporting | 215 |
| Credit risk | 234 |
| Own funds | 221 |
| Operational risk | 223 |
| Large exposures | 229 |
| Leverage ratio | 228 |
| Liquidity risk | 227 |
| Market risk, counterparty credit risk and CVA | 225 |
| Simplification | 5729 |
| SREP and Pillar 2 | 214 |
| Transparency and Pillar 3 | 213 |
| Benchmarking | 212 |
| Sustainable finance (ESG) | 5214 |
| Securitisation and Covered Bonds | 216 |
| Model validation (IRBA) | 224 |
| Recovery, resolution and DGS | 218 |
| Accounting and auditing | 238 |
| External Credit Assessment Institutions (ECAI) | 233 |
| Other topics | 222 |

### Logik

1. Jeden der 19 Topic-URLs aufrufen
2. Publikationsliste nach Datum filtern: nur Einträge mit `datum > letzte_recherche`
3. Für jede neue Publikation prüfen:
   - Hat sie eine **Frist** (Konsultationsfrist oder Umsetzungsdeadline)? → separater Eintrag in `fristen`
   - Ist sie eine **Konsultation (CP)**? → Status `konsultation`
   - Ist sie **Final/ITS/RTS**? → Status `final` oder `in-kraft`
4. Dubletten-Check: Titel gegen vorhandene `daten.json`-Einträge normalisiert vergleichen

### Ausgabe
- Einträge in `publikationen` mit Typ, Meldebereich, Status, URL
- Ggf. begleitende Einträge in `fristen` mit Fälligkeitsdatum und Dringlichkeit

---

## Schritt 2: EBA Reporting Framework / DPM-Versionen

### Quelle
**EBA Reporting Frameworks Übersichtsseite**

```
https://www.eba.europa.eu/risk-analysis-and-data/reporting-frameworks
```

### Logik

1. Übersichtsseite laden und alle DPM-Versionskacheln extrahieren
2. Versionsliste mit bekannten DPM-Versionen aus `daten.json` vergleichen
3. **Neue DPM-Version erkannt** (z. B. 4.5, 5.0):
   - Detail-Seite der neuen Version aufrufen
   - Beschreibung, Anwendungsdatum, Neuerungen und Modulliste extrahieren
   - Eintrag in `dpm_versionen` erstellen
4. **Bestehende Version aktualisiert** (neue Validierungsregeln, Format-Updates):
   - Publikation als Eintrag in `publikationen` anlegen (Typ: „Technical Standard")
   - Frist prüfen und ggf. in `fristen` aufnehmen

### Worauf achten
- Neue Hauptversionen (4.x → 5.x): vollständiger `dpm_versionen`-Eintrag
- Neue Validierungsregeln (z. B. VR-Update-Pakete): `publikationen`-Eintrag
- Neue Format-/Taxonomie-Vorgaben: `publikationen`-Eintrag
- ITS 4.4 Simplification Package für SNCI: `simplification_its`-Einträge prüfen

### Ausgabe
- Neue Einträge in `dpm_versionen`
- Ggf. begleitende Einträge in `publikationen` für Teilupdates

---

## Schritt 3: EBA Single Rulebook Q&A

### Quelle
**EBA Single Rulebook Q&A-Datenbank (Suchergebnis-URL)**

```
https://www.eba.europa.eu/single-rule-book-qa/all?qa_final_publishing_date_start=YYYY-MM-DD&media_topics=215
```

> **Wichtig (Testlauf-Erkenntnis):** Der URL-Parameter `qa_final_publishing_date_start` funktioniert auf der Pfad-URL `/single-rule-book-qa/all` korrekt und liefert sofort gefilterte Ergebnisse – **ohne JavaScript-Formular-Interaktion**. Die Basis-URL `/single-rule-book-qa` (ohne `/all`) zeigt dagegen nur die Startseite, kein Suchergebnis. `media_topics=215` erweitert die Suche auf verwandte Reporting-Themen (nicht nur „Supervisory Reporting" i. e. S., sondern auch BRRD Reporting, COREP, Liquidity, Credit Risk, DORA, IRRBB, MREL, MiCAR).

### Paginierung beachten

Die Ergebnisseite listet **20 Q&As pro Seite**. Für Zeiträume mit mehr als 20 neuen Q&As muss die Folgeseite aufgerufen werden:

```
https://www.eba.europa.eu/single-rule-book-qa/all?qa_final_publishing_date_start=YYYY-MM-DD&media_topics=215&page=1
```

Prüfung ob weitere Seiten folgen:
```javascript
!!document.querySelector('.pager__item--next a')  // true = weitere Seite vorhanden
```

### Extraktion pro Seite

```javascript
Array.from(document.querySelectorAll('article')).map(a => ({
  title:  a.querySelector('h2, h3, h4').textContent.trim(),
  id:     a.textContent.match(/ID:\s*(\d{4}_\d+)/)?.[1],
  date:   a.textContent.match(/Published as final Q&A:\s*(\d{2}\/\d{2}\/\d{4})/)?.[1],
  topic:  a.textContent.match(/Topic:\s*([^\n\r]+)/)?.[1].trim(),
  href:   a.querySelector('a')?.href
}));
```

### Logik

1. URL mit `qa_final_publishing_date_start=letzte_recherche` aufrufen
2. Alle Seiten paginiert durchlaufen, bis keine weitere Seite mehr vorhanden
3. Für jeden Q&A-Eintrag: Datum von `DD/MM/YYYY` → `YYYY-MM-DD` umrechnen
4. Relevanz anhand des `topic`-Feldes einschätzen (siehe Relevanz-Tabelle unten)
5. Jeden Q&A als **individuellen Eintrag** in `eba_qa` anlegen – **kein Sammeleintrag**

### Zu überwachende Topics (vollständige Liste)

Die folgenden Topics sind für den Recherche-Lauf relevant. Q&As, deren `topic`-Feld einem dieser Einträge entspricht, werden als Einzeleintrag in `eba_qa` aufgenommen. Q&As aus anderen Topics (z. B. MiCAR, DORA, Anti-Money Laundering) werden **nicht** übernommen.

**Supervisory Reporting (alle Unterthemen):**
- Supervisory reporting – COREP (incl. IP Losses)
- Supervisory reporting – FINREP (incl. FB&NPE)
- Supervisory reporting – Large Exposures
- Supervisory reporting – Leverage ratio
- Supervisory reporting – Liquidity (LCR, NSFR, AMM)
- Supervisory reporting – IRRBB
- Supervisory reporting – Supervisory Benchmarking
- Supervisory reporting – Asset Encumbrance
- Supervisory reporting – Funding Plans
- Supervisory reporting – Other

**Risikotypen & Kapitalanforderungen:**
- Credit risk
- Credit Risk – Non performing exposures / loan origination
- Capital requirements
- Own funds
- Operational risk
- Large exposures
- Leverage ratio
- Liquidity risk
- Market risk
- Model validation
- Securitisation and Covered Bonds
- Simple Transparent and Standardised securitisation
- Interest Rate Risk for Banking Book (IRRBB)
- Concentration risk
- Prudential consolidation

**Aufsicht & Offenlegung:**
- Supervisory review and evaluation (SREP) and Pillar 2
- Transparency and Pillar 3
- External Credit Assessment Institutions (ECAI)
- Accounting and auditing
- Other topics / Other issues

**Abwicklung & MREL:**
- BRRD Reporting
- MREL
- Recovery plans
- Resolution plans

### Mapping: EBA Topic → Meldebereich

Jedem Q&A-Eintrag wird anhand des `topic`-Feldes ein `meldebereich` zugewiesen. Die folgende Tabelle ist verbindlich; bei unbekannten Topics Fallback auf `uebergreifend`.

| EBA Topic | `meldebereich` |
|---|---|
| Supervisory reporting – COREP (incl. IP Losses) | `corep` |
| Supervisory reporting – FINREP (incl. FB&NPE) | `finrep` |
| Supervisory reporting – Large Exposures | `large-exposure` |
| Supervisory reporting – Leverage ratio | `leverage-ratio` |
| Supervisory reporting – Liquidity (LCR, NSFR, AMM) | `liquiditaet` |
| Supervisory reporting – Asset Encumbrance | `finrep` |
| Supervisory reporting – Funding Plans | `finrep` |
| Supervisory reporting – IRRBB | `uebergreifend` |
| Supervisory reporting – Supervisory Benchmarking | `corep` |
| Supervisory reporting – Other | `uebergreifend` |
| Credit risk | `corep` |
| Credit Risk – Non performing exposures / loan origination | `corep` |
| Capital requirements | `corep` |
| Own funds | `corep` |
| Operational risk | `corep` |
| Large exposures | `large-exposure` |
| Leverage ratio | `leverage-ratio` |
| Liquidity risk | `liquiditaet` |
| Market risk | `corep` |
| Model validation | `corep` |
| Securitisation and Covered Bonds | `corep` |
| Simple Transparent and Standardised securitisation | `corep` |
| Interest Rate Risk for Banking Book (IRRBB) | `uebergreifend` |
| Concentration risk | `uebergreifend` |
| Prudential consolidation | `uebergreifend` |
| Supervisory review and evaluation (SREP) and Pillar 2 | `uebergreifend` |
| Transparency and Pillar 3 | `offenlegung` |
| External Credit Assessment Institutions (ECAI) | `corep` |
| Accounting and auditing | `finrep` |
| Other topics / Other issues | `uebergreifend` |
| BRRD Reporting | `abwicklung` |
| MREL | `abwicklung` |
| Recovery plans | `abwicklung` |
| Resolution plans | `abwicklung` |

> **Hinweis:** Taucht ein Topic auf, das nicht in dieser Tabelle steht, `meldebereich` auf `uebergreifend` setzen. Das Feld kann im `update_tool.html` beim Review manuell überschrieben werden.

---

### Detailseite aufrufen und Zusammenfassung erstellen

Für jeden Q&A-Eintrag **die Detailseite aufrufen** (`url`) und auf Basis von Frage und Antwort eine **kurze Zusammenfassung (2–3 Sätze)** formulieren. Die Zusammenfassung soll den Kern der Fragestellung und die wesentliche Aussage der EBA-Antwort in verständlicher Sprache wiedergeben — kein wörtliches Zitat, sondern eine prägnante Inhaltsangabe.

Falls die Detailseite nicht erreichbar ist: `"beschreibung": ""` setzen — der Hinweis im `update_tool.html` erinnert daran, die Zusammenfassung manuell zu ergänzen.

### Ausgabe
- Individuelle Einträge in `eba_qa` – je Q&A ein Datensatz mit `qa_id`, `titel`, `topic`, `meldebereich`, `datum_veroeffentlichung`, `beschreibung`, `relevanz`, `url`
- Das Feld `meldebereich` wird anhand der Mapping-Tabelle oben aus dem `topic`-Feld abgeleitet – immer befüllen, Fallback `uebergreifend`
- Das Feld `beschreibung` enthält eine kurze Zusammenfassung von Frage und Antwort (oder `""` wenn die Seite nicht erreichbar war)

---

## Schritt 4: BaFin

### Vorbemerkung
BaFin hat im Jahr 2025 einen kompletten Website-Relaunch durchgeführt. Alle alten URLs sind ungültig. Die neue URL-Struktur liegt unter:

```
https://www.bafin.de/unternehmen-maerkte/
```

### Relevanz-Filter
Nur Einträge berücksichtigen, die im Titel einen der folgenden Suffixe tragen:
- **(BA)** = Bankenaufsicht
- **(A)** = Abwicklung

### Zu überwachende Bereiche

#### 4a: Recht & Regelungen – Rundschreiben (finalisiert)
```
https://www.bafin.de/DE/unternehmen-maerkte/recht-regelungen/verwaltungspraxis/rundschreiben/rundschreiben_node.html
```
Neue Einträge seit `letzte_recherche` extrahieren. Filter: nur (BA) und (A).

#### 4b: Konsultationen & Anhörungen (Entwürfe)
```
https://www.bafin.de/DE/unternehmen-maerkte/recht-regelungen/konsultationen/konsultationen_node.html
```
Enthält Entwürfe zukünftiger Rundschreiben noch vor Finalisierung. Filter: (BA) und (A) im Titel.
**Wichtig:** Konsultationsfristen immer in `fristen` aufnehmen. Fristen sind oft kurz (4–6 Wochen).

#### 4c: Auslegungsentscheidungen
```
https://www.bafin.de/DE/unternehmen-maerkte/recht-regelungen/verwaltungspraxis/auslegungsentscheidungen/auslegungsentscheidungen_node.html
```
Neue Auslegungsentscheidungen seit `letzte_recherche` prüfen. Relevanzfilter: Bankaufsicht / CRR / COREP-Bezug.

#### 4d: Makroprudenzielle Aufsicht (Pufferanforderungen)
```
https://www.bafin.de/unternehmen-maerkte/pruefung-aufsicht/makroprudenzielle-aufsicht/
```
Monitoren auf:
- Systemrisikopuffer-Festsetzungen (§ 10e KWG)
- Antizyklischer Kapitalpuffer-Änderungen
- Sonstige makroprudenzielle Maßnahmen

#### 4e: Aufsichtsmitteilungen (operative Klarstellungen, IP-Losses etc.)
```
https://www.bafin.de/unternehmen-maerkte/pruefung-aufsicht/aufsichtsmitteilungen/
```
Relevanz: Klarstellungen zu COREP/FINREP, Eigenmittelthemen, IP-Losses.

### Logik
1. Alle fünf Bereiche aufrufen
2. Datum prüfen: nur Einträge mit `datum > letzte_recherche`
3. Suffix-Filter (BA)/(A) anwenden (außer Konsultationen: dort Entwurf-Titel prüfen)
4. Einträge in `publikationen` oder `fristen` (wenn Konsultationsfrist enthalten) anlegen

### Ausgabe
- Einträge in `publikationen` (Typ: „Rundschreiben", „Aufsichtsmitteilung", „Makroprudenzielle Maßnahme")
- Ggf. Einträge in `fristen`

---

## Schritt 5: Bundesbank & EZB

### 5a: Bundesbank – Europäisches Meldewesen (Bankenaufsicht)

**URL:**
```
https://www.bundesbank.de/de/service/meldewesen/bankenaufsicht/europaeisches-meldewesen
```

Abgedeckte Module: COREP, FINREP, AE (Asset Encumbrance), DORA, ESG, FICOD, FP (Funding Plans), G-SII, IRRBB, IPU, REM (Remuneration), SBP (Supervisory Benchmarking)

**Logik:** Prüfen ob neue Rundschreiben, Hinweise oder geänderte Meldevorgaben für die genannten Module veröffentlicht wurden. Datum-Filter: `datum > letzte_recherche`.

---

### 5b: Bundesbank – Nationales Meldewesen (Bankenaufsicht)

**URL:**
```
https://www.bundesbank.de/de/service/meldewesen/bankenaufsicht/nationales-meldewesen
```

Abgedeckte Module: FinaRisikoV, KWG-Meldewesen, Millionenkreditmeldewesen, LiqV, AnzV

Besonders beachten: **Validierungsregeln PRISMA** (Regelkatalog wird laufend aktualisiert – letztes Update: 31.03.2026)

---

### 5c: Bundesbank – AnaCredit Rundschreiben

**URL (Suchergebnis-Link):**
```
https://www.bundesbank.de/action/de/730314/bbksearch?tfi-730324=586682
```

**Logik:**
1. Rundschreiben-Suchergebnisse für das Thema „AnaCredit" laden
2. Nur Rundschreiben mit Datum > `letzte_recherche` berücksichtigen
3. Titel und PDF-Link extrahieren
4. Eintrag in `publikationen` anlegen (Quelle: Bundesbank, Typ: „Rundschreiben", Meldebereich: `anacredit`)

---

### 5d: Bundesbank – WIFSta (Wohnimmobilienfinanzierungsstatistik)

**URL (Suchergebnis-Link):**
```
https://www.bundesbank.de/action/de/730314/bbksearch?tfi-730324=869394
```

**Hintergrund:** Die WIFSta ist eine Bundesbank-Datenerhebung über die Ausgestaltung von Wohnimmobilienfinanzierungen in Deutschland (Rechtsgrundlage: Bundesbank-Allgemeinverfügung gem. § 18 BBankG). Betroffen sind alle finanziellen Kapitalgesellschaften (inkl. Sparkassen) ab bestimmten Schwellenwerten.

**Logik:**
1. Rundschreiben-Suchergebnisse für das Thema „Wohnimmobilienfinanzierungen" laden
2. Nur Rundschreiben mit Datum > `letzte_recherche` berücksichtigen
3. Eintrag in `publikationen` anlegen (Quelle: Bundesbank, Typ: „Rundschreiben", Meldebereich: `wifsta`)

---

### 5e: EZB – Integrated Reporting Framework (IReF)

**URL:**
```
https://www.ecb.europa.eu/stats/ecb_statistics/reporting/IReF/html/index.en.html
```

**Aktueller Status (Stand Mai 2026):**
- IReF-Reporting geplant ab **Q4 2029**
- Detaillierter Implementierungsplan geplant für **H1 2026** (noch ausstehend)
- Draft der **IReF-Verordnung** in Vorbereitung (öffentliche Konsultation folgt)

**Logik:**
- Seite auf neue Dokumente unter „Programme updates" prüfen
- Besonders beachten: Veröffentlichung des Draft IReF Regulation und der Konsultationsunterlagen
- Neue Dokumente → Eintrag in `publikationen` (Quelle: EZB, Typ: „Konsultation (CP)" oder „Verordnung")
- Konsultationsfristen → Eintrag in `fristen`

---

## Mapping: Quellen zu Cockpit-Feldern

| Quelle | `quelle` | typische `typen` | `meldebereich` |
|---|---|---|---|
| EBA | `EBA` | Konsultation (CP), Final Rule, ITS, RTS, Opinion, Guidelines | corep, finrep, anacredit, uebergreifend, … |
| BaFin | `BaFin` | Rundschreiben, Aufsichtsmitteilung, Makroprudenzielle Maßnahme | uebergreifend, corep, finrep |
| Bundesbank | `Bundesbank` | Rundschreiben, Technischer Hinweis | anacredit, finrep, corep, nationales-meldewesen |
| EZB | `EZB` | Verordnung, Konsultation (CP), Technischer Standard | anacredit, iref |

---

## Schritt 6: EUR-Lex – EU-Amtsblatt (OJ L)

### Hintergrund

Im EU-Amtsblatt (OJ L-Serie) werden verbindliche Rechtsakte veröffentlicht: neue Verordnungen und Richtlinien (CRR, CRD, DORA usw.) sowie Durchführungs- und Delegierte Verordnungen (ITS/RTS), die von der EBA entwickelt und von der Europäischen Kommission erlassen werden. EUR-Lex ist die offizielle Datenbank.

### Strategie: Zwei komplementäre Ansätze

#### Ansatz A: CELEX-Verfolgung (primär, zielgenau)

Für jede der unten aufgeführten Basisverordnungen die EUR-Lex-Dokumentseite aufrufen und neue Einträge unter **„Geändert durch"** seit `letzte_recherche` extrahieren.

**URL-Muster:**
```
https://eur-lex.europa.eu/legal-content/DE/ALL/?uri=CELEX:[CELEX-NR]
```

**Monitoring-Liste der Basisverordnungen:**

| Regelwerk | CELEX-Nr. | Inhalt |
|---|---|---|
| COREP/FINREP ITS (CRR3, ab 2025) | `32024R3117` | Aufsichtliche Meldungen — aktuelle Hauptverordnung |
| COREP/FINREP ITS (alt, bis 31.12.2026) | `32021R0451` | Aufsichtliche Meldungen — Übergangsversion |
| CRR3 | `32024R1623` | Capital Requirements Regulation 3 |
| CRR (Basisregulierung) | `32013R0575` | Capital Requirements Regulation |
| CRD6 | `32024L1619` | Capital Requirements Directive 6 |
| CRD IV (Basisregulierung) | `32013L0036` | Capital Requirements Directive IV |
| BRRD | `32014L0059` | Bank Recovery and Resolution Directive |
| SRMR | `32014R0806` | Single Resolution Mechanism Regulation |
| DORA | `32022R2554` | Digital Operational Resilience Act |
| AnaCredit (EZB-Verordnung) | `32016R0867` | EZB-Verordnung über Kreditdaten |

**Logik:**
1. Jede URL aus der Monitoring-Liste aufrufen
2. Die „Geändert durch"-Tabelle parsen
3. Nur Einträge mit Datum > `letzte_recherche` extrahieren
4. CELEX-Nummer und Datum des ändernden Rechtsakts notieren
5. Für jeden neuen Akt die EUR-Lex-Seite aufrufen und Titel + Inhalt extrahieren
6. Eintrag in `publikationen` anlegen (Typ: „ITS", „RTS", „Verordnung", „Richtlinie")
7. Anwendungsdatum als `frist`-Eintrag ergänzen, wenn vorhanden

#### Ansatz B: OJ L Datumsansicht (ergänzend, für neue Hauptrechtsakte)

Für Rechtsakte, die keine bekannte Basisverordnung ändern (z. B. völlig neue Verordnungen), wird die OJ-Tagesansicht für den Zeitraum seit `letzte_recherche` geprüft.

**URL:**
```
https://eur-lex.europa.eu/oj/direct-access.html
```

Dort nach OJ-Serie L und Datumsbereich filtern. Aus der Trefferliste alle Akte herausfiltern, deren Titel auf Meldewesen-Relevanz hinweist (Suchbegriffe: „Kreditinstitut", „Meldungen", „Eigenmittel", „Kapitalanforderungen", „aufsichtlich", „Abwicklung").

### Hinweis zum COREP/FINREP-Übergang (ITS-Generationswechsel)

Die COREP/FINREP ITS ist gerade im Generationswechsel:
- **32021R0451** (alt): gilt teilweise bis 31.12.2026
- **32024R3117** (neu, CRR3): ab 1.1.2025 schrittweise anwendbar, löst 32021R0451 ab

Beide Verordnungen müssen parallel überwacht werden, bis der Übergang abgeschlossen ist.

### Ausgabe
- Einträge in `publikationen` (Typ: „Verordnung", „Richtlinie", „ITS", „RTS", „Delegierte Verordnung")
- Einträge in `fristen` für Anwendungsdaten und Umsetzungsfristen
- Quelle: `EU-Kommission` (für ITS/RTS) oder `EU-Parlament/Rat` (für Hauptrechtsakte)

---

## Relevanz-Mapping (Sparkassen-Fokus)

| Institutstyp | Beschreibung |
|---|---|
| `SI` | Significant Institution (direkt EZB-beaufsichtigt) |
| `LSI` | Less Significant Institution (BaFin / Bundesbank) |
| `SNCI` | Small and Non-Complex Institution (Vereinfachungen nach ITS 4.4) |
| `Klein` | Kleinst-Institute mit weiteren Erleichterungen |

Sparkassen sind typischerweise **LSI** oder **SNCI**. Inhalte, die ausschließlich SIs betreffen, werden mit entsprechender Relevanz-Markierung aufgenommen, aber als nachrangig eingestuft.

---

## Dringlichkeits-Logik für Fristen

Die Dringlichkeit wird **nicht** in der `vorschlaege.json` gesetzt — das Cockpit berechnet sie automatisch und dynamisch aus dem heutigen Datum:

| Dringlichkeit | Kriterium (Tage bis Frist) |
|---|---|
| `kritisch` | 0 – 90 Tage |
| `wichtig` | 91 – 180 Tage |
| `geplant` | 181 – 365 Tage oder bereits vergangen |
| `strategisch` | > 365 Tage |

Das Feld `dringlichkeit` in der JSON muss **nicht befüllt** werden und wird vom Cockpit ignoriert.

---

## Ausgabe-Format: `vorschlaege.json`

```json
{
  "_meta": {
    "recherchiert_am": "YYYY-MM-DD",
    "recherchiert_von": "Claude",
    "quellen_gecheckt": [
      "eba.europa.eu/publications-and-media/publications",
      "eba.europa.eu/risk-analysis-and-data/reporting-frameworks",
      "eba.europa.eu/single-rule-book-qa/all?qa_final_publishing_date_start=YYYY-MM-DD&media_topics=215",
      "bafin.de/unternehmen-maerkte/recht-regelungen",
      "bafin.de/unternehmen-maerkte/pruefung-aufsicht/makroprudenzielle-aufsicht",
      "bafin.de/unternehmen-maerkte/pruefung-aufsicht/aufsichtsmitteilungen",
      "bundesbank.de/de/service/meldewesen/bankenaufsicht/europaeisches-meldewesen",
      "bundesbank.de/de/service/meldewesen/bankenaufsicht/nationales-meldewesen",
      "bundesbank.de/action/de/730314/bbksearch?tfi-730324=586682",
      "bundesbank.de/action/de/730314/bbksearch?tfi-730324=869394",
      "ecb.europa.eu/stats/ecb_statistics/reporting/IReF/html/index.en.html",
      "eur-lex.europa.eu/legal-content/DE/ALL/?uri=CELEX:32024R3117",
      "eur-lex.europa.eu/legal-content/DE/ALL/?uri=CELEX:32021R0451",
      "eur-lex.europa.eu/legal-content/DE/ALL/?uri=CELEX:32024R1623",
      "eur-lex.europa.eu/legal-content/DE/ALL/?uri=CELEX:32013R0575",
      "eur-lex.europa.eu/legal-content/DE/ALL/?uri=CELEX:32013L0036",
      "eur-lex.europa.eu/legal-content/DE/ALL/?uri=CELEX:32014L0059",
      "eur-lex.europa.eu/legal-content/DE/ALL/?uri=CELEX:32014R0806",
      "eur-lex.europa.eu/legal-content/DE/ALL/?uri=CELEX:32022R2554",
      "eur-lex.europa.eu/legal-content/DE/ALL/?uri=CELEX:32016R0867",
      "eur-lex.europa.eu/oj/direct-access.html"
    ],
    "zeitraum": "ab YYYY-MM-DD (letzte Recherche)",
    "hinweis": "Vorschlaege zur Aufnahme in daten.json – Review ueber update_tool.html"
  },
  "publikationen": [],
  "fristen": [],
  "eba_qa": [
    {
      "id": "vorschlag-qa-001",
      "qa_id": "2026_7731",
      "titel": "COREP Additional Liquidity Monitoring Metrics – technical implementation of DPM v4.2",
      "topic": "Supervisory reporting - Liquidity (LCR, NSFR, AMM)",
      "meldebereich": "liquiditaet",
      "datum_veroeffentlichung": "2026-03-13",
      "beschreibung": "Klärt, wie Template C 66.01 unter DPM v4.2 technisch zu befüllen ist. Die EBA bestätigt, dass bei Widersprüchen zwischen Taxonomie und ITS-Anleitung die ITS-Vorgabe Vorrang hat.",
      "relevanz": {"institut": ["SI", "LSI", "SNCI"]},
      "url": "https://www.eba.europa.eu/single-rule-book-qa/qna/view/publicId/2026_7731",
      "fundort": "https://www.eba.europa.eu/single-rule-book-qa/all?qa_final_publishing_date_start=YYYY-MM-DD&media_topics=215",
      "gefunden_am": "YYYY-MM-DD"
    }
  ],
  "dpm_versionen": []
}
```

---

## Workflow-Ablauf (Zusammenfassung)

```
1. letzte_recherche-Datum aus vorherigem _meta lesen
2. Schritt 1: EBA Publications (19 Topic-URLs)
   → neue Publikationen + Fristen sammeln
3. Schritt 2: EBA Reporting Framework
   → neue DPM-Versionen erkennen + DPM-Updates erfassen
4. Schritt 3: EBA Q&A
   → neue beantwortete + under-review Q&As sammeln
5. Schritt 4: BaFin
   → Recht & Regelungen, Makroprudenz, Aufsichtsmitteilungen
6. Schritt 5: Bundesbank + EZB
   → Nationales Meldewesen, AnaCredit Rundschreiben, WIFSta, IReF-Updates
7. Schritt 6: EUR-Lex
   → CELEX-Tracking der Basisverordnungen (neue „Geändert durch"-Einträge)
   → OJ L Datumsansicht für neue eigenständige Rechtsakte
8. Alle Einträge in vorschlaege.json zusammenführen
9. _meta mit aktuellem Datum und Quellenliste befüllen
10. Datei speichern → Review über update_tool.html
```

---

## Hinweise für den automatisierten Betrieb

- **Ausführungsintervall empfohlen:** monatlich (z. B. erster Montag des Monats)
- **EBA Publications-Seiten:** CORS-neutral, direkt per fetch() aufrufbar
- **EBA Q&A:** URL-Filter `/single-rule-book-qa/all?qa_final_publishing_date_start=...` funktioniert direkt im Browser ohne JS-Interaktion; Paginierung manuell durchlaufen (`&page=1`, `&page=2`, …)
- **BaFin-Seiten:** JavaScript-rendered, Browser-Zugriff notwendig (Claude in Chrome)
- **Bundesbank:** teilweise JavaScript-rendered, Browser-Zugriff empfohlen
- **EUR-Lex:** DOM-Abfrage der „Geändert durch"-Tabelle via `document.querySelectorAll('table tr')` – bei Blockierung von `document.body.innerText` stattdessen `getAttribute('href')` verwenden
- **EZB IReF:** statische HTML-Seite, direkt per fetch() aufrufbar
- **Datei-Ablage:** `vorschlaege.json` im Projektordner ablegen, dann `update_tool.html` öffnen
