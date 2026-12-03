# 🛡️ Schwachstellen-Radar

Kleines Tool ohne Installation, das bekannte und **neu veröffentlichte Schwachstellen (CVEs)** für die eigenen Systeme im Internet sucht.

Als Quellen dienen:
- **NVD** (National Vulnerability Database, NIST), die offizielle CVE-Datenbank mit CVSS-Bewertungen
- **CISA KEV**, der Katalog von Schwachstellen, die nachweislich aktiv ausgenutzt werden

## Starten

`schwachstellen-radar.html` herunterladen und per Doppelklick im Browser öffnen (Chrome, Edge oder Firefox). Fertig: kein Server, keine Installation, keine Admin-Rechte nötig.

## Bedienung

1. **Systeme festlegen**
   - aus dem Katalog mit rund 100 gängigen Produkten auswählen, **oder**
   - eigene Systeme mit Suchbegriff anlegen, **oder**
   - eine **Excel- oder CSV-Datei importieren** (Vorlage: [`systeme_vorlage.csv`](systeme_vorlage.csv))
2. **Zeitraum wählen**, z. B. letzte 30 Tage oder „seit letztem Scan“
3. **„Schwachstellen suchen“** klicken

Die Ergebnisse lassen sich nach Schweregrad, „nur aktiv ausgenutzt“ und „nur neue“ filtern, sortieren und als CSV exportieren.
Lücken, die seit dem letzten Durchgang hinzugekommen sind, tragen die Markierung **NEU**.

### Import-Format

Erkannt werden diese Spalten (Groß- und Kleinschreibung egal, Trennzeichen `;`, `,` oder Tab):

| Spalte | Alternativen | Bedeutung |
|---|---|---|
| System | Name, Bezeichnung, Asset | Anzeigename |
| Hersteller | Vendor, Anbieter | z. B. Fortinet |
| Produkt | Product, Software | z. B. FortiOS |
| Version | Release | wird nur angezeigt, nicht gefiltert |
| Suchbegriff | Keyword, Suche | überschreibt „Hersteller + Produkt“ |

Ohne Kopfzeile wird die erste Spalte als Suchbegriff verwendet.

## Gut zu wissen

- **Geschwindigkeit:** Ohne API-Key erlaubt NVD 5 Anfragen pro 30 Sekunden, also rund 6 Sekunden pro System. Einen NVD-API-Key lässt die NVD bei Abfragen direkt aus dem Browser in der Regel nicht zu (CORS). Das Tool versucht es, wenn ein Key eingetragen ist, und sucht sonst automatisch ohne Key weiter.
- **Excel-Dateien (.xlsx):** Beim Import wird die Bibliothek SheetJS aus dem Internet nachgeladen. Ist das blockiert, die Datei in Excel als CSV speichern.
- **Treffer prüfen:** Gesucht wird per Stichwort in den CVE-Beschreibungen. Ob die eigene Version betroffen ist, steht in der verlinkten CVE auf NVD.
- **CVSS „n/a“** heißt: von NVD noch nicht bewertet, also *nicht* automatisch harmlos.
- **Gespeicherte Daten:** Systemliste, API-Key und die als gelesen markierten Lücken bleiben nur lokal im Browser (localStorage). Abgefragt werden ausschließlich die Suchbegriffe.
