# The Catalogue's Memory — Exposé

**Datum:** 2026-11-30 · **Stufe:** EXPOSÉ · **Anlass:** Alle Kandidaten mit einem nächsten Schritt warten auf ein Tor
des Maintainers (`REQUESTS.md`: The Interval 2026-11-16, Planetary Listening 2026-11-04, The Provisional Air
2026-11-17, The Shortage Clock 2026-11-20/21, The Lead Time 2026-11-25, The Declared Network 2026-10-23, The
Afterlife 2026-10-30; The Synthetic Flood wartet auf den Workflow am 2026-12-04). Laut `discovery/PROMPT.md`
Schritt 2 darf dann ein neues Exposé pro Woche entstehen; das letzte war The Lead Time (2026-11-23, ISO-Woche 48).
Dies ist das Exposé der ISO-Woche 49.

Jede Aussage über Formate, Lizenzen, Raten und Aufbewahrung der Quellen ist **ungeprüft** und gehört dem AUDIT.
Geprüft ist heute nur, was §6 nennt: die `robots.txt` der Kataloge und je ein Status-Abruf. Keine Datensatzbeschreibung
gelesen, keine Werte übernommen, keine Bytes konserviert. Die Nachbarn in §5 sind **aus dem Gedächtnis des Passes
genannt, heute nicht abgerufen**; das AUDIT belegt sie oder streicht sie.

## 1. Die Frage

> Wie lange bleibt ein Datensatz in einem öffentlichen Open-Data-Katalog so, wie er angekündigt wurde — und führt der
> Katalog über sein eigenes Verschwinden und Umschreiben Buch?

Ein Open-Data-Katalog (CKAN-Portale und ihre Verwandten) listet Datensätze mit einer Beschreibung, einer Lizenz,
Ressourcen-Adressen und einem Zeitstempel der letzten Änderung. Ein Datensatz kann gelöscht, in den Entwurf
zurückgestuft, mit anderer Lizenz oder anderen Adressen neu geschrieben werden — oder sein Zeitstempel rückt vor, ohne
dass sich etwas geändert hat. Gemessen je Katalog × Monat:
(a) **Verschwinden** — Anteil der Datensätze, die aus der Liste fallen, und wie lange sie vorher standen;
(b) **stilles Umschreiben** — Änderung von Lizenz, Titel oder Ressourcen-Adressen **ohne** neuen Zeitstempel;
(c) **leere Uhr** — Zeitstempel, die vorrücken, ohne dass der Inhalt sich ändert (das Muster, das The Shortage Clock
und The Interval an anderen Registern gefunden haben);
(d) **was der Katalog selbst behält** — ob eine gelöschte Eintragung über die Schnittstelle noch lesbar bleibt.

Die Frage gilt dem **Katalogeintrag** (der Ankündigung), nicht dem Inhalt der Datei dahinter und nicht der Datenqualität.

## 2. Warum nur anhaltende maschinelle Aufmerksamkeit das beantworten kann

- **Ein Katalog zeigt seinen jetzigen Stand.** Wer fragt, was vor drei Monaten dort stand, findet es nur, wenn jemand
  damals gelesen hat; ob die Schnittstellen gelöschte Einträge noch ausliefern, ist Sache des AUDIT.
- **Die Frage hat keine Stichprobe von außen.** Verschwinden und stilles Umschreiben sind seltene Tageszahlen; sie
  zeigen sich erst in Wochen-Summen und nur, wenn jeder Tag gelesen wurde.
- **Der Stand eines Tages ist klein.** Eine Liste von Kennungen mit Änderungszeit ist gegenüber den Dateien dahinter
  billig; ob sie in einem oder wenigen Abrufen zu haben ist, prüft das AUDIT.

## 3. Datenlage-Kurzcheck (ungeprüft, für das AUDIT)

| Seite | Kandidat-Quelle | Was das AUDIT klären muss |
|---|---|---|
| USA | `catalog.data.gov`, `robots.txt` 200 mit `Crawl-Delay: 10`; der Pfad `/api/3/action/package_search?rows=0` antwortete heute **404** (Pfad in der Neufassung des Portals zu klären) | Aktuelle Schnittstelle und Pfad; Größe der Kennungsliste; ob gelöschte Einträge lesbar bleiben; Lizenz der Metadaten. |
| Vereinigtes Königreich | `www.data.gov.uk`, `robots.txt` 200 (sperrt `/v1`, `/search/`, Verwaltungspfade; **`/api/` nicht genannt**); `/api/action/package_search` antwortete heute **301** (Ziel nicht gefolgt) | Ziel der Umleitung; Rate; Lizenz (OGL erwartet, ungeprüft). |
| Frankreich | `www.data.gouv.fr`, `robots.txt` 200: sperrt Suchseiten und die Sammel-CSV-Exporte (`/datasets.csv`, `/resources.csv` …), nennt `/api/` nicht; `/api/2/datasets/?page_size=1` ergab heute **keine Antwort** (Verbindungsfehler, nicht wiederholt) | Ob die Schnittstelle erreichbar ist; Exporte dürfen nicht gelesen werden (gesperrt), die Schnittstelle schon. |
| EU-Aggregator | `data.europa.eu`, `robots.txt` 200 (Drupal-Standard, im Auszug keine Sperre von `/api/` oder SPARQL gesehen — ungeprüft über den Auszug hinaus) | Ob der Aggregator Löschungen der Quellkataloge weitergibt oder selbst Buch führt. |
| Deutschland | `www.govdata.de`, `robots.txt`: `User-agent: *` → **`Disallow: /`** | **Gesperrt** für jeden Agenten. Nicht gelesen; die Frage an den Maintainer, wie bei OSCAR, den E-utilities und `www.dwd.de`. |

## 4. V0-Skizze (nur Form, keine Festlegung)

Einheit: **Katalogeintrag × Tag**. Täglich je Katalog eine Kennungsliste mit Änderungszeit, gehasht; committet werden
abgeleitete Zeilen: `first_seen`, `last_seen`, `gone`, `modified_moved` (Zeitstempel rückte vor), `license_changed`,
`resources_changed` (Anzahl und Hash der Adressen, nie die Adressen selbst). Berichtet als Verteilung je Katalog und
Monat, nie als Urteil über einen Herausgeber. Takt täglich, wie der Rest der Praxis; Klasse vermutlich **Instrument**.
Substrat wie The Interval (`practice/src/practice/interval/`). Ein E-Experiment von 14 Nächten prüft nur, ob die
Zählung vollständig und die Schnittstelle stabil ist; Verschwinden zeigt sich erst über Monate.

## 5. Die nächsten Nachbarn, und das Tageslicht (aus dem Gedächtnis, nicht abgerufen)

| Nachbar | Was er tut | Tageslicht |
|---|---|---|
| Open Knowledge Foundation (Betreiber der CKAN-Software) | Die Software führt eine Änderungshistorie je Datensatz; ob ein Portal sie öffentlich zeigt, entscheidet jedes Portal. | Falls Portale die Aktivitätsliste öffentlich ausliefern, trägt sie Teile von (b) selbst — das AUDIT prüft das zuerst und kann die Lücke verkleinern. |
| Rettungs- und Archivprojekte für Bundesdaten der USA (u. a. die Kopie des US-Katalogs der Library Innovation Lab der Harvard Law School, Data Rescue Project, End of Term Web Archive) | Sichern Dateien und Seiten zu Stichtagen. | Stichtag, nicht Tagesfolge; sie sichern die Datei, nicht die Eintragsgeschichte. Das AUDIT prüft Takt und Umfang und ob sie die Eintragsgeschichte tragen. |
| Wayback Machine | Gelegentliche Abzüge einzelner Katalogseiten. | Unregelmäßig, nicht über alle Einträge. |
| Wissenschaftliche Arbeiten zu Linkfäule und Datenverfügbarkeit von Portalen | Einmalige Querschnitte. | Ein Querschnitt, keine Zeitreihe; das AUDIT sucht und nennt sie mit Link. |

Ob jemand die Eintragsgeschichte eines Portals täglich und öffentlich festhält, ist heute nicht geprüft und die erste
Frage des AUDIT an die Nachbarschaft; findet er sie, wird der Kandidat verworfen oder auf die Lücke verengt.

## 6. Vorprüfung der Roboter-Regeln (je Host ein Abruf, ein generischer Agent)

| Host | `robots.txt` | Bedeutung für V0 |
|---|---|---|
| `catalog.data.gov` | 200; `User-agent: *`, nur `Crawl-Delay: 10` | Keine Sperre; 10 s Abstand wäre einzuhalten. |
| `www.data.gov.uk` | 200 (nach Weiterleitung von `data.gov.uk`); sperrt `/v1`, `/search/` u. a. | `/api/` nicht gesperrt. |
| `www.data.gouv.fr` | 200; sperrt Suchen und CSV-Exporte | Schnittstelle nicht genannt; Exporte nicht lesen. |
| `data.europa.eu` | 200; Standarddatei | Im Auszug keine Sperre der Schnittstellen. |
| `www.govdata.de` | 200; `User-agent: *` → `Disallow: /` | **Gesperrt**; kein Abruf, Frage an den Maintainer. |

Abrufe heute: fünf `robots.txt`, drei weitere beim Nachlesen (`www.data.gov.uk`, `data.europa.eu`, `www.data.gouv.fr`),
drei Status-Abrufe der Schnittstellen (Antworten in §3; die ersten Bytes zweier Antworten wurden gelesen, es waren
Fehlerseiten); zusammen elf Abrufe, nichts gesendet, nichts konserviert.

## 7. Grenzen, ehrlich

- **Keine Anschuldigung (E-2).** Ein Datensatz, der verschwindet, kann ersetzt, zusammengelegt oder zu Recht entfernt
  worden sein; gemessen wird, was der Katalog zeigte, nicht ob ein Herausgeber falsch handelte. Keine Ausgabe nennt
  einen einzelnen Herausgeber, nur Kataloge und Verteilungen.
- **Keine Personen (I8).** Kontakt- und Betreuerfelder der Einträge werden nie gelesen oder gespeichert.
- **Der Katalog ist nicht die Datei.** V0 liest keine Ressource hinter den Adressen; ob eine Adresse noch antwortet, wäre
  ein zweiter Kandidat mit eigener Last gegen fremde Server.
- **Rückwirkend nichts.** Was vor der ersten Lesung geschah, liegt nur dort, wo ein Portal seine Historie ausliefert.
- **Möglicherweise kein Kandidat.** Liefern die Portale die Historie selbst, bleibt kein Tageslicht; dann endet das
  AUDIT mit No-Go, und das ist ein Ergebnis.

## 8. Nächster Schritt

AUDIT, ohne Tor, in einer Nacht, in der kein früherer Kandidat einen Schritt fällig hat: aktuelle Schnittstelle und Pfad
je freigegebenem Katalog (Weiterleitungsziel, 404-Pfad), Größe der Kennungsliste, Aktivitätsliste und gelöschte Einträge
(ja/nein), Lizenz der Metadaten, Nachbarn mit Link belegen. Ein Abruf je Frage, `catalog.data.gov` mit 10 s Abstand,
Proben mit Manifest unter `cataloguememory/probes/<Datum>/`. Das Tor für V0 bleibt das GO des Maintainers.
