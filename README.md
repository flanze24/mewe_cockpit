# Meldewesen-Monitoring Cockpit

**Internes Arbeitsmittel · S Rating und Risikosysteme GmbH**

Das Meldewesen-Monitoring Cockpit ist ein browserbasiertes Werkzeug zur Überwachung aufsichtlicher Anforderungen im regulatorischen Meldewesen (national und EU). Es richtet sich an zwei Nutzergruppen: die Führungsebene (strategischer Überblick) und Mitarbeitende von S Rating (fachliche Tiefe). Die gesamte Datenbasis liegt in lokalen JSON-Dateien; es wird kein Server benötigt.

---

## Dateien im Überblick

| Datei | Zweck |
|---|---|
| `index.html` | Hauptanwendung – Monitoring-Cockpit mit allen Tabs und Ansichten (Einstiegsseite) |
| `cockpit.html` | Alternative Cockpit-Ansicht (gleicher Funktionsumfang wie `index.html`) |
| `update_tool.html` | Redaktionswerkzeug – Vorschläge aus `vorschlaege.json` reviewen und in `daten.json` übernehmen |
| `workflow.html` | Dokumentationsseite – Management-Überblick über Prozess, Quellen und Nutzung |
| `shared.css` | Zentrale CSS-Datei – gemeinsame Styles (Fonts, Farben, Header, Footer, Badges) für alle HTML-Seiten |
| `daten.json` | Produktive Datenbasis – alle freigegebenen Inhalte |
| `vorschlaege.json` | Recherche-Staging – neue Einträge vor dem Review |

---

## cockpit.html – Monitoring-Cockpit

### Laden der Daten

Beim Start zeigt das Cockpit einen Lade-Dialog. Die Datenbasis (`daten.json`) kann auf zwei Wegen geladen werden:

- **Datei auswählen / Drag & Drop** – `daten.json` manuell auswählen
- **Demo-Modus** – automatischer Fetch von `daten.json` aus demselben Ordner (funktioniert nur bei lokalem Webserver oder über den Browser direkt aus dem Dateisystem)

Nach dem Laden erscheinen im Header zwei Informations-Badges:
- **Zeitraum** – automatisch aus dem frühesten und spätesten `datum`-Feld aller Publikationen abgeleitet
- **Aktualisiert** – Datum aus `meta.letzte_aktualisierung` der `daten.json`

Über den Button **„Daten aktualisieren"** kann jederzeit eine neue `daten.json` nachgeladen werden.

### Globale Filter

Die Filterleiste unterhalb des Headers gilt für alle Tabs gleichzeitig:

| Filter | Optionen | Wirkung |
|---|---|---|
| **Institut** | Alle / SI / LSI / SNCI / Klein | Blendet Inhalte aus, die das gewählte Institut nicht betreffen |
| **Rechnungslegung** | Alle / IFRS / HGB | Filtert nach Rechnungslegungsstandard |
| **Ansatz** | Alle / IRBA / KSA | Filtert nach Kreditrisikoansatz |

### Tab: Übersicht

Einstiegsseite mit vier KPI-Kacheln und zwei Übersichtskarten:

- **Kritische Fristen** – Anzahl kritischer Fristen innerhalb der nächsten 90 Tage (relativ zum aktuellen Tag berechnet)
- **Neue Veröffentlichungen** – Publikationen der letzten 3 Monate
- **Veröffentlichungen gesamt** – Gesamtanzahl nach aktivem Filter
- **Q&As beantwortet** – neu beantwortete EBA Q&As der letzten 3 Monate

Darunter eine zweispaltige Ansicht mit den neuesten Veröffentlichungen (links) und den nächsten anstehenden Fristen (rechts) sowie eine Liste aller offenen EBA Q&As under Review.

### Tab: EBA Reporting Framework

Übersicht der DPM-Versionen (Data Point Model) als Kachelraster. Jede Kachel zeigt Version, Status und Anwendungsdatum. Ein Klick öffnet ein Detail-Panel mit Beschreibung, betroffenen Modulen und Link zur EBA-Quelle. Falls vorhanden werden auch Neuerungen (`highlights`) und Sparkassen-Relevanz angezeigt.

Unterhalb der Kacheln befindet sich eine horizontale **Implementierungs-Timeline** aller DPM-Versionen sowie ein Bereich für SNCI-Erleichterungen aus dem Simplification Package (ITS 4.4), sobald die finale ITS vorliegt.

### Tab: Meldebereiche

Vollständige Publikationsliste mit drei Filterebenen:

- **Bereich** – Meldebereich (COREP, FINREP, AnaCredit usw.)
- **Quelle** – EBA, BaFin, Bundesbank, EZB, EU-Kommission
- **Status** – In Kraft, Final, Konsultation, Kons. abgeschlossen, Geplant

Jeder Eintrag zeigt Titel, Status-Badge, Quellen-Badge, Typ, Meldebereich und Datum. Ein Klick klappt die Detailansicht auf: Beschreibung, Relevanz-Filter, Tags und direkter Link zur Originalquelle.

### Tab: Fristen

Alle Termine und Fristen in zwei Ansichten (umschaltbar über den Toggle oben rechts):

**Listenansicht** – sortiert nach Datum, mit farbiger Dringlichkeitsmarkierung (linker Rand):
- Rot = Kritisch
- Orange = Wichtig
- Blau = Normal/Geplant
- Lila = Strategisch

Jeder Eintrag zeigt Datum, Countdown zum aktuellen Tag, Beschreibung, Dringlichkeits-Badge, Meldebereich, betroffene Institute und Link zur Quelle.

**Zeitplanansicht** – nach Jahr gruppierte Timeline mit denselben Informationen.

Der Countdown wird immer relativ zum aktuellen Tag (`new Date()`) berechnet – keine hardkodierten Daten.

Der Filter **Dringlichkeit** (Chip-Leiste oben) wirkt nur auf diesen Tab.

### Tab: EBA Q&A

Zweiseitige Ansicht:

- **Neu beantwortet / abgelehnt** – Q&As mit Status `beantwortet` der letzten 3 Monate
- **Under Review** – aktuell offen, ohne EBA-Antwort

Eine Suchfunktion durchsucht Frage, Antwort, Topic und Legal Act. Ein Bereichs-Filter schränkt auf einzelne Meldebereiche ein. Im aufgeklappten Detail werden Topic, Legal Act, Meldebereich, Datum und Link zur EBA Single Rulebook Q&A-Datenbank angezeigt.

---

## update_tool.html – Redaktionswerkzeug

Das Update-Tool ermöglicht den kontrollierten, manuellen Review neuer Inhalte vor der Aufnahme in die Produktivdatenbasis.

### Workflow

1. **Dateien laden** – `daten.json` (Bestand) und `vorschlaege.json` (neue Vorschläge) separat auswählen
2. **Review starten** – alle Vorschläge werden mit Kategorie (Publikation, Frist, Q&A, DPM) angezeigt
3. **Duplikatprüfung** – automatisch, zweistufig:
   - Exakter ID-Vergleich
   - Inhaltsvergleich: Titel (Publikationen), Name/Titel (Fristen), Frage (Q&As), Version (DPM) – normalisiert, Groß-/Kleinschreibung ignoriert
   - Erkannte Duplikate werden orange markiert und automatisch übersprungen
4. **Einzelentscheidung** – jeden Eintrag per „✓ Annehmen" oder „✗ Ablehnen" bewerten; Details über „Details ▾" aufklappbar; im aufgeklappten Detailbereich können für Publikationen und EBA Q&As zwei Felder direkt geprüft und überschrieben werden:
   - **Meldebereich** – per Dropdown in der Kartenzeile (immer sichtbar)
   - **Relevanz** – per Toggle-Chips im Detailbereich: Institut (SI / LSI / SNCI / Klein), Rechnungslegung (IFRS / HGB), Ansatz (IRBA / KSA); Chips lassen sich einzeln an- und abklicken
   - Geänderte Werte werden jeweils mit ✎ markiert (Meldebereich in der Kartenzeile, Relevanz im Detailbereich und als „✎ Relevanz"-Badge in der Kartenzeile)
5. **Massenaktionen** – „Alle annehmen" / „Alle ablehnen" pro Kategorie
6. **Export** – „⬇ daten.json exportieren" erzeugt eine neue `daten.json` mit:
   - allen bestehenden Einträgen
   - allen angenommenen Vorschlägen (neue fortlaufende IDs werden vergeben)
   - aktualisiertem `meta.datenstand` und `meta.letzte_aktualisierung`
   - bereinigten Metafeldern (`fundort` wird zu `url` übertragen, dann entfernt; `gefunden_am` wird entfernt)

### Fortschrittsanzeige

Die Fortschrittsleiste oben zeigt laufend: Gesamtanzahl Vorschläge, angenommene, abgelehnte, Duplikate und offene Einträge inkl. Prozentbalken.

---

## daten.json – Produktive Datenbasis

### meta

```json
{
  "version": "2.0",
  "datenstand": "YYYY-MM-DD",
  "letzte_aktualisierung": "YYYY-MM-DD",
  "herausgeber": "S Rating und Risikosysteme GmbH",
  "hinweis": "..."
}
```

| Feld | Bedeutung |
|---|---|
| `datenstand` | Datum des letzten inhaltlichen Stands |
| `letzte_aktualisierung` | Datum des letzten Exports über das Update-Tool (wird automatisch gesetzt) |

### stammdaten

Referenzlisten, die im Cockpit für Filter, Badges und Labels verwendet werden:

- **`quellen`** – Regulierungsbehörden (EBA, BaFin, Bundesbank, EZB, EU-KOM) mit ID, Label und Farbe; Publikationen mit anderen Quellen (z. B. „EU-Parlament/Rat") werden mit einem generischen Badge dargestellt
- **`typen`** – Publikationstypen (Konsultation, Final Rule, Opinion usw.)
- **`meldebereiche`** – Meldebereiche (COREP, FINREP, Liquiditätsmeldewesen, Large Exposure, Leverage Ratio, Offenlegung, AnaCredit, WiFSta, IReF, ESG Meldewesen, Abwicklung / MREL, Übergreifend) mit ID und Label; gilt für Publikationen, Fristen und EBA Q&As gleichermaßen
- **`statuswerte`** – Status-Ausprägungen (in-kraft, final, konsultation, geplant, neu) mit Farbe; zusätzlich wird `konsultation-abgeschlossen` erkannt und als grauer Badge dargestellt

### publikationen

Array der regulatorischen Veröffentlichungen:

```json
{
  "id": "pub-001",
  "titel": "...",
  "quelle": "EBA",
  "typ": "Konsultation (CP)",
  "meldebereich": "uebergreifend",
  "status": "konsultation",
  "datum": "YYYY-MM-DD",
  "frist": "YYYY-MM-DD",
  "relevanz": {
    "institut": ["SI", "LSI", "SNCI", "Klein"],
    "rl": ["IFRS", "HGB"],
    "ansatz": ["IRBA", "KSA"]
  },
  "beschreibung": "...",
  "url": "https://...",
  "tags": ["Tag1", "Tag2"]
}
```

| Feld | Pflicht | Bedeutung |
|---|---|---|
| `id` | ✓ | Eindeutige ID, Format `pub-NNN` |
| `titel` | ✓ | Vollständiger Titel der Veröffentlichung |
| `quelle` | ✓ | ID aus `stammdaten.quellen` (unbekannte Quellen werden mit generischem Badge dargestellt) |
| `typ` | ✓ | Wert aus `stammdaten.typen` |
| `meldebereich` | ✓ | ID aus `stammdaten.meldebereiche` |
| `status` | ✓ | ID aus `stammdaten.statuswerte` oder `konsultation-abgeschlossen` |
| `datum` | ✓ | Veröffentlichungsdatum (ISO 8601) |
| `frist` | – | Konsultationsfrist oder Deadline (ISO 8601) |
| `relevanz` | – | Filtermaske nach Institutstyp, Rechnungslegung, Ansatz (fehlendes Objekt = immer anzeigen) |
| `beschreibung` | ✓ | Inhaltliche Zusammenfassung |
| `url` | – | Link zur Originalquelle |
| `tags` | – | Schlagwörter für Suche und Filterung |

### dpm_versionen

Array der EBA Reporting Framework / DPM-Versionen:

```json
{
  "id": "dpm-001",
  "version": "4.2",
  "status": "in-kraft",
  "datum_anwendung": "YYYY-MM-DD",
  "beschreibung": "...",
  "url": "https://...",
  "module": ["corep", "finrep", "large-exposure"],
  "highlights": ["Neuerung 1", "Neuerung 2"],
  "sparkassenRelevanz": "..."
}
```

| Feld | Pflicht | Bedeutung |
|---|---|---|
| `id` | ✓ | Eindeutige ID |
| `version` | ✓ | Versionsbezeichnung (z. B. `4.2`, `4.3`, `4.4`) |
| `status` | ✓ | `in-kraft` / `geplant` / `final` / `konsultation` |
| `datum_anwendung` | ✓ | Geplantes oder effektives Anwendungsdatum (Alias `anwendung` wird ebenfalls erkannt) |
| `beschreibung` | ✓ | Beschreibung der Version |
| `module` | – | Betroffene Meldebereiche (IDs aus `stammdaten.meldebereiche`) |
| `highlights` | – | Liste wesentlicher Neuerungen (wird im Detail-Panel aufgelistet) |
| `sparkassenRelevanz` | – | Zusammenfassende Einschätzung der Relevanz für Sparkassen |
| `url` | – | Link zur EBA-Quelle |

### simplification_its

Array für SNCI-Erleichterungen im Simplification Package (ITS 4.4). Aktuell leer – wird befüllt, sobald finale ITS vorliegt.

```json
{
  "modul": "COREP",
  "erleichterung": "...",
  "institut": ["SNCI"]
}
```

### fristen

Array aller regulatorischen Termine und Fristen. Das Cockpit erkennt automatisch beide Feldnamen-Varianten (alte und neue Struktur):

```json
{
  "id": "f-001",
  "name": "...",
  "datum": "YYYY-MM-DD",
  "meldebereich": "finrep",
  "dringlichkeit": "kritisch",
  "beschreibung": "...",
  "url": "https://...",
  "relevanz": ["SI", "LSI"]
}
```

| Feld | Pflicht | Bedeutung | Alternativer Feldname |
|---|---|---|---|
| `id` | ✓ | Eindeutige ID, Format `f-NNN` | – |
| `name` | ✓ | Kurztitel der Frist | `titel` |
| `datum` | ✓ | Fälligkeitsdatum (ISO 8601) | `frist_datum` |
| `meldebereich` | – | ID aus `stammdaten.meldebereiche` (Fallback: `uebergreifend`) | – |
| `dringlichkeit` | – | Wird vom Cockpit dynamisch berechnet und ignoriert — Feld muss nicht befüllt werden | `typ` |
| `beschreibung` | ✓ | Erläuterung des Termins | – |
| `url` | – | Link zur zugehörigen Regulierung | – |
| `relevanz` | – | Array mit betroffenen Institutstypen (fehlendes Feld = immer anzeigen) | – |
| `bezug_publikation` | – | ID der zugehörigen Publikation (nur `vorschlaege.json`) | – |

Countdowns und Dringlichkeitsanzeige werden immer relativ zum aktuellen Tagesdatum berechnet.

**Dringlichkeit – dynamische Berechnung im Cockpit** (Feld `dringlichkeit` in der JSON wird ignoriert):

| Dringlichkeit | Kriterium |
|---|---|
| `kritisch` | 0 – 90 Tage bis zur Frist |
| `wichtig` | 91 – 180 Tage |
| `geplant` | 181 – 365 Tage oder bereits vergangen |
| `strategisch` | > 365 Tage |

### eba_qa

Array der EBA Single Rulebook Q&A-Einträge:

```json
{
  "id": "qa-001",
  "frage": "...",
  "antwort": "...",
  "topic": "Eigenmittelanforderungen / Output Floor",
  "legalAct": "CRR3 Art. 92a",
  "status": "under-review",
  "datum": "YYYY-MM-DD",
  "meldebereich": "corep",
  "url": "https://www.eba.europa.eu/single-rule-book-qa"
}
```

| Feld | Pflicht | Bedeutung |
|---|---|---|
| `id` | ✓ | Eindeutige ID, Format `qa-NNN` |
| `frage` | ✓ | Vollständige Fragestellung |
| `antwort` | ✓ | EBA-Antwort oder Bearbeitungshinweis |
| `topic` | ✓ | Thematische Einordnung |
| `legalAct` | ✓ | Betroffene Rechtsgrundlage(n) |
| `status` | ✓ | `beantwortet` oder `under-review` |
| `datum` | ✓ | Datum der Q&A-Einreichung oder letzten Änderung |
| `meldebereich` | – | ID aus `stammdaten.meldebereiche` (Fallback: `uebergreifend`) |
| `url` | – | Link zur EBA Q&A-Datenbank |

---

## vorschlaege.json – Recherche-Staging

Die `vorschlaege.json` hat dieselbe Grundstruktur wie `daten.json`, jedoch mit folgenden Unterschieden:

- **IDs** tragen das Präfix `vorschlag-` (z. B. `vorschlag-pub-001`)
- Alle Arrays (publikationen, fristen, eba_qa, dpm_versionen) enthalten ausschließlich **neue, noch nicht freigegebene** Vorschläge
- Zusätzliche Felder pro Eintrag:

| Feld | Bedeutung |
|---|---|
| `fundort` | URL, unter der der Eintrag gefunden wurde (wird beim Export zu `url`, falls noch kein `url`-Feld vorhanden) |
| `gefunden_am` | Datum der Recherche (ISO 8601) – wird beim Export entfernt |

Das Kopf-Objekt `_meta` dokumentiert die Recherche:

```json
{
  "_meta": {
    "recherchiert_am": "YYYY-MM-DD",
    "recherchiert_von": "Claude",
    "startdatum_recherche": "YYYY-MM-DD",
    "quellen_gecheckt": [
      "eba.europa.eu (19 Topics, Reporting Frameworks, Q&A)",
      "bafin.de (Rundschreiben)",
      "bundesbank.de (AnaCredit, WIFSta, Nationales Meldewesen)",
      "ecb.europa.eu (IReF)",
      "eur-lex.europa.eu (10 CELEX-Nummern)"
    ],
    "zeitraum": "ab 30.12.2025",
    "hinweis": "Vorschlaege zur Aufnahme in daten.json – Review ueber update_tool.html"
  }
}
```

Fristen in der `vorschlaege.json` können alternativ `frist_datum` statt `datum` und `titel` statt `name` verwenden – beide Varianten werden von Cockpit und Update-Tool erkannt.

---

## Aktualisierungsprozess (Workflow)

```
1. Recherche
   Claude recherchiert neue regulatorische Veröffentlichungen
   und schreibt Vorschläge in vorschlaege.json

2. Review
   update_tool.html öffnen
   → daten.json (Bestand) laden
   → vorschlaege.json (Vorschläge) laden
   → Duplikate werden automatisch erkannt
   → Jeden Eintrag annehmen oder ablehnen

3. Export
   „daten.json exportieren" klicken
   → Neue daten.json herunterladen
   → Datei im Projektordner ersetzen

4. Cockpit
   index.html öffnen
   → Neue daten.json laden
   → Aktuelle Daten werden angezeigt
```

---

## Technische Hinweise

- Alle Dateien sind **lokal** – kein Server, keine externen APIs
- Gemeinsame Styles sind in `shared.css` zentralisiert und werden von allen HTML-Seiten per `<link>` eingebunden
- Schriftarten werden als Sparkasse-Hausschrift (Spk Lt/Md/Rg/Head) direkt von `s-rating-risikosysteme.de` als WOFF-Dateien geladen; Fallback auf Source Sans 3 (Google Fonts) und Arial
- Das Cockpit lädt Daten per `fetch('daten.json')` im Demo-Modus; bei direktem Öffnen der HTML-Datei im Browser (file://) kann dies durch CORS-Einschränkungen blockiert sein → in diesem Fall Datei manuell laden
- **Feldnamen-Kompatibilität**: Das Cockpit normalisiert Feldnamen beim Laden automatisch (`datum_anwendung`↔`anwendung` bei DPM, `frist_datum`↔`datum` und `titel`↔`name` bei Fristen, `modul`→`meldebereich` bei EBA Q&As als Rückwärtskompatibilität) – alle Varianten funktionieren
- **Status-Robustheit**: Unbekannte Status-Werte (z. B. `konsultation-abgeschlossen`) werden als grauer Badge dargestellt statt einen Fehler zu verursachen
- **Quellen-Robustheit**: Quellen, die nicht in `stammdaten.quellen` definiert sind (z. B. `EU-Parlament/Rat`), erhalten einen generischen Badge
- Schriftarten: Sparkasse-Hausschrift (Spk Lt/Md/Rg/Head) – Details siehe oben
- Farbpalette: Primärrot `#EE0000`, Erfolgsgrün `#2E7D32`, Warnungsorange `#E65100`, Info-Blau `#1565C0`
- Datumsberechnungen (Countdowns, Zeitraumableitung) verwenden immer `new Date()` – kein hartkodiertes Datum
